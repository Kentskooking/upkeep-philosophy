# Phase 1 Evidence Audit — stratified source verification

- **Auditor:** evidence
- **Date:** 2026-07-12
- **Inventory audited:** `_provenance/PRINCIPLE_INVENTORY.md` + `_provenance/inventory/groups/*.md` (9 files) + `_provenance/CONTRADICTION_REGISTER.md`
- **Source corpus:** `/home/kentskooking/projects/prompthelper-local` (read-only; only read-only git commands were run against it)
- **Method:** for each sampled principle, opened every cited source file at the cited section and matched quotes; verified cited commit hashes/dates/subjects with `git log`/`git show`; for primary-only and secondary-only classifications, actively searched the opposite source class; for `documented` historical-origin labels, confirmed the dated evidence exists.

## Sample (17 principles) and strata coverage

| pid | group file | strata satisfied |
|---|---|---|
| P-authority-ownership-01 | authority-ownership.md | both + recent-synthesis-only sub-component (8-rung total order) |
| P-authority-ownership-08 | authority-ownership.md | secondary-only + recent-synthesis-only |
| P-verification-evidence-01 | verification-evidence.md | both |
| P-verification-evidence-07 | verification-evidence.md | primary-only |
| P-change-propagation-04 | change-propagation.md | both + recent-synthesis-only sub-component (Figma four-artifact set) |
| P-structured-maps-06 | structured-maps.md | both + recent-synthesis-only sub-component (placeholder ban) |
| P-structured-maps-09 | structured-maps.md | primary-only + do-not-generalize |
| P-freshness-live-truth-04 | freshness-live-truth.md | primary-only + historical-origin `documented` |
| P-provenance-records-07 | provenance-records.md | primary-only + historical-origin `documented` (cross-group merge target) |
| P-provenance-records-08 | provenance-records.md | primary-only + historical-origin `documented` (cross-group merge target) |
| P-provenance-records-16 | provenance-records.md | secondary-only + recent-synthesis-only |
| P-provenance-records-20 | provenance-records.md | both + historical-origin `documented` |
| P-provenance-records-23 | provenance-records.md | possibly-unnecessary + do-not-generalize |
| P-agent-conduct-15 | agent-conduct.md | primary-only |
| P-routing-doc-structure-01 | routing-doc-structure.md | phase-dependent + both |
| P-routing-doc-structure-05 | routing-doc-structure.md | primary-only + historical-origin `documented` |
| P-interpretation-pitfalls-12 | interpretation-pitfalls.md | primary-only + do-not-generalize |

Strata minimums: secondary/recent-synthesis-only 5 (>=4); primary/both 11 (>=6); do-not-generalize 3 (>=2); possibly-unnecessary/phase-dependent 2 (>=2); `documented` labels 4 (>=2). All met.

---

## Per-principle verification

### P-authority-ownership-01 (both; total-order flagged recent-synthesis-only)
- UPKEEP_ATLAS.md § Authority Ladder (lines 24-35): 8-rung ordered ladder present, exactly 8 rungs, runtime evidence at rung 2 below user instruction. VERIFIED.
- AGENTS.md § Authority And Reading Order (lines 5-11): 5-step reading order present — matches the record's "5-step reading order in the entry router". VERIFIED.
- AGENT_DOCUMENTATION_UPKEEP_REPORT.md § Recommended Agent Reading Path (line 17): exists. VERIFIED.
- oracle SKILL.md § First Read (line 17) + § Hard Rules (line 57): "Treat the oracle docs as a compressed guide, not product-code truth." verbatim. VERIFIED.
- oracle UPDATE_GUIDE.md: "When behavior changes, update the owning current doc first." (line 65) — `git log -S` dates it to c799701 2026-05-01 as claimed; "second source of truth" clause dates to c6b0279 2026-03-12 as claimed. VERIFIED.
- archive/AGENT_HANDOFF_archive_2026-07-12.md § Operating Protocol (MUST FOLLOW) (line 8): ordered reading protocol present. VERIFIED.
- Commits ab903be (2026-01-14 initial), c6b0279 (2026-03-12), c799701 (2026-05-01), 636aa2a (2026-06-11 "Add fullstack adjunct skill guidance"): all exist with matching dates/subjects. VERIFIED.
- Recent-synthesis-only sub-component check: the single total order appears only in the untracked atlas; the tracked sources carry only partial orderings. The caveat in the record is accurate. VERIFIED.
- Authority-marker inversion evidence ([documented]): archive line 131 "**LOCKED DECISION: sole provider is Gemini CLI headless mode...**"; contradiction commits ba4c711 (2026-01-30 18:31), 98bdf2e (20:11), 77f655b (22:55) all exist with exactly the timestamps the group file's P-22 record cites. VERIFIED.

