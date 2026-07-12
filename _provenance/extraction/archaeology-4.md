# Archaeology pass 4 — git-history findings for flagged rules

Investigator: git-history subagent, 2026-07-12. All evidence from read-only git commands and file reads in /home/kentskooking/projects/prompthelper-local (branch master-interface-layout, dirty working tree left untouched). Labels: documented | corroborated | inferred | unknown.

---

## domain-15 — review process behind 890379c; dual-sided update: policy or one-off?
**Label: documented** (review process and one policy side); the mirrored both-sides mechanism itself is not stated policy.

The review process is named in the commit itself: 890379c (2026-07-09) adds an addendum to `agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_07_09.md` headed "Gateway Doc-Review Hardening (same day, follow-up)": "A fresh-agent documentation review surfaced five gaps plus one behavior caveat; all were addressed." So: an agent-run doc review of the just-created gateway (d48e9e5, same day), findings enumerated, all fixed in one commit. Updating PORTABILITY.md was standing policy before this: `agents/prompthelper-oracle/UPDATE_GUIDE.md` (since 70d04b9, 2026-05-09) instructs "If the change touches … local-state boundaries, re-check `PORTABILITY.md`" and "update `PORTABILITY.md` if the product protocol changed". The specific mirrored-paragraph, both-owner-docs-in-one-commit pattern is nowhere stated as policy — it emerged from fixing all enumerated review findings in one pass [inferred: one-off execution of a policy-backed obligation, not a declared dual-sided rule].

## integration-02 — origin of the Discovery Note; is the harness limitation still current?
**Label: documented** (origin); **unknown** (motivating incident); **corroborated** (limitation still asserted).

The Discovery Note was present verbatim in the skill's creation commit 0c3edd9 (2026-03-16, "Add PromptHelper feature integration skill") — it was born with the file, not added later (`git log -S "Discovery Note"` returns only 0c3edd9). No commit message, session note, or doc records an observed fresh-session discovery failure prompting it; the only earlier skill (oracle, c6b0279, 2026-03-12) carries no such note, so the motivation is unknown (possibly anticipatory). The limitation is still asserted as current: the untracked root AGENTS.md (2026-07-12) line 54 restates "Repo-local skill definitions under `agents/` may not automatically appear in every agent harness." The router improves orientation/reachability of the files but does not claim to fix skill-list surfacing — the note is not vestigial.

## integration-04 — pre-2026-03-16 regressions grounding the § 1a checklist claim
**Label: corroborated** (matching regressions exist, dated days before the skill); **inferred** (that these specifically motivated the checklist).

Documented fixes in the week before skill creation (0c3edd9, 2026-03-16 11:39) match the checklist's failure classes exactly:
- 89ec1fa (2026-03-10) "Preserve batch worker reuse and scene audio toggle" — canonical missed-surface bug: `analyzeAudio` was absent from the zod `requestSchema` (validation surface dropped the field) and `max_workers`/`is_video` were missing from the queue GET response; the fix spans 8 files across form, builder, schema, queue route, worker, runner, tests.
- fb9c6a4 (2026-03-08) "Fix batch result slot count logic…" — result-rendering surface only (RunDetailView).
- bc2b36a (2026-03-14) "Fix mixed candidate cost aggregation" — persistence + rendering (queue/db.ts, RunDetailView).
- b6bb481 (2026-03-14) "Fix batch reuse combo workflow materialization" — builder surface.
No artifact explicitly links these to the checklist; the causal claim stays inferred, but the empirical claim ("regressions often come from missing one of these surfaces") is grounded by real, dated instances.

## integration-08 — do path changes co-update the dataflow triplet; when did [1,999] anchors enter?
**Label: documented.**

