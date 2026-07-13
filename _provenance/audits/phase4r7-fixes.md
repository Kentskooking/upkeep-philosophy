# Phase 4 R7 correction and fix log

- **Date:** 2026-07-13
- **Basis:** the user's final-gate follow-up and `_provenance/PHASE4_APPROVAL_ADDENDUM.md`
- **Shape:** one surgical, clustered correction pass; no staging or commit
- **Portable state before this pass:** the frozen R6 hashes recorded in `phase4-final-adjudication.md`
- **Disposition before this pass:** SHA-256 `7724c7c8f9d0cc6f442f2968e07ab7afebd4a9e4d00da84dfbd0ee132db9594e`; 78 carried / 26 adapted / 20 merged-into-theme / 1 not-ported / 8 excluded / 7 merge stubs

## Initial frozen R7 candidate

The portable candidate was frozen after the corrections below. The deterministic combined fingerprint is SHA-256 over a UTF-8 manifest containing, in lexicographic path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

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

## Edit ledger

| File / section | Correction cluster | Invariant restored | Change |
|---|---|---|---|
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | A1 — controlling approval | Later user decisions are visible without rewriting Phase 2 history. | Recorded the two-stage adoption model, independent descriptive/normative axes, and agent-operated-repository primary scope as a dated Phase 4 amendment. |
| `_provenance/CHECKPOINT.md` / end pointer | A1 | The Phase 2 approval remains historically intact while later authority is discoverable. | Added a short forward link to the addendum; changed no original approval or amendment language. |
| `_provenance/README.md` / contents | A1 | Provenance users can find the controlling addendum. | Added one discoverability entry. |
| `portable/START.md` / Charter | A2 — primary scope | The corpus is optimized and audited for repositories maintained or operated by agents. | Replaced broader-host-as-premise wording with the approved primary target; retained cheap host-neutral compatibility as a benefit, not a gate. |
| `portable/START.md` / Charter and Authority | A3 — two independent axes | Evidence decides descriptive truth; governing sources decide normative force; neither implies the other. | Refined owner and certification definitions, separated unresolved descriptive and normative cases, and limited blocking to dependent or affected work. |
| `portable/PRINCIPLES.md` / kernel principles 1 and 10 | A3 | Authority conflict cannot freeze unrelated work, and certification cannot manufacture truth. | Scoped blocks to affected mutation/reliance/certification and stated the non-implication rule at the constitutional layer. |
| `portable/PRINCIPLES.md` / Delegated-Work Auditing | A4 — truthful handoff status | Handoff reports state what occurred rather than asserting fixed negatives. | Required certification and baseline-change status; negative assertions are used only when verified true. |
| `portable/STRUCTURES.md` / How Structures Earn Their Existence | A5 — two-stage adoption | A signal establishes eligibility only; adoption needs an applicable mandate or recorded justification of full upkeep. | Aligned the gate wording exactly with the approved protection/risk/full-upkeep decision. |
| `portable/STRUCTURES.md` / routing, provenance, propagation | A3 | Owner routes and canonical-maintenance order do not masquerade as descriptive or normative authority. | Separated evidence, owner routing, and governing force at each compressed use. |
| `portable/METABOLISM.md` / Rule Birth | A5 | Rule-birth heuristics cannot collapse structure eligibility into adoption. | Replaced two residual signal/adoption conflations with the explicit two-stage contract. |
| `portable/METABOLISM.md` / Rule Death | A6 — viable repair before retirement | Retirement has a reachable contract for irreparable, hazardous, superseded/unselected, or otherwise non-viable units. | Added those terminal conditions and kept authorized owner approval as the trigger. |
| `portable/ADOPTION.md` / Charter and Entry Point A | A5 | Eligibility and adoption remain separate in operational paths. | Corrected the charter and cross-cutting-contract watch language that still treated a signal as activation. |
| `portable/ADOPTION.md` / Entry Point B assessment and triage | A3 / A6 | Truth and force remain independent; verification does not confer authority; repairable owner candidates survive triage. | Strengthened the two-axis rules, required valid authority for designation, and restricted retirement to terminally non-viable units. |
| `portable/ADOPTION.md` / Staged order | A6 | A chosen repairable owner cannot be destroyed before repair. | Moved selection, repair, verification, and designation ahead of retirement; retirement then handles only triaged non-viable units with verified forward resolution. |
| `portable/START.md`, `PRINCIPLES.md`, `STRUCTURES.md`, and `METABOLISM.md` | A7 — reference contract | Every section reference has the synthesis contract's exact form and resolves to a real portable H2. | Normalized 26 same-file shorthand references to `FILE.md § Section Name`; all five portable files now contain 181/181 conforming, resolved references. |
| `_provenance/inventory/DISPOSITION.md` | A8 — honest strength | `carried` means comparable invariant and normative strength; generalized losses are explicit. | Reclassified six PIDs and corrected stale or underspecified notes; see census below. |
| R3/R5/R6 audit history | A9 — visible correction | Historical reports remain intact but substantive later-discovered inaccuracies cannot masquerade as current verdicts. | Appended dated errata for ancestry, exclusion census, trace strength, and review scope; did not rewrite the original verdict prose. |
| five named R5/R6 audit reports | A10 — formatting | No Markdown artifact in scope contains trailing whitespace. | Removed seven two-space line endings; no substantive text was changed by this formatting cleanup. |

