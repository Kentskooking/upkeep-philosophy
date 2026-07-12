# Phase 2 adjudication prep — independent positions formed BEFORE reading auditor output

Author: main-loop orchestrator, 2026-07-12, after a full read of PRINCIPLE_INVENTORY.md, CONTRADICTION_REGISTER.md, and all nine group files. Written before the seven-auditor workflow (wf_fba9a223-a9f) returned, so auditor findings can be compared against these positions rather than anchoring them.

Directive being executed: strict active-source, mission-scope, and cross-group deduplication audit; re-evaluate always-active classifications; then Phase 2 checkpoint. No portable synthesis.

---

## 1. Active-source position

The inventory already handles retired sources correctly in most places: archives and the 2026-07-12 retirement event are cited as *evidence of the metabolism* (P-provenance-records-19/20/21/22, P-agent-conduct-22, P-routing-doc-structure-01, P-freshness-live-truth-04's counter-rule), which is the legitimate-historical case, not retired-dependence. AGENT_CONSULT.md residue is correctly quarantined as possibly-unnecessary + do-not-generalize (P-provenance-records-23).

Watch items for auditor confirmation:
- P-authority-ownership-01 cites the archived AGENT_HANDOFF Operating Protocol as one of the primary partial-order precedents. Acceptable as historical corroboration, but the record's "both" class must not be read as *active* primary support for the total order — the record itself says this; keep the caveat when quoting.
- Every principle grounded solely in the uncommitted 2026-07-12 working tree (P-routing-doc-structure-01, P-provenance-records-20) is one session old; already flagged in group notes. No action beyond weighting.

## 2. Mission-scope position (per-pid verdicts)

Mission: keeping documentation, project maps, and agent-facing instructions truthful and aligned. Partition into CORE (directly governs doc/map/instruction upkeep), SUPPORTING (governs the safety/integrity of upkeep operations or of maintained artifacts; keep, clearly tiered), EXCLUDE (software-engineering or agent-operations content the specimen documents but which does not govern documentation upkeep; retain record in _provenance with reason, out of portable scope).

- authority-ownership: 01–08 CORE; 09 SUPPORTING (vendor-entitlement state ownership — the map-artifact angle is what matters).
- verification-evidence: 01,02,03,06,09,14,15 CORE; 05 CORE (docs ship their executable definition-of-done — a documentation mechanism); 11,13 SUPPORTING (labeling simulated evidence; testimony-vs-evidence at approval); 04 SUPPORTING (risk-scaled verification hardness — used by upkeep gates); 07,08,10,12,16,17 EXCLUDE (debugging/product-QA methodology, not doc upkeep).
- change-propagation: 01–10 all CORE.
- structured-maps: 01–11,13,14 CORE; 12 SUPPORTING (what contracts/maps may anchor to); 15 SUPPORTING (durable-record readability); 16 EXCLUDE (eval-set curation).
- freshness-live-truth: 01–08 all CORE.
- provenance-records: 01–23 CORE (13 borderline but is documentation-of-experiments; 21/22 retired lessons are metabolism content); 24 EXCLUDE (instrumentation design); 25 SUPPORTING (evidence-artifact provenance).
- agent-conduct: 12 CORE (docs are not enforcement — a documentation-system principle); 01,02,03,08,11,14,15,21,23 SUPPORTING (safe-upkeep conduct, instruction-surface governance, maintained-artifact integrity); 22 CORE-as-retired-lesson; 04,05,06,07,09,10,13,16,17,18,19,20 EXCLUDE (generic change-control/orchestration/data-ops that do not govern doc upkeep).
- routing-doc-structure: 01–15 all CORE (14 borderline — documenting integration allowlists — keep CORE as a documentation pattern).
- interpretation-pitfalls: 01,02,03,05,06,07,08,09,10,11,13,14 CORE; 04 RESCOPE (keep the doc duty — define absence semantics for old artifacts, folds toward 03; the dual-field persistence mechanism is system design); 12 RESCOPE into the negative-knowledge family (07/08) — the doc principle is "record proven recipe + failed alternatives"; 15 RESCOPE (keep the label-escape-hatches-non-production doc duty; the runtime fallback prohibition is system design).

Approximate outcome: ~103 CORE, ~15 SUPPORTING, ~18 EXCLUDE, 3 RESCOPE. Exclusions go to an EXCLUDED.md ledger with reasons; nothing is deleted (traceability review needs the ancestry).

## 3. Cross-group dedup position

The assembly's 2 merges were too few only slightly; the consolidators drew genuinely distinct invariants. Candidates I would accept if an auditor proposes them (and my default disposition):
- P-interpretation-pitfalls-04 doc-duty → fold into P-interpretation-pitfalls-03 (era interpretation). ACCEPT.
- P-interpretation-pitfalls-12 → fold into 07/08 family as the "verbatim recipe + recorded negative results" entry-quality clause. ACCEPT (mechanism stays do-not-generalize).
- P-verification-evidence-05 vs P-structured-maps-10: same "post-edit executable validation" family, different objects (change classes vs coordinated artifact sets). KEEP SEPARATE, cross-reference; portable corpus will house them in one validation theme.
- P-agent-conduct-15 vs P-routing-doc-structure-04/06 (charters with negative scope): different failure mode (authority creep vs routing). KEEP SEPARATE.
- P-provenance-records-25 vs P-interpretation-pitfalls-10: caveat-bearing provenance vs verification-recipe records. KEEP SEPARATE (both SUPPORTING/CORE-adjacent).
- Any proposal to merge P-authority-ownership-02/03, 05/08, or the P-05/P-06/P-08 negative-space family in routing-doc-structure should be REJECTED for the reasons already recorded in group notes (flag laundering, distinct invariants).

## 4. Activation-model position

The five-bucket model needs one refinement, not replacement, and CR-19's proposed convention should be adopted:
- **Convention:** each principle separates (a) its existence condition — when the norm comes into force at all — from (b) its duty trigger — when an agent must act. "Always-active" is reserved for principles with no existence condition beyond "the project exists."
- **New insight from the full read:** a large share of the 38 always-active principles are actually **attached-to-structure**: constitutional *to an artifact class* (a map, a mirror, a routing layer, a machine artifact, a decision log), born when that structure is born and retired with it (e.g. P-SM-02/03/04/05/07/12/14, P-AO-05/08, P-FL-03/04, P-RD-04/05/06/09/11/12/14). These are neither project-constitutional nor event-triggered. This materially answers the founding question: **structure arrives when its precondition signal fires, and each structure carries its own constitution while it lives.**
- Surviving true constitutionals (bind from first commit of any project): approximately P-VE-01/02/03/09, P-AO-01/02 (trivially conditioned on a second source/document existing), P-CP-07, P-PR-01, P-AC-01 (shared-worktree topology)/12, P-RD-12. Roughly a dozen — a defensible "constitutional kernel."
- Lifecycle verdict this implies (preview for checkpoint): the three-phase lifecycle is NOT the best organizing scheme. The evidence supports a **constitutional kernel + signal-triggered structure adoption + structure-attached rule packs + risk/scale conditions + explicit retirement**, with the specimen's own history (oracle pack at month 2, map triplet at month 2, decision records after continuity pain, retirement event at month 6) as the demonstration.

## 5. Known factual corrections to apply regardless of auditors

- None found in my read that the group files do not already self-flag. The files' own "weak spots" sections are accurate; the main risk is downstream over-claiming, not in-file falsehoods.

## 6. Planned revision mechanics (after auditor adjudication)

1. Add a scope column (CORE/SUPPORTING/EXCLUDED/RESCOPED) to the index and a per-group scope annotation; create inventory/EXCLUDED.md carrying each excluded record's pid, title, reason, and pointer back to its group file (records stay in place, marked).
2. Apply accepted merges as stubs, same convention as assembly.
3. Add an ACTIVATION_CONVENTION note and re-annotate the 38 always-active records with existence-condition vs duty-trigger (and attached-to-structure where applicable), keeping the original classification visible.
4. Log everything in audits/phase2-fixes.md; then write the checkpoint package.
