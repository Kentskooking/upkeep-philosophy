# Phase 2 adjudication — decisions on all 95 audit findings

Adjudicator: main-loop orchestrator, 2026-07-12. Inputs: the seven audit reports in this directory (evidence, coverage, consistency, active-source, scope, dedup, activation) and my pre-audit positions in `phase2-adjudication-prep.md` (written before reading any auditor output; the auditors and I converged on scope and activation independently, which raises confidence in both).

Verdict counts: **ACCEPTED 93, REJECTED 1 (with the auditor's own fallback applied), MODIFIED 1.** No finding was left unadjudicated.

Net effect once applied: 138 active principles → **125 active** (8 excluded as out-of-mission-scope, 5 absorbed by merges), plus 11 rescoped statements, 3 splits (clause moves, no new pids), ~30 activation reclassifications under a defined taxonomy, and a set of factual/consistency corrections. Nothing is deleted: excluded and absorbed records remain in their group files as full records under an exclusion/merge banner, for traceability review.

---

## A. Scope findings (26) — ALL ACCEPTED

### A1. EXCLUDE (8 blockers). Mark each full record with a banner line directly under its `###` heading: `> **EXCLUDED FROM PORTABLE SCOPE (2026-07-12 adjudication)** — <one-line reason>. See inventory/EXCLUDED.md.` Do not delete any content.
- P-verification-evidence-07 — debugging methodology; doc-adjacent residue owned by P-authority-ownership-07.
- P-verification-evidence-08 — run-success verification technique; superficial-signal clause already in P-change-propagation-08 (post-merge home of VE-06).
- P-verification-evidence-10 — reproduction hygiene; evidence-integrity residue in P-verification-evidence-09/11.
- P-verification-evidence-16 — product eval-set change management; residues → P-provenance-records-05 and rescoped P-structured-maps-16.
- P-verification-evidence-17 — product tuning gate; note the documented-evidence-bar residue under the provenance-records family.
- P-agent-conduct-06 — generic WIP-limit change management; lineage note stays inside P-agent-conduct-22's lesson text.
- P-agent-conduct-07 — agent-harness autonomy governance.
- P-agent-conduct-19 — API-quota spending policy; report-degradation residue owned by the completion-gate principle.

Create `inventory/EXCLUDED.md`: one entry per excluded pid — pid, title, one-paragraph reason, residue routing (where any in-scope fragment now lives), pointer to the full record in its group file. Note in its header that exclusions are mission-scope decisions (documentation/map/instruction upkeep), not judgments that the principles are wrong.

### A2. RESCOPE (11 majors). Rewrite each record's **Statement** per the scope auditor's suggested fix (phase1-scope-audit.md carries the full wording); keep the old statement in the record as `- **Pre-rescope statement (2026-07-12):** ...` for traceability; add banner `> **RESCOPED to mission (2026-07-12 adjudication)**`:
- P-verification-evidence-03 (claim-verification proportionality; works-claims enter records only after one observed pass)
- P-verification-evidence-04 (stakes invert proportionality — fold as the risk-modifier clause of VE-03's rescoped statement; keep as its own record with the clause-level statement)
- P-verification-evidence-05 (verification recipes are maintained owner-doc content; doc-only sessions close with a minimum mechanical check) — also append the coverage auditor's clause: embedded runnable command lines are themselves volatile maintained content needing an owner and refresh trigger.
- P-verification-evidence-11 (disclosure-as-principle; fidelity budget demoted to mechanism notes)
- P-verification-evidence-12 (instructions define present AND absent cases for optional externals; consider-merge note toward P-authority-ownership-06 recorded, not executed)
- P-change-propagation-02 (externalized crossed-surface checklist with docs/maps as equal surfaces)
- P-structured-maps-15 (object = the doc system's own durable records/provenance artifacts)
- P-structured-maps-16 (object = maintained doc-system registries; cross-link P-interpretation-pitfalls-07)
- P-interpretation-pitfalls-04 (documentation-of-interpretation core; persist-both-fields demoted to mechanism)
- P-interpretation-pitfalls-15 (labeling half is the principle; behavioral isolation referenced as protected invariant / P-IP-14 freeze content)
- P-provenance-records-24 (object = provenance metadata on the doc system's own maintained artifacts; pricing instance is illustration)

### A3. KEEP-BORDERLINE (7 grouped minors ≈ 25 pids). ACCEPT: add `- **Scope tier:** SUPPORTING — <the auditor's in-scope argument, one sentence>` to each record and foreground the doc-facing invariant in the Invariant line where the auditor asked:
- P-agent-conduct-01/02/03 (scope-preservation + provenance-substrate arguments)
- P-agent-conduct-04/05/09/10/11 + P-verification-evidence-13 (audit leg of the metabolism for delegated upkeep work; record the auditor's note that AC-04/05/09 are candidates for consolidation at synthesis)
- P-agent-conduct-15/16/17 (canonical-map/spec integrity; engineering halves marked mechanism-only)
- P-agent-conduct-13/20/21 (safety envelopes on operations the framework itself mandates; AC-21 kin to the prohibition/retirement-condition family)
- P-agent-conduct-08 (invocation policy as versioned instruction content; observed pattern, not doctrine) and P-agent-conduct-22 (retirement lesson only)
- P-authority-ownership-07/09, P-structured-maps-03/12, P-routing-doc-structure-11/14/15 (doc-facing invariant foregrounded; engineering halves do not port as mandates)
- P-provenance-records-13/25, P-interpretation-pitfalls-11/12 (record/doc-facing halves foregrounded)

All remaining unlisted active principles get `- **Scope tier:** CORE` (may be added as a single index-level statement plus per-record lines only where the tier is not CORE, to bound edit volume: every record without an explicit tier line is CORE by declaration in the index).

## B. Dedup findings (13) — 12 ACCEPTED, 1 REJECTED-WITH-FALLBACK

### B1. Merges (ACCEPT 5). Convention as at assembly: canonical record inherits merged rule ids, sources, mechanisms, conflicts; absorbed record body replaced by one-line stub `### P-x: MERGED INTO P-y (2026-07-12 adjudication)`; the absorbed record's full text moves into the canonical's file only where the auditor listed inheritances (otherwise summarize in Merged-from).
1. P-verification-evidence-06 → **P-change-propagation-08** (inherit gov-16+integration-25, skip-severity semantics, manual:/live: markers, checkpoint-on-required-skip, residual_risks, "Markdown renders" clause, 7514557/0b73b99).
2. P-structured-maps-01 → **P-change-propagation-04** (inherit dataflow-01+gov-06, sync-key mechanism, 48=48 parity, triplet co-update evidence 81e79a6 + ≥9 co-commits). Keep P-SM-10 and P-CP-05 separate.
3. P-routing-doc-structure-12 → **P-change-propagation-07** (inherit integration-11, new-file-exceptional clause, and CR-14 — the register entry must be retargeted to P-CP-07, not dropped).
4. P-interpretation-pitfalls-08 → **P-provenance-records-10** (inherit oraclecontent-15, repro-condition pinning, exhausted remedies, rationale-bearing version pins, falsifiable/self-aging framing; cross-ref P-IP-12; keep P-IP-07 and P-IP-09 separate; Monaco example's single home = merged P-PR-10).
5. P-freshness-live-truth-07 → **P-interpretation-pitfalls-03** (inherit oraclecontent-03, change-event-not-edit-date rule, commit anchors, co-commit-discipline coupling warning; retarget CR-09's idiom pairing to the merged record — the register text must now contrast P-FLT-05 stamps with P-IP-03's change anchors).

### B2. MERGE-4 (P-SM-13 → P-CP-03): **REJECTED**; apply the auditor's own fallback. Reason: CP-03 protects totality across change classes (class→owner routing); SM-13 protects completeness within one class's blast radius as a maintained artifact, on which P-SM-14 and P-FLT-06 structurally depend — merging would orphan those anchors for a marginal dedup gain. Apply: add the totality-vs-completeness distinction sentence and mutual cross-references to both records.

### B3. Splits (ACCEPT 3, clause moves; no new pids):
- SPLIT-1: move jsonblend-12's authority-pointer clause out of P-freshness-live-truth-01 into **P-structured-maps-05** (per-value authority-pointer variant; jsonblend-12 id noted in both records' Merged-from/cross-ref so traceability holds). P-FLT-01 becomes purely live-runtime.
- SPLIT-2: move figma-23's honest-empty-state / fill-condition-stub mechanism out of P-verification-evidence-09 into **P-provenance-records-14** ("honest absence marked at the point of temptation"); VE-09 keeps the pure evidence-class hierarchy; drop VE-09's lookalike-designation clause per B4.
- SPLIT-3: move the periodic/global-validation demand out of P-structured-maps-06 into **P-structured-maps-10** (widened to post-edit + periodic global validation), cross-reference from P-SM-06.

### B4. Annotation-level dedup notes (ACCEPT 4):
- P-AO-01 keeps the designation-plus-freshness-not-typography clause WITH explicit evidentiary cross-reference to P-PR-22/root-16 as the single evidentiary home.
- Add a shared-mechanism note (in PRINCIPLE_INVENTORY.md methodology): HEADLESS_PROTOCOL Confidence/Verified-against fields and UPKEEP_ATLAS §2 are single mechanisms/sources cited by multiple principles — never count as independent corroboration.
- P-VE-09: drop/cross-reference the lookalike-designation clause to P-AO-03; the request_json/request.json ruling's single owner = P-AO-03; P-IP-06 keeps only disambiguation-at-point-of-use.
- CR-04 becomes the single owner of the stale-ATLAS-listing defect; the three group narratives (authority-ownership conflict 4, P-PR-23's conflict note, interpretation-pitfalls group notes) get one-line pointers to CR-04 instead of full re-descriptions (trim only the redundant prose, keep each group's distinct analytical point).

## C. Active-source findings (3) — ALL ACCEPTED
- P-PR-23: keep only in demoted form (see also G below): re-ground the positive half in the dated/indexed decision-record practice (P-PR-02's evidence base); record explicitly that the sole cited source is vestigial, unindexed residue. Do not let it enter portable scope as an independent primary-supported rule — add `- **Scope tier:** SUPPORTING (demoted; evidence vestigial)` and keep do-not-generalize: yes.
- P-AO-01: demote the archive/AGENT_HANDOFF citation from Sources to Historical origin; net class "both" survives on active oracle-pack fragments.
- Normalize the three abbreviated image2image filenames (in P-VE-05, P-VE-07, P-SM-05) to full IMAGE2IMAGE_JSON_-prefixed paths. (P-VE-07 is excluded by A1 but fix its citation anyway — excluded records must still be accurate.)

## D. Consistency findings (5) — ALL ACCEPTED
- Index methodology: "Thirteen per-cluster extraction files" → "Twelve per-cluster extraction files (plus six git-archaeology files)".
- Index titles for P-PR-21/22 restored to negated lesson form ("[RETIRED LESSON] Do not rely on...", "[RETIRED LESSON] Never mark..."); soften index line 37 accordingly; P-AC-22's statement leads with the lesson.
- Add the P-FLT-05 divergence line to CR-19 (dataflow-10/figma-17 always-active vs kept trigger-activated). Note: after activation re-annotation (F), CR-19 gains a pointer to the new taxonomy.
- CR-19 preamble reword: "kept the model that best fits the protected invariant — sometimes the minority framing; per-merge rationale in the group records."
- Add a group-code legend (AO/VE/CP/SM/FL(T)/PR/AC/RD(S)/IP) to CONTRADICTION_REGISTER.md header.

## E. Evidence findings (3) — ALL ACCEPTED
- P-PR-07/08 origin lines: append "(session-dated; first committed 2026-04-18 / 2026-04-22)".
- P-SM-06: split the stale-anchor dating (WEB_WORKFLOW_LIST → 7da9bc1 2026-04-12; WEB_BATCH_DOWNLOAD → b912939 2026-04-23); conclusion unchanged.
- P-PR-07: "4+ times" → "3 times (plus one labeled variant)".

## F. Activation findings (37) — ALL ACCEPTED (1 MODIFIED, 3 mooted by scope drops)
### F1. Taxonomy (the root-cause finding, ACCEPTED — matches my pre-audit position §4):
Add to PRINCIPLE_INVENTORY.md (new section "Activation taxonomy, revised 2026-07-12") and cross-reference from CR-19:
- **constitutional** — object is the agent's own conduct or epistemics; binds every task from the first commit of any project; no existence condition.
- **artifact-conditional** — object is an artifact class; dormant until the first member exists, standing constitution of that artifact thereafter; retired with it. (Subtype of trigger-activated: the trigger is the artifact's creation.)
- **event-triggered duty** — fires per observable event (unchanged from trigger-activated).
- **risk/scale-conditional** — in force only under stakes/volatility/topology conditions (unchanged).
- **phase-dependent** — genuinely maturity-bound, reserved for rules whose *lesson* is epoch-scoped (e.g., P-PR-21).
Each re-annotated record separates **existence condition** from **duty trigger**.
### F2. Reclassifications (apply to each record's Activation line, preserving the old value as "(previously: X)"):
- → **constitutional (always-active)**: P-VE-06 (its content merges into P-CP-08 — carry the constitutional-honesty note into the merged record's activation line), P-AC-03 (promote).
- → **artifact-conditional** (existence condition in parentheses): P-AO-02 (a second document), P-AO-03 (a fact in 2+ artifacts), P-AO-05 (a routing/orientation doc), P-AO-08 (generated/exported/mirrored artifacts), P-SM-02 (a maintained machine artifact), P-SM-03 (a cross-boundary consumer), P-SM-04 (external round-trip), P-SM-05 (a behavioral summary doc), P-SM-07 (a curated map/inventory), P-SM-12 (a cross-system contract), P-SM-14 (an inventory/state contract), P-FLT-03 (a long-lived summary), P-FLT-04 (an enumeration mechanism + a tempted doc), P-PR-01 (the first document), P-PR-24 (provenance fields on maintained artifacts), P-AC-08 (a governed entry surface), P-AC-14 (a round-tripping artifact), P-AC-16 (a trust-boundary exchange), P-RD-04 (an operational doc), P-RD-05 (a second look-alike doc/system), P-RD-06 (an owner boundary where silence misleads), P-RD-09 (any document), P-RD-14 (a sidecar component), P-IP-15 (an escape hatch; also rescoped per A2).
- → **event-triggered**: P-PR-19 (content superseded in a still-used artifact), P-PR-22 (a decision being locked — lesson trigger; specimen arc stays historical), P-RD-01 (an agent entry file exists / second per-tool file proposed), P-RD-11 (existing members + proposed new member; near-immediate activation), P-SM-16 (a living registry is being curated; also rescoped), P-RD-12 (mooted as a record — merged into P-CP-07; apply to the merged record's activation note).
- P-AC-12: split — epistemic half constitutional; pairing/labeling duty artifact-conditional (a safety-relevant textual boundary exists).
- P-AC-07, P-VE-17: mooted (excluded per A1); no reclassification applied; note in EXCLUDED.md entries.
- P-PR-23: **MODIFIED** — accept the category-error diagnosis; resolution per C: keep the record demoted with activation **event-triggered** (an expensive external consultation is received) + do-not-generalize + vestigial-evidence note, rather than merging into P-PR-02 (the decay arc is distinct evidence worth its own record; merging would blur PR-02's clean positive evidence base).
### F3. Post-application accounting: recompute the index's activation table. Expected shape: constitutional ≈ 12–14; artifact-conditional ≈ 24–26; the rest event-triggered / risk-scale / phase-dependent (2: P-PR-21, P-AC-22).

## G. Coverage findings (8) — ALL ACCEPTED
- (major) Restore the when-NOT-to-add-automation clause as an explicit statement element of P-PR-16 ("add focused automation only where it validates a real contract without creating noisy churn"), flagged recent-synthesis-only like its parent. This is first-class mission content.
- Fold the clarifying-question discipline into P-agent-conduct-10 with both primary sources (feature-integration § First Response + phase-gate ask-only-when-gate-unsafe), as an ask-only-when-decision-relevant clause.
- P-CP-03: twelve → eleven change classes; note the extraction-layer origin of the miscount.
- Index methodology count fix (same as D1).
- Add "now/still density as a measurable drift indicator" as a mechanism/alternatives note under P-FLT-06, credited to the root extraction.
- P-VE-05: embedded-command-surfaces clause (already folded into A2's rescope).
- P-AO-08: add sub-clause — governance/synthesis artifacts must enter version control before being relied on; gitignored/untracked governance artifacts are structurally single-source evidence (two specimen demonstrations cited).
- P-PR-04: add note that evidence-identifier durability implies a retention expectation on the identified artifacts (image2image worksheet anomaly cited).

## H. Sequencing note for application
Apply B (merges/splits) FIRST, then A (scope banners/rescopes — some targets are post-merge records), then C/D/E/G (corrections), then F (activation re-annotation), then regenerate PRINCIPLE_INVENTORY.md tables to exactly match the group files (active count 125; excluded 8; merge stubs now 7 total: 2 assembly-time + 5 adjudication-time), and update CONTRADICTION_REGISTER.md (CR-9/14/19 retargets, legend, FLT-05 line). Log every applied action to audits/phase2-fixes.md. A recheck pass then verifies: stubs point at existing pids; index matches group files; every excluded pid has an EXCLUDED.md entry; every reclassified record shows old and new models; register references resolve.