### P-authority-ownership-08 (secondary-only, recent-synthesis-only)
- UPKEEP_ATLAS.md § Documentation Classes / "Generated, exported, ignored, and mirrored material" (line 94): "non-authoritative unless a current owner document explicitly says otherwise. They need a source, refresh method, and authority label..." VERIFIED verbatim in substance.
- Atlas removal claim (line 98): "The former ignored `docs/philosophy/` experiment was removed on 2026-07-12 because it contained redundant flattened copies without a maintained refresh contract." — verbatim as quoted. VERIFIED.
- § Anti-Drift Rules (line 223): "Do not use archives, todos, dated plans, experimental exports, or ignored snapshots to answer current-state questions without verification." VERIFIED.
- .gitignore anomaly: working-tree diff removes `/docs/philosophy/` (un-ignores it) and no `docs/philosophy/` directory exists; `git log --all -- "docs/philosophy/*"` returns nothing (unrecoverable). The record's [unknown] intent label is appropriate. VERIFIED.
- Secondary-only class check — searches run against the primary corpus:
  - `grep -rn -i "non-authoritative|authority label" --include="*.md"` excluding the three synthesis docs and venv → 0 hits.
  - `git grep -n -i "backlog|known gaps" -- "*.md"` (tracked content) → only a narrow figma gap list (docs/figma/AGENT_GUIDE.md:221), which the record already credits as a narrower cousin.
  - No tracked primary source states the general default-deny-plus-labeling rule. Classification CONFIRMED.
- Historical origin honestly labels the removal claim "documented as a claim; independently unverifiable" — not overclaimed. VERIFIED.

### P-verification-evidence-01 (both)
- UPKEEP_ATLAS.md § Upkeep Philosophy principle 1 (line 15): "Verify behavior before documenting it..." VERIFIED. AGENTS.md § Authority And Reading Order step 3 (line 9) VERIFIED. Report § Consolidated Maintenance Rules item 2 (line 262) VERIFIED.
- UPDATE_GUIDE § Recommended Update Workflow (line 24) + § Minimum Verification Commands (line 39) exist. VERIFIED.
- SKILL.md § Hard Rules (line 58 "Verify current code when the question asks what the implementation does today") and ATLAS.md § Core Code Areas To Re-Verify (line 323) / § Quick Verification Paths (line 88) exist. VERIFIED.
- 04-13/04-18 timeout episode ([documented]): 04_13 file § Gemini SDK Timeout Unit Pitfall (line 24) with takeaway "later live-code verification should still be consulted before claiming the fix is currently landed"; 04_18 § Gemini SDK Timeout Mismatch Current Status (line 81) "must still be treated as a live current-code issue". VERIFIED.
- feature-integration SKILL.md line 10: "verify the current implementation in the narrowest files that own the touched behavior" verbatim; skill added 0c3edd9 2026-03-16 as claimed. VERIFIED.

### P-verification-evidence-07 (primary-only)
- oracle SKILL.md Hard Rule (line 59): "If the caller provides a queue UUID, use the `prompthelper-job-lookup` skill first." verbatim. ATLAS.md line 225: "only open code if the job payload does not already answer the question" verbatim. VERIFIED.
- image2image README § Agent posture (line 73-76): "For scoring questions, inspect artifacts before editing code." VERIFIED. Guide § Debugging Checklist (line 594), IMAGE2IMAGE_JSON_CANDIDATE_SCORING_REFERENCE.md § Debugging Order For Scoring Regressions (line 283), IMAGE2IMAGE_JSON_BRANCH_CONTEXT_REFERENCE.md § Debugging Branch Regressions (line 256) all exist. VERIFIED (note: record abbreviates the reference filenames; resolvable).
- jsonblend COMMON guide § Common Debugging Order (line 314); V5 guide "Diagnose from artifacts before patching." (line 357). VERIFIED.
- Primary-only class check — search run: `grep -n -i "artifact" AGENTS.md UPKEEP_ATLAS.md AGENT_DOCUMENTATION_UPKEEP_REPORT.md | grep -i "diagnos|before editing|before patching"` → 0 hits. Classification CONFIRMED.

