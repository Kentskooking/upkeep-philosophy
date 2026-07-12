# Extraction: image2image-json specialist pack

- **Cluster key:** image2image-json
- **Title:** Specialist pack: image2image-json
- **Files covered:**
  - /home/kentskooking/projects/prompthelper-local/agents/image2image-json/README.md
  - /home/kentskooking/projects/prompthelper-local/agents/image2image-json/IMAGE2IMAGE_JSON_AGENT_GUIDE.md
  - /home/kentskooking/projects/prompthelper-local/agents/image2image-json/IMAGE2IMAGE_JSON_BRANCH_CONTEXT_REFERENCE.md
  - /home/kentskooking/projects/prompthelper-local/agents/image2image-json/IMAGE2IMAGE_JSON_CANDIDATE_SCORING_REFERENCE.md
  - /home/kentskooking/projects/prompthelper-local/agents/image2image-json/IMAGE2IMAGE_JSON_REGION_CLIP_EVAL.md
- **Extraction date:** 2026-07-12
- **Verification performed:** all code files, test files, scripts, and the `prompthelper-job-lookup` agent referenced by the pack exist on disk (checked read-only). Spot-check of `web/lib/image2image-json-policy.ts` and `run.ts` confirms documented defaults (max candidateRuns = 10, base branch defaults, divergent wrapper defaults, 2200-char runtime context cap) match live code. `git log --oneline --follow` on README.md: 3 commits — `693a128 Add Image2ImageJson agent pack`, `5a73b8e Add region CLIP routing observability`, `30cf004 Document image JSON region routing policy`.
- **Source-class note:** every file in this cluster is a specialist agent instruction document (primary). Cross-checking against the secondary synthesis layer (AGENTS.md, UPKEEP_ATLAS.md, AGENT_DOCUMENTATION_UPKEEP_REPORT.md) was outside this cluster's file list, so no rule here is marked `both`; a later merge pass may upgrade classes.

---

### RULE image2image-01: Pack README declares genre and non-goals

1. **Rule as written:** "This directory is intentionally agent-oriented. It is not a product spec and not a changelog." — /home/kentskooking/projects/prompthelper-local/agents/image2image-json/README.md § opening block (also "Start here if you are onboarding to Image2ImageJson work in this repository.")
2. **Source class:** primary
3. **Invariant protected:** each document set has one declared purpose and audience, so agents know what claims the docs are (and are not) authoritative for.
4. **Failure prevented:** agents treating operational orientation docs as a product spec (deriving requirements from them) or as a changelog (expecting completeness of history), and contributors bloating the pack with content that belongs elsewhere.
5. **Historical origin:** pack created in commit `693a128 "Add Image2ImageJson agent pack"` with the scope statement present from the file's first tracked version per --follow history. [corroborated]
6. **Mechanism vs principle:** mechanism: a "Start here" README whose first paragraph states audience (fresh agents), goal (safe edits, debugging without re-deriving architecture), and explicit non-goals; principle: documentation declares its genre and authority boundary up front so readers calibrate trust and contributors resist scope creep; portability: high — any doc set benefits from an explicit is/is-not statement; alternatives: doc-type frontmatter/metadata tags, a repo-wide doc taxonomy page, naming conventions (e.g. `*_GUIDE` vs `*_SPEC`); non-applicability: single-doc projects or docs whose genre is unambiguous from context.
7. **Activation model:** always-active — the declaration governs every read and every edit of the pack.
8. **Conflicts:** mild internal tension with the README's own "Recent operational changes" list (see image2image-06): a doc that says "not a changelog" nevertheless maintains a recent-changes section. Resolvable — the section is orientation for fresh agents, not exhaustive history — but the boundary is undated and could drift into changelog duty.

### RULE image2image-02: Conditional reading order routed by task type

1. **Rule as written:** "Use this reading order: 1. IMAGE2IMAGE_JSON_AGENT_GUIDE.md 2. ...CANDIDATE_SCORING_REFERENCE.md if the task involves `useClip`, `candidateRuns`, result slots... 4. ...REGION_CLIP_EVAL.md before changing region routing..." — /home/kentskooking/projects/prompthelper-local/agents/image2image-json/README.md § reading order; reinforced in the guide ("If the task is specifically about candidate scoring... also read [reference]") § Purpose, and in each reference's § Scope ("Use it when the task mentions: ...").
2. **Source class:** primary
3. **Invariant protected:** an agent's context is loaded in dependency order — shared mental model first, deep reference only when the task's observable keywords fire — so agents neither miss prerequisites nor drown in irrelevant depth.
4. **Failure prevented:** agents editing scoring or branch wiring without the shared mental model (unsafe edits), or reading four deep references for a trivial task (context waste); agents unaware a reference exists for their exact task.
5. **Historical origin:** present since pack creation (`693a128`); the routing conditions match the request-field vocabulary of the code, suggesting they were written from the implementation. [corroborated]
6. **Mechanism vs principle:** mechanism: numbered reading order in the README with per-item trigger keyword lists, mirrored by "Scope / Use it when the task mentions" headers inside each reference and "also read X if" cross-links in the guide; principle: onboarding paths are explicit, ordered, and conditionally branched on task signals rather than "read everything"; portability: high — any multi-doc pack can carry a routed reading order; alternatives: a routing table/index doc, doc frontmatter with trigger tags consumed by tooling, an agent-router prompt; non-applicability: packs of one or two short docs where ordering is trivial.
7. **Activation model:** trigger-activated — trigger/condition: a fresh agent picks up a task in the subsystem; the branch steps fire on named task keywords (`useClip`, `candidateRuns`, branch toggles, region routing, etc.).
8. **Conflicts:** none

