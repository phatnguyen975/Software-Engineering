# Split Bill at a Table

> **Status:** Approved  
> **Owner:** 23127449 — Nguyễn Tấn Phát  
> **Feature of:** table-order

## Goal

Allow multiple guests at the same table to each pay an equal share of the bill from their own phone, while the order remains open until every share has been paid.

## Scope

### In Scope

- Creating an equal-split session with N shares (2 ≤ N ≤ 20) for an open order.
- Anonymous claim-on-pay: any guest at the table selects any unpaid share and initiates payment.
- Atomic pessimistic locking of a share during payment (TTL = 10 minutes); lazy expiry on re-claim.
- Webhook-driven share settlement (succeeded / failed paths), with full symmetric pointer guard.
- Staff cash-settle endpoint for any unpaid or expired-pending share.
- Cancellation of an active split session when no shares are yet paid.
- Shared completion check: when the last share becomes paid (via any path), mark order paid and split completed.
- Read contract for current split state (GET augmentation and dedicated endpoint).
- WebSocket real-time broadcasts for every split state transition.
- Named error codes for every failure condition, following the system's existing error envelope.
- Modified behavior of `POST /api/tables/:code/order/items`, `POST /api/orders/:id/discount`, and `POST /api/orders/:id/pay` while a split is active.

### Out of Scope

- Automatic provider refund via payment-gateway API (see Non-goals).
- In-app reconciliation resolution workflow for conflicted payments.
- Itemized or custom-amount split (v1 equal split only).
- Kitchen screen impact — no events sent to kitchen on any payment action.
- Customer account creation or login — guest cookie session only.
- Tips or service-fee splitting.

## Actors

| Actor            | Description                                                                                                                                                                                                                    | Access / Auth                                                                          |
| :--------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------- |
| Guest            | A restaurant customer at the table; identified anonymously per table via a browser cookie session; no account or login required. Multiple phones at one table each have their own Guest session, all scoped to the same table. | Cookie session tied to `table.id`; authoritative for all guest-facing split endpoints. |
| Waiter           | Restaurant staff using the staff app; authenticated with a JWT bearing role `waiter`; can see every table.                                                                                                                     | JWT, role `waiter`. Accepted on all split endpoints alongside Guest auth where noted.  |
| Payment Provider | External payment gateway that receives payment page redirects and reports result via a signed webhook. May send the same event more than once; may arrive minutes late or never.                                               | Signed webhook (provider signature verified server-side); no role claim.               |

## Functional Requirements

- **FR-01:** The system SHALL allow a Guest or a Waiter to initiate a split of an open, unsplit order into N equal shares (2 ≤ N ≤ 20), provided the per-share floor amount is at least 1,000 VND and no whole-order payment is currently pending on the order.
- **FR-02:** The system SHALL compute share amounts such that shares 1 through N−1 each receive `floor(total / N)` VND and share N receives the remainder (`total − (N−1) × floor(total / N)`), guaranteeing the sum equals the order total exactly. `total` is defined as the order's final payable amount returned by the existing billing formula after all active discounts are applied and rounded to the nearest integer VND.
- **FR-03:** The system SHALL prevent a Guest or Waiter from adding items, applying discounts, paying the whole bill (legacy `POST /pay`), or initiating another split while an active or completed split exists on the order.
- **FR-04:** The system SHALL allow any Guest at the same table to atomically claim an unpaid (or expired-pending) share by transitioning it to `pending` and returning a payment-page URL.
- **FR-05:** The system SHALL lock a claimed share for 10 minutes (`locked_until = NOW() + INTERVAL '10 minutes'`); after that TTL elapses, any subsequent claim attempt MUST treat the share as available again without requiring an explicit release action (lazy expiry).
- **FR-06:** The system SHALL require a client-supplied idempotency key (header `Idempotency-Key`, UUID) on `POST /api/orders/:id/shares/:share_id/pay`, rejecting requests without a valid UUID key with 400; a retry carrying an existing key for the same share MUST replay the existing `payment_url` without creating a new payment.
- **FR-07:** The system SHALL process payment-provider webhooks idempotently; a duplicate delivery of a `succeeded` or `failed` event for a payment already in a terminal state MUST return `200 OK` with no further state change.
- **FR-08:** The system SHALL, upon receiving a `succeeded` webhook, mark the share `paid` and trigger the shared completion check **only if** the webhook's payment matches the share's current `payment_id` AND the share is `pending` AND the split is `active`; otherwise record `reconciliation_status` on the payment and broadcast `payment_conflict_detected` to staff without mutating share state.
- **FR-09:** The system SHALL, upon receiving a `failed` webhook, release the share back to `unpaid` **only if** the payment matches the share's current `payment_id` AND the share is `pending` AND the split is `active`; otherwise treat the webhook as a no-op on share state.
- **FR-10:** The system SHALL allow a Waiter to cash-settle any share that is `unpaid` or has an expired pending lock, atomically transitioning it to `paid`.
- **FR-11:** The system SHALL execute a shared completion check under an exclusive row lock on `bill_splits` after any path that marks a share `paid` (online webhook or cash settle): if all shares of the current split are `paid`, set `orders.status = 'paid'`, `bill_splits.status = 'completed'`, and broadcast `order_paid`.
- **FR-12:** The system SHALL allow a Guest or Waiter to cancel an active split session provided no share is `paid` and no share is `pending` with an unexpired lock; cancellation sets all non-paid shares to `cancelled` and clears `orders.current_bill_split_id`.
- **FR-13:** The system SHALL expose the current split state (split metadata + per-share status + computed `is_locked` boolean) via `GET /api/tables/:code/order` (augmented) and `GET /api/orders/:id/split`, without revealing `locked_by` or raw session IDs.
- **FR-14:** The system SHALL broadcast WebSocket events for every split state transition to all phones at the table and to the staff app.

## Flow

1. A Guest or Waiter initiates a split via `POST /api/orders/:id/split` with `{ "split_count": 3 }`. (FR-01)
2. The system creates the split with 3 shares, sets `orders.current_bill_split_id`, and broadcasts `split_created`. (FR-02, FR-14)
3. Guests view available shares via `GET /api/orders/:id/split` or augmented order GET. (FR-13)
4. Guest on Phone A claims share 1 via `POST /api/orders/:id/shares/:share_id/pay`; receives `payment_url`; `share_locked` is broadcast. (FR-04, FR-05, FR-14)
5. Guest completes payment; Payment Provider sends `succeeded` webhook to `POST /api/webhooks/payment`. (FR-07)
6. Share 1 transitions to `paid`; lock cleared; `share_paid` is broadcast. (FR-08, FR-14)
7. Remaining shares (2 and 3) are paid via online checkout or waiter cash-settle (`POST /settle-cash`). (FR-04, FR-10)
8. When the final share is marked `paid`, the completion check transitions `orders.status = 'paid'`, `bill_splits.status = 'completed'`, and broadcasts `order_paid`. (FR-11, FR-14)