### P-change-propagation-04 (both; Figma four-artifact set flagged recent-synthesis-only)
- UNIVERSAL_PRICING.md § Deliberate Behavior Freezes (line 377) + "If you change one of these, update: this file / ARCHITECTURE.md / relevant parity tests" (line 384). VERIFIED verbatim (list form).
- UPDATE_GUIDE step 9 (line 33, openai.yaml on entry-language change), § Which File To Update (line 69), § Sync And Verification (line 95, repo-local + installed openai.yaml); SKILL.md Hard Rule "If you change entrypoint language or invocation framing, also check agents/openai.yaml" (line 65). VERIFIED.
- dd97de2 (2026-05-20 "Add Gemini 3.5 Flash model option"): one commit touching UNIVERSAL_PRICING.md, config/model-pricing.json, docs/model-inventory.md, prompthelper/bridge/pricing_catalog.py AND web/server/usage/geminiPricingCatalog.ts (both resolvers), pricing parity fixtures, and tests. VERIFIED — "both resolvers" claim confirmed via full file list.
- UPKEEP_ATLAS § Change Trigger Matrix: pricing row "UNIVERSAL_PRICING.md; relevant architecture text and parity tests" and Figma row "Figma spec, code map, agent guide, and focused validation tests" both present verbatim. VERIFIED.
- Recent-synthesis-only sub-component check — searches run: `grep -rn -i "run the focused tests|after changing this map|update.*together|coordinated" docs/figma/*` → only figma-code-map.md:72 "Run the focused tests after changing this map" (a two-artifact fragment). The full four-artifact set appears only in the untracked atlas. Flag CONFIRMED; register dismissed-signal #16 records it. VERIFIED.

### P-structured-maps-06 (both; placeholder ban flagged recent-synthesis-only)
- docs/dataflow-README.md § How to update step 4 (line 42): "Refresh line ranges whenever the referenced block meaningfully moves." verbatim. VERIFIED.
- Independent recount of docs/dataflow-index.json (script over all `scripts[].lines` entries): **136 anchors, 0 missing files, 12 end-lines past EOF, 5 `[1,999]` placeholders — all on SPECIAL_JSONBLEND_CONDENSE**. Every number in the record independently reproduced. VERIFIED.
- `git log -S'999' -- docs/dataflow-index.json` → single commit 98a6997 (2026-07-07): placeholders introduced there and never before. VERIFIED.
- UPKEEP_ATLAS.md line 195: "Avoid placeholder source ranges such as `[1,999]`; they defeat anchor verification." verbatim; five days after the violation; uncommitted index edits leave placeholders in place (working tree confirmed). Violation-then-rule narrative VERIFIED.
- **Finding (minor):** the git-evidence line dates stale anchors on WEB_WORKFLOW_LIST *and* WEB_BATCH_DOWNLOAD to 7da9bc1 (2026-04-12). Correct for WEB_WORKFLOW_LIST (7da9bc1 shrank web/app/api/workflows/route.ts 49→16 lines and is its last commit). Incorrect for WEB_BATCH_DOWNLOAD: 7da9bc1 never touched web/app/api/queue/[id]/download/route.ts; that file was 71 lines until b912939 (2026-04-23 "Split queue route boundaries") shrank it to 27, which is when its anchor (end=64) went stale. Substantive conclusion (months-stale anchors surviving refreshes) unaffected.
- Register cross-check: CR-06 (rule born violated) and CR-07 (12 vs 11 count) both exist. My recount adjudicates CR-07: 12 is correct under end-line > file-length semantics; the atlas's 11 most plausibly excluded the off-by-one events-route anchor (end=133 vs 132 lines), exactly the register's hypothesis.