### RULE image2image-03: Docs carry maintained pointer maps into authoritative code

1. **Rule as written:** [paraphrase] Every doc opens with a categorized map of absolute links to the implementation files it describes ("Quick orientation", "Primary Files", "Core Files"), so agents verify in code instead of re-deriving architecture. — README.md § Quick orientation; IMAGE2IMAGE_JSON_AGENT_GUIDE.md § Primary Files; BRANCH_CONTEXT_REFERENCE.md § Core Files; CANDIDATE_SCORING_REFERENCE.md § Scope.
2. **Source class:** primary
3. **Invariant protected:** every behavioral claim in the docs is one hop from the code that makes it true; the code, not the doc, is the final authority.
4. **Failure prevented:** agents re-deriving the architecture from a 1000-line runner (the README names this failure explicitly), or trusting a stale prose claim because the path to verify it is unknown.
5. **Historical origin:** present since pack creation (`693a128`). Verified 2026-07-12: all 17 sampled referenced files/tests/scripts exist on disk. [corroborated]
6. **Mechanism vs principle:** mechanism: categorized link lists (runner/orchestration, queue routing, frontend request shaping, result UI, prompts, related oracle notes) at the top of each doc; principle: operational docs are grounded by an explicit, categorized doc-to-code map so freshness is checkable and drift is detectable by dead links; portability: high; alternatives: code-owners-style manifests, generated cross-reference indexes, inline "see `path`" citations per claim; non-applicability: docs about process rather than code, or repos small enough that file discovery is instant.
7. **Activation model:** always-active — the maps must stay valid for the docs to serve their purpose at all.
8. **Conflicts:** none

### RULE image2image-04: Current defaults and limits are documented, including deliberate divergences

1. **Rule as written:** "Current defaults and limits: default `candidateRuns = 1` ... maximum `candidateRuns = 10` ..." — README.md § Current defaults and limits; "There are two important default sets. ... do not change one default set assuming it updates the other" — BRANCH_CONTEXT_REFERENCE.md § Default Policy Split (rationale given: "older callers may omit branch flags, so wrapper defaults preserve historical behavior").
2. **Source class:** primary
3. **Invariant protected:** the documented default/limit values equal the values in policy code, and every place defaults fork (base vs wrapper first-stage) is recorded with its backward-compatibility rationale.
4. **Failure prevented:** misdiagnosis of runs (agent assumes a branch was off when the default is on), and half-edits where one default set is changed on the false assumption that it is the only one.
5. **Historical origin:** default-split rationale explicitly recorded as backward compatibility for older callers; section present since pack creation. [documented for the rationale; corroborated for the practice]
6. **Mechanism vs principle:** mechanism: a "Current defaults and limits" block in the README plus a "Default Policy Split" section enumerating both default sets side by side; principle: volatile configuration truth (defaults, limits, forks in default policy) is documented as current state with rationale, and divergent default sets are named as independent so edits treat them independently; portability: high — every configurable system has defaults that docs silently let rot; alternatives: generating the defaults table from code, tests that diff doc values against policy constants, single-source constants files linked instead of restated; non-applicability: when defaults are generated into docs automatically, the manual practice is redundant.
7. **Activation model:** trigger-activated — trigger/condition: a default, limit, or default-policy fork changes in code (doc must follow); read-side, fires whenever an agent reasons about why a run behaved as it did.
8. **Conflicts:** none. Verified 2026-07-12: sampled documented values (max 10 candidate runs; base defaults incl. `useIntrinsicLighting: true`, `useSegmentationContext: false`; wrapper `useSegmentationContext: true`; cap 2200) match `web/lib/image2image-json-policy.ts` and `run.ts` — the practice is live, not aspirational.

**Git flag:** Have the "Current defaults and limits" values been updated in the same commits that changed the corresponding policy constants, or do doc updates lag code changes (i.e., is the sync habit reliable or was it a one-time snapshot)?

