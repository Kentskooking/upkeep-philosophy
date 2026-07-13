# Phase 4 R15 forward traceability audit

- **Audit date:** 2026-07-13
- **Direction:** authoritative inventory record -> disposition -> current portable owner
- **Audited portable identity:** `6c8c9b62b19127e4cdcdd2ae430132197b8d06dded7bd9fbab742a8e959125d2`
- **Disposition identity:** `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836`
- **Phase 4 approval-addendum identity:** `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64`
- **Verdict:** **PASS**
- **Findings:** **0 blockers / 0 majors / 0 minors**

All 140 inventory records have exactly one current disposition. The 125 active records consist of 124 rows with resolvable portable targets and one explicit, justified `not-ported` row. The other 15 records are exactly the eight approved exclusions and seven merge stubs. Direct source-record-to-target comparison found comparable operative force for every one of the 73 `carried` and 19 `merged-into-theme` rows, and an accurate loss statement for every one of the 32 `adapted` rows.

This conclusion is not a blanket inference from the status labels. The complete routed PID ledger, complete carried/themed population, complete adaptation-loss ledger, and the high-risk comparisons are recorded below.

## Scope, authority, and independence

I read the current 912-line five-file portable candidate and the current provenance evidence under `_provenance/`: the master inventory, all nine group files, `inventory/DISPOSITION.md`, `inventory/EXCLUDED.md`, `CHECKPOINT.md`, `CONTRADICTION_REGISTER.md`, `PHASE4_APPROVAL_ADDENDUM.md`, and `synthesis-spec.md`.

Earlier audit verdicts were not accepted as proof. Historical repair/adjudication material was consulted only to identify the R3/R4-sensitive population and to derive the working-tree-versus-`HEAD` disposition delta requested by this review. Every census, current status, target, source invariant, qualification, excluded residue, and controlled hash was checked against the current files. No source-specimen repository was used. This report is the only file written by this reviewer.

The governing decisions applied were:

- `CHECKPOINT.md` approves a five-file architecture, treats the 125 active records as a traceability catalog rather than 125 automatic mandates, excludes specimen decay numbers from the portable corpus, and adopts the five-class activation taxonomy through CR-19.
- `PHASE4_APPROVAL_ADDENDUM.md` item 1 requires signal -> eligibility -> governing mandate or recorded protection/risk/full-upkeep comparison before adoption; item 2 separates descriptive truth from normative authority; item 3 sets agent-maintained or agent-operated repositories as the primary success target while allowing cheap, non-distorting host-neutral compatibility.
- `CONTRADICTION_REGISTER.md` contains 18 synthesis-deferred conflicts, one checkpoint-resolved item (CR-19), and 18 dismissed signals. Its conflicts were checked against the actual portable resolutions; the register's retained provenance status was not mistaken for a portable defect.

## Method

1. Rebuilt the 140-PID universe independently from group headings and reconciled it with the struck and unstruck rows in the master inventory and all disposition rows.
2. Parsed each disposition into PID, status, file, H2, and note; rejected duplicates, missing PIDs, unknown statuses, and unresolved file/H2 pairs.
3. For every non-stub group record, compared its statement, protected invariant, prevented failure, activation, mechanism analysis, evidence qualification, and do-not-generalize field with both the disposition note and the actual text at the named target.
4. Required a `carried` row to retain the same protected outcome, applicability condition, duty trigger, and normative force. A host-specific mechanism could change without an adaptation only when the target still guarantees a comparably effective outcome.
5. Required each `merged-into-theme` row to remain identifiable as an operative clause in the compound target. A matching heading or nearby keyword did not count.
6. Required every `adapted` row to identify the concrete source leg, mechanism, scope, or force that was stripped, narrowed, corrected, or made conditional; the loss statement was then checked against the target.
7. Resolved all seven stubs to existing non-stub canonical PIDs, reconciled all eight exclusion banners and rows with `EXCLUDED.md`, and inspected only the sanctioned residues named there.
8. Recomputed the controlled identities before and after creating this report and checked the report with the repository whitespace checker.

## Mechanical reconciliation

