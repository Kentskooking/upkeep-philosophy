# Extraction: Oracle Pack Governance and Maintenance Procedure

- **Cluster key:** oraclegov
- **Title:** Oracle pack governance and maintenance procedure
- **Extracted:** 2026-07-12
- **Files covered (all read in full):**
  - `/home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/README.md`
  - `/home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/SKILL.md`
  - `/home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/UPDATE_GUIDE.md`
  - `/home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/ATLAS.md`
  - `/home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/PROVENANCE_INDEX.md`
  - `/home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/HEADLESS_PROTOCOL.md`
  - `/home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/CHANNEL.md`
  - `/home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/agents/openai.yaml`
- **Verification performed (read-only):**
  - Installed mirror `~/.codex/skills/prompthelper-oracle/` EXISTS; `diff -rq` against the repo-local folder returned CLEAN (zero drift at extraction time, including the nested `agents/openai.yaml`). The mirror-sync mechanism is real and actively practiced, not aspirational.
  - Every repo-root companion doc referenced by the governance layer exists: `docs/dataflow-README.md`, `docs/dataflow-map.mermaid`, `docs/dataflow-index.json`, `UNIVERSAL_PRICING.md`, `PORTABILITY.md`, `agents/external-skills/README.md`, `services/api-gateway/README.md`, `todos/sdk_adc_streaming_live_updates_rollout_summary_2026_04_28.md`, `AGENT_CONSULT.md`, `AGENT_HANDOFF.md`.
  - All 15 dated `RECENT_SESSION_DECISIONS_*.md` files listed in ATLAS.md exist (2026-03-12 through 2026-07-09).
  - `git log --oneline --follow -- agents/prompthelper-oracle/UPDATE_GUIDE.md`: 5 commits — `c6b0279` "Add prompthelper oracle skill" (earliest), `d8fe695` "docs: align oracle and architecture with current state", `1506b1e` "Update oracle docs for maintained dataflow routing", `c799701` "Clean up prompthelper-oracle docs structure", `70d04b9` "Update oracle portability docs" (latest).
- **Source-class note:** every rule in this cluster is drawn from primary sources (specialist agent instructions, operational guides, maintained maps, launcher config, git history). The secondary synthesis layer (AGENTS.md, UPKEEP_ATLAS.md, AGENT_DOCUMENTATION_UPKEEP_REPORT.md) is outside this cluster and was not consulted, so no rule here is marked `both`; a cross-cluster pass may upgrade some to `both`.

---

### RULE oraclegov-01: The oracle pack is a compressed index, never a second source of truth
1. **Rule as written:** "Do not let this folder become a second source of truth for everything." — `agents/prompthelper-oracle/UPDATE_GUIDE.md` § What Not To Do; reinforced by "Use it as an index into current behavior, not as a second source of truth for the product" (README.md § Purpose), "Treat the oracle docs as a compressed guide, not product-code truth" (SKILL.md § Hard Rules), and "Do not store huge pasted command outputs in this folder. / Do not copy entire source files into the atlas." (UPDATE_GUIDE.md § What Not To Do). ATLAS.md § Primary Source Docs frames itself as "the current source docs this atlas compresses or routes to."
2. **Source class:** primary
3. **Invariant protected:** exactly one authoritative location exists for each fact; the oracle layer holds pointers and compression, so code and owning docs can change without the oracle silently holding a stale duplicate.
4. **Failure prevented:** fork-of-truth drift — copied source/output snapshots in the atlas going stale and being trusted over reality; unbounded atlas growth destroying its value as a fast orientation surface.
5. **Historical origin:** UPDATE_GUIDE.md § Goal states the motivation: "Keep this atlas current without turning it into another drifting documentation island" — the word "another" implies prior documentation islands in this repo drifted before the oracle pack existed. [inferred — the wording is explicit but the prior islands are not named]
6. **Mechanism vs principle:** mechanism: routing tables + file-path lists in ATLAS.md instead of copied content, plus explicit "What Not To Do" prohibitions; principle: a synthesis/orientation layer must route to evidence, not replicate it; portability: high — any project with an agent-facing orientation layer faces the same duplication temptation; alternatives: generated docs (extraction from code), doc linting that flags pasted code blocks, hard size budgets per file; non-applicability: tiny projects where a single doc IS the source of truth, or fully generated documentation that cannot drift by construction.
7. **Activation model:** always-active — constitutional to the pack's existence; enforced at every authoring moment.
8. **Conflicts:** none as a contradiction, but note the internal tension recorded in Cluster observations: the canonical-doc list itself is replicated across README.md, SKILL.md, ATLAS.md, and UPDATE_GUIDE.md, a self-tolerated duplication at the routing layer.

**Git flag:** Which earlier documentation surfaces (ARCHITECTURE.md? GEMINI.md? project_structure.md?) had drifted into "documentation islands" before commit c6b0279 introduced the oracle pack, and did a specific stale-doc incident precede that commit?

---

