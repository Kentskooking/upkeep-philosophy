# Extraction: Root owner documents and the 2026-07-12 retirement event

- **Cluster key:** root
- **Title:** Root owner documents (README.md, ARCHITECTURE.md, project_structure.md, AGENT_CONSULT.md) and the 2026-07-12 retirement of AGENT_HANDOFF.md / GEMINI.md
- **Extraction date:** 2026-07-12
- **Files covered (all read in full):**
  - /home/kentskooking/projects/prompthelper-local/README.md
  - /home/kentskooking/projects/prompthelper-local/ARCHITECTURE.md
  - /home/kentskooking/projects/prompthelper-local/project_structure.md
  - /home/kentskooking/projects/prompthelper-local/AGENT_CONSULT.md
  - /home/kentskooking/projects/prompthelper-local/AGENT_HANDOFF.md (live 5-line stub)
  - /home/kentskooking/projects/prompthelper-local/GEMINI.md (live 5-line stub)
  - /home/kentskooking/projects/prompthelper-local/archive/AGENT_HANDOFF_archive_2026-07-12.md (254 lines)
  - /home/kentskooking/projects/prompthelper-local/archive/GEMINI_archive_2026-07-12.md (275 lines)
- **Key provenance facts established by read-only git inspection:**
  - Initial commit `ab903be` is dated 2026-01-14; the project is ~6 months old at extraction.
  - The 2026-07-12 retirement event is **uncommitted working-tree state**: `AGENT_HANDOFF.md` and `GEMINI.md` show as modified (255→5 and 276→6 lines respectively, per `git diff --stat`: 6 insertions, 525 deletions across both); both `archive/*_archive_2026-07-12.md` files and `AGENTS.md`, `UPKEEP_ATLAS.md`, `AGENT_DOCUMENTATION_UPKEEP_REPORT.md` are untracked. [documented]
  - Both archive files are **byte-identical to the last committed versions** (commit `5f1f494`, 2026-05-30) except for the title line, which gained "(Archived 2026-07-12)". Verified by diff against `git show 5f1f494:<file>`. [documented]
  - `AGENT_HANDOFF.md` was committed 4 times total (initial commit, then 2026-05-30 last); `GEMINI.md` was committed continuously across the project's life (30+ commits, initial commit through 2026-05-30). [documented]
  - No `CLAUDE.md` exists in the repo (verified). `.claude/settings.local.json` exists but is local state.

---

### RULE root-01: Route to the narrowest owner document; never duplicate its content

1. **Rule as written:** [paraphrase] README repeatedly defers instead of duplicating: "See `PORTABILITY.md` for export/import commands"; "Contract, workflow list, and security notes: `services/api-gateway/README.md`"; "For headless CLI worker configuration and exact flags... see `cli_providers_info.md`" — /home/kentskooking/projects/prompthelper-local/README.md § Portability Model, § API Gateway, § CLI Provider Reference; same pattern in ARCHITECTURE.md § 3 ("See [UNIVERSAL_PRICING.md] for the current pricing playbook") and project_structure.md § Overview / § Key Directories.
2. **Source class:** both — the routing pattern pervades the primary owner docs; AGENTS.md (secondary, 2026-07-12) states it explicitly: "Read the narrowest current document that owns the affected surface."
3. **Invariant protected:** every topic has exactly one owning document; overview docs stay small and cannot drift out of sync with the owner because they hold pointers, not copies.
4. **Failure prevented:** two documents describing the same procedure diverge after a change; an agent follows the stale copy and executes an outdated procedure (e.g., wrong snapshot commands, wrong CLI flags).
5. **Historical origin:** unknown as an explicit decision; the pattern is visible in committed README/ARCHITECTURE text well before the 2026-07-12 synthesis layer existed. [inferred]
6. **Mechanism vs principle:** mechanism: inline "See X.md" deference lines at the point where detail would otherwise appear; principle: single-owner topic routing — summaries link, owners hold detail; portability: high — works in any doc system with links; alternatives: generated includes/transclusion, doc index with ownership table, CODEOWNERS-style doc registry; non-applicability: single-document projects, or docs whose audience cannot follow links (printed runbooks).
7. **Activation model:** always-active — trigger/condition: n/a; constitutional whenever more than one document exists.
8. **Conflicts:** none.

### RULE root-02: Name a single source of truth for every duplicable fact; label the copies derived

1. **Rule as written:** "`config/model-pricing.json` is the runtime source of truth for estimated pricing" — ARCHITECTURE.md § 11 Cost Estimation; "`/model` as the source of truth" (vLLM active model) — ARCHITECTURE.md § 6; "queue job `request_json` is the source of truth for submitted settings; per-run `request.json` is the concrete provider execution request" — project_structure.md § Queue, Events, and Artifacts (also ARCHITECTURE.md § 7 Queue note); "`web/lib/run-cost.ts` is not a rate source" — ARCHITECTURE.md § 11.
2. **Source class:** primary
3. **Invariant protected:** when the same fact exists in multiple artifacts (two request JSONs, two pricing helpers in two languages, a probed model vs. a constant), agents know which one is authoritative and which is derived.
4. **Failure prevented:** an agent "fixes" a discrepancy by editing the derived copy toward the stale one, or adds new pricing/model logic in a non-authoritative location, forking the fact permanently.
5. **Historical origin:** the pricing-catalog authority statements arrived with the pricing catalog cutover (commits `6a44c71` "Document shared pricing normalization architecture" 2026-04-21 and `b16122c` "Finalize pricing catalog cutover cleanup" 2026-04-22). [corroborated — commit messages + doc text]
6. **Mechanism vs principle:** mechanism: explicit "source of truth" / "is not a rate source" sentences in owner docs, plus a designated authority doc (UNIVERSAL_PRICING.md) that also says "where new pricing logic should land"; principle: for each fact that necessarily exists in multiple places, designate one canonical source, mark the rest derived, and route future logic to the canonical home; portability: high; alternatives: schema-generated docs, single shared config consumed by all languages, runtime assertions comparing derived to canonical; non-applicability: facts that exist in exactly one place.
7. **Activation model:** trigger-activated — trigger/condition: the same fact begins to exist in two or more artifacts (duplication across languages, layers, or lifecycle stages).
8. **Conflicts:** none.