| Check | Current result |
|---|---:|
| Group-record headings | 140 total / 140 unique |
| Master-inventory PID rows, including struck exclusions | 140 total / 140 unique |
| Disposition PID rows | 140 total / 140 unique |
| PID-set differences among those three sources | 0 |
| Full group records | 133 |
| Full records missing statement/invariant/failure/mechanism/activation/conflict/DNG fields | 0 |
| Full records carrying exclusion banners | 8 |
| Merge stubs | 7 |
| Active records | 125 |
| Active mapped rows | 124 |
| Active `not-ported` rows | 1 |
| Portable H2 headings | 29 |
| Distinct H2 targets used by dispositions | 15 |
| Invalid file or H2 targets | 0 |

The active count is exactly `140 - 8 exclusions - 7 stubs = 125`; `not-ported` remains an active trace state and is not subtracted.

### Current disposition census by group

| Group | Total | Carried | Adapted | Themed | Not ported | Excluded | Stub |
|---|---:|---:|---:|---:|---:|---:|---:|
| authority-ownership | 9 | 6 | 2 | 0 | 1 | 0 | 0 |
| verification-evidence | 17 | 4 | 4 | 3 | 0 | 5 | 1 |
| change-propagation | 10 | 8 | 1 | 1 | 0 | 0 | 0 |
| structured-maps | 16 | 12 | 3 | 0 | 0 | 0 | 1 |
| freshness-live-truth | 8 | 5 | 2 | 0 | 0 | 0 | 1 |
| provenance-records | 25 | 14 | 8 | 3 | 0 | 0 | 0 |
| agent-conduct | 23 | 2 | 7 | 11 | 0 | 3 | 0 |
| routing-doc-structure | 17 | 12 | 1 | 1 | 0 | 0 | 3 |
| interpretation-pitfalls | 15 | 10 | 4 | 0 | 0 | 0 | 1 |
| **Total** | **140** | **73** | **32** | **19** | **1** | **8** | **7** |

The master metadata also reconciles: the 125 active records are 96 CORE plus 29 SUPPORTING, with active group counts 9 / 11 / 10 / 15 / 7 / 25 / 20 / 14 / 14.

## Complete target ledger: all 124 active ported rows

Brace notation below abbreviates only the numeric suffix of a fully written PID prefix. This table was generated from the current disposition and checked against the current H2 set; every active ported PID appears once.

| Exact target | Rows | PIDs |
|---|---:|---|
| `PRINCIPLES.md § The Constitutional Kernel` | 14 | `P-authority-ownership-01`; `P-verification-evidence-{01,02,03,04,09}`; `P-change-propagation-{07,08}`; `P-agent-conduct-{01,02,03,12,15,23}` |
| `PRINCIPLES.md § The Conduct Envelope` | 16 | `P-authority-ownership-07`; `P-verification-evidence-13`; `P-agent-conduct-{04,05,08,09,10,11,13,14,16,17,18,20,21}`; `P-routing-doc-structure-11` |
| `STRUCTURES.md § Owner Documents` | 15 | `P-authority-ownership-{02,03,06}`; `P-verification-evidence-{12,14}`; `P-routing-doc-structure-{04,05,06,07,08,09,10,13,14,15}` |
| `STRUCTURES.md § Document Content Standards` | 9 | `P-provenance-records-08`; `P-interpretation-pitfalls-{01,02,03,04,05,06,09,15}` |
| `STRUCTURES.md § Entry And Routing Layer` | 4 | `P-authority-ownership-05`; `P-routing-doc-structure-{01,02,03}` |
| `STRUCTURES.md § Maps And Inventories` | 21 | `P-structured-maps-{02,03,04,05,06,07,08,09,10,11,12,13,14,15,16}`; `P-interpretation-pitfalls-{07,10,11,12,13,14}` |
| `STRUCTURES.md § Freshness Machinery` | 7 | `P-freshness-live-truth-{01,02,03,04,05,06,08}` |
| `STRUCTURES.md § Provenance And Decision Records` | 11 | `P-provenance-records-{01,02,03,04,05,06,07,09,11,17,18}` |
| `STRUCTURES.md § Mirrors And Derived Copies` | 2 | `P-authority-ownership-{04,08}` |
| `STRUCTURES.md § Executable Guards` | 2 | `P-verification-evidence-{05,15}` |
| `STRUCTURES.md § The Propagation Loop` | 7 | `P-change-propagation-{01,02,03,04,05,06,09}` |
| `METABOLISM.md § Rule Birth` | 3 | `P-provenance-records-{13,14,23}` |
| `METABOLISM.md § Rule Audit` | 5 | `P-verification-evidence-11`; `P-change-propagation-10`; `P-provenance-records-{12,24,25}` |
| `METABOLISM.md § Rule Death` | 6 | `P-provenance-records-{10,19,20,21,22}`; `P-agent-conduct-22` |
| `METABOLISM.md § When Not To Add Process` | 2 | `P-provenance-records-{15,16}` |
| **Total** | **124** | **Every active ported PID exactly once** |