### RULE image2image-05: Volatile values get a live source-of-truth pointer, not a recorded constant

1. **Rule as written:** "use local vLLM `/model` as the source of truth for the active served model. Older Qwen vLLM model names can still appear as compatibility fallback constants... but should not be treated as the live default." — IMAGE2IMAGE_JSON_AGENT_GUIDE.md § Candidate Methods / vLLM Model.
2. **Source class:** primary
3. **Invariant protected:** agents resolve values that change outside the repo's commit cadence (the locally served model) by querying the live system, never by trusting doc text or stale code constants.
4. **Failure prevented:** debugging against the wrong model identity because a doc or a leftover fallback constant named a previously served model.
5. **Historical origin:** the warning's shape (old Qwen names lingering as fallback constants after a Gemma profile became current) implies it was written after exactly that confusion occurred at least once. [inferred]
6. **Mechanism vs principle:** mechanism: doc names a runtime endpoint (`/model`) as authoritative and explicitly demotes both itself and in-code constants; principle: for values more volatile than the doc's update cadence, document the query that yields the truth instead of the truth itself, and explicitly mark known-stale echoes; portability: high — applies to service versions, deployed configs, feature-flag states everywhere; alternatives: dashboards, generated status pages, startup assertions that log the live value; non-applicability: values pinned by the repo itself, where the constant is the truth.
7. **Activation model:** risk-scale-dependent — condition: the value's volatility exceeds the documentation update cadence (externally-served model can change without a repo commit).
8. **Conflicts:** none (the rule itself manages the conflict between live truth and lingering constants by ranking them).

### RULE image2image-06: Recent-changes and commit-provenance sections anchor doc claims to history

1. **Rule as written:** "Recent Image2ImageJson behavior from the 2026-04-29 session: `268ca46` Add Image2ImageJson live result slots ... Use these commits as provenance when reviewing why result slots and adaptive package scoring exist." — IMAGE2IMAGE_JSON_AGENT_GUIDE.md § Recent Relevant Commits; also README.md § Recent operational changes (undated bullet list of behavior shifts).
2. **Source class:** primary
3. **Invariant protected:** agents can distinguish "recently changed, intentional" behavior from bugs, and can trace why a mechanism exists to specific dated commits without archaeology.
4. **Failure prevented:** an agent "fixing" a recent deliberate change back to old behavior, or wasting time reconstructing rationale that five named commits already carry.
5. **Historical origin:** commits attributed to a named work session ("the 2026-04-29 session"), matching the dated oracle note RECENT_SESSION_DECISIONS_2026_04_29.md (verified to exist); README history shows the pack was updated in step with region-routing behavior commits. [corroborated]
6. **Mechanism vs principle:** mechanism: a "Recent Relevant Commits" list with hashes + one-line subjects tied to a session date, and a README "Recent operational changes" bullet list; principle: docs carry a bounded recency layer — what changed lately and which commits are provenance — so intent survives between sessions; portability: high, though the lists need pruning discipline; alternatives: CHANGELOG conventions, ADRs, git trailers, linking to dated session-decision notes; non-applicability: projects with a single continuous maintainer or rigorous ADR practice where this duplicates existing provenance.
7. **Activation model:** trigger-activated — trigger/condition: a work session lands behavior-changing commits in the subsystem.
8. **Conflicts:** mild tension with the README's "not a changelog" self-declaration (image2image-01); also the README recency list is undated while the guide's commit list is dated — two freshness conventions inside one pack.

**Git flag:** Do the five cited hashes (`268ca46`, `e25a859`, `7eab6b7`, `9bcb464`, `cd7f5e2`) exist and date to 2026-04-29 as claimed, and were the "Recent operational changes" bullets ever pruned/rotated in later commits or do they only accrete?

### RULE image2image-07: Deliberate behavior reversals record a rollback reference (commit + restore path)

1. **Rule as written:** "rollback reference: blanked schema-fill template values were introduced in `e45566f` (`Blank schema-fill template values for candidate prompts`, 2026-03-21); restore that `blankSchemaTemplateValues(...)` path to switch back" — IMAGE2IMAGE_JSON_CANDIDATE_SCORING_REFERENCE.md § vLLM Candidate Model; near-identical text in AGENT_GUIDE.md § Candidate Methods / vLLM Model.
2. **Source class:** primary
3. **Invariant protected:** when a behavior is deliberately removed or inverted, the exact prior mechanism (commit hash, subject, date, function name) stays reachable so the decision is cheaply reversible and recognizably intentional.
4. **Failure prevented:** an agent seeing un-blanked schema-fill values and treating them as a regression to re-fix; or, if reversal is genuinely needed, re-implementing `blankSchemaTemplateValues` from scratch instead of restoring it.
5. **Historical origin:** the referenced commit is dated 2026-03-21 in the doc itself; the no-blanking present state implies a later reversal whose doc trace is this note. [documented for the cited commit; inferred for the reversal sequence]
6. **Mechanism vs principle:** mechanism: an inline "rollback reference" naming commit hash, commit subject, date, and the function to restore; principle: reversible-decision bookkeeping — docs mark deliberately abandoned behavior with a pointer sufficient to restore it, converting "is this a bug?" into "this was decided, here is the undo handle"; portability: high; alternatives: ADR "superseded-by" chains, feature flags kept dormant, revert-ready branches; non-applicability: trivially re-derivable behavior or code covered by an ADR system that already tracks supersession.
7. **Activation model:** trigger-activated — trigger/condition: a deliberate removal/inversion of behavior that a future maintainer might plausibly want back or mistake for a bug.
8. **Conflicts:** none