### RULE oraclegov-02: Repo-local folder is the authoring source of truth; the installed skill folder is a synced mirror with verified parity
1. **Rule as written:** "If you update the oracle docs, edit the repo-local folder first, then sync `~/.codex/skills/prompthelper-oracle/` and verify the copies match before finishing." — `agents/prompthelper-oracle/SKILL.md` § Hard Rules. Reinforced: "Do not treat the installed `~/.codex/skills/prompthelper-oracle/` copy as the authoring source. It is a synced mirror." (UPDATE_GUIDE.md § What Not To Do); "The final `diff -rq` should come back clean before you consider the maintenance work done." and "If writing `~/.codex/skills/` requires approval in the current sandbox, request it rather than skipping the sync." (UPDATE_GUIDE.md § Minimum Verification Commands, Notes); README.md § Source Of Truth; UPDATE_GUIDE.md steps 12–13 extend parity to "the repo-local folder, installed mirror, and nested launcher config all match."
2. **Source class:** primary
3. **Invariant protected:** the copy an agent actually loads at invocation time (`$prompthelper-oracle` reads the installed mirror) is byte-identical to the version-controlled, reviewed copy in the repo.
4. **Failure prevented:** split-brain guidance — an agent invoked via the launcher receiving older or different instructions than what the repo says it should receive; edits authored in the mirror being lost on the next sync; sandboxing friction silently causing the sync step to be skipped.
5. **Historical origin:** present as a concern since the pack's early commits; commit `70d04b9` "Update oracle portability docs" is the most recent touch of UPDATE_GUIDE.md. Whether a drift incident motivated the parity check is unknown. Verified at extraction time: mirror exists and `diff -rq` is clean — the rule is practiced, not aspirational. [inferred for origin; documented for current practice]
6. **Mechanism vs principle:** mechanism: `diff -rq` before sync (to see drift), `cp -a repo-local/. mirror/` (directional sync), `diff -rq` after (must be clean); principle: when an artifact must exist in two places (source vs deployed/installed), declare one authoritative, make sync directional, and verify parity as part of done-ness; portability: high — identical to any source-vs-deployed-config problem (dotfiles, CI config, published packages, agent skill installs); alternatives: symlinks (single physical copy), install scripts with checksums, CI job that fails on drift, packaging/versioned release of the skill; non-applicability: when the runtime can read the repo copy directly (no mirror needed), or when the mirror is generated on demand.
7. **Activation model:** trigger-activated — trigger: any edit to a file in `agents/prompthelper-oracle/`.
8. **Conflicts:** none

**Git flag:** Did installed-mirror drift ever actually cause a wrong oracle answer (look for commits or session notes mentioning mirror drift or `~/.codex/skills` fixes), or was parity checking preventive from the initial skill commit c6b0279?

---

### RULE oraclegov-03: Entrypoint-language changes propagate to the launcher config and all entry surfaces
1. **Rule as written:** "If you change entrypoint language or invocation framing, also check [agents/openai.yaml](./agents/openai.yaml)." — `agents/prompthelper-oracle/SKILL.md` § Hard Rules; UPDATE_GUIDE.md step 9 and § Which File To Update: "Entry-point language or invocation framing changed: update [SKILL.md], [README.md], [ATLAS.md], and [agents/openai.yaml] as needed"; § Sync And Verification: "if you changed entrypoint language, inspect both repo-local and installed `agents/openai.yaml`."
2. **Source class:** primary
3. **Invariant protected:** the launcher-facing description of what the oracle does (display name, short description, default prompt) matches what the skill docs actually instruct, so callers form correct expectations at the point of invocation.
4. **Failure prevented:** invocation-framing drift — the launcher advertising behavior or reading order the skill no longer implements, causing callers to invoke it for the wrong tasks or skip its entry protocol. Verified: `agents/openai.yaml` exists; its `default_prompt` restates the reading-order philosophy ("Start with the oracle atlas and current docs, and use provenance only when needed") and sets `allow_implicit_invocation: false`, so the entry framing is itself a governed behavioral surface, not mere metadata.
5. **Historical origin:** unknown — the launcher-config reminder appears in SKILL.md's "Canonical Responsibilities" entry ("skill entrypoint, hard rules, mirror contract, and launcher-config reminder"), suggesting it was deliberate structure, but no dated motivation found in cluster files. [unknown]
6. **Mechanism vs principle:** mechanism: a nested `agents/openai.yaml` with human-facing strings plus an explicit cross-check step in every entry-language-touching workflow; principle: an agent's invocation surface (name, description, default prompt) is documentation that drifts like any other and must be included in the change-propagation graph; the default prompt can encode the system's usage philosophy so governance is enforced at the moment of entry; portability: high — every skill/tool/MCP registration with a description faces this; alternatives: generating launcher metadata from SKILL.md frontmatter, a parity test that diffs description strings; non-applicability: systems with a single entry surface where the doc IS the registration.
7. **Activation model:** trigger-activated — trigger: a change to entrypoint language or invocation framing anywhere in the pack.
8. **Conflicts:** none

---

### RULE oraclegov-04: Mandated entry reading order — atlas first, then only what it routes you to
1. **Rule as written:** [paraphrase] Read ATLAS.md first; read HEADLESS_PROTOCOL.md only if the task uses CHANNEL.md; "Open only the current doc(s) and repo-root companion doc(s) that [ATLAS.md] routes you to"; use PROVENANCE_INDEX.md only for why-questions. — `agents/prompthelper-oracle/SKILL.md` § First Read (steps 1–4); "Start there rather than building a new search plan from scratch." (SKILL.md § Default Verification Strategy); ATLAS.md § How To Use This Atlas.
2. **Source class:** primary
3. **Invariant protected:** every consultation enters through the routing layer, so the pack's ownership map — not the agent's improvisation — decides which documents are loaded; context spend stays proportional to the question.
4. **Failure prevented:** agents rediscovering the codebase from scratch, loading stale or irrelevant docs, or answering from historical session notes instead of current docs; unbounded context consumption on simple questions.
5. **Historical origin:** unknown — structural since at least the docs-cleanup commit `c799701`; the same order is echoed in the launcher default prompt in `agents/openai.yaml`. [unknown]
6. **Mechanism vs principle:** mechanism: a numbered "First Read" list in the skill entrypoint plus a "How To Use This Atlas" preamble; principle: high-context packs need an enforced entry protocol (a single front door) so reading order is a property of the system, not of each agent's judgment; portability: high — any multi-file agent context pack; alternatives: a single index file that transcludes everything, tooling that auto-loads the routing index at invocation; non-applicability: single-file skills with nothing to route.
7. **Activation model:** always-active — governs every invocation of the skill.
8. **Conflicts:** none

