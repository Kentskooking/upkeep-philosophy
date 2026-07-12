# Group: agent-conduct

**Title:** Agent conduct, scope safety, trust boundaries, and gated workflows

**Scope:** This group consolidates the specimen's rules governing how automated agents behave inside a shared repository and across trust boundaries: protection of pre-existing human work, write-scope tiering bound to declared task modes, commit and review gates, separation of duties between implementer and approver, approval freshness, conservative automation defaults, explicit invocation of heavyweight protocols, contract-complete inter-agent handoffs, the description/enforcement distinction for policy text, safety envelopes around verification itself, the Figma round-trip trust pipeline (protected semantic core, capability-is-not-permission, least-privilege exchange, immutable baselines, gated application), metered external budgets, non-destructive maintenance of historical data, pre-gated trust-boundary expansion, and one retired stateless-executor bootstrap protocol. Source rules: gov-17, root-14, oraclegov-16/17/18/19, oraclecontent-18, figma-01/04/05/07/08/09/10/20, domain-14/17, integration-14/15/17/18/19/21/22/23/24/26/27, image2image-09, services-17. All records below rest on primary evidence; nothing in this group is recent-synthesis-only. Following the 2026-07-12 adjudication scope pass, P-06, P-07, and P-19 are excluded from portable mission scope (generic change-management / harness / resource conduct with no documentation object); their full records remain below under exclusion banners (see inventory/EXCLUDED.md), leaving 20 in-scope records. Sixteen of the remaining records are KEEP-BORDERLINE and carry an explicit `Scope tier: SUPPORTING` line stating the argument that keeps them in scope (phase1-scope-audit B1–B5); without that argument they would read as generic harness policy.

---