**Git flag:** Confirm `e45566f` exists with the stated subject/date, and identify the later commit that removed the `blankSchemaTemplateValues(...)` call — was the rollback note added in that same commit (discipline) or retrofitted later (repair)?

### RULE image2image-08: Evidence-first investigation in a prescribed order before touching code

1. **Rule as written:** "For job questions, start with `prompthelper-job-lookup`. For scoring questions, inspect artifacts before editing code." — README.md § Agent posture; elaborated as ordered checklists: AGENT_GUIDE.md § Debugging Checklist (10 steps starting from `jobs.request_json`) and § Suggested Agent Workflow ("1. Run `git status --short...`"), CANDIDATE_SCORING_REFERENCE.md § Debugging Order For Scoring Regressions ("Use this order before changing code" — 12 steps), BRANCH_CONTEXT_REFERENCE.md § Debugging Branch Regressions (8 steps + fast-diagnosis table).
2. **Source class:** primary
3. **Invariant protected:** diagnosis proceeds from persisted evidence (request records, run-folder artifacts, score reports) in a fixed request→artifact→code order, so conclusions rest on what actually ran, not on assumptions about what should have run.
4. **Failure prevented:** wrong-layer fixes — e.g., "fixing" schema-fill code when candidate-1 truncation was the cause, or blaming CLIPSeg overflow without artifact evidence ("Identical candidate scores alone are not evidence of CLIPSeg overflow"); also editing without knowing working-tree state.
5. **Historical origin:** the fast-diagnosis tables enumerate specific past confusions (wrapper defaults vs direct defaults, cap not covering whole prompt, identical scores misread as overflow), strongly suggesting each row memorializes a real past misdiagnosis. [inferred]
6. **Mechanism vs principle:** mechanism: numbered debugging orders per document, symptom→explanation→first-artifact tables, and a dedicated job-lookup skill as the entry tool; principle: debugging procedures are written as ordered evidence walks (cheapest, most-authoritative evidence first; code reading last; code editing after that), and common misdiagnoses are codified as tables; portability: high; alternatives: runbooks, triage flowcharts, observability dashboards encoding the same order; non-applicability: systems that persist no artifacts, where code reading is the only evidence.
7. **Activation model:** trigger-activated — trigger/condition: a run/job "looks wrong" or a regression is suspected (an investigation begins).
8. **Conflicts:** none

### RULE image2image-09: No unauthorized browser automation; visual claims verified by the user

1. **Rule as written:** "For UI visual confirmation, do not use Playwright in this repo unless explicitly requested; ask for user screenshots or live-job confirmation." — README.md § Agent posture; repeated in AGENT_GUIDE.md § Suggested Agent Workflow / For UI work ("Use code-level tests and ask the user for screenshots...").
2. **Source class:** primary
3. **Invariant protected:** visual-behavior claims are validated by a human-observed rendering or code-level tests — agents do not silently spin up browser automation in this repo.
4. **Failure prevented:** agents launching Playwright against a live local stack (side effects, queue jobs, cost, flaky signal) and asserting UI correctness from an unauthorized, possibly unrepresentative harness.
5. **Historical origin:** unknown — the repeated, emphatic phrasing suggests a past incident, but no incident is cited. [unknown]
6. **Mechanism vs principle:** mechanism: an explicit tool prohibition plus a substitute verification channel (user screenshots, live-job confirmation, code-level tests); principle: agent docs enumerate which verification tools are permitted per surface and route the rest through human confirmation — verification honesty over verification theater; portability: medium — the specific tool ban is local, but "declare permitted verification channels per surface" generalizes; alternatives: sandboxed visual-test environments, screenshot-diff CI, an allowlist in agent config rather than prose; non-applicability: repos with a sanctioned, isolated E2E harness where automation is the intended verification channel.
7. **Activation model:** trigger-activated — trigger/condition: a change needs visual/UI confirmation.
8. **Conflicts:** none