### RULE root-03: Keep code and personal runtime state separated, and back the boundary with an executable guard

1. **Rule as written:** "PromptHelper keeps code and personal runtime state separate: Git repository contains source code, prompts, scripts, docs, and placeholders only" — ARCHITECTURE.md § 15 Portability Model **(Required)**; "Quick guard check (code-only tracking): `./scripts/verify_portability_layout.sh`" — README.md § Portability Model; restated in project_structure.md § Portability Model (Code vs State).
2. **Source class:** primary
3. **Invariant protected:** the repository stays clonable as pure code; personal media/runs/credentials never enter git history; the boundary is mechanically checkable rather than trusted prose. (Verified: `scripts/verify_portability_layout.sh` exists and is executable.)
4. **Failure prevented:** an agent or human commits run artifacts, uploads, or auth state; the repo becomes unshareable and history must be scrubbed; alternatively the documented boundary silently rots because nothing checks it.
5. **Historical origin:** boundary tightened in commit `08eed30` "Tighten portability snapshot contract" (2026-04-18); the guard script file dates to 2026-04-18. [corroborated — commit message + script mtime]
6. **Mechanism vs principle:** mechanism: .gitignore rules + snapshot export/import scripts + a verification script advertised in the front-door doc; principle: declared repository-content invariants should have a one-command executable check; portability: high — any repo can pair an invariant with a guard script or CI check; alternatives: pre-commit hooks, CI lint of tracked paths, git attributes; non-applicability: repos where all state is intentionally tracked.
7. **Activation model:** always-active — trigger/condition: constitutional; the guard run itself is invoked before snapshot/clone operations or when the boundary is in doubt.
8. **Conflicts:** none.

### RULE root-04: New members of a high-maintenance category require explicit request plus documentation

1. **Rule as written:** "Do not add new specialized API-backed workflow paths unless explicitly requested and documented." — README.md § Project Policy: Execution Path.
2. **Source class:** primary
3. **Invariant protected:** the set of specialized (non-generic) execution paths stays enumerable and documented; the generic runner remains the default; every exception to the default architecture is deliberate and has a paper trail.
4. **Failure prevented:** agents proliferate one-off specialized paths that bypass the maintained generic pipeline, creating undocumented forks that later agents cannot distinguish from intended architecture.
5. **Historical origin:** unknown (present in committed README; the enumerated specialized list grew with the JsonBlend/VirtualCinematographer families). [unknown]
6. **Mechanism vs principle:** mechanism: a normative "Do not add... unless explicitly requested and documented" sentence in the front-door doc, adjacent to the enumerated list of sanctioned exceptions; principle: growth of an expensive category is change-controlled — additions need a human request and simultaneous documentation, and the doc enumerates the current sanctioned set; portability: high; alternatives: ADR requirement for new exceptions, lint rule on registry additions, PR template checkbox; non-applicability: categories that are cheap to maintain or intentionally open-ended.
7. **Activation model:** trigger-activated — trigger/condition: someone proposes adding a new specialized execution path (or, generally, a new member of the guarded category).
8. **Conflicts:** none.

### RULE root-05: When a mechanism is retired, mark it legacy in the live docs instead of deleting all mention

1. **Rule as written:** "Legacy env vars such as `PROMPTHELPER_LLM_BRIDGE_POLICY_ROUTING_ENABLED` and `PROMPTHELPER_<PROVIDER>_SDK_ENABLED` are no longer active routing gates. Some diagnostics and scripts still report them for historical context." — README.md § LLM Bridge Runtime; "Legacy note: ... no longer runtime bridge-routing controls; they remain only in legacy test/diagnostic compatibility paths" — ARCHITECTURE.md § 10; same in project_structure.md § Runtime Configuration (Bridge).
2. **Source class:** primary
3. **Invariant protected:** agents encountering residual references to a retired control (in scripts, diagnostics, env files) can determine it is inert without experimentation; retired controls are not resurrected as if live.
4. **Failure prevented:** an agent sees `PROMPTHELPER_..._SDK_ENABLED` in a diagnostic script, assumes it gates routing, and either sets it expecting effect or "re-implements" the gate; or conversely deletes references that legacy compatibility paths still need.
5. **Historical origin:** the env-gate removals happened around commits `a9e565c` "Remove JsonBlend runner env gate and simplify smoke routing" (2026-03-06) and `3bdf6e5` "docs: update bridge architecture and runtime config notes" (2026-03-09); legacy notes appear in all three root docs afterward. [corroborated — commit messages + tri-doc legacy notes]
6. **Mechanism vs principle:** mechanism: "Legacy note" paragraphs in each doc that mentions the old controls, stating they are informational only; principle: retirement of a mechanism is an explicit documented state, not an absence — while references survive anywhere, live docs must say "this is dead and why it still appears"; portability: high; alternatives: deprecation registries, code comments at each residual site, runtime warnings when legacy knobs are set; non-applicability: when retirement removes every reference atomically (nothing residual to explain).
7. **Activation model:** trigger-activated — trigger/condition: a control/flag/route is decommissioned while references to it remain in code, scripts, or diagnostics.
8. **Conflicts:** none. Note: the same principle was applied retroactively inside the archived GEMINI.md session log — the Phase 6.3.3 entry was later amended in place with "This queue-wide SSE surface was later retired in Phase 12," showing legacy-marking applied even to historical log entries.