---

### RULE oraclegov-05: Every change class routes to a named owning file (canonical responsibilities + "Which File To Update")
1. **Rule as written:** [paraphrase] UPDATE_GUIDE.md § Canonical Responsibilities assigns each file one scope (SKILL.md: entrypoint/hard rules/mirror contract; ATLAS.md: routing and verification paths; PROJECT_BASELINE.md: architecture; WORKFLOWS_AND_ROUTING.md: provider/model/path behavior; OPERATIONS_AND_PITFALLS.md: troubleshooting; HEADLESS_PROTOCOL.md + CHANNEL.md: exchange contract; PROVENANCE_INDEX.md + dated notes: history; agents/openai.yaml: launcher framing); § Which File To Update then maps twelve change classes to their owning file(s), e.g. "Architecture or file layout changed: update [PROJECT_BASELINE.md]" ... "Protocol or interaction model changed: update [HEADLESS_PROTOCOL.md]". Step 8: "Update only the affected oracle files."
2. **Source class:** primary
3. **Invariant protected:** for any observed change in the product or the pack, there is a deterministic, small set of documents that must absorb it — ownership is never ambiguous, and edits stay minimal.
4. **Failure prevented:** shotgun updates (editing everything, degrading all files) and orphan updates (a change class with no owner, so no doc absorbs it and the pack drifts); duplicate absorption of one fact into multiple files.
5. **Historical origin:** unknown for the table's introduction; commit `c799701` "Clean up prompthelper-oracle docs structure" plausibly formalized the per-file responsibilities. [inferred]
6. **Mechanism vs principle:** mechanism: a change-class → file lookup table inside the maintenance guide; principle: documentation maintenance scales only when ownership is a total function from change types to documents ("trigger routing"); portability: high — the table pattern transfers to any doc set; alternatives: CODEOWNERS-style mapping, frontmatter `owns:` declarations, doc-per-directory conventions; non-applicability: doc sets small enough that one person/agent holds the map in their head — though the table is cheap insurance even then.
7. **Activation model:** trigger-activated — trigger: a change lands that matches one of the enumerated change classes.
8. **Conflicts:** none

---

### RULE oraclegov-06: Ground every doc update in verified repo state before editing (read atlas → check repo → read the change)
1. **Rule as written:** [paraphrase] Update workflow steps 1–3: "Read [ATLAS.md]. / Check current repo state. / Read the changed code or docs." plus § Minimum Verification Commands: "Use commands like these before updating the atlas: `git status --short --branch` / `git log --oneline --decorate -n 20` / `rg -n \"<feature-or-model-name>\" web prompthelper tests README.md GEMINI.md cli_providers_info.md`" — `agents/prompthelper-oracle/UPDATE_GUIDE.md` § Recommended Update Workflow For Terminal Agents, § Minimum Verification Commands. Step 11: "Verify the repo-local edits landed correctly."
2. **Source class:** primary
3. **Invariant protected:** the atlas is updated from observed reality (git state + actual changed code), never from memory of what a session thinks it changed.
4. **Failure prevented:** documenting intended-but-unlanded changes; missing changes made by other sessions since the doc author's last look; describing a feature by its plan rather than by its committed implementation.
5. **Historical origin:** unknown; consistent with the pack-wide verify-against-reality stance since the initial commit. [unknown]
6. **Mechanism vs principle:** mechanism: a pre-edit command checklist (git status, recent log, ripgrep for the feature name across code and top-level docs) followed by a post-edit landed-correctly check; principle: documentation updates are an empirical act — inspect the system's current observable state before and after writing about it; portability: high; alternatives: doc updates generated from commit diffs, CI checks that a doc change references real symbols/paths; non-applicability: none within doc maintenance — this is close to constitutional for truthful docs, though the specific commands are repo-shaped.
7. **Activation model:** trigger-activated — trigger: an oracle/atlas maintenance task begins after coding work.
8. **Conflicts:** none

---

### RULE oraclegov-07: Repo-root companion docs stay first-class owners; the oracle updates after them and only routes to them
1. **Rule as written:** "These remain first-class current sources of truth for the surfaces they own" — `agents/prompthelper-oracle/README.md` § First-Class Repo-Root Companion Docs. Operationalized in UPDATE_GUIDE.md steps 5–7 (change touches entry points/queue dispatch → re-check the three dataflow docs; touches portability → re-check `PORTABILITY.md`; touches pricing → re-check `UNIVERSAL_PRICING.md`) and § Which File To Update: "update `docs/dataflow-README.md`, `docs/dataflow-map.mermaid`, and `docs/dataflow-index.json` / then update the oracle files that summarize or route agents to those docs."
2. **Source class:** primary
3. **Invariant protected:** layering of authority — domain-owning documents (dataflow graph, pricing authority, portability contract) are updated at the owner first; the oracle's summaries and pointers are derivative and updated second, so the pointer never outranks the owner.
4. **Failure prevented:** the routing layer silently absorbing ownership of a surface (recreating the second-source-of-truth problem), or the owner doc being updated while the oracle's summary of it goes stale unnoticed.
5. **Historical origin:** commit `1506b1e` "Update oracle docs for maintained dataflow routing" documents the deliberate wiring of the maintained dataflow docs into oracle routing; `70d04b9` "Update oracle portability docs" documents the same for PORTABILITY.md. [documented that these integrations were dedicated maintenance acts; motive detail inferred]
6. **Mechanism vs principle:** mechanism: conditional re-check steps in the update workflow keyed to touched surfaces, plus an update ordering (owner doc, then routing layer); principle: in a two-tier doc system (owners + index), update flows downhill from owner to index, and the index carries triggers for when to revisit each owner; portability: high; alternatives: index auto-generated from owner-doc metadata, freshness stamps compared in CI; non-applicability: flat doc systems with no synthesis layer.
7. **Activation model:** trigger-activated — trigger: a change touches an owned surface (entry points/queue dispatch, portability/path persistence, pricing/cost semantics).
8. **Conflicts:** none