## Contract

### Global Standards Applied

- **Auth:** Guest requests carry a table-scoped cookie session; Waiter requests carry a JWT with role `waiter`. Endpoints that accept both are documented per-endpoint.
- **Order total definition:** Throughout this specification, `total` refers to the order's final payable amount returned by the existing billing formula after all items and active discounts are applied (rounded to integer VND).
- **Error envelope:** All errors use the system's existing shape: `{ "error": "<code>", "message": "<text>" }`.
- **Idempotency-key convention:** Client-supplied UUID header `Idempotency-Key` is REQUIRED on `POST /api/orders/:id/shares/:share_id/pay` (missing key returns `400 missing_idempotency_key`; invalid UUID format returns `400 invalid_idempotency_key`). Uniqueness is enforced at the `(share_id, idempotency_key)` database level.
- **WebSocket:** All split state-change events are broadcast to every session subscribed to the order's table channel and to the staff app.
- **Date/time:** All timestamps are ISO 8601 with timezone offset (TIMESTAMPTZ); `null` where a field is not yet set.
- **Actor format (`created_by` / `locked_by`):** Audit and lock identifiers stored in the database use a standard prefixed string format:
  - For Guests: `guest:<session_id>` (where `<session_id>` is the guest session token or ID from the session cookie).
  - For Staff/Waiters: `staff:<waiter_id>` (where `<waiter_id>` is the waiter ID from the JWT payload).
    Per BR-05, these values are strictly internal and MUST NOT be leaked in client-facing API responses.

### Shared Schemas

**`Share` object** (used inside `Split.shares[]`, and as the `share` field in `POST /shares/:id/pay` and `settle-cash` responses):

| Field         | Type                | Description                                            |
| :------------ | :------------------ | :----------------------------------------------------- |
| `id`          | UUID                | `split_shares.id`                                      |
| `share_index` | integer             | 1-based position                                       |
| `amount`      | integer             | VND amount for this share                              |
| `status`      | string              | `'unpaid'` \| `'pending'` \| `'paid'` \| `'cancelled'` |
| `is_locked`   | boolean             | `true` iff `status='pending' AND locked_until > NOW()` |
| `expires_at`  | TIMESTAMPTZ \| null | `locked_until` if `is_locked`, else `null`             |

**`Split` object** (used as the `split` field in `POST /split`, `GET /orders/:id/split`, and `GET /tables/:code/order`):

| Field              | Type      | Description                                    |
| :----------------- | :-------- | :--------------------------------------------- |
| `id`               | UUID      | `bill_splits.id`                               |
| `attempt_no`       | integer   | Version counter for this order's split history |
| `split_count`      | integer   | N                                              |
| `status`           | string    | `'active'` \| `'completed'` \| `'cancelled'`   |
| `paid_amount`      | integer   | Sum of `amount` for all `paid` shares          |
| `remaining_amount` | integer   | Order total minus `paid_amount`                |
| `shares`           | `Share[]` | See `Share` object above                       |

### Error Catalog

All errors use `{ "error": "<code>", "message": "<text>" }`. Full catalog (HTTP status, code, meaning) — individual endpoints below reference these by code only, not by repeating the JSON body:

| HTTP | Code                                      | Meaning                                                             |
| :--- | :---------------------------------------- | :------------------------------------------------------------------ |
| 404  | `order_not_found`                         | Order with the given `id` does not exist.                           |
| 404  | `share_not_found`                         | `share_id` does not exist or does not belong to this order.         |
| 403  | `table_session_mismatch`                  | Guest's cookie `table_id` does not match the order's `table_id`.    |
| 400  | `missing_idempotency_key`                 | Header `Idempotency-Key` was not provided.                          |
| 400  | `invalid_idempotency_key`                 | Header `Idempotency-Key` is not a valid UUID.                       |
| 409  | `order_not_open`                          | `orders.status` is not `'open'`.                                    |
| 409  | `order_already_split`                     | A split (active or completed) already exists for this order.        |
| 409  | `order_not_split`                         | No active split exists on the order.                                |
| 400  | `invalid_split_count`                     | `split_count` is not an integer or outside `[2, 20]`.               |
| 400  | `order_below_split_minimum`               | `floor(total / split_count) < 1000`.                                |
| 409  | `order_locked_split_active`               | Item/discount change rejected while a split is active.              |
| 409  | `share_locked`                            | Share is `pending` with an unexpired lock.                          |
| 409  | `share_already_paid`                      | Share is already `paid`.                                            |
| 409  | `split_cannot_cancel_partially_paid`      | Cancel rejected — at least one share already `paid`.                |
| 409  | `split_cannot_cancel_with_pending_shares` | Cancel rejected — at least one share has an unexpired pending lock. |
| 409  | `whole_order_payment_pending`             | A whole-order payment is currently pending for this order.          |

### WebSocket Event Schemas

All split state-change events broadcast a JSON payload. Table events are delivered to `table:<table_code>` (all guest phones at the table) and `staff:orders` (staff app). Staff-only events are delivered exclusively to `staff:orders`.

| Event                       | Channel       | Payload Schema                                                                                                                                         | Description                                                                          |
| :-------------------------- | :------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------- |
| `split_created`             | Table + Staff | `{ "event": "split_created", "order_id": UUID, "split": Split }`                                                                                       | Broadcast when a split session is initiated.                                         |
| `share_locked`              | Table + Staff | `{ "event": "share_locked", "order_id": UUID, "share": Share }`                                                                                        | Broadcast when checkout starts on an unpaid share (`status='pending'`).              |
| `share_released`            | Table + Staff | `{ "event": "share_released", "order_id": UUID, "share": Share }`                                                                                      | Broadcast when payment fails and share returns to `'unpaid'`.                        |
| `share_paid`                | Table + Staff | `{ "event": "share_paid", "order_id": UUID, "split": Split }`                                                                                          | Broadcast when a share is paid, reflecting updated split progress.                   |
| `split_cancelled`           | Table + Staff | `{ "event": "split_cancelled", "order_id": UUID, "split_id": UUID }`                                                                                   | Broadcast when an active split is cancelled.                                         |
| `order_paid`                | Table + Staff | `{ "event": "order_paid", "order_id": UUID, "status": "paid" }`                                                                                        | Broadcast alongside `share_paid` when all shares of the order are paid.              |
| `payment_conflict_detected` | Staff only    | `{ "event": "payment_conflict_detected", "order_id": UUID, "share_id": UUID, "payment_id": UUID, "reconciliation_status": string, "amount": integer }` | Broadcast when a stale/late webhook payment succeeds after re-claim or cancellation. |

### POST /api/orders/:id/split

**Required role / Auth:** Guest (table-scoped cookie) OR Waiter (JWT role `waiter`)

**Idempotency:** Not required — the system prevents a second split via the `order_already_split` guard (BR-01); clients should not retry blindly.

