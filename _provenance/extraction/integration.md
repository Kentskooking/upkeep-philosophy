# Extraction: Cross-layer integration checklist and phase-gate orchestration

- **Cluster key:** integration
- **Title:** Cross-layer integration checklist and phase-gate orchestration
- **Extraction date:** 2026-07-12
- **Files covered (all read in full):**
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/agents/openai.yaml
  - /home/kentskooking/projects/prompthelper-local/agents/phase-gate-orchestrator/SKILL.md
  - /home/kentskooking/projects/prompthelper-local/agents/phase-gate-orchestrator/agents/openai.yaml
  - /home/kentskooking/projects/prompthelper-local/agents/phase-gate-orchestrator/references/kickoff-template.md
  - /home/kentskooking/projects/prompthelper-local/agents/phase-gate-orchestrator/references/follow-up-template.md
  - /home/kentskooking/projects/prompthelper-local/agents/phase-gate-orchestrator/references/review-verdict-template.md
  - /home/kentskooking/projects/prompthelper-local/agents/phase-gate-orchestrator/references/headless-plan-template.json
- **Git context (read-only, documented):**
  - Feature-integration skill: `0c3edd9` 2026-03-16 "Add PromptHelper feature integration skill"; `f6ce05e` 2026-03-16 "Tighten feature skill doc closeout reporting"; `636aa2a` 2026-06-11 "Add fullstack adjunct skill guidance".
  - Phase-gate skill: `934dc3a` 2026-05-03 "Add phase gate orchestrator skill"; `7514557` 2026-05-23 "Document PhaseGate headless workflow"; `5beda57` 2026-05-24 "Document PhaseGate executor model policy"; `0b73b99` 2026-05-25 "Document PhaseGate manual artifact workflow"; `c6a4c00` 2026-05-29 "Use gpt-5.5 for PhaseGate defaults".
  - Secondary synthesis files (AGENTS.md, UPKEEP_ATLAS.md, AGENT_DOCUMENTATION_UPKEEP_REPORT.md) confirmed untracked (`git status` shows `??`), i.e. recent synthesis dated 2026-07-12.
- **Existence verifications (read-only):** `docs/dataflow-map.mermaid`, `docs/dataflow-index.json`, `docs/dataflow-README.md` all exist (mtimes 2026-07-09); `scripts/phase_gate_headless.py` and `scripts/relay_headless_codex.py` exist; `agents/external-skills/README.md` exists; `agents/prompthelper-oracle/` exists; `tests/test_phase_gate_headless.py` and `tests/test_relay_headless_codex.py` exist; `todos/` directory exists. Every mechanism named by the rules below is real, not aspirational.

---

### RULE integration-01: Verify behavior in the narrowest owning files
1. **Rule as written:** "Assume broad repo context, but verify the current implementation in the narrowest files that own the touched behavior." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § (preamble, before "Discovery Note").
2. **Source class:** both (secondary restatement: AGENTS.md line 8 "Read the narrowest current document that owns the affected surface" — recent synthesis, 2026-07-12, not independent corroboration).
3. **Invariant protected:** An agent's working model of a touched surface reflects the code as it exists now, not remembered or summarized state.
4. **Failure prevented:** Edits built on stale mental models — integrating against renamed, moved, or behaviorally changed interfaces because broad context was trusted without spot-verification.
5. **Historical origin:** Skill created 2026-03-16 (`0c3edd9`); whether this sentence was in the initial commit not individually verified. [inferred]
6. **Mechanism vs principle:** mechanism: a preamble instruction in a protocol skill naming "narrowest files that own the touched behavior"; principle: prior context is a hypothesis; the narrowest owner is ground truth and must be re-read before editing; portability: high — applies to any codebase with ownership structure; alternatives: pre-edit read checklists, IDE jump-to-definition discipline, CI checks that fail on doc/code drift; non-applicability: greenfield code with no existing owner to verify against.
7. **Activation model:** always-active.
8. **Conflicts:** none.

### RULE integration-02: Skill discoverability must be made explicit, never assumed
1. **Rule as written:** "Do not assume that a fresh agent session will auto-discover repo-local skills from `agents/`. … make discovery explicit by syncing the skill into the actual surfaced skill location or by updating the mechanism that populates the active skill list." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § Discovery Note.
2. **Source class:** primary.
3. **Invariant protected:** Procedures the team relies on are actually reachable by the agents expected to follow them; authoritative instructions are wired into the reader's real discovery path.
4. **Failure prevented:** Writing an authoritative protocol that fresh sessions silently never load, so the integration discipline it encodes evaporates without anyone noticing.
5. **Historical origin:** unknown — not attributable to a dated commit subject from the trivial log; the note documents a harness limitation current at time of writing. [unknown]
6. **Mechanism vs principle:** mechanism: a "Discovery Note" section inside the skill itself, plus advice to sync into the surfaced skill location; principle: documentation has zero value if the intended reader's tooling never surfaces it — reach is a maintained property, not a given; portability: high — any agent/skill/harness ecosystem has a discovery gap between "exists in repo" and "loaded in session"; alternatives: root-level router files (AGENTS.md), harness config that globs repo-local skills, install scripts/mirrors; non-applicability: environments where the harness provably auto-discovers repo-local instructions.
7. **Activation model:** trigger-activated — trigger/condition: a repo-local skill is created or updated and fresh-session reuse matters.
8. **Conflicts:** none, but note the untracked root AGENTS.md (2026-07-12) now partially mitigates the described gap; the note's factual claim about the harness may age.

**Git flag:** Which commit added the Discovery Note to `agents/prompthelper-feature-integration/SKILL.md`, and was it prompted by an observed failure of a fresh session to find the skill? Is the harness limitation it describes still current, or is the note now partially vestigial given the root AGENTS.md router?

### RULE integration-03: Compose before creating — extend existing pathways
1. **Rule as written:** "Reuse existing runners, hooks, schemas, routes, queue records, bridge helpers, and result views before introducing anything new." / "Create a new endpoint, abstraction, or helper only when no current path can express the feature cleanly." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § Default Stance (reiterated in § Decision Rules and § 2 "Avoid" list).
2. **Source class:** primary.
3. **Invariant protected:** The number of distinct pathways through the system stays small enough that maintained maps and checklists can still enumerate them all.
4. **Failure prevented:** Parallel one-off pathways (duplicate endpoints, wrapper helpers, second storage locations for one setting) that drift from the maps, evade the integration checklist, and multiply future documentation surface.
5. **Historical origin:** Present since skill creation era (`0c3edd9`, 2026-03-16); initial content not individually verified. [inferred]
6. **Mechanism vs principle:** mechanism: a "Default Stance" section plus an explicit anti-pattern list ("one-off endpoints for a single field", "duplicate helper functions…"); principle: architectural entropy is a documentation-maintenance cost — every new parallel path is a future map entry and a future drift risk; portability: high; alternatives: architectural decision records requiring justification for new abstractions, lint rules against duplicate routes, code review norms; non-applicability: genuinely novel capabilities with no existing precedent, or codebases being deliberately restructured.
7. **Activation model:** always-active.
8. **Conflicts:** none.

