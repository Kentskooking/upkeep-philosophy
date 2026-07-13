# Phase 4 R16 forward traceability audit

- **Audit date:** 2026-07-13
- **Producing actor:** delegated trace-review subagent `/root/verify_reviews`
- **Review contract:** this R16 trace turn was freshly delegated after the candidate freeze with read scope `portable/` plus `_provenance/`; prior verdicts were not accepted as evidence. The actor was distinct from the primary executor and the blind-review actor, produced both R16 trace reports, and did not edit any controlled input.
- **Direction:** authoritative inventory record -> disposition -> current portable owner
- **Audited portable identity:** `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e`
- **Disposition identity:** `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836`
- **Phase 4 approval-addendum identity:** `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64`
- **Verdict:** **PASS**
- **Findings:** **0 blockers / 0 majors / 0 minors**

All 140 inventory records have exactly one current disposition. The 125 active records consist of 124 rows with resolvable portable targets and one explicit, justified `not-ported` row. The other 15 records are exactly the eight approved exclusions and seven merge stubs. Direct source-record-to-target comparison found comparable operative force for all 73 `carried` rows, identifiable operative clauses for all 19 `merged-into-theme` rows, and an accurate loss statement for all 32 `adapted` rows.

## Scope, authority, and method

I read the current 912-line five-file portable candidate and the current provenance evidence: `_provenance/PRINCIPLE_INVENTORY.md`, all nine `_provenance/inventory/groups/*.md` files, `_provenance/inventory/DISPOSITION.md`, `_provenance/inventory/EXCLUDED.md`, `_provenance/CHECKPOINT.md`, `_provenance/CONTRADICTION_REGISTER.md`, `_provenance/synthesis-spec.md`, and `_provenance/PHASE4_APPROVAL_ADDENDUM.md`. Historical Phase 4 reports were used only to identify the known strength-sensitive population and the reproducible `HEAD`-to-current comparison; no earlier verdict was accepted as proof.

The current evidence was checked in this order:

1. Rebuilt the 140-PID roster from the nine group files and reconciled it with the master inventory and disposition.
2. Parsed every disposition into PID, status, file, H2, and note; rejected duplicates, missing rows, unknown statuses, and unresolved targets.
3. Compared every non-stub record's statement, invariant, prevented failure, activation, mechanism analysis, evidence qualification, and do-not-generalize field with its disposition and actual portable target.
4. Required `carried` to preserve outcome, applicability, trigger, and comparable force; required `merged-into-theme` to survive as an identifiable operative clause; required `adapted` to disclose the actual stripped, corrected, narrowed, or conditioned leg.
5. Resolved every merge stub to an active canonical PID and reconciled the exclusion roster and sanctioned residues.
6. Recomputed all controlled hashes before report creation and again after report creation.

The governing decisions applied were:

- The Phase 2 checkpoint approves the five-file responsibility architecture, the 125-record traceability-catalog model, qualitative rather than specimen-numbered decay, and the five-class activation taxonomy through CR-19.
- The Phase 4 approval addendum alone authorizes signal -> eligibility -> separate adoption gate, the descriptive-truth/normative-authority split, and agent-maintained or agent-operated repositories as the primary success target.
- The open contradiction register supplies synthesis questions and shared invariants; its local instances are not portable authority by themselves.

## Mechanical reconciliation

| Check | R16 result |
|---|---:|
| Group-record headings | 140 total / 140 unique |
| Master-inventory PID rows | 140 total / 140 unique |
| Disposition PID rows | 140 total / 140 unique |
| PID-set differences | 0 |
| Active records | 125 |
| Active mapped rows | 124 |
| Active `not-ported` rows | 1 |
| Checkpoint exclusions | 8 |
| Merge stubs | 7 |
| Portable H2 headings | 29 |
| Distinct disposition targets | 15 |
| Invalid file or H2 targets | 0 |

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

The active count is exactly `140 - 8 exclusions - 7 stubs = 125`; the active `not-ported` record remains part of the active trace catalog.

## Complete target ledger: all 124 active ported rows

Brace notation abbreviates only the numeric suffix of a fully written PID prefix. Every active ported PID appears exactly once.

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

The file totals are 30 routed rows in `PRINCIPLES.md`, 78 in `STRUCTURES.md`, and 16 in `METABOLISM.md`. `START.md` and `ADOPTION.md` implement routing/self-maintenance and two-entry adoption procedures under the checkpoint-approved five-file responsibility architecture rather than owning unique inventory PID rows. The checkpoint approved those file responsibilities; it did not pre-approve every procedure sentence later synthesized into them. Their procedural claims receive direct backward-trace review rather than being mislabeled as PID targets.

