# Phase 4 R6 Forward Traceability Audit

## Verdict

**PASS** — 0 blockers, 0 majors, 0 minors.

The complete 140-record provenance universe reconciles to the frozen R6 portable corpus: 125 active records, 8 checkpoint exclusions, and 7 merge stubs. Every routed target resolves, every active record has exactly one disposition, adaptations preserve the portable invariant at the strength claimed, qualifications remain visible where their content ports, and catalog placement does not turn evidence records into standalone mandates.

## Scope and isolation

Read scope was limited to `portable/` and `_provenance/`. No source repository or `.git` content was opened.

The authoritative forward-trace evidence comprised:

- the five frozen portable files;
- `_provenance/PRINCIPLE_INVENTORY.md` and all nine `_provenance/inventory/groups/*.md` record sets;
- `_provenance/inventory/EXCLUDED.md` and `_provenance/inventory/DISPOSITION.md`;
- `_provenance/CHECKPOINT.md`, `_provenance/CONTRADICTION_REGISTER.md`, and `_provenance/synthesis-spec.md`;
- `_provenance/README.md` for provenance-directory authority and evidence-label conventions.

Prior audit reports were not used as trace evidence. This report is the only file written.

## Frozen portable hashes

| File | SHA-256 |
|---|---|
| `portable/START.md` | `b768d783b6977d0580773b17de2388be2fecad43110397c68816eab6b77bb0f8` |
| `portable/PRINCIPLES.md` | `c166221dcbd8070c5ff3150e2f3f8983b0a68ece70a263b3379403381741c167` |
| `portable/STRUCTURES.md` | `13a175097ead5c736355e3edf69bfb110bd3b58ee46c4ffc91e0ae0557290e5d` |
| `portable/METABOLISM.md` | `66282e39b5025b292a562b6728f05bccd9cd3aa888941ceeb4ff98bb0a76d335` |
| `portable/ADOPTION.md` | `648f0330b7728c94d6367ad3f49480edc6d9c16e6b5f932ff015fa9154aa9717` |

## Method

1. Rebuilt the record universe independently from the 140 group-record headings and compared it with the master index and disposition table.
2. Parsed every disposition for PID, disposition strength, owning portable file and top-level section, and note; checked PID uniqueness and target existence against the frozen portable headings.
3. Checked all merge stubs for a resolvable, non-stub canonical PID and compared the eight excluded rows with the authoritative exclusion roster and residue routes.
4. Re-read each active record's statement, scope tier, source class, activation model, recent-synthesis qualification, and do-not-generalize field, then compared its disposition note and actual portable substance at the named target.
5. Tested `carried`, `adapted`, `merged-into-theme`, and `not-ported` at their declared strengths. Mechanism stripping was accepted only where the portable invariant, failure protection, condition, and duty remained; a heading or keyword match alone did not count.
6. Traced the checkpoint amendments, synthesis assignments, all contradiction-register resolutions, recent-only content, DNG restrictions, and excluded-record residue into the portable result.
7. Checked the catalog globally: a disposition into `STRUCTURES.md` is governed by its eligibility signal, recorded adoption decision, attached constitution, and retirement path; inventory membership alone cannot activate it.

## Mechanical reconciliation

| Check | Result |
|---|---:|
| Group-record headings | 140 total, 140 unique |
| Disposition rows | 140 total, 140 unique |
| Group PIDs missing from disposition | 0 |
| Disposition PIDs missing from groups | 0 |
| Active records | 125 |
| Excluded records | 8 |
| Merge stubs | 7 |
| Exclusion-roster mismatches | 0 |
| Broken merge-stub targets | 0 |
| Routed active records | 124 |
| Deliberately not ported active records | 1 |
| Invalid portable file/section targets | 0 |

Disposition counts across the 140 rows are 78 `carried`, 26 `adapted`, 20 `merged-into-theme`, 1 `not-ported`, 8 `excluded`, and 7 `merge stub`. The 124 routed active records have one owning target each: 78 in `STRUCTURES.md`, 32 in `PRINCIPLES.md`, and 14 in `METABOLISM.md`. `START.md` practices routing and corpus governance, while `ADOPTION.md` operationalizes entry; neither claims a unique inventory row, matching the synthesis contract.

The master metadata also recomputed exactly:

| Dimension | Recomputed active counts |
|---|---|
| Scope strength | 96 CORE; 29 SUPPORTING |
| Activation | 12 constitutional; 24 artifact-conditional; 76 event-triggered duties; 10 risk/scale-conditional; 3 phase-dependent |
| Source class | 84 primary-only; 39 primary plus secondary; 2 secondary-only |

Active counts by evidence group are 9 authority/ownership, 11 verification/evidence, 10 change/propagation, 15 structured/maps, 7 freshness/live-truth, 25 provenance/records, 20 agent/conduct, 14 routing/document-structure, and 14 interpretation/pitfalls: 125 total.

## Substantive forward-trace findings

### Targets, strength, ownership, and activation

All named targets exist and carry the stated substance rather than merely adjacent vocabulary. Constitutional conduct is present in the twelve-principle kernel; conditional conduct is in the envelope; structure-owned material is subordinate to the catalog's common eligibility and adoption model; rule-birth, audit, and death material is in `METABOLISM.md`. Cross-file pointer carriers defer to the one disposition owner identified in `DISPOSITION.md`.

