# Kickoff v4 — Synthesize a Project-Agnostic Upkeep Philosophy

## Operating context

You are running inside the already-created repository:

`/home/kentskooking/projects/upkeep-philosophy/`

This repository is your writable workspace and the destination for all work. The kickoff prompt is expected at:

`/home/kentskooking/projects/upkeep-philosophy/kickoff-upkeep-philosophy-v4.md`

The source repository is external to your workspace:

`/home/kentskooking/projects/prompthelper-local/`

Treat `prompthelper-local` as a **read-only specimen**. Do not write, delete, move, stage, commit, format, or otherwise modify anything inside it. All generated work belongs in the current `upkeep-philosophy` repository.

## Preflight

Before archaeology or fan-out:

1. Confirm that the current working directory and repository root are `/home/kentskooking/projects/upkeep-philosophy/`.
2. Confirm that the kickoff file above is present and readable. It is expected bootstrap material, not portable output; do not edit it.
3. Inspect the current output-repository state with:
   - `git status --short --branch --untracked-files=all`;
   - `git diff --name-only`;
   - `git diff --cached --name-only`.
4. The repository may contain `.git/` metadata and the kickoff file. If it contains any other files or changes, stop and report them before overwriting, merging, cleaning, or reusing anything.
5. Confirm read access to the source corpus report and source Git repository:
   - `test -r /home/kentskooking/projects/prompthelper-local/AGENT_DOCUMENTATION_UPKEEP_REPORT.md`;
   - `git -C /home/kentskooking/projects/prompthelper-local status --short --branch`.
6. If source reads are blocked, request narrowly scoped **read access** to `/home/kentskooking/projects/prompthelper-local/`. Do not request source write access and do not relocate source material into the output repository as a workaround.
7. Capture the source repository baseline with at least:
   - `git -C /home/kentskooking/projects/prompthelper-local status --short --branch --untracked-files=all`;
   - `git -C /home/kentskooking/projects/prompthelper-local diff --name-only`;
   - `git -C /home/kentskooking/projects/prompthelper-local diff --cached --name-only`.

Store both repository baselines under `_provenance/`. At the checkpoint and final delivery, repeat the source checks and compare them with the baseline. Do not revert concurrent source changes; report differences and whether they appear related to this task.

## What this task is, and is not

`prompthelper-local` is a mature repository with a dense, project-specific system of maintenance procedures, agent-facing instructions, project maps/atlases, and alignment rules.

**This task is not about maintaining that repository.** Do not follow its procedures as project work, update its atlas, improve its docs, or fix gaps found during research. Treat it as a specimen: months of evolved responses to recurring maintenance problems. Extract the underlying philosophy and re-express it as a standalone, project-agnostic framework for greenfield and existing projects.

## Source material and evidence hierarchy

- Corpus report: `/home/kentskooking/projects/prompthelper-local/AGENT_DOCUMENTATION_UPKEEP_REPORT.md`.
- Read the active documents indexed by that report directly. The report is a map, not sufficient evidence by itself.
- Git history is read-only evidence. Use `git log` and `git blame` selectively when they materially clarify a rule's origin, authority, or evolution.

Treat sources according to this hierarchy:

1. **Primary evidence:** narrow owner procedures, maintained maps and inventories, operational guides, specialist agent instructions, implementation, tests, configuration, and relevant Git history.
2. **Secondary synthesis:** the corpus report, `AGENTS.md`, and `UPKEEP_ATLAS.md`. These are useful routing and synthesis documents, but repetition among them is not independent corroboration.

Do not count the same rule repeated through summaries as multiple sources. Record whether a principle is supported by primary evidence, secondary synthesis, or both. Label principles found only in recent synthesis at the checkpoint.

## Workspace layout and write boundary

The workspace root may contain the kickoff file. Place every generated artifact in exactly one of these zones:

- `_provenance/` — origin-specific working artifacts: Principle Inventory, Contradiction Register, extraction notes, repository baselines, and traceability-review results. These retain full PromptHelper references. Include `_provenance/README.md` stating that this directory is non-portable and must never be bundled with the portable framework.
- `portable/` — the standalone corpus. This is the only distributable zone and the only input to blind portability review. It must contain zero origin residue.

Do not place generated notes, logs, or intermediate artifacts beside the kickoff file or inside `portable/`. Working material belongs in `_provenance/`.

## Mission

Produce a self-contained portable corpus that replicates the *function* of the source repository's maintenance and alignment documentation in generalized form: keeping documentation, project maps, and agent-facing instructions truthful and aligned with reality as a project evolves.

**Success test:** `portable/` could be copied into a brand-new empty repository or an unrelated legacy repository, and a team of agents could operate from it immediately without knowing the origin project existed.

## The founding question — a hypothesis to test, not assume

The framework must answer: **when should structure arrive?** Too early stifles productive exploration; too late lets drift compound.

A three-phase lifecycle (Exploration → Consolidation → Maintenance) is one hypothesis. Do not force evidence into it. Some principles are constitutional from the first commit; others depend on risk, scale, team topology, volatility, or maturity. Classify each rule's activation model:

- **always-active** — constitutional at every phase;
- **trigger-activated** — dormant until an observable signal fires;
- **phase-dependent** — tied to project maturity;
- **risk/scale-dependent** — keyed to stakes, volatility, or team topology;
- **possibly unnecessary** — vestigial or retained by habit.

If evidence supports a modified lifecycle, risk tiers, a hybrid, or another organizing scheme, say so at the checkpoint. The founding question survives even if the lifecycle does not.

Generalize the complete rule metabolism:

- **birth:** detect, capture, and evaluate a drift class; crystallize a justified rule with an activation condition; install it into agent guidance;
- **audit:** determine whether the mechanism still costs less than the drift it prevents;
- **death:** define retirement signals and sunset criteria.

When not to add process is first-class content. A metabolism that only adds recreates bureaucracy.

## Method

### Phase 1 — Archaeology

Fan out extractor subagents. Give each a coherent, non-overlapping cluster from the active corpus. All agents share the same contract: write only inside this workspace, use `_provenance/` for working artifacts, and treat the source repository as read-only.

For every rule, procedure, or convention, record:

1. **Rule as written**, with file and section provenance.
2. **Source class** — primary evidence, secondary synthesis, or both.
3. **Invariant protected** — what must remain true for agents to operate correctly.
4. **Failure prevented** — derived analytically from the rule itself and always filled.
5. **Historical origin**, only where evidence exists, labeled `documented`, `corroborated`, `inferred`, or `unknown`. Never promote `inferred` to fact.
6. **Mechanism versus principle** — the local mechanism, its portability, alternatives, and any conditions under which the principle does not apply.
7. **Activation model** — one of the five above, including its trigger or condition where applicable.
8. **Conflicts** — log overlaps or disagreements to the Contradiction Register rather than resolving them silently. Record competing rules, apparent authority and freshness, shared invariant if any, and whether the conflict is local or universal.

Use Git archaeology selectively for material principles, unclear rationale, disputed authority, contradictions, and possibly unnecessary rules. Do not investigate every rule merely to replace an honest `unknown`.

Merge outputs into a deduplicated **Principle Inventory**. Collapse rules that are one principle wearing different costumes while retaining distinct sources and source classes. Repetition through secondary synthesis does not strengthen evidence.

During Phase 1, write only to `_provenance/`. Leave `portable/` empty.

### Phase 2 — Checkpoint

Before writing any portable document, deliver:

- the complete deduplicated Principle Inventory;
- the Contradiction Register;
- an evidence summary separating primary support from secondary-only synthesis;
- a lifecycle verdict grounded in the inventory;
- a proposed corpus architecture in which every file has a distinct responsibility;
- a do-not-generalize list with reasoning;
- output- and source-repository baseline comparison results;
- confirmation that `portable/` remains empty.

Default toward fewer files. Explicitly evaluate whether lifecycle, activation triggers, and rule metabolism belong together and whether greenfield and retrofit adoption should share one document with two entry points. A framework teaching that structure must be earned cannot ship unearned files.

The Inventory and Register retain origin provenance in `_provenance/`. Zero-residue applies only to `portable/`.

Wait for user approval before Phase 3.

### Phase 3 — Synthesis

Write only the approved architecture under `portable/`. Regardless of layout, include:

- an entry map explaining what the corpus is, where an agent starts, and what applies now;
- invariants with rationale;
- activation models, triggers, and conditions answering the founding question;
- the rule metabolism: birth, audit, and retirement;
- guidance on when not to add process and how to detect mechanisms costing more than the drift they prevent;
- adoption paths for greenfield and existing drifted projects;
- self-maintenance instructions proving the corpus obeys its philosophy.

If synthesis reveals a new principle absent from the approved Inventory, add its evidence to the Inventory and report it for approval. If it materially changes the approved architecture or philosophy, checkpoint again.

### Phase 4 — Adversarial review

Run two independent tracks:

- **Blind portability review:** fresh subagents read only `portable/`. They receive no origin documents or `_provenance/`. They hunt for origin residue, mandates without rationale, missing activation conditions, internal contradictions, and confusing assumptions.
- **Traceability review:** different subagents compare `portable/` with the approved Inventory in both directions: approved principles omitted from the corpus and corpus content without ancestry in the Inventory.

Fix findings. Re-run a track after substantive fixes. Store review artifacts in `_provenance/`.

Before final delivery, repeat both repository baseline comparisons. Report every source-repository difference without concealing or repairing it.

## Quality bars

- **Agent-facing voice:** imperative, unambiguous, and executable.
- **Zero residue in `portable/`:** no origin names, paths, tool choices, or stack assumptions.
- **Honest rationale:** state analytic failure prevention; include history only when documented or corroborated.
- **Invariant first, mechanism second:** state what must remain true, then mechanisms, alternatives, and non-applicability conditions.
- **Conditions over mandates:** prefer conditional restoration rules; explain why constitutional rules are unconditional.
- **Evidence is not vote-counted:** repeated summaries do not outweigh a narrow owner or verified implementation.
- **Minimal structure:** every portable file earns a distinct responsibility.
- **Self-describing and self-governing:** agents can determine what applies, how to maintain it, and when to retire mechanisms.
- **Source repository remains untouched:** completion requires comparison with the captured baseline, allowing only unrelated concurrent changes that are explicitly reported.