The R16 edits to `START.md` and `ADOPTION.md` do not move or alter a PID disposition. The corrected Entry A/B predicate fixes which checkpoint-approved starting-state procedure applies while preserving the existing authority model; the accounted-outcome sentence reconciles the already-existing skip, bounded-residual, and split branches with the final closure gate. Neither edit weakens an inventory invariant or creates a new disposition.

## Complete carried and themed strength ledger

Each full population was checked against the current group record and current target.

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

The themed clauses remain separately identifiable: mandatory high-stakes verification; simulation disclosure; independent report verification; map landing in propagation; removal footprints; gap capture; structured audit-output caveats; risk-selected review independence; state-bound approvals; deliberate heavy-procedure selection; durable rejection; orchestration ledgers; contract-complete handoffs; consent-gated verification; preserved reference state; gated ingress; preview-first maintenance; trust-boundary pre-gates; and compose-before-create control.

### Strength-sensitive comparisons

| PID | Current comparison | Result |
|---|---|---|
| `P-agent-conduct-12` | The source requires mechanical control for every safety-relevant prose boundary. Kernel principle 2 permits proportionate administrative, physical, supervisory, separation-of-duty, or review assurance, or a disclosed advisory gap. | `adapted`; lost mechanical force is explicit. |
| `P-agent-conduct-14` | The source requires redundant protected-core enumeration and machine rejection. The envelope requires a canonical protected-core contract, preservation across representations, and controlled ingress, but leaves representation and assurance host-defined. | `adapted`; mechanism and force loss are explicit. |
| `P-routing-doc-structure-06` | The source prefers machine-readable runtime refusal. Owner Documents retains declared exclusion, owner, and effective assurance but permits administrative/review controls with residual-risk disclosure. | `adapted`; mechanical refusal is optional. |
| `P-structured-maps-09` | The source's portable core is local measurement of change concentration; the concrete hotspot list is DNG. The target derives any list locally and makes pairing/epoch annotations optional. | `adapted`; no local list leaked. |
| `P-provenance-records-04` | The source requires machine-resolvable repository/run/rollback identifiers. The target uses the most durable available host-native identifier and discloses re-verification limits. | `adapted`; runtime and machine-resolution assumptions are removed. |
| `P-provenance-records-17` | Commit-hash anchoring was conditional; the sanctioned core is bounded, dated, pruned transition orientation. The target preserves that core and host-native change-event/source-revision anchors where coupling supports them. | `carried` remains comparable. |

The host-neutral rewrite does not receive an automatic presumption of equal strength. Direct comparison also requires adaptation for `P-agent-conduct-{02,03}`, `P-freshness-live-truth-06`, and every row in the loss ledger below.

## Complete adaptation-loss ledger