### P-structured-maps-09 (primary-only, do-not-generalize)
- docs/dataflow-README.md steps 5-8 (lines 43-46): "Re-check `web/server/queue/worker.ts` first. Most high-level routing changes land there..."; image2image run.ts/shared.ts "together"; clip/client.ts "during the CLIP-server to vision-service cutover" (record's elided quote matches); python runners step 8. VERIFIED verbatim.
- All hotspot files exist; worker.ts is exactly 3,141 lines (matches the failure-prevented claim); image2image run.ts is 11,053 lines (matches SM-08's "largest runner" figure). VERIFIED.
- Primary-only check — search run: `grep -n -i "worker.ts|hotspot" AGENTS.md UPKEEP_ATLAS.md AGENT_DOCUMENTATION_UPKEEP_REPORT.md` → only unrelated "model-inventory migration hotspots" hits. Classification CONFIRMED.
- Do-not-generalize=yes is well-founded: the list is pure local topology; the clip-client entry is explicitly phase-bounded. CONFIRMED.

### P-freshness-live-truth-04 (primary-only, historical-origin documented)
- ARCHITECTURE.md line 129: "Prompt discovery is runtime-scanned from frontmatter, not hardcoded." verbatim. project_structure.md line 148: "Start here for workflow inventory: `web/app/api/workflows/route.ts` and `prompthelper/core/prompts.py`." verbatim. VERIFIED.
- archive/AGENT_HANDOFF_archive_2026-07-12.md § Existing Prompt Inventory (line 248): "Run `find prompts/ -name \"*.md\"`... Update `GEMINI.md` with the complete list under `## Prompt Inventory`". VERIFIED.
- Decay quantification: archived GEMINI.md § Prompt Inventory (line 164) lists exactly 14 prompt files; `find prompts -name "*.md" | wc -l` at HEAD = 28. Last list-update commits 33c417e and c4c4b5b both 2026-01-30. All three numbers/dates in the record reproduce. `documented` label CONFIRMED — this is the strongest-evidenced record in the sample.
- Primary-only check — search run: `grep -n -i "runtime-scanned|enumerat|hand-maintained|workflow inventory"` over the three synthesis docs → only an unrelated atlas line ("enumerate volatile references" about maps). Classification CONFIRMED.

### P-provenance-records-07 (primary-only, documented; absorbs P-routing-doc-structure-17)
- RECENT_SESSION_DECISIONS_2026_04_13.md § Gemini SDK Timeout Unit Pitfall (line 24) with "Operational takeaway:" block (line 38). VERIFIED.
- Convention absent from RECENT_SESSION_DECISIONS_2026_03_12.md (`grep -c -i "operational"` = 0). VERIFIED.
- Every decision file from 04_13 onward carries an "Operational X" labeled block (exact "Operational takeaway" in 10 of 14; variants "Operational interpretation/limits/result/notes" in the other 4 — the record's mechanism section explicitly lists variants). "Near-universal" is fair. VERIFIED.
- OPERATIONS_AND_PITFALLS.md line 161-162: "Operational takeaway: - if a future timeout regression appears, verify the seconds-to-milliseconds conversion before chasing auth, region, or model selection". VERIFIED.
- **Finding (minor):** the source line claims "Operational takeaway:" blocks "recurring 4+ times" in WORKFLOWS_AND_ROUTING.md; the exact phrase occurs 3 times (lines 283, 301, 454 — matching the three named sections) plus one "Operational route" variant. Overcount.
- **Finding (minor, shared with P-08):** "born 2026-04-13 [documented]" is dated by the filename's session label; the 04_13 file's first commit is 353300f 2026-04-18 — the same group's P-18 record documents that filename dates are session dates, not commit dates, but P-07 does not carry the caveat. The dated evidence exists; the precision of the birth date is overstated by up to 5 days.
- Primary-only check — searches run: `grep -n -i "operational takeaway|takeaway"` and `grep -rn -i "operational takeaway"` across synthesis docs and non-oracle corpus → 0 hits. Classification CONFIRMED.

### P-provenance-records-08 (primary-only, documented; absorbs P-routing-doc-structure-16)
- 2026_04_21: "describe the catalog as the rate authority for in-scope estimated pricing" (line 80) / "do not describe the normalization layer as the place where rates are decided" (line 81). VERIFIED.
- 2026_04_25 line 62: "do not describe the `2200` value as the overall prompt budget for `Image2ImageJsonPrompt`". VERIFIED.
- 2026_06_05 line 16: "do not describe or design this surface as `master.top_overlay_bar`...". VERIFIED.
- WORKFLOWS_AND_ROUTING.md line 302 ("do not describe the `2200` runtime-context cap as a global prompt budget" — the same-sentence dual-home claim justifying the cross-group merge is literal), line 557 ("it is not a global cross-job quota governor"), line 361 ("conversion-only"). OPERATIONS_AND_PITFALLS.md § Convert To Paragraph Scope (line 309). ALL VERIFIED.
- `documented` label: "first heavy use 2026-04-21" carries the same session-date caveat (04_21 file first committed d8fe695 2026-04-22). Within one day; folded into the shared minor finding.
- Primary-only check — search run: `grep -n -i "do not describe"` over the three synthesis docs → 0 hits. Classification CONFIRMED.

### P-provenance-records-16 (secondary-only, recent-synthesis-only)
- UPKEEP_ATLAS.md § Known Gaps And Maintenance Backlog (line 233): "It is a review queue, not permission to broaden unrelated work." verbatim (line 235); exactly 6 `###` gap entries, each naming drift + absorbing pass. VERIFIED.
- Mirror: AGENT_DOCUMENTATION_UPKEEP_REPORT.md § Current Maintenance Gaps (line 274). VERIFIED.
- Independent-verification claims: the `[1,999]` placeholders are real (recount above) and the tombstones are real (stubs read). VERIFIED.
- Secondary-only check — search run: `git grep -n -i "backlog|known gaps" -- "*.md"` (tracked corpus) → only docs/figma/AGENT_GUIDE.md:221 "Known gaps from early JSON Blend v4 run-detail testing" (the narrow primary cousin the record already credits). No primary source states the repo-wide backlog-plus-no-scope-license rule. Classification CONFIRMED.
- `documented` phrasing is carefully bounded ("self-reported by its own output artifact... unproven as practice") — not overclaimed. VERIFIED.

### P-provenance-records-20 (both, documented)
- Live stubs: AGENT_HANDOFF.md and GEMINI.md are 5-line stubs with deprecated title, dated (2026-07-12) reason sentence, "Start with AGENTS.md" pointer, archive link. VERIFIED verbatim.
- Byte-identical claim: `diff` of archive/AGENT_HANDOFF_archive_2026-07-12.md vs `git show 5f1f494:AGENT_HANDOFF.md` → sole difference is the retitled first line ("# AGENT_HANDOFF.md (Archived 2026-07-12)"). Same for GEMINI.md. VERIFIED exactly as claimed.
- Secondary: atlas § Documentation Classes / Archive (lines 84-92, tombstone + never-silently-updated rules), trigger-matrix supersession row (line 113 "Move to `archive/`, repair current routes, and add a tombstone..."), § Known Gaps / Legacy navigation (stub-removal condition pre-declared); AGENTS.md § Deprecated Root Guides (line 71) "should not receive new session-log entries". ALL VERIFIED.
- Archive-before-rewrite practice since 2026-01/02: c2be226 (2026-01-18) moved files into archive/ (R100 renames confirmed); dd49f79 (2026-02-02, archive/auto-agent.sh), fbc56d0 (2026-02-07, archive/project_structure_archive_26-2-7.md), b013574 (2026-03-06, archive/ARCHITECTURE_archive.md + project_structure_archive.md). `documented` label CONFIRMED.
- AGENT_HANDOFF.md has exactly 4 commits; GEMINI.md exactly 30 — matching the group's P-21/P-22 claims. VERIFIED.

### P-provenance-records-23 (possibly-unnecessary, do-not-generalize)
- AGENT_CONSULT.md: verbatim consult transcripts (embedding inquiry + Gemini timeout consult with ranked hypotheses), no header, no dates, no maintenance instructions. VERIFIED.
- History: created c7069e9 (2026-01-19) with only the 3-line embedding question; same commit adopts `geminiEmbedding001` in code (3 occurrences in the diff) with no answer written back; timeout consult landed a43213d (2026-03-01), which also modified prompthelper/providers/gemini_cli.py (+183/-); last touched 5f1f494 (2026-05-30). ALL VERIFIED, including the record's most specific claims.
- Sweep fate: `grep -c "AGENT_CONSULT"` in AGENTS.md / UPKEEP_ATLAS.md / AGENT_DOCUMENTATION_UPKEEP_REPORT.md → 0/0/0 (unmentioned by all three synthesis docs). Only inbound reference: oracle ATLAS.md § Primary Source Docs And Companion Docs (line 306) lists `AGENT_CONSULT.md` — and also still lists `GEMINI.md` and `AGENT_HANDOFF.md`. Conflict claim VERIFIED. "Missed, not spared" correctly labeled [inferred].
- possibly-unnecessary + do-not-generalize=yes both well-supported by the verified vestigial state. CONFIRMED.

### P-agent-conduct-15 (primary-only)
- figma-code-map.md line 49: "These are source/model boundaries, not permission for Figma to alter protected..." VERIFIED. figma-code-map.json `mappingPolicy.useFor`/`doNotUseFor` (lines 22-29). VERIFIED. AGENT_GUIDE.md line 153: "Do not let tool availability override the PromptHelper contract rules." verbatim. VERIFIED. docs/figma/exports/phase7c_local_code_mapping_pivot_2026_06_04.md exists. VERIFIED.
- Historical origin: Phase 7C pivot dated 2026-06-04 [documented] — dated export file exists; tool-clause timing correctly labeled [inferred]. Not overclaimed.
- Primary-only check — search run: `grep -n -i "permission|capability"` over the three synthesis docs → atlas line 235 (scope license, unrelated), atlas trigger row (agent permissions routing, unrelated), report line 202 ("capability gating" = product feature checklist item, context read and confirmed unrelated). Classification CONFIRMED.

### P-routing-doc-structure-01 (phase-dependent, both)
- Both live 5-line stubs and both dated archives verified (see P-provenance-records-20). Byte-identical-except-title claim independently re-verified. VERIFIED.
- No CLAUDE.md anywhere in the repo (full `find` excluding venv/node_modules). VERIFIED.
- AGENTS.md line 71 (deprecated tombstones / "not current authority") — exact line number correct. UPKEEP_ATLAS.md § Legacy navigation at ~line 268 ("Root tombstones remain temporarily because existing orientation material still refers to those filenames") — correct. AGENTS.md line 3 self-description "the lightweight entry point for agents working anywhere in this repository" verbatim. ALL VERIFIED.
- Archaeology: no root AGENTS.md/UPKEEP_ATLAS.md/report ever committed on any branch (`git log --all` over all branches → empty). 9924e93 (2026-06-03 "Ignore philosophy docs scratch directory") exists; `git log --all -- "docs/philosophy/*"` → nothing recoverable. VERIFIED.
- Residual-pointer conflicts: project_structure.md line 157 still lists GEMINI.md under "High-level docs/state"; oracle ATLAS.md § Primary Source Docs still lists GEMINI.md and AGENT_HANDOFF.md. Both VERIFIED.
- Phase-dependent activation: stub reason sentences name the transition ("no longer represents the current documentation authority model"; "phase and logging instructions are superseded"). Supported. VERIFIED.

### P-routing-doc-structure-05 (primary-only, documented)
- HEADLESS_PROTOCOL.md line 9: "This file is not a second routing index." verbatim. CHANNEL.md line 3: "the narrow writable request/response surface referenced by..." verbatim. UPDATE_GUIDE.md § Canonical Responsibilities (line 6). IMAGE2IMAGE_JSON_CANDIDATE_SCORING_REFERENCE.md line 7: "It intentionally avoids JsonBlend details." IMAGE2IMAGE_JSON_AGENT_GUIDE.md lines 667-669 ("separate systems... do not share the same runner or artifact contract") and line 90 ("keep the workflow id distinct"). ALL VERIFIED.
- `documented` origin: `git show c799701 -- HEADLESS_PROTOCOL.md` confirms, in one commit, deletion of "## Operating Rules" and "## Escalation Rules" and addition of "## Scope" containing the non-overlap sentence — exactly the claimed write-the-clause-in-the-commit-that-excised-the-duplication evidence. CONFIRMED. The image2image [inferred] label is appropriately conservative.
- Primary-only check — search run: `grep -n -i "one role|single role|non-overlap|not.*second routing"` over the three synthesis docs → 0 hits. Classification CONFIRMED.

### P-interpretation-pitfalls-12 (primary-only, do-not-generalize)
- PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md line 257: "Always copy the full launch-args block, even for quick probes." verbatim (in the WSL silent-hang entry). README.md § Current Known-Good Approach (line 33) + line 38: "The generic cached Playwright CLI was unreliable for this app in WSL". VERIFIED.
- Archaeology: b667410 (2026-07-07 18:53, "Document Playwright hang and .next collision failure modes in capture guide", +9 lines to the guide) exists; the immediately preceding commit 43d46bf (18:52) is the Monaco diff-editor fix — the "one minute after" claim is literally correct. [documented for the append; inferred for the trigger] labels appropriate. VERIFIED.
- Primary-only check — search run: `grep -n -i "playwright|launch-args|known-good"` over synthesis docs → routing-only mentions (file listed in doc tables), no restatement of the rule. Classification CONFIRMED.
- Do-not-generalize=yes well-founded (WSL/Chromium flag block environment-entangled). CONFIRMED.

---

## Findings

1. **minor — P-structured-maps-06** (inventory/groups/structured-maps.md, Sources bullet 3, line 98): stale anchors on WEB_WORKFLOW_LIST and WEB_BATCH_DOWNLOAD are jointly dated "2026-04-12 (7da9bc1)". Git shows 7da9bc1 touched only web/app/api/workflows/route.ts; the WEB_BATCH_DOWNLOAD file (web/app/api/queue/[id]/download/route.ts) was 71 lines until b912939 (2026-04-23) shrank it to 27, so its anchor (end=64) went stale on 2026-04-23, not 2026-04-12. Suggested fix: split the dating — WEB_WORKFLOW_LIST → 7da9bc1 2026-04-12; WEB_BATCH_DOWNLOAD → b912939 2026-04-23. (CR-06's softer "some stale since 2026-04-12" remains accurate.)
2. **minor — P-provenance-records-07** (inventory/groups/provenance-records.md, Sources bullet 3, line 107): "Operational takeaway:" blocks in WORKFLOWS_AND_ROUTING.md "recurring 4+ times" — the exact phrase occurs 3 times (the three sections the record itself names), plus one "Operational route" variant. Suggested fix: change "4+" to "3 (plus a variant)" or drop the count.
3. **minor — P-provenance-records-07 / P-provenance-records-08** (lines 111 and 127): the `documented` birth dates ("born 2026-04-13"; "first heavy use 2026-04-21") are session-label dates from filenames; first commits are 2026-04-18 (353300f) and 2026-04-22 (d8fe695). The same group's P-18 record documents this retroactive-authoring pattern, but P-07/P-08 do not carry the caveat. Suggested fix: append "(session-dated; first committed 04-18 / 04-22)" so the `documented` label is precise about the dating channel.

No blockers and no majors: no false or unsupported claim, no misclassified net source class, no overclaimed historical-origin label, and no principle in the sample warranting removal or merging was found.

## Notes for adjudication

- Every commit hash cited in the sampled records exists with the claimed date and, where quoted, the claimed subject (ab903be, c6b0279, 0c3edd9, c799701, 636aa2a, 7da9bc1, 98a6997, dd97de2, b667410, c7069e9, a43213d, 5f1f494, 33c417e, c4c4b5b, c2be226, dd49f79, fbc56d0, b013574, 9924e93, ba4c711, 98bdf2e, 77f655b, 353300f, d8fe695).
- Independent recount of docs/dataflow-index.json (136 anchors / 0 missing / 12 past-EOF / 5 placeholders) adjudicates register entry CR-07 in favor of the extraction's count of 12; the atlas's 11 most plausibly excluded the off-by-one events-route anchor (end 133 vs 132 lines), confirming the register's own hypothesis.
- The two recent-synthesis-only principles (P-authority-ownership-08, P-provenance-records-16) and the sampled flagged sub-components (8-rung total order, Figma four-artifact set, placeholder ban) all genuinely have no primary-source statement — the consolidators' flags are accurate and the searches are reproducible from this report.
- The specimen repo was accessed read-only throughout (git log/show/grep/diff/find only; no writes, checkouts, or staging).