The current file totals are 30 routed rows in `PRINCIPLES.md`, 78 in `STRUCTURES.md`, and 16 in `METABOLISM.md`. `START.md` and `ADOPTION.md` own the checkpoint-approved routing/self-maintenance and adoption procedures rather than unique inventory PIDs; neither is an orphan target.

## Complete carried and themed strength ledger

Each PID below was compared individually with its current source statement/invariant and actual target. These are the full 92-row populations, not examples.

| Group | Carried rows passing comparable-strength test | Themed rows passing identifiable-clause test |
|---|---|---|
| authority-ownership | `P-authority-ownership-{02,03,04,05,06,08}` | none |
| verification-evidence | `P-verification-evidence-{01,03,09,12}` | `P-verification-evidence-{04,11,13}` |
| change-propagation | `P-change-propagation-{01,03,04,06,07,08,09,10}` | `P-change-propagation-05` |
| structured-maps | `P-structured-maps-{03,04,06,07,08,10,11,12,13,14,15,16}` | none |
| freshness-live-truth | `P-freshness-live-truth-{01,03,04,05,08}` | none |
| provenance-records | `P-provenance-records-{01,03,05,06,08,09,10,12,14,16,17,19,21,22}` | `P-provenance-records-{13,15,25}` |
| agent-conduct | `P-agent-conduct-{01,15}` | `P-agent-conduct-{04,05,08,09,10,11,13,17,18,20,21}` |
| routing-doc-structure | `P-routing-doc-structure-{01,02,03,04,05,07,08,09,10,13,14,15}` | `P-routing-doc-structure-11` |
| interpretation-pitfalls | `P-interpretation-pitfalls-{01,02,03,05,06,07,09,10,13,14}` | none |
| **Total** | **73** | **19** |

The themed rows remain distinct operative content: mandatory high-stakes verification; simulation disclosure; independent report verification; map landing in propagation; removal footprints; gap capture; structured audit-output caveats; risk-selected review independence; state-bound approvals; deliberate heavy-procedure selection; durable rejection; orchestration ledgers; contract-complete handoffs; consent-gated verification; preserved reference state; gated ingress; preview-first maintenance; trust-boundary pre-gates; and compose-before-create control.

### Explicitly required high-risk rows

| PID | Direct source-to-target comparison | Result |
|---|---|---|
| `P-agent-conduct-12` | Source requires every safety-relevant prose boundary to have a mechanical control. Kernel principle 2 keeps prose/control honesty but permits proportionate administrative, physical, supervisory, separation-of-duty, or review assurance, or a disclosed advisory gap. | `adapted` is required and honest; mechanical force is lost explicitly. |
| `P-agent-conduct-14` | Source requires redundant protected-core enumeration in data, exchange format, and prose plus machine rejection. The envelope requires a named canonical protected core, preservation in every representation, and rejection at controlled ingress, but leaves representation and assurance host-defined. | `adapted` is required and honest. |
| `P-routing-doc-structure-06` | Source prefers a loud machine-readable runtime refusal for declared boundaries. Owner Documents retains declared exclusion, owner, and effective assurance but allows administrative/review control with residual-risk disclosure. | `adapted` is required and honest. |
| `P-structured-maps-09` | Source's portable core is local measurement of change concentration; its concrete hotspot list is expressly DNG. The target requires measured concentration or repeated expensive search, local check-first ordering, optional pairing/epoch annotations, audit, and retirement, and forbids importing another project's list. | Honest adaptation; no local hotspot or mandatory pairing/epoch mechanism leaked. |
| `P-provenance-records-04` | Source requires durable machine-resolvable commit/run/rollback identifiers. The target requires the most durable host-native identifier available, honest certification state, retention/access limits, and inability-to-reverify disclosure; machine resolution is preferred rather than presumed. | Honest adaptation; repository/run-path and universal machine-resolution assumptions are named losses. |
| `P-provenance-records-17` | Source makes commit-hash anchoring conditional (“where possible”) and its DNG field identifies dated/pruned transition documentation as the portable core. The target keeps a bounded, dated, pruned, same-cycle recency layer; Freshness Machinery supplies host-native change-event/source-revision dimensions when coupling supports them. | `carried` remains honest at comparable sanctioned strength; the commit-only mechanism was not mandatory. |