---

### RULE oraclegov-08: Temporal segregation — current behavior lives in current docs; "why" lives in dated session notes, indexed
1. **Rule as written:** "Current behavior belongs in the current docs and repo-root companion docs. / Dated session files are historical provenance, not default current-state docs. / When behavior changes, update the owning current doc first. / If future 'why changed?' context will matter, add or revise a dated session note and update [PROVENANCE_INDEX.md]." — `agents/prompthelper-oracle/UPDATE_GUIDE.md` § Provenance Policy (also steps 10 and the "New product decisions, bug fixes, or landed commits" row of § Which File To Update; echoed in README.md § Historical Provenance and SKILL.md § Historical Provenance).
2. **Source class:** primary
3. **Invariant protected:** the current-state docs answer "what is true now" without archaeology, while decision context is still preserved — append-only, dated, and indexed — for the questions that need it.
4. **Failure prevented:** two symmetric failures: (a) current docs bloating into changelogs that bury present behavior under history; (b) decision rationale being lost because nothing captures it at change time. Also prevents the quiet failure of writing the session note but forgetting to make the current doc reflect the new state ("update the owning current doc first").
5. **Historical origin:** dated session files begin 2026-03-12, the same date as CHANNEL.md's first example exchange timestamps — the segregated current/historical structure appears to date from the pack's creation and has been continuously practiced through 2026-07-09 (15 dated files). [corroborated — file-naming series + in-file example timestamps are independent signals]
6. **Mechanism vs principle:** mechanism: `RECENT_SESSION_DECISIONS_<date>.md` files plus a topic-organized PROVENANCE_INDEX.md; a note-capture step embedded in the standard update workflow (step 10) with a judgment test ("if future 'why changed?' context will matter"); principle: separate the truth axis (what is) from the history axis (why it became so); write history at decision time, keep it out of the current-state path, and index it; portability: high — equivalent to ADRs + docs, or changelogs + reference docs; alternatives: ADR directories, git commit messages as provenance (weaker: unindexed by topic), issue trackers; non-applicability: throwaway projects where decision archaeology will never pay for itself.
7. **Activation model:** trigger-activated — trigger: a behavior-changing decision, bug fix, or landed commit whose rationale may matter later.
8. **Conflicts:** none

---

### RULE oraclegov-09: Why-did-this-change read path — index → dated note(s) → close the loop at the owning current doc
1. **Rule as written:** "Why a recent behavior changed: start with [PROVENANCE_INDEX.md] / then read the named dated session note(s) / then confirm the current state in the owning current doc" — `agents/prompthelper-oracle/ATLAS.md` § Question Routing; PROVENANCE_INDEX.md § How To Use This Index: "Use this file only for 'why did this change?' or 'which session introduced this?' questions." and "Do not route normal current-state questions through session notes by default." (UPDATE_GUIDE.md § Provenance Policy).
2. **Source class:** primary
3. **Invariant protected:** historical notes are consulted read-only for rationale, and every historical excursion terminates back at a current-state doc — so an agent never treats a dated note's snapshot of behavior as today's behavior.
4. **Failure prevented:** answering a current-state question from a months-old session note (e.g., describing the pre-2026-04-26 emotional-tone CLI route as current after it was rerouted to SDK/ADC — a real hazard visible in the PROVENANCE_INDEX topic list); provenance files becoming a shadow current-doc set.
5. **Historical origin:** the PROVENANCE_INDEX topic structure (each topic lists "current docs" then "historical notes") embodies the loop-closure by construction; introduction date unknown, plausibly the `c799701` structure cleanup. [inferred]
6. **Mechanism vs principle:** mechanism: every topic entry in the index pairs historical notes with the current docs that supersede them; the atlas routing rule makes "confirm in the owning current doc" the mandatory last step; principle: historical records may explain, never define; a read of history must end with a check of the present; portability: high; alternatives: superseded-by headers on ADRs, archive banners, doc status fields; non-applicability: genuinely immutable domains where past statements cannot go stale.
7. **Activation model:** trigger-activated — trigger: a caller asks why behavior changed or which session introduced it.
8. **Conflicts:** none

---

### RULE oraclegov-10: Freshness honesty — never present unverified or historical content as current, and label epistemic status
1. **Rule as written:** "Do not claim a behavior is current unless you verified it or clearly marked it as historical." — `agents/prompthelper-oracle/UPDATE_GUIDE.md` § What Not To Do; paired with "Separate known facts from inference." and "State limitations clearly when something is only documented in the atlas and not freshly re-verified." — HEADLESS_PROTOCOL.md § Default Answer Style.
2. **Source class:** primary
3. **Invariant protected:** every claim carried by the pack or emitted by the oracle bears an implicit or explicit freshness/confidence status, so downstream agents can calibrate trust instead of assuming everything is verified-today.
4. **Failure prevented:** laundering stale atlas content into confident present-tense answers; downstream agents building on an unverified claim as if it were checked; blurring of fact and inference in oracle responses.
5. **Historical origin:** unknown; consistent across authoring guide and answering protocol, suggesting a single design stance. [unknown]
6. **Mechanism vs principle:** mechanism: normative writing rules plus the response template's `Confidence: high|medium|low` and `Verified against: atlas|code|jobs|code+jobs|external-primary-source` fields, which force the status to be declared per answer; principle: an information system serving agents must transmit epistemic metadata (verified vs cached vs inferred), not just content; portability: high; alternatives: last-verified stamps on doc sections, CI freshness checks, confidence annotations in structured outputs; non-applicability: none in agent-facing documentation — this is close to universal.
7. **Activation model:** always-active — applies to every claim written into the pack and every answer emitted.
8. **Conflicts:** none

