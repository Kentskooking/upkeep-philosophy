# Extraction: dataflow cluster

- **Cluster key:** dataflow
- **Title:** Coordinated dataflow map triplet and model inventory
- **Files covered:**
  - /home/kentskooking/projects/prompthelper-local/docs/dataflow-README.md (read in full, 53 lines)
  - /home/kentskooking/projects/prompthelper-local/docs/dataflow-map.mermaid (read in full, 145 lines, 48 declared nodes)
  - /home/kentskooking/projects/prompthelper-local/docs/dataflow-index.json (top + sampled nodes; 1665 lines, 48 nodes, uniform key shape `node_id/label/scripts/branches_on/downstream/notes`; `scripts` entries are `{file, lines:[start,end], role}`)
  - /home/kentskooking/projects/prompthelper-local/docs/model-inventory.md (read in full, 397 lines)
- **Extraction date:** 2026-07-12
- **Verification performed (read-only):** Mermaid node-id set vs JSON `node_id` set (48 = 48, zero diff); all `downstream` references resolve to existing node ids; all 136 source anchors point at files that exist; 12 of 136 anchors have end-lines past current EOF (details under dataflow-06); referenced hotspot files, excluded paths, and refresh-command directories all exist; global `web/app/api/queue/events/` directory exists but is empty (route file deleted), confirming the README's Phase-12 removal claim against disk.

---

### RULE dataflow-01: One map, three representations, updated as a unit
1. **Rule as written:** "Every Mermaid node id has a matching `node_id` entry here." — docs/dataflow-README.md § Files; and "update both the Mermaid node id set and the JSON entries together." — § How to update, step 3.
2. **Source class:** both (README/JSON are primary; AGENTS.md "re-check all three maintained dataflow artifacts together" and UPKEEP_ATLAS.md "one logical artifact with three representations" restate it in the secondary layer).
3. **Invariant protected:** The human-readable graph, the machine-readable index, and the scope/procedure narrative describe the same node set at all times; an agent may trust any one representation as equivalent to the others.
4. **Failure prevented:** Representational fork — a node present in the diagram but absent from the index (or vice versa) makes machine consumers and human readers disagree about what paths exist, silently corrupting routing decisions built on either.
5. **Historical origin:** Triplet introduced together 2026-03-14 (commit 81e79a6 "Add prompt archive and workflow docs"), refreshed as a unit 2026-03-22 (b9d8729 "Refresh maintained dataflow docs"); git history shows the three files co-committed in at least 9 subsequent commits (e.g., f7cae91, 778c21e, 94c75b6, f35e095, 890379c) — the rule is practiced, not aspirational. [corroborated]
6. **Mechanism vs principle:** mechanism: shared uppercase node-id namespace acting as a foreign key between a Mermaid flowchart and a JSON index, plus a README clause requiring joint updates; principle: when one logical artifact has multiple representations, define an explicit synchronization key and update all representations in the same change; portability: high — any multi-representation doc (diagram + data + narrative) can adopt a shared-ID contract; alternatives: generate all representations from a single source file; CI check that diffs the id sets; single-representation docs that render multiple views; non-applicability: single-representation documents, or generated artifacts where sync is mechanical.
7. **Activation model:** trigger-activated — trigger/condition: any edit to one of the three representations, or any code change to execution routing.
8. **Conflicts:** none

### RULE dataflow-02: Declared scope with reasoned exclusions; never silently omit
1. **Rule as written:** "If a path is deprecated or ambiguous, call that out explicitly in `scope.excluded` or node `notes` instead of silently omitting it." — docs/dataflow-README.md § How to update, step 9; scope blocks in README ("Included: ... Excluded: ...") and dataflow-index.json `scope.excluded` entries carrying a `path` and `reason` (e.g., TUI "excluded ... per user direction").
2. **Source class:** primary
3. **Invariant protected:** Absence from the map is a deliberate, inspectable decision; a reader can distinguish "not covered" from "does not exist."
4. **Failure prevented:** An agent finding code not on the map cannot tell whether the map is stale or the code is out of scope; silent omission converts every gap into an ambiguity that requires re-derivation from source.
5. **Historical origin:** Scope block present since the triplet's creation window (2026-03); the TUI exclusion reason records its own origin ("per user direction"). [documented for the TUI exclusion; inferred for the general practice]
6. **Mechanism vs principle:** mechanism: `scope.included`/`scope.excluded` arrays in the JSON (exclusions as `{path, reason}` objects) mirrored by a prose Scope section; principle: a maintained map declares its boundary explicitly and every exclusion carries a reason, so absence is information rather than noise; portability: high — any curated inventory or map can carry an exclusion ledger; alternatives: a separate NOT-COVERED.md; inline "out of scope" annotations; coverage manifests checked in CI; non-applicability: exhaustive auto-generated maps where nothing is curated out.
7. **Activation model:** always-active — the boundary declaration must hold whenever the map exists; the step-9 action fires when a deprecated/ambiguous path is encountered.
8. **Conflicts:** none

