# Phase 4 R7 adjudication

- **Date:** 2026-07-13
- **Reviewed portable fingerprint:** `5f2f1166289e4c9bd274fad4e51e0e549d66fb2ea8276015c3db5e42fc017aee`
- **Initial disposition fingerprint:** `1d4e3b5f73785d2b8e79a5942565f7ed7c3409d172baf78e8b326ef03666970c`
- **Disposition fingerprint after the first trace repair:** `a982748c713315287a6e35d0418cc86ba05b43bc38a1299714faf1c0a75f4f33`
- **R7 gate result:** fail; one major remained until a portable repair, so R7 cannot be the final generation

## Complete finding adjudication

| Finding | Decision | Rationale | Owner and required correction | Trace/disposition effect |
|---|---|---|---|---|
| `R7-FWD-M01` — P-provenance-records-22 repeats “authority = designation + freshness” | **Accepted; fixed before the consistency verdict** | The note conflicted with the approved descriptive-truth/normative-authority split even though the portable target was already correct. | `_provenance/inventory/DISPOSITION.md`, P-provenance-records-22: retain the lock/unlock and typography invariant, state that the source formula is corrected rather than carried. | Note only; status, target, counts, and portable files unchanged. Both trace tracks became due for recheck. |
| `R7-MAJ-01` — solo high-stakes review-independence branch unreachable | **Accepted** | A duty trigger nested under delegated-only existence cannot activate in solo work. The sole-operator exception proved that high-stakes solo review was intended to be reachable. | `portable/PRINCIPLES.md § The Conduct Envelope`: give risk-selected review independence its own existence condition covering delegation or high-stakes certification, including solo work. `portable/START.md § What Applies To You Today`: add the direct high-stakes certification route. | P-agent-conduct-04 remains at the same portable H2 and disposition; no category change. Portable edit invalidates all R7 track verdicts as final evidence. |
| `R7-MIN-01` — no whole-corpus reading exception | **Accepted** | A route/consistency/self-application audit can require all five files, so the ordinary task-loading prohibition was overbroad. | `portable/START.md § Reading Order`: scope selective loading to ordinary task use and name the declared whole-corpus audit exception; add its triage route. | No inventory disposition moves. Portable edit invalidates the R7 fingerprint. |
| `R7-MIN-02` — general audit output points to a delegated-only owner | **Accepted** | Solo audit outputs need a live general content owner. The existing A8 existence condition is already general, while the cited envelope rule is conditional on delegation. | `portable/METABOLISM.md § Rule Audit`: make A8 own the general structured-provenance/caveat contract. `portable/PRINCIPLES.md § The Conduct Envelope`: make the delegated rule add cross-actor fields to A8. | P-verification-evidence-11 and P-provenance-records-25 move their primary target from PRINCIPLES.md § The Conduct Envelope to METABOLISM.md § Rule Audit; categories remain `merged-into-theme`. |
| `R7-MIN-03` — Propagation Loop watch row omits post-adoption prerequisite | **Accepted** | The index claimed to preserve the owner's signal meaning but grammatically connected eligibility directly to duty firing. | `portable/ADOPTION.md § Entry Point A: Greenfield`: restore “after the contract is adopted” in the row. | No disposition change; portable edit invalidates the R7 fingerprint. |

No R7 finding was rejected or waived.

## R7 accounting and rerun decision

Across the completed R7 reports, the unique finding set was **0 blockers / 1 major / 4 minors**. Greenfield, legacy, residue, and rationale were clean; consistency found the major and three minors; the initial forward trace found the fourth minor. The consistency major required a portable repair. The in-progress trace rechecks were therefore stopped before they wrote reports: their input state could no longer become final.

The repair crosses START, PRINCIPLES, METABOLISM, and ADOPTION and changes shared activation and ownership language. Under the same-state rule, the next candidate is R8 and all seven tracks must run again. R7 reports remain preserved as diagnostic history; none is represented as a final clean-generation verdict.