---

### RULE oraclegov-11: Verify current code when asked what the implementation does today; re-verify against the listed core code areas when the atlas feels stale
1. **Rule as written:** "Verify current code when the question asks what the implementation does today." — `agents/prompthelper-oracle/SKILL.md` § Hard Rules; "If the atlas feels stale, verify against these first." — ATLAS.md § Core Code Areas To Re-Verify (a maintained ~40-path list of code files); ATLAS.md § Quick Verification Paths pairs each question type with the doc AND the specific code files to check.
2. **Source class:** primary
3. **Invariant protected:** code remains the ultimate ground truth for present-tense implementation questions; the atlas only pre-plans the verification route (which files to read), it never substitutes for the reading.
4. **Failure prevented:** answering implementation questions from a compressed doc that has drifted since the last maintenance pass; unbounded exploratory searching when staleness is suspected (the re-verify list bounds where to look first).
5. **Historical origin:** unknown; the Quick Verification Paths list has clearly been maintained incrementally (it references features introduced across the 2026-03→2026-07 session-note range, e.g. the JSON editor overlay and API gateway from 2026-07 notes). [inferred from content dating]
6. **Mechanism vs principle:** mechanism: per-topic file lists ("doc first, then these exact code files, then optional deeper files") plus a fallback core-areas list; principle: a routing doc should compress the *search plan*, not the *answer* — pre-computed verification paths make verify-in-code cheap enough that agents actually do it; portability: high, though each list is repo-specific and is itself a maintenance liability; alternatives: code-anchor links with line numbers (heavier to maintain), symbol-indexed navigation, generated cross-reference indexes; non-applicability: questions about intent/policy rather than implementation, where docs are the primary source.
7. **Activation model:** trigger-activated — trigger: a question asks what the implementation does today, or the atlas feels stale/contradicts observation.
8. **Conflicts:** none

---

### RULE oraclegov-12: Smallest sufficient verification path, with an explicit stop rule and enumerated escalation conditions
1. **Rule as written:** "Use the smallest sufficient verification path and stop when the answer is fully supported." — `agents/prompthelper-oracle/SKILL.md` § Hard Rules; ATLAS.md § Stop Rule: "If the first-pass files answer the question directly, stop there. Do not escalate into bridge policy, factory, SDK adapters, or broad repo search unless:" [the question is explicitly about adapter resolution/fallback; the first-pass files leave a concrete unanswered gap; the answer depends on current policy defaults rather than workflow-specific logic].
2. **Source class:** primary
3. **Invariant protected:** verification effort is bounded and proportional; deep layers (policy, adapters, broad search) are entered only for named reasons, keeping consultation cheap and predictable.
4. **Failure prevented:** context exhaustion and time burn from over-verification; agents wandering into low-level policy code and drawing conclusions from the wrong layer; also prevents under-verification, since "sufficient" and the escape-hatch conditions define when stopping is NOT allowed.
5. **Historical origin:** unknown. [unknown]
6. **Mechanism vs principle:** mechanism: a "Stop Rule" section with three explicit escalation predicates gating the expensive layers; principle: bounded-effort search with declared escalation criteria — proportionality is stated as policy, not left to agent temperament; portability: high for agent workflows generally; alternatives: token/step budgets, tiered verification levels chosen by the caller (see oraclegov-19, which complements this); non-applicability: safety-critical questions where exhaustive verification is mandatory regardless of cost.
7. **Activation model:** always-active — governs every verification episode.
8. **Conflicts:** none — note it is deliberately co-designed with oraclegov-10/11: verify what's asked, but no more.

---

### RULE oraclegov-13: Unstable external facts must be verified from a primary source, never from the atlas
1. **Rule as written:** "If the question depends on unstable external facts such as pricing or official SDK behavior, verify from a primary source." — `agents/prompthelper-oracle/SKILL.md` § Hard Rules; echoed in HEADLESS_PROTOCOL.md § Verification And Escalation ("If the answer depends on unstable external facts, verify from the primary source as required by [SKILL.md].").
2. **Source class:** primary
3. **Invariant protected:** facts whose ground truth lives outside the repo and changes on external schedules (vendor pricing, SDK behavior) are never answered from internal caches.
4. **Failure prevented:** confidently quoting stale vendor pricing or SDK semantics that changed upstream since the docs were written — errors no amount of internal doc maintenance can prevent, because the drift source is external.
5. **Historical origin:** unknown; the repo maintains `UNIVERSAL_PRICING.md` as an internal pricing authority, and this rule acknowledges even that authority's inputs are volatile. [unknown]
6. **Mechanism vs principle:** mechanism: a hard rule naming the volatile categories (pricing, official SDK behavior) plus the `external-primary-source` value in the response template's `Verified against` field; principle: classify facts by where their ground truth lives and by volatility; internally cached copies of externally owned volatile facts always require primary-source re-verification; portability: high; alternatives: TTL stamps on cached external facts, automated re-fetch jobs, refusing to cache volatile facts at all; non-applicability: offline/air-gapped operation where the cached copy is explicitly the best available and must be labeled as such.
7. **Activation model:** trigger-activated — trigger: an answer depends on an externally owned, volatile fact.
8. **Conflicts:** none

---

