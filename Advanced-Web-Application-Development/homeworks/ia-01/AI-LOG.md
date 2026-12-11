# AI-LOG.md

## 2026-10-11 — Context Priming for Split Bill Feature Spec

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Prime context and analyze system brief and rubric for split bill feature before grilling.
Kept: Complete five-level context summary, analysis of current system architecture, rubric constraints, and decision tree gaps.
Changed: none — first analysis.
Rejected: none.
By hand: Prompt provided by user with file references.
```

## 2026-10-11 — Grilling Round 1 for Split Bill Feature

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Deep domain analysis and execution of Grilling Round 1 with optimal defaults.
Kept: Round 1 questions covering split strategy, permissions, order mutability, pending lock TTL, contract design, and rounding arithmetic; initialized GRILLING.md.
Changed: none.
Rejected: none.
By hand: Prompt provided by user with domain guidance.
```

## 2026-10-11 — Grilling Round 2 for Split Bill Feature

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Deep domain shaping decisions covering Data Model, API contracts, Webhook idempotency, Concurrency locking, 5 Thin Places, and Non-goals.
Kept: Round 1 finalized decisions recorded in GRILLING.md; Round 2 detailed questions and optimal recommendations formulated.
Changed: none.
Rejected: none.
By hand: Confirmation of Round 1 from user.
```

## 2026-10-11 — Address Grilling Review Findings & Refine GRILLING.md

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Review and resolve 11 findings (F-01 to F-11), refine all decisions, and update GRILLING.md.
Kept: Complete architectural resolutions for webhook overpayment reconciliation, arithmetic limit formula, splits session versioning, staff cash settlement, anonymous claim-on-pay, granular WebSockets, and snake_case error codes.
Changed: Updated decisions #2, #3, #4, #6, #7, #8, #9, #10, #11, #12 in GRILLING.md.
Rejected: none.
By hand: Review findings (F-01 to F-11) provided by user.
```

## 2026-10-11 — Resolve Edge Cases F-12 to F-17 & Finalize GRILLING.md

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Resolve findings F-12 to F-17, close pending lock cancel loophole, define normal completion transitions, settle-cash preconditions, and conflict WebSocket events.
Kept: Complete edge-case resolutions and updated GRILLING.md with all 17 findings fully addressed.
Changed: Updated decisions #5, #6, #7, #8, #10, #11, #12, #14 in GRILLING.md.
Rejected: none.
By hand: Review findings (F-12 to F-17) provided by user.
```

## 2026-10-11 — Resolve Findings F-18 to F-20 & Refine Mutex and Precedence

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Resolve findings F-18 to F-20, remove ungrounded assumptions on legacy system status checks, rename current_bill_split_id, and establish strict cancel precedence.
Kept: Self-contained split mutex lasting until order close, renamed current_bill_split_id with explicit semantics, strict cancel check precedence (paid before pending), updated GRILLING.md.
Changed: Updated decisions #5, #6, #7, #12 in GRILLING.md.
Rejected: none.
By hand: Review findings (F-18 to F-20) provided by user.
```

## 2026-10-11 — Resolve Finding F-21 & Guard Webhook Failure Branch

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Resolve finding F-21 by guarding webhook failure branch with payment pointer matching and state protection.
Kept: Symmetric webhook guard ensuring failed webhooks only release pending shares when matching active payment pointer; updated decisions #9 and #10 in GRILLING.md.
Changed: Updated decisions #9, #10 in GRILLING.md.
Rejected: none.
By hand: Review finding F-21 provided by user.
```

## 2026-10-11 — Resolve Findings F-22 to F-25 & Implement Network Idempotency

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Resolve findings F-22 to F-25: lazy TTL expiration on atomic claim, unified mutex on legacy /pay, atomic conditional update invariant against double-submit, and Idempotency-Key support on share payments for network retries.
Kept: Unified mutex invariant condition, lazy TTL claim query, data-level atomic invariant statement, and Idempotency-Key header on POST /shares/:share_id/pay with UNIQUE(share_id, idempotency_key); updated GRILLING.md.
Changed: Updated decisions #5, #6, #9, #13 in GRILLING.md.
Rejected: none.
By hand: Review findings (F-22 to F-25) provided by user.
```

## 2026-10-11 — Resolve Findings F-26 to F-28 & Harmonize Lazy Expiry

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Resolve findings F-26 to F-28: inherit lazy-expiry in settle-cash atomic condition, restrict cancel pending count to active unexpired locks, and clarify idempotency key fallback wording.
Kept: Unified atomic condition in settle-cash, active-only pending check in cancel precedence, refined idempotency fallback wording in GRILLING.md.
Changed: Updated decisions #7, #8, #9 in GRILLING.md.
Rejected: none.
By hand: Review findings (F-26 to F-28) provided by user.
```

## 2026-10-11 — Resolve Findings F-29 to F-31 & Unify Order Completion

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Resolve findings F-29 to F-31: symmetric pointer guard on webhook succeeded branch, step 0 validation on /split/cancel, and shared completion check across webhook and staff cash settle.
Kept: Symmetric pointer guard preventing stale payment overwrite on succeeded webhooks, order_not_split precondition on cancel, shared completion check ensuring 100% paid orders complete consistently via cash or online; updated GRILLING.md.
Changed: Updated decisions #7, #8, #10, #13 in GRILLING.md.
Rejected: none.
By hand: Review findings (F-29 to F-31) provided by user.
```