### RULE image2image-10: Cross-layer wiring checklist — never patch only the runner

1. **Rule as written:** "When adding or changing a branch control, check all of these: 1. Form state/defaults. 2. Workflow reset behavior. 3. Zod schema. ... 11. Focused tests. Do not only patch the runner." — BRANCH_CONTEXT_REFERENCE.md § Request Wiring Checklist; same rule in README.md § Agent posture ("expect to touch request schema, form/request builder, backend request type, runner logic, and tests") and AGENT_GUIDE.md § Common Pitfalls / Editing Branch Controls Without Request-Builder Changes ("Do not only update `run.ts`.").
2. **Source class:** primary
3. **Invariant protected:** every request field/control stays consistently represented across all layers it traverses (form defaults, reset, validation schema, request builder, backend type, both default policies, batch fan-out, runner, artifacts, UI hydration, tests).
4. **Failure prevented:** silently dropped flags — a control edited in the runner but not in the zod schema or request builder never reaches the backend, producing behavior that looks like a scoring bug; also stale defaults after workflow reset.
5. **Historical origin:** stated three times across three docs with escalating specificity, consistent with repeated real occurrences of partial wiring; no incident cited. [inferred]
6. **Mechanism vs principle:** mechanism: an 11-item ordered checklist naming every layer a control passes through, with a closing prohibition; principle: for any value that crosses architectural layers, docs maintain an explicit traversal checklist and forbid single-layer edits; portability: high — every full-stack system has this failure class; alternatives: end-to-end type generation from a single schema (making partial wiring a compile error), contract tests per layer, codegen; non-applicability: systems where one schema definition already generates all layers — then the checklist is obsolete tooling debt.
7. **Activation model:** trigger-activated — trigger/condition: adding or changing a request field, branch toggle, or control default.
8. **Conflicts:** none

### RULE image2image-11: Declared edit boundaries — each change class has a home file

1. **Rule as written:** "Scoring changes should usually start in: [schema-template-scoring.ts]. Candidate orchestration changes belong in: [run.ts]. Request/default changes usually require coordinated edits in: ..." — CANDIDATE_SCORING_REFERENCE.md § Edit Boundaries; also AGENT_GUIDE.md § Suggested Agent Workflow / For implementation ("Keep orchestration changes in run.ts minimal. Put scoring behavior in schema-template-scoring.ts when possible. ... Add focused tests near the changed layer.").
2. **Source class:** primary
3. **Invariant protected:** the deliberate decomposition of the subsystem (scoring extracted from the monolithic runner, result-slot logic in dedicated libs) is preserved by steering each class of change to its designated file.
4. **Failure prevented:** re-accretion of scoring logic into the already-large runner, and scattered result-slot logic that breaks the hydration/replay contract; tests placed far from the layer they exercise.
5. **Historical origin:** the boundary follows the extraction commit `9bcb464 "Extract Image2ImageJson schema template scoring"` cited in the guide's Recent Relevant Commits — the edit-boundary doc defends a refactor that had just been paid for. [corroborated]
6. **Mechanism vs principle:** mechanism: an "Edit Boundaries" section mapping change classes to target files, plus workflow guidance to keep the runner minimal; principle: after a deliberate decomposition, docs record where each kind of change belongs so the architecture is maintained by contributors who never saw the refactor; portability: high; alternatives: lint rules/module boundaries enforced by tooling, CODEOWNERS per concern, architecture decision records; non-applicability: young codebases where structure is still fluid and premature boundary docs would fossilize accidents.
7. **Activation model:** trigger-activated — trigger/condition: an implementation task in the subsystem (as opposed to investigation).
8. **Conflicts:** none

### RULE image2image-12: Change-class-scoped verification commands, ending every edit with `git diff --check`

1. **Rule as written:** "Focused scoring/result-slot tests: `node scripts/run-tests.mjs server/image2image-json/__tests__/schema-template-scoring.test.ts ...` ... Always finish docs/code edits with: `git diff --check`" — AGENT_GUIDE.md § Verification Commands; CANDIDATE_SCORING_REFERENCE.md § Tests To Run; BRANCH_CONTEXT_REFERENCE.md § Tests To Run.
2. **Source class:** primary
3. **Invariant protected:** every class of change has a named, copy-pasteable focused verification command, and no edit session (including documentation-only edits) ends without at least a whitespace/diff hygiene check.
4. **Failure prevented:** agents skipping verification because discovering the right test invocation is costly, running the whole suite when a focused run suffices, or landing whitespace-damaged diffs in docs.
5. **Historical origin:** unknown — the exact test-to-change-class mapping tracks the current test tree (all listed test files verified to exist 2026-07-12), so the section has been kept current. [unknown origin; freshness corroborated]
6. **Mechanism vs principle:** mechanism: per-doc "Tests To Run"/"Verification Commands" sections mapping change type → exact command, with a universal `git diff --check` closer; principle: verification is documented as executable commands scoped to what changed, and even doc edits get a minimum mechanical check; portability: high; alternatives: task runners (`make verify-scoring`), CI path-filters, pre-commit hooks replacing the manual `git diff --check`; non-applicability: repos where CI is fast enough that scoping tests locally buys nothing.
7. **Activation model:** trigger-activated — trigger/condition: an edit of a given change class is complete (the `git diff --check` closer fires on every edit, including docs-only).
8. **Conflicts:** none