### RULE oraclegov-14: Specialist tool first — queue UUIDs go to `prompthelper-job-lookup` before any code reading
1. **Rule as written:** "If the caller provides a queue UUID, use the `prompthelper-job-lookup` skill first." — `agents/prompthelper-oracle/SKILL.md` § Hard Rules; ATLAS.md § Quick Verification Paths: "queue job UUID investigation: use `prompthelper-job-lookup` first / only open code if the job payload does not already answer the question."
2. **Source class:** primary
3. **Invariant protected:** concrete-instance questions (this specific job) are answered from the instance's own recorded data via the purpose-built tool before any generalization from code is attempted.
4. **Failure prevented:** expensive, error-prone code-level reconstruction of what a specific run did when the run's payload already records it; misdiagnosis from reasoning about code paths the job never took.
5. **Historical origin:** unknown. [unknown]
6. **Mechanism vs principle:** mechanism: a hard rule keyed to an observable input pattern (a UUID in the request) routing to a sibling skill; principle: route instance-diagnostics to instance data (logs/records/lookups) before source-code inference; specialist tools outrank general exploration for their domain; portability: high; alternatives: runbooks ("check the dashboard first"), observability-first triage policies; non-applicability: when no instance telemetry exists, code inference is all there is.
7. **Activation model:** trigger-activated — trigger: the caller's request contains a queue UUID.
8. **Conflicts:** none

---

### RULE oraclegov-15: External adjunct skills are subordinate — consult only after ownership is mapped, never authoritative over oracle docs
1. **Rule as written:** "Do not treat external adjuncts as authoritative for PromptHelper routing, provider/model/path behavior, pricing, portability, queue semantics, or bridge policy." and "Consult external adjuncts only after the oracle atlas has identified the current PromptHelper owners and verification path." — `agents/prompthelper-oracle/SKILL.md` § External Adjuncts; README.md § External Adjuncts ("External adjuncts do not override PromptHelper oracle docs, feature-integration rules, bridge policy, provider routing, pricing, portability, queue behavior, or maintained dataflow docs."); ATLAS.md routes: "if surfaced, `$fullstack-dev` may be used as an adjunct checklist only."
2. **Source class:** primary
3. **Invariant protected:** a strict authority ordering between project-specific knowledge and generic external checklists — generic advice is applied only inside a frame already established by project-owned docs.
4. **Failure prevented:** a generic full-stack review skill overriding project-specific contracts (pricing rules, queue semantics, bridge policy) with plausible-but-wrong general best practices; agents reaching for the generic tool before understanding which project surface owns the question. Verified: `agents/external-skills/README.md` exists.
5. **Historical origin:** unknown; the specific naming of MiniMax `$fullstack-dev` suggests the rule was written when that adjunct was introduced. [inferred]
6. **Mechanism vs principle:** mechanism: subordination clauses in three entry docs enumerating the domains the adjunct may not override, plus an ordering constraint (ownership mapped first); principle: generic/external knowledge sources get an explicit rank below project-owned sources, and sequencing enforces it (project frame first, generic checklist second); portability: high — applies to any project mixing general-purpose agent skills with project-specific docs; alternatives: not installing external skills at all, or wrapping them so they only receive pre-framed questions; non-applicability: greenfield work with no established project-specific contracts to protect.
7. **Activation model:** trigger-activated — trigger: an external adjunct skill is being considered for a task.
8. **Conflicts:** none

---