The first three rows also refute any blanket claim that substituting host-neutral controls automatically preserves strength. The current evidence requires adaptation for them. The same direct comparison requires adaptation for `P-agent-conduct-{02,03}`, `P-freshness-live-truth-06`, and the other rows in the loss ledger below; no status was accepted merely because the target sounded more general.

### R3/R4 host-neutral and strength-sensitive population

Repair history was used only to define this audit subset. The proof column reflects the current group record and current portable text.

| PID | Current status | Current evidence result |
|---|---|---|
| `P-authority-ownership-08` | carried | Derivatives remain default-deny, subordinate, and source/refresh/status-labeled; governance candidates use a provenance-preserving host capture/review/certification boundary. Both recent-only clauses remain newer/early-audit qualified. |
| `P-provenance-records-16` | carried | Known gaps remain dated, routed, and explicitly no-scope-license; automation admission remains provisional and early-audit. |
| `P-structured-maps-06` | carried | Fine anchors remain honest and refreshed; vacuous placeholders remain prohibited, with the explicit ban marked newer/less field-tested and early-audit. |
| `P-agent-conduct-17` | merged-into-theme | The mandatory outcome is promoted: an untouched or provably recoverable reference survives and its integrity is verified; duplicate workspaces are only a mechanism. |
| `P-agent-conduct-18` | merged-into-theme | Semantic validation, risk-selected review, preview, and a non-bypassable controlled application boundary all remain mandatory before lower-trust material reaches canon. |
| `P-verification-evidence-05` | adapted | Fixed post-every-edit/global cadence, copy-ready command maps, universal closer, and software baseline mechanics are expressly omitted; real claim-scoped coverage, cadence, execution, and overdue invalidation remain. |
| `P-verification-evidence-14` | adapted | One-instance zero-context review is risk/availability-conditioned and evidence, not an automatic verdict; cold self-review is a disclosed fallback and high-stakes policy can still block. |
| `P-freshness-live-truth-08` | carried | Current-state snapshot, effective refresh duty, per-instance authority backstop, and named default-fork divergence/rationale/scope/precedence are all present. |
| `P-agent-conduct-08` | merged-into-theme | Deliberate selection, safe defaults, owner, governed entry contract, and retirement trigger remain; versioned launcher configuration becomes a host mechanism, and limited evidence is visibly early-audit. |
| `P-routing-doc-structure-07` | carried | Volatility partitioning is correctly phase/epoch-dependent, activates on measured divergence, is re-evaluated on audit, and retires on convergence or failed value. |
| `P-verification-evidence-09` | carried | Genuine authorized output remains mandatory for pass evidence; synthetic/anonymized/composite material is permitted only as contract-checked, limitation-labeled, non-evidentiary illustration. |
| `P-authority-ownership-07` | adapted | One maintained procedure home remains executable by its intended human or machine actor; tool-only execution and fabricated manual limitations are stripped and disclosed. |
| `P-agent-conduct-16` | adapted | Canonical identity, authority, custody, reference, and gated acceptance remain, while the universal “canonical whole never travels” and projection-only mechanism are removed for governed original transfer. |
| `P-routing-doc-structure-04` | carried | The complete charter duty is active from the first maintained document rather than delayed behind a second-document topology signal. |
| `P-routing-doc-structure-02` | carried | Task-routed dependency order has its own earlier domain/multi-pack existence condition; one- or two-short-document non-applicability remains consistent with the source. |
| `P-structured-maps-05` | adapted | Grounding remains mandatory, but a maintained pointer-map structure begins only after its signal/adoption gate; before then precise source anchors or the owner satisfy grounding. |
| `P-provenance-records-09` | carried | Parked-work resume pointers have an earlier override and use the seed/current owner before the full record structure activates. |
| `P-routing-doc-structure-09` | carried | Maintenance class, living triggers/intake, frozen exemption, maintained live-content home, and conflict subordination survive; the recent-only subordination clause is early-audit qualified. |
| `P-change-propagation-02` | adapted | Crossed-surface enumeration always applies, but maintained externalization starts only after a miss or recurring class; the pre-signal checklist mandate is honestly removed. |