### RULE root-06: Record intentional deviations from convention, with rationale, where maintainers will look

1. **Rule as written:** "Lint Exception Note: `web/components/InputForm.tsx` intentionally suppresses one `react-hooks/exhaustive-deps` warning for the workflow reset effect to prevent unwanted resets from `workflow` object identity churn." — README.md § Known Limitations.
2. **Source class:** primary
3. **Invariant protected:** deliberate rule-breaking is distinguishable from accidental rule-breaking; the deviation survives well-meaning cleanup passes.
4. **Failure prevented:** a future agent "fixes" the suppressed lint warning, reintroducing the unwanted-reset bug the suppression exists to prevent.
5. **Historical origin:** unknown (present in committed README; presumably added when the suppression was introduced). [unknown]
6. **Mechanism vs principle:** mechanism: a named "Exception Note" in the front-door doc identifying file, rule suppressed, and reason; principle: every intentional deviation that looks like a defect must carry a discoverable rationale, or it will be reverted; portability: high; alternatives: inline code comment with issue link, lint-disable comment with reason string, ADR; non-applicability: deviations that are self-evidently intentional or enforced by tooling.
7. **Activation model:** trigger-activated — trigger/condition: committing a deliberate deviation that a linter, reviewer, or cleanup agent would classify as a mistake.
8. **Conflicts:** none.

### RULE root-07: Declare which of several parallel surfaces is the maintained default

1. **Rule as written:** "### Web UI (Maintained Default)" and "The TUI is still available... The maintained payload/dataflow docs now focus on the web queue path and `prompthelper run --request ...`." — README.md § Usage; corroborated by "General workflows still use Python runner/provider execution" design notes in ARCHITECTURE.md § 3.
2. **Source class:** primary
3. **Invariant protected:** freshness expectations are scoped: agents and users know which surface's documentation is guaranteed current and which surfaces may lag without that lag being a defect.
4. **Failure prevented:** effort wasted keeping docs for a de-prioritized surface (TUI) synchronized, or an agent treating stale TUI docs as evidence of a bug in the maintained web path.
5. **Historical origin:** unknown; the web UI became primary during Phase 6 (Next.js build-out, per archived GEMINI.md phase log), and the "Maintained Default" label appears in committed README. [inferred]
6. **Mechanism vs principle:** mechanism: a "(Maintained Default)" heading label plus an explicit sentence narrowing what "the maintained docs" cover; principle: when parallel surfaces share one codebase, documentation declares the maintenance tier of each surface so freshness guarantees are differential, not uniform; portability: high; alternatives: support-tier tables, per-doc freshness stamps, deprecation schedules; non-applicability: single-surface projects or where all surfaces get equal investment.
7. **Activation model:** risk-scale-dependent — trigger/condition: multiple parallel entry surfaces exist with unequal maintenance investment (team topology/priority condition).
8. **Conflicts:** none.

### RULE root-08: Record external-dependency pins together with the rollback command

1. **Rule as written:** "Current project pin for stable headless Gemini CLI workflows: `@google/gemini-cli@0.27.4`. If your local Gemini CLI auto-updated, roll back with: `npm install -g @google/gemini-cli@0.27.4`" — README.md § Installation (Gemini CLI note).
2. **Source class:** primary
3. **Invariant protected:** the known-good version of an auto-updating external tool, and the one-command recovery path, are visible at the front door; environment breakage is reversible without re-diagnosis.
4. **Failure prevented:** an upstream CLI auto-update silently changes behavior (timeouts, flags); each affected user/agent re-diagnoses the same regression from scratch instead of rolling back.
5. **Historical origin:** documented — archived GEMINI.md session log: "Documented `@google/gemini-cli@0.27.4` as the pinned stable Gemini CLI version... and added rollback guidance in project docs"; commit `bbf757d` "Pin Gemini CLI version and archive mixed model plan" (2026-03-09). The adjacent AGENT_CONSULT.md Gemini-timeout consult analyzes the CLI-version instability that motivated the pin. [documented]
6. **Mechanism vs principle:** mechanism: a versioned pin note + copy-pasteable rollback command in README Installation; principle: pins of externally-updated dependencies are documented facts with recovery procedures, not tribal knowledge; portability: high; alternatives: lockfiles/version managers where the ecosystem supports them, setup scripts that enforce the version, CI checks of tool versions; non-applicability: dependencies fully controlled by a lockfile the tool actually respects (global CLIs here are not).
7. **Activation model:** trigger-activated — trigger/condition: an external auto-updating dependency breaks workflows, prompting a pin.
8. **Conflicts:** none.

### RULE root-09: Contract identifiers must remain stable

1. **Rule as written:** "`id` is the workflow contract key (`workflow_id`) and must remain stable. Existing repo workflows use PascalCase IDs (not kebab-case)." — ARCHITECTURE.md § 4 Prompt Library + Metadata.
2. **Source class:** primary
3. **Invariant protected:** identifiers that cross surface boundaries (prompt files ↔ queue records ↔ run folders ↔ allowlists ↔ historical artifacts) never change meaning; historical run data remains joinable to current definitions.
4. **Failure prevented:** an agent "normalizes" PascalCase IDs to kebab-case or renames a workflow id, breaking queue history, bridge allowlists, and every artifact folder keyed by the old id.
5. **Historical origin:** unknown; the note's phrasing ("not kebab-case") suggests it was written to preempt a specific normalization temptation. [inferred]
6. **Mechanism vs principle:** mechanism: a "must remain stable" sentence plus an explicit note defending the existing (unconventional) naming style; principle: cross-boundary identifiers are frozen contracts; docs should explicitly defend legacy-looking conventions that are actually load-bearing; portability: high; alternatives: id-to-alias indirection tables, migration tooling, schema tests asserting id stability; non-applicability: identifiers scoped to a single artifact with no history.
7. **Activation model:** always-active — trigger/condition: n/a; constitutional once any id is consumed across a boundary.
8. **Conflicts:** none.