### RULE image2image-13: Known-benign verification noise is documented as baseline

1. **Rule as written:** "Known lint state: Lint currently passes with existing `<img>` warnings in run/history UI files." — IMAGE2IMAGE_JSON_AGENT_GUIDE.md § Verification Commands.
2. **Source class:** primary
3. **Invariant protected:** agents can distinguish pre-existing, accepted verification noise from noise their change introduced.
4. **Failure prevented:** an agent burning a session "fixing" long-standing `<img>` warnings unrelated to its task, or conversely dismissing a new warning as pre-existing.
5. **Historical origin:** unknown. [unknown]
6. **Mechanism vs principle:** mechanism: a one-line "Known lint state" note under the lint command; principle: when the verification baseline is not perfectly clean, docs record the accepted delta so signal stays separable from noise; portability: high but fragile — the note is a freshness liability (it asserts "currently" with no date); alternatives: lint-ignore annotations in code, a baseline file consumed by the linter, ratcheting lint CI; non-applicability: repos with zero-warning policies where any noise is by definition new.
7. **Activation model:** trigger-activated — trigger/condition: verification tooling emits accepted, unfixed noise (and the note must be revisited whenever lint output changes).
8. **Conflicts:** none

### RULE image2image-14: Debug/admin affordances are marked non-production and must stay isolated

1. **Rule as written:** "Use it carefully and do not treat it as production request behavior." (on `candidate_output_overrides`) — AGENT_GUIDE.md § Request Controls; "CLI/OAuth is debug/admin mode and must remain isolated. Do not add implicit SDK/API-key fallback from explicit CLI/OAuth requests." — AGENT_GUIDE.md § Mixed Model (echoed: "That breaks the project's cost/auth isolation rule." — CANDIDATE_SCORING_REFERENCE.md § Mixed Model); "`debug_bypass_runtime_context_cap` is for manual debugging" — AGENT_GUIDE.md § Runtime Context Cap.
2. **Source class:** primary
3. **Invariant protected:** every escape hatch (replay overrides, cap bypass, CLI/OAuth execution path) remains labeled as non-production, and explicit debug routing never silently falls back to production credentials/paths.
4. **Failure prevented:** debug affordances leaking into default behavior — e.g., an agent adding SDK/API-key fallback to CLI/OAuth requests would silently convert a no-cost/admin path into a billed path, violating a project-wide cost/auth isolation rule; or replayed candidate JSON being mistaken for real model behavior.
5. **Historical origin:** the scoring reference cites a pre-existing repo-wide norm by name ("the project's cost/auth isolation rule"), so this pack instance derives from an older project-level rule. [corroborated — two docs plus the reference to a named project rule]
6. **Mechanism vs principle:** mechanism: prose warnings attached to each escape hatch, plus a hard prohibition on implicit fallback across the debug/production boundary; principle: escape hatches are enumerated, labeled non-production at their point of documentation, and fallback from an explicit debug path to a production path is forbidden rather than convenient; portability: high — every system grows debug backdoors; alternatives: type-level separation of debug requests, environment gating, runtime assertions rejecting fallback; non-applicability: none meaningful — any system with debug affordances needs some form of this.
7. **Activation model:** always-active — the isolation invariant holds constitutionally; any edit near an escape hatch is bound by it.
8. **Conflicts:** none

### RULE image2image-15: Sibling systems' docs declare non-overlap and forbid conflation