## Complete adaptation-loss ledger

Every adapted PID appears below. The loss description matches both its source record and its current target.

| PID | Verified loss, correction, or conditioning |
|---|---|
| `P-authority-ownership-01` | Software-runtime apex, universal operator-over-prose rung, total eight-rung order, and designation-plus-freshness authority formula are not carried; descriptive evidence and normative authority are separated. |
| `P-authority-ownership-07` | A machine tool and no-executable-substrate dormancy are generalized to a maintained procedure executable by its intended actor. |
| `P-verification-evidence-02` | Explicit status for every claim narrows to material/uncertain claims, decision evidence, inference/history, and close-out, with a declared low-risk default convention. |
| `P-verification-evidence-05` | Fixed per-edit/global cadence, command maps, universal closer, and software-specific baseline machinery are stripped. |
| `P-verification-evidence-14` | Unconditional zero-context review and automatic-defect treatment become risk/availability-conditioned evidence with a disclosed fallback. |
| `P-verification-evidence-15` | Universal executable guards for repository-content contracts become admitted, feasible, authorized automation with a named non-automated assurance fallback. |
| `P-change-propagation-02` | A maintained checklist is not required before a miss or recurring change class; ad hoc enumeration remains mandatory. |
| `P-structured-maps-02` | A companion human guide is conditional on human consumption or governing accessibility/oversight; another maintained definition may serve. |
| `P-structured-maps-05` | The pointer-map structure is gated by its signal and adoption decision; direct anchors or the owner preserve pre-signal grounding. |
| `P-structured-maps-09` | Imported hotspot contents, mandatory pairing constraints, and mandatory phase bounds are removed; only locally measured concentration controls the list. |
| `P-freshness-live-truth-02` | An unconditional ban on authenticated retained snapshots is removed for governed point-in-time claims with time, edition, provenance, validity, and uncertainty. |
| `P-freshness-live-truth-06` | Exact mechanically rerunnable commands become a reproducible scope-matched assurance procedure under a risk/scale condition; the target admits the lost mechanical force. |
| `P-provenance-records-02` | Per-session shards and a particular index format become host-native optional manifestations. |
| `P-provenance-records-04` | Universal machine-resolvable repository/run identifiers become the most durable available host-native identifiers with explicit re-verification limits. |
| `P-provenance-records-07` | Mandatory present-tense guidance inside frozen history becomes an as-of takeaway or non-substantive route to the current owner. |
| `P-provenance-records-11` | Exact commit/restore/tag/command coordinates become host-native recovery, mitigation, controlled recall, or explicit irreversibility. |
| `P-provenance-records-18` | Newest-date precedence is limited to reconstruction inside one record series; silent in-place correction is rejected in favor of visible revision. |
| `P-provenance-records-20` | Verbatim archive copies and path stubs become conditional; retention/privacy/security authority may require restriction, redaction, tombstone, or destruction. |
| `P-provenance-records-23` | The undated root scratch-file mechanism is rejected; durable consultations use dated, owned, indexed, maintained host records. |
| `P-provenance-records-24` | The claim that additive audit mutation is always computation-neutral is corrected; extension compatibility must be proved or metadata stays separately linked. |
| `P-agent-conduct-02` | Minimal default write surface and fixed tiered permission topology are stripped; the visible task-mode scope wall remains. |
| `P-agent-conduct-03` | Every commit as certification, uncommitted-by-default, and universal explicit commit authorization become host-mapped revision capture versus authorized certification. |
| `P-agent-conduct-12` | Mandatory mechanical pairing becomes proportionate host assurance or an explicit advisory gap. |
| `P-agent-conduct-14` | Redundant data/exchange/prose enumeration and universal machine rejection become a canonical protected-core contract plus controlled ingress. |
| `P-agent-conduct-16` | Projection-only exchange and a canonical original that never travels become one option beside governed original custody transfer. |
| `P-agent-conduct-22` | The retired stateless-executor protocol is omitted; only its epoch-scoped retirement lesson ports. |
| `P-agent-conduct-23` | Universal exclusion of scratch/plans from version history and mandatory machine exclusion become classification under the governing retention/evidence regime and exact-set certification. |
| `P-routing-doc-structure-06` | Machine-readable runtime refusal becomes one optional assurance among mechanical, administrative, and review controls. |
| `P-interpretation-pitfalls-04` | Persist-both-fields instrumentation is not universal; requested/effective distinction and historical absence semantics remain. |
| `P-interpretation-pitfalls-11` | Product-specific probes are removed; the host-neutral observable-plus-interpretation and healthy-versus-regression contrast remain. |
| `P-interpretation-pitfalls-12` | Environment-specific verbatim recipes do not port; exact recipe fidelity is conditional on the owning contract, with failed alternatives retained. |
| `P-interpretation-pitfalls-15` | The non-production labeling half ports; the source's product-specific behavioral-isolation/fallback rule is not imposed universally. |