## Disposition changes

| PID | Before | After | Exact loss or correction |
|---|---|---|---|
| P-agent-conduct-02 | carried | adapted | Source-mandated minimal write surface and task-mode permission tiers become host-derived enforcement while the visible mode wall survives. |
| P-agent-conduct-03 | carried | adapted | Source equates commit with targeted certification; portable separates revision capture from certification and makes the mapping host-defined. |
| P-agent-conduct-12 | carried | adapted | Source mandates a mechanical control for every safety boundary; portable permits nonmechanical assurance or an explicit advisory gap. |
| P-agent-conduct-14 | merged-into-theme | adapted | Source mandates redundant core enumeration and machine rejection; portable keeps the protected-core outcome with host-defined representations and ingress assurance. |
| P-freshness-live-truth-06 | carried | adapted | Source mandates exact mechanically rerunnable refresh; portable permits a reproducible nonmechanical assurance procedure and risk/scale conditioning. |
| P-routing-doc-structure-06 | carried | adapted | Source prefers machine-readable runtime refusal where feasible; portable permits administrative or review controls with disclosed residual risk. |

Disposition counts after repair: **73 carried / 32 adapted / 19 merged-into-theme / 1 not-ported / 8 excluded / 7 merge stubs**. Total records remain 140; active records remain 125.

Note-only corrections: P-change-propagation-05 now points to the current map/inventory landing substance instead of the deleted “nothing operates off the map” wording; P-structured-maps-09 states its current locally derived hotspot rule; P-provenance-records-01 no longer calls artifact-conditional temporal segregation constitutional; P-provenance-records-04 states the generalized host-native anchor rule; P-provenance-records-17 states the current recency-layer contract; P-verification-evidence-09 distinguishes genuine pass evidence from labeled non-evidentiary illustration; P-agent-conduct-11 states conditional, truthful handoff status. P-authority-ownership-08 and P-structured-maps-10 remain carried only after their notes explicitly document the comparable outcome preserved.

## Pre-review checks

- `git diff --check`: pass, no output.
- Separate trailing-whitespace scan over `portable/` and `_provenance/` Markdown: pass, no matches.
- Portable section-reference check: 29 H2 sections; 181 references; 0 malformed; 0 unresolved.
- Synthesis-spec banned-string/date/hash sweep: 0 banned strings; 0 2026 dates; 0 commit-hash tokens in `portable/`.
- No sixth portable file, stage, or commit was created.

All seven R7 tracks must examine the frozen hashes above. Any later portable edit invalidates this generation and requires a new seven-track generation; any later disposition edit invalidates both trace tracks.

## Trace-driven bounded correction

The initial R7 forward trace (`phase4r7-trace-forward.md`) reported one minor and no blocker or major: the `P-provenance-records-22` note still repeated the source's compressed “authority = designation + freshness” formula even though the portable owner and the Phase 4 approval addendum separate descriptive reliability from normative authority.

The finding was **accepted and fixed**. The row remains `carried` because the record's operative lock/expiry/unlock duty and typography-is-not-authority invariant retain comparable force. Its note now states explicitly that the source formula is corrected, not carried: evidence and freshness at the designated owner establish current descriptive reliability, while governing sources establish normative authority. No portable text, target, disposition category, or count changed.

- pre-correction DISPOSITION SHA-256: `1d4e3b5f73785d2b8e79a5942565f7ed7c3409d172baf78e8b326ef03666970c`;
- final DISPOSITION SHA-256: `a982748c713315287a6e35d0418cc86ba05b43bc38a1299714faf1c0a75f4f33`;
- final counts: 73 carried / 32 adapted / 19 merged-into-theme / 1 not-ported / 8 excluded / 7 merge stubs;
- portable fingerprint: unchanged at `5f2f1166289e4c9bd274fad4e51e0e549d66fb2ea8276015c3db5e42fc017aee`.

Because DISPOSITION changed after a trace review, both trace tracks were rerun against the final fingerprint. The five blind tracks remain valid because their only evidence was the unchanged portable corpus.