### RULE root-10: Inventories are runtime-derived; docs point at the scanning mechanism, not at hand-maintained lists

1. **Rule as written:** "Prompt discovery is runtime-scanned from frontmatter, not hardcoded." — ARCHITECTURE.md § 4; "Start here for workflow inventory: `web/app/api/workflows/route.ts` and `prompthelper/core/prompts.py`." — project_structure.md § Quick Pointers. Contrast the retired rule: "Run `find prompts/ -name \"*.md\"`... Update `GEMINI.md` with the complete list under `## Prompt Inventory`" — archive/AGENT_HANDOFF_archive_2026-07-12.md § Existing Prompt Inventory.
2. **Source class:** primary
3. **Invariant protected:** the authoritative inventory of workflows is whatever the scanner finds now; no document-resident list can silently diverge from the filesystem.
4. **Failure prevented:** an agent trusts a stale hand-maintained inventory (the archived GEMINI.md list froze at 14 prompts) and reasons about a workflow set that no longer matches reality, or wastes effort maintaining the list.
5. **Historical origin:** the hand-maintained inventory rule dates to the initial commit era (archived AGENT_HANDOFF/GEMINI, 2026-01-14); it was de facto abandoned as the inventory froze while prompts kept being added, and formally died with the 2026-07-12 archival. The runtime-scan pointers exist in committed ARCHITECTURE/project_structure. This is the cluster's clearest rule-death-by-replacement: a maintained list superseded by a pointer to the scanning code. [corroborated — archived rule text + frozen list + live pointer text]
6. **Mechanism vs principle:** mechanism: docs name the two code entry points that enumerate workflows at runtime; principle: for any set that code can enumerate, documentation should reference the enumerator, never a copy of its output — hand-maintained inventories are guaranteed to rot; portability: high; alternatives: doc generation from the scanner's output with regeneration dates, CI that diffs the doc list against the scan; non-applicability: sets not derivable from code/filesystem (e.g., external accounts), which genuinely need maintained registers.
7. **Activation model:** always-active — trigger/condition: n/a; standing preference once an enumeration mechanism exists.
8. **Conflicts:** the archived AGENT_HANDOFF.md instruction (update the GEMINI.md inventory) directly conflicts with the live pointer approach; resolved by the 2026-07-12 retirement — the live docs are fresher and authoritative.

**Git flag:** When did `## Prompt Inventory` in GEMINI.md last change relative to additions under `prompts/`? Quantify how long the hand-maintained inventory stayed stale before retirement — this measures the natural lifespan of a maintained-list rule in this repo.

### RULE root-11: Realign owner docs to code in dedicated sync passes when drift accumulates

1. **Rule as written:** [paraphrase] Not stated in any live root doc; practiced in git history: recurring dedicated documentation-realignment commits touching README/ARCHITECTURE/project_structure — e.g., `612f51a` "updated architecture and project-structure to reflect recent changes" (2026-02-15), `b013574` "Updated project onboarding documentation to reflect current codebase" (2026-03-06), `d8fe695` "docs: align oracle and architecture with current state" (2026-04-22), `2d704b6` "Align vLLM guidance with Gemma 4 service" (2026-06-12).
2. **Source class:** primary (git history)
3. **Invariant protected:** owner docs converge back to code truth on a recurring cadence even though individual feature commits do not always update them.
4. **Failure prevented:** unbounded drift between the architecture narrative and the codebase, of the kind that killed AGENT_HANDOFF.md (whose "sole provider is Gemini" claim survived months of multi-provider bridge work).
5. **Historical origin:** corroborated — at least five distinct alignment-only or alignment-labeled commits between 2026-02 and 2026-06, roughly following feature bursts. [corroborated]
6. **Mechanism vs principle:** mechanism: batch "align docs with current state" commits after feature waves; principle: doc freshness is maintained by periodic reconciliation passes, an explicit metabolism distinct from (and compensating for) per-change updates; portability: high; alternatives: doc updates required per PR, scheduled doc-review cadence, freshness stamps with expiry; non-applicability: projects enforcing per-commit doc updates strictly (no drift accumulates to reconcile).
7. **Activation model:** trigger-activated — trigger/condition: perceived accumulated drift after a feature burst ("docs feel stale"), or an external change invalidating guidance (model deprecation, service swap).
8. **Conflicts:** none.

### RULE root-12: Retire a document with a redirect stub plus a dated verbatim archive, stating the reason