### RULE dataflow-03: Annotate path status — maintained vs compatibility vs deprecated vs debug-only
1. **Rule as written:** [paraphrase] The "Important caveats" block labels each non-primary path: "Global `/api/queue/events` was removed in Phase 12 and remains deprecated."; "`POST /api/queue` is a retained compatibility wrapper."; the VC test route "is a direct debug shortcut." — docs/dataflow-README.md § Important caveats (lines 15–28); echoed per-node in JSON `notes` (e.g., WEB_VC_TEST_DIRECT: "a debugging shortcut, not the main VC workflow").
2. **Source class:** primary
3. **Invariant protected:** Agents can distinguish the primary maintained path from retained-compatibility, deprecated, and debug surfaces that coexist in the same codebase, including honest disclosure of an unfinished naming migration ("The CLIP-server to vision-service cutover is not fully finalized in naming yet").
4. **Failure prevented:** An agent extends or documents a compatibility wrapper or debug shortcut as if it were the primary flow, or resurrects a removed endpoint because its residue (an empty route directory, legacy naming) still exists on disk.
5. **Historical origin:** Caveats accreted with migrations: Phase 13 caller migration (3bd7f4f, 2026-04-23), Seedance v3 routing (f7cae91, 2026-05-31), API-gateway hardening (890379c, 2026-07-09). [corroborated — caveat content matches dated commit titles]
6. **Mechanism vs principle:** mechanism: a prose caveats list at map level plus per-node `notes` restating status; principle: documentation records transitional reality — which of several coexisting paths is canonical, and which are legacy, compat, or debug — instead of describing only the ideal end state; portability: high; alternatives: status enums on nodes (`status: maintained|compat|deprecated`), deprecation registries, code-level annotations surfaced into docs; non-applicability: greenfield systems with no legacy surface.
7. **Activation model:** trigger-activated — trigger/condition: a path becomes deprecated, is retained as a compatibility wrapper, or a migration/cutover is left in flight.
8. **Conflicts:** ARCHITECTURE.md line 85 still says "SSE streams for global and per-job updates" while dataflow-README says the global stream was removed in Phase 12. Disk check: `web/app/api/queue/events/` exists but contains no route file — the dataflow README is correct. Freshness: dataflow README last touched 2026-07-09; ARCHITECTURE.md 2026-06-12. UPKEEP_ATLAS.md (secondary, 2026-07-12) independently flags this for reconciliation.

**Git flag:** Identify the Phase-12 commit that deleted `web/app/api/queue/events/route.ts` and confirm whether ARCHITECTURE.md's "global" SSE wording simply predates it (stale) or was ever reworded and regressed — this determines whether ARCHITECTURE.md sits on any maintenance trigger at all.