| PID | Verified loss, correction, or conditioning |
|---|---|
| `P-authority-ownership-01` | Software-runtime apex, universal operator-over-prose rung, total eight-rung order, and designation-plus-freshness authority formula are not carried; descriptive evidence and normative authority are separated. |
| `P-authority-ownership-07` | A machine tool and no-executable-substrate dormancy become a maintained procedure executable by its intended actor. |
| `P-verification-evidence-02` | Explicit status for every claim narrows to material/uncertain claims, decision evidence, inference/history, and close-out, with a declared low-risk default convention. |
| `P-verification-evidence-05` | Fixed per-edit/global cadence, command maps, universal closer, and software-specific baseline machinery are stripped. |
| `P-verification-evidence-14` | Unconditional zero-context review and automatic-defect treatment become risk/availability-conditioned evidence with a disclosed fallback. |
| `P-verification-evidence-15` | Universal executable guards become feasible, authorized, cost/risk-admitted automation with a named non-automated assurance fallback. |
| `P-change-propagation-02` | Maintained checklist externalization is not required before a miss or recurring class; ad hoc enumeration remains mandatory. |
| `P-structured-maps-02` | A companion human guide is conditional on human use or governing accessibility/oversight; another maintained definition may serve. |
| `P-structured-maps-05` | A maintained pointer map is gated; direct source anchors or the owner preserve pre-signal grounding. |
| `P-structured-maps-09` | Imported hotspots and mandatory pairing/phase constraints are removed; locally measured concentration controls any list. |
| `P-freshness-live-truth-02` | Authenticated retained evidence may govern bounded point-in-time claims; the unconditional snapshot ban is removed. |
| `P-freshness-live-truth-06` | Exact mechanically rerunnable commands become a reproducible scope-matched assurance procedure under a risk/scale condition. |
| `P-provenance-records-02` | Per-session shards and a particular index format become host-native optional manifestations. |
| `P-provenance-records-04` | Universal machine-resolvable repository/run identifiers become durable host-native identifiers with explicit re-verification limits. |
| `P-provenance-records-07` | Present-tense guidance inside frozen history becomes an as-of takeaway or non-substantive route to the current owner. |
| `P-provenance-records-11` | Exact commit/restore/tag/command coordinates become host-native recovery, mitigation, recall, or explicit irreversibility. |
| `P-provenance-records-18` | Newest-date precedence is limited to reconstruction within one record series; correction must remain visible. |
| `P-provenance-records-20` | Verbatim archives and path stubs are conditional on governing retention, privacy, security, and erasure duties. |
| `P-provenance-records-23` | The undated root scratch mechanism is rejected; durable consultations use dated, owned, routed records. |
| `P-provenance-records-24` | Additive audit mutation is not presumed safe; compatibility must be proved or metadata stays separately linked. |
| `P-agent-conduct-02` | Minimal write surface and fixed permission tiers are stripped; the visible task-mode scope wall remains. |
| `P-agent-conduct-03` | Every commit as certification and universal explicit commit authorization become host-mapped capture versus authorized certification. |
| `P-agent-conduct-12` | Mandatory mechanical pairing becomes proportionate host assurance or an explicit advisory gap. |
| `P-agent-conduct-14` | Redundant enumeration and universal machine rejection become a canonical protected-core contract and controlled ingress. |
| `P-agent-conduct-16` | Projection-only exchange and a canonical original that never travels become one option beside governed custody transfer. |
| `P-agent-conduct-22` | The retired stateless-executor protocol is omitted; only its epoch-scoped retirement lesson ports. |
| `P-agent-conduct-23` | Universal history exclusion and mandatory machine exclusion become host retention classification and exact-set certification. |
| `P-routing-doc-structure-06` | Machine-readable refusal becomes one assurance option among mechanical, administrative, and review controls. |
| `P-interpretation-pitfalls-04` | Persist-both-fields instrumentation is not universal; requested/effective distinction and absence semantics remain. |
| `P-interpretation-pitfalls-11` | Product-specific probes are removed; observable-plus-interpretation and healthy-versus-regression contrast remain. |
| `P-interpretation-pitfalls-12` | Environment-specific recipes do not port; exact recipe fidelity is conditional, with failed alternatives retained. |
| `P-interpretation-pitfalls-15` | Non-production labeling ports; product-specific behavioral isolation/fallback is not imposed universally. |

Result: **32/32 adaptation notes identify the actual loss; no adapted row is silently stronger or weaker than its note claims.**

## Disposition fingerprint and current change accounting

The disposition SHA-256 is `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836`. The reproducible baseline is repository `HEAD` `92085e99904774d5ed8d30e24c15233fd6c941f6`, whose disposition Git blob is `d933771214ff95f3e5be9b1092f766129128ef34`; the current working-tree blob is `70d14bf705f14b593752fc692a9855656dd97bd0`.

| Status | `HEAD` | R16 current | Delta |
|---|---:|---:|---:|
| carried | 91 | 73 | -18 |
| adapted | 11 | 32 | +21 |
| merged-into-theme | 23 | 19 | -4 |
| not-ported | 0 | 1 | +1 |
| excluded | 8 | 8 | 0 |
| merge stub | 7 | 7 | 0 |
| **Total** | **140** | **140** | **0** |

Exactly 56 PID rows differ from `HEAD`: **22 rows with status changes, 2 rows with target changes without status changes (with note changes), and 32 rows with note changes only**.

### Status changes: 22 PIDs

| Before -> after | PIDs |
|---|---|
| carried -> adapted (18) | `P-verification-evidence-{02,14,15}`; `P-change-propagation-02`; `P-structured-maps-{02,05}`; `P-freshness-live-truth-{02,06}`; `P-provenance-records-{02,04,07,11,20}`; `P-agent-conduct-{02,03,12,23}`; `P-routing-doc-structure-06` |
| merged-into-theme -> adapted (3) | `P-authority-ownership-07`; `P-agent-conduct-{14,16}` |
| merged-into-theme -> not-ported (1) | `P-authority-ownership-09` |

### Target changes without status changes: 2 PIDs

| PID | Before -> after | Note status |
|---|---|---|
| `P-verification-evidence-11` | `PRINCIPLES.md § The Conduct Envelope` -> `METABOLISM.md § Rule Audit` | note changed with target |
| `P-provenance-records-25` | `PRINCIPLES.md § The Conduct Envelope` -> `METABOLISM.md § Rule Audit` | note changed with target |