## 2026-10-11 — Resolve Findings F-32 to F-35 & Formalize Read and Initiate Contracts

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Resolve findings F-32 to F-35: restore Read Contract (GET /order and GET /split), formalize Initiate Split Contract (POST /split) with correct validation precedence and unified mutex check; apply localized edits per AGENTS.md.
Kept: Decisions #15 and #16 in GRILLING.md with standardized read payload, dual auth, strict validation precedence (order_not_found before session check), and unified order_already_split condition.
Changed: Added Decisions #15, #16 and updated metadata in GRILLING.md using surgical localized edits.
Rejected: none.
By hand: Review findings (F-32 to F-35) provided by user.
```

## 2026-10-11 — Resolve Finding F-36 & Guard Split Initiation against Closed Orders

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Resolve finding F-36 by adding order status check (orders.status == 'open') to POST /orders/:id/split validation precedence and standardizing 409 order_not_open error code.
Kept: Strict 6-step validation precedence in Decision #16 checking orders.status != 'open' immediately after order existence, and added 409 order_not_open to Decision #12 error shapes in GRILLING.md.
Changed: Updated Decisions #12, #16 and header metadata in GRILLING.md using surgical localized edits.
Rejected: none.
By hand: Review finding F-36 provided by user.
```

## 2026-10-11 — Draft Split Bill Feature Specification (spec.md)

```
Tool: Claude Sonnet 4.6 (Thinking) (Antigravity)
Asked for: Create a complete, detailed, and optimized feature specification in English for the split bill feature based on finalized GRILLING.md (Decisions #1–#16, Findings F-01–F-36).
Kept: Implementation-ready spec.md following spec-writing template covering Goal, Scope, Actors, FR-01–FR-14, happy-path Flow, 8 Contract endpoint definitions with complete JSON schemas, Data schema additions, Invariants BR-01–BR-08, 12 Edge Cases, Errors table, AC-01–AC-16 in Gherkin with concrete values, and Constraints.
Changed: none — initial full draft.
Rejected: none.
By hand: Prompt with /spec-writing slash command and requirement to sync with GRILLING.md.
```