### RULE dataflow-04: Map at routing altitude, from entry points inward
1. **Rule as written:** "Start from entry points: web routes, CLI entry points, or any new direct executor path." and "Follow the first meaningful routing decision, not every helper call." — docs/dataflow-README.md § How to update, steps 1–2.
2. **Source class:** primary
3. **Invariant protected:** The map stays at a fixed abstraction level — meaningful dispatch/branch decisions — so it remains small enough to maintain and read (48 nodes for a large codebase; `web/server/image2image-json/run.ts` alone is 11,053 lines).
4. **Failure prevented:** Altitude creep: if helper calls are mapped, the map's size tracks the code's size, maintenance cost explodes, and the map is abandoned; if entry points are skipped, new intake surfaces (e.g., the API gateway sidecar) never enter the map.
5. **Historical origin:** unknown — present in the update procedure; consistent with the map remaining at 48 nodes across ~4 months of feature commits. [inferred]
6. **Mechanism vs principle:** mechanism: a two-step traversal instruction (entry points, then first routing decision) in the update procedure; principle: fix a documented abstraction altitude for maintained maps and re-derive coverage from system boundaries inward; portability: high — every architecture map needs an altitude rule to survive; alternatives: node-count budgets, "one node per dispatch site" conventions, layered maps (overview + per-subsystem); non-applicability: reference docs that intend to be exhaustive (API references), where altitude is dictated by the surface itself.
7. **Activation model:** trigger-activated — trigger/condition: updating the map after a code change (the procedure's entry condition: "when the code changes").
8. **Conflicts:** none

### RULE dataflow-05: Stable node IDs; rename only on material behavior change
1. **Rule as written:** "Keep Mermaid node ids stable when behavior is unchanged. If behavior is split or merged materially, update both the Mermaid node id set and the JSON entries together." — docs/dataflow-README.md § How to update, step 3.
2. **Source class:** primary
3. **Invariant protected:** Node ids behave as stable semantic identifiers: external references (docs, commit messages, agent instructions, the README's own caveats which cite `WEB_MASTER_FEED` by id) survive refactors that don't change conceptual behavior.
4. **Failure prevented:** Identifier churn severs every inbound reference on each cosmetic refactor; conversely, keeping an id across a material split/merge makes the id lie about what the node does.
5. **Historical origin:** unknown as an explicit decision; node-id continuity is observable across the map's history (ids from the 2026-03 era persist alongside 2026-07 additions like SPECIAL_JSONBLEND_CONDENSE and the API_GATEWAY pair). [inferred]
6. **Mechanism vs principle:** mechanism: naming discipline stated in the update procedure, coupled to the triplet-sync clause; principle: identifiers in maintained docs are contracts — keep them stable while the concept is stable, and change them exactly when the concept changes; portability: high — same discipline as stable anchor slugs, requirement IDs, or ADR numbers; alternatives: UUIDs with display labels, redirect/alias tables for renamed ids; non-applicability: throwaway diagrams with no external referents.
7. **Activation model:** trigger-activated — trigger/condition: a refactor touches a mapped step; the rename branch fires only when behavior is materially split or merged.
8. **Conflicts:** none

### RULE dataflow-06: Source line-range anchors must track the code
1. **Rule as written:** "Refresh line ranges whenever the referenced block meaningfully moves." — docs/dataflow-README.md § How to update, step 4; anchor format defined in § How to read the JSON index: "`lines` is an inclusive `[start, end]` span."
2. **Source class:** both (rule stated in primary README; UPKEEP_ATLAS.md § Dataflow source-anchor validation independently audits anchor bounds and proposes a validator).
3. **Invariant protected:** Every node's `scripts` anchors land an agent inside the code that implements the node, making the map a verify-in-code jump table rather than prose.
4. **Failure prevented:** Stale anchors send agents to the wrong code (or past EOF), and each wrong jump erodes trust in all anchors, degrading the index to decoration.
5. **Historical origin:** Anchor format present since the index's creation era (2026-03). Practice check (this extraction, 2026-07-12): 136 anchors, 0 missing files, 12 end-lines past EOF — five are `[1, 999]` placeholders on the SPECIAL_JSONBLEND_CONDENSE node (added 2026-07-07, commit 98a6997), three are off-by-≤2 drift, and two are badly stale: WEB_WORKFLOW_LIST anchors `web/app/api/workflows/route.ts` at [8,49] but the file is 16 lines (last changed 2026-04-12, commit 7da9bc1), and WEB_BATCH_DOWNLOAD anchors a 27-line file at [9,64]. The triplet was refreshed at least five times after 2026-04-12 without repairing these — the rule is honored for nodes being touched, not re-validated globally. [documented for the current staleness; corroborated for the rule being otherwise practiced]
6. **Mechanism vs principle:** mechanism: inclusive `[start,end]` spans per file per node, refreshed by hand during map updates; principle: docs that point into code must keep the pointers live, and pointer freshness needs mechanical verification because manual refresh only covers touched entries; portability: medium — line spans are cheap but brittle; alternatives: anchor to symbols/function names, permalink to commit-pinned lines plus a drift checker, or store greppable sentinel comments; non-applicability: docs that reference code only at file granularity or not at all.
7. **Activation model:** trigger-activated — trigger/condition: the referenced code block meaningfully moves (observable via diffs touching anchored files).
8. **Conflicts:** none as a rule; practice deviates (12/136 stale), and the post-edit validation checklist (dataflow-08) does not include anchor-bounds checking — the exact gap where drift accumulated. UPKEEP_ATLAS reports "11" out-of-bounds ranges vs 12 found here (counting-method difference, likely the off-by-one events route anchor).

**Git flag:** Were the five `[1,999]` spans in commit 98a6997 a deliberate whole-file-anchor convention or a shortcut violating step 4? And did anyone ever run a bounds check before the 2026-07-12 atlas audit — i.e., is anchor validation aspirational for the whole history of the index?

### RULE dataflow-07: Named change-concentration hotspots, checked in a stated order
1. **Rule as written:** "Re-check `web/server/queue/worker.ts` first. Most high-level routing changes land there, including pre-dispatch request normalization and post-Python result handling." — docs/dataflow-README.md § How to update, step 5 (steps 5–8 name worker.ts, the image2image-json pair "together", clip/client.ts "during the ... cutover", and the Python runner files).
2. **Source class:** primary
3. **Invariant protected:** The updater's attention goes first to the files where routing changes empirically concentrate, so the highest-probability sources of map drift are examined every time.
4. **Failure prevented:** A maintainer diffs the whole codebase (expensive, so skipped) or checks nothing in particular; routing changes buried in a 3,141-line worker file never make it onto the map.
5. **Historical origin:** unknown; the specific hotspot list reflects accumulated experience ("Most high-level routing changes land there" is an empirical claim). All four hotspot files verified to exist. [inferred]
6. **Mechanism vs principle:** mechanism: an ordered file list embedded in the update procedure, with pairing constraints ("Re-check ... run.ts and ... shared.ts together") and a phase-bounded entry (clip/client.ts "during the CLIP-server to vision-service cutover"); principle: maintenance procedures encode where change concentrates, ranked by observed likelihood, so re-verification effort is proportional to drift risk; portability: high — every codebase has drift hotspots; the list itself is zero-portable; alternatives: CODEOWNERS-style watch rules, CI that flags doc review when hotspot files change, git-churn analytics; non-applicability: uniform codebases with no dispatch chokepoints.
7. **Activation model:** trigger-activated — trigger/condition: performing a map update after code changes. (The clip/client.ts clause is additionally phase-bounded: it should expire when the vision-service cutover completes.)
8. **Conflicts:** none

### RULE dataflow-08: Post-edit validation ritual — parse, compare id sets, spot-check branches
1. **Rule as written:** "Parse `docs/dataflow-index.json`. Compare Mermaid node ids against JSON `node_id` values. Spot-check that every new branch in [the four hotspot files] is represented either as a node or as a documented `branches_on` condition." — docs/dataflow-README.md § Recommended maintenance check after edits.
2. **Source class:** both (primary README checklist; UPKEEP_ATLAS.md and AGENT_DOCUMENTATION_UPKEEP_REPORT.md independently recommend a repository validator covering node parity, file existence, duplicate IDs, and in-bounds spans).
3. **Invariant protected:** After any triplet edit, the JSON is machine-parseable, the id contract (dataflow-01) still holds, and new code branches are represented somewhere in the map.
4. **Failure prevented:** A hand-edited JSON with a syntax error breaks every machine consumer; an id added to one representation only forks the triplet; a new routing branch ships invisible to the map.
5. **Historical origin:** unknown as a dated addition; the checks pass today (verified this extraction: JSON parses; 48 = 48 ids; no dangling `downstream` refs), so the ritual — or equivalent care — has been applied. [inferred]
6. **Mechanism vs principle:** mechanism: a three-step manual checklist run after edits; principle: coordinated artifacts get a defined post-edit validation pass, cheap enough to actually run, covering syntax, cross-representation consistency, and coverage of new behavior; portability: high; alternatives: a committed validator script, CI schema check, pre-commit hook; non-applicability: generated artifacts validated at generation time.
7. **Activation model:** trigger-activated — trigger/condition: any edit to the dataflow triplet.
8. **Conflicts:** none directly; note the checklist omits anchor-bounds validation, and both secondary docs propose extending it into a real validator — an acknowledged gap rather than a disagreement (see dataflow-06).

### RULE dataflow-09: Machine-readable index with a documented, uniform node schema and a reading guide
1. **Rule as written:** "`node_id`: stable contract with the Mermaid graph. ... `branches_on`: the setting, workflow choice, or condition that changes downstream routing. `downstream`: exact next node ids that can follow this step." — docs/dataflow-README.md § How to read the JSON index.
2. **Source class:** both (schema defined in primary README/JSON; AGENT_DOCUMENTATION_UPKEEP_REPORT.md describes the JSON as "machine-readable node metadata, routing notes, branches, downstream relationships, and source anchors").
3. **Invariant protected:** Every node answers the same five questions (what it does, where in code, what it branches on, what can follow, what's non-obvious), so both scripts and agents can consume the index without per-node interpretation. Verified: all 48 nodes share the identical six-key shape; all `downstream` values resolve.
4. **Failure prevented:** Schema drift per node (missing `branches_on`, prose-only downstream references) breaks mechanical traversal and forces every consumer back to reading the Mermaid prose.
5. **Historical origin:** Schema stable since creation era; nodes added in 2026-07 (condense stage, API gateway) conform to it. [corroborated — uniform shape across nodes added months apart]
6. **Mechanism vs principle:** mechanism: fixed JSON keys per node plus a "How to read" section defining each key's semantics in the companion README; principle: a maintained machine-readable artifact ships with its own schema documentation, and uniformity of shape is part of the contract; portability: high; alternatives: JSON Schema file enforced in CI, TypeScript type for the index, front-matter conventions; non-applicability: one-off data dumps nobody re-reads mechanically.
7. **Activation model:** always-active — the schema contract must hold whenever the index exists.
8. **Conflicts:** none

### RULE dataflow-10: Dated freshness stamps on maintained artifacts
1. **Rule as written:** "Last reviewed: 2026-05-31" — docs/model-inventory.md § (header); "\"generated_at\": \"2026-07-07\"" — docs/dataflow-index.json (top-level key).
2. **Source class:** primary
3. **Invariant protected:** A reader can bound the staleness of the artifact without consulting git.
4. **Failure prevented:** Trusting an inventory or map of unknown vintage during a migration; conversely, wasting a full re-verification when the artifact is provably fresh.
5. **Historical origin:** Both stamps present in current files; semantics ambiguous in practice: model-inventory.md was substantively edited 2026-06-12 (commit 2d704b6, vLLM section rewrite) without bumping "Last reviewed: 2026-05-31", and dataflow-index.json was edited 2026-07-09 (commits 05611f1, 890379c) without bumping `generated_at: 2026-07-07` (verified via git show on both commits). Either the stamps mean "last full review/regeneration" (and partial edits are exempt) or bumps were missed. [documented for the lag; unknown for the intended semantics]
6. **Mechanism vs principle:** mechanism: a hand-maintained date in the artifact header/top-level key; principle: maintained artifacts advertise their own freshness with a defined semantic (edit date vs full-review date — and the semantic must be stated, or the stamp misleads); portability: high; alternatives: git-derived last-modified surfaced at render time, CI-stamped review dates, expiry dates ("valid until"); non-applicability: artifacts regenerated automatically on every change, where VCS metadata is authoritative.
7. **Activation model:** always-active — the stamp is constitutional to the artifact; updating it fires on review/regeneration events.
8. **Conflicts:** none between documents; internal tension between stamp value and git history as described above.

**Git flag:** Determine the intended semantics of "Last reviewed" and "generated_at": were the 2026-06-12 and 2026-07-09 partial edits deliberately exempt (stamps mark full-inventory refresh / full regeneration only), or are these missed bumps? Check whether any commit bumps a stamp without other content changes (pure-review evidence).

### RULE dataflow-11: Maintain an identifier inventory so migrations are deliberate, not ad-hoc grep
1. **Rule as written:** "This document inventories explicit model-id references in maintained PromptHelper source code so model migrations can be handled deliberately instead of by ad-hoc grep." — docs/model-inventory.md § Purpose.
2. **Source class:** both (primary inventory; AGENTS.md routes "Model identifiers and migration hotspots" to it; UPKEEP_ATLAS.md trigger table maps "Provider, model, auth, transport, or route selection" changes to it).
3. **Invariant protected:** Every location that hard-codes a volatile external identifier (vendor model IDs) is known in advance, with its role annotated, before a migration begins.
4. **Failure prevented:** Migration-by-grep at the moment of need: missed references in pricing catalogs, eval scripts, or UI selectors leave a deprecated ID live in some path (exactly the failure the Risk Flags section polices), or the grep sweeps generated artifacts and produces noise.
5. **Historical origin:** Created 2026-03-16 (commit 300f091 "Add model inventory reference"); subsequently updated in lock-step with model migrations (dd97de2 "Add Gemini 3.5 Flash", 5f1f494 "Replace deprecated Gemini 3 Pro preview routing", 716a8a6 "Add GPT-5.5", c3f6bb8 "Switch to Gemini Embedding 2", 2d704b6 vLLM Gemma 4) — commit titles match inventory content. [corroborated]
6. **Mechanism vs principle:** mechanism: a hand-curated markdown inventory keyed by identifier, each with file locations and the role each reference plays; principle: for a known recurring migration class driven by external volatility, precompute and maintain the blast-radius inventory rather than rediscovering it under pressure; portability: high — applies to API versions, schema versions, endpoint URLs, dependency pins; alternatives: constants centralized in one module (making grep trivial), lint rules banning raw identifiers outside a registry, generated inventories from CI grep; non-applicability: identifiers that appear in exactly one place, or systems that never track external moving targets.
7. **Activation model:** trigger-activated — trigger/condition: adding, removing, or re-defaulting an external model identifier anywhere in maintained source. (The inventory's existence is itself justified by identifier volatility — a risk-scale consideration noted for the framework stage.)
8. **Conflicts:** none

### RULE dataflow-12: Inventory scope tiered by consequence class
1. **Rule as written:** "Included: runtime code ... Included separately: test-only references that will need cleanup after runtime migrations. Excluded: `.next/`, `node_modules/`, `runs/`, `archive/` ..." — docs/model-inventory.md § Purpose/Scope; enacted by the section structure (Runtime And User-Facing / Script And Eval Inventory / Test-Only Hotspots).
2. **Source class:** primary
3. **Invariant protected:** References are grouped by what a migration must do about them: runtime references gate correctness now, script/eval references "encode explicit model assumptions that matter during migrations," test references "will need review whenever runtime model defaults change," and generated artifacts are excluded as noise.
4. **Failure prevented:** A flat list treats a `node_modules` hit, a UI default, and a test fixture as equal, so migrators either over-fix (churn in archives) or under-fix (miss the test cleanup that follows a runtime change).
5. **Historical origin:** Tiering present in the current document; the three-tier section structure predates the 2026-06-12 edit (unchanged in that diff). [inferred]
6. **Mechanism vs principle:** mechanism: separate document sections per tier plus glob exclusions mirrored in the refresh command; principle: inventories classify entries by the action they demand (fix-now / fix-during / fix-after / ignore), not merely by location; portability: high; alternatives: severity tags per entry, machine-readable inventory with a `tier` field; non-applicability: trivially small codebases where one pass covers everything.
7. **Activation model:** always-active — the tiering is constitutional to the artifact's usefulness.
8. **Conflicts:** none

### RULE dataflow-13: Risk flags prescribe the end-state for deprecated identifiers
1. **Rule as written:** "Any remaining exact runtime reference should be a compatibility alias that reroutes to `gemini-3.1-pro-preview`, not a model sent to Gemini." — docs/model-inventory.md § Current Risk Flags; also "keep this preview model only where explicit rollback compatibility is needed" and (vLLM section) "keep code-level references until the compatibility constants are intentionally migrated."
2. **Source class:** primary
3. **Invariant protected:** For each deprecated/risky identifier there is a stated correct residual form (alias-only, rollback-only, retained-until-intentional-migration), so future maintainers can distinguish sanctioned residue from regressions.
4. **Failure prevented:** A grep hit on a deprecated ID is either wrongly "cleaned up" (breaking the compatibility alias) or wrongly left as a live model target (sending a dead ID to a vendor API); without the prescribed end-state, both errors look identical.
5. **Historical origin:** The gemini-3-pro-preview flag corresponds to commit 5f1f494 (2026-05-30, "Replace deprecated Gemini 3 Pro preview routing"); the qwen3 retention note entered in 2d704b6 (2026-06-12, diff verified: status rewritten to "deprecated as live default ... keep code-level references until the compatibility constants are intentionally migrated"). [corroborated]
6. **Mechanism vs principle:** mechanism: a "Current Risk Flags" section plus per-entry `Status:` lines defining acceptable residual usage; principle: deprecation documentation states not just what is deprecated but what surviving references must look like — a normative target, so cleanup is checkable; portability: high; alternatives: lint allowlists for legacy identifiers, deprecation tickets with acceptance criteria, code comments at each alias site; non-applicability: hard-cutover migrations with zero retained compatibility.
7. **Activation model:** trigger-activated — trigger/condition: a vendor deprecates or replaces an identifier while references remain in the codebase.
8. **Conflicts:** none

### RULE dataflow-14: Ordered migration procedure, runtime-first, with a pre-commit deprecation recheck
1. **Rule as written:** [paraphrase] "When changing model defaults: 1. Update runtime defaults first ... 2. Update specialized workflow hardcodes ... 3. Update script defaults and eval catalogs. 4. Update tests ... 5. Re-check deprecated-model mentions before commit." — docs/model-inventory.md § Recommended Maintenance Procedure.
2. **Source class:** primary
3. **Invariant protected:** Migration edits propagate outward from highest blast radius (runtime policy/SDK/CLI/UI defaults) through hardcodes and scripts to tests, ending with a sweep for deprecated mentions before the change lands.
4. **Failure prevented:** Fixing tests to match a new default before runtime actually changes (masking the gap), or committing with stragglers — a stale hardcode in a blend engine or a deprecated mention that the next reader treats as current.
5. **Historical origin:** unknown as a dated addition; the ordering mirrors the inventory's tier structure (dataflow-12). [inferred]
6. **Mechanism vs principle:** mechanism: a five-step numbered checklist with concrete file groups per step; principle: recurring multi-file changes get a canonical ordering from source-of-truth outward, and end with a final consistency sweep gated on commit; portability: high — the ordering idea transfers even though every file name is local; alternatives: migration scripts, codemods, checklists generated from the inventory itself; non-applicability: single-file changes.
7. **Activation model:** trigger-activated — trigger/condition: changing model defaults (any runtime model identifier or default routing).
8. **Conflicts:** none

### RULE dataflow-15: The inventory carries its own reproducible refresh command
1. **Rule as written:** "Use a source-only grep like this to refresh the inventory:" followed by a complete `rg -n --glob '!node_modules/**' ... 'gemini-[0-9]|gpt-[0-9]|claude-[a-z]|qwen[0-9]|gemini-embedding' prompthelper scripts web tests` command. — docs/model-inventory.md § Fast Refresh Command.
2. **Source class:** primary
3. **Invariant protected:** Regenerating the inventory is a copy-paste operation whose exclusion globs match the declared scope, so any maintainer (or agent) reproduces the same candidate set the original author saw. Verified: all four target directories exist; the glob exclusions correspond to the § Scope exclusion list.
4. **Failure prevented:** Each refresher improvising their own grep — different patterns and exclusions yield inconsistent inventories, and scope silently drifts from the declared contract.
5. **Historical origin:** unknown (present in the current document; not diffed to origin). [unknown]
6. **Mechanism vs principle:** mechanism: an embedded ripgrep command whose pattern encodes the identifier families and whose globs encode the scope; principle: a maintained derived artifact documents the exact reproducible query/command that regenerates its raw material, keeping declared scope and actual collection mechanically aligned; portability: high; alternatives: a committed script (`scripts/refresh-model-inventory.sh`), a CI job that diffs grep output against the inventory and fails on drift; non-applicability: artifacts with no mechanical derivation (pure judgment documents).
7. **Activation model:** trigger-activated — trigger/condition: an inventory refresh is due (model migration underway or review stamp considered stale).
8. **Conflicts:** none; note the identifier pattern itself is a maintained surface — a vendor naming scheme outside `gemini-/gpt-/claude-/qwen` (e.g., `black-forest-labs/FLUX.1-schnell`, already in the inventory but not matched by the pattern) escapes the refresh grep. The inventory holds FLUX entries anyway, so refresh is treated as an aid, not the sole source.

### RULE dataflow-16: Defer volatile runtime facts to a live source of truth
1. **Rule as written:** "`/model` remains the source of truth for the actually served model, context window, auth behavior, and multimodal capability" — docs/model-inventory.md § vLLM / Local Vision (gemma-4 Status line, which calls the doc's own value only the "expected live local-service default").
2. **Source class:** primary
3. **Invariant protected:** For facts owned by an independently-operated live service (the local vLLM server), the document claims only an expectation and names the runtime endpoint that is authoritative, so agents verify against reality instead of trusting the doc.
4. **Failure prevented:** An agent hard-trusts a documented model/context-window value after the local service was restarted with a different profile, producing requests the live service rejects or mishandles.
5. **Historical origin:** Introduced in commit 2d704b6 (2026-06-12, "Align vLLM guidance with Gemma 4 service"; diff verified). [documented]
6. **Mechanism vs principle:** mechanism: a `Status:` line labeling the documented value "expected" and pointing to a live introspection endpoint; principle: documentation distinguishes facts it can own from facts owned by a live system, and for the latter records the verification pointer rather than the value; portability: high — the verify-in-reality pointer generalizes to any doc describing volatile runtime state; alternatives: docs rendered from live probes, "verify with: <command>" annotations, TTL-stamped values; non-applicability: static facts fully controlled by the repository.
7. **Activation model:** risk-scale-dependent — condition: the documented fact is controlled by an independently-restarted or externally-operated live service whose state can diverge from the repo at any time.
8. **Conflicts:** none

---

## Cluster observations

**Structural patterns observed as practice, beyond the individual rules:**
- The triplet plus inventory form a deliberate representation split: prose scope/procedure (README), human-visual graph (Mermaid), machine index (JSON), and a migration-oriented identifier ledger — each optimized for a different consumer, joined by the node-id contract and cross-references (the README's Files list enrolls model-inventory.md as a companion artifact).
- Doc updates ride feature commits, not doc-sweep commits: nearly every commit touching the triplet has a feature-shaped title ("Add read-only JSON editor diff overlay...", "Hide origin-tagged API jobs..."), i.e., the maintenance trigger is the change itself, and it is honored in the same changeset. Only two commits are doc-shaped ("Refresh maintained dataflow docs", "docs: document Seedance v3 routing").
- Trigger phrasing is consistent across both documents: "How to update this map **when the code changes**" / "**When changing** model defaults" — procedures are indexed by the event that invalidates the artifact, not by calendar.
- Node `notes` fields double as caveat carriers at node granularity (deprecation, exclusion rationale, cross-node pointers like "see node `WEB_MASTER_FEED`"), so status annotations survive even if the README caveats list is read in isolation.

**Freshness practices observed:**
- Two explicit stamps (`generated_at`, "Last reviewed") — both currently lag the last substantive edit (07-07 vs 07-09 edits; 05-31 vs 06-12 edit), verified via git show. Either the stamps mean "full review/regeneration" or bumping is unreliable; flagged for git investigation (dataflow-10).
- Anchor freshness is maintained locally, not globally: nodes touched by recent work have plausible anchors; two untouched nodes carry anchors stale since ~2026-04 despite five intervening triplet refreshes. The stated post-edit validation (dataflow-08) checks id parity but not anchor bounds — a validation blind spot that maps exactly onto where drift accumulated. The 2026-07-12 secondary audit (UPKEEP_ATLAS) found the same class of issue independently.

**Anomalies:**
- Five `[1,999]` placeholder anchors on the newest node (SPECIAL_JSONBLEND_CONDENSE, 2026-07-07) — possibly an emerging whole-file-anchor shorthand, possibly a shortcut; changes the meaning of the anchor contract either way (flagged, dataflow-06).
- Empty directory residue: `web/app/api/queue/events/` exists with no route file — physical evidence of the Phase-12 removal the README documents, and a trap for anyone verifying by `ls` alone.
- Anchor-staleness count differs between this extraction (12) and UPKEEP_ATLAS (11) — likely counting-method difference; neither is authoritative without a committed validator.
- ARCHITECTURE.md's "global and per-job" SSE wording contradicts the dataflow docs; disk reality supports the dataflow docs (dataflow-03 conflict).

**Candidate do-not-generalize items:**
- The specific hotspot file list (worker.ts first, the image2image pair, clip client, python runner) — pure local knowledge; only the pattern "name your drift hotspots, ordered, with pairing constraints" generalizes.
- The `rg` pattern's identifier families (`gemini-[0-9]|gpt-[0-9]|...`) — local, and already demonstrably incomplete (FLUX/Together IDs escape it); generalize only "the refresh query is documented and scope-matched."
- Step 7's clip/client.ts re-check is explicitly bounded to an in-flight cutover; generalizing it as a permanent rule would fossilize a transitional instruction. It is better evidence for "procedures may contain phase-bounded steps that must be retired."
- `[1,999]` placeholder anchors should not be generalized as an accepted convention until the git flag resolves intent.
- The 48-node size and the specific node taxonomy (Intake/Queue/TsExec/PyExec/Results subgraphs) are products of this codebase's shape, not a target for other projects.
