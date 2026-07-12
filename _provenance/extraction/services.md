# Extraction: services

- **Cluster key:** services
- **Cluster title:** Runtime-adjacent guides, runbooks, and external adjuncts
- **Files covered:**
  - /home/kentskooking/projects/prompthelper-local/agents/vllm/VLLM_AGENT_API_GUIDE.md
  - /home/kentskooking/projects/prompthelper-local/agents/vision-service/vision-service_guide.md
  - /home/kentskooking/projects/prompthelper-local/agents/playwright/README.md
  - /home/kentskooking/projects/prompthelper-local/agents/playwright/PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-job-lookup/SKILL.md
  - /home/kentskooking/projects/prompthelper-local/agents/external-skills/README.md
  - /home/kentskooking/projects/prompthelper-local/BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md
- **Extraction date:** 2026-07-12
- **Verification performed (read-only):** `~/.codex/skills/prompthelper-job-lookup/scripts/lookup_job.py` exists; `output/playwright/` contains dated run dirs (`figma-baseline-2026-06-04`, `master-feed-virtualization-2026-06-09`, `result-feed-drag-diagnosis`); `~/.codex/skills/` contains `prompthelper-oracle` and `prompthelper-feature-integration` but NOT `fullstack-dev`; `git log --oneline --follow BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md` → `5208d1d Add batch debug runbook and smoke matrix harness`, then `3bd7f4f Migrate Phase 13 queue callers and docs`, then `5f1f494 Replace deprecated Gemini 3 Pro preview routing`.

---

### RULE services-01: Live service introspection outranks prose and checked-in config

1. **Rule as written:** "Do not infer the live runtime from `config.yaml`. ... `GET /model` is the source of truth." — agents/vllm/VLLM_AGENT_API_GUIDE.md § Current Service State (operational caveats). Independently: "If you need to know what is live, trust `/metrics` more than prose docs." — agents/vision-service/vision-service_guide.md § Compatibility Notes.
2. **Source class:** primary
3. **Invariant protected:** Agents' runtime assumptions (active model id, context window, selected backends, concurrency, auth mode) always match the actually-running service, never a written record of it.
4. **Failure prevented:** Acting on stale config or prose — e.g., budgeting 24k tokens against a relaunched 8k profile, hardcoding a model id the current instance does not serve (400 `model_not_available`), or assuming a backend is loaded when it is not. Both guides prescribe the same remedy: discover, then clamp behavior to what discovery returned ("If `/model` reports a different profile contract, clamp behavior to the live runtime"; "Hit `/metrics` immediately to confirm selected backends and loaded state"). The vllm guide also prescribes a preflight sequence (health → ready → model → inference) and forbids hardcoding alternate-profile ids ("discover those through `/model` after relaunch instead of hardcoding them").
5. **Historical origin:** The vllm guide documents a live drift instance motivating the rule: "`config.yaml` in the vLLM repo still defaults to Qwen 3 VL 30B FP8 with an 8k context" while the live service ran Gemma 4 at 32k — the rule reads as written against observed config/runtime drift. [inferred]
6. **Mechanism vs principle:** mechanism: authoritative live endpoints (`/model`, `/ready`, `/metrics`) plus a prescribed preflight call sequence plus caller-side clamping of budgets to the discovered `max_model_len`; principle: where an introspectable runtime exists it sits at the top of the evidence hierarchy — documentation states expected defaults only and explicitly subordinates itself to live introspection; portability: high — any system exposing runtime state endpoints, and the subordination clause costs one sentence; alternatives: docs generated from runtime state, startup banners, contract tests that fail on drift, `--version`/status CLIs; non-applicability: no live or introspectable runtime (static libraries, documentation about code rather than services).
7. **Activation model:** always-active — constitutional evidence hierarchy wherever a live service is involved; practical firing point is any moment an agent is about to make a runtime-dependent assumption.
8. **Conflicts:** The vllm guide's own detailed prose "Current Service State" block (dated 2026-06-13) can drift, and `config.yaml` in the vLLM repo actively disagrees with the live runtime. Both conflicts are resolved inside the same document by explicit subordination: prose/config = expected default, live endpoint = truth, clamp on mismatch. Live endpoint has both apparent authority and freshness; the doc concedes this.