1. **Rule as written:** "The former stateless-agent handoff was archived on 2026-07-12 because its phase and logging instructions are superseded. Start with [AGENTS.md](./AGENTS.md). The historical document is preserved at [archive/AGENT_HANDOFF_archive_2026-07-12.md]" — AGENT_HANDOFF.md (entire live file); parallel text in GEMINI.md ("...because it no longer represents the current documentation authority model").
2. **Source class:** both — the stubs and archives are primary artifacts; UPKEEP_ATLAS.md § (line 268) and AGENTS.md § (line 71) (secondary, same-day synthesis) restate the model: "Root tombstones remain temporarily because existing orientation material still refers to those filenames."
3. **Invariant protected:** four properties simultaneously: (a) no inbound reference dead-ends — the old path still resolves and forwards (project_structure.md § Quick Pointers, oracle ATLAS.md, and todos/ reports all still reference the retired filenames); (b) the retirement is dated; (c) the reason is stated so future readers know *why* authority moved; (d) history is preserved verbatim — both archives verified byte-identical to the last committed content except the title line.
4. **Failure prevented:** deleting the files would break every inbound pointer and destroy the historical record; leaving them live would let agents keep obeying superseded instructions (e.g., appending session-log entries — AGENTS.md explicitly forbids: "should not receive new session-log entries").
5. **Historical origin:** documented — event dated 2026-07-12 in stub text and archive filenames; observed as uncommitted working-tree state on the same date. Executed alongside creation of AGENTS.md/UPKEEP_ATLAS.md (same-day untracked files). [documented]
6. **Mechanism vs principle:** mechanism: 5-line stub (deprecated title, dated reason sentence, "Start with" redirect, archive link) + `archive/<name>_archive_<date>.md` verbatim copy; principle: document retirement is a structured transaction — forward, date, explain, preserve — and the stub lives until inbound references are deliberately rerouted; portability: high — any doc system supports tombstone + archive; alternatives: HTTP-style redirects in doc platforms, git tags as archives, moved-file notices; non-applicability: docs with zero inbound references (can be deleted outright) or where git history is deemed a sufficient archive by team convention.
7. **Activation model:** trigger-activated — trigger/condition: a document's instructions are superseded or it no longer represents the current authority model, while inbound references still exist.
8. **Conflicts:** none inherent; UPKEEP_ATLAS explicitly frames the stubs as temporary, defining the stub's own future retirement condition (all references rerouted).

### RULE root-13: Consolidate parallel per-tool agent entry files into one tool-agnostic entry point

