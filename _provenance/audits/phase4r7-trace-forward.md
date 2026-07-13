# Phase 4 R7 Forward Traceability Audit

- **Date:** 2026-07-13
- **Direction:** authoritative inventory and disposition → frozen portable corpus
- **Verdict:** **PASS WITH ONE MINOR TRACE-NOTE DEFECT**
- **Severity:** 0 blockers · 0 majors · 1 minor

The complete 140-record provenance universe reconciles mechanically to the frozen R7 portable candidate: 125 active records, 8 checkpoint exclusions, and 7 merge stubs. Every PID has exactly one valid disposition, all 124 nonempty portable targets resolve, the one active `not-ported` record is explicit, and no excluded record reappears as a standalone portable mandate.

One disposition note is stale under the later Phase 4 approval. The `P-provenance-records-22` row says its typography corollary was carried as “authority = designation + freshness,” while the frozen portable target correctly distinguishes descriptive reliability from normative authority. This is a trace-note defect, not a portable-corpus defect; it does not orphan the PID or change the row's target. It must nevertheless be corrected before the disposition fingerprint can be the clean final trace state.

## Scope and independence

The semantic evidence set was limited to the current five files under `portable/` and the authoritative records under `_provenance/`, principally:

- `_provenance/PRINCIPLE_INVENTORY.md`;
- all nine `_provenance/inventory/groups/*.md` files;
- `_provenance/inventory/EXCLUDED.md`;
- `_provenance/inventory/DISPOSITION.md`;
- `_provenance/CHECKPOINT.md`, `_provenance/CONTRADICTION_REGISTER.md`, and `_provenance/synthesis-spec.md`;
- `_provenance/PHASE4_APPROVAL_ADDENDUM.md`;
- all five frozen portable files.

Earlier trace reports were not treated as proof of the present verdict. Their R6 census and the R7 fix ledger were used only to identify the pre-reclassification disposition state; the current roster, targets, status counts, source statements, invariant strength, exclusions, stubs, and hashes were recomputed from the current files. No source-specimen repository was read or modified. This report is the only file written by this reviewer.

## Frozen input fingerprints

The individual hashes were recomputed before the semantic pass:

| Input | SHA-256 |
|---|---|
| `portable/START.md` | `f5dfaaea6c4f0708a06b457266c473d5e95aa780373641e6372eaa274a7af513` |
| `portable/PRINCIPLES.md` | `0a9e4fc8139200a75d77dfbefcc7dbbcba72d671b6845e5014ea188db4aecebe` |
| `portable/STRUCTURES.md` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` |
| `portable/METABOLISM.md` | `ed90b3da723e8d8862e7414dc5c0ca20e09408689f15b55bc3c0f2a498f3ad72` |
| `portable/ADOPTION.md` | `76e4920047df507905ddc0a6c8fa8217c069bb0a1d762261fefa6e71bf686842` |
| **Combined portable manifest** | `5f2f1166289e4c9bd274fad4e51e0e549d66fb2ea8276015c3db5e42fc017aee` |
| `_provenance/inventory/DISPOSITION.md` | `1d4e3b5f73785d2b8e79a5942565f7ed7c3409d172baf78e8b326ef03666970c` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `887ae4c4dbe1376145efb8a971e669674ebc619aae704722a677ecbf32d8d379` |

The combined portable fingerprint was independently reconstructed as SHA-256 over this UTF-8 manifest in lexicographic path order, with each line exactly `<relative-path>\t<file-sha256>\n`:

```text
portable/ADOPTION.md	76e4920047df507905ddc0a6c8fa8217c069bb0a1d762261fefa6e71bf686842
portable/METABOLISM.md	ed90b3da723e8d8862e7414dc5c0ca20e09408689f15b55bc3c0f2a498f3ad72
portable/PRINCIPLES.md	0a9e4fc8139200a75d77dfbefcc7dbbcba72d671b6845e5014ea188db4aecebe
portable/START.md	f5dfaaea6c4f0708a06b457266c473d5e95aa780373641e6372eaa274a7af513
portable/STRUCTURES.md	1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b
```

## Method

1. Rebuilt the record universe independently from the nine group files and reconciled it with both the master inventory and disposition table.
2. Parsed every disposition row for PID, status, owning file, H2 section, and note; checked uniqueness, status validity, and exact target resolution against the frozen portable headings.
3. Checked each merge stub for a named, existing, non-stub canonical PID and reconciled all excluded rows with the authoritative exclusion roster.
4. Compared each active record's statement, protected invariant, activation, scope/evidence qualification, and mechanism-versus-principle analysis with the disposition note and actual text at the named portable owner.
5. Rechecked all 73 `carried` rows for comparable invariant and normative strength. Host-specific mechanisms could change without forcing `adapted` only where the actual outcome, trigger, and assurance strength remained comparable.
6. Rechecked all 19 `merged-into-theme` rows for a distinguishable operative contribution inside the named compound rule and for honest disclosure of any generalized mechanism.
7. Rechecked every `adapted` row for an explicit, accurate description of what was narrowed, generalized, stripped, or made conditional; special attention went to the six R7 reclassifications.
8. Tested exclusions for standalone resurrection and inspected only the sanctioned residues named by `EXCLUDED.md`.
9. Checked recent-synthesis-only, do-not-generalize, and retired-lesson qualifications so placement in the catalog did not promote them into mature or universal mandates.
10. Recomputed all frozen hashes after completing the audit and writing this report.

## Mechanical reconciliation

| Check | Result |
|---|---:|
| Group-record headings | 140 total · 140 unique |
| Master-inventory rows | 140 total · 140 unique |
| Disposition rows | 140 total · 140 unique |
| Inventory PIDs missing from disposition | 0 |
| Disposition PIDs missing from inventory | 0 |
| Active records | 125 |
| Checkpoint exclusions | 8 |
| Merge stubs | 7 |
| Broken merge-stub targets | 0 |
| Active rows with portable targets | 124 |
| Active rows explicitly not ported | 1 |
| Invalid portable file targets | 0 |
| Invalid portable H2 targets | 0 |

The current disposition census is exact:

| Disposition | Count |
|---|---:|
| `carried` | 73 |
| `adapted` | 32 |
| `merged-into-theme` | 19 |
| `not-ported` | 1 |
| `excluded` | 8 |
| `merge stub` | 7 |
| **Total** | **140** |

The 124 routed active rows have one owner each: 78 in `STRUCTURES.md`, 32 in `PRINCIPLES.md`, and 14 in `METABOLISM.md`. Their target sections resolve as follows:

| Portable target | Rows |
|---|---:|
| `PRINCIPLES.md § The Constitutional Kernel` | 14 |
| `PRINCIPLES.md § The Conduct Envelope` | 18 |
| `STRUCTURES.md § Owner Documents` | 15 |
| `STRUCTURES.md § Document Content Standards` | 9 |
| `STRUCTURES.md § Entry And Routing Layer` | 4 |
| `STRUCTURES.md § Maps And Inventories` | 21 |
| `STRUCTURES.md § Freshness Machinery` | 7 |
| `STRUCTURES.md § Provenance And Decision Records` | 11 |
| `STRUCTURES.md § Mirrors And Derived Copies` | 2 |
| `STRUCTURES.md § Executable Guards` | 2 |
| `STRUCTURES.md § The Propagation Loop` | 7 |
| `METABOLISM.md § Rule Birth` | 3 |
| `METABOLISM.md § Rule Audit` | 3 |
| `METABOLISM.md § Rule Death` | 6 |
| `METABOLISM.md § When Not To Add Process` | 2 |

The inventory metadata also recomputes to 96 CORE plus 29 SUPPORTING active records; source class 84 primary-only, 39 primary-plus-secondary, and 2 secondary-only. Active group counts are 9 authority/ownership, 11 verification/evidence, 10 change/propagation, 15 structured/maps, 7 freshness/live-truth, 25 provenance/records, 20 agent/conduct, 14 routing/document-structure, and 14 interpretation/pitfalls.

`START.md` owns routing and corpus self-maintenance; `ADOPTION.md` owns the entry procedure. Neither claims an inventory-row disposition, which matches the approved five-file architecture rather than creating an orphan.

## R7 strength-accounting correction

The pre-correction disposition fingerprint recorded for the R6 state was `7724c7c8f9d0cc6f442f2968e07ab7afebd4a9e4d00da84dfbd0ee132db9594e`, with 78 carried / 26 adapted / 20 merged-into-theme / 1 not-ported / 8 excluded / 7 stubs. The current fingerprint and mechanically recomputed census are the values above.

The six strength reclassifications are warranted by the source evidence and current portable text:

| PID | Before → after | Verified loss or generalization |
|---|---|---|
| `P-agent-conduct-02` | carried → adapted | The source mandates a minimal write surface and tiered task-mode grants. `PRINCIPLES.md § The Constitutional Kernel` preserves the visible advisory/mutating and documentation/implementation scope wall but derives enforcement topology from the host. |
| `P-agent-conduct-03` | carried → adapted | The source equates every commit with targeted certification and requires explicit commit authorization. The portable corpus separates ordinary revision capture from host-authorized certification while preserving exact-set review and history protection. |
| `P-agent-conduct-12` | carried → adapted | The source requires a mechanical control beneath every safety-relevant textual boundary. The portable rule permits proportionate administrative, supervisory, physical, separation-of-duty, or manual certification assurance, or an honestly disclosed advisory gap. |
| `P-agent-conduct-14` | merged-into-theme → adapted | The source mandates redundant protected-core enumeration in data, exchange format, and prose plus machine rejection. The portable outcome preserves a canonical protected core and controlled ingress rejection but makes representation and assurance host-defined. |
| `P-freshness-live-truth-06` | carried → adapted | The source requires exact mechanically rerunnable refresh machinery. `STRUCTURES.md § Freshness Machinery` preserves scoped reproducibility, named sources, per-source dates, cadence, and overdue invalidation but permits a reproducible nonmechanical assurance procedure under risk/scale conditioning. |
| `P-routing-doc-structure-06` | carried → adapted | The source couples negative ownership declarations with machine-readable runtime refusal where feasible. `STRUCTURES.md § Owner Documents` retains declared exclusions and named ownership but permits administrative or review controls with disclosed residual risk. |

This rejects the R6 blanket claim that every then-carried row retained comparable strength. No other current `carried` row was found to lose its protected outcome or normative force. Host-neutral substitutions that remain carried preserve comparable results: for example, `P-authority-ownership-04` retains canonical authoring, directional sync, parity as part of completion, and explicit pending status without prescribing a shell diff; `P-authority-ownership-08` retains default-deny derivative authority and an authorized corroborable history/certification channel; `P-structured-maps-10` retains claim-granular edit validation, a separate cadence for untouched claims, overdue invalidation, and equivalent declared coverage even when automation is not the assurance mechanism; `P-provenance-records-17` retains dated, bounded, pruned, same-cycle recency maintenance while using host-native rather than commit-only anchors.

## Exhaustive carried and themed review

The following matrix records the complete current `carried` and `merged-into-theme` population reviewed against its source statement, invariant, disposition note, and target. “Pass” means the operative invariant is present at the claimed strength, subject to the one trace-note defect called out for `P-provenance-records-22`.

| Group | Carried rows reviewed | Themed rows reviewed | Result |
|---|---:|---:|---|
| authority-ownership | 6 | 0 | Pass |
| verification-evidence | 4 | 3 | Pass |
| change-propagation | 8 | 1 | Pass |
| structured-maps | 12 | 0 | Pass |
| freshness-live-truth | 5 | 0 | Pass |
| provenance-records | 14 | 3 | Pass with the `P-provenance-records-22` note correction required |
| agent-conduct | 2 | 11 | Pass |
| routing-doc-structure | 12 | 1 | Pass |
| interpretation-pitfalls | 10 | 0 | Pass |
| **Total** | **73** | **19** | **One minor note defect** |

The 19 themed rows retain a separable contribution rather than disappearing into a heading. These include mandatory high-stakes verification, simulation disclosure, delegated-report re-verification, map landing in propagation, removal footprints, contract-gap handling, structured negative provenance, review independence, state-bound approvals, deliberate heavyweight-procedure selection, recorded rejection, orchestration ledgers, complete handoffs, consent-gated verification, recoverable reference state, gated lower-trust ingress, preview-first record maintenance, boundary pre-gates, and compose-before-create growth control. Notes that generalize a source mechanism identify the change instead of claiming verbatim carriage.

The sole active `not-ported` row, `P-authority-ownership-09`, remains explicit and justified. Its entitlement-gated local-record/vendor-readback incident is not promoted into a universal rule; its independently portable canonical-source, mirror-verification, host-policy, and optional-external outcomes remain owned by other active PIDs rather than being counted twice.

## Merge-stub closure

All seven stubs name an existing non-stub canonical record:

| Stub | Canonical record | Canonical status |
|---|---|---|
| `P-verification-evidence-06` | `P-change-propagation-08` | carried |
| `P-structured-maps-01` | `P-change-propagation-04` | carried |
| `P-freshness-live-truth-07` | `P-interpretation-pitfalls-03` | carried |
| `P-routing-doc-structure-12` | `P-change-propagation-07` | carried |
| `P-routing-doc-structure-16` | `P-provenance-records-08` | carried |
| `P-routing-doc-structure-17` | `P-provenance-records-07` | adapted |
| `P-interpretation-pitfalls-08` | `P-provenance-records-10` | carried |

No stub owns portable content independently, and no canonical destination is itself a stub.

## Exclusion and sanctioned-residue audit

The eight PIDs match exactly across the master index, exclusion roster, and disposition table:

| Excluded PID | Sanctioned residue checked | Result |
|---|---|---|
| `P-verification-evidence-07` | recurring procedures route to their maintained home through `P-authority-ownership-07` | Only the routed procedure-home outcome survives; no product-debugging investigation order is prescribed. |
| `P-verification-evidence-08` | superficial status is not completion evidence through `P-change-propagation-08` | Only documentation completion honesty survives; no product-run consumer-fidelity gate is ported. |
| `P-verification-evidence-10` | evidence integrity through `P-verification-evidence-09` and disclosure through `P-verification-evidence-11` | No production-reproduction methodology is ported. |
| `P-verification-evidence-16` | comparison caveats through `P-provenance-records-05` and sustainable registry curation through `P-structured-maps-16` | No product eval-set change gate is ported. |
| `P-verification-evidence-17` | documented decision-state territory through active provenance owners | No parameter-tuning quantity, diversity, or numeric evidence gate is ported. |
| `P-agent-conduct-06` | surgical attribution, dedicated realignment, and retired-protocol lineage | No one-increment WIP or commit-bound phase mandate is ported. |
| `P-agent-conduct-07` | none | No automation-autonomy or most-supervised harness policy is ported. |
| `P-agent-conduct-19` | degradation is reported through completion honesty | No quota-frugality or metered-budget allocation policy is ported. |

The portable corpus contains no standalone debugging-order, run-success, reproduction-hygiene, eval-gating, parameter-tuning, WIP-limit, harness-autonomy, or quota-allocation mandate. Generic words such as “spend” and “budget” occur only in scoped verification-safety or proportionality contexts, not as a resurrection of the excluded records.

## Qualification preservation

The two wholly recent-synthesis-only principles remain visibly qualified:

- `P-authority-ownership-08` is marked newer, less field-tested, and early-audit at `STRUCTURES.md § Mirrors And Derived Copies`.
- `P-provenance-records-16` is carried through explicitly provisional, early-audit automation-admission and gap-recording defaults at `METABOLISM.md § When Not To Add Process`.

The five recent-only subcomponents are not laundered: the fixed authority ladder, fixed specimen coupled set, and fixed completion conjunction are generalized or omitted; the placeholder prohibition and frozen-to-maintained subordination are marked newer or less field-tested and early-audit.

The five do-not-generalize records also retain their limits: hotspot content is locally measured; correction semantics reject silent in-place rewriting; consultation records use dated/owned/routed host records rather than the specimen scratch mechanism; the retired memory protocol ports only as a retirement lesson; and procedure fidelity ports without any specimen-specific recipe.

## Finding

### R7-FWD-M01 — `P-provenance-records-22` disposition note collapses the approved two-axis model

- **Severity:** minor
- **Owner:** `_provenance/inventory/DISPOSITION.md`, row `P-provenance-records-22`
- **Observed:** the note says the typography-is-not-authority corollary was carried as “authority = designation + freshness.”
- **Why this is defective:** `_provenance/PHASE4_APPROVAL_ADDENDUM.md` makes descriptive truth and normative authority independent. The frozen portable target at `METABOLISM.md § Rule Death` correctly states that current descriptive reliability requires evidence and freshness at the designated owner, while normative authority comes from governing sources. The disposition note therefore describes an obsolete conflation as carried.
- **Required correction:** keep the lock/owner/expiry/unlock and typography-not-authority invariant, but state that the source's designation-plus-freshness authority formula was corrected: designation routes maintenance, evidence plus freshness support descriptive reliability, and governing sources confer normative authority. Re-evaluate whether `carried` remains the honest status after that wording; it can remain carried only if the record's protected lock/unlock and anti-typography invariant is treated as the carried substance and the corrected subclaim is disclosed.
- **Portable impact:** none; the target is already correct.
- **Fingerprint impact:** any correction changes `DISPOSITION.md`, invalidates this trace report's disposition fingerprint, and requires fresh forward and backward trace rechecks.

## Finding counts

| Severity | Count |
|---|---:|
| Blocker | 0 |
| Major | 0 |
| Minor | 1 |

## Input-integrity closeout

After the full mechanical and semantic pass and after this report was written, all five portable hashes and the combined portable fingerprint remained exactly as listed above. The approval-addendum hash also remained unchanged. The disposition hash remained `1d4e3b5f73785d2b8e79a5942565f7ed7c3409d172baf78e8b326ef03666970c` for this report; the minor is deliberately reported against that exact state rather than silently repaired.

## Final determination

**PASS WITH ONE MINOR TRACE-NOTE DEFECT.** The frozen R7 portable corpus has complete forward coverage and no blocker or major forward-trace defect. Every inventory record is accounted for, every target resolves, the six required strength demotions are honest, all exclusions and merge stubs close correctly, and the portable substance is sound. The current disposition fingerprint is not yet the clean final trace state because `R7-FWD-M01` remains. Correcting it requires both trace tracks to re-run against the new disposition fingerprint; the five blind portable tracks remain valid if the portable files do not change.