**Git flag:** When was the "do not infer the live runtime from `config.yaml` / `GET /model` is the source of truth" caveat added to VLLM_AGENT_API_GUIDE.md, and did it follow a concrete incident where an agent trusted `config.yaml` or a hardcoded model id? (Material: this is the cluster's central evidence-hierarchy rule.)

---

### RULE services-02: Date-stamp current-state claims and anchor guidance to dated verified runs

1. **Rule as written:** [paraphrase] Current-state blocks carry explicit dates and provenance runs: "Default PromptHelper vLLM profile as of 2026-06-13" (VLLM_AGENT_API_GUIDE.md § Current Service State); "This guide comes from the successful Figma baseline capture on 2026-06-04." (PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md § Purpose); runbook title "Image2Image Batch Debug Runbook (February 2026)" plus a dated incident timeline (§ 3).
2. **Source class:** primary
3. **Invariant protected:** Readers can judge the staleness of any mutable-state claim and trace prescriptive guidance back to the concrete dated run that proved it.
4. **Failure prevented:** Undated snapshots reading as timeless truth — agents unable to tell whether a recorded profile, recipe, or model policy predates a service relaunch or refactor, and therefore unable to apply services-01's subordination correctly.
5. **Historical origin:** Practice appears in three independently authored documents (June 2026 vllm guide, June 2026 capture guide, February 2026 runbook); origin of the convention itself unknown. [corroborated as live practice; origin unknown]
6. **Mechanism vs principle:** mechanism: "as of <date>" headers, dated titles, "found during <run> on <date>" provenance lines, dated timeline sections, and dated artifact directory names (`output/playwright/figma-baseline-2026-06-04` verified present); principle: freshness metadata is part of the claim — a statement about mutable state is incomplete without its observation date; portability: high; alternatives: last-verified stamps, CI-refreshed timestamps, staleness linting; non-applicability: content invariant by construction (mathematical facts, frozen protocol specs).
7. **Activation model:** trigger-activated — trigger: writing or updating any claim about mutable runtime state, or recording an empirically derived recipe.
8. **Conflicts:** none

---

### RULE services-03: State non-capabilities and ownership boundaries explicitly

1. **Rule as written:** "Audio is disabled and remains owned by Whisper." — VLLM_AGENT_API_GUIDE.md § Current Service State; "Audio payloads are disabled by the current Gemma 4 profile and should not be routed to vLLM." § Image And Video Requests; "Depth is intentionally unsupported. `POST /analyze-depth-structure` returns `410` with a machine-readable error." — vision-service_guide.md § Endpoint Surface.
2. **Source class:** primary
3. **Invariant protected:** Agents route work to the owning service and do not "fix" intentional gaps or re-enable deliberately excluded capabilities.
4. **Failure prevented:** Routing audio payloads to a service that rejects them; treating the intentional depth `410` as a bug and re-implementing removed functionality; boundary erosion where each agent independently redecides ownership.
5. **Historical origin:** unknown. The choice to make the boundary machine-readable at runtime (`410 unsupported_endpoint`, `--limit-mm-per-prompt '{"audio": 0}'`) suggests deliberate design to keep the boundary self-documenting even when prose goes stale. [inferred]
6. **Mechanism vs principle:** mechanism: prose ownership statements ("remains owned by Whisper") paired with loud machine-readable runtime refusals; principle: a service boundary is only safe if documentation names the owner of the excluded capability AND the runtime refuses loudly rather than degrading silently; portability: high; alternatives: ADRs, capability manifests, gateway-level routing rules; non-applicability: single-service systems with no capability overlap between components.
7. **Activation model:** trigger-activated — trigger: a task involves a capability at or beyond the service's declared ownership boundary (e.g., an audio request arrives, or someone considers implementing depth).
8. **Conflicts:** none

---

### RULE services-04: One designated external-contract source of truth, with a declared in-code mirror

1. **Rule as written:** "`docs/http-contract.md` — external HTTP contract source of truth"; "`vision_service/contracts.py` ... this is the in-code contract mirror for `docs/http-contract.md`" — vision-service_guide.md § Repo Map; "Preserve the JSON contract in `docs/http-contract.md`." § Recommended Agent Workflow.
2. **Source class:** primary
3. **Invariant protected:** Exactly one authoritative statement of the external contract exists, and the code artifact that enforces it explicitly declares its mirror relationship to that document.
4. **Failure prevented:** Contract drift between doc and Pydantic models with no designated winner; downstream callers breaking on undocumented interface changes; agents editing one side of the pair without knowing the other exists.
5. **Historical origin:** unknown
6. **Mechanism vs principle:** mechanism: a named source-of-truth doc plus an explicitly labeled in-code mirror (Pydantic request/response contracts); principle: pair prose contracts with a machine-checkable mirror and declare the pairing in both directions so neither can be changed in ignorance of the other; portability: high; alternatives: OpenAPI generated from code, schema-first codegen, contract tests in CI; non-applicability: interfaces with no external consumers.
7. **Activation model:** trigger-activated — trigger: any change to the external API surface (endpoint names, field names, error semantics).
8. **Conflicts:** Apparent tension with services-01 ("trust `/metrics` more than prose docs") is resolved by scope: `/metrics` answers "what is running right now"; `http-contract.md` answers "what the interface promises." Different questions, different authorities. No live conflict.

---

### RULE services-05: Maintain explicit do-not-break freeze lists for compatibility-critical surfaces

1. **Rule as written:** "Do not casually change: endpoint names, request field names, response field names, shared text/image embedding-space behavior, explicit `503`/`409` failure semantics, the intentional `410`" — vision-service_guide.md § Compatibility Notes. Independently: "Do not break these invariants" (parsed-JSON preference, no frozen-dataclass mutation, machine-parseable per-image success) — BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § TL;DR.
2. **Source class:** primary
3. **Invariant protected:** Compatibility-critical surfaces and hard-won correctness properties are enumerated in the exact document a future modifying agent will read first.
4. **Failure prevented:** A well-meaning refactor breaking drop-in compatibility for downstream callers, or reintroducing an already-fixed regression (raw stdout re-contaminating UI results, silent fallbacks masking backend failure). Note the vision list includes "Do not add silent fallback behavior" — silent fallback is frozen out precisely because it would corrupt the observable evidence trail that services-01 and services-07 depend on.
5. **Historical origin:** Runbook list is directly traceable to the February 2026 incident (each frozen invariant corresponds to a documented fix in § 5). [documented] Vision guide list: unknown.
6. **Mechanism vs principle:** mechanism: enumerated freeze lists embedded in the operational guide for the surface; principle: an invariant only survives if it is written down where the modifier will look — implicit invariants get refactored away; portability: high; alternatives: contract tests, lint rules, CODEOWNERS-gated review, characterization tests; non-applicability: pre-consumer prototypes where breaking changes are free.
7. **Activation model:** risk-scale-dependent — condition: downstream consumers require drop-in compatibility, or prior incidents proved the invariant is easy to break accidentally.
8. **Conflicts:** none

---

### RULE services-06: Bracket changes with executable verification

1. **Rule as written:** "Use `validation/smoke.py` before changing anything." — vision-service_guide.md § Recommended Agent Workflow; "Quick go/no-go checklist after changes" (5 checkboxes) — BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § TL;DR; "If touching multiprocessing logic, re-run single-worker and multi-worker smoke checks." § 8.
2. **Source class:** primary
3. **Invariant protected:** Every change lands with an observed pre-change baseline and an observed post-change pass of named, runnable checks; higher-risk touchpoints carry named extra checks.
4. **Failure prevented:** Attributing pre-existing breakage to your own change (no baseline); shipping regressions a documented checklist would have caught; multiprocessing deadlock patterns recurring untested (the runbook records an inline-execution path added specifically for deterministic single-worker testing).
5. **Historical origin:** Runbook checklist and smoke-matrix follow the February 2026 incident — companion commit `5208d1d "Add batch debug runbook and smoke matrix harness"` couples the doc to the harness. [documented] Vision guide workflow: unknown.
6. **Mechanism vs principle:** mechanism: repo-shipped smoke script before change, per-subsystem focused validators during work, checkbox go/no-go after, trigger-scoped matrices (worker-count) for hazardous code; principle: verification commands are part of the documentation, are runnable as written, and are ordered around the change (baseline → change → checklist); portability: high; alternatives: CI gates, pre-commit hooks, make targets; non-applicability: doc-only changes with no runtime surface to exercise.
7. **Activation model:** trigger-activated — trigger: modifying a covered subsystem (with named sub-triggers such as touching multiprocessing logic).
8. **Conflicts:** none

---

### RULE services-07: A "completed" status is not success evidence — inspect terminal artifacts and event streams

1. **Rule as written:** "A `completed` batch job is not enough. Always verify: `batch_summary.json`, `consolidated_responses/response_*.txt`, `...response_*.json`, queue status events in `runs/queue.db`" — BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § Fast triage; reiterated "Do not validate only queue job status." § 8.
2. **Source class:** primary
3. **Invariant protected:** Success claims rest on the terminal artifacts that consumers actually read, plus the event stream, not on a summary flag computed upstream of them.
4. **Failure prevented:** Declaring a run healthy while consolidated outputs contain malformed snippets — the exact February 2026 failure mode, where jobs reported `completed` while the UI surfaced provider noise. Status flags summarize; artifacts prove.
5. **Historical origin:** documented — the runbook's incident summary and timeline (§ 2–3) record precisely this divergence between status and artifact reality as the motivating incident.
6. **Mechanism vs principle:** mechanism: an enumerated artifact checklist plus runnable verification snippets (§ 9: JSON-parse every `response_*.txt`; query `events` for timeout/fallback messages); principle: verify at the fidelity of the consumer — the deeper the artifact in the pipeline, the more authoritative it is about what the consumer experienced; portability: high; alternatives: automated post-run validators, artifact schema checks wired into the pipeline itself; non-applicability: systems where the status flag is already computed from full artifact validation.
7. **Activation model:** trigger-activated — trigger: assessing whether a batch/queue run actually succeeded.
8. **Conflicts:** none

---

### RULE services-08: Publish a healthy-baseline vs regression-signature contrast

1. **Rule as written:** "Healthy current behavior: ... Red flag regression: ..." — BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § Fast triage; "Treat candidate failures separately from final per-image failure." § 8; "A healthy but realistic Gemini batch run may include: some candidate timeouts and fallback notes..." § 10 Current Baseline Expectation.
2. **Source class:** primary
3. **Invariant protected:** Agents can classify observed noise as expected degradation versus true regression without re-deriving the system's failure taxonomy from scratch.
4. **Failure prevented:** False alarms on expected candidate timeouts, CLIPSeg token-limit degradation, or low-confidence camera-geometry omission — and the inverse: dismissing genuine regressions (non-JSON snippets, spurious `ERROR:` files) as ambient noise. The layered taxonomy (candidate-level vs final per-image) prevents category errors in triage.
5. **Historical origin:** documented — distilled from the February 2026 debugging: "Fixing parser/output plumbing removed malformed final output symptoms, but did not remove all candidate-level timeout events" (§ 2). Git history additionally shows the baseline was maintained when model policy changed (`5f1f494 Replace deprecated Gemini 3 Pro preview routing` touched this doc).
6. **Mechanism vs principle:** mechanism: paired healthy/red-flag lists, a "Non-obvious but expected" section, and a closing baseline-expectation section; principle: an operational doc should encode the interpretation function for observations, not just expected outputs — expected noise is documented as loudly as failure signatures; portability: high for any noisy/nondeterministic pipeline; alternatives: alerting thresholds, triage decision trees, SLO error budgets; non-applicability: deterministic systems where any warning is by definition a failure. Maintenance cost: the baseline must be re-verified whenever model/runtime policy changes — here, demonstrably done.
7. **Activation model:** trigger-activated — trigger: observing warnings, timeouts, or errors in run logs and needing to classify them.
8. **Conflicts:** none

---

### RULE services-09: Preserve diagnostic artifact metadata keys — they are a debugging contract

1. **Rule as written:** "Preserve model-attempt artifact keys in Gemini provider. Downstream debugging depends on them." — BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § 8 (keys enumerated in § TL;DR and § 5.1: `gemini_model_attempts`, `gemini_effective_model`, `gemini_fallback`, `gemini_model_selection`).
2. **Source class:** primary
3. **Invariant protected:** The debugging-metadata schema written into run artifacts remains stable for downstream tools and future triage agents.
4. **Failure prevented:** Renaming or dropping keys silently blinds later debugging — fallback and model-selection decisions become unreconstructable from artifacts, defeating the runbook's own triage procedures.
5. **Historical origin:** documented — the keys were added during the February 2026 provider hardening (§ 5.1) explicitly so that fallback decisions would be visible in artifacts.
6. **Mechanism vs principle:** mechanism: a named key list plus an explicit downstream-dependency statement in the operational-rules section; principle: diagnostic metadata is a contract, not incidental output — observability fields deserve the same change discipline as API fields; portability: high; alternatives: versioned artifact schemas, schema regression tests; non-applicability: metadata with no downstream consumer.
7. **Activation model:** trigger-activated — trigger: modifying the provider or artifact-writing code paths named by the runbook.
8. **Conflicts:** none

---

### RULE services-10: Keep run artifacts machine-portable

1. **Rule as written:** "Keep portability assumptions intact: repo-relative paths in artifacts, no hardcoded machine-specific runtime paths." — BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § 8.
2. **Source class:** primary
3. **Invariant protected:** Run artifacts remain interpretable when the repo moves, or when inspected from an archive or a different machine.
4. **Failure prevented:** Archived runs full of dead absolute paths; the canonical lookup tool (which explicitly supports `--db <path>` for "a copied or archived queue database" — SKILL.md § Notes) failing to resolve artifact references.
5. **Historical origin:** unknown. The lookup skill's archived-DB support independently corroborates that cross-machine/archival inspection is a real, anticipated use.
6. **Mechanism vs principle:** mechanism: repo-relative paths in result JSON and batch summaries; principle: artifacts outlive the machine that produced them — record locations relative to a stable root, never to a host; portability: high; alternatives: manifests with base-path indirection, content-addressed storage; non-applicability: ephemeral single-machine scratch output that is never archived.
7. **Activation model:** risk-scale-dependent — condition: artifacts are consumed across machines, from archives, or after repo relocation.
8. **Conflicts:** Apparent (scoped) conflict: the cluster's guides themselves hardcode machine-specific absolute paths (`/home/kentskooking/projects/vllm`, `~/.codex/skills/...`) while requiring artifacts to avoid them. Different objects — this-machine operator guides vs durable artifacts — so the rule is consistent as scoped, but the asymmetry is deliberate and worth preserving in any generalization.

---

### RULE services-11: Guides declare their own scope and activation triggers

1. **Rule as written:** "Use this before changing any of these paths: `web/server/image2image-json/run.ts` ..." (5 paths) — BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § 1; "Use this directory when a task needs browser-level PromptHelper screenshots" plus paired "Use Playwright here when... / Avoid Playwright here when..." lists — agents/playwright/README.md § Scope; SKILL.md front-matter `description:` ends with an explicit trigger clause ("Use when the user gives a queue job UUID ... and asks what happened in that run").
2. **Source class:** primary
3. **Invariant protected:** Routing to the right document happens from the document's own declared trigger — including negative scope (when NOT to use it) — rather than from an agent guessing relevance.
4. **Failure prevented:** Modifying the five incident-sensitive batch code paths without the incident context; using Playwright captures as proof of semantic output quality (explicitly excluded: "not a recommendation to use Playwright as the normal PromptHelper verification path"); invoking the lookup skill outside its intent.
5. **Historical origin:** unknown; the SKILL front-matter trigger follows the skill platform's convention. [inferred]
6. **Mechanism vs principle:** mechanism: use-when/avoid-when lists, path-scoped read-before-touch declarations, front-matter descriptions with example trigger inputs (a sample UUID); principle: every operational document carries its own selection function — scope in AND scope out — so a routing layer can stay thin; portability: high; alternatives: central path→doc mapping (CODEOWNERS-style), doc index with trigger column; non-applicability: projects small enough that one document covers everything.
7. **Activation model:** always-active — constitutional convention of the documentation system; it is what makes trigger-activated rules findable at their trigger.
8. **Conflicts:** none

---

### RULE services-12: Prescribe reading order; triage first; prior run artifacts are first-class reading material

1. **Rule as written:** "Start with: 1. PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md 2. Existing run artifacts under `output/playwright/` when available" — agents/playwright/README.md; "TL;DR For Agents / Fast triage (read this first)" — BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md; "the fastest path is: 1. Read `config.yaml`, `vision_service/server.py`, and `vision_service/contracts.py`..." — vision-service_guide.md § Recommended Agent Workflow.
2. **Source class:** primary
3. **Invariant protected:** Agents enter a domain through the cheapest, freshest evidence path — triage summary first, then prior verified artifacts, then deep prose/code.
4. **Failure prevented:** Re-deriving known-good patterns that a prior run already proved; reading long stale detail before the current baseline; burning context on history when only triage is needed.
5. **Historical origin:** unknown
6. **Mechanism vs principle:** mechanism: numbered start-with lists, TL;DR-first document ordering, explicit pointers to `output/playwright/` run directories (verified: three dated run dirs exist); principle: documents order attention deliberately, and prior run artifacts count as documentation — often the freshest kind; portability: high; alternatives: doc index pages, onboarding checklists; non-applicability: trivially small documentation sets.
7. **Activation model:** always-active — entry-point convention consulted at every engagement with the domain.
8. **Conflicts:** none

---

### RULE services-13: Reproduce empirically hard-won recipes verbatim; record and deprecate the generic tool that failed

1. **Rule as written:** "Always copy the full launch-args block, even for quick probes." — PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md § Known Failure Modes; "The generic cached Playwright CLI was unreliable for this app in WSL ... Direct local Playwright scripts worked." — agents/playwright/README.md § Current Known-Good Approach.
2. **Source class:** primary
3. **Invariant protected:** Capture attempts use the exact configuration proven against silent failure modes; the discredited generic path stays discredited in writing.
4. **Failure prevented:** Omitting a compositor flag "does not fail loudly: `page.goto` works but `page.waitForSelector` and `page.evaluate` hang indefinitely in WSL" — agents burn sessions on undiagnosable hangs; or they drift back to the generic CLI wrapper whose failures were already paid for once.
5. **Historical origin:** documented — derived from the 2026-06-04 Figma baseline capture; the guide states its own provenance and the README records what was tried and failed.
6. **Mechanism vs principle:** mechanism: a copy-paste-blessed launch block, explicit per-hazard rationale, and written deprecation of the generic wrapper for this app; principle: when failure is silent, fidelity to the proven recipe beats economical re-derivation — and negative results (what failed) are recorded so they are not re-tested; portability: the specific flag block is low (WSL/Chromium-specific); the meta-rule (record known-good verbatim + record what failed) is high; alternatives: a wrapper script encoding the flags so verbatim-copying is structural, environment pinning; non-applicability: environments with loud, fast failures where experimentation is cheap.
7. **Activation model:** trigger-activated — trigger: any browser-capture attempt in this environment, explicitly including "quick probes."
8. **Conflicts:** none

---

### RULE services-14: Maintain accumulative known-failure-mode inventories in operational guides

1. **Rule as written:** [paraphrase] Both operational docs keep a dedicated hazard inventory: "Known Failure Modes" (8 entries: compositor-arg silent hangs, `.next` build/dev-server mutual corruption, CLI wrapper hangs, crashpad env-prefix failures, etc.) — PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md; "Known Constraints and Failure Modes" — BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § 7.
2. **Source class:** primary
3. **Invariant protected:** Debugging costs already paid are preserved as recognizable symptom→cause→workaround signatures in the document closest to where the failure recurs.
4. **Failure prevented:** Re-diagnosis of environmental hazards from scratch (WSL compositor hangs, dev-server corruption via shared `.next`, CLIPSeg token-limit 400s); misclassifying a known constraint as a new bug.
5. **Historical origin:** corroborated — entries in both docs trace to described incidents (the 2026-06-04 capture; the February 2026 batch debugging). The capture guide's file mtime (2026-07-07) postdates the README (2026-06-04), suggesting the inventory has grown since creation. [growth claim: inferred]
6. **Mechanism vs principle:** mechanism: bullet inventories pairing hazard, observable symptom, and workaround, embedded in the guide for that operation; principle: failure knowledge accretes where the failure recurs — an append-mostly hazard ledger inside the operational doc, distinct from the interpretation baseline (services-08); portability: high; alternatives: issue-tracker labels, postmortem indexes, FAQ sections; non-applicability: throwaway projects whose failures will never recur.
7. **Activation model:** trigger-activated — trigger: (write side) a new failure mode is diagnosed; (read side) an operation misbehaves in this domain.
8. **Conflicts:** none

**Git flag:** PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md was modified 2026-07-07, a month after its README (2026-06-04): which failure-mode entries (e.g., the `.next` build/dev-server corruption, the crashpad env-prefix failure) were added after the original capture, and in response to what events? (Answers whether the inventory is actively accreting or was one-shot.)

---

### RULE services-15: Standard artifact contract for capture runs — predictable location, per-shot summaries, structured logs

1. **Rule as written:** "Write all generated scripts, logs, summaries, and screenshots under `output/playwright/<task-name-or-date>/`" — PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md § Preflight; "Write a small summary JSON next to each screenshot" § Useful DOM Summary; "Write a short Markdown log plus JSONL event log for nontrivial capture runs. Include: date ... known mocked routes, failures, hangs, and workaround flags, non-recommended artifacts" § Logging.
2. **Source class:** primary
3. **Invariant protected:** Every capture run leaves a self-describing, dated, human- and machine-readable record in a predictable place, including its own caveats (mocked routes, non-recommended shots).
4. **Failure prevented:** Orphan screenshots with unverifiable provenance; artifacts trusted later without knowing what was mocked, which shots failed, or which are non-recommended; future agents unable to find prior runs (which services-12 designates as reading material).
5. **Historical origin:** corroborated as live practice — the prescribed naming matches the existing dated dirs (`figma-baseline-2026-06-04`, `master-feed-virtualization-2026-06-09`, verified present).
6. **Mechanism vs principle:** mechanism: standard directory naming, per-screenshot DOM-summary JSON, `CAPTURE_LOG.md` + `capture-log.jsonl` with a required field list including negative information (failures, workarounds, non-recommended artifacts); principle: outputs are only evidence when accompanied by structured provenance — and the provenance must include what is wrong with the outputs, not just what is right; portability: high; alternatives: run-manifest generators, experiment trackers; non-applicability: trivial one-off local checks (the guide itself scopes the log requirement to "nontrivial capture runs").
7. **Activation model:** trigger-activated — trigger: producing capture artifacts.
8. **Conflicts:** none

---

### RULE services-16: Simulate minimally, for a restricted purpose, and disclose every simulation in the run record

1. **Rule as written:** "For visual reference only, it is acceptable to mock `/api/queue/list` ... Keep real media/feed-summary APIs unmocked when possible. Document this clearly in the capture log." — PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md § Virtual Feed Caveat.
2. **Source class:** primary
3. **Invariant protected:** Any artifact produced under simulation is labeled such that it can never be mistaken for a record of real system behavior; simulation stays scoped to the narrowest layer that unblocks the observation.
4. **Failure prevented:** Mocked screenshots silently entering the evidence pool as real; scope creep from a visual-reference mock into behavioral validation (which the playwright README separately excludes from Playwright's remit).
5. **Historical origin:** inferred — likely from the master-feed-virtualization work (dated artifact dir `master-feed-virtualization-2026-06-09` exists) where the virtualized feed made real captures show blank gaps.
6. **Mechanism vs principle:** mechanism: purpose-restricted permission ("visual reference only") + minimal-mocking constraint + mandatory disclosure in the capture log; notably the sanctioned mock still uses real data (it fetches the genuine queue window and only normalizes indices); principle: a fidelity budget — fake the least you can, prefer real data reshaped over invented data, and label everything faked at the point of record; portability: high; alternatives: synthetic-data watermarks, dedicated staging environments; non-applicability: pure fixture-based test suites where all data is understood to be synthetic.
7. **Activation model:** trigger-activated — trigger: real system state cannot produce the needed observation (e.g., virtualization hides the target window).
8. **Conflicts:** none

---

### RULE services-17: Do not perturb the shared live environment; clean up on exit

1. **Rule as written:** "Do not start or stop the user's dev server unless explicitly asked."; "If missing ... ask before installing."; "Never run `npm run build` while a dev server shares the same `web/.next` directory (or vice versa)."; "Do not leave browser sessions running at turn end." — PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md §§ Preflight, Known Failure Modes, Cleanup.
2. **Source class:** primary
3. **Invariant protected:** The operator's running services and shared filesystem state survive agent activity; capture is observation, not intervention; resources are released at turn end.
4. **Failure prevented:** Corrupting the running dev server (documented: "blanket 404s" / `PageNotFoundError` from `.next` contention); orphaned browser processes accumulating across turns; surprise dependency installs altering the environment without consent.
5. **Historical origin:** The `.next` corruption entry is documented as an observed failure mode; the consent rules (don't restart the dev server, ask before installing) read as conduct rules of unknown specific origin. [documented for `.next`; unknown for the rest]
6. **Mechanism vs principle:** mechanism: preflight confirmations, ask-before-install, serial (non-parallel) captures, `finally`-block browser close, wrapper `kill-all` recovery; principle: in a shared long-lived environment, default to a read-only posture — mutations of shared state require explicit consent, and every acquired resource is released before yielding; portability: high; alternatives: containerized capture environments, dedicated ports/profiles per agent; non-applicability: disposable or fully isolated environments.
7. **Activation model:** risk-scale-dependent — condition: a shared, long-lived dev environment where user-owned live processes coexist with agent activity.
8. **Conflicts:** none

---

### RULE services-18: Use the canonical deterministic inspection tool, not ad-hoc queries

1. **Rule as written:** "Use the bundled script for deterministic queue job inspection instead of ad-hoc SQL." — agents/prompthelper-job-lookup/SKILL.md (opening line).
2. **Source class:** primary
3. **Invariant protected:** Job inspection is reproducible, schema-tolerant, and consistent across agents — every triage narrative is built from the same summary fields.
4. **Failure prevented:** Divergent ad-hoc SQL misreading the schema (the doc notes `workflow_id` lives inside `request_json`, a trap for naive queries); missed batch parent/child relationships; non-reproducible triage conclusions that later agents cannot re-derive.
5. **Historical origin:** unknown
6. **Mechanism vs principle:** mechanism: a bundled `lookup_job.py` (verified present at `~/.codex/skills/prompthelper-job-lookup/scripts/`) with UUID/run-dir/artifact-path resolution, `--json` mode, event filtering, and archived-DB override; the runbook (§ 9.1) routes to the same tool — cross-document convergence on one blessed procedure; principle: invest in one canonical introspection tool per datastore and route all documentation at it, rather than letting each agent improvise queries; portability: high; alternatives: an admin API endpoint, make targets, a read-only reporting view; non-applicability: one-off schemas nobody will ever re-inspect.
7. **Activation model:** trigger-activated — trigger: needing to explain what happened in a queue job or run.
8. **Conflicts:** none

**Git flag:** The skill lives outside the repo (`~/.codex/skills/`) while in-repo docs (SKILL.md copy, runbook § 9.1) depend on it: is the in-repo `agents/prompthelper-job-lookup/SKILL.md` kept in sync with the installed skill, and which copy is authoritative when they diverge?

---

### RULE services-19: External adjunct guidance is subordinate and consulted only after the native path is mapped

1. **Rule as written:** "`fullstack-dev` should be consulted only after the PromptHelper-owned path has been mapped."; "Do not let generic full-stack guidance override PromptHelper bridge policy, auth-mode rules, queue-lane behavior, cost normalization, path portability, or maintained dataflow docs." — agents/external-skills/README.md § PromptHelper precedence.
2. **Source class:** primary
3. **Invariant protected:** Project-specific policy always outranks generic best-practice guidance; the named native authorities (`$prompthelper-oracle` for architecture/pitfalls, `$prompthelper-feature-integration` for feature wiring — both verified installed in `~/.codex/skills/`) retain final say in their declared domains.
4. **Failure prevented:** Generic full-stack advice silently overriding hard-won local policy (auth modes, cost normalization, artifact-path portability); an external checklist substituting for actually mapping the native integration path first.
5. **Historical origin:** unknown
6. **Mechanism vs principle:** mechanism: a named precedence list assigning each native authority its domain, an ordering constraint (native mapping first, adjunct second), and an explicit enumeration of policies the adjunct may never override; principle: adjuncts are checklists, never authorities — authority is declared per-domain in writing, not inferred from an external source's general usefulness; portability: high; alternatives: doc front-matter authority tiers, an authority matrix in the routing layer; non-applicability: greenfield projects with no native policy yet accumulated.
7. **Activation model:** trigger-activated — trigger: consulting external or generic guidance for a task crossing frontend/backend boundaries.
8. **Conflicts:** none

---

### RULE services-20: Verify adjunct availability at use time; ship a degradation path with every optional reference

1. **Rule as written:** "This repository note does not install or expose the external skill. Use `$fullstack-dev` only when it is surfaced in the active skill list. If the skill is not available, use this file as the local adjunct checklist and continue with PromptHelper-native docs and code verification." — agents/external-skills/README.md § Discovery note.
2. **Source class:** primary
3. **Invariant protected:** Documentation referencing optional external tooling never implies its availability; behavior is fully defined for both the present and absent cases.
4. **Failure prevented:** Agents attempting (or hallucinating) invocation of an uninstalled skill; a hard dependency forming on a third-party artifact the repo does not control. Verified today: `fullstack-dev` is indeed absent from `~/.codex/skills/`, so the doc's non-installation disclaimer matches reality — the degradation path is the live path.
5. **Historical origin:** unknown
6. **Mechanism vs principle:** mechanism: explicit non-installation disclaimer + runtime availability check ("surfaced in the active skill list") + a built-in fallback (the README itself doubles as the checklist it summarizes); principle: reference-without-dependency — every mention of optional external capability carries an availability check and its own degradation path; portability: high; alternatives: capability probes, feature flags, optional-dependency manifests; non-applicability: vendored or pinned dependencies guaranteed present by the build.
7. **Activation model:** trigger-activated — trigger: intending to invoke the referenced external skill.
8. **Conflicts:** none

---

## Cluster observations

### Structural patterns

- **A recurring document spine.** Independently authored docs in this cluster converge on the same skeleton: dated current-state block → subordination pointer to live introspection → how-to with runnable commands → known-failure/constraint inventory → do-not-break list → verification commands. The batch runbook is the fullest instance (triage → policy → expected-noise → invariants → checklist → history → verification); the vllm and vision guides are partial instances. This convergence across authorship moments is itself evidence the pattern is cultural, not incidental.
- **Docs subordinate themselves, twice, explicitly.** Both service guides contain a sentence demoting their own prose below a live endpoint (`/model`, `/metrics`). The evidence hierarchy observable in this cluster, descending: live introspection endpoints > terminal artifacts + event streams > canonical inspection tooling output > dated prose guides > checked-in config defaults > generic external guidance.
- **Self-declared activation triggers.** The runbook names the five code paths whose modification should trigger reading it; the playwright README carries paired use-when/avoid-when lists; the SKILL front-matter embeds a sample trigger input (a literal UUID). Routing intelligence is pushed into the leaf documents themselves.
- **Negative knowledge is first-class.** What failed (generic Playwright CLI), what is intentionally absent (depth 410, audio→Whisper), what noise is expected (candidate timeouts), and what artifacts are non-recommended all get explicit ink. This cluster documents absences and failures as carefully as capabilities.

### Freshness practices observed

- "as of 2026-06-13" state block (vllm); dated title "(February 2026)" plus internal dated timeline (runbook); dated empirical provenance "found during the Figma baseline capture on 2026-06-04" (playwright pair); dated artifact directory names in `output/playwright/`.
- Maintenance is demonstrable, not just claimed: git shows the runbook updated when Gemini model routing changed (`5f1f494`), and the capture guide's mtime (2026-07-07) postdates its companion README by a month.
- Hedged staleness markers with verify-in-code pointers: the vllm guide writes "The Image2ImageJsonPrompt web policy **may still** reject provider `vllm` for multi-image **until** the `web/server/image2image-json/run.ts` guard is updated" — a known-possibly-stale claim carrying its own verification pointer. Single instance in this cluster, so recorded as an observation rather than a rule.

### Anomalies

- **Deliberate prose/live redundancy.** The vllm guide maintains a very detailed prose snapshot of exactly the state it tells you not to trust prose for. This is not sloppiness — the snapshot sets expectations ("treat ... as the expected default") while live introspection wins conflicts. Any generalization should preserve both halves; extracting only "don't trust prose" would misrepresent the mechanism.
- **Scoped portability asymmetry.** Artifacts must use repo-relative paths (services-10) while the guides themselves freely hardcode `/home/kentskooking/...` and `~/.codex/...`. The rule distinguishes durable artifacts from this-machine operator docs; a generalizer should not flatten this into a blanket no-absolute-paths rule.
- **Out-of-repo tooling referenced by in-repo docs.** The job-lookup skill and the native authority skills live in `~/.codex/skills/`, outside the specimen repo, with an in-repo SKILL.md copy. Availability verified today, but the dual-home arrangement is a synchronization hazard (git-flagged on services-18).
- **The vision guide documents a different repository.** `vision-service_guide.md` sits in prompthelper-local but describes the vision-service repo's files, validators, and contract doc. It is a consumer-side mirror of another project's operational truth — its own subordination clause ("trust `/metrics` more than prose docs") is what keeps this arrangement safe.

### Candidate do-not-generalize items

- **The Chromium launch-flag block and 10–15s wait timings** (capture guide): WSL-and-app-specific mechanism. Generalize only the meta-rule (services-13: record known-good verbatim, record what failed) — the flags themselves are non-portable.
- **The Gemini model policy, 90s timeouts, and fallback chain** (runbook § TL;DR): domain content, volatile (already revised once per git history). The portable part is that policy changes must update the runbook's baseline (services-08), not the policy values.
- **The token-budget formula and 24k/32k profile arithmetic** (vllm guide): domain content; only the clamp-to-live-contract behavior (folded into services-01) generalizes.
- **The mock-`/api/queue/list` permission** (services-16): tightly scoped to visual-reference capture of a virtualized feed. Must not generalize into "mocking APIs during verification is acceptable" — the surrounding docs explicitly exclude Playwright from behavioral verification.
- **The Figma shot list and PromptHelper selectors** (capture guide): pure domain content.
- **Secondary-source note:** none of this cluster's rules rely on the untracked 2026-07-12 synthesis files (AGENTS.md, UPKEEP_ATLAS.md, AGENT_DOCUMENTATION_UPKEEP_REPORT.md); every rule above is grounded in primary operational documents, so nothing here is recent-synthesis-only.
