# Phase 4 R12 adjudication

- **Date:** 2026-07-13
- **Reviewed portable fingerprint:** `7695c4619e271143b9779000b522392bbc34aa1675049509084ce3f6ddc74449`
- **Disposition fingerprint:** `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836`
- **R12 gate result:** fail; three majors and twelve minors require one shared-state/lifecycle repair pass

## Completed track results

| Track | Blocker / critical | Major | Minor | Result |
|---|---:|---:|---:|---|
| Blind greenfield | 0 | 1 | 4 | fail |
| Blind legacy / retrofit | 0 | 0 | 2 | pass with two minors |
| Blind internal consistency | 0 | 2 | 6 | fail |

The residue, rationale, and trace tracks did not run after the greenfield and consistency majors invalidated R12 as a possible final same-state generation. The three completed reports remain diagnostic history.

## Complete finding adjudication

Every finding below is accepted. None is rejected, modified into a waiver, or left unresolved.

| Finding | Decision and rationale | Owning correction | Trace effect |
|---|---|---|---|
| `R12-GF-MAJ-1` — no canonical current applicability lookup | **Accepted.** Two-stage adoption is unusable in steady state if an arriving agent must reconstruct dated decisions. | `START.md § Charter`, `§ What Applies To You Today`, and `§ Corpus Self-Maintenance`; `STRUCTURES.md § How Structures Earn Their Existence`; both ADOPTION entry paths: require one host-routed current relation over every catalog contract, with exact scope/status/owner/home/effective state/disposition and atomic transition updates. It is a field/relation in an existing host owner, not a sixth file or general map. | Addendum/checkpoint architecture and R12 enacted repair lineage; no inventory disposition move. |
| `R12-GF-MIN-1` — first-document discovery cutover graph incomplete | **Accepted.** Reachability alone did not name the ordered surviving route. | `ADOPTION.md § Entry Point A: Greenfield`: atomically establish landing → surviving project entry → START, applicability, and active record route; include changed route artifacts in the reviewed set. | No disposition change. |
| `R12-GF-MIN-2` — seed revision/certification boundary ambiguous | **Accepted.** An unreviewed status mutation cannot retain exact-state certification. | `ADOPTION.md § Entry Point A: Greenfield`; `METABOLISM.md § When Not To Add Process`: bind exact seed/adoption revision through event identity or atomic certify-and-status transition. | No disposition change. |
| `R12-GF-MIN-3` — fallback role has no activation contract | **Accepted.** A name without takeover, authority, state-transfer, and handback fields is not executable. | `ADOPTION.md § Entry Point A: Greenfield`; `START.md § Corpus Self-Maintenance`: record takeover condition, delegated duties/limits, state evidence, and handback/escalation. | No disposition change. |
| `R12-GF-MIN-4` — “authorization unavailable” conflates selection and certification | **Accepted.** Kernel/bootstrap force requires valid initial selection even when final certification authority is unavailable. | `ADOPTION.md § Entry Point A: Greenfield`; `START.md § Authority`: distinguish transaction selection from final certification and enumerate transaction-scoped bootstrap duties. | No disposition change. |
| `R12-CONS-M1` — coupled-set deferral has opposite blocking results | **Accepted.** Peer loop steps cannot yield opposite completion outcomes. | `STRUCTURES.md § The Propagation Loop`: every exception carries step-5 status fields; owner/canonical lag always blocks, while only host-permitted lower-authority lag may be nonblocking. | P-change-propagation family remains same targets/strength. |
| `R12-CONS-M2` — hazard quarantine conflicts with unexplained-overlap preservation | **Accepted.** An imminent hazard needs a safe path without silently granting authority over contested work. | `PRINCIPLES.md § The Constitutional Kernel`; `ADOPTION.md § Entry Point B: Existing Project`: prefer non-overlapping containment; require named emergency authority to touch overlap; otherwise preserve bytes, hard-block affected execution/reliance, and escalate. | P-agent-conduct-01 remains carried; no strength reduction. |
| `R12-CONS-m1` — “one of five kinds” hides composed activation dimensions | **Accepted.** The Phase 2 taxonomy remains the primary class, but triggers and narrowing predicates can compose with it. | `STRUCTURES.md § How Structures Earn Their Existence`: call the five labels primary activation classes and distinguish secondary duty-trigger/phase/risk dimensions. | Preserves Phase 2 amendment 3 rather than replacing it. |
| `R12-CONS-m2` — transaction-time non-kernel duties lack express authority | **Accepted.** Their intended force must trace to authorized selection, not self-authorization. | `START.md § Authority`; `ADOPTION.md § Entry Point A: Greenfield`: selection gives only enumerated bootstrap/conditional transaction duties force and activates no host catalog contract. | Architecture/entry lineage only. |
| `R12-CONS-m3` — Provenance adoption, activation, and cutover have no single write-home sequence | **Accepted.** An adoption decision may authorize migration without making the successor safe or current. | `STRUCTURES.md § How Structures Earn Their Existence`; `METABOLISM.md § When Not To Add Process`; ADOPTION record paths: add `adopted — activation pending`, keep prior write home until verified atomic route flip, then mark active and retire parallel seed route afterward. | No disposition change. |
| `R12-CONS-m4` — `current` truth class assumes authority-bearing unit | **Accepted.** Truth classification must cover valid non-authoritative derivatives independently. | `ADOPTION.md § Entry Point B: Existing Project`: define current from the assessed unit's verified asserted-current claims; keep canonical/derived/authority separate. | Addendum truth/authority decision; no disposition move. |
| `R12-CONS-m5` — watch table claims nonliteral quotations | **Accepted.** A self-described verbatim carrier must be verbatim. | `ADOPTION.md § Entry Point A: Greenfield`: label the column a meaning-preserving synopsis and remove quotation styling. | No disposition change. |
| `R12-CONS-m6` — guard itself is both total and partially omissive | **Accepted.** Totality belongs to combined assurance, while an individual guard may cover a declared subset with complements. | `STRUCTURES.md § Executable Guards`: require all gate claims assigned across guard/manual/administrative/independent assurance; omissions name owners and never support a full-coverage claim. | P-verification-evidence/structured-map strength preserved at outcome level. |
| `R12-LEG-M1` — discovery names a retired seed instead of its successor | **Accepted.** Verified cutover must not force a redundant bootstrap route. | Both ADOPTION entry gates and START discoverability: require active seed/record contract or governed successor plus migration/disposition record. | No disposition change. |
| `R12-LEG-M2` — retirement stage precedes required demotion | **Accepted.** Referenced units need neutralization/absorber treatment before D2. | `ADOPTION.md § Entry Point B: Existing Project`: stage 4 demotes/neutralizes referenced non-viable units; stage 5 retires unreferenced units or those whose references were cleared. | No disposition change. |

The complete R12 finding set is **0 blockers / 3 majors / 12 minors**. All are fixed in the R13 repair; none is waived.

## Rerun decision

The repair changes all five portable files and shared authority, activation, applicability, safety, and lifecycle definitions. R12 is invalid as final evidence. R13 must run all seven tracks fresh against one fingerprint; both traces must use the unchanged disposition fingerprint.
