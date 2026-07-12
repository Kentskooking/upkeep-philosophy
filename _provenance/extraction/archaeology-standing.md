# Git Archaeology — Standing Questions

Specimen: /home/kentskooking/projects/prompthelper-local, branch `master-interface-layout` (787 commits, HEAD 890379c 2026-07-09, 20 commits ahead of origin). Investigated 2026-07-12 with read-only git commands. Labels: documented | corroborated | inferred | unknown.

---

## consolidation-2026-07-12

**Working-tree shape of the event — documented.** `git status` (2026-07-12): modified (unstaged): `.gitignore`, `AGENT_HANDOFF.md`, `GEMINI.md`, `PORTABILITY.md`, 4 oracle files (`ATLAS.md`, `OPERATIONS_AND_PITFALLS.md`, `PROJECT_BASELINE.md`, `WORKFLOWS_AND_ROUTING.md`), `docs/dataflow-index.json`, `project_structure.md`, `services/api-gateway/README.md`. Untracked: `AGENTS.md`, `UPKEEP_ATLAS.md`, `AGENT_DOCUMENTATION_UPKEEP_REPORT.md`, `archive/AGENT_HANDOFF_archive_2026-07-12.md`, `archive/GEMINI_archive_2026-07-12.md`. The three new root docs and both archive copies are **untracked — no history exists for them**; the report's own header says "Reviewed: 2026-07-12".

**Stub mechanics — documented.** `git diff --stat`: AGENT_HANDOFF.md 255 lines removed, GEMINI.md 276 removed (2 files, 6 insertions, 525 deletions). Working-tree stubs are 5 lines each, titled "(Deprecated)", dated 2026-07-12, pointing to AGENTS.md and the archive copies. Archive copies are byte-identical to the HEAD (`5f1f494`-era) versions except the first line retitled "(Archived 2026-07-12)" — verified by diff against `git show HEAD:GEMINI.md` / `HEAD:AGENT_HANDOFF.md`.

**What GEMINI.md accumulated — documented.** History (`git log --follow`): 30 commits, born 105 lines at `ab903be` 2026-01-14 "Initial commit" as "Project State (single source of truth)" tracking "what to do next". Growth: 225 lines by `bb8a2b6` 2026-01-18; 257 by `43bea70` 2026-01-20 "final polish done, ready to use"; 273 by `796f4c9` 2026-02-06; 275 by `bbf757d` 2026-03-09 — then frozen at 275 lines through its last commit `5f1f494` 2026-05-30 "Replace deprecated Gemini 3 Pro preview routing". Final structure: Locked decisions; Phase 0–7 checklists (all complete, header says "INCLUDED BELOW SIMPLY AS AN ARCHIVE"); Reference Guides; Prompt Inventory; a long append-only "Session Log Entries" section; "JsonBlend Optimization Highlights". 26 of 30 commits fall 2026-01-14→02-06; only 4 commits after.

**What AGENT_HANDOFF.md accumulated — documented.** Only 4 commits ever: `ab903be` 2026-01-14 (created, 234 lines), `bb8a2b6` 2026-01-18 (244), `5208d1d` 2026-02-23 "Add batch debug runbook and smoke matrix harness" (254, added a pointer to BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md), `5f1f494` 2026-05-30 (254). Content: "stateless contractor" protocol — read GEMINI.md first, do one phase step, log to GEMINI.md session log — plus project goal and prompt-metadata spec. Essentially static since January.

**Entry files were stale before today — corroborated.** GEMINI.md's phases were marked complete-and-archival in its own header; both files' last content-bearing commits predate ~6 weeks of active development (HEAD 2026-07-09); the oracle pack absorbed the session-log function from 2026-03-12 (see decision-record-series). The stub text's claim of supersession matches this trajectory.

**Earlier consolidation/archive events of similar shape — documented.**
- `fbc56d0` 2026-02-07 "brought architecture.md and project_structure up to date": rewrote ARCHITECTURE.md (378 lines changed) and project_structure.md while adding `archive/project_structure_archive_26-2-7.md`.
- `b013574` 2026-03-06 "Updated project onboarding documentation to reflect current codebase": rewrote ARCHITECTURE.md + project_structure.md and added `archive/ARCHITECTURE_archive.md` + `archive/project_structure_archive.md`.
- `dd49f79` 2026-02-02 "Updated orchestrator and plan files": R100-moved four `prompthelper_2026-02-01_*` migration-plan docs from root into `archive/`.
- `c2be226` 2026-01-18: R100-moved ~16 `updates/` planning docs into `archive/updates/`.
The archive-before-rewrite pattern is thus established practice since 2026-01/02. **Difference — documented:** earlier events rewrote the live doc in place; today's event is the first to replace entry files with deprecation stubs redirecting to a new authority file (AGENTS.md).