**Request:**

Path parameters:

| Name | Type | Description         |
| :--- | :--- | :------------------ |
| `id` | UUID | The order to split. |

Body:

```json
{
  "split_count": "integer — number of equal shares to create"
}
```

Validation rules (applied in strict precedence order):

1. `id` — order must exist in `orders`; if not → `404 order_not_found`.
2. Table session authorization — if caller is a Guest (cookie session), cookie's `table_id` must match `orders.table_id`; if not → `403 table_session_mismatch`. (Waiters with JWT role `waiter` bypass table session matching).
3. `orders.status` — must equal `'open'`; if not → `409 order_not_open`.
4. `orders.current_bill_split_id` — must be `NULL`; if not (regardless of split status) → `409 order_already_split` (see BR-01).
5. Pending whole-order payment — no payment with `order_id = orders.id`, `share_id IS NULL`, and `status = 'pending'` may exist; if one exists → `409 whole_order_payment_pending` (see BR-09).
6. `split_count` — must be an integer with `2 ≤ split_count ≤ 20`; if not → `400 invalid_split_count`.
7. Arithmetic minimum — `floor(total / split_count) ≥ 1000`; if not → `400 order_below_split_minimum` (see BR-02).

**Success Response — 201 Created:** `{ "split": Split }` — see Shared Schemas. `status='active'`, `paid_amount=0`, `remaining_amount=total`, all shares `status='unpaid'`.

**Error Responses:** `404 order_not_found`, `403 table_session_mismatch`, `409 order_not_open`, `409 order_already_split`, `409 whole_order_payment_pending`, `400 invalid_split_count`, `400 order_below_split_minimum` — see Error Catalog for body shape and meaning.

**Side Effects & Concurrency:**

- Executes within a single atomic database transaction holding an exclusive row lock (`SELECT ... FOR UPDATE` on `orders`) from validation through commit. Any concurrent item additions (`POST /items`) or discount changes (`POST /discount`) block on this row lock and are rejected with `409 order_locked_split_active` immediately upon unblocking.
- Creates one `bill_splits` row (`status = 'active'`, `attempt_no = COALESCE(prev_max, 0) + 1`, `created_by = 'guest:<session_id>'` if created by Guest, or `'staff:<waiter_id>'` if created by Waiter).
- Creates N `split_shares` rows (shares 1–N−1 at `floor(total/N)` VND each; share N gets `total − (N−1)×floor(total/N)`; all `status = 'unpaid'`).
- Sets `orders.current_bill_split_id = bill_splits.id`.
- Broadcasts WebSocket event `split_created`.

**Satisfies:** FR-01, FR-02

### POST /api/orders/:id/shares/:share_id/pay

**Required role / Auth:** Guest (table-scoped cookie) — Waiter may not claim a share on behalf of a guest; they use the cash-settle endpoint instead.

**Idempotency:** Required — client MUST supply header `Idempotency-Key` (UUID). It ensures that retries after network timeouts replay the existing payment without creating duplicate charges or locks. Requests missing the header or with an invalid UUID format are rejected with 400. If a payment record matching `(share_id, idempotency_key)` already exists, the server replays `200 OK` with the existing `payment_url` without creating a new payment. (FR-06)

**Request:**

Path parameters:

| Name       | Type | Description       |
| :--------- | :--- | :---------------- |
| `id`       | UUID | The order ID.     |
| `share_id` | UUID | The share to pay. |

Headers:

| Name              | Required       | Description                                                                       |
| :---------------- | :------------- | :-------------------------------------------------------------------------------- |
| `Idempotency-Key` | Yes (Required) | UUID; unique per checkout action. Reused across network retries to replay 200 OK. |

Body: empty.

Validation rules (applied in strict precedence order):

1. `id` — order must exist in `orders`; if not → `404 order_not_found`.
2. `share_id` — share must exist in `split_shares` AND belong to this order (`split_shares.order_id = orders.id`); if not → `404 share_not_found`. (Note: this check is NOT scoped to `bill_split_id = current_bill_split_id` here, so that a share from a just-completed split can still be found for replay purposes — see step 6).
3. Table session authorization — caller must be a Guest; the session cookie's `table_id` must match `orders.table_id`; if not → `403 table_session_mismatch`. (Waiters cannot call this endpoint; they must use cash settle).
4. Header presence — header `Idempotency-Key` must be present; if missing → `400 missing_idempotency_key`.
5. Header format — header `Idempotency-Key` must be a valid UUID string; if not → `400 invalid_idempotency_key`.
6. Idempotency replay check — if a payment matching `(share_id, idempotency_key)` already exists in `payments`:
   - If the payment belongs to a split that has been cancelled (`bill_splits.status = 'cancelled'`) → `409 order_not_split`. (The server MUST NOT issue a `payment_url` for a cancelled split).
   - If `payments.status = 'failed'` (e.g. gateway transaction failed or was abandoned, and webhook released the share) → skip replay; proceed to steps 7–8 to allow initiating a fresh claim and generating a new active payment rather than returning a dead payment URL.
   - If `bill_splits.status = 'completed'` → return `200 OK` with the existing payment details and receipt (`share` with `status = 'paid'`).
   - If `bill_splits.status = 'active'` → return `200 OK` with the existing `payment_url` and payment details (see Success Response — Replay below).
     (Note: When replaying on an active or completed split, this check takes precedence over step 7 so that a client retry is never penalized by state changes that occurred after the original call succeeded).