1. **Rule as written:** "Start with [AGENTS.md](./AGENTS.md)." — both stubs, AGENT_HANDOFF.md and GEMINI.md; AGENTS.md (line 71): "The former root `GEMINI.md` project log and `AGENT_HANDOFF.md` phase handoff are deprecated tombstones... They are not current authority."
2. **Source class:** both — primary: the two stubs converging on one target, plus absence of any CLAUDE.md (verified); secondary: AGENTS.md self-describes as "the lightweight entry point for agents working anywhere in this repository."
3. **Invariant protected:** exactly one place tells an arriving agent (of any tooling) where authority lives; per-tool entry files cannot drift apart or accumulate divergent state.
4. **Failure prevented:** two entry files (GEMINI.md carrying project state + session log; AGENT_HANDOFF.md carrying an operating protocol) each rotting on its own schedule — by retirement, AGENT_HANDOFF still asserted "sole provider is Gemini CLI" (LOCKED) while the codebase had shipped a three-provider SDK bridge; a Gemini-tooled agent and a generic agent would have bootstrapped from contradictory instructions.
5. **Historical origin:** documented — retirement dated 2026-07-12; GEMINI.md was the Gemini-CLI auto-loaded context file doubling as project-state doc since initial commit (2026-01-14); the consolidation target AGENTS.md follows the cross-tool convention. That the dual role (tool context file + state doc) accelerated GEMINI.md's bloat is [inferred]; the event itself is [documented].
6. **Mechanism vs principle:** mechanism: retire GEMINI.md/AGENT_HANDOFF.md to stubs redirecting to a new AGENTS.md that routes by topic and states an authority/reading order; principle: agent onboarding is a single choke point, not a per-tool file family — entry files should route to owners rather than hold state; portability: high — directly transferable to CLAUDE.md/GEMINI.md/.cursorrules sprawl in any repo; alternatives: symlinking per-tool files to the canonical one, tool config pointing at the shared file; non-applicability: repos where tools genuinely need tool-specific instructions with no shared core (rare), or single-tool teams.
7. **Activation model:** phase-dependent — trigger/condition: maturity transition from phase-driven build-out (where the tool's context file doubled as the project plan) to maintenance mode with a formalized documentation authority model; the stub reasons name exactly this ("phase and logging instructions are superseded"; "no longer represents the current documentation authority model").
8. **Conflicts:** residual inbound pointers not yet rerouted: project_structure.md § Quick Pointers still says "High-level docs/state: `GEMINI.md`, `ARCHITECTURE.md`, `README.md`" even after the same-day 2026-07-12 edit pass to that file, and oracle ATLAS.md § Primary Source Docs still lists `GEMINI.md` and `AGENT_HANDOFF.md`. Both sides are same-day fresh; the stub redirect absorbs the conflict by design, and UPKEEP_ATLAS documents it as known-temporary.

**Git flag:** Was the decision to adopt AGENTS.md discussed or staged anywhere before 2026-07-12 (branches, todos/, docs/philosophy — note the same-day `.gitignore` change removing `/docs/philosophy/` from ignore), or was consolidation conceived and executed in a single session?

### RULE root-14: [RETIRED 2026-07-12] Stateless-agent bootstrap protocol: read state, read spec, do one step, write back, report

1. **Rule as written:** "1. Read state first: open `GEMINI.md`... 2. Read the spec: open `ARCHITECTURE.md`... 3. Scope work: If in a Phase, do ONE step only... 4. Log your work: update `GEMINI.md` (session log). 5. Report briefly." — archive/AGENT_HANDOFF_archive_2026-07-12.md § Operating Protocol (MUST FOLLOW).
2. **Source class:** primary (archived owner document + git history: present from initial commit 2026-01-14)
3. **Invariant protected:** a memoryless agent always resumes from current recorded state, executes a bounded increment, and leaves the state record updated — sessions compose into linear progress.
4. **Failure prevented:** a stateless agent redoing completed phases, doing multiple steps and outrunning verification, or finishing work without writing back — leaving the next session blind.
5. **Historical origin:** documented — in AGENT_HANDOFF.md from initial commit (2026-01-14, `ab903be`); designed for "stateless contractor" CLI agents with "no memory between sessions." Retired 2026-07-12 ("phase and logging instructions are superseded"). [documented]
6. **Mechanism vs principle:** mechanism: a MUST-FOLLOW numbered protocol naming one state file (priority: unchecked phase = mandatory task), one spec file, a one-step scope cap, and a mandatory log write; principle: stateless executors need an explicit read-state → act-small → write-state loop with named files for each role; portability: high for the loop shape, low for the specific files; alternatives: issue trackers as the state store, checkpoint files, orchestrator-managed task queues (the repo itself later built `orchestrate_headless_agent_loop.py` with persisted `orchestrator_state.json` — the same loop, mechanized); non-applicability: agents with durable memory, or mature codebases where "current state" is the code itself rather than a plan document — precisely the condition that retired this rule.
7. **Activation model:** phase-dependent — trigger/condition: build-out phase driven by a phase checklist; superseded when all phases completed and authority moved to owner docs + routing (AGENTS.md reading order replaced it).
8. **Conflicts:** superseded-by-successor: AGENTS.md's authority/reading order (read narrowest owner; verify in code; archives are historical-only) replaces steps 1–2; nothing replaces the one-step scope cap or mandatory write-back (they died with the protocol rather than being merged).

### RULE root-15: [RETIRED 2026-07-12] Append-only session log as inter-session memory, one short entry per completed step

1. **Rule as written:** "# SESSION LOG — Append one entry per completed step. Keep entries short." — archive/GEMINI_archive_2026-07-12.md § SESSION LOG; header: "PromptHelper — Project State (single source of truth)".
2. **Source class:** primary (archived document + git history: GEMINI.md updated in 30+ commits across the project's life)
3. **Invariant protected:** the most recent entry always reflects the latest completed work, giving stateless sessions a resume point.
4. **Failure prevented:** loss of inter-session continuity — without the log, each stateless session would re-derive project status from scratch.
5. **Historical origin:** documented — from initial commit era; visibly decayed before retirement: entries grew from disciplined one-liners into multi-paragraph essays (the embedded "JsonBlend Optimization Highlights (Ordered by Impact)" is a ~25-line analysis, violating "keep entries short"), reference runbooks (WSL2 Mobile Access) accreted into the same file, and the doc needed an all-caps header patch redirecting readers past its dead phase checklist. Retired 2026-07-12; AGENTS.md: tombstones "should not receive new session-log entries." [documented]
6. **Mechanism vs principle:** mechanism: an append-only `## Session Log Entries` list in the tool-loaded context file; principle: cheap append-only memory works early but is write-optimized and read-hostile — it accumulates unboundedly, mixes state with history and reference material, and its "single source of truth" claim decays as owner docs mature; logs must eventually be replaced by structured current-state docs plus archives; portability: medium — the pattern recurs everywhere (CHANGELOG-as-memory), but its decay curve is the real lesson; alternatives: dated per-session decision files (the repo's oracle uses `RECENT_SESSION_DECISIONS_<date>.md` — the same need, sharded and dated), git commit messages as the log, work-tracker comments; non-applicability: short-lived projects that end before the log outgrows its readers.
7. **Activation model:** phase-dependent — trigger/condition: build-out phase with stateless sessions and immature owner docs; retired when owner docs became the durable state representation.
8. **Conflicts:** the doc's own subtitle "single source of truth" conflicted, by retirement time, with README/ARCHITECTURE freshness (GEMINI.md last committed 2026-05-30 while README/project_structure were updated through 2026-07-09) — resolved by retirement in favor of the owner docs.

### RULE root-16: [RETIRED 2026-07-12] Mark settled decisions as LOCKED so agents do not re-litigate them

1. **Rule as written:** "LOCKED DECISION: sole provider is Gemini CLI headless mode, using `gemini-3.1-pro-preview`" and "Required Architecture (LOCKED)" and "LOCKED DECISION: YAML frontmatter embedded in each `.md` file. No sidecar files." — archive/AGENT_HANDOFF_archive_2026-07-12.md § Provider Execution Strategy / § Required Architecture / § Metadata for prompts; mirrored by "## Locked decisions" list in archive/GEMINI_archive_2026-07-12.md.
2. **Source class:** primary (archived documents)
3. **Invariant protected:** settled design choices stay settled across memoryless sessions; agents spend effort on the current step, not on re-opening architecture.
4. **Failure prevented:** each stateless session re-debating provider choice, metadata format, or layer structure — churn that would make phase-driven progress impossible.
5. **Historical origin:** documented — present from initial commit (2026-01-14). Fate is split: some locks held and became live ARCHITECTURE content (YAML frontmatter no-sidecars is still canonical, ARCHITECTURE.md § 4; frozen/hashable models; safe subprocess), while others were reversed by code without the lock text ever being updated — "sole provider Gemini CLI" was contradicted by the multi-provider bridge (built from ~2026-03 onward) and `gemini-3.1-pro-preview` was deprecated and replaced in commit `5f1f494` "Replace deprecated Gemini 3 Pro preview routing" (2026-05-30, the file's own last commit) — yet the LOCKED text survived until the 2026-07-12 archival. [documented]
6. **Mechanism vs principle:** mechanism: all-caps LOCKED markers on decision statements in the handoff/spec docs; principle: decision-locking is epoch-scoped — locks stop churn within a phase, but they carry no expiry or unlock procedure, so reversed locks become the most authoritative-looking stale content in the repo; a lock needs either an owner who lifts it or an expiry tied to the phase that created it; portability: medium — locking works anywhere, but the observed failure (no unlock protocol) is the transferable warning; alternatives: ADRs with status fields (accepted/superseded), decision records with supersession links; non-applicability: exploratory phases where decisions are meant to stay fluid.
7. **Activation model:** phase-dependent — trigger/condition: build-out phase with stateless contractors executing a fixed plan; the lock's authority ended with the phase, though the text outlived it.
8. **Conflicts:** direct, long-lived conflict: LOCKED "sole provider is Gemini CLI" (AGENT_HANDOFF, last committed 2026-05-30, originating 2026-01-14) vs. README/ARCHITECTURE multi-provider bridge documentation (continuously updated, fresher, matching code). The stale side carried the stronger rhetorical authority marker (LOCKED, MUST FOLLOW); freshness and code won. Resolved by retirement.

**Git flag:** Identify the first commit where bridge/multi-provider work contradicted the LOCKED sole-provider decision, and confirm no intervening commit ever amended or lifted the lock text in AGENT_HANDOFF.md — this measures how long a "LOCKED" marker outlived its truth and whether any unlock ritual existed.

### RULE root-17: Patch a decaying document in place to reroute readers before full retirement

1. **Rule as written:** "THE PHASES LISTED BELOW HAVE BEEN COMPLETED SUCCESSFULLY AND ARE INCLUDED BELOW SIMPLY AS AN ARCHIVE. PLEASE CONTINUE TO THE SESSION LOG ENTRIES AND REMIND YOURSELF OF THE MOST RECENT ENTRY." — archive/GEMINI_archive_2026-07-12.md, header (line 4).
2. **Source class:** primary (archived document)
3. **Invariant protected:** readers of a document whose dominant content has gone historical are steered to the still-live portion without the document being restructured.
4. **Failure prevented:** an agent obeying the archived AGENT_HANDOFF protocol ("if a numbered Phase is incomplete, that is your mandatory task") would otherwise scan the phase checklist as a task queue; the patch redirects it to the session log instead.
5. **Historical origin:** documented that the patch existed in the committed file (it is in the verbatim archive of the 2026-05-30 committed state); exact date of the patch's addition not established here. [documented existence; timing unknown]
6. **Mechanism vs principle:** mechanism: an all-caps banner inserted at the top of the live doc declaring part of it archival and redirecting within-document; principle: document decay is staged — first an in-place reroute banner (cheap, preserves the file), later a full stub+archive retirement (root-12); the banner is the early symptom that a retirement is due; portability: high as a diagnostic ("banner patches predict retirement"), medium as a practice; alternatives: immediately splitting historical content out, collapsible/archived sections; non-applicability: docs small enough to just rewrite.
7. **Activation model:** phase-dependent — trigger/condition: a document's primary structure (phase checklist) completes/goes historical while the document must remain in daily use.
8. **Conflicts:** the banner contradicted the archived AGENT_HANDOFF.md § Operating Protocol step 1 (which still directed agents to treat unchecked phases as mandatory tasks — note "Potential Future Plans" retained unchecked boxes); the banner was the fresher instruction and took precedence until both were retired together.

### RULE root-18: Persist external consultations as repo files so stateless agents inherit the findings

1. **Rule as written:** [paraphrase] AGENT_CONSULT.md holds two captured consults verbatim: an embedding-model inquiry addressed to an external model, and a "Gemini Consult" on Pro-model timeout behavior with ranked hypotheses and mitigations — /home/kentskooking/projects/prompthelper-local/AGENT_CONSULT.md (whole file; no header, no dates, no maintenance instructions).
2. **Source class:** primary
3. **Invariant protected:** expensive external diagnostic reasoning (hypotheses, confidence levels, mitigations) survives the session that obtained it and is discoverable by later agents.
4. **Failure prevented:** re-purchasing the same external analysis after every session boundary; losing the rationale behind mitigations that were subsequently implemented (timeout increases, candidate-count reduction, partial-success handling — several of which correlate with the CLI pin of root-08).
5. **Historical origin:** file first committed 2026-01-19 (`c7069e9` "lots of work on json blend function"), last touched 2026-05-30. [documented]
6. **Mechanism vs principle:** mechanism: a root-level scratch file accumulating consult Q&A verbatim; principle: capture externally-sourced analysis in-repo at the moment of receipt; portability: high for the principle; alternatives: dated consult files (the repo's own oracle dir does this better with `RECENT_SESSION_DECISIONS_<date>.md`), issue-tracker comments, ADR appendices; non-applicability: teams with shared durable memory or where consults are trivially reproducible.
7. **Activation model:** possibly-unnecessary — why suspected: the file is undated and headerless so its claims cannot be freshness-checked; its embedding-model advice was invalidated by events the session log itself records (text-embedding-004 shut down 2026-01-14, forcing a reversal); nothing operational routes to it — its only inbound reference is oracle ATLAS.md § Primary Source Docs, a listing that (post-retirement) also still names GEMINI.md and AGENT_HANDOFF.md, suggesting the list, not the file, is what keeps it "alive"; and it escaped the 2026-07-12 retirement sweep untouched, most plausibly by oversight rather than decision.
8. **Conflicts:** oracle ATLAS.md lists AGENT_CONSULT.md among "Primary Source Docs... this atlas compresses or routes to" (fresh, maintained doc) while the file itself is stale, undated consult residue — the atlas listing overstates the file's authority.

**Git flag:** Did any commit consume AGENT_CONSULT.md's answers (embedding-model choice around `796f4c9`/`c7069e9`; Gemini timeout mitigations feeding the `bbf757d` CLI pin), and was the file deliberately spared or simply missed by the 2026-07-12 retirement sweep?

---

## Cluster observations

### Structural patterns observed

- **Three-tier root anatomy.** README (front door: install/run/operate + embedded policies), ARCHITECTURE (spec: layers, contracts, non-goals, "(Required)" sections), project_structure (map: directories, paths, quick pointers). The same facts recur across all three at decreasing altitude, but authority statements (source-of-truth, legacy notes) are synchronized across all three — the tri-doc "Legacy note" repetition (root-05) looks deliberate: mark the deprecation everywhere the old fact was stated.
- **No freshness stamps on root docs.** Unlike the oracle/atlas layer (dated `RECENT_SESSION_DECISIONS_*` files, dated archives), README/ARCHITECTURE/project_structure carry no last-verified dates. Freshness is maintained behaviorally, via dedicated realignment commits (root-11) — this is a metabolism choice: reconcile-on-drift rather than stamp-and-expire.
- **Temporal language embedded in prose.** The root docs are saturated with "now / still / no longer / current / later retired in Phase 12" phrasing (e.g., "`config/model-pricing.json` now backs...", "The TUI is still available", "Global `/api/queue/events` was removed in Phase 12"). This reads as sedimentary: each realignment pass narrates the delta rather than rewriting to timeless present tense. It makes drift self-documenting but accumulates as noise; a future framework should treat "now/still" density as a measurable drift indicator.
- **Retroactive log annotation.** The archived GEMINI.md session-log entry for Phase 6.3.3 was amended in place ("This queue-wide SSE surface was later retired in Phase 12...") — even append-only history got truth-maintenance edits when it became misleading.
- **Explicit non-goals.** ARCHITECTURE § 2 lists non-goals ("No user auth layer", "No automatic repository editing by the model"). Not recorded as a rule (product scoping), but the pattern — declaring absences as intentional so agents don't "fix" them — is the same principle as root-06 at architectural scale.

### The 2026-07-12 retirement event (primary evidence of rule death/merge)

- **The event is uncommitted.** All of it — stubs, archives, AGENTS.md, UPKEEP_ATLAS.md, AGENT_DOCUMENTATION_UPKEEP_REPORT.md, plus small truth-fixes to project_structure.md (api-gateway data-loss hazard wording) and a `.gitignore` change un-ignoring `/docs/philosophy/` — exists only in the working tree as of extraction. Later phases should not assume a commit records it; the working tree itself is the primary artifact.
- **Verbatim preservation verified.** Both archives are byte-identical to the last committed (2026-05-30, `5f1f494`) content except the title line's "(Archived 2026-07-12)" suffix. Retirement destroyed nothing.
- **What was retired, by content type:** (a) a stateless-agent operating protocol (read-state/one-step/log/report); (b) a phase checklist that had been complete for months; (c) LOCKED decision lists, some already falsified by code; (d) an append-only session log grown into essays; (e) hand-maintained inventory instructions and a frozen prompt inventory; (f) an environment runbook (WSL2 mobile access) that had accreted into the state doc; (g) MVP-era data contracts and provider strategy superseded by ARCHITECTURE.md.
- **Metabolism principles the event embodies:** consolidation of parallel per-tool entry files into one tool-agnostic entry point (root-13); retirement as a structured transaction — forward, date, explain, preserve (root-12); staged decay — in-place banner patch preceded full retirement by months (root-17); tolerated residual pointers absorbed by redirect stubs, with the stubs' own removal condition pre-declared in UPKEEP_ATLAS ("after all active references have been deliberately rerouted"); and death of write-back rules (session log, inventory updates) without one-to-one replacement — their jobs were absorbed by owner docs, dated oracle decision files, and runtime scanning.
- **Authority-marker inversion.** The most emphatically marked content in the repo (MUST FOLLOW, LOCKED, "single source of truth") was the stalest by retirement time, while quietly maintained owner docs held actual authority. Rhetorical intensity of a rule correlated *negatively* with freshness here. Strong candidate insight for the framework: authority must come from designation + freshness, not typography.

### Anomalies

- **AGENT_CONSULT.md escaped the sweep** (root-18): undated, partially falsified content still listed as a "Primary Source Doc" by the oracle atlas.
- **project_structure.md § Quick Pointers still routes to `GEMINI.md`** ("High-level docs/state") despite that file being edited the same day as the retirement — either deliberate reliance on the redirect stub or an incomplete reroute; UPKEEP_ATLAS's "temporarily" framing suggests the latter is known and accepted.
- **The retired GEMINI.md still contained unchecked boxes** ("Potential Future Plans: user auth, PostgreSQL, Docker") that under the retired protocol's Priority-1 rule could read as mandatory tasks; only the banner patch (root-17) defused them.
- **`.gitignore` diff removes `/docs/philosophy/`** from ignore in the same working-tree change set — suggests a philosophy/docs effort was being promoted from ignored-local to tracked at event time; relevant to dating the intent behind the event.

### Candidate do-not-generalize items

- **The Gemini CLI version pin value and rollback command** (root-08's mechanism): the pin `@google/gemini-cli@0.27.4` and npm rollback are environment-specific; only the pin+rollback-documentation principle generalizes.
- **The exact 5-line stub format and `archive/<name>_archive_<date>.md` naming**: local convention; the four-property transaction (forward/date/explain/preserve) is what generalizes.
- **GEMINI.md's dual role** (tool-auto-loaded context file + project state doc) is an artifact of Gemini CLI conventions; the generalizable lesson is that tool-loaded files attract state accretion because they are always in context — but the specific filename politics should not be generalized.
- **WSL2 mobile-access runbook, JsonBlend optimization essay, prompt inventory list** (archived content): domain residue demonstrating *what kinds of content accrete* in a log doc; the content itself is non-portable.
- **"Do ONE step only" scope cap** (root-14): tuned to 2026-era stateless CLI contractors executing a phase plan; the general principle (bounded increments with mandatory write-back for memoryless executors) applies only to that agent topology, and the repo itself outgrew it.
