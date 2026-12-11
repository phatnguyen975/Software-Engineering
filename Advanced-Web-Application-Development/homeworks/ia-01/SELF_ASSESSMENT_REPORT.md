# Self-assessment — IA#1

**Submitted by:** `23127449` — Nguyễn Tấn Phát

**Total I claim:** 100/100

| Criterion                | Max | I claim | Evidence                                                                                                                                                                                                                                        |
| ------------------------ | --- | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Contract                 | 35  | 35      | spec.md §Contract — 7 endpoints (3 new, 3 modified-existing with explicit Before/After, 1 webhook extension), each with concrete request/response payloads, status codes, and an Error Catalog of 16 named error codes shared across endpoints. |
| Acceptance criteria      | 35  | 35      | spec.md §Acceptance Criteria — AC-01 to AC-16, each in Given/When/Then with concrete values (amounts, counts, timestamps). Covers split arithmetic (AC-01/02), ≥3 failure paths, ≥4 concurrency/duplicate cases (AC-05/07/12/15/16).            |
| Edge cases and non-goals | 30  | 30      | spec.md §Edge Cases covers all 5 thin places (empty state, partial failure, permissions, concurrency & duplicates, limits) with concrete handling; §Out of Scope lists 6 explicit non-goals.                                                    |

### What I did not manage

The spec is longer than the "one page" guidance in the rubric (~780 lines). The content is not padding — most of the length comes from resolving genuine ambiguities found during an extensive AI-assisted "grilling" pass before writing (documented in `GRILLING.md`, not part of this submission) and from fixing a real race condition (a pending whole-order `POST /pay` left unblocked against a concurrent `POST /split`) that was only caught in a later review round. I did not find a way to cut it back to one page without removing content that directly earns Contract/Acceptance-criteria/Edge-case points, so I kept correctness over brevity.

Separately, a few Functional Requirements and endpoint "Side Effects" sections state an implementation mechanism directly (`SELECT ... FOR UPDATE` row locking) rather than only the observable behavior a client would see. This makes the concurrency guarantees unambiguous for grading, but it blurs the usual line between "contract" (interface) and "implementation detail" — a stricter reading could call this over-specified rather than purely behavioral.

### What I would do differently

I would run the "read it as the implementer" review (the one described in the rubric, using a fresh AI session with only the brief + spec) earlier in the process, before iterating so many times on `GRILLING.md`. Several of the inconsistencies I found and fixed late (e.g. a validation step that could never be reached because an earlier step already short-circuited it) would have surfaced sooner from a single fresh read than from repeatedly re-grilling my own prior decisions.