### RULE integration-04: Run the cross-layer integration checklist — enumerate every applicable surface before editing
1. **Rule as written:** "For a new or extended workflow, explicitly check each applicable surface before editing" and "Do not assume a feature is complete because the runner works. PromptHelper regressions often come from missing one of these integration surfaces." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § 1a. Run the PromptHelper integration checklist (the enumerated surfaces span prompts, builder UI, input form, schemas, queue dispatch, runners, helpers, bridge, capability gating, reuse/conversion paths, result rendering, and the maintained dataflow docs).
2. **Source class:** both (AGENTS.md line 36 "Cross-layer feature integration checklist covering UI, schemas, queues, runners, persistence, rendering, maps, and docs"; UPKEEP_ATLAS.md line 71; AGENT_DOCUMENTATION_UPKEEP_REPORT.md line 192 — all recent synthesis, 2026-07-12).
3. **Invariant protected:** A feature that reaches one layer reaches every layer that transports, validates, persists, renders, or documents it — the documentation layer is a listed surface on equal footing with code layers.
4. **Failure prevented:** Half-wired features: the runner executes but the schema rejects the field, the queue drops it, the batch path loses it, the detail view never shows it, or the maps never learn it exists.
5. **Historical origin:** The document itself asserts an experiential motivation ("PromptHelper regressions often come from missing one of these integration surfaces") but names no dated incidents. [inferred]
6. **Mechanism vs principle:** mechanism: a static enumerated checklist of concrete file paths, one per architectural layer, ending with the maintained docs; principle: cross-layer changes fail at the layer nobody thought about, so the set of layers must be externalized as a checklist rather than recalled per-task; portability: high for the principle, low for the artifact (the path list is repo-specific and itself needs maintenance when architecture moves); alternatives: generated checklists from a machine-readable map (the repo's dataflow-index.json could seed this), scaffolding templates, integration tests per layer; non-applicability: single-layer systems or changes provably confined to one surface.
7. **Activation model:** trigger-activated — trigger/condition: adding or extending a workflow-shaped feature (any change crossing more than one layer).
8. **Conflicts:** none.

**Git flag:** Which pre-2026-03-16 regressions (commits fixing missed-surface bugs, e.g. a field that worked in the runner but was dropped by schema/queue/batch/rendering) motivated the § 1a checklist? This grounds the rule's central empirical claim.

### RULE integration-05: Shared-contract guards are mandatory when touching provider, auth, usage, or cost surfaces
1. **Rule as written:** "Treat these checks as mandatory when the feature touches provider execution, Genkit, Gemini, or any surfaced usage and cost metadata" and "Do not leave usage, cost, auth mode, route metadata, or queue-lane implications as workflow-local assumptions." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § 2a. Apply bridge, routing, and usage guards.
2. **Source class:** primary.
3. **Invariant protected:** Cross-cutting contracts (bridge allowlist/auth, normalized usage schema, pricing/cost handling, queue-lane semantics) have exactly one authoritative implementation, and every workflow conforms to it rather than reimplementing locally.
4. **Failure prevented:** Workflow-local token keys and cost math forking from the shared schema — wrong cost display, silent auth-mode bypass, queue misrouting, and per-workflow accounting that no shared surface can render.
5. **Historical origin:** Present in the skill (creation era 2026-03-16 or later refinement); not individually dated. [inferred]
6. **Mechanism vs principle:** mechanism: a named sub-checklist of the contract-owning files (`prompthelper/bridge/factory.py`, `policy.py`, `contracts.py`, `pricing.py`, `web/server/usage/gemini.ts`, etc.) that becomes mandatory on a risk trigger; principle: the riskier and more shared a contract, the less optional its conformance check — high-stakes surfaces get a harder gate than ordinary ones; portability: high (every system has its money/auth/routing contracts); alternatives: type-enforced shared schemas, contract tests, CODEOWNERS-forced review on contract files; non-applicability: features that verifiably never touch shared contracts.
7. **Activation model:** risk-scale-dependent — condition: the change touches provider execution, auth mode, routing, or surfaced usage/cost metadata (the repo's highest-stakes shared contracts).
8. **Conflicts:** none.

### RULE integration-06: Verify lightly but end to end, proportional to blast radius
1. **Rule as written:** "Use the smallest verification set that proves the new path works." / "Do not run the full suite unless the user asks or the blast radius justifies it." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § 3. Verify lightly but end to end; closeout adds "Prompt the user to manually test the feature locally" (§ 5).
2. **Source class:** primary.
3. **Invariant protected:** Every shipped change has at least one observed end-to-end pass through the real changed path (including saved request/queue/output inspection when persistence changed), at a cost proportional to its blast radius.
4. **Failure prevented:** Both failure modes of verification: unverified changes shipping because verification felt expensive, and ritual full-suite runs that waste time without exercising the actual new path.
5. **Historical origin:** Present since skill creation era (2026-03-16). [inferred]
6. **Mechanism vs principle:** mechanism: "smallest verification set" guidance plus a human-in-the-loop handoff (prompt user to manually test); principle: verification is scoped to what the change could break — end-to-end over exhaustive, observed over claimed; portability: high; alternatives: risk-tiered CI pipelines, affected-tests selection, canary runs; non-applicability: safety-critical domains where full-suite verification is mandated regardless of perceived blast radius.
7. **Activation model:** risk-scale-dependent — condition: verification depth scales with the blast radius of the change.
8. **Conflicts:** none (complements integration-16: the implementer verifies lightly; the reviewer independently re-verifies — a deliberate two-tier design, not a contradiction).

### RULE integration-07: Documentation is part of the integration work
1. **Rule as written:** "Treat documentation as part of the integration work." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § 4. Update maintained maps and docs.
2. **Source class:** both (AGENTS.md line 36 lists "maps, and docs" as checklist surfaces; AGENT_DOCUMENTATION_UPKEEP_REPORT.md line 192 calls the skill "the primary implementation-and-documentation alignment checklist" — recent synthesis).
3. **Invariant protected:** The definition of done for a feature includes the documentation layer; docs are updated in the same unit of work as the code they describe.
4. **Failure prevented:** Code-doc divergence created at the exact moment of change — deferring docs to a later pass that never happens, when the knowledge was cheapest to capture.
5. **Historical origin:** Skill creation era 2026-03-16; the same-day commit `f6ce05e` "Tighten feature skill doc closeout reporting" shows doc obligations were being strengthened from day one. [corroborated — dated commit subjects plus in-document structure]
6. **Mechanism vs principle:** mechanism: a numbered step in the integration sequence, positioned before closeout; principle: documentation updates are a phase of the change itself, not a separate maintenance activity; portability: high; alternatives: PR templates with doc checkboxes, CI doc-coverage gates, docs-or-justify review policies; non-applicability: throwaway prototypes with no maintained docs.
7. **Activation model:** always-active.
8. **Conflicts:** none.

### RULE integration-08: Update the maintained maps when a workflow or dataflow path changes
1. **Rule as written:** "Update the maintained repo map when the feature changes a workflow or dataflow path. In this repo, the maintained map is usually under `docs/dataflow-map.mermaid`, `docs/dataflow-index.json`, and `docs/dataflow-README.md`." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § 4 (the triplet also closes the § 1a checklist).
2. **Source class:** both (AGENTS.md line 21; UPKEEP_ATLAS.md lines 59-60 and 182-183; AGENT_DOCUMENTATION_UPKEEP_REPORT.md lines 128-129 — recent synthesis).
3. **Invariant protected:** The maintained execution map (human-readable mermaid + machine-readable index + README) tracks the real set of workflow/dataflow paths.
4. **Failure prevented:** Map rot: new or moved paths invisible to future agents who navigate by the map, causing them to extend the wrong pathway or miss integration surfaces.
5. **Historical origin:** unknown for when the triplet was introduced; all three files exist and were modified 2026-07-09, showing active maintenance. [unknown for origin; existence and recency documented]
6. **Mechanism vs principle:** mechanism: a coordinated three-file map (diagram, JSON index with source anchors, README) updated as integration step 4; principle: if you maintain a map of the system, path-changing edits must carry a map update in the same change; portability: medium — the principle is general but a hand-maintained three-format map is expensive and drift-prone (see conflicts); alternatives: generated maps from code, a single-format map, architecture tests; non-applicability: repos small enough to navigate without a map.
7. **Activation model:** trigger-activated — trigger/condition: the change alters a workflow or dataflow path.
8. **Conflicts:** partial evidence of imperfect execution rather than doctrinal conflict: UPKEEP_ATLAS.md line 239 (untracked, 2026-07-12) reports "11 `docs/dataflow-index.json` line ranges that exceed current file lengths, including five `[1,999]` placeholders" — the map exists and is recent, but its fine-grained anchors have drifted. The rule is real; adherence at anchor granularity is disputed by the newest audit.

**Git flag:** Do commits that change workflow/dataflow paths actually co-update the dataflow triplet in the same commit (sample the triplet's history vs. runner/queue changes)? When did the `[1,999]` placeholder anchors enter `docs/dataflow-index.json` — initial generation or later decay?

### RULE integration-09: Update the narrowest owning document
1. **Rule as written:** "Update the narrowest project doc that explains the changed behavior." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § 4.
2. **Source class:** both (AGENTS.md line 63 "Update the narrowest owning document instead of creating a parallel explanation"; UPKEEP_ATLAS.md line 21 "Update the narrowest affected owner and its direct indexes" — recent synthesis).
3. **Invariant protected:** Each behavior has one narrow authoritative explanation, and updates land there — ownership of documentation mirrors ownership of code.
4. **Failure prevented:** Shotgun doc edits and broad rewrites that duplicate explanations, obscure what actually changed, and create competing versions of the truth.
5. **Historical origin:** Skill creation era 2026-03-16. [inferred]
6. **Mechanism vs principle:** mechanism: "narrowest project doc" instruction inside the integration sequence; principle: surgical upkeep — route every doc change to its narrowest owner to keep authority unambiguous and diffs reviewable; portability: high; alternatives: CODEOWNERS for docs, doc-ownership frontmatter, routing tables (the repo's AGENTS.md is exactly this); non-applicability: single-document projects.
7. **Activation model:** always-active.
8. **Conflicts:** none.

### RULE integration-10: The long-horizon knowledge base is updated only for stable knowledge
1. **Rule as written:** "Update `agents/prompthelper-oracle/` only when the change alters stable architectural knowledge, routing behavior, or operational pitfalls that future agents should rely on." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § 4.
2. **Source class:** both (UPKEEP_ATLAS.md line 107 routes to the oracle only "when stable cross-project knowledge changed" — recent synthesis). `agents/prompthelper-oracle/` verified to exist.
3. **Invariant protected:** The durable knowledge layer stays high-signal: it contains only truths stable enough for future agents to rely on, so its authority is never diluted by churn.
4. **Failure prevented:** Oracle pollution — transient implementation detail written into the long-horizon layer, after which future agents cannot distinguish stable architecture from last month's noise.
5. **Historical origin:** Skill creation era 2026-03-16. [inferred]
6. **Mechanism vs principle:** mechanism: an "only when" threshold clause on one specific directory; principle: documentation layers have different volatility budgets — a stability threshold gates writes into the slow layer; portability: high — any docs system with a durable/volatile split needs an admission rule for the durable side; alternatives: review gates on the knowledge base, periodic distillation from changelogs, TTL/last-verified stamps; non-applicability: projects with a single flat documentation layer.
7. **Activation model:** trigger-activated — trigger/condition: a change alters stable architectural knowledge, routing behavior, or operational pitfalls.
8. **Conflicts:** none.

### RULE integration-11: Extend existing maintained docs rather than creating new files
1. **Rule as written:** "Do not create new documentation files when an existing maintained doc should be extended." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § 4.
2. **Source class:** both (AGENTS.md line 63; UPKEEP_ATLAS.md line 225 — recent synthesis).
3. **Invariant protected:** The set of maintained documents grows only deliberately; every fact has one home, and readers do not need to discover new files to stay current.
4. **Failure prevented:** Documentation sprawl — orphan files that duplicate an owner's content, escape maintenance routines, and split authority.
5. **Historical origin:** Skill creation era 2026-03-16. [inferred]
6. **Mechanism vs principle:** mechanism: a prohibition inside the integration sequence's doc step; principle: extending an owned document preserves ownership, discoverability, and maintenance coverage; new files are an exceptional, justified act; portability: high; alternatives: doc-file allowlists, require-justification review norms for new docs; non-applicability: when a genuinely new domain/contract has no plausible existing owner.
7. **Activation model:** always-active.
8. **Conflicts:** yes — UPKEEP_ATLAS.md line 225 restates the rule but carves an exception for itself: "…except when establishing a genuinely new cross-repository contract such as this atlas." The primary rule (tracked, 2026-03-16) is unqualified; the exception lives only in the untracked 2026-07-12 synthesis and justifies that synthesis's own existence. Authority: primary rule is older and tracked; the atlas is fresher but recent-synthesis-only and self-interested on this point.

### RULE integration-12: Closeout must report which map artifacts were updated — or why they were unaffected
1. **Rule as written:** "which of `docs/dataflow-map.mermaid`, `docs/dataflow-index.json`, and `docs/dataflow-README.md` were updated, and a short reason for any that were not changed" — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § Minimal Output Standard (with § 5 "Summarize what changed, why it was wired that way, and what verification was completed").
2. **Source class:** primary.
3. **Invariant protected:** Map maintenance is auditable: every integration ends with a positive, per-artifact claim about map state, so "unaffected" is distinguishable from "forgotten".
4. **Failure prevented:** Silent doc-skips — an agent finishing a feature without touching the maps and nobody being able to tell whether that was a judgment or an omission.
5. **Historical origin:** documented that closeout reporting was tightened the day the skill was created — `f6ce05e` 2026-03-16 "Tighten feature skill doc closeout reporting"; whether this exact bullet came from that commit is unverified. [documented (tightening event) / inferred (attribution of this bullet)]
6. **Mechanism vs principle:** mechanism: a required line in the skill's Minimal Output Standard naming the three artifacts; principle: report-or-justify — for each maintained artifact in scope, the worker must assert either "updated" or "unaffected because X", converting doc upkeep from a silent habit into a reviewable claim; portability: high; alternatives: PR-template checkboxes, bots that comment on missing doc diffs, doc-coverage CI; non-applicability: repos with no maintained map artifacts.
7. **Activation model:** trigger-activated — trigger/condition: closing out a feature task performed under this skill.
8. **Conflicts:** none.

**Git flag:** What exactly did `f6ce05e` (2026-03-16, "Tighten feature skill doc closeout reporting") change relative to `0c3edd9` the same day — was the report-or-justify obligation added in response to an observed silent doc omission on the skill's first use?

### RULE integration-13: External generic guidance is subordinate to repo-owned policy
1. **Rule as written:** "Treat `fullstack-dev` as a generic integration checklist, not a PromptHelper source of truth. Keep PromptHelper bridge policy, auth-mode rules, queue-lane behavior, cost normalization, path portability, and maintained dataflow docs authoritative." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/SKILL.md § External Adjunct Checklist.
2. **Source class:** primary. Fallback mechanism verified: `agents/external-skills/README.md` exists (mtime 2026-06-11, same day as the enabling commit).
3. **Invariant protected:** An explicit authority hierarchy: repo-owned policy documents outrank imported generic guidance whenever they disagree; external skills are consulted only after mapping the repo-owned integration path.
4. **Failure prevented:** Generic best practice silently overriding repo-specific policy (auth modes, queue lanes, cost normalization) because an external checklist sounded authoritative.
5. **Historical origin:** documented — `636aa2a` 2026-06-11 "Add fullstack adjunct skill guidance". [documented]
6. **Mechanism vs principle:** mechanism: a subordination clause plus a local fallback README when the external skill is not surfaced; principle: name the authority ranking between local and imported guidance before both are in play, and provide a degraded-mode local substitute; portability: high — any org mixing generic playbooks with project law needs this clause; alternatives: "supersedes/superseded-by" frontmatter, importing external content with local annotations; non-applicability: projects with no external guidance in the loop.
7. **Activation model:** trigger-activated — trigger/condition: consulting a generic external skill for a cross-boundary change.
8. **Conflicts:** none — this rule exists to pre-resolve conflicts.

### RULE integration-14: Dirty-worktree protection — preserve work you do not own
1. **Rule as written:** "If you encounter an unexpected dirty change in files you need to edit, stop and ask the user how to proceed." — prompthelper-feature-integration/SKILL.md § Decision Rules; "Preserve unrelated dirty files. Pre-existing unrelated dirty paths are recorded and excluded; new dirty paths outside `allowed_write_paths` and `expected_dirty_paths` block the phase." — phase-gate-orchestrator/SKILL.md § Failed or blocked recovery; "You are not alone in the codebase. Preserve user/orchestrator changes and work with any dirty files you encounter." — references/kickoff-template.md § Hard rules.
2. **Source class:** both (AGENTS.md line 59 "Assume existing dirty changes belong to the user. Preserve them…"; UPKEEP_ATLAS.md lines 124, 163 — recent synthesis). Also corroborated within primary: two independent skills, both templates, and the plan JSON (`global_unrelated_dirty_policy: "block_on_overlap"`, `baseline_unrelated_dirty_paths`, `unrelated_dirty_files_to_avoid`) express it independently.
3. **Invariant protected:** Concurrent human/agent work sharing one worktree is never destroyed, reformatted, reverted, or swept into someone else's commit; scope boundaries are declared (expected vs. unrelated dirt) rather than assumed.
4. **Failure prevented:** An agent committing or reverting a human's in-progress edits; unrelated files riding into a phase commit; "cleanup" impulses erasing unexplained work.
5. **Historical origin:** In phase-gate machinery since creation (`934dc3a` 2026-05-03) and hardened through the headless workflow commits (May 2026); in feature-integration Decision Rules since creation era. [corroborated — multiple independent primary artifacts across two skills and dated commits]
6. **Mechanism vs principle:** mechanism: stop-and-ask on unexpected dirt (interactive), plus machine enforcement in headless mode (declared `expected_dirty_paths`, recorded baselines, hard blocks on new out-of-scope dirt); principle: a shared worktree is a multi-tenant space — anything you didn't create is someone else's live work, presumed valuable, and touchable only with explicit consent; portability: high — universal to multi-agent or human+agent repos; alternatives: per-agent worktrees/branches, stash-based isolation, commit-first policies; non-applicability: strictly single-actor repos or ephemeral clones.
7. **Activation model:** trigger-activated — trigger/condition: `git status` shows changes not attributable to the current task.
8. **Conflicts:** none.

### RULE integration-15: Separate the orchestrator/reviewer from the executor
1. **Rule as written:** "Codex owns phase planning, kickoff prompts, verification, commit approval, and follow-up prompts. The executor owns implementation." — phase-gate-orchestrator/SKILL.md § Purpose; "Treat the user as the handoff channel between Codex and the executor." — § Operating Model.
2. **Source class:** primary (secondary mentions the skill only as an index entry, AGENT_DOCUMENTATION_UPKEEP_REPORT.md line 254).
3. **Invariant protected:** The party who approves a change into history is never the party who wrote it; verification authority and implementation labor are held by different agents, with the human mediating handoffs.
4. **Failure prevented:** Self-review — an implementer rubber-stamping its own work; also prevents the reviewer from being contaminated into "just fixing it" and losing the independent perspective.
5. **Historical origin:** documented — the skill was created around this division (`934dc3a` 2026-05-03 "Add phase gate orchestrator skill"). [documented]
6. **Mechanism vs principle:** mechanism: role assignment in the skill preamble plus copy-ready prompts routed through the user; principle: separation of duties for change control — maker/checker roles held by distinct agents; portability: high (classic four-eyes principle); alternatives: mandatory human PR review, CI-as-checker, pairs of agents with swapped roles; non-applicability: low-stakes solo work where gate overhead exceeds the risk.
7. **Activation model:** risk-scale-dependent — condition: team topology in which implementation is delegated to a separate executor agent (multi-agent or high-stakes phased work).
8. **Conflicts:** none.

### RULE integration-16: Executor reports are claims — verify locally before approving
1. **Rule as written:** "Review executor reports as summaries, not proof. Verify locally before approving." — phase-gate-orchestrator/SKILL.md § Operating Model; "Do not rely on the executor's reported tests alone. If a validation cannot run locally, say exactly why and whether that blocks approval." — § Reviewing Executor Work (which mandates git status, diff --stat, full diffs, targeted file reads, and phase validations).
2. **Source class:** primary.
3. **Invariant protected:** Approval decisions are grounded in independently observed repository state and independently run validations, never in the worker's narrative.
4. **Failure prevented:** Optimistic, mistaken, or fabricated completion reports gating commits — regressions approved because "tests passed" was asserted rather than observed.
5. **Historical origin:** documented — core of the skill at creation (`934dc3a` 2026-05-03); the headless machinery (verifier reports, validation artifacts, review packets, May 2026 commits) mechanized the same rule. [documented]
6. **Mechanism vs principle:** mechanism: a prescribed local re-verification checklist plus, in headless mode, machine-written `verifier/*.json` and `validation/*.json` artifacts the reviewer inspects; principle: trust boundaries around delegated work — a report is testimony, the repo is evidence; and un-runnable validations must be explicitly declared with their blocking status; portability: high; alternatives: CI as the neutral witness, reproducible-build attestations, signed test logs; non-applicability: when the reviewer literally cannot access the environment — and the rule itself handles that case by requiring the gap be stated.
7. **Activation model:** trigger-activated — trigger/condition: receiving a completion report from a delegated agent.
8. **Conflicts:** none (two-tier complement of integration-06).

### RULE integration-17: Commit gate — nothing enters history without explicit, targeted approval
1. **Rule as written:** "Instruct the executor to leave work uncommitted unless a prior orchestrator approval explicitly authorizes a commit." — phase-gate-orchestrator/SKILL.md § Operating Model; "Never run `git commit` for this workflow unless the user explicitly asks Codex to commit." — § Commit Gate Rules; "Offer a targeted git commit that covers only the files changed for the feature. Do not auto-commit unless the user asks." — prompthelper-feature-integration/SKILL.md § 5.
2. **Source class:** primary (corroborated within primary: both skills, kickoff template hard rules "Do not commit. Do not stage changes unless explicitly asked.", verdict template's targeted `git add`/`git commit` block, plan JSON default `commit_mode: prepare-commit-command-only`; secondary references it only as an index pointer).
3. **Invariant protected:** Git history is a sequence of reviewed, deliberately authorized, narrowly scoped boundaries — the normal output of automation is a commit *command* for a human to run, not a commit.
4. **Failure prevented:** Premature or bulk commits capturing unreviewed or unrelated work; agents committing autonomously; history ceasing to function as a record of what was reviewed. Also covers the recovery posture: "If the executor committed too early, inspect the commit and decide whether it is acceptable; do not rewrite history without explicit user direction."
5. **Historical origin:** documented — present from skill creation (`934dc3a` 2026-05-03) and mechanized in the headless commit-gate artifacts (May 2026 commits). [documented]
6. **Mechanism vs principle:** mechanism: hard no-commit rules in every executor prompt, approval-gated targeted `git add <reviewed files>` commands, three tiered commit modes with the manual one as default; principle: committing is an act of certification, separated from the act of implementation, and scoped to exactly the reviewed file set; portability: high; alternatives: protected branches + PR review, signed-off commits, pre-receive hooks; non-applicability: throwaway branches or scratch repos where history is not a review record.
7. **Activation model:** trigger-activated — trigger/condition: completed work is ready to enter version history.
8. **Conflicts:** none.

### RULE integration-18: Default to one bounded phase; expand only after the previous commit is approved
1. **Rule as written:** "Default to a single bounded phase when that can express the work. Add later phases only when the user has explicitly approved the previous phase commit." — phase-gate-orchestrator/SKILL.md § Headless Mode; reinforced by the warning that `no-commit` mode "can leave stacked dirty work with no approved commit boundary."
2. **Source class:** primary.
3. **Invariant protected:** Work-in-flight never exceeds one reviewable increment; each phase starts from an approved, committed baseline.
4. **Failure prevented:** Stacked unreviewed phases — dirty work accumulating across phase boundaries so that review can no longer attribute changes to intentions, and rollback has no clean point.
5. **Historical origin:** documented in headless-workflow documentation era (`7514557` 2026-05-23 onward). [documented]
6. **Mechanism vs principle:** mechanism: single-phase plan default plus runner checkpoints that block the next phase until the approved commit is made and verified (or an explicit dirty-continuation flag with a fresh review fingerprint); principle: bounded batch size for change control — one reviewed increment at a time, with explicit approval as the phase boundary; portability: high (small-PR discipline generalized); alternatives: stacked-PR tooling, trunk-based small commits, WIP limits; non-applicability: trivially small tasks (the default already collapses to one phase).
7. **Activation model:** risk-scale-dependent — condition: work large enough to need decomposition; phase boundaries scale with scope and stakes.
8. **Conflicts:** none.

### RULE integration-19: Automation defaults to human gates; more autonomy requires explicit opt-in
1. **Rule as written:** "Set plan JSON `commit_mode` to `prepare-commit-command-only`, `allow_dirty_approved_continuation` to `false`, and `max_followups_per_phase` to `0` unless the user explicitly wants an automatic same-phase repair attempt…" and "Do not use `model_review` unless the user asks a model to be the reviewer." — phase-gate-orchestrator/SKILL.md § Headless Mode; `auto-commit-after-gate`: "Use only when the user has explicitly authorized automated commits."
2. **Source class:** primary (SKILL.md plus headless-plan-template.json `operator_notes.default_interactive_headless_policy`, which encodes the identical defaults).
3. **Invariant protected:** Every increase in automation autonomy — auto-commit, model-as-reviewer, automatic repair loops, dirty continuation — is a deliberate, per-run human decision, never a default.
4. **Failure prevented:** Autonomy creep: automated commits or model self-review occurring because a permissive default was silently in effect.
5. **Historical origin:** documented — the manual-artifact default and its rationale were committed 2026-05-25 (`0b73b99` "Document PhaseGate manual artifact workflow"). [documented]
6. **Mechanism vs principle:** mechanism: conservative default values named in both the skill and the plan template, each escalation guarded by an "unless the user explicitly…" clause; principle: fail toward human review — automation ships with its most-supervised configuration as default and ratchets up only by explicit consent; portability: high; alternatives: capability flags, permission prompts, signed policy files; non-applicability: fully sandboxed environments where no output can reach durable state.
7. **Activation model:** always-active (a constitutional default posture of the tooling).
8. **Conflicts:** none.

### RULE integration-20: Probe the environment before substantial delegated work
1. **Rule as written:** "Before substantial executor work in a new environment, run a tiny local `codex exec` smoke or a disabled/no-op PhaseGate probe to confirm the model, reasoning effort, and service tier are accepted." — phase-gate-orchestrator/SKILL.md § Headless Mode; with the fallback clause "use `--executor-local-reasoning-effort high` and report that fallback."
2. **Source class:** primary (SKILL.md plus headless-plan-template.json `operator_notes.executor_model_policy`).
3. **Invariant protected:** Assumptions about the toolchain (accepted model IDs, parameter values, service tiers) are validated cheaply before expensive multi-step work depends on them; any degradation from the intended configuration is reported, never silent.
4. **Failure prevented:** Long executor runs failing mid-flight on rejected parameters, or silently running on an unintended default model ("Do not rely on any runner default model") so results are not what the operator believes they are.
5. **Historical origin:** documented — `5beda57` 2026-05-24 "Document PhaseGate executor model policy" and `c6a4c00` 2026-05-29 "Use gpt-5.5 for PhaseGate defaults". [documented]
6. **Mechanism vs principle:** mechanism: a no-op probe run plus explicitly pinned model flags and a named fallback with mandatory reporting; principle: verify the instrument before the experiment — cheap preflight checks on environment capabilities, and explicit (reported) degradation paths; portability: high for the principle; the specific pins (gpt-5.5 / xhigh / fast) are environment-specific and will rot — do not generalize; alternatives: version/capability handshakes, CI environment checks, feature detection; non-applicability: stable, already-validated environments.
7. **Activation model:** trigger-activated — trigger/condition: first substantial delegated run in a new or changed environment.
8. **Conflicts:** none.

### RULE integration-21: Maintain a durable phase ledger; reconstruct from evidence before asking
1. **Rule as written:** "Maintain a concise ledger across the turn: target repo path and branch … whether the next output should be a kickoff, approval, follow-up, or final wrap-up." and "If the ledger is incomplete, infer from local git state and conversation history. Ask a concise question only when the missing information would make a commit gate unsafe." — phase-gate-orchestrator/SKILL.md § Phase Ledger.
2. **Source class:** primary (headless mode persists the same ledger as `phase_gate_state.json` with checkpoints, git baselines, and commit-gate state).
3. **Invariant protected:** Gate decisions are made against explicit recorded state (branch, approved commits, expected dirt, validations, caveats), not against conversational memory; state gaps are first filled from repository evidence.
4. **Failure prevented:** Approving against forgotten context — wrong branch, forgotten dirty files, double-approving a phase, losing track of which output (kickoff vs. verdict) comes next.
5. **Historical origin:** documented — ledger concept present at skill creation (`934dc3a` 2026-05-03); persisted-state mechanization documented 2026-05-23 (`7514557`). [documented]
6. **Mechanism vs principle:** mechanism: an enumerated in-chat ledger, upgraded to a resumable JSON state file in headless mode; principle: long-running orchestration needs an explicit, durable state record whose gaps are reconstructed from ground truth (git) before interrupting the human; portability: high; alternatives: issue-tracker state, workflow-engine state, structured run logs; non-applicability: single-exchange tasks with no state to carry.
7. **Activation model:** trigger-activated — trigger/condition: an orchestration run spanning multiple exchanges or resumable sessions.
8. **Conflicts:** none.

### RULE integration-22: Delegation prompts are complete, templated work orders
1. **Rule as written:** "Every kickoff prompt must include: target repo and working directory; phase objective and explicit non-goals; file/module ownership or write-scope; … validation commands to run; expected final report format." — phase-gate-orchestrator/SKILL.md § Creating Kickoff Prompts; "read [references/kickoff-template.md] and fill it with the current phase details."
2. **Source class:** primary (SKILL.md plus all three markdown templates under references/, verified present and matching the required structure; the kickoff template's report format ends with "Confirmation that no commit was made").
3. **Invariant protected:** Every delegated task carries its own scope, non-goals, constraints, verification plan, and report contract; process consistency across phases comes from maintained template files, not from the orchestrator's memory.
4. **Failure prevented:** Under-specified handoffs — scope creep, skipped validation, unusable free-form reports, and missing negative assertions (e.g., no statement that no commit was made).
5. **Historical origin:** documented — templates shipped with skill creation (`934dc3a` 2026-05-03). [documented]
6. **Mechanism vs principle:** mechanism: three reference templates (kickoff, follow-up, review-verdict) with bracketed fields, copy-ready fenced blocks (four-backtick fences when prompts contain shell), and a required-content checklist; principle: inter-agent communication is standardized through maintained templates so every handoff carries the full contract, including required *negative* assertions in reports; portability: high; alternatives: JSON task schemas, workflow-engine task definitions, PR/issue templates; non-applicability: ad hoc single-step delegations where template overhead dominates.
7. **Activation model:** trigger-activated — trigger/condition: issuing a kickoff, follow-up, or verdict to an executor agent.
8. **Conflicts:** none.

### RULE integration-23: Approval validity is fingerprinted to exact repository state
1. **Rule as written:** "Approval checkpoints validate branch, parent commit, expected commit hash, commit message, reviewed file set, and semantic review fingerprint before continuing." and "Stale review packets, branch drift, head drift, unexpected commits, staged files, and forbidden path changes block resume." — phase-gate-orchestrator/SKILL.md § Checkpoint and resume behavior.
2. **Source class:** primary.
3. **Invariant protected:** An approval applies only to the exact state that was reviewed; any drift between review and continuation voids the approval rather than being silently carried forward.
4. **Failure prevented:** Time-of-check/time-of-use commits — the worktree changes after review, and a stale approval blesses content nobody inspected. Also prevents misreading pauses as success: "Exit `3` means checkpoint, not success."
5. **Historical origin:** documented — checkpoint/fingerprint machinery documented 2026-05-23/25 (`7514557`, `0b73b99`). [documented]
6. **Mechanism vs principle:** mechanism: a review fingerprint plus multi-field checkpoint validation and hard blocks (exit code 4) on drift; `--allow-dirty-approved-continuation` works "only when the review fingerprint is still fresh"; principle: approvals are freshness-stamped artifacts bound to a verifiable state snapshot — the strongest form of the "last-verified" pattern, machine-enforced; portability: medium-high — the principle generalizes wherever review precedes merge (commit-SHA-pinned review approvals are the mainstream analogue); alternatives: branch protection requiring re-review after new pushes, hash-pinned sign-offs; non-applicability: environments with atomic review-and-apply where no gap exists.
7. **Activation model:** trigger-activated — trigger/condition: resuming a checkpointed run or continuing past an earlier approval.
8. **Conflicts:** none.

### RULE integration-24: Scratch and planning artifacts stay out of git history
1. **Rule as written:** "`/todos/` is scratch/untracked by intent; do not add, stage, approve, or commit it unless the user explicitly allows it and the exact files are reviewed." — phase-gate-orchestrator/SKILL.md § Headless Mode; "Do not add planning/todo/orchestration notes to git history unless explicitly instructed." — references/kickoff-template.md § Hard rules; "Do not approve committing planning notes, ignored todo files, or orchestration artifacts unless the user explicitly asks." — SKILL.md § Reviewing Executor Work.
2. **Source class:** primary (SKILL.md, kickoff template, and headless-plan-template.json `todos_policy` + `forbidden_paths` all carry it; the closest secondary line — UPKEEP_ATLAS.md 228 — is a different rule about not *trusting* scratch, not about committing it). `todos/` directory verified to exist.
3. **Invariant protected:** Version history contains only intentional work product; scratch layers have a deliberate untracked home ("untracked by intent") and never leak into commits or reviews as if they were maintained docs.
4. **Failure prevented:** Planning noise entering history; future readers mistaking orchestration debris for maintained documentation; commit diffs polluted with todo churn.
5. **Historical origin:** documented in the headless-era documentation (May 2026 commits); the "by intent" phrasing shows the untracked status is a design decision, not an oversight. [documented]
6. **Mechanism vs principle:** mechanism: a named scratch directory kept in `forbidden_paths` by default, plus prompt-level hard rules and reviewer-level refusal to approve; principle: declare which artifacts are ephemeral, give them a home outside version control, and defend the boundary at every gate (writer, reviewer, machine); portability: high; alternatives: .gitignore conventions, separate scratch branches or repos; non-applicability: teams that deliberately version planning artifacts as first-class records.
7. **Activation model:** always-active.
8. **Conflicts:** none.

### RULE integration-25: Skipped verification is surfaced as residual risk, never silently dropped
1. **Rule as written:** "A skipped required validation creates a checkpoint; a skipped optional validation is recorded without failing the phase." — phase-gate-orchestrator/SKILL.md § Manual and live checks; wrap-ups must "list residual optional checks, such as live smoke with real credentials" (§ Verdicts); the ledger tracks "known caveats, skipped live checks, or environmental limits" (§ Phase Ledger).
2. **Source class:** primary (also enforced by template structure: kickoff report format requires "Smoke/live checks run, skipped, or blocked"; verdict JSON carries `residual_risks`).
3. **Invariant protected:** The gap between claimed verification and performed verification is always visible to the approver; skipping is a recorded state with severity semantics (required-skip blocks, optional-skip is documented), never an absence.
4. **Failure prevented:** Silent skips reading as passes — approvals granted on phantom verification, and live checks needing credentials quietly falling out of everyone's memory.
5. **Historical origin:** documented — manual/live check semantics belong to the headless documentation era (May 2026 commits). [documented]
6. **Mechanism vs principle:** mechanism: `manual: true` / `live: true` markers on validation commands, gated by explicit `--allow-*` flags, with checkpoint-on-required-skip and mandatory residual-risk lines in verdicts and wrap-ups; principle: verification debt is tracked explicitly — every skipped check is written down with whether it blocks; portability: high; alternatives: CI "skipped" states surfaced in required status checks, risk registers, expiring waivers; non-applicability: none meaningful — any process with skippable checks needs this.
7. **Activation model:** trigger-activated — trigger/condition: a validation is skipped, manual-only, or blocked by the environment.
8. **Conflicts:** none.

### RULE integration-26: Rejections are recorded durably, then repaired in a fresh, narrowly scoped run
1. **Rule as written:** "write a negative manual approval JSON and resume the runner so the blocked decision is recorded." — phase-gate-orchestrator/SKILL.md § Manual rejection and follow-up runs; "Keep the follow-up scoped to the current phase unless the issue proves the original phase plan was wrong." (§ Verdicts / § Manual rejection); follow-up plans must list "the rejected in-scope dirty files in `expected_dirty_paths`" with "a narrow allowed_write_paths list" (headless-plan-template.json `manual_rejection_followup_policy`).
2. **Source class:** primary (SKILL.md + follow-up-template.md + plan JSON, mutually consistent).
3. **Invariant protected:** A rejection is a durable recorded state with concrete findings, and the repair attempt inherits exactly the rejected file scope — "Manual semantic rejection is an orchestrator decision, not an automatic repair loop."
4. **Failure prevented:** Rejected work silently retried with widening scope; lost audit trail of why work was blocked; repair loops running without a human decision in between; commit approval accidentally implied by a follow-up ("do not provide commit approval" in follow-up requirements).
5. **Historical origin:** documented — `0b73b99` 2026-05-25 "Document PhaseGate manual artifact workflow". [documented]
6. **Mechanism vs principle:** mechanism: negative approval artifact + one resume to record `semantic_review_blocked` + a fresh bounded follow-up plan with rejected dirt declared in `expected_dirty_paths` and a fresh output directory; principle: failure handling is itself gated and journaled — record the verdict before repairing, keep repair scope pinned to the findings, and widen scope only when the findings falsify the plan; portability: high; alternatives: PR change-request workflows, ticket reopen-with-scope conventions; non-applicability: exploratory work with no formal review verdicts.
7. **Activation model:** trigger-activated — trigger/condition: review rejects a phase.
8. **Conflicts:** none.

### RULE integration-27: Heavyweight protocols require explicit invocation; launchers encode canonical usage
1. **Rule as written:** "policy: allow_implicit_invocation: false" — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-feature-integration/agents/openai.yaml (whole file); both launcher yamls carry a `default_prompt` naming the skill with `$`-prefix and stating its canonical use ("…with manual_artifact review and prepare-commit-command-only gates" in the phase-gate launcher).
2. **Source class:** primary.
3. **Invariant protected:** Expensive multi-surface protocols run only when deliberately selected, and the canonical invocation phrasing (including safe defaults) is maintained in the launcher config rather than re-improvised per session.
4. **Failure prevented:** The full integration protocol auto-firing on loosely matching requests and imposing its checklist cost inappropriately; invocations that bypass the skill's intended default modes (the phase-gate `default_prompt` bakes the conservative review/commit modes of integration-19 into the entry point).
5. **Historical origin:** unknown — launcher files not individually dated by the trivial log; plausibly shipped with each skill's creation commit. [unknown]
6. **Mechanism vs principle:** mechanism: an `interface`/`policy` launcher YAML per skill with `display_name`, `default_prompt`, and (for feature-integration) `allow_implicit_invocation: false`; principle: routing metadata is part of the documentation system — who may trigger a procedure, and with what canonical phrasing, is configured and versioned, not left to matcher heuristics; portability: medium — depends on a harness that supports invocation policy, though every skill ecosystem has some trigger-scoping analogue; alternatives: description-based trigger narrowing, explicit slash-command-only skills, allowlists; non-applicability: lightweight advisory skills where implicit matching is harmless.
7. **Activation model:** always-active (a standing routing constraint in configuration).
8. **Conflicts:** none as written, but note the asymmetry: the phase-gate launcher has **no** `policy` block at all, so its implicit-invocation stance is whatever the harness default is. Whether that omission is deliberate (orchestration is safe to auto-suggest?) or an oversight is undetermined.

**Git flag:** Was the omission of a `policy`/`allow_implicit_invocation` block in `agents/phase-gate-orchestrator/agents/openai.yaml` deliberate (differing invocation stance) or an oversight, given the sibling skill sets it to false? Blame both yamls.

---

## Cluster observations

### Structural patterns observed (rules-in-practice beyond the numbered records)

- **Two-tier verification by design.** The implementer verifies "lightly but end to end" (integration-06) while the reviewer independently re-verifies everything (integration-16). This is not a contradiction but a deliberate division: cheap proof-of-life at the point of work, full evidentiary review at the gate. A framework should preserve the pairing, not either half alone.
- **Dual-channel verdicts.** The review-verdict and follow-up templates each carry *both* a machine-readable JSON artifact (for the headless runner's `manual_approval_artifact_path`) and a human-readable chat block. The same decision is written once for machines and once for humans, kept adjacent in a single template file so they cannot drift apart silently.
- **Documentation embedded in configuration, explicitly marked non-functional.** headless-plan-template.json carries an `operator_notes` object with `"documentation_only": true` — policy prose co-located with the config it governs, flagged so no machine consumes it. This is a freshness device: the notes travel with every copied plan.
- **Docs that record tool sharp edges with forward-compatibility hedges.** The phase-gate SKILL.md encodes operational caveats discovered in use: "Do not pass `--commit-mode` on the command line … unless the runner adds explicit CLI support later"; "current runner state may treat that as head drift after `semantic_review_complete`"; "The current runner does not automatically launch a new executor attempt after manual semantic rejection." These are truthfulness commitments about the tool *as it currently behaves*, each with an implicit or explicit expiry condition. They are high-value and high-rot; a framework should treat them as dated claims needing re-verification.
- **Negative-assertion reporting.** Executor reports must end with "Confirmation that no commit was made"; follow-ups must state "do not provide commit approval." Requiring workers to assert what they did *not* do makes omissions detectable.
- **Exit-code semantics as documentation.** "Exit `3` means checkpoint, not success" — the skill documents how to *read* machine signals so pauses are not mistaken for completion. Same family as report-or-justify: disambiguating silence.
- **Dated iterative hardening visible in git.** The phase-gate skill accreted through five dated commits over May 2026 (creation → headless → executor-model policy → manual-artifact workflow → model defaults), corroborating a practice of updating the procedure document immediately as operational experience accumulates. The feature-integration skill shows the same on day one (creation and closeout-tightening commits both 2026-03-16) and a later adjunct-policy addition (2026-06-11).

### Freshness practices observed

- No last-verified stamps or dates appear inside any file in this cluster; freshness is carried by (a) git history, (b) forward-compat hedge phrasing, and (c) in headless mode, the machine-enforced review fingerprint (integration-23), which is the cluster's strongest freshness mechanism — approval freshness is *enforced*, not merely annotated.
- The maintained dataflow triplet the checklist points at was modified 2026-07-09 (three days before extraction), evidence the map-update rule is live; yet the same-week UPKEEP_ATLAS audit reports stale line anchors inside dataflow-index.json — freshness at file granularity, drift at anchor granularity.

### Anomalies

- **Launcher asymmetry:** feature-integration's openai.yaml sets `allow_implicit_invocation: false`; phase-gate's has no policy block. Deliberate or drift — unknown (git-flagged on integration-27).
- **The headless-plan-template's own phase plan is self-referential:** its example phases describe updating the phase-gate skill's own documentation ("docs: expose phase gate headless workflow"), i.e., the template preserves, as its worked example, the actual plan used to document the system — an accidental historical record. Its `read_first` and validation entries reference real files (verified: runner scripts and both test files exist), so the example is executable, not hypothetical.
- **The Discovery Note (integration-02) is a document warning that documents like itself may not be discovered** — a candid admission that the repo's skill layer sits outside the harness's guaranteed discovery path. The untracked AGENTS.md router (2026-07-12) appears to be a later, recent-synthesis response to exactly this gap.
- **UPKEEP_ATLAS.md's self-exception** to the extend-not-create rule (recorded as the conflict on integration-11) is the only observed case in this cluster of the recent synthesis layer amending a primary rule rather than restating it.

### Candidate do-not-generalize items

- **Model/parameter pins** (`gpt-5.5`, `xhigh`, `fast` service tier) — environment- and vendor-specific, already showing churn in git (2026-05-24 → 2026-05-29); generalize only the probe-and-report-fallback principle (integration-20).
- **The specific runner's exit-code table and flag names** (`--semantic-review-mode`, exit 0–5) — implementation detail of one tool; generalize the semantics (checkpoint ≠ success; drift blocks) not the codes.
- **The concrete file-path checklist in § 1a** — repo-specific and itself a maintenance liability; the generalizable unit is "externalized enumerated layer list, ending with docs," not the paths.
- **The three-format dataflow map** (mermaid + JSON + README) — the observed anchor drift suggests the triple-format map may be over-engineered for hand maintenance; generalize "maintained map updated on path changes," treat the format count as a local choice.
- **`/todos/` path name and Codex/OpenAI harness specifics** (`$`-prefixed skill invocation, openai.yaml schema) — generalize the scratch-boundary and invocation-policy principles only.
- **"Codex" role naming and the user-as-relay topology** — the separation-of-duties principle generalizes; the specific human-mediated copy-paste channel is an artifact of current tooling limits and may be the first thing better tooling obsoletes.