## 2026-10-11 — Resolve Spec Findings F-37 to F-39 & Harmonize Idempotency & Auth

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Resolve findings F-37 to F-39: strictly enforce Required Idempotency-Key header on share pay, correct edge case validation precedence on completed orders, and add table_session_mismatch validation rules across all table-scoped endpoints.
Kept: Updated spec.md and GRILLING.md with synchronized Required Idempotency-Key (with 400 error shapes), rectified edge case behavior (409 order_not_open before order_already_split), and added explicit table_session_mismatch checks and tests (AC-17, AC-18).
Changed: Updated spec.md (FR-06, Contract, Data, Edge cases, Errors, Acceptance criteria) and GRILLING.md (Decisions #7, #9, #12, #15) using surgical localized edits.
Rejected: none.
By hand: Review feedback (F-37 to F-39) provided by user.
```

## 2026-10-11 — Refactor spec.md to Shared Schemas & Central Error Catalog

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Refactor spec.md to eliminate repetitive JSON schema definitions (Share, Split) and redundant error response blocks, reducing document length while preserving all functional logic, validation rule precedence, invariants, and acceptance criteria.
Kept: Central Shared Schemas (Share, Split) and unified 15-code Error Catalog under ## Contract; refactored responses across POST /split, POST /pay, POST /settle-cash, POST /split/cancel, GET /split, and modified existing endpoints (items, discount, legacy pay) to reference them; preserved ## Errors condition-to-outcome table; reduced file length by >250 lines (1,000 to 748 lines).
Changed: Replaced verbose JSON schemas and duplicate error JSON envelopes in spec.md with references to Shared Schemas and Error Catalog using surgical localized chunk replacements.
Rejected: none.
By hand: Architectural refactoring guidance and review feedback provided by user.
```

## 2026-10-11 — Remove Redundant Errors Section & Relocate Webhook Reconciliation Note

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Remove the redundant ## Errors table duplicated against the central Error Catalog, and relocate webhook conflict outcome explanations to a Note under the webhook endpoint's Processing Logic.
Kept: Cleaned spec.md by removing the ## Errors section completely; added an explanatory Note to POST /api/webhooks/payment clarifying internal reconciliation outcomes (conflicted_overpaid, conflicted_cancelled_split, failed no-op) as WebSocket events to staff rather than HTTP client errors; reduced spec.md length to 726 lines.
Changed: Deleted ## Errors section and updated POST /api/webhooks/payment in spec.md using surgical chunk edits.
Rejected: none.
By hand: Review feedback identifying duplicated Errors table and webhook outcome placement.
```

## 2026-10-11 — Fix Citation and Precedence References in spec.md

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Correct citation in step 4 validation of POST /orders/:id/split to accurately reference expanded BR-01, and resolve the invalid "step-0" reference in cancel endpoint idempotency description.
Kept: Expanded invariant BR-01 and requirement FR-03 in spec.md (and synchronized Decision #5 in GRILLING.md) to explicitly include blocking POST /orders/:id/split under the unified mutex invariant; updated cancel endpoint idempotency description to reference step 3 (split active state check); corrected cancel precedence step reference in Edge Cases from step 2 to step 5.
Changed: Updated spec.md (FR-03, Contract, Invariants, Edge Cases) and GRILLING.md (Decision #5) via surgical chunk edits.
Rejected: none.
By hand: Review feedback identifying citation mismatch at POST /split and nonexistent step-0 at cancel endpoint.
```

## 2026-10-11 — Standardize WebSocket Schemas, Concurrency Row Locks & Active Split Membership

```
Tool: Gemini 3.8 Flash (High) (Antigravity)
Asked for: Add explicit WebSocket event schemas, unify validation precedence order across all endpoints, prevent split initiation race condition with row-locking transaction, enforce share membership to active split (bill_split_id = current_bill_split_id), and explicitly define total as post-discount amount.
Kept: Added WebSocket Event Schemas table covering all 7 events; moved table session auth check to step 2 in POST /split for strict consistency; added row-lock transaction requirement (SELECT ... FOR UPDATE) and AC-19 for concurrent item additions; enforced split_shares.bill_split_id = orders.current_bill_split_id in step 2 of POST /pay and settle-cash; added Edge Case and AC-20 for stale shares from cancelled splits; explicitly defined total as post-discount payable amount in FR-02 and Global Standards Applied; synchronized GRILLING.md Decisions #8, #9, #16.
Changed: Updated spec.md (FR-02, Contract, Edge Cases, Acceptance Criteria, Constraints) and GRILLING.md (Decisions #8, #9, #16) using surgical chunk replacements.
Rejected: none.
By hand: Review feedback identifying WebSocket schemas gap, auth precedence order, split-creation race condition, and implementer edge cases for stale shares and discount totals.
```

## 2026-10-11 — Resolve Concurrency Races, Whole-Order Conflicts & Payment Replay Logic

```
Tool: Claude Sonnet 4.6 (Thinking) (Antigravity)
Asked for: Resolve review findings: populate amount and synchronous provider_ref on payments creation; serialize shared completion check under bill_splits row lock to prevent race condition between concurrent final shares; serialize cancel transaction with split_shares row locks; fix replay step 6 on POST /pay to skip failed payments and allow fresh checkout; define created_by/locked_by prefix formats; fix state diagram cash-settle condition; and add whole-order pending payment guard to split initiation (BR-09, AC-25, AC-26).
Kept: Updated spec.md with synchronous provider_ref and amount population; added bill_splits exclusive row lock on shared completion check; added split_shares row lock on cancellation; updated step 6 of POST /shares/:id/pay to skip replay if payment failed; clarified guest:/staff: prefix formats; added step 5 whole-order pending guard on POST /split, error 409 whole_order_payment_pending, invariant BR-09, and AC-25/AC-26.
Changed: Updated spec.md (Contract, State Transitions, Invariants, Edge Cases, Acceptance Criteria, Constraints) via surgical chunk edits.
Rejected: none.
By hand: Concurrency race analysis, implementer review findings, and edge case specifications provided by user.
```

## 2026-10-11 — Compress and Streamline spec.md Presentation

```
Tool: Claude Sonnet 4.6 (Thinking) (Antigravity)
Asked for: Compress spec.md to eliminate repetitive prose, duplicate clarifications, and bloated sections without modifying any functional rules, invariants (BR-01–BR-09), validation precedence, error codes, or testability.
Kept: Condensed Flow to 8 sequential steps; removed redundant Clarification prose blocks from endpoint contracts; compressed Edge Cases from 18 stories to 9 technical boundary rules; consolidated 26 Acceptance Criteria into 16 runnable Gherkin scenarios (AC-01–AC-16) covering all functional groups; condensed Constraints to 4 non-redundant system-wide properties; reduced spec.md length from ~900 to 767 lines.
Changed: Applied surgical localized chunk replacements to spec.md (Flow, POST /pay contract, Edge Cases, Acceptance Criteria, Constraints).
Rejected: none.
By hand: Compression principles, AC grouping requirements, and review guidance provided by user.
```