Result: **32/32 adaptation notes identify the actual loss; no adapted row is silently stronger or weaker than its note claims.**

## Disposition fingerprint and current diff/history accounting

The current SHA-256 fingerprint is `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836`. For a reproducible before/after comparison, the derivable baseline is repository `HEAD` `92085e99904774d5ed8d30e24c15233fd6c941f6`, whose disposition Git blob is `d933771214ff95f3e5be9b1092f766129128ef34`; the working-tree disposition Git blob is `70d14bf705f14b593752fc692a9855656dd97bd0`. This is a `HEAD`-to-current comparison, not a claim that every intermediate round is represented.

| Status | `HEAD` | Current | Delta |
|---|---:|---:|---:|
| carried | 91 | 73 | -18 |
| adapted | 11 | 32 | +21 |
| merged-into-theme | 23 | 19 | -4 |
| not-ported | 0 | 1 | +1 |
| excluded | 8 | 8 | 0 |
| merge stub | 7 | 7 | 0 |
| **Total** | **140** | **140** | **0** |

Exactly 56 PID rows differ from `HEAD`: 22 status changes, two target-only changes, and 32 note-only changes.

### Status changes: 22 PIDs

| Before -> after | PIDs |
|---|---|
| carried -> adapted (18) | `P-verification-evidence-{02,14,15}`; `P-change-propagation-02`; `P-structured-maps-{02,05}`; `P-freshness-live-truth-{02,06}`; `P-provenance-records-{02,04,07,11,20}`; `P-agent-conduct-{02,03,12,23}`; `P-routing-doc-structure-06` |
| merged-into-theme -> adapted (3) | `P-authority-ownership-07`; `P-agent-conduct-{14,16}` |
| merged-into-theme -> not-ported (1) | `P-authority-ownership-09` |

### Target-only changes: 2 PIDs

| PID | Before -> after |
|---|---|
| `P-verification-evidence-11` | `PRINCIPLES.md § The Conduct Envelope` -> `METABOLISM.md § Rule Audit` |
| `P-provenance-records-25` | `PRINCIPLES.md § The Conduct Envelope` -> `METABOLISM.md § Rule Audit` |

The current target owns the general audit-output record and simulation/caveat disclosure; the conduct envelope adds only delegated cross-actor fields. Both moves therefore remove double ownership without losing substance.

### Note-only changes: 32 PIDs

`P-authority-ownership-{01,05,08}`; `P-verification-evidence-{05,09}`; `P-change-propagation-{05,10}`; `P-structured-maps-{06,09,10,15}`; `P-freshness-live-truth-{04,08}`; `P-provenance-records-{01,16,17,18,19,22,24}`; `P-agent-conduct-{04,08,11,13,17,18,20}`; `P-routing-doc-structure-{01,03,07,09,14}`.