The current target owns the general audit-output record and simulation/caveat disclosure; the conduct envelope adds only delegated cross-actor fields. Both rows also carry accompanying note changes.

### Note changes only: 32 PIDs

`P-authority-ownership-{01,05,08}`; `P-verification-evidence-{05,09}`; `P-change-propagation-{05,10}`; `P-structured-maps-{06,09,10,15}`; `P-freshness-live-truth-{04,08}`; `P-provenance-records-{01,16,17,18,19,22,24}`; `P-agent-conduct-{04,08,11,13,17,18,20}`; `P-routing-doc-structure-{01,03,07,09,14}`.

All 56 changed rows and all 84 unchanged rows were checked against current evidence and current targets; an unchanged label was not treated as proof.

## Not-port, stubs, exclusions, and qualifications

`P-authority-ownership-09` is the sole active not-port. Its entitlement-gated local-record plus later vendor-populate/readback sequence is an integration incident, not a universal upkeep rule. Canonical source, directional mirror verification, optional external availability, and local fallback remain independently owned by `P-authority-ownership-{03,04,06}` and `P-verification-evidence-12` without recreating the incident.

All seven merge stubs resolve to active canonical rows:

- `P-verification-evidence-06` -> `P-change-propagation-08`;
- `P-structured-maps-01` -> `P-change-propagation-04`;
- `P-freshness-live-truth-07` -> `P-interpretation-pitfalls-03`;
- `P-routing-doc-structure-12` -> `P-change-propagation-07`;
- `P-routing-doc-structure-16` -> `P-provenance-records-08`;
- `P-routing-doc-structure-17` -> `P-provenance-records-07`;
- `P-interpretation-pitfalls-08` -> `P-provenance-records-10`.

The eight checkpoint exclusions remain exactly `P-verification-evidence-{07,08,10,16,17}` and `P-agent-conduct-{06,07,19}`. Their sanctioned residues remain with existing PIDs; none is promoted at excluded strength. This is **eight checkpoint exclusions plus one separate active not-ported record**, not a combined exclusion count.

Evidence-age and DNG qualifications remain visible:

- `P-authority-ownership-08` and `P-provenance-records-16` remain newer/provisional and early-audit;
- the recent-only subclauses of `P-authority-ownership-01`, `P-change-propagation-{04,08}`, `P-structured-maps-06`, and `P-routing-doc-structure-09` are omitted, generalized, or visibly qualified;
- DNG controls remain effective for `P-structured-maps-09`, `P-provenance-records-{18,23}`, `P-agent-conduct-22`, and `P-interpretation-pitfalls-12`;
- no specimen decay number appears in the portable corpus;
- the addendum's two-stage decision prevents the trace catalog from being read as 125 adoption mandates.

## Findings and severity counts

| Severity | Count | Result |
|---|---:|---|
| Blocker | 0 | No missing PID, invalid controlled identity, exclusion resurrection, or unaccounted active record. |
| Major | 0 | No missing invariant, false carry/theme, material target mismatch, or undisclosed strength loss. |
| Minor | 0 | No broken target, stale disposition note, qualification loss, residue ambiguity, change-accounting error, or fingerprint mismatch. |

No repair is required.

## Controlled identities and post-write stability

The combined portable identity is SHA-256 over a UTF-8 manifest in bytewise lexicographic relative-path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Controlled input | SHA-256 before report write | SHA-256 after report write |
|---|---|---|
| `portable/ADOPTION.md` | `bfe21e2fa4745ad3ee269850ed033bf1f81d5b1ddacbcd51600924731c8a963c` | `bfe21e2fa4745ad3ee269850ed033bf1f81d5b1ddacbcd51600924731c8a963c` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/START.md` | `4bb046d5230221d87a7f8e27de2081204d8c95c5944c6a9c6ca6796601737004` | `4bb046d5230221d87a7f8e27de2081204d8c95c5944c6a9c6ca6796601737004` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |
| **Combined portable manifest** | `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e` | `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e` |
| `_provenance/inventory/DISPOSITION.md` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` | `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` |

Post-write conclusion: all eight controlled identities are byte-for-byte stable. Creating this report changed none of the portable, disposition, or approval-addendum inputs.

## Final determination

**PASS.** The R16 portable candidate is completely and honestly forward-traceable from the current 140-record inventory. All 125 active records terminate in an exact mapped target or the single justified not-port; every carried/themed invariant survives at comparable force; every adaptation states its real loss; all stubs and exclusions close through sanctioned owners; and the controlled identities match the frozen R16 state.