**Dangling references left by the consolidation — documented.** Working-tree `agents/prompthelper-oracle/ATLAS.md` (itself modified today, but not on this point) still lists `GEMINI.md`, `AGENT_HANDOFF.md`, and `AGENT_CONSULT.md` under "Primary Source Docs And Companion Docs" (lines ~317–320) — routes now pointing at stubs.

**Side note — documented:** today's working tree also un-ignores `/docs/philosophy/` in `.gitignore` (line removed), though no such directory exists in the tree; and it includes unrelated-looking content edits (PORTABILITY.md gateway-state wording, api-gateway README, dataflow-index.json). The uncommitted state mixes consolidation and ordinary doc maintenance. Intent behind the .gitignore change: **unknown**.

---

## oracle-pack-evolution

**Creation — documented.** `c6b0279` 2026-03-12 "Add prompthelper oracle skill": the whole pack landed in one commit — 11 files, 904 insertions: ATLAS.md (96 lines), CHANNEL.md, HEADLESS_PROTOCOL.md, OPERATIONS_AND_PITFALLS.md, PROJECT_BASELINE.md, README.md, RECENT_SESSION_DECISIONS_2026_03_12.md, SKILL.md, UPDATE_GUIDE.md (60 lines), WORKFLOWS_AND_ROUTING.md, agents/openai.yaml. Commit message has no body; no stated motivation beyond the subject. Why it was created at that moment: **unknown** (commit evidence only names the artifact).

**UPDATE_GUIDE.md evolution — documented.** 5 commits: `c6b0279` 2026-03-12 (60 lines) → `d8fe695` 2026-04-22 "docs: align oracle and architecture with current state" → `1506b1e` 2026-05-01 "Update oracle docs for maintained dataflow routing" → `c799701` 2026-05-01 "Clean up prompthelper-oracle docs structure" (111 lines) → `70d04b9` 2026-05-09 "Update oracle portability docs" (115 lines, current). Roughly doubled during the 2026-05-01 restructuring.

**PROVENANCE_INDEX.md origin — documented.** Added at `c799701` 2026-05-01 "Clean up prompthelper-oracle docs structure", ~7 weeks after the pack itself, in a commit that also modified ATLAS, CHANNEL, HEADLESS_PROTOCOL, PROJECT_BASELINE, README, SKILL, UPDATE_GUIDE, openai.yaml — a deliberate structural pass, not incidental. Since then updated frequently (12 commits through `05611f1` 2026-07-09), consistent with its role indexing dated decision records. Now 130 lines.

**Splits/merges — documented (negative).** `git log --diff-filter=DR --name-status -- agents/prompthelper-oracle/` returns nothing: no oracle file was ever deleted or renamed. The pack only grew (decision records + PROVENANCE_INDEX.md added). The 2026-05-01 cleanup was a rewrite-in-place plus one new file, not a split.

**Activity profile — documented.** ~40 commits touch the pack overall; commit subjects show it absorbing per-change documentation duty ("Document …", "Update oracle docs for …", "Refresh prompthelper-oracle … notes") continuously from 2026-04-22 to 2026-07-09.

---

## dataflow-and-inventory-origin

**Dataflow triplet — documented.** All three files (`docs/dataflow-README.md` 41 lines, `docs/dataflow-index.json` 873 lines, `docs/dataflow-map.mermaid` 121 lines) were created together in a single commit: `81e79a6` 2026-03-14 "Add prompt archive and workflow docs" (which also archived a prompt and added an eval script). No commit-message rationale beyond the subject. Born large, then grown: index.json 17 commits, mermaid 12, README 11; all three last touched at HEAD `890379c` 2026-07-09.

**Maintenance-intent evidence — documented in later subjects.** `b9d8729` 2026-03-22 "Refresh maintained dataflow docs" and `1506b1e` 2026-05-01 "Update oracle docs for maintained dataflow routing" — the word "maintained" in commit language signals the triplet was treated as a living map within ~1 week of creation.