Co-update in the same commit is the dominant observed pattern: dcdff4f and 8c52a6b (2026-03-16), 3bd7f4f (2026-04-23), 98a6997 and f35e095 (2026-07-07), 05611f1 and 890379c (2026-07-09) all mix runner/queue/UI code with dataflow-index.json changes (often mermaid/README too; sometimes index-only, consistent with the skill's report-or-justify allowance). One documented lag case: a92381b (2026-05-30, "feat: add Seedance v3 runtime workflow") added a new workflow with no map update; f7cae91 (2026-05-31, "docs: document Seedance v3 routing", docs-only) updated the triplet the next day. The five `[1, 999]` placeholder anchors all entered in 98a6997 (2026-07-07) with the new SPECIAL_JSONBLEND_CONDENSE node's five files — they were written as placeholders at node creation, not later decay. Working tree and HEAD are identical on those lines.

## integration-12 — what f6ce05e changed vs 0c3edd9; motivated by an observed omission?
**Label: documented** (diff); **unknown** (motivation).

f6ce05e (2026-03-16 14:48, "Tighten feature skill doc closeout reporting") is a one-line diff: it adds exactly one bullet to SKILL.md's closeout list — "which of `docs/dataflow-map.mermaid`, `docs/dataflow-index.json`, and `docs/dataflow-README.md` were updated, and a short reason for any that were not changed". Nothing else changed. It landed 3h09m after creation commit 0c3edd9 (11:39 same day), i.e., the report-or-justify obligation was a same-day tightening of a just-created protocol. Whether it followed an observed silent doc omission during the skill's first use is not recorded anywhere (commit body is subject-only; no session note from that date) — plausible given the timing, but strictly unknown.

## integration-27 — missing policy block in phase-gate openai.yaml: deliberate or oversight?
**Label: unknown** (deliberateness); the surrounding facts are documented.

Census of all three launcher yamls: `prompthelper-oracle` (created c6b0279, 2026-03-12) and `prompthelper-feature-integration` (created 0c3edd9, 2026-03-16) both carry `policy: allow_implicit_invocation: false` from their creation commits. `phase-gate-orchestrator/agents/openai.yaml` was created without any policy block (934dc3a, 2026-05-03, 4 lines) and was revised twice — 7514557 (2026-05-23) and 0b73b99 (2026-05-25) — both edits touching only `short_description`/`default_prompt` text, never adding a policy block. No document in the repo discusses invocation policy or the yaml schema. Reading: the two March-era skills share the convention; the May-era skill omits it and two subsequent deliberate edits to the same tiny file did not add it. That weakly suggests the omission was simply never revisited (convention not carried forward) rather than a documented deliberate stance [inferred lean]; no evidence settles it.

## image2image-04 — do defaults docs sync with policy-constant changes?
**Label: corroborated** (same-commit doc-sync habit in the subsystem); the specific defaults block is **untested by history**.

`web/lib/image2image-json-policy.ts` has three commits, the last being c2cc0f1 (2026-04-28, "Update Image2ImageJson default candidate settings") — one day before the pack and its "Current defaults and limits" section were created (693a128, 2026-04-29). No documented default value (policy constants, wrapper defaults, 2200 cap — cap unchanged since 6cf290a 2026-02-19, `adaptive_package` since cd7f5e2 2026-04-29) has changed since pack creation, so the defaults block has never faced a re-sync test: its accuracy today (spot-verified in extraction) demonstrates value stability, not a proven habit. Adjacent evidence supports a same-commit sync habit: c2cc0f1 itself co-updated `agents/prompthelper-oracle/WORKFLOWS_AND_ROUTING.md`; post-pack behavior changes fafcdfc and 8a3ed4b (both 2026-05-29) co-updated the pack guide + scoring reference in the same commits; 2d704b6 (2026-06-12) synced vLLM/Gemma guidance across 9 docs at once.

## image2image-06 — cited hashes real? recency bullets pruned or accreting?
**Label: documented.**

All five hashes exist and are authored 2026-04-29, matching the guide's "2026-04-29 session" claim: 268ca46 10:17 "Add Image2ImageJson live result slots"; e25a859 14:53 "Add Image2ImageJson composite replay visualization"; 7eab6b7 15:06 "Show composite replay panel during active runs"; 9bcb464 16:00 "Extract Image2ImageJson schema template scoring"; cd7f5e2 17:03 "Add adaptive schema package scoring". The README's "Recent operational changes" list only accreted: created with five bullets (693a128), +1 bullet in 30cf004 (both 2026-04-29), none ever removed — and the README has zero commits since 2026-04-29, so the list is frozen while behavior kept changing (fafcdfc/8a3ed4b 2026-05-29, 2d704b6 2026-06-12 edited the guide's body sections but neither README list nor the guide's "Recent Relevant Commits" list, which still names only the five 2026-04-29 hashes). Pattern: accrete-then-freeze, no pruning discipline observed.

## image2image-07 — e45566f real? which commit removed blanking, and when was the rollback note added?
**Label: documented.**

e45566f exists: 2026-03-21 00:59, subject exactly "Blank schema-fill template values for candidate prompts" — hash, subject, and date in the docs are all accurate. `git log -S blankSchemaTemplateValues` returns exactly two commits: e45566f (introduction) and 8a3ed4b (2026-05-29, "Preserve schema values for image2image candidates"), which deleted the `blankSchemaTemplateValues` function and its call site in `web/server/image2image-json/run.ts`. The rollback reference was added in that same commit 8a3ed4b, in both `IMAGE2IMAGE_JSON_AGENT_GUIDE.md` and `IMAGE2IMAGE_JSON_CANDIDATE_SCORING_REFERENCE.md` (plus oracle `WORKFLOWS_AND_ROUTING.md` and updated tests) — discipline at reversal time, not a retrofit. The rollback-reference practice of image2image-07 was executed atomically with the behavior reversal it documents.
