# Archaeology batch 5 — git-history findings

Investigator: read-only pass over /home/kentskooking/projects/prompthelper-local (branch `master-interface-layout`), 2026-07-12. All commands: git log / log -S / show / diff / ls, file reads, plus reads of `~/.codex/skills/` (outside the specimen). No writes to the specimen.

---

## jsonblend-04 — Did July 2026 code changes stale the pack's defaults/worker sections?

**Finding [documented]:** No. The 2026-07-07 mtimes trace to commit `98a6997` (2026-07-07, "Add JsonBlend v6b condense stage (phase 1: direct V4, Gemini)"). Its `model-ops.ts` diff is +7 lines: optional `maxOutputTokens` threading only. `run4.ts` gains a condense stage and a deferred pool close ("The worker pool stays open past the blend itself so the optional condense…"); no watchdog, pool-size, or timeout changes. Frontend change is a new default-off "Condense Blended Output" checkbox — provider/model/thinking defaults untouched. Pool default is still `6` (`model-ops.ts:249`). So the documented defaults/worker/watchdog sections remain accurate.

**Secondary finding [documented]:** The pack is nonetheless incomplete, not wrong: the pack's last commit remains `2d704b6` (2026-06-12), while the v6b feature was documented elsewhere — dataflow map/index in `98a6997` itself and oracle atlas in `97a8431` (2026-07-09, "Document JsonBlend v6b condense stage in oracle atlas"). New artifacts (`uncondensed_blend.json`, `condense_report.json`) and the condense stage are absent from the pack's artifact map. Lockstep doc practice held for oracle/dataflow docs but lapsed for this pack.

---

## jsonblend-09 — Dating the reverted-design warnings

**Model-aware / eager worker-spawn experiment [documented]:** Introduced `f71ac90` (2026-04-21, "jsonblend: add model-aware worker scheduling"); reverted the same day by `136de96` (2026-04-21 22:48, "jsonblend: revert model-aware worker scheduling"). The revert commit itself added a dated rationale file, `todos/jsonblend_model_aware_worker_scheduling_followup_2026_04_21.md` ("Status: reverted from active code on 2026-04-21 after dev-server instability"; eager spawning of `jsonblend_ops.py` children under `next-server`; prescribed future direction = lazy spawn + global pressure control). Rationale therefore landed in lockstep with the revert. The pack's "Important historical warning" text landed one day later at pack creation `a1d19be` (2026-04-22) — near-lockstep, verified via `git log -S 'eager full-pool warmup'`.

**Pool default 6 [documented]:** The revert restored default 4; `ab0a42e` (2026-04-24, "Set JsonBlend SDK worker pool default to 6") raised it — one-line diff, 4→6, without eager warmup. Doc refreshed next day (`8b48c03`, 2026-04-25, "Refresh JsonBlend agent defaults docs"; introduces the "fixed default of 6" wording per `-S`). Current code confirms `DEFAULT_JSONBLEND_SDK_WORKER_POOL_SIZE = 6` at `web/server/blend/model-ops.ts:249`.

**CANDIDATE_TIMEOUT_MS wrappers [documented]:** Introduced `1d85257` (2026-05-08, "Migrate Flash-Lite pricing and harden JsonBlend runs") — 90,000 ms default in engine4/engine5, documented in COMMON guide in the same commit. Removed `7b6861b` (2026-06-05, "Update JsonBlend downstream watchdog instrumentation"), which deleted both env-var reads AND added the "do not reintroduce the older `JSONBLEND_V4_CANDIDATE_TIMEOUT_MS` / `JSONBLEND_V5_CANDIDATE_TIMEOUT_MS` blunt wall-clock wrapper" warning in the same commit — lockstep, not retrospective. Note the wrappers postdate the pack-creation warning; the guide's warning block accreted a second reverted design 6 weeks after the first.

---

## services-01 — When was the config.yaml caveat added, and did an incident precede it?