**model-inventory.md — documented.** Created `300f091` 2026-03-16 "Add model inventory reference" (348 lines, single commit, which also added one line to dataflow-README — cross-linking at birth). Updated 9 times, mostly tracking model swaps: `d8fe695` 04-22, `c3f6bb8` 2026-05-01 "Switch to Gemini Embedding 2", `1d85257` 05-08, `dd97de2` 2026-05-20 "Add Gemini 3.5 Flash model option", `5f1f494`/`716a8a6` 05-30, `f7cae91` 2026-05-31 "docs: document Seedance v3 routing", `2d704b6` 2026-06-12.

**Timing cluster — inferred.** Dataflow triplet (03-14), model inventory (03-16), and the oracle pack (03-12) all appeared within five days, suggesting one documentation-infrastructure push in mid-March 2026; no commit message states this as a program, so the connection is inference from dates.

---

## decision-record-series

**Series inventory — documented.** 15 files `agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_*.md`, dated (in filename) 03_12, 04_13, 04_18, 04_21, 04_25, 04_26, 04_27, 04_29, 04_30, 05_09, 06_03, 06_05, 06_12, 07_07, 07_09.

**Deletions/renames/consolidations — documented (negative).** `git log --diff-filter=D --name-only -- 'agents/prompthelper-oracle/RECENT*'` returns empty; same for renames. No decision record was ever deleted, renamed, or consolidated. The series is append-only to date.

**Cadence vs commit history — documented.**
- One-month gap after birth: 03_12 (created with the pack) → next file 04_13. Only one oracle commit exists in that window (`6cb5379` 03-16), so the gap reflects low oracle activity, not lost files.
- Filename dates lag commit dates: 04_13 and 04_18 were both first committed in one commit `353300f` 2026-04-18 "Sync prompthelper oracle atlas"; 07_07 was first committed 2026-07-09 (`697d2a6`). One file is dated ahead of its commit: 04_30 first committed 2026-04-29 (`5306878`).
- Burst period: 7 files for late April (04_21–04_30), then thinning to roughly one per event cluster (05_09, 06_03, 06_05, 06_12, 07_07, 07_09).
- Records receive later edits: e.g. 04_27 last touched `7b6861b` 2026-06-05 — they are not strictly write-once. **Documented.**

**Interpretation — inferred.** Filename date = session date, commit date = when the batch landed; the two can differ by up to five days. The absence of any consolidation of 15 dated files, alongside PROVENANCE_INDEX.md's creation to index them (05-01), suggests indexing was chosen over compaction as the scaling strategy.

---

## rule-death-evidence

Repo-wide `git log --diff-filter=D --name-only -- '*.md'` (noise from node_modules/venv excluded), plus rename tracking into `archive/`:

**True deletions of agent-facing docs — documented.**
- `65b4b3d` 2026-02-03 "fixed local implementation, batch logic…": deleted `migration_clarification.md`, `prompthelper_2026-02-01_mirgration_implementation_plan_update3.md`, `prompthelper_migration_review.md`, `section_1.5_repo_structure_and_git_protocol.md`. Note: their siblings (updates 0–2 + architecture overview) had been *archived* the day before (`dd49f79` 02-02); these four were dropped outright — the migration-plan mechanism died in two steps, part archive, part delete.
- `0921a9e` 2026-02-07 "added todos segmentation plan. removedoutdated 'agent refresh' file": deleted `context_refresh_codex.md` — an explicit commit-message statement of an outdated agent-context mechanism being retired.
- `fa1b615` 2026-04-23 "Stop tracking local todo notes": deleted 10 `todos/*.md` from tracking (phase execution reports, plans) — a class-level decision that ephemeral todo notes are local state, not tracked docs.

**Archive events (retirement-with-preservation) — documented.**
- `c2be226` 2026-01-18: `updates/` planning corpus (nextjs-design plans, GEMINI_CLI prompt docs, CLI_API research) R100-moved to `archive/updates/`.
- `dd49f79` 2026-02-02: four root migration-plan docs → `archive/`.
- `fbc56d0` 2026-02-07 and `b013574` 2026-03-06: superseded ARCHITECTURE/project_structure snapshots → `archive/` (see consolidation topic).
- `bbf757d` 2026-03-09 "Pin Gemini CLI version and archive mixed model plan": `archive/mixed_model_candidate_route_plan.md` — a plan retired when the decision it explored was settled.
- `65d4420` 2026-03-13: bisenet research toolkit + findings → `archive/bisenet_face_parsing_research_20260313/`.
- `802b21f` 2026-04-28 "Archive prompthelper memory audit": `archive/projects_prompthelper_memory_audit.md`.
- Continuous prompt archiving: `archive/prompts/` receives dated superseded prompt versions from 2026-01-24 (`df5bff3`) through 2026-06-15 (`b637496`), including 16 Song2Image versions archived at once (`ee162ed` 2026-05-28).