7. Split active state — `orders.current_bill_split_id` must reference an `active` `bill_splits` record (`bill_splits.status = 'active'`), AND `split_shares.bill_split_id` must equal `orders.current_bill_split_id`; if the share's `bill_split_id != orders.current_bill_split_id` (a fresh claim attempt on a share from a cancelled or past split) → `404 share_not_found`; otherwise if the split itself is not active (including already completed) → `409 order_not_split` (session-level gate check precedes individual share status).
8. Atomic conditional claim — if step 6 did not match an existing non-failed payment, execute atomic conditional update on `split_shares`:
   `WHERE status = 'unpaid' OR (status = 'pending' AND locked_until <= NOW())`
   - If share is `paid` → `409 share_already_paid`.
   - If share is `pending` with unexpired lock (`locked_until > NOW()`) → `409 share_locked`.
   - If matched: Update `status = 'pending'`, `locked_until = NOW() + INTERVAL '10 minutes'`, `locked_by = 'guest:<session_id>'`, synchronously call payment provider API to initialize checkout session (receiving `payment_url` and `provider_ref`), create new `payments` record with `share_id = <share_id>`, `idempotency_key = <header value>`, `amount = split_shares.amount` (the claimed share's amount), `status = 'pending'`, `provider_ref = <provider_ref>`, set `split_shares.payment_id = payments.id`, return `201 Created`. (BR-03)

**Success Response — 201 Created** (new payment): `{ "payment_url": string, "payment_id": UUID, "share": Share }` — see Shared Schemas.

**Success Response — 200 OK** (idempotency replay): same shape, `payment_url`/`payment_id` point to existing payment; `share` reflects current state.

**Error Responses:** `404 order_not_found`, `404 share_not_found`, `403 table_session_mismatch`, `400 missing_idempotency_key`, `400 invalid_idempotency_key`, `409 order_not_split`, `409 share_locked`, `409 share_already_paid` — see Error Catalog for body shape and meaning.

**Side Effects** (on new payment path only):

- Updates `split_shares`: `status = 'pending'`, `locked_until = NOW() + INTERVAL '10 minutes'`, `locked_by = 'guest:<session_id>'`, `payment_id = <new_payment_id>`.
- Synchronously invokes payment provider API for checkout session (`payment_url`, `provider_ref`); creates one `payments` row with `share_id = <share_id>`, `idempotency_key = <header value>`, `amount = split_shares.amount`, `status = 'pending'`, `provider_ref = <provider_ref>`.
- Broadcasts WebSocket event `share_locked`.

**Satisfies:** FR-04, FR-05, FR-06

### POST /api/webhooks/payment

_Existing endpoint — behavior extended for split-share payments._

**Before:** Handled single whole-order payments; marked `orders.status = 'paid'` on `succeeded`.

**After:** Also handles per-share payments. The routing decision is made by checking whether the payment's `share_id` is non-null.

**Required role / Auth:** Payment Provider (signed webhook; server verifies provider signature).

**Idempotency:** Fully idempotent — if the payment is already in a terminal state (`succeeded` or `failed`), the server returns `200 OK` immediately with no state change. (FR-07)

**Request:**

Body (provider format, verified by signature):

```json
{
  "provider_ref": "string — the provider's payment reference",
  "status": "string — 'succeeded' | 'failed'"
}
```

**Success Response — 200 OK** (all cases; webhook endpoint always returns 200 to prevent provider retries):

```json
{ "received": true }
```

**Processing Logic:**

**Step 0 — Terminal-state idempotency guard (all branches):** Lookup `payments` by `provider_ref`.

- If no record matches `provider_ref` → return `200 OK` immediately (no-op).
- If `payments.status IN ('succeeded', 'failed')` → return `200 OK` immediately with no state change: do NOT mutate `payments.status`, do NOT set `reconciliation_status`, do NOT alter `split_shares` or `orders`, and do NOT broadcast any WebSocket events. (FR-07)
  Only if `payments.status == 'pending'` does execution proceed to evaluate the branch-specific pointer guards below:

**Processing Logic — succeeded, whole-order payment (share_id IS NULL):**

Pointer guard check: `orders.current_bill_split_id IS NULL`

- **Guard passes (no split exists):** Update `payments.status = 'succeeded'`; update `orders.status = 'paid'`. Broadcast `order_paid`.
- **Guard fails (split exists — active or completed):** Update `payments.status = 'succeeded'`; set `payments.reconciliation_status = 'conflicted_overpaid'`. Do NOT mutate `orders` or `split_shares` state. Broadcast `payment_conflict_detected` to staff. (BR-09)

**Processing Logic — failed, whole-order payment (share_id IS NULL):**

Update `payments.status = 'failed'`. Return `200 OK`.

**Processing Logic — succeeded, share payment (share_id IS NOT NULL):**

Pointer guard check: `split_shares.payment_id == payments.id AND split_shares.status == 'pending' AND bill_splits.status == 'active'`

- **Guard passes (happy path):** Update `payments.status = 'succeeded'`; update `split_shares.status = 'paid'`, clear `locked_until` and `locked_by`. Run shared completion check under `bill_splits` row lock (FR-11). Broadcast `share_paid`; if all shares paid, also broadcast `order_paid`. (FR-08)
- **Guard fails — split is `cancelled`:** Update `payments.status = 'succeeded'`; set `payments.reconciliation_status = 'conflicted_cancelled_split'`. Do NOT mutate share state. Broadcast `payment_conflict_detected` to staff. (FR-08)
- **Guard fails — share is `paid` or pointer mismatch (payment_id differs):** Update `payments.status = 'succeeded'`; set `payments.reconciliation_status = 'conflicted_overpaid'`. Do NOT mutate share state. Broadcast `payment_conflict_detected` to staff. (FR-08)

**Processing Logic — failed, share payment:**

Pointer guard check: `split_shares.payment_id == payments.id AND split_shares.status == 'pending' AND bill_splits.status == 'active'`

- **Guard passes:** Update `payments.status = 'failed'`; release share: `status = 'unpaid'`, `locked_until = NULL`, `locked_by = NULL`, `payment_id = NULL`. Broadcast `share_released`. (FR-09)
- **Guard fails (any mismatch):** Update `payments.status = 'failed'`; no mutation on share state. Return `200 OK`. (FR-09)

> **Note:** The `conflicted_overpaid` (for share pointer mismatch and late whole-order payments on split orders) and `conflicted_cancelled_split` outcomes above, and the `failed`-webhook no-op case, are never surfaced as an HTTP error to any caller — they are internal reconciliation states visible only via the `payment_conflict_detected` WebSocket event to staff. See Edge Cases for example scenarios.

**Side Effects:** See processing logic above; may broadcast `share_paid`, `order_paid`, `share_released`, or `payment_conflict_detected`.

**Satisfies:** FR-07, FR-08, FR-09, FR-11

### POST /api/orders/:id/shares/:share_id/settle-cash

**Required role / Auth:** Waiter (JWT role `waiter`)

**Idempotency:** Not required — guarded atomically by share state; double-submit returns `409 share_already_paid`.

**Request:**

Path parameters:

| Name       | Type | Description                    |
| :--------- | :--- | :----------------------------- |
| `id`       | UUID | The order ID.                  |
| `share_id` | UUID | The share to settle with cash. |

Body: empty.

Validation rules (applied in strict precedence order):

1. `id` — order must exist in `orders`; if not → `404 order_not_found`.
2. `share_id` — share must exist in `split_shares`, belong to this order (`split_shares.order_id = orders.id`), AND belong to the order's current split session (`split_shares.bill_split_id = orders.current_bill_split_id`); if not → `404 share_not_found`.
3. Split active state — `orders.current_bill_split_id` must reference an `active` `bill_splits` record (`bill_splits.status = 'active'`); if not → `409 order_not_split`.
4. Atomic conditional update on `split_shares`: `WHERE status = 'unpaid' OR (status = 'pending' AND locked_until <= NOW())`. (BR-03)
   - If share is `paid` → `409 share_already_paid`.
   - If share is `pending` and `locked_until > NOW()` → `409 share_locked`.
   - (Note: Shares with `status = 'cancelled'` from past split attempts are excluded at step 2).

**Success Response — 200 OK:** `{ "share": Share, "payment_id": UUID }` — see Shared Schemas. `share.status='paid'`, `is_locked=false`, `expires_at=null`.

**Error Responses:** `404 order_not_found`, `404 share_not_found`, `409 order_not_split`, `409 share_locked`, `409 share_already_paid` — see Error Catalog for body shape and meaning.

**Side Effects:**

- Updates `split_shares`: `status = 'paid'`, `locked_until = NULL`, `locked_by = NULL`, `payment_id = <cash_payment_id>`.
- Creates one `payments` row with `provider_ref = 'CASH_STAFF_<waiter_id>_<timestamp>'`, `share_id = <share_id>`, `amount = split_shares.amount` (the share's amount at settlement time), `status = 'succeeded'` (cash is confirmed synchronously by the waiter; no webhook will ever arrive for this payment).
- Runs shared completion check under `bill_splits` row lock (FR-11): if all shares `paid` → `orders.status = 'paid'`, `bill_splits.status = 'completed'`.
- Broadcasts `share_paid`; if completion triggered, also broadcasts `order_paid`.

**Satisfies:** FR-10, FR-11

### POST /api/orders/:id/split/cancel

**Required role / Auth:** Guest (table-scoped cookie) OR Waiter (JWT role `waiter`)

**Idempotency:** Not required — guarded by step 3 (split active state check); a repeated cancellation returns `409 order_not_split`.

**Request:**

Path parameters:

| Name | Type | Description                       |
| :--- | :--- | :-------------------------------- |
| `id` | UUID | The order to cancel the split on. |

Body: empty.

Validation rules (applied in strict precedence order):

1. `id` — order must exist in `orders`; if not → `404 order_not_found`.
2. Table session authorization — if caller is a Guest (cookie session), cookie's `table_id` must match `orders.table_id`; if not → `403 table_session_mismatch`. (Waiters with JWT role `waiter` bypass table session matching).
3. Split active state — `orders.current_bill_split_id IS NULL` OR `bill_splits.status != 'active'` → `409 order_not_split`.
4. Permanent block (paid shares exist) — `COUNT(split_shares WHERE status = 'paid') > 0` → `409 split_cannot_cancel_partially_paid`.
5. Temporary block (unexpired pending shares exist) — `COUNT(split_shares WHERE status = 'pending' AND locked_until > NOW()) > 0` → `409 split_cannot_cancel_with_pending_shares`.
6. Cancellation execution — all checks pass; proceed with cancellation.

**Success Response — 200 OK:** `{ "cancelled": true, "split_id": UUID }`

**Error Responses:** `404 order_not_found`, `403 table_session_mismatch`, `409 order_not_split`, `409 split_cannot_cancel_partially_paid`, `409 split_cannot_cancel_with_pending_shares` — see Error Catalog for body shape and meaning.

**Side Effects & Concurrency:**

- The entire check-and-update sequence (validation steps 3–6 and subsequent mutations) MUST execute within a single database transaction acquiring exclusive row locks (`SELECT ... FOR UPDATE`) on the split's `split_shares` rows (or on `bill_splits`). This serializes cancellation with any concurrent `POST /shares/:id/pay` claim or `settle-cash` write: if a concurrent claim commits first, the cancel transaction observes the locked/paid share and aborts with `409 split_cannot_cancel_with_pending_shares` or `409 split_cannot_cancel_partially_paid`; if cancel acquires the lock first, the concurrent claim blocks and subsequently fails.
- Updates `bill_splits.status = 'cancelled'`.
- Updates all non-`paid` shares (including expired-pending shares) to `status = 'cancelled'`, clears `locked_until`, `locked_by`, and clears `payment_id = NULL`. The underlying `payments` row (if any) is left untouched — it may still be `pending` if the provider never responded; a late webhook for it will fail the pointer guard (share is no longer `pending`) and fall into the `conflicted_cancelled_split` path described under `POST /api/webhooks/payment`, regardless of whether `payment_id` was cleared.
- Sets `orders.current_bill_split_id = NULL`.
- Broadcasts WebSocket event `split_cancelled`.

**Satisfies:** FR-12

### GET /api/orders/:id/split

**Required role / Auth:** Guest (table-scoped cookie) OR Waiter (JWT role `waiter`)

**Idempotency:** N/A — read-only.

**Request:**

Path parameters:

| Name | Type | Description   |
| :--- | :--- | :------------ |
| `id` | UUID | The order ID. |

Validation rules (applied in strict precedence order):

1. `id` — order must exist in `orders`; if not → `404 order_not_found`.
2. Table session authorization — if caller is a Guest (cookie session), cookie's `table_id` must match `orders.table_id`; if not → `403 table_session_mismatch`. (Waiters with JWT role `waiter` bypass table session matching).

**Success Response — 200 OK** (split exists): `{ "split": Split }` — see Shared Schemas.

**Success Response — 200 OK** (no split exists on this order): `{ "split": null }`.

**Error Responses:** `404 order_not_found`, `403 table_session_mismatch` — see Error Catalog for body shape and meaning.

**Side Effects:** None.

**Satisfies:** FR-13

### GET /api/tables/:code/order

_Existing endpoint — response shape extended._

**Before:** Returned order fields without any split information.

**After:** Response includes a `"split"` field using the identical shape defined in `GET /api/orders/:id/split`. When `orders.current_bill_split_id IS NULL`, `"split": null`. When non-null, `"split"` is the full split object. No other fields of this endpoint are changed.

**Required role / Auth:** Guest (table-scoped cookie) OR Waiter (JWT role `waiter`) — unchanged from existing.

**Side Effects:** None.

**Satisfies:** FR-13

### POST /api/tables/:code/order/items _(existing — behavior change)_

_Existing endpoint — rejection added while split is active or completed._

**Before:** Accepted item additions on any open order.

**After:** If `orders.current_bill_split_id IS NOT NULL` (regardless of `bill_splits.status`), rejects with `409 order_locked_split_active`. (BR-01)

**Concurrency & Locking:** The item addition transaction MUST begin by acquiring an exclusive row lock (`SELECT ... FOR UPDATE`) on the target row in `orders` before inspecting `current_bill_split_id`. This serializes with any concurrent split initiation transaction (`POST /api/orders/:id/split`): if split creation is in flight, the item addition blocks until the split transaction commits, then reads `orders.current_bill_split_id IS NOT NULL` and is rejected with `409 order_locked_split_active` without inserting any `order_items` record.

**Error Response:** `409 order_locked_split_active` — see Error Catalog for body shape and meaning.

**Satisfies:** FR-03

### POST /api/orders/:id/discount _(existing — behavior change)_

_Existing endpoint — rejection added while split is active or completed._

**Before:** Accepted discount changes on any open order.

**After:** If `orders.current_bill_split_id IS NOT NULL`, rejects with `409 order_locked_split_active`. (BR-01)

**Concurrency & Locking:** The discount change transaction MUST begin by acquiring an exclusive row lock (`SELECT ... FOR UPDATE`) on the target row in `orders` before inspecting `current_bill_split_id`. This serializes with any concurrent split initiation transaction (`POST /api/orders/:id/split`): if split creation is in flight, the discount change blocks until the split transaction commits, then reads `orders.current_bill_split_id IS NOT NULL` and is rejected with `409 order_locked_split_active` without modifying the order's discount.

**Error Response:** `409 order_locked_split_active` — see Error Catalog for body shape and meaning.

**Satisfies:** FR-03

### POST /api/orders/:id/pay _(existing — behavior change)_

_Existing endpoint — rejection added when a split has ever been initiated._

**Before:** Created a whole-order payment for any open order.

**After:** If `orders.current_bill_split_id IS NOT NULL`, rejects with `409 order_already_split`. (BR-01)

**Validation precedence order:**

1. `id` — order must exist in `orders`; if not → `404 order_not_found`.
2. Table session authorization — cookie's `table_id` must match `orders.table_id`; if not → `403 table_session_mismatch`.
3. Existing order status check — `orders.status` must equal `'open'`; if not → `409 order_not_open`. (Existing checks take precedence: an order must first be confirmed valid and open before inspecting split state).
4. New split invariant check (BR-01) — `orders.current_bill_split_id` must be `NULL`; if not `NULL` (split is active or completed) → `409 order_already_split`.

**Error Response:** `409 order_already_split` — see Error Catalog for body shape and meaning.

**Satisfies:** FR-03

## Data

### Tables Accessed

| Table          | Read / Write | Notes                                                                                  |
| :------------- | :----------- | :------------------------------------------------------------------------------------- |
| `orders`       | Read, Write  | Read for validation; written to set/clear `current_bill_split_id` and update `status`. |
| `tables`       | Read         | Read by existing auth layer to resolve cookie → `table_id`.                            |
| `order_items`  | Read         | Read to compute `total` for arithmetic validation.                                     |
| `bill_splits`  | Read, Write  | Primary split-session entity; new table.                                               |
| `split_shares` | Read, Write  | Per-share state machine; new table.                                                    |
| `payments`     | Read, Write  | Extended with `share_id`, `reconciliation_status`, `idempotency_key`.                  |

### Schema Changes

| Table                        | Change                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| :--------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `orders`                     | Add column `current_bill_split_id UUID NULL REFERENCES bill_splits(id)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| `payments`                   | Add column `share_id UUID NULL REFERENCES split_shares(id)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| `payments`                   | Add column `reconciliation_status VARCHAR NULL` (values: `'conflicted_overpaid'` \| `'conflicted_cancelled_split'` \| `NULL`)                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `payments`                   | Add column `idempotency_key VARCHAR(64) NULL`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `payments`                   | Add unique constraint `UNIQUE (share_id, idempotency_key)`                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| _(new table)_ `bill_splits`  | `id UUID PRIMARY KEY`, `order_id UUID NOT NULL REFERENCES orders(id)`, `attempt_no INT NOT NULL`, `split_count INT NOT NULL`, `status VARCHAR NOT NULL DEFAULT 'active'` (`'active'` \| `'completed'` \| `'cancelled'`), `created_by VARCHAR NOT NULL` (format: `'guest:<session_id>'` \| `'staff:<waiter_id>'`), `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`                                                                                                                                                                                              |
| _(new table)_ `split_shares` | `id UUID PRIMARY KEY`, `bill_split_id UUID NOT NULL REFERENCES bill_splits(id)`, `order_id UUID NOT NULL REFERENCES orders(id)`, `share_index INT NOT NULL`, `amount INT NOT NULL`, `status VARCHAR NOT NULL DEFAULT 'unpaid'` (`'unpaid'` \| `'pending'` \| `'paid'` \| `'cancelled'`), `locked_until TIMESTAMPTZ NULL`, `locked_by VARCHAR NULL` (format: `'guest:<session_id>'` \| `'staff:<waiter_id>'`), `payment_id UUID NULL REFERENCES payments(id)`, `created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()`, `updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()` |

### State Transitions

```mermaid
stateDiagram-v2
    [*] --> unpaid : share created
    unpaid --> pending : atomic claim (POST /shares/:id/pay)
    pending --> pending : atomic re-claim (only if lock expired)
    pending --> unpaid : webhook failed (pointer guard passes)
    pending --> paid : webhook succeeded (pointer guard passes) OR cash settle (only if lock expired)
    unpaid --> paid : cash settle (waiter)
    unpaid --> cancelled : split cancelled
    pending --> cancelled : split cancelled (only if lock expired)
    paid --> paid : terminal — no further transitions
    cancelled --> cancelled : terminal — no further transitions
```

> **Note on Lazy Expiry:** Lock expiration (`locked_until <= NOW()`) does NOT execute a background cron job or explicit DB transition from `pending` to `unpaid`. An expired share remains `status = 'pending'` in the database until a caller re-claims it (transitioning `pending --> pending` with a fresh 10-minute lock) or a waiter settles it (transitioning `pending --> paid`).

### Invariants

- **BR-01:** `orders.current_bill_split_id IS NOT NULL` MUST block `POST /api/tables/:code/order/items`, `POST /api/orders/:id/discount`, `POST /api/orders/:id/pay`, and initiating another split via `POST /api/orders/:id/split` regardless of `bill_splits.status` (active or completed).
- **BR-02:** For any split, every share's `amount` MUST be at least 1,000 VND, enforced by requiring `floor(total / N) ≥ 1000` before creating the split.
- **BR-03:** Any write that transitions a share out of `unpaid` or expired-`pending` MUST use an atomic conditional update `WHERE status = 'unpaid' OR (status = 'pending' AND locked_until <= NOW())`, preventing two concurrent callers from claiming the same share.
- **BR-04:** The sum of all share amounts in a split MUST equal `orders.total` exactly: shares 1–N−1 receive `floor(total/N)` VND each; share N receives `total − (N−1) × floor(total/N)` VND.
- **BR-05:** `locked_by` and raw session IDs MUST NOT be exposed in any API response; only the computed `is_locked` boolean and `expires_at` timestamp are returned to clients.
- **BR-06:** A `succeeded` webhook MUST NOT mutate `split_shares` state unless `split_shares.payment_id == payments.id AND split_shares.status == 'pending' AND bill_splits.status == 'active'`.
- **BR-07:** A `failed` webhook MUST NOT release a share to `unpaid` unless `split_shares.payment_id == payments.id AND split_shares.status == 'pending' AND bill_splits.status == 'active'`.
- **BR-08:** `orders.current_bill_split_id` MUST remain set (not set to `NULL`) when `bill_splits.status = 'completed'`; it is only cleared to `NULL` when `bill_splits.status = 'cancelled'`.
- **BR-09:** A split session MUST NOT be initiated while a whole-order payment (`share_id IS NULL` and `status = 'pending'`) is pending on the order. Furthermore, any `succeeded` webhook for a whole-order payment arriving while `orders.current_bill_split_id IS NOT NULL` MUST NOT mutate order or split state, and MUST be recorded as `conflicted_overpaid` with a `payment_conflict_detected` WebSocket broadcast to staff.

## Edge Cases

- **Split initiation validation boundaries:** Rejects with `400 invalid_split_count` if `split_count` $\notin [2, 20]$, `400 order_below_split_minimum` if $\lfloor\text{total} / N\rfloor < 1000$ (e.g. empty order / zero total), `409 order_not_open` if order is closed/paid, or `409 order_already_split` if `orders.current_bill_split_id IS NOT NULL`.
- **Whole-order payment conflicts:** `POST /split` rejects with `409 whole_order_payment_pending` if a whole-order payment is pending (step 5). If a whole-order payment was pending and a `succeeded` webhook arrives while `orders.current_bill_split_id IS NOT NULL`, the webhook pointer guard marks it `conflicted_overpaid` and broadcasts `payment_conflict_detected` without mutating order/split state (BR-09). If the payment was already in a terminal state (`succeeded` or `failed`), step 0 terminal-state idempotency guard returns `200 OK` with no state change.
- **Pointer guard & reconciliation conflicts:** A `succeeded` webhook whose `payment_id` does not match the active share pointer (caused by expired lock re-claim, split cancellation, or stale delivery) never mutates share or order state; it transitions payment to `succeeded`, records `payments.reconciliation_status = 'conflicted_overpaid'` (or `'conflicted_cancelled_split'`), and broadcasts `payment_conflict_detected` to staff for manual reconciliation (BR-06).
- **Payment failure & lock release:** A `failed` webhook releases a pending share back to `unpaid` if the pointer guard passes (BR-07); if the pointer guard fails, share state is untouched. If a guest retries `POST /shares/:id/pay` after payment failure, idempotency replay is skipped (step 6), acquiring a fresh lock and generating a new active `payment_url`.
- **Idempotency replay behavior:** Double-clicks or network retries on `POST /shares/:id/pay` with the same `Idempotency-Key` replay the existing `payment_url` (`200 OK`) on active splits, or payment receipt on completed splits; if the split was cancelled, replay is rejected with `409 order_not_split`. Duplicate webhook deliveries with the same `provider_ref` return `200 OK` idempotently without state mutation.
- **Split cancellation guards:** `POST /split/cancel` is permanently blocked (`409 split_cannot_cancel_partially_paid`) if any share is `paid`. Unexpired pending shares block cancellation (`409 split_cannot_cancel_with_pending_shares`), whereas expired pending shares (`locked_until <= NOW()`) do not block and are cancelled along with unpaid shares.
- **Authorization & stale resource boundaries:** Requests with mismatched table cookies reject with `403 table_session_mismatch`. Requests targeting shares from previous cancelled split attempts reject with `404 share_not_found`.
- **Concurrent item/discount mutation during split initiation:** `SELECT ... FOR UPDATE` on `orders` serializes mutations; concurrent item additions or discount adjustments block until split creation commits, then immediately reject with `409 order_locked_split_active` (BR-01).
- **Concurrent completion of final shares:** When the last two shares settle concurrently (e.g. online webhook + waiter cash-settle), both serialize under `SELECT ... FOR UPDATE` on `bill_splits`, ensuring exactly one transaction triggers `orders.status = 'paid'` and broadcasts `order_paid` (FR-11).

## Acceptance Criteria

### AC-01: Split initiation & arithmetic rounding

```gherkin
Given order `ord_01` has total 100,000 VND, status 'open', table T07, and current_bill_split_id IS NULL
When a Guest at table T07 sends POST /api/orders/ord_01/split with { "split_count": 3 }
Then the response is 201 Created with split.status='active', split.split_count=3
And split.shares contains 3 shares:
  | share_index | amount | status |
  | 1           | 33333  | unpaid |
  | 2           | 33333  | unpaid |
  | 3           | 33334  | unpaid |
And the sum of share amounts equals 100,000 VND exactly
And a split_created WebSocket event is broadcast
```

**Satisfies:** FR-01, FR-02

### AC-02: Minimum share amount rejection

```gherkin
Given order `ord_02` has total 5,000 VND, status 'open', and no existing split
When a Guest sends POST /api/orders/ord_02/split with { "split_count": 6 }
Then the response is 400 Bad Request with error='order_below_split_minimum' (floor(5000/6) = 833 < 1000)
And no bill_splits or split_shares records are created
```

**Satisfies:** FR-01

### AC-03: Order mutation blocked while split active

```gherkin
Given order `ord_03` has an active split (current_bill_split_id IS NOT NULL)
When a Waiter sends POST /api/tables/T07/order/items to add an item
Then the response is 409 Conflict with error='order_locked_split_active'
And no order_items row is inserted
When a Guest sends POST /api/orders/ord_03/pay
Then the response is 409 Conflict with error='order_already_split'
```

**Satisfies:** FR-01, FR-03

### AC-04: Atomic share claim & concurrent claim collision

```gherkin
Given split `spl_01` is active on order `ord_04`, and share `sh_01` has status='unpaid'
When Guest A sends POST /api/orders/ord_04/shares/sh_01/pay with Idempotency-Key: key-A
Then the response is 201 Created with non-empty payment_url, share.status='pending', share.is_locked=true
And a share_locked WebSocket event is broadcast
When Guest B concurrently sends POST /api/orders/ord_04/shares/sh_01/pay with Idempotency-Key: key-B
Then the response is 409 Conflict with error='share_locked'
And no payments row is created for Guest B
```

**Satisfies:** FR-04, FR-05

### AC-05: Lazy expiry re-claims abandoned share

```gherkin
Given share `sh_02` is pending with locked_until 2 minutes in the past
When Guest B sends POST /api/orders/ord_04/shares/sh_02/pay with Idempotency-Key: key-B2
Then the response is 201 Created with a new payment_url and payments record
And split_shares.sh_02.payment_id points to Guest B's new payment_id
And share.is_locked=true with expires_at set to 10 minutes from now
```

**Satisfies:** FR-05

### AC-06: Share payment idempotency replay & missing header validation

```gherkin
Given share `sh_01` is pending with payment `pay_01` created via Idempotency-Key: key-A
When Guest A sends POST /api/orders/ord_04/shares/sh_01/pay without the Idempotency-Key header
Then the response is 400 Bad Request with error='missing_idempotency_key'
When Guest A resends POST /api/orders/ord_04/shares/sh_01/pay with Idempotency-Key: key-A
Then the response is 200 OK replaying the existing payment_url from pay_01 without creating a new payment
When the split was cancelled and Guest A resends POST /api/orders/ord_04/shares/sh_01/pay with Idempotency-Key: key-A
Then the response is 409 Conflict with error='order_not_split'
```

**Satisfies:** FR-04, FR-06, FR-12

### AC-07: Webhook payment settlement & stale pointer conflict

```gherkin
Given share `sh_01` has status='pending', payment_id='pay_01', and split status='active'
When Payment Provider sends POST /api/webhooks/payment with { "provider_ref": "<pay_01_ref>", "status": "succeeded" }
Then split_shares.sh_01.status becomes 'paid', locked_until and locked_by are cleared
And payments.pay_01.status = 'succeeded'
And a share_paid WebSocket event is broadcast
When Payment Provider subsequently sends POST /api/webhooks/payment for stale payment pay_old with status='succeeded' where split_shares pointer does not match pay_old
Then payments.pay_old.status = 'succeeded' and payments.pay_old.reconciliation_status = 'conflicted_overpaid'
And split_shares.sh_01 status remains 'paid'
And a payment_conflict_detected WebSocket event is broadcast to staff
```

**Satisfies:** FR-07, FR-08

### AC-08: Webhook failure releases share to unpaid

```gherkin
Given share `sh_03` has status='pending', payment_id='pay_03', and split status='active'
When Payment Provider sends POST /api/webhooks/payment with { "provider_ref": "<pay_03_ref>", "status": "failed" }
Then payments.pay_03.status = 'failed'
And split_shares.sh_03.status becomes 'unpaid', locked_until=NULL, locked_by=NULL, payment_id=NULL
And a share_released WebSocket event is broadcast
```

**Satisfies:** FR-09

### AC-09: Waiter cash settlement & unexpired lock guard

```gherkin
Given split `spl_02` has share `sh_04` status='pending' with locked_until 5 minutes in future, and share `sh_05` status='unpaid'
When a Waiter sends POST /api/orders/ord_05/shares/sh_04/settle-cash
Then the response is 409 Conflict with error='share_locked'
And share `sh_04` remains status='pending'
When the Waiter sends POST /api/orders/ord_05/shares/sh_05/settle-cash (the final unpaid share)
Then the response is 200 OK with share.status='paid'
And orders.status becomes 'paid', bill_splits.status becomes 'completed'
And both share_paid and order_paid WebSocket events are broadcast
```

**Satisfies:** FR-10, FR-11

### AC-10: Split cancellation rules

```gherkin
Given split `spl_03` has share `sh_06` status='paid' and share `sh_07` status='unpaid'
When a Guest sends POST /api/orders/ord_06/split/cancel
Then the response is 409 Conflict with error='split_cannot_cancel_partially_paid'
Given split `spl_04` has share `sh_08` status='unpaid' and share `sh_09` status='pending' with locked_until in the past
When a Waiter sends POST /api/orders/ord_07/split/cancel
Then the response is 200 OK with { "cancelled": true, "split_id": "spl_04" }
And bill_splits.status becomes 'cancelled', all shares become 'cancelled', orders.current_bill_split_id = NULL
And a split_cancelled WebSocket event is broadcast
```

**Satisfies:** FR-12

### AC-11: Split state querying via GET & privacy preservation

```gherkin
Given split `spl_05` has share 1 paid (50,000 VND), share 2 pending (50,000 VND, expires in 5 min), and share 3 unpaid (50,000 VND)
When a Guest sends GET /api/orders/ord_08/split
Then the response is 200 OK with paid_amount=50000, remaining_amount=100000
And share 2 has is_locked=true and non-null expires_at
And share 3 has is_locked=false and expires_at=null
And locked_by is omitted from the entire response
```

**Satisfies:** FR-13

### AC-12: Duplicate webhook delivery idempotency

```gherkin
Given payments.pay_01 has status='succeeded'
When Payment Provider delivers POST /api/webhooks/payment for pay_01 with status='succeeded' a second time
Then the response is 200 OK with { "received": true }
And no state in split_shares or bill_splits is updated
```

**Satisfies:** FR-07

### AC-13: Table session authorization failure

```gherkin
Given order `ord_09` belongs to table T07
When a Guest with session cookie scoped to table T08 sends POST /api/orders/ord_09/shares/sh_01/pay with Idempotency-Key: key-X
Then the response is 403 Forbidden with error='table_session_mismatch'
And share `sh_01` state is unchanged and no payment record is created
```

**Satisfies:** FR-04

### AC-14: Stale share from cancelled split rejected with 404

```gherkin
Given order `ord_10` had split attempt 1 with share `sh_old` cancelled, and attempt 2 is currently active
When a Guest sends POST /api/orders/ord_10/shares/sh_old/pay with Idempotency-Key: key-stale
Then the response is 404 Not Found with error='share_not_found'
And share `sh_old` remains status='cancelled'
```

**Satisfies:** FR-04

### AC-15: Concurrent completion of last two shares serialized by bill_splits lock

```gherkin
Given order `ord_11` has split `spl_06` with 2 remaining unpaid shares `sh_10` and `sh_11`
When a payment webhook marks `sh_10` as paid in transaction A
And a Waiter concurrently settles `sh_11` via cash in transaction B
Then both transactions execute their completion check under SELECT ... FOR UPDATE on bill_splits
And the second transaction waits for the first transaction to commit
And upon completion, both shares have status='paid', orders.status='paid', bill_splits.status='completed'
And WebSocket event order_paid is broadcast exactly once
```

**Satisfies:** FR-11

### AC-16: Pending whole-order payment blocks split initiation & terminal webhook idempotency

```gherkin
Given order `ord_12` has status 'open', total 150,000 VND, and a pending whole-order payment `pay_whole` (share_id IS NULL)
When a Guest sends POST /api/orders/ord_12/split with { "split_count": 3 }
Then the response is 409 Conflict with error='whole_order_payment_pending'
And orders.current_bill_split_id remains NULL and no split records are created
Given pay_whole previously transitioned to status='failed', and a split was subsequently created
When Payment Provider delivers a late POST /api/webhooks/payment for pay_whole with status='succeeded'
Then the response is 200 OK with { "received": true }
And payments.pay_whole.status remains 'failed' and reconciliation_status remains NULL
And orders.status remains 'open', the active split remains 'active', and no WebSocket event is broadcast
```

**Satisfies:** FR-01, FR-07

## Constraints

- **No external service dependencies:** Reuses existing PostgreSQL database, payment provider integration, and WebSocket infrastructure without introducing additional third-party dependencies or distributed caching layers.
- **Audit trail monotonicity:** The `attempt_no` counter on `bill_splits` is calculated as `COALESCE(MAX(attempt_no), 0) + 1` scoped to the `order_id`, maintaining a strict audit sequence across cancel/retry cycles.
- **Additive schema compatibility:** The extension to `GET /api/tables/:code/order` is strictly additive (`split: Split | null`), ensuring full backward compatibility with existing clients.
- **Manual reconciliation boundary:** `payments.reconciliation_status` serves as an audit signal and staff dashboard alert only; no automated refunds or ledger reversals are executed by the system.