**Caveat date [documented]:** `a87ced8` (2026-05-31, "Update vLLM agent API guide"), a major rewrite (149 insertions / 329 deletions) of VLLM_AGENT_API_GUIDE.md. It added verbatim: "`config.yaml` in the vLLM repo still defaults to Qwen 3 VL 30B FP8 with an 8k context. Do not infer the live runtime from `config.yaml`." and "`GET /model` is the source of truth." The pre-rewrite guide (since `9e939d0`, 2026-04-28) had itself asserted "Current repo default and live served model name: `qwen3-vl-30b-fp8`" — equating config with live. The caveat was written against observed config/live drift after the Gemma 4 migration (Gemma 4 profiles documented from `173d94d`, 2026-04-30).

**Preceding hardcoded-id episode [corroborated]:** `17070ba` (2026-05-02, "Accept active vLLM model for camera geometry") removed a hardcoded `qwen3-vl-30b-fp8` expectation in `web/server/image2image-json/run.ts`: the old code fell back to Gemini Flash-Lite whenever the live model differed from the hardcoded id; the fix switched to accepting whatever `/model` reports ("the active model reported by local vLLM `/model`"). This is a concrete, dated instance of hardcoded-model-id behavior being replaced by live introspection, 4 weeks before the doc caveat. **[inferred]** that this episode (plus the Qwen→Gemma drift it exposed) motivated the 2026-05-31 caveat; no explicit incident record links them. **[unknown]** whether any agent specifically trusted `config.yaml` in a logged incident.

---

## services-14 — Does the capture guide's failure-mode inventory accrete?

**Finding [documented]:** Yes — two commits total. `018676e` (2026-06-04, "Add Playwright Figma handoff assets") created the guide with 7 "Known Failure Modes" entries (snapshot timeouts, resize hangs, run-code hangs, WSL compositor/permission issues, full-page fragility, the crashpad env-prefix failure, loading-state captures). `b667410` (2026-07-07 18:53, "Document Playwright hang and .next collision failure modes in capture guide", +9 lines) appended exactly 2 entries: (1) omitting known-good compositor args does not fail loudly — `page.goto` works but `waitForSelector`/`evaluate` hang indefinitely in WSL; (2) never run `npm run build` against a dev server's shared `web/.next` — blanket 404s / `PageNotFoundError`. The inventory is accretive, not one-shot, though on a two-event sample.

**Triggering events [inferred]:** `b667410` landed one minute after `43d46bf` (18:52, "Fix original-pane word wrap by creating the Monaco diff editor directly"), capping a same-day Monaco JSON-editor-overlay session (`f35e095` 15:35, `ac01877` 15:54) that involved browser verification and webpack/Monaco bundling — plausible occasions for both the capture hang and a build/dev-server `.next` collision. Timing adjacency is documented; the causal link is inferred (no commit states what triggered the entries).

---

## services-18 — Is the in-repo job-lookup SKILL.md in sync with the installed skill; which is authoritative?

**Sync status [documented]:** As of 2026-07-12, `agents/prompthelper-job-lookup/` and `~/.codex/skills/prompthelper-job-lookup/` are byte-identical (`diff -r` clean: SKILL.md and scripts/lookup_job.py).

**Direction of copy [documented]:** The installed skill is the original — its files carry mtimes of 2026-04-20/2026-04-28, and the repo copy (added `fe28ff3`, 2026-07-07 11:43) preserves those same mtimes. The commit message says explicitly: "Repo-local copy of the queue job inspection skill (SKILL.md + lookup_job.py)". `b4e9127` (11:44, "Remove Windows Zone.Identifier artifacts from job-lookup skill") confirms a filesystem copy event. Both the in-repo SKILL.md and BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md §9.1 invoke the installed path (`python3 ~/.codex/skills/.../lookup_job.py`) — the installed copy is the execution target.

**Authority on divergence [unknown]:** No document declares which copy wins if they diverge; no sync mechanism exists beyond the one manual copy (5 days old). The "copy" framing implies the installed skill is the source [inferred], but this is undeclared. No divergence has yet occurred (installed copy unmodified since 2026-04-28).