**Pattern — corroborated.** Two distinct death modes recur across independent events: (1) plans/research/audits and superseded prompt bodies are archived with dates; (2) transient agent-context and todo files are deleted outright, twice with commit messages stating outdatedness or a tracking-policy change. Today's stub-and-archive of the entry files extends mode (1) to entry-point docs for the first time.

---

## unindexed-docs

Reference check: repo-wide grep over current tracked docs for each candidate; recency from `git log`.

- **FIREBASE_GENKIT_SETUP.md — vestigial, corroborated.** 2 commits ever: created `c48fb43` 2026-01-17 "added api billing for videographer workflow"; only later touch is the repo-wide model-name sweep `5f1f494` 2026-05-30. Zero references from any tracked .md/.ts/.py outside itself (grep). Not indexed by the new report.
- **add_providers_plan/ — vestigial/superseded, corroborated.** Created `ba4c711` 2026-01-30 "created extensive plan for extra CLI providers in add_providers_plan directory" (contains MULTI_PROVIDER_ARCHITECTURE.md, VERIFICATION_CHECKLIST.md, provider .py stubs). Last touch again only the 05-30 sweep. No references from outside its own directory. Multi-provider support was subsequently implemented in the real codebase (commit stream: claude/codex CLI fixes from 2026-02-09 e.g. `eb9c676`, `716a8a6` "Add GPT-5.5 Codex CLI model support") — the plan appears superseded by delivered work; that supersession reading is **inferred**.
- **AGENT_CONSULT.md — ambiguous/semi-active, documented facts + inferred status.** Created `c7069e9` 2026-01-19; 3 commits, last content-relevant touch the 05-30 sweep. Content is a consult transcript (Q&A hypotheses about Gemini CLI timeouts). Still listed in working-tree oracle ATLAS.md "Primary Source Docs And Companion Docs" (line ~319), but omitted from the new upkeep report. Inferred: retained as reference evidence rather than a maintained doc.
- **cli_providers_info.md — active-ish, documented.** 4 commits (created `eb9c676` 2026-02-09, last sweep 05-30); referenced by README.md (lines 88, 426), oracle ATLAS.md (line 318), and embedded in UPDATE_GUIDE.md's standard verification command (line 45). Indexed nowhere in the new report despite being wired into the oracle's own upkeep procedure — a gap in today's report.
- **cross_model_conversation.md / sdk_scratchpad.md — vestigial, documented.** Single-commit files (`675f47b` 2026-02-20; `d386e7c` 2026-03-06), never touched again, unreferenced.

**Branch topology and corpus dating — documented.**
- `master-interface-layout` (local HEAD `890379c` 2026-07-09) is the de-facto mainline: 787 commits, 20 ahead of `origin/master-interface-layout`.
- `origin/master` = `ab903be` 2026-01-14 "Initial commit" only; `origin/main` = `e507893` 2026-01-15 — both remote default pointers effectively frozen at project birth; all development lives on the feature-named branch.
- `frontend-ui` tip `9a913b1` 2026-05-09 is an ancestor of master-interface-layout (0 unique commits) — a stale pointer, fully merged/linear.
- `cloud-native-refactor` tip `438081e` 2026-06-14 is likewise contained in master-interface-layout — a label on mainline history, no unique work.
- `rescue/claude-oauth-cleanup-2026-03-13` has exactly 1 unique commit (`5b7076e` 2026-03-13 "Enforce Claude CLI OAuth auth mode"), branched from `c6b0279` (03-12) — a preserved orphan fix.
- Corpus lifespan: 2026-01-14 → 2026-07-09 committed, plus the uncommitted 2026-07-12 consolidation. Recent 30 commits span ~2026-05-30→07-09, dominated by prompt updates, JsonBlend v6b, JSON-editor diff overlay, and the API gateway sidecar.