1. **Rule as written:** "It intentionally avoids JsonBlend details. Image2ImageJson composite scoring is its own system" — CANDIDATE_SCORING_REFERENCE.md § Scope; "JsonBlend V4/V5 and Image2ImageJson schema-template composite scoring are separate systems. They may share concepts... but they do not share the same runner or artifact contract." — AGENT_GUIDE.md § Common Pitfalls; also "keep the workflow id distinct unless doing an explicit prompt/runtime migration" — AGENT_GUIDE.md § Workflow Families.
2. **Source class:** primary
3. **Invariant protected:** conceptually similar but architecturally separate systems keep separate docs, runners, artifact contracts, and identities; docs state the boundary instead of letting resemblance imply shared behavior.
4. **Failure prevented:** an agent applying JsonBlend scoring knowledge to Image2ImageJson (or editing one expecting the other to follow), and doc duplication that would let the two descriptions drift into contradiction.
5. **Historical origin:** unknown — the pitfall's presence implies the confusion occurred, since the two systems share vocabulary (package/branch selection). [inferred]
6. **Mechanism vs principle:** mechanism: explicit "intentionally avoids X" scope clauses and a named pitfall warning that concept-sharing is not implementation-sharing; principle: documentation boundaries mirror system boundaries — where two systems rhyme, docs say explicitly that they do not share contracts, and cross-references replace duplication; portability: high; alternatives: shared-concepts glossary doc owned by neither system, naming conventions that disambiguate, module boundaries; non-applicability: genuinely shared subsystems, where the correct move is one doc, not two bounded ones.
7. **Activation model:** trigger-activated — trigger/condition: a task touches vocabulary or concepts shared with the adjacent system (JsonBlend), or proposes merging workflow identities.
8. **Conflicts:** none

### RULE image2image-16: Maintained eval worksheet gates behavior changes; before/after comparison per behavior-changing commit

1. **Rule as written:** "Use this before changing routing, object selection, blend weights, or CLIPSeg math." and "For each behavior-changing commit, compare the seed jobs before/after and record changed selected objects, changed route counts, and visible result regressions." — IMAGE2IMAGE_JSON_REGION_CLIP_EVAL.md § header + § Eval Discipline.
2. **Source class:** primary
3. **Invariant protected:** risky perceptual/scoring changes are evaluated against a persistent, labeled set of real jobs, and each behavior-changing commit leaves a recorded before/after comparison.
4. **Failure prevented:** silent regressions in routing/scoring quality that unit tests cannot catch (quality is judgment-based, not assertable), and loss of comparability across commits because nobody kept a stable evaluation set.
5. **Historical origin:** seed rows reference artifacts from the 2026-04-29 runs directory (e.g. `runs/20260429_175432_01_.../region_clip_bbox_overlay.png`) and fixes from that session ("good enough after replay path fix"), dating the worksheet's creation to that work. [corroborated]
6. **Mechanism vs principle:** mechanism: a markdown worksheet with a fixed review-field schema (`job_id`, `content_type`, `object_count`, `region_help`, `obvious_bad_routes`, `important_objects`, notes) and a seed-jobs table; principle: for changes whose quality is perceptual/statistical rather than assertable, maintain a small living labeled eval set inside the docs and require pre-change consultation plus post-change before/after recording; portability: high for any ML/heuristic-scoring surface; medium elsewhere; alternatives: golden-file test suites, eval harness with stored fixtures, experiment-tracking tools; non-applicability: fully assertable behavior where ordinary tests suffice.
7. **Activation model:** trigger-activated — trigger/condition: a change to region routing, object selection, blend weights, or CLIPSeg math is proposed or committed.
8. **Conflicts:** none

### RULE image2image-17: Bounded, incremental labeling — seed shallow, refine on new failure modes, keep diverse

1. **Rule as written:** "The goal is not exhaustive annotation. Start with one or two obvious route observations per job, then refine labels as new failure modes appear." and "Do not spend more than a few minutes labeling a new job unless it exposes a new failure mode." and "Keep the set diverse as it grows..." — IMAGE2IMAGE_JSON_REGION_CLIP_EVAL.md § header + § Eval Discipline (fields spec: "one or two visible bad routes are enough" § Review Fields).
2. **Source class:** primary
3. **Invariant protected:** the eval set keeps growing because per-job cost stays low; labeling effort is spent where new failure modes appear, and set composition stays diverse rather than accumulating one image genre.
4. **Failure prevented:** the classic death of eval sets — annotation so expensive nobody adds jobs, or a set skewed to one content type that certifies changes which regress everything else; `TBD` cells are legitimized instead of blocking entry.
5. **Historical origin:** unknown; the seed table's many `TBD`/`unknown` cells show the discipline in actual use from day one. [corroborated for practice being real; unknown for rule origin]
6. **Mechanism vs principle:** mechanism: explicit effort caps ("a few minutes"), minimum-viable-label norms ("one or two obvious bad routes"), a diversity checklist for set growth, and a schema that tolerates unknowns; principle: curation rules for a living dataset optimize for sustainable accretion — cheap entries, refinement driven by novel failures, and deliberate diversity — over completeness; portability: high for any curated example/eval corpus, including bug repro collections; alternatives: sampling quotas, active-learning selection, paid annotation passes; non-applicability: compliance/benchmark datasets where exhaustive labeling is the point.
7. **Activation model:** phase-dependent — condition: applies while the eval set is in its seed/growth phase (the doc self-describes as "Seed"; discipline is phrased around "as it grows").
8. **Conflicts:** none

### RULE image2image-18: Minimum-evidence threshold before tuning knobs