All 56 changed rows were included in the source/target comparison above. The remaining 84 unchanged disposition rows were also checked; unchanged status was not treated as proof.

## Sole active not-port

`P-authority-ownership-09` is the one active `not-ported` row. Its entitlement-gated local-record plus later vendor-populate/readback sequence is a specific integration incident, not a universal upkeep rule. No entitlement, vendor-plan, later-population, or readback mandate appears in the portable corpus. Its independently portable pieces remain owned without double counting: canonical source and directional mirror verification by `P-authority-ownership-{03,04}`, and optional external availability/local fallback by `P-authority-ownership-06` plus `P-verification-evidence-12`.

## Merge-stub closure

| Stub | Canonical PID | Current canonical status |
|---|---|---|
| `P-verification-evidence-06` | `P-change-propagation-08` | carried |
| `P-structured-maps-01` | `P-change-propagation-04` | carried |
| `P-freshness-live-truth-07` | `P-interpretation-pitfalls-03` | carried |
| `P-routing-doc-structure-12` | `P-change-propagation-07` | carried |
| `P-routing-doc-structure-16` | `P-provenance-records-08` | carried |
| `P-routing-doc-structure-17` | `P-provenance-records-07` | adapted |
| `P-interpretation-pitfalls-08` | `P-provenance-records-10` | carried |

All seven canonical PIDs exist, none is another stub, and the absorbed clause is present at the canonical target. No stub independently owns portable content.

## Exclusions and sanctioned residue

The eight exclusion PIDs match exactly among the group banners, master inventory, `EXCLUDED.md`, and disposition. Their full records remain present; none is promoted by catalog placement.

| Excluded PID | Sanctioned residue verified | Excluded core remains absent |
|---|---|---|
| `P-verification-evidence-07` | Recognized procedure inputs route to the maintained procedure home through `P-authority-ownership-07`. | No artifact-first product-debugging order. |
| `P-verification-evidence-08` | `P-change-propagation-08` rejects superficial completion evidence for documentation alignment. | No consumer-fidelity product-run success gate. |
| `P-verification-evidence-10` | Evidence integrity remains under `P-verification-evidence-09`; simulation disclosure remains under `P-verification-evidence-11`. | No production-path reproduction or masking-variable methodology. |
| `P-verification-evidence-16` | Quantitative comparison caveats remain under `P-provenance-records-05`; sustainable living-registry curation remains under `P-structured-maps-16`. | No persistent product-evaluation gate. |
| `P-verification-evidence-17` | Written decision-state residue remains in `P-provenance-records-{08,14}`. | No minimum quantity, diversity, or parameter-tuning threshold. |
| `P-agent-conduct-06` | Attributable diffs, separately scoped realignment, and lineage remain under `P-change-propagation-{07,10}` and `P-agent-conduct-22`. | No generic one-increment WIP limit. |
| `P-agent-conduct-07` | None, as sanctioned. | No harness-autonomy or supervised-default policy. |
| `P-agent-conduct-19` | `P-change-propagation-08` requires silent degradation to be reported. | No quota-frugality, caching, batching, or budget-allocation policy. |

Distinctive-core searches and semantic reads found no resurrection. Generic uses of “cached,” “work in progress,” or verification “spend” occur only in independent epistemic, shared-state, or consent contexts and do not recreate an excluded doctrine.

## Contradiction, qualification, and catalog checks

The current portable text carries the synthesis-deferred contradiction outcomes without leaking local details:

| Register family | Current portable treatment |
|---|---|
| CR-01 | Mirror direction is declared per pack; canon is edited, sync is outward, parity is verified. |
| CR-02 + CR-03 | One logical owner; routes and fact-free pointers may repeat, substantive facts may not. |
| CR-05 + CR-15 | Atomic propagation where proportionate, disclosed bounded lower-authority lag, completion gate, and scheduled reconciliation. |
| CR-06 + CR-07 | Honest non-vacuous anchors, claim-granular assurance coverage, and unresolved status until an admitted validator exists. |
| CR-08 + CR-09 + CR-10 | Stamps require semantics and triggers; freshness dimensions follow coupling; prescribed assurance must actually run. |
| CR-11 + CR-12 + CR-13 | Visible correction, real transitional-value re-evaluation, and bounded/dated/pruned recency layers. |
| CR-14 | New documents require a genuinely new invariant/contract or a deliberate volatility split. |
| CR-16 | Volatile multi-copy snapshots have a scoped owner, effective refresh, and authorized synchronization or a link. |
| CR-04 + CR-17 + CR-18 | Local stale-file, browser-topology, and launcher details do not port; only separately owned routing, consent, and deliberate-selection residues remain. |
| CR-19 | The checkpoint-approved five-class taxonomy separates existence conditions from duty triggers. |