### P-agent-conduct-01: Preserve work you do not own in a shared worktree
- **Statement:** Treat a shared worktree as multi-tenant: inventory pre-existing state before editing, presume any change you did not make is someone else's live work, never reformat/revert/absorb it, and stop and ask (or hard-block, in headless mode) when unexplained dirt overlaps your task.
- **Scope tier:** SUPPORTING — scope preservation during upkeep operations (the mission's sanctioned borderline class): preserving others' work in a shared worktree bounds the blast radius of documentation and consultation passes so they cannot trample code or concurrent work, and vice versa (scope audit B1).
- **Merged from:** integration-14, gov-17 (lead clauses: git-status preflight, preserve dirty changes; gov-17's no-commit clause is consolidated under P-agent-conduct-03 and its doc-task/code-task scope wall under P-agent-conduct-02 — gov-17 is a composite secondary rule spanning three principles).
- **Sources:**
  - agents/prompthelper-feature-integration/SKILL.md § Decision Rules (primary)
  - agents/phase-gate-orchestrator/SKILL.md § Failed or blocked recovery (primary)
  - agents/phase-gate-orchestrator/references/kickoff-template.md § Hard rules ("You are not alone in the codebase") (primary)
  - agents/phase-gate-orchestrator/references/headless-plan-template.json (`global_unrelated_dirty_policy: "block_on_overlap"`, `baseline_unrelated_dirty_paths`, `expected_dirty_paths`) (primary)
  - AGENTS.md § Working Rules (secondary)
  - UPKEEP_ATLAS.md § 1. Establish scope; § Anti-Drift Rules (secondary)
  - AGENT_DOCUMENTATION_UPKEEP_REPORT.md § Consolidated Maintenance Rules item 11 (secondary)
- **Net source class:** both — **Recent-synthesis-only:** no
- **Invariant protected:** *Doc-facing, foregrounded 2026-07-12:* upkeep and consultation passes have a bounded blast radius — a documentation task can never destroy or absorb concurrent code work, and code tasks cannot trample doc work. Concurrent human/agent work sharing one worktree is never destroyed, reverted, reformatted, or swept into someone else's commit; scope boundaries between "my dirt" and "not mine" are declared, not assumed.
- **Failure prevented:** An agent committing or reverting a human's in-progress edits; unrelated files riding into a phase commit; "cleanup" impulses erasing unexplained work; maintenance diffs laundering unrelated reformatting.
- **Historical origin:** In the phase-gate machinery since creation (`934dc3a` 2026-05-03) and hardened through the May 2026 headless commits; in feature-integration Decision Rules since the creation era (2026-03-16) [corroborated — multiple independent primary artifacts across two skills plus dated commits]. Inception of the norm itself is undated; plausibly imported from general agent-harness conventions [inferred].
- **Mechanism vs principle:** mechanism(s) observed: `git status --short --branch` preflight, recorded dirty-file baselines, stop-and-ask on unexpected dirt (interactive), machine blocks on new out-of-scope dirt vs `allowed_write_paths`/`expected_dirty_paths` (headless); principle: anything you didn't create in a shared workspace is someone else's live work, presumed valuable, touchable only with explicit consent; portability: high — universal to any human+agent or multi-agent shared checkout; alternatives: per-agent worktrees/branches, stash-and-restore protocols, sandbox clones; non-applicability: strictly single-actor repos or ephemeral agent-owned clones.
- **Activation model:** always-active — trigger/condition: the protective posture holds constantly (baselines recorded at every run start, hard rule in every kickoff prompt); the stop-and-ask/block response fires when `git status` shows changes not attributable to the current task. (Merged sources disagreed: gov-17 always-active vs integration-14 trigger-activated; always-active is better evidenced by the standing primary configuration — logged as a conflict.)
- **Conflicts:** minor activation-model disagreement between merged sources (see conflicts list); no substantive conflict.
- **Do-not-generalize:** no — the `git status --short --branch` idiom is git-specific, but the inventory-before-edit principle ports anywhere.

### P-agent-conduct-02: Bind write scope to declared task mode; escalation is explicit, never inferred
- **Statement:** Give agents wide read access but a minimal default write surface, widen it only in a declared mode tied to the task type (e.g., consultation → one exchange file; maintenance → the pack folder; implementation → the repo), and forbid the advisory-to-mutating transition unless the task explicitly changes mode.
- **Scope tier:** SUPPORTING — write scope bound to declared task mode, including the gov-17 doc-task/code-task scope wall, is scope preservation for upkeep work: documentation tasks cannot silently mutate code, and code tasks cannot silently widen into doc rewrites (scope audit B1).
- **Merged from:** oraclegov-16, oraclegov-17 (merge reason: the mode-boundary prohibition and the three-tier write ladder are one contract stated from two directions, in the same pack, cross-referencing each other via the CHANNEL `Editable scope` field); gov-17's doc-task/code-task scope wall is the secondary echo.
- **Sources:**
  - agents/prompthelper-oracle/SKILL.md § Hard Rules ("Do not edit product code while using this skill unless the task explicitly changes from consultation to implementation"; writes confined to CHANNEL.md unless atlas maintenance) (primary)
  - agents/prompthelper-oracle/HEADLESS_PROTOCOL.md § Default Writable Surface (three-tier ladder) (primary)
  - agents/prompthelper-oracle/README.md § Boundaries (primary)
  - agents/prompthelper-oracle/CHANNEL.md (writable-surface note; `Editable scope: CHANNEL-only | oracle-folder | repo` request field) (primary)
  - AGENTS.md § Working Rules ("Do not edit product code during a documentation-only task unless the user expands the scope") (secondary)
- **Net source class:** both — **Recent-synthesis-only:** no
- **Invariant protected:** *Doc-facing, foregrounded 2026-07-12:* the doc-task/code-task scope wall holds — a documentation-only task never widens into code edits without an explicit mode change. Advisory and mutating activity are distinct privileges with a caller-visible transition; the blast radius of a consultation is one append-only file; even the pack's own docs are writable only in a declared maintenance mode.
- **Failure prevented:** Side-effect edits during a "just asking" session; an oracle quietly becoming an implementer; scope creep from answer-writing into doc- or code-editing; unauditable writes scattered across the repo.
- **Historical origin:** The oracle pack landed wholesale in one commit (`c6b0279` 2026-03-12) including HEADLESS_PROTOCOL.md and SKILL.md [documented for the pack]; presence of these exact clauses at creation not individually verified [inferred]. The confined-surface protocol is documented in genuine use via retained CHANNEL exchanges dated 2026-03-12 and 2026-05-02 [documented for practice].
- **Mechanism vs principle:** mechanism(s) observed: one designated append-only exchange file as the default write surface; a three-tier scope ladder mapped to declared task types; the request template forcing the caller to declare editable scope up front; principle: least-privilege writes with privilege tiers bound to declared task modes rather than granted ambiently, and read/advise vs write/implement as separate privileges with explicit escalation; portability: high — foundational for any consultative or specialist agent; alternatives: harness-level write ACLs, response-only APIs, separate consult/implement agent identities; non-applicability: single-agent workflows where consultation and implementation are intentionally one continuous task.
- **Activation model:** always-active — the default surface governs every engagement; the maintenance/implementation widenings are the built-in triggered exceptions (trigger: declared task type change).
- **Conflicts:** none — deliberately paired with P-agent-conduct-12, which states that these text rules are policy description and the sandbox is the enforcement.
- **Do-not-generalize:** no — the CHANNEL.md/oracle-folder tier names are local; the tiered-scope-by-declared-mode principle ports.

### P-agent-conduct-03: Nothing enters version history without explicit, targeted approval
- **Statement:** Committing is an act of certification separate from implementation: agents leave work uncommitted by default, commit only on explicit user/orchestrator authorization, scope the commit to exactly the reviewed file set, and never rewrite history without explicit direction.
- **Scope tier:** SUPPORTING — scope preservation at the commit boundary (commit scoped to exactly the reviewed set), plus protection of version history as the provenance substrate the framework's evidence anchors depend on: P-provenance-records-04's hash anchors presume no rewrites (scope audit B1).
- **Merged from:** integration-17, gov-17 (its "Do not commit or stage changes unless the user asks" clause — an independent secondary statement of the same principle).
- **Sources:**
  - agents/phase-gate-orchestrator/SKILL.md § Operating Model; § Commit Gate Rules (primary)
  - agents/prompthelper-feature-integration/SKILL.md § 5 (targeted commit offer; no auto-commit) (primary)
  - agents/phase-gate-orchestrator/references/kickoff-template.md § Hard rules ("Do not commit. Do not stage changes unless explicitly asked.") (primary)
  - agents/phase-gate-orchestrator/references/review-verdict-template.md (targeted `git add`/`git commit` block) (primary)
  - agents/phase-gate-orchestrator/references/headless-plan-template.json (`commit_mode: prepare-commit-command-only` default) (primary)
  - AGENTS.md § Working Rules (secondary)
- **Net source class:** both — **Recent-synthesis-only:** no
- **Invariant protected:** *Doc-facing, foregrounded 2026-07-12:* version history remains a trustworthy provenance substrate — the framework's hash-anchored records (P-provenance-records-04) stay resolvable because nothing enters or rewrites history unreviewed. Git history is a sequence of reviewed, deliberately authorized, narrowly scoped boundaries; the normal output of automation is a commit *command* for a human to run, not a commit.
- **Failure prevented:** Premature or bulk commits capturing unreviewed or unrelated work; agents committing autonomously; history ceasing to function as a record of what was reviewed; recovery mishandling (the rule includes: inspect an early commit, do not rewrite history without explicit direction).
- **Historical origin:** Present from phase-gate skill creation (`934dc3a` 2026-05-03) and mechanized in the May 2026 headless commit-gate artifacts [documented]; feature-integration's targeted-commit closeout dates to its creation era (2026-03-16) [inferred].
- **Mechanism vs principle:** mechanism(s) observed: hard no-commit rules in every executor prompt; approval-gated targeted `git add <reviewed files>` commands; three tiered commit modes with the manual one as default; principle: certification (committing) is separated from implementation and scoped to exactly what was reviewed; portability: high; alternatives: protected branches + PR review, pre-receive hooks, signed-off commits; non-applicability: throwaway branches or scratch repos where history is not a review record.
- **Activation model:** always-active / constitutional (previously: trigger-activated — "completed work is ready to enter version history"; promoted 2026-07-12 adjudication) — no existence condition: the leave-work-uncommitted-by-default posture is a standing default identical in shape to P-agent-conduct-02's default write surface, binding from the first task of any project (including the very first commit of a greenfield repo, which an agent must not make unprompted); the nominal trigger is reached by essentially every repo task. Duty trigger (for the certification act itself): completed work is ready to enter version history — commit only on explicit, targeted authorization.
- **Conflicts:** none.
- **Do-not-generalize:** no.

### P-agent-conduct-04: Separate the reviewer/approver from the implementer
- **Statement:** The party who approves a change into history must not be the party who wrote it: hold verification authority and implementation labor in different agents (or a human), with handoffs mediated through an explicit channel.
- **Scope tier:** SUPPORTING — the audit role split of the rule metabolism: maker/checker separation is the audit leg applied to delegated upkeep work. Auditor's caveat recorded: thin as written (code-phase change control; DROP defensible); candidate for consolidation with P-agent-conduct-05/-09 into a single "upkeep work is audited: independent checker, state-bound approvals, recorded verdicts" principle at synthesis (scope audit B2).
- **Merged from:** integration-15.
- **Sources:**
  - agents/phase-gate-orchestrator/SKILL.md § Purpose ("Codex owns phase planning, kickoff prompts, verification, commit approval… The executor owns implementation."); § Operating Model ("Treat the user as the handoff channel") (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no (secondary mentions the skill only as an index entry, which is routing, not independent restatement of the principle)
- **Invariant protected:** No self-review: the approver's perspective stays independent and uncontaminated by implementation investment.
- **Failure prevented:** An implementer rubber-stamping its own work; the reviewer drifting into "just fixing it" and losing the independent check.
- **Historical origin:** The skill was created around this division (`934dc3a` 2026-05-03 "Add phase gate orchestrator skill") [documented].
- **Mechanism vs principle:** mechanism(s) observed: role assignment in the skill preamble; copy-ready prompts routed through the user as relay; principle: maker/checker separation of duties for change control (classic four-eyes); portability: high; alternatives: mandatory human PR review, CI-as-checker, role-swapped agent pairs; non-applicability: low-stakes solo work where gate overhead exceeds the risk.
- **Activation model:** risk-scale-dependent — trigger/condition: implementation is delegated to a separate executor agent, or the work is high-stakes/phased.
- **Conflicts:** none. Complements the two-tier verification design noted by the extraction (implementer verifies lightly; reviewer independently re-verifies — a pairing owned by other groups' rules integration-06/16).
- **Do-not-generalize:** no — the "Codex"/user-as-relay topology is tooling-era-specific, but the separation-of-duties principle ports; the relay mechanism should not be prescribed.

### P-agent-conduct-05: Approvals are fingerprinted to the exact reviewed state; drift voids them
- **Statement:** Bind every approval to a verifiable snapshot of what was reviewed (branch, parent commit, hash, file set, semantic fingerprint) and hard-block continuation when the current state has drifted from the approved one.
- **Scope tier:** SUPPORTING — audit freshness for delegated upkeep: approval-to-reviewed-state binding keeps the audit leg of the metabolism honest. Auditor's caveat recorded: thin as written (DROP defensible); consolidation candidate with P-agent-conduct-04/-09 at synthesis (scope audit B2).
- **Merged from:** integration-23.
- **Sources:**
  - agents/phase-gate-orchestrator/SKILL.md § Checkpoint and resume behavior (fingerprint validation; "Stale review packets, branch drift, head drift, unexpected commits, staged files, and forbidden path changes block resume"; "Exit `3` means checkpoint, not success") (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** An approval applies only to the exact state that was reviewed; any review-to-continuation drift voids the approval rather than being silently carried forward.
- **Failure prevented:** Time-of-check/time-of-use commits — the worktree changes after review and a stale approval blesses content nobody inspected; pauses misread as success.
- **Historical origin:** Checkpoint/fingerprint machinery documented 2026-05-23/25 (`7514557`, `0b73b99`) [documented].
- **Mechanism vs principle:** mechanism(s) observed: semantic review fingerprint plus multi-field checkpoint validation with hard exit-code blocks; dirty continuation allowed "only when the review fingerprint is still fresh"; principle: approvals are freshness-stamped artifacts bound to a verifiable state snapshot — the machine-enforced extreme of the last-verified pattern; portability: medium-high — commit-SHA-pinned review approvals are the mainstream analogue; alternatives: branch protection requiring re-review after new pushes, hash-pinned sign-offs; non-applicability: atomic review-and-apply systems where no gap exists.
- **Activation model:** trigger-activated — trigger/condition: resuming a checkpointed run or continuing past an earlier approval.
- **Conflicts:** none.
- **Do-not-generalize:** no — the specific runner's exit-code table and flag names are tool detail; the drift-voids-approval semantics port.

### P-agent-conduct-06: One bounded, approved increment at a time
> **EXCLUDED FROM PORTABLE SCOPE (2026-07-12 adjudication)** — generic WIP-limit change management; the lineage note stays inside P-agent-conduct-22's lesson text. See inventory/EXCLUDED.md.
- **Statement:** Default to a single bounded phase of work; begin the next increment only after the previous one's commit has been explicitly approved, so work-in-flight never exceeds one reviewable unit.
- **Merged from:** integration-18.
- **Sources:**
  - agents/phase-gate-orchestrator/SKILL.md § Headless Mode ("Default to a single bounded phase… Add later phases only when the user has explicitly approved the previous phase commit."; warning that `no-commit` mode "can leave stacked dirty work with no approved commit boundary") (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Work-in-flight never exceeds one reviewable increment; each phase starts from an approved, committed baseline.
- **Failure prevented:** Stacked unreviewed phases — dirty work accumulating across boundaries so review can no longer attribute changes to intentions and rollback has no clean point.
- **Historical origin:** Documented in the headless-workflow documentation era (`7514557` 2026-05-23 onward) [documented]. Note the succession relationship: the retired 2026-01 bootstrap protocol's "do ONE step only" cap (P-agent-conduct-22) expressed the same bounded-increment idea manually; this rule is its mechanized descendant, though no source states the lineage [inferred].
- **Mechanism vs principle:** mechanism(s) observed: single-phase plan default; runner checkpoints blocking the next phase until the approved commit is made and verified (or an explicit dirty-continuation flag with a fresh review fingerprint); principle: bounded batch size for change control, with explicit approval as the phase boundary — small-PR discipline generalized; portability: high; alternatives: stacked-PR tooling, trunk-based small commits, WIP limits; non-applicability: trivially small tasks (the default already collapses to one phase).
- **Activation model:** risk-scale-dependent — trigger/condition: work large enough to need decomposition; phase boundaries scale with scope and stakes.
- **Conflicts:** none.
- **Do-not-generalize:** no.

### P-agent-conduct-07: Automation ships in its most-supervised configuration; autonomy is opt-in per run
> **EXCLUDED FROM PORTABLE SCOPE (2026-07-12 adjudication)** — agent-harness autonomy governance: runtime conduct that never touches documentation quality. See inventory/EXCLUDED.md.
- **Statement:** Default every automation knob toward human review (manual commit preparation, no automatic repair loops, no model-as-reviewer, no dirty continuation) and permit each escalation of autonomy only by explicit, per-run human consent.
- **Merged from:** integration-19.
- **Sources:**
  - agents/phase-gate-orchestrator/SKILL.md § Headless Mode (conservative defaults; each escalation guarded by "unless the user explicitly…") (primary)
  - agents/phase-gate-orchestrator/references/headless-plan-template.json (`operator_notes.default_interactive_headless_policy` encoding identical defaults) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Every increase in automation autonomy — auto-commit, model review, automatic repair, dirty continuation — is a deliberate, per-run human decision, never a silently permissive default.
- **Failure prevented:** Autonomy creep: automated commits or model self-review occurring because a permissive default was in effect without anyone choosing it.
- **Historical origin:** The manual-artifact default and its rationale were committed 2026-05-25 (`0b73b99` "Document PhaseGate manual artifact workflow") [documented].
- **Mechanism vs principle:** mechanism(s) observed: named conservative default values stated in both the skill and the plan template; explicit-consent clauses per escalation; principle: fail toward human review — ratchet autonomy up only by explicit consent; portability: high; alternatives: capability flags, permission prompts, signed policy files; non-applicability: fully sandboxed environments where no output can reach durable state.
- **Activation model:** always-active — a constitutional default posture of the tooling.
- **Conflicts:** none.
- **Do-not-generalize:** no.

### P-agent-conduct-08: Heavyweight protocols are explicitly invoked; the launcher is a governed entry surface
- **Statement:** Gate expensive multi-surface protocols behind explicit invocation (no implicit trigger-matching), and maintain the canonical invocation phrasing — including its safe default modes — in versioned launcher configuration rather than re-improvising it per session.
- **Scope tier:** SUPPORTING — invocation policy is versioned agent-facing instruction content ("routing metadata is part of the documentation system"), and gating heavyweight protocols behind explicit invocation is process-proportionality (when-NOT-to-fire-process), with the launcher asymmetry a documented drift instance; observed pattern, not doctrine — deliberateness undetermined (scope audit B5).
- **Merged from:** integration-27.
- **Sources:**
  - agents/prompthelper-feature-integration/agents/openai.yaml (`policy: allow_implicit_invocation: false`; `default_prompt`) (primary)
  - agents/phase-gate-orchestrator/agents/openai.yaml (`default_prompt` baking conservative review/commit modes into the entry point; **no policy block** — see Conflicts) (primary)
  - agents/prompthelper-oracle/agents/openai.yaml (`allow_implicit_invocation: false`; per git archaeology, present from pack creation) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Expensive protocols run only when deliberately selected, and the entry point itself encodes the intended safe usage (the phase-gate `default_prompt` bakes in P-agent-conduct-07's conservative modes).
- **Failure prevented:** A heavyweight checklist protocol auto-firing on loosely matching requests; invocations that bypass the skill's intended default modes.
- **Historical origin:** Git archaeology (integration-27 finding): deliberateness is undetermined; the facts are documented. Oracle (`c6b0279` 2026-03-12) and feature-integration (`0c3edd9` 2026-03-16) yamls both carry `allow_implicit_invocation: false` from creation; phase-gate's yaml was created without any policy block (`934dc3a` 2026-05-03) and revised twice without adding one; no repo document discusses invocation policy. Inferred lean: a March-era convention not carried into the May-era skill (oversight/drift) rather than a documented deliberate stance — but no evidence settles it. [unknown for deliberateness; documented for the census]
- **Mechanism vs principle:** mechanism(s) observed: per-skill launcher YAML with `display_name`, `default_prompt`, and (for two of three skills) `allow_implicit_invocation: false`; principle: routing metadata is part of the documentation system — who may trigger a procedure, and with what canonical phrasing, is configured and versioned, not left to matcher heuristics; portability: medium — depends on a harness supporting invocation policy, though every skill ecosystem has some trigger-scoping analogue; alternatives: description-based trigger narrowing, slash-command-only skills, allowlists; non-applicability: lightweight advisory skills where implicit matching is harmless.
- **Activation model:** artifact-conditional (previously: always-active — "a standing routing constraint in configuration"; reclassified 2026-07-12 adjudication) — existence condition: a heavyweight protocol/skill with a governed entry surface (launcher configuration) exists. Duty trigger: creating or revising such a launcher (declare invocation policy there); the routing constraint stands in configuration thereafter. Compounding note from the audit: CR-18 shows the practice may be convention drift (observed pattern, not doctrine — see Scope tier), so constitutional status was doubly unjustified.
- **Conflicts:** launcher asymmetry (phase-gate lacks the policy block its siblings carry) — see conflicts list; whether it is deliberate or drift is unresolved.
- **Do-not-generalize:** no — the openai.yaml schema is harness-specific; generalize only the invocation-policy-as-versioned-config principle. Note the weak provenance: the practice itself may be convention drift rather than deliberate policy.

### P-agent-conduct-09: Record rejections durably, then repair in a fresh, narrowly scoped run
- **Statement:** When review rejects work, write the negative verdict as a durable artifact with concrete findings before any repair, and scope the repair run to exactly the rejected file set — widening scope only when the findings falsify the original plan; a follow-up never implies commit approval.
- **Scope tier:** SUPPORTING — audit provenance for delegated upkeep: durable recorded rejection verdicts with narrowly scoped repair are the audit leg's record-keeping; consolidation candidate with P-agent-conduct-04/-05 at synthesis (scope audit B2).
- **Merged from:** integration-26.
- **Sources:**
  - agents/phase-gate-orchestrator/SKILL.md § Manual rejection and follow-up runs; § Verdicts (primary)
  - agents/phase-gate-orchestrator/references/follow-up-template.md (primary)
  - agents/phase-gate-orchestrator/references/headless-plan-template.json (`manual_rejection_followup_policy`: rejected dirty files in `expected_dirty_paths`, narrow `allowed_write_paths`) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** A rejection is a recorded state with findings; the repair inherits exactly the rejected scope; "manual semantic rejection is an orchestrator decision, not an automatic repair loop."
- **Failure prevented:** Rejected work silently retried with widening scope; lost audit trail of why work was blocked; repair loops running without a human decision in between; commit approval accidentally implied by a follow-up.
- **Historical origin:** `0b73b99` 2026-05-25 "Document PhaseGate manual artifact workflow" [documented].
- **Mechanism vs principle:** mechanism(s) observed: negative manual-approval JSON + one resume to record the blocked decision + a fresh bounded follow-up plan with declared expected dirt and a fresh output directory; principle: failure handling is itself gated and journaled — record the verdict before repairing, pin repair scope to the findings; portability: high; alternatives: PR change-request workflows, ticket reopen-with-scope conventions; non-applicability: exploratory work with no formal review verdicts.
- **Activation model:** trigger-activated — trigger/condition: review rejects a phase.
- **Conflicts:** none.
- **Do-not-generalize:** no.

### P-agent-conduct-10: Keep a durable orchestration ledger; reconstruct gaps from repository evidence before asking
- **Statement:** Long-running orchestration maintains an explicit, durable state record (branch, approvals, expected dirt, validations, caveats, next expected output); when the record is incomplete, reconstruct from ground truth (git state, artifacts) first and interrupt the human only when the gap would make a gate decision unsafe. Clarifying questions follow the same economy as an ask-only-when-decision-relevant clause: question the human only when the answer would change which existing pathway is extended or make a gate decision unsafe — few and targeted (one to three, focused on scope, placement, and persistence), otherwise make a reasonable assumption and proceed.
- **Scope tier:** SUPPORTING — records-over-memory for the audit leg of the metabolism: a durable state ledger reconstructed from repo evidence before interrupting humans; also the mechanized successor of the retired session log — metabolism evidence (scope audit B2).
- **Merged from:** integration-21; plus the feature-integration § First Response clarifying-question discipline, unextracted at the cluster layer (no integration-NN rule id — folded 2026-07-12, see Clause folded note).
- **Clause folded (2026-07-12 adjudication, coverage audit F2):** the clarifying-question discipline of agents/prompthelper-feature-integration/SKILL.md § First Response ("Ask targeted follow-up questions only when the answer changes which existing pathway should be extended"; "Keep follow-ups short. Prefer one to three questions"; "Focus on scope, placement, and persistence, not generic requirements gathering"; otherwise proceed on a reasonable assumption) was never extracted as an integration-NN rule and had no inventory home. It is folded here as the ask-only-when-decision-relevant clause because this record already carried the phase-gate sibling ("Ask a concise question only when the missing information would make a commit gate unsafe") — two independent primary sources generalizing to: interrupt the human only when the answer changes the action.
- **Sources:**
  - agents/phase-gate-orchestrator/SKILL.md § Phase Ledger (primary)
  - agents/phase-gate-orchestrator/SKILL.md § Headless Mode (`phase_gate_state.json` persistence with checkpoints, git baselines, commit-gate state) (primary)
  - agents/phase-gate-orchestrator/SKILL.md ("Ask a concise question only when the missing information would make a commit gate unsafe") (primary)
  - agents/prompthelper-feature-integration/SKILL.md § First Response (targeted clarifying questions only when the answer changes which existing pathway is extended; one to three; scope/placement/persistence focus; otherwise reasonable assumption and proceed) (primary; added with the 2026-07-12 clause fold)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Gate decisions are made against explicit recorded state, never conversational memory; state gaps are first filled from repository evidence.
- **Failure prevented:** Approving against forgotten context — wrong branch, forgotten dirty files, double-approved phases, losing track of which output (kickoff vs verdict) comes next.
- **Historical origin:** Ledger concept present at skill creation (`934dc3a` 2026-05-03); persisted-state mechanization documented 2026-05-23 (`7514557`) [documented]. Successor-in-spirit to the retired GEMINI.md state store of P-agent-conduct-22 [inferred — no source states the lineage].
- **Mechanism vs principle:** mechanism(s) observed: enumerated in-chat ledger, upgraded to a resumable JSON state file in headless mode; evidence-first gap reconstruction with a narrow ask-only-when-unsafe rule; principle: long-running orchestration needs an explicit durable state record whose gaps are reconstructed from ground truth before interrupting the human; portability: high; alternatives: issue-tracker state, workflow-engine state, structured run logs; non-applicability: single-exchange tasks with no state to carry.
- **Activation model:** trigger-activated — trigger/condition: an orchestration run spanning multiple exchanges or resumable sessions.
- **Conflicts:** none.
- **Do-not-generalize:** no.

### P-agent-conduct-11: Inter-agent handoffs are contract-complete, templated, and carry required negative assertions
- **Statement:** Structure every cross-agent request and report through maintained templates that carry the full contract — scope and non-goals, write scope, requested verification tier, validation commands, deliverable bundle, and self-reported status including confidence, evidence basis, gaps, and explicit negative assertions (what was *not* done: no commit made, baselines untouched, requests the contract could not represent).
- **Scope tier:** SUPPORTING — truthful transmission in the audit leg of the metabolism: contract-complete handoffs with mandatory negative/epistemic assertions, and the templates are themselves maintained agent-facing instruction artifacts (scope audit B2).
- **Merged from:** integration-22, oraclegov-19, figma-09 (merge reason: three independently built subsystems — phase-gate delegation, the oracle exchange channel, and Figma design passes — each mandate a fixed field set for handoffs with declared scope/verification and required negative or gap assertions; one principle, three costumes, and the independence is the corroboration).
- **Sources:**
  - agents/phase-gate-orchestrator/SKILL.md § Creating Kickoff Prompts (primary)
  - agents/phase-gate-orchestrator/references/kickoff-template.md; follow-up-template.md; review-verdict-template.md (report format ends "Confirmation that no commit was made"; dual machine-JSON + human block) (primary)
  - agents/prompthelper-oracle/HEADLESS_PROTOCOL.md § Request Format; § Response Format; § Verification And Escalation (`Verification level`, `Editable scope`, `Confidence`, `Verified against`; "Respect the caller's Verification level") (primary)
  - agents/prompthelper-oracle/CHANNEL.md (templates plus retained real exchanges 2026-03-12, 2026-05-02) (primary)
  - docs/figma/AGENT_GUIDE.md § Required Agent Output (six-part package incl. unrepresented-requests list and baseline-untouched attestation) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** No free-form handoffs: every delegated task carries its own scope, constraints, verification plan, and report contract; every response self-reports its evidential basis; omissions are detectable because reports must assert what was not done.
- **Failure prevented:** Under-specified handoffs (scope creep, skipped validation, unusable reports); over- or under-verification relative to what the caller wanted; silent baseline mutation; contract gaps and tool constraints discovered by one agent but lost to the next; answers whose reliability cannot be assessed downstream.
- **Historical origin:** Phase-gate templates shipped with skill creation (`934dc3a` 2026-05-03) [documented]; oracle protocol templates present with a dated example from pack creation (2026-03-12) and a substantive real exchange from 2026-05-02 [documented]; Figma required-output checklist documented at AGENT_GUIDE creation (`aa6dbfb`, bracketed 2026-05-07→2026-06-04) with output shape matching surviving phase-6 artifacts [documented].
- **Mechanism vs principle:** mechanism(s) observed: typed markdown request/response templates in a channel file; three reference templates with bracketed fields and required-content checklists; a numbered deliverable-bundle checklist mirrored by dated per-pass reports; dual-channel verdicts (machine JSON + human block kept adjacent so they cannot drift); principle: inter-agent exchange is a contract with explicit service levels (verification tier), permissions (editable scope), deliverable shape, and mandatory self-reported epistemic and negative status; portability: high — the field-set pattern transfers to any agent-to-agent or human-to-agent protocol; alternatives: JSON task schemas, tool-call schemas, PR/issue templates, structured output validation; non-applicability: interactive same-context conversations where negotiation happens naturally in dialogue, or ad hoc single-step delegations where template overhead dominates.
- **Activation model:** trigger-activated — trigger/condition: issuing or answering a cross-agent handoff (kickoff, follow-up, verdict, channel exchange, or specialist design pass).
- **Conflicts:** none. Facet note: the negotiated verification-tier field (caller sets the level; responder honors it) appears only in the oracle instance; the other two instances fix the verification plan in the work order.
- **Do-not-generalize:** no — the specific field vocabularies (`atlas-only | verify-in-code | verify-in-code-and-jobs`, six-part package) are local; the contract-complete-handoff pattern ports.

### P-agent-conduct-12: Text describes policy; a mechanical layer enforces it — never confuse the two
- **Statement:** Treat written conduct rules as policy description, not enforcement: pair every safety-relevant textual boundary with the mechanical control (sandbox permissions, validation code, hooks) that actually constrains behavior, and say explicitly in the documentation which layer is which.
- **Merged from:** oraclegov-18.
- **Sources:**
  - agents/prompthelper-oracle/UPDATE_GUIDE.md § Recommended Sandbox Configuration ("That is the actual blast-radius control. The markdown files only describe the policy.") (primary)
  - agents/prompthelper-oracle/README.md § Boundaries ("markdown files are guidance, not a permission boundary") (primary)
  - git history c6b0279 → c799701 (triple-stated at initial commit; later consolidated) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Honesty about the enforcement model: write-scope rules are known to be advisory as text, so the caller's sandbox must make them mechanical, and documentation never masquerades as a security boundary.
- **Failure prevented:** False confidence that instructions alone constrain an agent; misconfigured harnesses granting repo-wide write during a believed-confined consultation; over-locked sandboxes silently blocking legitimate maintenance (the guide names the maintenance-mode allowance explicitly).
- **Historical origin:** Git archaeology (oraclegov-18 finding): present from the protocol's introduction, not added after an incident. The key sentence is verbatim in UPDATE_GUIDE.md at initial commit `c6b0279` (2026-03-12) and unchanged across all five commits; the stance was triple-stated at creation (README, SKILL.md, UPDATE_GUIDE.md) and `c799701` (2026-05-01) only consolidated duplicates and retitled the section. No out-of-scope-write incident found in history; pre-repo motivation unknowable — the pack landed wholesale in one commit. [documented]
- **Mechanism vs principle:** mechanism(s) observed: a "Recommended Sandbox Configuration" section translating documentary policy into concrete harness permission settings (repo read; default write = CHANNEL.md; maintenance mode = oracle folder); principle: policy documents must distinguish description from enforcement, and safety-relevant rules need a mechanical layer beneath the textual one; portability: high — arguably the most portable insight in its cluster; alternatives: permission allowlists, filesystem ACLs, CI guards, git hooks; non-applicability: fully trusted single-operator setups where advisory guidance is deemed sufficient by explicit choice — the rule's point is to make that choice explicit.
- **Activation model:** split (previously: always-active; reclassified 2026-07-12 adjudication) — **epistemic half constitutional:** never mistake prose for enforcement is a standing reading posture with no existence condition; the description/enforcement distinction holds constitutively, and the sandbox recommendation applies whenever any agent operates against the pack. **Pairing/labeling duty artifact-conditional:** existence condition: a safety-relevant textual boundary exists; duty trigger: a safety-relevant conduct rule is expressed textually — pair it with the mechanical control and say which layer is which at authoring time.
- **Conflicts:** none — it deliberately subordinates every other markdown conduct rule to configuration; that is a stated hierarchy, not a contradiction.
- **Do-not-generalize:** no.

### P-agent-conduct-13: Verification carries its own safety envelope — consent-gated perturbation, sensitive-content care, cleanup
- **Statement:** In a shared live environment, verification and diagnosis default to a read-only posture: observations that mutate state (auth sessions, running servers, tool versions, dependency installs), spend money, launch unauthorized automation, or move sensitive content require explicit user consent; prefer human-confirmed or code-level verification channels where automation is not sanctioned; and release every acquired resource before yielding.
- **Scope tier:** SUPPORTING — safety envelope on an operation the framework itself mandates: live verification (P-freshness-live-truth-01/-02, P-verification-evidence-01) would otherwise induce harm without consent/sensitivity/cleanup constraints — the same shape as the sanctioned scope-preservation class (scope audit B4).
- **Merged from:** oraclecontent-18, services-17, image2image-09 (merge reason: three independently authored packs — oracle pitfalls, the browser-capture guide, and the image2image pack — each constrain the *act of verifying* rather than the change itself, protecting the same invariant: truth-checking must not perturb shared state, spend without consent, or leak sensitive content).
- **Sources:**
  - agents/prompthelper-oracle/OPERATIONS_AND_PITFALLS.md § Bridge Model-Operation Event Troubleshooting ("avoid live CLI/auth checks unless the user explicitly approves touching local auth/session state"); § Gemini CLI JSON Failure Debugging (sidecar content-sensitivity gate); § Gemini CLI Stability (interactive CLI can auto-update the pinned version) (primary)
  - agents/playwright/PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md § Preflight ("Do not start or stop the user's dev server unless explicitly asked"; ask before installing); § Known Failure Modes (`.next` build/dev-server contention); § Cleanup ("Do not leave browser sessions running at turn end") (primary)
  - agents/image2image-json/README.md § Agent posture ("do not use Playwright in this repo unless explicitly requested; ask for user screenshots or live-job confirmation") (primary)
  - agents/image2image-json/IMAGE2IMAGE_JSON_AGENT_GUIDE.md § Suggested Agent Workflow / For UI work (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** The act of verifying reality never itself mutates sensitive or shared state, spends unconsented resources, or exfiltrates sensitive content; the operator's running services and filesystem state survive agent activity; resources are released at turn end.
- **Failure prevented:** A diagnostic session invalidating local OAuth state or silently upgrading a pinned CLI; corrupting a running dev server via `.next` contention ("blanket 404s"); orphaned browser processes accumulating; surprise dependency installs; agents launching browser automation with side effects (queue jobs, cost, flaky signal) and asserting UI correctness from an unauthorized harness; raw model text leaking into shared reports.
- **Historical origin:** The `.next` corruption entry is documented as an observed failure mode; the CLI auto-update warning reads as learned experience [inferred]; the consent rules and the Playwright prohibition have no cited incident [unknown]. The pattern recurs across three independently authored primary packs [corroborated for the practice; inception unknown].
- **Mechanism vs principle:** mechanism(s) observed: explicit consent gates written into debugging procedures; content-sensitivity gates on pasting artifacts; preflight confirmations and ask-before-install; serial captures; `finally`-block browser close and `kill-all` recovery; a named substitute verification channel (user screenshots, live-job confirmation, code-level tests); principle: verification procedures carry their own safety envelope — declare permitted verification channels per surface, gate perturbing/sensitive observations on explicit authorization, and leave the environment as found; portability: high, especially for agent-executed operations; alternatives: read-only diagnostic tooling, sandboxed reproduction environments, containerized capture environments, allowlists in agent config rather than prose; non-applicability: disposable or fully isolated environments, and fully stateless non-sensitive verification.
- **Activation model:** risk-scale-dependent — trigger/condition: verification touches mutable auth/session state, shared live processes, auto-updating tools, metered spend, or sensitive content. (Merged sources diverged mildly: image2image-09 was recorded trigger-activated on "change needs visual confirmation"; the risk-scale model subsumes it — logged as a minor conflict.)
- **Conflicts:** apparent tension between the image2image pack's Playwright prohibition and the sanctioned agents/playwright capture pack — resolved by scope and consent (the capture pack itself carries use-when/avoid-when lists and excludes itself as a normal verification path), but an agent reading only one pack could err; see conflicts list.
- **Do-not-generalize:** no — the Playwright ban and `.next` specifics are local; the consent-enveloped-verification principle ports.

### P-agent-conduct-14: Enumerate the immutable semantic core of round-tripped artifacts and machine-enforce it
- **Statement:** When an artifact round-trips through a mutable external system, enumerate its protected semantic core (identities, bindings, routes, action references) explicitly — in the data, the exchange format, and the prose — and machine-reject any inbound mutation of it.
- **Merged from:** figma-01.
- **Sources:**
  - docs/figma/README.md § Edit Policy (primary)
  - docs/figma/figma-design-spec.json (`validation.forbidEditingFields`, `exportContract.protectedFieldPrefixes`, per-node `editPolicy`) (primary)
  - web/lib/figma-design-contract.ts (`validateFigmaPatchOperations()`) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** The identity/binding/routing metadata linking design nodes to real app behavior survives anything the external tool does; a returned patch cannot sever the design-to-code linkage.
- **Failure prevented:** An external editor silently renaming IDs or dropping action/API references so subsequent imports, lookups, and patch paths address nothing real.
- **Historical origin:** Spec tracked and validation locked 2026-05-06 (`39ad886` "Track Figma design spec under docs", `19c9690` "Lock Figma design contract validation") [documented].
- **Mechanism vs principle:** mechanism(s) observed: protected-field lists stated redundantly in three places (prose, validation block, export-contract prefixes) plus per-node flags, enforced in code and tested; principle: enumerate the immutable semantic core explicitly and machine-reject mutations — policy travels with the data, the exchange format, and the human reader independently; portability: high — any code/design, code/docs, or code/CMS round trip has a semantic core worth locking; alternatives: checksums/signatures over the protected subtree, splitting semantics from presentation into separate files, schema-level readOnly annotations; non-applicability: one-way exports never re-imported.
- **Activation model:** artifact-conditional (previously: always-active — "constitutional to the contract"; reclassified 2026-07-12 adjudication) — existence condition: an artifact round-trips through a mutable external system (the statement's own opening condition; the contract is born with the round-trip, specimen 2026-05-06). Duty trigger: the round-trip is established (enumerate the protected semantic core then); every touch of the spec is subject to it thereafter. Non-applicability already names the dormant case: one-way exports never re-imported.
- **Conflicts:** none.
- **Do-not-generalize:** no — the specific field list (`apiRef`, `actionId`, …) is domain-specific; the enumerate-and-enforce pattern ports.

### P-agent-conduct-15: Capability, access, and location knowledge are not permission
- **Statement:** Authority derives only from the contract/charter: neither a tool's ability to perform an operation nor possession of a locator (a map entry, a path, an ID) grants permission to change the target — give bridging artifacts explicit charters with negative scope, and subordinate tool capability to contract rules in the same breath that the capability is documented.
- **Scope tier:** SUPPORTING — protects how canonical maintained map artifacts may be read: charters with negative scope and "a map entry is not permission" are doc-authority invariants; the tool-capability half is generic conduct, mechanism-only (scope audit B3).
- **Merged from:** figma-04, figma-05 (merge reason: both defend the same authority-hierarchy invariant — permission flows from the contract — against the two temptation vectors observed: "the map shows me where" and "the tool lets me").
- **Sources:**
  - docs/figma/figma-code-map.md § Active Mappings ("source/model boundaries, not permission for Figma to alter protected runtime data…") (primary)
  - docs/figma/figma-code-map.json (`mappingPolicy.useFor` / `mappingPolicy.doNotUseFor`) (primary)
  - docs/figma/AGENT_GUIDE.md § Useful Figma Tool Families ("Do not let tool availability override the PromptHelper contract rules.") (primary)
  - docs/figma/exports/phase7c_local_code_mapping_pivot_2026_06_04.md (map's limited charter defined at creation) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** *Authority/map-integrity invariant, foregrounded 2026-07-12:* a maintained map or spec entry confers only what its charter grants — a map answers "where", never "may". Each bridging artifact answers exactly one question (the spec says what a node means; the map says where its implementation lives) and neither grants authority the other withholds; the authority hierarchy (contract > tools) holds even as the external tool surface grows new write capabilities.
- **Failure prevented:** Authority creep: an agent reading a code-map entry as license to modify runtime semantics at that path, or discovering a powerful new tool operation and treating "the tool can do it" as "the workflow permits it."
- **Historical origin:** The map's charter including negative scope is dated to the Phase 7C pivot (2026-06-04) [documented]; the tool-availability clause likely arrived with documentation of newly explored MCP write tools [inferred].
- **Mechanism vs principle:** mechanism(s) observed: `mappingPolicy` blocks with explicit useFor/doNotUseFor lists embedded in the machine artifact itself; a one-line subordination clause placed directly inside the tool catalogue where temptation arises; principle: give every bridging artifact an explicit charter including non-goals, and derive permission from the contract, never from the tool's feature set or from possessing a pointer; portability: high — applies to any agent with a broad tool belt or any locator artifact; alternatives: capability-scoped credentials, tool allowlists, access-control enforcement, review checklists; non-applicability: exploratory sandboxes with no contract to protect, or single-owner artifacts intentionally owning both meaning and location.
- **Activation model:** always-active.
- **Conflicts:** none.
- **Do-not-generalize:** no.

### P-agent-conduct-16: Exchange least-privilege projections across trust boundaries — never the canonical whole
- **Statement:** Across a system boundary, export only the narrow purpose-built projection the other side needs and accept back only structured patches — the canonical artifact never travels whole in either direction, so no external copy can become a shadow source of truth.
- **Scope tier:** SUPPORTING — projections-out/patches-in exists to prevent an external copy becoming a shadow source of truth, an authority-ownership invariant on a canonical maintained spec; the payload-builder machinery is engineering, mechanism-only (scope audit B3).
- **Merged from:** figma-07.
- **Sources:**
  - docs/figma/README.md § Importer Payload ("prefer the narrow import-plan payload over raw spec access"); § Exporter Payload ("Do not export full canonical specs or protected semantic metadata snapshots as part of patch output.") (primary)
  - web/lib/figma-design-contract.ts (`buildFigmaImportPlanPayload`, `buildFigmaPatchExport`) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** *Authority/map-integrity invariant, foregrounded 2026-07-12:* no external copy of the canonical maintained spec can become a shadow source of truth. External systems see only the projection they need; return traffic is patch operations only; protected metadata never rests in mutable external stores.
- **Failure prevented:** External copies of the full contract becoming shadow sources of truth; a returned full-artifact blob overwriting the canonical file wholesale.
- **Historical origin:** `2310baa` "Define Figma import plan payload" and `fdc7b22` "Define Figma patch export payload" (both 2026-05-06) [documented].
- **Mechanism vs principle:** mechanism(s) observed: dedicated builder functions plus CLI wrappers producing deterministic, file-safe payloads that intentionally exclude the sensitive blocks; principle: least-privilege data exchange — projections out, patches in; portability: high; alternatives: GraphQL-style field selection, redaction filters; non-applicability: trusted same-repo consumers reading the artifact directly ("Use the raw canonical spec only when expanding the importer contract intentionally").
- **Activation model:** artifact-conditional (previously: always-active; reclassified 2026-07-12 adjudication) — existence condition: a trust-boundary exchange of a canonical repo-owned artifact exists or is being designed (specimen builders born 2026-05-06). Duty trigger: designing or performing such an exchange (export the narrow projection; accept only structured patches); standing constitution of the exchange thereafter. Non-applicability already names the dormant case: trusted same-repo consumers.
- **Conflicts:** none.
- **Do-not-generalize:** no — `patch_operations_v1` is a local format; the projection-out/patch-in principle ports.

### P-agent-conduct-17: Never mutate the reference baseline — explore on duplicates and attest non-mutation
- **Statement:** Treat imported reference copies of a canonical contract as immutable baselines: creative or exploratory work happens on duplicates, and each work session ends by attesting that the originals were untouched.
- **Scope tier:** SUPPORTING — baseline immutability with attestation preserves the ground-truth reference that keeps the canonical spec diffable and verifiable; the duplicate-then-explore workflow is engineering, mechanism-only (scope audit B3).
- **Merged from:** figma-08.
- **Sources:**
  - docs/figma/AGENT_GUIDE.md § Current Workflow steps 2, 5–6 ("Treat imported contract frames as the semantic baseline and leave them unchanged"; "Duplicate the relevant contract frame into a new design exploration section") (primary)
  - docs/figma/AGENT_GUIDE.md § Required Agent Output item 5 (attestation that baselines are untouched) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** *Authority/map-integrity invariant, foregrounded 2026-07-12:* the ground-truth reference rendering of the canonical spec stays pristine, keeping the spec diffable and verifiable. A pristine rendering of the canonical contract survives every session, available for diffing, re-anchoring, and patch-path validation.
- **Failure prevented:** Losing the ground-truth reference; patches computed against a mutated baseline whose spec paths no longer correspond.
- **Historical origin:** Documented as workflow steps at AGENT_GUIDE creation (`aa6dbfb`, bracketed 2026-05-07→2026-06-04) [documented].
- **Mechanism vs principle:** mechanism(s) observed: duplicate-then-redesign workflow plus a required end-of-pass attestation; principle: never mutate the reference copy; work happens on clones, and non-mutation is attested, not assumed (branch-and-PR is the same idea); portability: high; alternatives: file locking, automated diffing of baseline frames, real version control on the external side; non-applicability: tools with genuine version control where the baseline is recoverable at zero cost.
- **Activation model:** trigger-activated — trigger/condition: starting a design/exploration pass against the reference copies.
- **Conflicts:** none.
- **Do-not-generalize:** no.

### P-agent-conduct-18: Gate inbound lower-trust output through machine validation, human approval, and preview — and build the tools so the safe path is the only path
- **Statement:** Never apply output from a lower-trust system directly to canon: pass it through machine validity checks (rejecting protected-core changes), human judgment on a reviewable rendering, and a preview stage — and keep the apply tooling structurally pure (writes to stdout/`--out`, never in place) so the gate cannot be bypassed.
- **Merged from:** figma-10.
- **Sources:**
  - docs/figma/AGENT_GUIDE.md § Review Gate ("Do not apply Figma output directly to PromptHelper." + five-step gate) (primary)
  - docs/figma/README.md § Patch Apply (helpers "do not write figma-design-spec.json, call Figma, or update React/Tailwind implementation files") (primary)
  - web/scripts/figma-validate-patch-export.mjs; figma-apply-patch-export.mjs `--out` (primary)
  - git: `19c9690` validation locked 2026-05-06; `42b5c0d` "Sync Figma design spec from approved patch" 2026-05-07 (gate exercised) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Only validated, human-approved, previewed patches ever change the canonical contract; spec-to-implementation sync remains an intentional act.
- **Failure prevented:** Automated propagation of semantically corrupt or visually unapproved external edits into the canonical contract and then into code.
- **Historical origin:** Validation locked 2026-05-06 (`19c9690`); the gated pathway exercised the next day (`42b5c0d`, 2026-05-07) [documented].
- **Mechanism vs principle:** mechanism(s) observed: pure validate/apply helpers plus CLI wrappers that never write in place; a five-step gate (validate → reject protected semantics → human PNG approval → preview via `--out` → manual sync "unless a deterministic mapper exists"); principle: inbound changes from a lower-trust system pass a machine check, a human check, and a preview before touching canon — and the tooling is built so the safe path is the only path; portability: high; alternatives: CI-gated PRs, staging environments; non-applicability: when the external editor is inside the same trust boundary as the repo.
- **Activation model:** trigger-activated — trigger/condition: a patch/export from the lower-trust system arrives for review.
- **Conflicts:** none. Cross-reference: enforces P-agent-conduct-14's protected core at application time.
- **Do-not-generalize:** no.

### P-agent-conduct-19: Spend metered external budgets frugally; surface exhaustion instead of absorbing it
> **EXCLUDED FROM PORTABLE SCOPE (2026-07-12 adjudication)** — API-quota spending policy; the report-degradation residue is owned by the completion-gate principle (P-change-propagation-08). See inventory/EXCLUDED.md.
- **Statement:** When an agent's tooling is metered, encode a spending policy in the operating guide: reuse prior sessions' outputs as cache, batch and target expensive calls, avoid repeat exploration, and stop and report when rate limits appear rather than silently degrading.
- **Merged from:** figma-20.
- **Sources:**
  - docs/figma/AGENT_GUIDE.md § Figma MCP Call Budget ("Use calls sparingly… Reuse known node IDs from prior reports. Batch reads when possible. Stop and report if rate limits appear.") (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Scarce external API budget is preserved for the targeted task; quota exhaustion becomes a report, not silent degradation.
- **Failure prevented:** Exhausting per-day/per-minute quotas on exploration, leaving no budget for the actual work; agents thrashing invisibly against rate limits.
- **Historical origin:** The guide narrates the motivating experience (free tier "too restrictive for this loop"; upgraded target "15 read calls per minute") but the narrative is undated and no phase report repeats it [inferred].
- **Mechanism vs principle:** mechanism(s) observed: a call-budget section naming expensive operations, frugality tactics, cache-reuse habits, and a stop-and-report escalation rule; principle: metered tooling gets a documented spending policy, a cache-reuse habit, and an escalation path for exhaustion; portability: high — any rate-limited API agent workflow; alternatives: client-side rate limiters, budget counters in the harness; non-applicability: unmetered local tooling.
- **Activation model:** trigger-activated — trigger/condition: any session using the metered external tools; the stop-and-report clause fires when limits appear.
- **Conflicts:** none.
- **Do-not-generalize:** no — the numeric budgets are vendor/plan ephemera (the guide itself says so); the frugality-plus-escalation pattern ports.

### P-agent-conduct-20: Maintenance operations on historical data default to dry-run, back up before mutating, and refuse out-of-ownership targets
- **Statement:** Any tool that repairs or migrates historical records previews by default, requires an explicit apply flag, takes automatic backups before rewriting, and reports-but-never-touches data outside its declared ownership.
- **Scope tier:** SUPPORTING — safety envelope on framework-mandated maintenance passes over records and archives (P-change-propagation-10, P-provenance-records-20): dry-run + backup + declared ownership exists because the framework's own maintenance mandates would otherwise induce harm (scope audit B4).
- **Merged from:** domain-14.
- **Sources:**
  - PORTABILITY.md § Stored History Path Normalization ("dry-run by default… `--apply`… backs up `runs/queue.db` and changed `runs/**/*.json` under `state_backups/`… external media paths outside the repo are reported and left unchanged") (primary)
  - scripts/normalize_stored_history_paths.py (verified present) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Historical state repair cannot destroy the only copy of history: preview first, back up second, mutate third; out-of-contract paths are reported, never touched.
- **Failure prevented:** Irreversible corruption of run history during migration; silent rewriting of external paths the tool doesn't own.
- **Historical origin:** Likely tied to `9a913b1` "Harden portable path persistence" (2026-05-09) [inferred].
- **Mechanism vs principle:** mechanism(s) observed: `--apply` gating, automatic `state_backups/` copies, report-and-skip for external paths; principle: maintenance operations on records default to non-destructive preview, take backups before mutation, and stay inside declared ownership; portability: high; alternatives: transactional migrations, snapshot-before-migrate policies; non-applicability: regenerable data where loss is cheap.
- **Activation model:** trigger-activated — trigger/condition: historical state is being repaired/migrated (here: `runs/` state imported into a different checkout path).
- **Conflicts:** none.
- **Do-not-generalize:** no.

### P-agent-conduct-21: Pre-gate trust-boundary expansion on named prerequisites, recorded where the boundary is documented
- **Statement:** State a risky component's current security posture bluntly (including its actual reach and surprising defaults), prohibit expansion of exposure until named prerequisites exist, and record those unlock conditions in the same document that owns the boundary — cross-linked to the recorded future plan.
- **Scope tier:** SUPPORTING — survives as a documentation pattern: blunt posture statement + prohibition + named unlock prerequisites recorded in the owning doc, cross-linked to the recorded plan — kin to the P-provenance-records-10/-12 prohibition/retirement-condition family (scope audit B4).
- **Merged from:** domain-17.
- **Sources:**
  - services/api-gateway/README.md § Security and trust boundary ("Do **not** bind non-loopback interfaces or expose it on a tailnet until authentication and remote file upload/download exist (see 'Future')"; WSL2 loopback-reach nuance) (primary)
  - services/api-gateway/README.md § Future (recorded, not yet implemented — "all prerequisites for Tailscale exposure") (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** The current posture (unauthenticated, loopback-only, high-privilege caller trust) is stated precisely, and the conditions under which it may change are enumerated so the unlock condition survives personnel and context changes.
- **Failure prevented:** Someone exposing an unauthenticated, token-spending, arbitrary-file-access service to a network because the docs undersold the risk or never said when exposure becomes acceptable.
- **Historical origin:** Section present from service creation and hardened the same day from review findings (`d48e9e5` → `890379c`, both 2026-07-09) [documented].
- **Mechanism vs principle:** mechanism(s) observed: a security-boundary section pairing a hard prohibition with named unlock prerequisites and a pointer into the labeled Future section; principle: risky capability expansions are pre-gated in documentation — "not until X and Y exist" — with the boundary's actual reach stated, including surprising defaults; portability: high; alternatives: feature flags with enforced prerequisites, deployment policy checks; non-applicability: services already behind platform-level auth.
- **Activation model:** trigger-activated — trigger/condition: a proposal or temptation to expand the service's exposure beyond its declared reach.
- **Conflicts:** none.
- **Do-not-generalize:** no — the WSL2 loopback-forwarding nuance is machine-topology-specific; the pre-gated-expansion principle ports.

### P-agent-conduct-22: [Retired in specimen 2026-07-12] Stateless-executor bootstrap loop — read state, act small, write back, report
- **Statement:** The lesson: a bootstrap protocol for memoryless executors is epoch-scoped scaffolding — plan its retirement from the start, and retire it when owner docs and code become the durable state representation. While that epoch lasts, give the executors an explicit protocol with named artifacts for each role: read the state record first, read the spec, execute one bounded step only, write the state record back, and report.
- **Pre-reword statement (2026-07-12 adjudication, consistency audit Finding 2):** When memoryless executors drive a phase-planned build-out, give them an explicit protocol with named artifacts for each role: read the state record first, read the spec, execute one bounded step only, write the state record back, and report — and retire the protocol when owner docs and code become the durable state representation. (Reworded so the statement leads with the lesson, matching the index's lessons-not-rules convention.)
- **Scope tier:** SUPPORTING — retained as the retirement lesson only: the mission value is the metabolism arc (an entry protocol that died when the codebase became the durable state), never the stateless-executor loop itself; the record's do-not-generalize flag already says exactly this (scope audit B5).
- **Merged from:** root-14.
- **Sources:**
  - archive/AGENT_HANDOFF_archive_2026-07-12.md § Operating Protocol (MUST FOLLOW) (primary, archived)
  - git history: present from initial commit `ab903be` 2026-01-14; only 4 commits ever, essentially static since January; retired to a dated stub + verbatim archive 2026-07-12 (uncommitted working-tree state at extraction) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** (While active) a memoryless agent always resumes from current recorded state, executes a bounded increment, and leaves the state record updated — sessions compose into linear progress.
- **Failure prevented:** A stateless agent redoing completed phases, doing multiple steps and outrunning verification, or finishing work without writing back, leaving the next session blind.
- **Historical origin:** In AGENT_HANDOFF.md from initial commit (2026-01-14, `ab903be`), designed for "stateless contractor" CLI agents with "no memory between sessions"; retired 2026-07-12 ("phase and logging instructions are superseded") via redirect stub plus verbatim dated archive. Successor mapping: reading-order steps replaced by AGENTS.md authority/reading order (another group's principles); the durable-state idea survives mechanized as the phase ledger (P-agent-conduct-10) and the bounded-increment idea as single-phase gating (P-agent-conduct-06) — the succession is [inferred]; the retirement event itself is [documented].
- **Lineage note (2026-07-12 adjudication):** P-agent-conduct-06 (the mechanized bounded-increment descendant) is excluded from portable scope as generic WIP-limit change management; the bounded-increment lesson of the retired protocol ("do ONE step only", one reviewable unit in flight) therefore lives here, inside this record's lesson text, as its sole in-scope home — succession noted as [inferred], per the origin line above.
- **Mechanism vs principle:** mechanism(s) observed: a MUST-FOLLOW numbered protocol naming one state file (unchecked phase = mandatory task), one spec file, a one-step scope cap, and a mandatory log write; principle: stateless executors need an explicit read-state → act-small → write-state loop with named files per role — and the protocol is epoch-scoped, dying when the codebase itself becomes the durable state; portability: high for the loop shape, low for the specific files; alternatives: issue trackers as the state store, checkpoint files, orchestrator-managed task queues (this repo later built exactly that); non-applicability: agents with durable memory, or mature codebases where "current state" is the code — precisely the condition that retired this rule.
- **Activation model:** phase-dependent — trigger/condition: build-out phase driven by a phase checklist with memoryless executors; superseded when phases completed and authority moved to owner docs plus routing.
- **Conflicts:** superseded-by-successor (resolved): the retired protocol's instructions (treat unchecked phases as mandatory; append to the session log) directly conflicted with the current authority model by retirement time; resolved by the 2026-07-12 stub-and-archive retirement. See conflicts list.
- **Do-not-generalize:** yes — the protocol is entangled with a specific 2026-era agent topology (stateless CLI contractors executing a fixed phase plan) that the origin project itself outgrew and formally retired; only the underlying loop principle should port, and it already ports in mechanized form via P-agent-conduct-06 and P-agent-conduct-10. Carrying the manual protocol forward would recommend a practice whose decay curve (frozen LOCKED decisions, bloating session log) is documented in the specimen.

### P-agent-conduct-23: Scratch and planning artifacts stay out of version history
- **Statement:** Declare which artifacts are ephemeral (plans, todos, orchestration notes), give them a designated home outside version control, and defend that boundary at every gate — the writer does not stage them, the reviewer refuses to approve them, and machine config forbids them — unless the user explicitly directs otherwise for reviewed, named files.
- **Merged from:** integration-24.
- **Sources:**
  - agents/phase-gate-orchestrator/SKILL.md § Headless Mode ("`/todos/` is scratch/untracked by intent; do not add, stage, approve, or commit it unless the user explicitly allows it and the exact files are reviewed.") (primary)
  - agents/phase-gate-orchestrator/SKILL.md § Reviewing Executor Work ("Do not approve committing planning notes, ignored todo files, or orchestration artifacts unless the user explicitly asks.") (primary)
  - agents/phase-gate-orchestrator/references/kickoff-template.md § Hard rules (primary)
  - agents/phase-gate-orchestrator/references/headless-plan-template.json (`todos_policy`, `forbidden_paths`) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no (the closest secondary line, UPKEEP_ATLAS.md line 228, is a different rule about not *trusting* scratch content, not about committing it — deliberately not counted as corroboration)
- **Invariant protected:** Version history contains only intentional work product; scratch layers have a deliberate untracked home ("untracked by intent") and never leak into commits or reviews as if they were maintained docs.
- **Failure prevented:** Planning noise entering history; future readers mistaking orchestration debris for maintained documentation; commit diffs polluted with todo churn.
- **Historical origin:** Documented in the headless-era documentation (May 2026 commits); the "by intent" phrasing shows the untracked status is a design decision, not an oversight. Independently, git archaeology records the class-level decision predating the skill: `fa1b615` 2026-04-23 "Stop tracking local todo notes" deleted 10 `todos/*.md` from tracking. [documented]
- **Mechanism vs principle:** mechanism(s) observed: a named scratch directory kept in `forbidden_paths` by default, plus prompt-level hard rules and reviewer-level refusal — the boundary is defended at writer, reviewer, and machine layers simultaneously; principle: declare which artifacts are ephemeral, house them outside version control, and enforce the boundary at every gate; portability: high; alternatives: .gitignore conventions, separate scratch branches or repos; non-applicability: teams that deliberately version planning artifacts as first-class records.
- **Activation model:** always-active.
- **Conflicts:** none.
- **Do-not-generalize:** no — the `/todos/` path name is local; the declared-ephemera boundary ports.

---

## Group notes

**Merge decisions worth recording.**
- **gov-17 is a composite secondary rule split across three principles.** Its dirty-worktree clauses anchor P-01, its no-commit clause corroborates P-03, and its doc-task/code-task scope wall corroborates P-02. It appears in the mergedRuleIds of P-01, P-02, and P-03 deliberately; the assembler should not deduplicate it back to a single principle — each clause independently upgrades a primary principle to net class "both."
- **The three-way handoff-contract merge (P-11)** joins oraclegov-19, integration-22, and figma-09 from three independently built subsystems. The independence is the strength of the merge, but one facet is unique to the oracle instance: negotiated verification tiers (caller declares the level, responder honors it). If the assembler wants that facet preserved as its own principle, it splits cleanly from the template-completeness core.
- **The Figma trust pipeline was deliberately NOT collapsed** into one mega-principle. figma-01/07/08/10 (P-14/16/17/18) each protect a distinct invariant (semantic-core integrity; least-privilege exchange; baseline immutability; gated application) with distinct enforcement sites; figma-04+05 (P-15) were merged because both defend the identical authority invariant against two temptation vectors.
- **oraclegov-16 + 17 merged (P-02):** the mode-transition prohibition and the write-scope ladder are one contract; the CHANNEL request template's `Editable scope` field is the joint mechanism.
- **root-14 kept as its own retired principle (P-22)** rather than merged into P-06/P-10, because the succession is inferred, not stated, and the rule-death evidence (the specimen retiring its own protocol) is itself high-value data for the framework. It is the group's only doNotGeneralize: true.

**Weak spots the assembler should double-check.**
- **P-08 (explicit invocation) rests on a practice of undetermined deliberateness.** Archaeology could not establish whether `allow_implicit_invocation: false` is policy or a March-2026 convention that drifted; the phase-gate launcher's missing policy block is unexplained. Treat this principle as observed-pattern, not doctrine.
- **P-13's Playwright tension:** agents/image2image-json bans Playwright "unless explicitly requested" while agents/playwright is a sanctioned capture pack. Read together they are consistent (consent + scope restriction), but the two packs do not cite each other on this point; an agent loading only one gets half the policy.
- **P-19 (metered budget)** rests on a single undated narrative section in one guide — the thinnest evidence base in this group.
- **P-20's origin is inferred** from a commit subject; the dry-run/backup mechanics themselves are verified in the script.
- **Secondary corroboration in this group is thin by design:** the 2026-07-12 synthesis layer barely covers gated workflows (it references the phase-gate and feature-integration skills mostly as index entries). Only P-01, P-02, and P-03 earn "both." Everything else stands or falls on primary evidence — which in this group is unusually strong (templates, plan JSON, launcher configs, validation code, and dated commits all verified real by extractors).
- **Enforcement asymmetry worth carrying into the framework:** this group contains both ends of the enforcement spectrum — machine-enforced conduct (P-05 fingerprints, P-14 validation code, P-18 pure tooling) and prose-only conduct (P-13 consent gates, P-19 budget). P-12 is the group's own meta-rule about that distinction and should probably rank high in any generalized framework.

**Conflicts (full detail; summarized in returned JSON).**
1. **Launcher invocation-policy asymmetry (integration-27).** feature-integration and oracle launchers set `allow_implicit_invocation: false` from creation; the phase-gate launcher (created 2026-05-03, revised twice) has no policy block. Authority/freshness: all primary config; no document discusses invocation policy anywhere. Shared invariant: deliberate activation of heavyweight protocols. Local conflict (harness-specific), undetermined deliberate-vs-drift.
2. **Activation-model disagreement on worktree protection (gov-17 vs integration-14).** Secondary (AGENTS.md, 2026-07-12) frames it always-active; primary extraction recorded trigger-activated. Chose always-active: the primary mechanisms (baseline recording per run, hard rule in every kickoff) are standing, with the stop/block as triggered response. Universal in form (any project pairing a standing posture with a triggered remedy will hit this ambiguity), trivial in consequence.
3. **Activation-model divergence inside the P-13 merge.** oraclecontent-18 and services-17 are risk-scale-dependent; image2image-09 was trigger-activated. Risk-scale kept (better-evidenced across two of three sources; the trigger is an instance of the condition). Universal, minor.
4. **Playwright prohibition vs sanctioned capture pack (image2image-09 vs agents/playwright).** Both primary, both current; resolved by scope/consent when read together, but neither doc cross-references the other's stance. Shared invariant: browser automation in the shared environment only by explicit intent. Local conflict.
5. **Retired bootstrap protocol vs current authority model (root-14).** The archived AGENT_HANDOFF protocol (MUST FOLLOW, from 2026-01-14, last committed 2026-05-30) instructed behavior (phase-checklist-as-task-queue, session-log write-back) that contradicted the owner-doc authority model by mid-2026; the emphatic markers outlived their truth. Resolved by the documented 2026-07-12 stub-and-archive retirement. Local as an event; the underlying lesson (rhetorical intensity ≠ freshness; locks need expiry) is universal and belongs to the root/gov groups' records as well.