The 78 `carried` rows retain comparable outcome strength. The 26 `adapted` rows visibly perform the declared rescoping: source mechanisms, fixed repository assumptions, universal-machine claims, or overbroad authority rules are removed while the evidence-backed invariant remains. The 20 themed merges preserve each input's distinct operative clause inside a compound rule or explicitly routed secondary application.

The sole active `not-ported` row, P-authority-ownership-09, is complete and justified: its entitlement-gated local-record/vendor-readback incident was declined as a universal rule. Its independent generic content remains owned by canonical-source, directional-mirror, local-policy, and optional-external records; no portable gap or hidden standalone entitlement mandate results.

### Exclusions and merge stubs

The eight excluded PIDs match `EXCLUDED.md` exactly. None reappears as a standalone mandate. Their in-scope residue is present only through the named active owner: completion honesty, observed evidence, registry curation, measured-record caveats, surgical scope, realignment, and reported degradation. Product-debugging order, product-run success methodology, reproduction hygiene, product-eval gates, numeric tuning gates, WIP limits, automation-autonomy defaults, and quota-frugality policy remain excluded.

All seven stubs resolve to active canonical records:

- P-verification-evidence-06 → P-change-propagation-08
- P-structured-maps-01 → P-change-propagation-04
- P-freshness-live-truth-07 → P-interpretation-pitfalls-03
- P-routing-doc-structure-12 → P-change-propagation-07
- P-routing-doc-structure-16 → P-provenance-records-08
- P-routing-doc-structure-17 → P-provenance-records-07
- P-interpretation-pitfalls-08 → P-provenance-records-10

### Recent-only and do-not-generalize qualifications

Both recent-synthesis-only principles remain conspicuously qualified where their content ports:

- P-authority-ownership-08's derivative default-deny rule is labeled newer, less field-tested, and early-audit in `STRUCTURES.md § Mirrors And Derived Copies`.
- P-provenance-records-16's automation-admission and gap-recording rules are explicitly provisional, early-audit defaults in `METABOLISM.md § When Not To Add Process`; the guard catalog repeats that qualification.

The five recent-only subcomponents are handled correctly. The source-specific total authority ladder, fixed four-artifact set, and fixed nine-condition conjunction are not imposed as universal forms; their independently supported outcomes are generalized. The explicit placeholder ban and frozen-to-maintained subordination wording do port, and each is explicitly marked newer or less field-tested with an early-audit requirement.

All five DNG records preserve the principle while excluding the local mechanism:

- hotspot content must be host-measured and never imported;
- corrections require visible revision markers and limit newest-date precedence to reconstruction within one series;
- expensive consultations become dated, owned, routed records rather than an undated scratch mechanism;
- memoryless-executor protocol content appears only as an epoch-scoped retirement lesson;
- exact recipe reuse is conditional on the owning contract, with no environment-specific recipe ported.

### Contradiction and synthesis closure

The eighteen synthesis-deferred contradiction families have portable resolutions at the intended owners: per-pack mirror direction; pointer-versus-fact duplication; routing residue; atomic propagation plus bounded-lag backstop; claim-granular validation and unresolved contested results; stamp semantics, freshness-dimension selection, and only-running assurance; visible record correction; scheduled re-evaluation of transitional values; dated/pruned recency layers; the genuinely-new-owner criterion; real maintenance triggers for every document; designated owners and synchronization for multi-copy snapshots; two-sided boundary documentation and consent-gated verification; and deliberate, early-audited invocation policy for heavyweight procedures. CR-19's adopted activation taxonomy is implemented by the kernel/artifact/event/risk/phase model and its existence-condition/duty-trigger split.

### Catalog is not a mandate list

No inventory record becomes a project-wide prescription merely because its disposition points into the catalog. `STRUCTURES.md § How Structures Earn Their Existence` makes exact signals establish eligibility only, requires a governing mandate or recorded value/risk/upkeep comparison before adoption, binds owners and thresholds, retrofits existing members, starts an audit clock, and supplies retirement. `ADOPTION.md` repeats this as a watch-and-decide process for both entry paths. Earlier overrides state their own narrower existence conditions and sanctioned pre-structure homes. This satisfies the checkpoint amendment that the 125 active principles are a traceability catalog, not 125 independent mandates.

## Findings and counts

| Severity | Count | Concrete trace defects |
|---|---:|---|
| Blocker | 0 | None. |
| Major | 0 | None. |
| Minor | 0 | None. |

## Final determination

**PASS.** The frozen R6 portable corpus is completely and honestly forward-traceable from the authoritative 140-record provenance inventory. No missing row, broken target, strength promotion, ownership error, activation leak, qualification loss, excluded-rule resurrection, merge-stub orphan, or substantive trace defect remains.

## 2026-07-13 strength-accounting erratum

The blanket statements above that all 78 `carried` rows retained comparable strength and all 20 themed merges preserved their operative clauses are withdrawn. A systematic final recheck against the group evidence found six rows whose host-neutral synthesis loses mandatory source mechanisms or normative strength: P-agent-conduct-02, P-agent-conduct-03, P-agent-conduct-12, P-agent-conduct-14, P-freshness-live-truth-06, and P-routing-doc-structure-06. The final dispositions are 73 `carried`, 32 `adapted`, 19 `merged-into-theme`, 1 `not-ported`, 8 `excluded`, and 7 `merge stub`. The R7 forward trace, using the final `DISPOSITION.md` fingerprint, supersedes R6 strength accounting while preserving this report as historical review output.