Qualification preservation is also exact:

- Recent-synthesis-only rows `P-authority-ownership-08` and `P-provenance-records-16` remain newer/provisional and early-audit.
- The recent-only subclauses of `P-authority-ownership-01`, `P-change-propagation-{04,08}`, `P-structured-maps-06`, and `P-routing-doc-structure-09` are omitted, generalized, or visibly qualified as their records require.
- All five DNG records retain the principle and exclude the local mechanism: `P-structured-maps-09`, `P-provenance-records-{18,23}`, `P-agent-conduct-22`, and `P-interpretation-pitfalls-12`.
- Retired lessons `P-provenance-records-{21,22}` and `P-agent-conduct-22` appear as bounded lifecycle lessons, not resurrected operating mechanisms.
- No specimen decay-rate number appears. Structure signals establish eligibility only; the addendum's separate adoption decision prevents the 125-record catalog from becoming a mandate list.

## Findings and severity counts

| Severity | Count | Result |
|---|---:|---|
| Blocker | 0 | No missing PID, invalid required identity, exclusion resurrection, or unaccounted active record. |
| Major | 0 | No missing invariant, false carry/theme, material target mismatch, or dishonest adaptation. |
| Minor | 0 | No broken H2, stale target note, qualification loss, residue ambiguity, or fingerprint mismatch. |

No repair is required.

## Controlled identities and post-write stability

The combined portable identity is SHA-256 over a UTF-8 manifest in bytewise lexicographic relative-path order, with each line exactly `<relative-path>\t<file-sha256>\n`.

| Controlled input | SHA-256 before report write | SHA-256 after report write |
|---|---|---|
| `portable/ADOPTION.md` | `b3b743ff155639b661a0e8853d83a2a79f15a194d354a0fa2f7b6c18d3b6b43a` | `b3b743ff155639b661a0e8853d83a2a79f15a194d354a0fa2f7b6c18d3b6b43a` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/START.md` | `45012fceb5dc686b041f81a5ce56f778b121938c87b499a451e368a66f84b282` | `45012fceb5dc686b041f81a5ce56f778b121938c87b499a451e368a66f84b282` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |
| **Combined portable manifest** | `6c8c9b62b19127e4cdcdd2ae430132197b8d06dded7bd9fbab742a8e959125d2` | `6c8c9b62b19127e4cdcdd2ae430132197b8d06dded7bd9fbab742a8e959125d2` |
| `_provenance/inventory/DISPOSITION.md` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` | `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` |

Post-write conclusion: all eight controlled identities are byte-for-byte stable. Creating this report changed none of the portable, disposition, or approval-addendum inputs.

## Final determination

**PASS.** The R15 portable candidate is completely and honestly forward-traceable from the current 140-record inventory. All 125 active records terminate in an exact mapped target or the single justified not-port; every carried/themed invariant survives at comparable force; every adaptation names its real loss; all stubs and exclusions close through sanctioned owners; and the controlled identities match the required R15 state.

## Dated correction — 2026-07-13

The historical sentence “Exactly 56 PID rows differ from `HEAD`: 22 status changes, two target-only changes, and 32 note-only changes” and the heading “Target-only changes: 2 PIDs” use an imprecise label. The two rows were **target changes without status changes**; their notes changed too. The corrected exclusive accounting is **22 rows with status changes, 2 rows with target changes but no status change (and accompanying note changes), and 32 rows with note changes only**. The disposition totals, fingerprint, and forward-trace result are unchanged. This appended correction preserves the original R15 text as history; R15's separate final-generation status is superseded by the later review generation.
