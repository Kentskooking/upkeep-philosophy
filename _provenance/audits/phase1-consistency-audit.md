# Phase 1 Consistency Audit — Principle Inventory

- **Auditor:** consistency
- **Date:** 2026-07-12
- **Inputs read in full:** `PRINCIPLE_INVENTORY.md`; all nine `inventory/groups/*.md` (authority-ownership, verification-evidence, change-propagation, structured-maps, freshness-live-truth, provenance-records, agent-conduct, routing-doc-structure, interpretation-pitfalls); `CONTRADICTION_REGISTER.md`. Extraction files were grepped for the full rule-id universe; `extraction/archaeology-standing.md` read for the 2026-07-12 event context. Read-only spot checks were run against the specimen (`~/projects/prompthelper-local`) to verify a sample of mechanical claims.

---

## 1. Template-field completeness (per-record)

Checked every one of the 140 records (138 active + 2 merge stubs) for the full field set: Statement, Merged from, Sources, Net source class + Recent-synthesis-only, Invariant protected, Failure prevented, Historical origin (with evidence labels), Mechanism vs principle, Activation model, Conflicts, Do-not-generalize.

- **Result: PASS.** No record is missing any field. Every 'Failure prevented' is non-empty and substantive (including the three retired records, which fill it for both the original design and the preserved lesson).
- **Trigger naming:** all 80 trigger-activated records name a concrete trigger in the Activation model field. Verified individually; no record says only "trigger-activated" without a named trigger.
- **Condition naming:** all 11 risk-scale-dependent and all 8 phase-dependent records name their condition (e.g., P-freshness-live-truth-06 "high-volatility maps, inventories, and externally mirrored facts"; P-routing-doc-structure-01 "maturity transition from phase-driven build-out to maintenance mode"). The single possibly-unnecessary record (P-provenance-records-23) explains its vestigial status; that category carries no trigger requirement.
- The two merge stubs (P-routing-doc-structure-16/-17) correctly carry no fields and point at existing targets (P-provenance-records-08 and -07 respectively), matching the index methodology lines 10–11 and the provenance-records group notes.

## 2. Index ↔ group-file agreement

- **Pids:** 140 index rows = 140 group records; numbering sequential within each group with no gaps; no duplicate pids; no dangling pids. Cross-references inside records (e.g., CP-08 → P-change-propagation-03; AC-06 → P-agent-conduct-10/-22; PR-07 "absorbs former P-routing-doc-structure-17") all resolve to existing records.
- **Activation models:** all 140 rows verified against records — exact match in every case. Summary-stat table recomputed: always-active 38, trigger-activated 80, risk-scale-dependent 11, phase-dependent 8, possibly-unnecessary 1; total 138 active. All match the index's claimed counts.
- **Net source class:** all 140 rows verified — exact match. Recomputed distribution: primary 94, both 42, secondary 2. Matches the index table.
- **Recent-synthesis-only flags:** index marks exactly AO-08 and PR-16 "yes"; both records agree. The five sub-component flags listed at index line 35 (AO-01 total order, CP-04 Figma set, CP-08 nine-condition gate, SM-06 placeholder ban, RD-09 "subordinate" wording) each correspond to an explicit caveat in the respective record. No sixth flagged sub-component was found in the records that the index omits.
- **Do-not-generalize flags:** index marks exactly SM-09, PR-18, PR-23, AC-22, IP-12; all five records say yes; no other record says yes. Match.
- **Titles:** index titles are abbreviations of record titles; semantically faithful in 138 of 140 rows. Two exceptions (PR-21, PR-22) drop the record titles' negation — see Finding 2.

## 3. Merged-from coverage against the extraction layer

Grepped all 12 per-cluster extraction files for their rule-id universes: dataflow 16, decisions 18, domain 20, figma 25, gov 23, image2image 18, integration 27, jsonblend 13, oraclecontent 24, oraclegov 20, root 18, services 20 — **242 rule ids**, each cluster sequential with no gaps (count == numeric max in every cluster).

Compiled the complete Merged-from census across all nine group files:

- Every one of the 242 extraction rule ids appears in exactly one principle's Merged-from field, with the single exception of **gov-17**, which appears in P-agent-conduct-01 and P-agent-conduct-03 (and as an echo in P-02). This is precisely the composite-rule exception noted at index line 8 and in the agent-conduct group notes, and the extraction record confirms gov-17 is a three-clause composite. **PASS.**
- Per-group scope-line counts all verified: AO 20/20, VE 33/33 (11 clusters confirmed), CP 23/23, SM 25/25, FL 21/21 (the scope line's explicit id list matches the merged-from census exactly), PR 41/41 (39 + the 2 absorbed oraclecontent ids), AC 30/30, RD 28/28 (26 active + 2 in stubs), IP 23/23. Group totals sum to 244; the 2-id overlap is exactly the two cross-group merge stubs, netting to 242 unique. Consistent.
- Split-credit conventions (gov-14 counted once in CP-03 and cross-credited in CP-08; gov-07's mergedRuleIds home in SM-06 with source-credits under SM-01/SM-03) are described identically in the group notes and executed consistently.

## 4. Conflicts ↔ register cross-check

**Record → register direction:** every 'Conflicts:' claim in all 140 records was traced. Every substantive conflict claimed in a record maps to an open register entry (CR-01…CR-18), every activation-framing divergence maps to the consolidated CR-19 entry (with one gap — Finding 3), and every "resolved / historical / adjudicated" conflict claim maps to one of the 18 dismissed signals. Traceability table (abridged):

- AO-02→CR-02; AO-03→CR-19; AO-04/AO-07→CR-01; AO-05→CR-03+CR-04
- VE-01/-03/-06/-09/-15→CR-19; VE-03/VE-13 and VE-03/VE-04 tensions→dismissed 1, 2; VE-09 figma-23→dismissed 3
- CP-01→CR-05+CR-19; CP-04→dismissed 16; CP-05→CR-06; CP-06→dismissed 18; CP-08→CR-02; CP-10→CR-05
- SM-03/-07→CR-19; SM-06→CR-06+CR-07; SM-10→dismissed 15
- FL-01→CR-19+dismissed 13; FL-04→dismissed 4; FL-05→CR-08+CR-09 (activation facet: see Finding 3); FL-06→CR-10+CR-19; FL-07→CR-09; FL-08→CR-16
- PR-01/-07→CR-19; PR-02/PR-21→dismissed 5; PR-04/PR-18→CR-11; PR-06→dismissed 9; PR-12→CR-12; PR-15→dismissed 10; PR-17→CR-13; PR-19→dismissed 7; PR-22→dismissed 6; PR-23→CR-04
- AC-01/-13→CR-19; AC-08→CR-18; AC-13→CR-17; AC-22→dismissed 8
- RD-01→CR-04; RD-02/-06/-07/-09/-11→CR-19; RD-04→CR-13; RD-05→CR-03; RD-09→dismissed 17; RD-12→CR-14
- IP-01→CR-15; IP-07→dismissed 12; IP-10/IP-11→dismissed 11; IP-13→CR-19

**Register → inventory direction:** all 19 open entries and 18 dismissed signals reference only existing pids and existing extraction rule ids. Every pid named in CR-01…CR-19 exists in the index and its record acknowledges the conflict. Index line 15's counts (19 open + 18 dismissed) match the register exactly.

**Register required fields:** every open entry CR-01…CR-18 carries all six required fields (competing rules/principles, apparent authority, apparent freshness, shared invariant, local-or-universal, status), plus one legitimate extra (CR-04 "Mitigation asymmetry"). CR-19 combines authority and freshness into one "Apparent authority / freshness: varies per merge" line — acceptable for a consolidated entry since per-merge detail is delegated to the group records, noted here for completeness. All 19 statuses read exactly "open — resolution deferred to synthesis by design."

## 5. Spot verification against the specimen (read-only)

Sampled mechanical claims held without exception:

- GEMINI.md and AGENT_HANDOFF.md are 5-line working-tree stubs; archives `archive/*_archive_2026-07-12.md` untracked; the three synthesis docs (AGENTS.md, UPKEEP_ATLAS.md, AGENT_DOCUMENTATION_UPKEEP_REPORT.md) untracked; `.gitignore` modified — matching the archaeology-standing record and every group record that cites the event.
- `docs/dataflow-index.json`: 48 nodes; exactly five `[1, 999]` placeholder anchors, all on the same node's scripts (SPECIAL_JSONBLEND_CONDENSE, `nodes[17]`) — matching SM-06 and CR-06.
- `docs/dataflow-map.mermaid`: 48 unique node ids = 48 JSON nodes — matching SM-01's "48 = 48 id parity."
- Oracle `ATLAS.md` § Primary Source Docs (lines 306–319) still lists `GEMINI.md`, `AGENT_CONSULT.md`, `AGENT_HANDOFF.md` — matching CR-04.

No inference-promoted-to-fact was found in the index or register: historical-claim labels survive verbatim in the group records, and the index/register consistently re-hedge inferred material (e.g., CR-04 "missed, not spared [inferred]"; dismissed signal 9 explicitly blocks the decisions-06 origin story).

---

## Findings

### Finding 1 (minor) — Index methodology miscounts the extraction inputs: "Thirteen per-cluster extraction files"
- **Where:** `PRINCIPLE_INVENTORY.md`, Methodology, Pipeline bullet (line 7).
- **Evidence:** `extraction/` contains exactly **12** per-cluster files (dataflow, decisions, domain, figma, gov, image2image, integration, jsonblend, oraclecontent, oraclegov, root, services) plus 6 archaeology files. There is no thirteenth per-cluster file on any reading; the archaeology files are not per-cluster.
- **Impact:** cosmetic factual error in the pipeline description; no principle content affected (all 242 rule ids across the 12 files are fully accounted for).
- **Suggested fix:** change "Thirteen per-cluster extraction files" to "Twelve per-cluster extraction files (plus six git-archaeology files)".

### Finding 2 (minor) — Index titles for the two retired provenance records drop the negation, contradicting the index's own lessons-not-rules convention
- **Where:** `PRINCIPLE_INVENTORY.md` rows P-provenance-records-21 and P-provenance-records-22 (lines 150–151), against group titles in `inventory/groups/provenance-records.md`.
- **Evidence:** index: "[RETIRED] Append-only session log as long-term inter-session memory" / "[RETIRED] Decisions marked settled without owner, expiry, or unlock procedure". Group records: "Do not rely on an append-only session log…" / "Never mark a decision settled without…". Index line 37 asserts "Statements are phrased as the portable lessons, not the retired rules" — the un-negated index titles read as the anti-patterns themselves, undercutting that convention for a skimming consumer of the routing layer. (Related nit: P-agent-conduct-22's Statement is phrased closer to the retired protocol-with-retirement-clause than to a lesson, so line 37's blanket claim is only fully true for 2 of the 3 retired records.)
- **Suggested fix:** align the two index titles with the negated group titles (e.g., "[RETIRED LESSON] Do not rely on an append-only session log…"), and soften index line 37 or rephrase AC-22's statement opening to lead with the lesson.

### Finding 3 (minor) — P-freshness-live-truth-05's activation-model divergence is claimed as logged but has no CR-19 line item
- **Where:** `inventory/groups/freshness-live-truth.md`, P-05 Activation model ("Chosen over the always-active framing in dataflow-10/figma-17 … (see conflicts list)"); `CONTRADICTION_REGISTER.md` CR-19.
- **Evidence:** CR-19 itemizes ~21 merges with activation-framing divergences; P-freshness-live-truth-05 (dataflow-10/figma-17 always-active vs the kept trigger-activated) is absent from the list, while every other record making the same "divergence logged" claim has a line item. The record's "(see conflicts list)" pointer therefore dangles for the activation facet (CR-08/CR-09 cover P-05's substantive conflicts but not this framing divergence).
- **Suggested fix:** add a P-freshness-live-truth-05 line to CR-19 ("dataflow-10, figma-17 always vs — kept trigger-activated; bump duty is event-driven"), or reword the record's parenthetical to cite CR-08 for the missed-bump evidence and drop the divergence-logged implication.

### Finding 4 (minor) — CR-19's preamble ("keeping the better-evidenced model") is contradicted by several of its own line items
- **Where:** `CONTRADICTION_REGISTER.md` CR-19, first sentence, vs its per-merge lines and the group records.
- **Evidence:** the preamble says each divergence "was resolved locally by keeping the better-evidenced model," but: P-verification-evidence-01 kept always-active although 3 of 4 primary sources framed it trigger-fired (record's own note); P-change-propagation-01 kept trigger-activated although 2 of 3 merged sources were extracted always-active; P-authority-ownership-03 was an explicit 2–2 tie resolved by modeling judgment ("always-active kept as the better model of the standing authority claim"), not by evidence weight. The group records state the true (judgment-based) rationales; only the register's blanket framing is wrong.
- **Suggested fix:** reword CR-19's preamble to "resolved locally by keeping the model that best fits the protected invariant — sometimes the minority framing; per-merge rationale recorded in the group records."

### Finding 5 (minor) — Register uses undefined abbreviated pid forms
- **Where:** `CONTRADICTION_REGISTER.md`, CR-05 ("CP-01, CP-10") and dismissed signals 3–18 ("FL-04", "PR-21", "PR-22", "AC-22", "VE-03/VE-13", "IP-10", "IP-11", "SM-10", "SM-15", "FL-01", "CP-04", "CP-06", "RD-09", "PR-15 vs PR-16", "IP-07").
- **Evidence:** the abbreviation scheme (two-letter group code + NN) is used nowhere else in the inventory and is never defined; the index and group files use only the full `P-<group-name>-NN` form. Human-inferable, but breaks mechanical id resolution and is the only id-scheme inconsistency in the corpus.
- **Suggested fix:** add a one-line legend to the register header (e.g., "AO=authority-ownership, VE=verification-evidence, CP=change-propagation, SM=structured-maps, FL=freshness-live-truth, PR=provenance-records, AC=agent-conduct, RD=routing-doc-structure, IP=interpretation-pitfalls") or expand abbreviations to full pids.

---

## Verdict

No blockers, no majors. The inventory is internally consistent to an unusual degree: field completeness is 100%; the index tables reproduce the group files exactly on ids, activation models, source classes, and flags; all 242 extraction rule ids are carried exactly once (gov-17 the documented composite exception); both merge stubs resolve; the conflicts cross-referencing is complete in both directions except the single CR-19 line-item gap (Finding 3); all register entries carry the required fields; and every spot-checked mechanical claim about the specimen verified true against the read-only working tree. The five findings above are cosmetic-to-minor and individually actionable without touching any principle's substance.