1. **Rule as written:** "Do not tune CLIPSeg transforms, avoid-constraint inversion, automatic concentration penalties, or learned thresholds until the eval set has at least 20 diverse jobs." — REGION_CLIP_EVAL.md § Eval Discipline; same principle in AGENT_GUIDE.md § Bad Match And Evidence Guards: "Do not tune these for one job without checking the focused scoring tests and at least one real run artifact."
2. **Source class:** primary
3. **Invariant protected:** scoring/weighting parameters are only adjusted when evidence breadth crosses a stated quantitative threshold (≥20 diverse eval jobs; or at minimum, focused tests plus one real artifact) — never on the strength of a single anecdotal job.
4. **Failure prevented:** overfitting global scoring behavior to one complaint job — a tune that fixes the job in front of you and quietly regresses the population.
5. **Historical origin:** unknown — the specificity of the forbidden-tuning list (concentration penalties, avoid-constraint inversion) suggests these exact temptations arose during the 2026-04-29 session and were deliberately deferred. [inferred]
6. **Mechanism vs principle:** mechanism: a numeric gate (20 diverse jobs) written into the eval doc plus a per-knob warning in the guide; principle: parameter tuning is gated on a declared minimum quantity and diversity of evidence, making "not yet" an explicit documented state rather than a judgment call; portability: high for any heuristic/ML parameter surface; alternatives: statistical significance requirements, mandatory A/B evaluation, review sign-off gates; non-applicability: parameters with provably local effect, or emergencies where a hotfix tune is accepted and later re-validated.
7. **Activation model:** phase-dependent — condition: the evidence base is below its declared maturity threshold (eval set < 20 diverse jobs); the gate dissolves once the threshold is met.
8. **Conflicts:** none

---

## Cluster observations

**Structural patterns.** The pack is a four-layer structure with explicit routing: README (scope + reading order + posture + current defaults + recency) → main guide (mental model + file map + pitfalls + verification) → two scoped references (deep procedure per concern) → one living eval worksheet (data, not prose). Every prose doc opens with a scope/trigger statement and a doc-to-code pointer map, and closes with verification commands ending in `git diff --check`. Reference docs are subordinate to the guide by explicit "also read" clauses in the guide and "use it when the task mentions" clauses in the references; neither restates the other's content. The guide also points outward to the oracle pack's dated session-decision note (RECENT_SESSION_DECISIONS_2026_04_29.md), so cross-pack provenance is by link, not duplication.

**Freshness practices observed.** Four distinct freshness mechanisms coexist: (1) "Current defaults and limits" snapshots (spot-checked accurate against policy code on 2026-07-12); (2) undated "Recent operational changes" bullets in the README vs a dated, hash-anchored "Recent Relevant Commits" list in the guide — two conventions of unequal rigor inside one pack; (3) live source-of-truth pointers for values more volatile than the doc cadence (vLLM `/model`); (4) rollback references naming commit + function for deliberately reversed behavior. The "Known lint state" note is the most fragile freshness artifact — "currently" with no date or verification pointer.

**Anomalies.** (a) The README declares "not a changelog" yet maintains a recent-changes list; workable, but the pruning policy for that list is undocumented. (b) The eval worksheet embeds absolute run-folder paths (e.g. `runs/20260429_175432_01_Image2ImageJsonPrompt/region_clip_bbox_overlay.png`) whose retention is not governed by anything in the pack — the eval set's evidence may rot independently of the doc. (c) The pack contains substantial behavioral description (branch semantics, scoring modes) that is domain content, not upkeep; the upkeep signal is concentrated in the section skeletons (Scope, Edit Boundaries, Tests To Run, checklists, diagnosis tables), which repeat identically across the two references — the skeleton is evidently a template.

**Git-verified facts.** README has exactly 3 commits: created as a whole pack (`693a128 Add Image2ImageJson agent pack`), then updated twice in step with region-CLIP behavior work (`5a73b8e`, `30cf004`) — corroborating docs-move-with-behavior practice, but also showing the pack is young; longevity of these habits is unproven.

**Candidate do-not-generalize items.**
- The specific Playwright ban (image2image-09) is a local tooling/policy constraint; generalize only the "declared verification channels per surface" principle, not the tool name.
- The mixed-model provider/model tables and CLI/OAuth vs SDK mappings are pure domain content; only the isolation-invariant clause (image2image-14) generalizes.
- The `20 diverse jobs` threshold (image2image-18) is a locally chosen number; the portable idea is a declared numeric evidence gate, not the value 20.
- The two-default-set split (image2image-04) exists because of this project's wrapper backward-compat history; generalize "document default forks with rationale," not the fork itself.
- The eval worksheet's specific review-field schema is domain-fitted; the portable idea is a fixed lightweight labeling schema that tolerates unknowns.