### RULE oraclegov-16: Consultation/implementation mode boundary — no product-code edits during oracle use unless the task explicitly changes mode
1. **Rule as written:** "Do not edit product code while using this skill unless the task explicitly changes from consultation to implementation." — `agents/prompthelper-oracle/SKILL.md` § Hard Rules; README.md § Boundaries; HEADLESS_PROTOCOL.md § Default Writable Surface: "repo writes outside the oracle folder only if the task explicitly changes from consultation to implementation."
2. **Source class:** primary
3. **Invariant protected:** advisory activity and mutating activity are distinct modes with an explicit, caller-visible transition — an oracle answering questions never quietly becomes an agent changing the system it is describing.
4. **Failure prevented:** side-effect edits during a "just asking" session (uncommitted surprises, broken state, conflicts with the caller's concurrent work); ambiguity about which agent owns a change.
5. **Historical origin:** unknown. [unknown]
6. **Mechanism vs principle:** mechanism: a hard rule requiring the mode switch to be explicit in the task, mirrored in the CHANNEL request template's `Editable scope: CHANNEL-only | oracle-folder | repo` field so the caller declares the mode up front; principle: read/advise and write/implement are separate privileges; escalation between them must be explicit, never inferred; portability: high — foundational for any consultative agent; alternatives: enforced read-only sandboxes for consult mode (which oraclegov-18 says is the real control), separate consult vs implement agent identities; non-applicability: single-agent workflows where consultation and implementation are intentionally one continuous task.
7. **Activation model:** always-active — a standing prohibition throughout every oracle engagement, lifted only by the explicit mode-change trigger.
8. **Conflicts:** none

---

### RULE oraclegov-17: Narrow default writable surface — CHANNEL.md only, widened to the oracle folder solely in maintenance mode
1. **Rule as written:** "read access: full repository / write access by default: [CHANNEL.md] only / write access during atlas maintenance: the whole `agents/prompthelper-oracle/` folder" — `agents/prompthelper-oracle/HEADLESS_PROTOCOL.md` § Default Writable Surface; SKILL.md § Hard Rules: "For file-based exchanges, keep writes confined to [CHANNEL.md] unless the task is atlas maintenance."; CHANNEL.md: "If the sandbox is locked down, this should be the main writable file."
2. **Source class:** primary
3. **Invariant protected:** the blast radius of a consultation is one append-only exchange file; even the oracle's own docs are writable only in a declared maintenance mode; wide read + narrow write asymmetry holds at all times.
4. **Failure prevented:** an oracle session corrupting docs, code, or state anywhere in the repo; unauditable writes (everything an exchange produces lands in one known file); scope creep from answer-writing into doc-editing without a declared mode change.
5. **Historical origin:** unknown; CHANNEL.md's retained real exchanges (2026-03-12, 2026-05-02) show the confined-surface protocol in genuine use. [documented for practice; unknown for origin]
6. **Mechanism vs principle:** mechanism: one designated append-only markdown file as the entire default write surface, with a three-tier scope ladder (CHANNEL-only → oracle-folder → repo) that maps onto declared task types; principle: least-privilege writes for agents, with privilege tiers bound to declared task modes rather than granted ambiently; portability: high; alternatives: response-only APIs (no file writes at all), per-task temp dirs, OS/harness-level write ACLs; non-applicability: agents whose task is inherently repo-wide mutation.
7. **Activation model:** always-active — the default surface governs every file-based exchange; the maintenance widening is the built-in triggered exception (trigger: task type `atlas-maintenance`).
8. **Conflicts:** none

---

### RULE oraclegov-18: Markdown states the policy; the sandbox is the actual enforcement
1. **Rule as written:** "That is the actual blast-radius control. The markdown files only describe the policy." — `agents/prompthelper-oracle/UPDATE_GUIDE.md` § Recommended Sandbox Configuration (which specifies: repo read allowed; default write limited to CHANNEL.md; maintenance mode allows writes to the whole oracle folder); README.md § Boundaries: "markdown files are guidance, not a permission boundary."
2. **Source class:** primary
3. **Invariant protected:** honesty about the enforcement model — the write-scope rules of oraclegov-16/17 are known to be advisory as text, so the pack demands the caller's sandbox be configured to make them mechanical, and never lets documentation masquerade as a security boundary.
4. **Failure prevented:** false confidence that instructions alone constrain an agent; misconfigured harnesses granting repo-wide write during what was believed to be a confined consultation; conversely, over-locked sandboxes silently blocking legitimate maintenance (the guide names the maintenance-mode allowance explicitly).
5. **Historical origin:** unknown; the unusually candid phrasing suggests direct experience with instruction-only boundaries being insufficient, but no incident is cited. [inferred]
6. **Mechanism vs principle:** mechanism: a "Recommended Sandbox Configuration" section translating the documentary policy into concrete harness permission settings; principle: policy documents must distinguish description from enforcement, and safety-relevant rules need a mechanical enforcement layer beneath the textual one; portability: high — arguably the most portable insight in the cluster; alternatives: permission allowlists, filesystem ACLs, CI guards, git hooks; non-applicability: fully trusted single-operator setups where advisory guidance is deemed sufficient by choice — though the rule's whole point is to make that choice explicit.
7. **Activation model:** always-active — the description/enforcement distinction holds constitutively; the sandbox recommendation applies whenever any agent operates against the pack.
8. **Conflicts:** none — it deliberately subordinates the authority of every other markdown rule in this cluster to configuration, which is a stated hierarchy, not a contradiction.

**Git flag:** Was the "actual blast-radius control" language added after an incident of out-of-scope writes during an oracle session, or present from the protocol's introduction? (Diff UPDATE_GUIDE.md across its five commits, esp. c799701.)

---

### RULE oraclegov-19: Structured exchange contract — requests declare verification level and editable scope; responses declare confidence and verification basis; the oracle honors the caller's level
1. **Rule as written:** [paraphrase] Request blocks must carry `Task type`, `Verification level: atlas-only | verify-in-code | verify-in-code-and-jobs`, and `Editable scope: CHANNEL-only | oracle-folder | repo`; response blocks must carry `Confidence: high | medium | low` and `Verified against: atlas | code | jobs | code+jobs | external-primary-source`; "Respect the caller's `Verification level`." — `agents/prompthelper-oracle/HEADLESS_PROTOCOL.md` § Request Format, § Response Format, § Verification And Escalation; templates duplicated in CHANNEL.md.
2. **Source class:** primary
3. **Invariant protected:** every cross-agent exchange carries machine-readable metadata about how much verification was requested, how much was performed, and what may be written — cost, trust, and blast radius are negotiated explicitly per exchange.
4. **Failure prevented:** the oracle over-verifying (wasting the caller's time) or under-verifying (caller assumes code-checked when it was atlas-only); scope disputes about what the oracle was allowed to touch; answers whose reliability cannot be assessed downstream. Verified in practice: CHANNEL.md retains two real exchanges (2026-03-12, 2026-05-02) that fully populate these fields, including `Verified against: code` and concrete test commands run.
5. **Historical origin:** protocol templates present with dated example from 2026-03-12 (pack creation era); a substantive real exchange from 2026-05-02 demonstrates sustained use with the full field set. [documented — dated in-file evidence of the protocol in genuine use]
6. **Mechanism vs principle:** mechanism: typed markdown request/response templates appended to a single channel file; principle: inter-agent Q&A should be a contract with explicit service levels (verification tier) and permissions (editable scope), and answers must self-report their evidential basis; portability: high — the field set transfers to any agent-to-agent or human-to-agent consultation protocol; alternatives: structured JSON APIs, tool-call schemas, issue templates; non-applicability: interactive same-context conversations where negotiation happens naturally in dialogue.
7. **Activation model:** trigger-activated — trigger: a file-based exchange via CHANNEL.md is initiated.
8. **Conflicts:** none

---

### RULE oraclegov-20: Single-role documents with explicit non-overlap clauses
1. **Rule as written:** "Current behavior routing and verification paths live in [SKILL.md] and [ATLAS.md]. This file is not a second routing index." — `agents/prompthelper-oracle/HEADLESS_PROTOCOL.md` § Scope; the same discipline appears as one-line role statements atop other files (CHANNEL.md: "Use this file as the narrow writable request/response surface referenced by [SKILL.md] and [HEADLESS_PROTOCOL.md]") and in UPDATE_GUIDE.md § Canonical Responsibilities assigning each file exactly one job.
2. **Source class:** primary
3. **Invariant protected:** each document has one declared role and actively refuses adjacent roles, so content has an unambiguous home and readers/maintainers cannot be misled by a partially duplicated secondary copy.
4. **Failure prevented:** convergent drift — two files each maintaining half-overlapping routing content that inevitably diverge; maintenance updates landing in the wrong file because both plausibly own the topic.
5. **Historical origin:** commit `c799701` "Clean up prompthelper-oracle docs structure" plausibly introduced or tightened the role separation; the defensive phrasing "not a second routing index" reads like a correction of an observed tendency. [inferred]
6. **Mechanism vs principle:** mechanism: scope sections and negative role declarations ("this file is not X") at the top of each doc; principle: documents should declare not only what they own but what they explicitly do NOT own, especially when adjacent to a sibling doc with an overlapping-looking topic; portability: high and cheap; alternatives: doc frontmatter with `owns:`/`does-not-own:` fields, index-enforced uniqueness; non-applicability: single-doc systems.
7. **Activation model:** always-active — constitutional structure of the doc set.
8. **Conflicts:** partial tension (not a contradiction): despite the single-role discipline, the canonical-doc list and several hard rules are intentionally replicated across README.md, SKILL.md, ATLAS.md, and UPDATE_GUIDE.md; the "Which File To Update" table acknowledges this by requiring multi-file updates for entry-language changes. Redundancy is tolerated at the entry layer while being prohibited for content — the boundary between the two is implicit, not stated.

**Git flag:** Did HEADLESS_PROTOCOL.md (or CHANNEL.md) previously contain routing content that was removed in c799701 "Clean up prompthelper-oracle docs structure", motivating the "not a second routing index" clause?

---

## Cluster observations

**Structural patterns observed as rules-in-practice.** The pack is a worked example of a layered documentation system for agents: a front door with mandated reading order (SKILL.md First Read), a routing index that compresses search plans rather than answers (ATLAS.md), single-role files with negative scope declarations, a temporal split between current docs and dated provenance notes with a topic index bridging them, an exchange file that doubles as a living archive of real protocol use, and a maintenance guide that treats doc updates as an empirical procedure (verify repo state → edit owner → edit router → sync mirror → verify parity). Nearly every file opens with a purpose/scope statement and cross-references its authority relationships explicitly.

**Freshness practices.** Freshness is handled by segregation and labeling rather than by per-section timestamps: current docs carry no last-verified stamps; instead, anything historical is quarantined into dated files, and the honesty rule ("do not claim a behavior is current unless you verified it or clearly marked it as historical") plus the response-template `Verified against` field carry the epistemic load at read/answer time. The dated session files (2026-03-12 → 2026-07-09, 15 files) show sustained roughly-weekly-to-monthly maintenance cadence. CHANNEL.md's two retained exchanges (2026-03-12 example, 2026-05-02 real review) are themselves freshness evidence that the protocol is live.

**Verified-real mechanisms.** The installed mirror `~/.codex/skills/prompthelper-oracle/` exists and matched the repo-local folder exactly at extraction time (clean `diff -rq`, including the nested launcher config) — the strongest available evidence that the sync-and-parity procedure is actually followed. All repo-root companion docs, the external-skills README, and the api-gateway README referenced by routing rules exist. Nothing in this cluster was found to be aspirational.

**Anomalies.**
- Intentional redundancy at the entry layer: the canonical-doc list appears near-identically in README.md, SKILL.md, ATLAS.md, and UPDATE_GUIDE.md, and several hard rules (mirror sync, openai.yaml check, provenance policy) are triplicated. This coexists with a strong anti-duplication rule for content. The system appears to accept N-way duplication of *pointers* (cheap to keep aligned, high value at every entry point) while prohibiting duplication of *facts*. That distinction is nowhere stated explicitly — a candidate refinement for the framework phase.
- CHANNEL.md accumulates real exchanges indefinitely with no stated retention/archival policy; at scale this would bloat the default-loaded protocol surface. Possibly an unaddressed gap rather than a rule.
- The `Minimum Verification Commands` ripgrep line hardcodes repo-specific search roots (`web prompthelper tests README.md GEMINI.md cli_providers_info.md`) — a maintenance liability if the layout changes; no rule assigns ownership of keeping that command line current.
- ATLAS.md's Quick Verification Paths (~200 lines of file lists) is the pack's largest maintenance liability and the place drift would concentrate; the Core Code Areas list is its own hedge against that ("if the atlas feels stale, verify against these first") — a self-aware design.

**Candidate do-not-generalize items.**
- The specific field vocabularies (`atlas-only | verify-in-code | verify-in-code-and-jobs`, `Verified against:` values) are shaped by this repo's atlas/code/jobs triad; the *pattern* (declared verification tiers, self-reported basis) generalizes, the vocabulary does not.
- The `~/.codex/skills/` mirror path and `cp -a` + `diff -rq` idiom are environment-specific (Codex-style skill installation); generalize only the source-vs-mirror parity principle (oraclegov-02).
- `prompthelper-job-lookup`-first routing (oraclegov-14) generalizes only to "instance telemetry before code inference," not to any specific tool.
- The named external adjunct (MiniMax `$fullstack-dev`) and its domain-exclusion list are project-specific; generalize the subordination-and-sequencing principle only.
- The 12-row "Which File To Update" table contents are project-specific; the table *form* (total mapping from change classes to owning docs) is the generalizable artifact.
