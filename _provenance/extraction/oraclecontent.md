# Extraction: oraclecontent

- **Cluster key:** oraclecontent
- **Cluster title:** Oracle content summaries as truthfulness mechanisms
- **Files covered:**
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/PROJECT_BASELINE.md (148 lines, read fully)
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/WORKFLOWS_AND_ROUTING.md (666 lines, read fully)
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/OPERATIONS_AND_PITFALLS.md (328 lines, read fully)
- **Extraction date:** 2026-07-12
- **Verification performed (read-only):** all doc-referenced paths checked (`PORTABILITY.md`, `services/api-gateway/README.md`, `docs/dataflow-map.mermaid`, `docs/dataflow-index.json`, `scripts/normalize_stored_history_paths.py`, `prompthelper/providers/subprocess_watchdog.py`, `web/server/json-blend/__tests__/fixtures/condense-planner-parity.json`, `agents/playwright/PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md`, `agents/prompthelper-job-lookup/`) — all exist. Rollback commit `e45566f` exists dated 2026-03-21 exactly as documented; tag `checkpoint-pre-condense-v6b` exists. `git log --follow` on all three files shows continuous co-update with code commits (e.g., `05611f1` touches queue code + tests + PROJECT_BASELINE + OPERATIONS_AND_PITFALLS + ATLAS + PROVENANCE_INDEX + a dated session-decisions file in one commit).

---

### RULE oraclecontent-01: Tripartite content partition by volatility and question type
1. **Rule as written:** [paraphrase] Oracle knowledge is split across three content documents: PROJECT_BASELINE.md (stable system shape and seams), WORKFLOWS_AND_ROUTING.md (volatile per-workflow behavior and routing policy), OPERATIONS_AND_PITFALLS.md (traps, debugging, interpretation rules) — the file titles and top-level structure of all three files.
2. **Source class:** primary
3. **Invariant protected:** Each class of question has one home; slow-changing architectural facts are not interleaved with fast-changing behavior notes, so update churn concentrates in the volatile files.
4. **Failure prevented:** A monolithic summary where every behavior change forces a full-document review, and where stale volatile detail contaminates trust in stable architectural claims.
5. **Historical origin:** Commit `c799701` "Clean up prompthelper-oracle docs structure" (2026-05-01) appears in the history of PROJECT_BASELINE.md and OPERATIONS_AND_PITFALLS.md; that this commit established the three-way split is a plausible reading, not confirmed. [inferred]
6. **Mechanism vs principle:** mechanism: three sibling markdown files in one agent directory, named for their content class; principle: partition maintained knowledge by volatility and question type so update cost tracks change rate; portability: high — any documentation system can layer stable/volatile/pitfall content; alternatives: single doc with per-section freshness stamps; wiki namespaces; volatility tags on sections; non-applicability: small corpora where partition overhead exceeds the benefit, or projects too young to know which facts are stable.
7. **Activation model:** phase-dependent — condition: the knowledge corpus is mature/large enough that stable shape and volatile behavior have measurably different change rates.
8. **Conflicts:** none

**Git flag:** Did commit `c799701` (2026-05-01, "Clean up prompthelper-oracle docs structure") create the three-file split, and what structure preceded it? What problem did the restructuring respond to?

### RULE oraclecontent-02: Single-owner delegation — summaries name the authoritative document instead of duplicating it
1. **Rule as written:** "`PORTABILITY.md` owns the current export/import protocol and model/cache checklist." — PROJECT_BASELINE.md § System Shape (Portability boundary); also "`services/api-gateway/README.md` is its source of truth, including the endpoint contracts, security boundary, and capture-template protocol" (same section); "Use `PORTABILITY.md` as the current source of truth" — OPERATIONS_AND_PITFALLS.md § Portability And Snapshot Transfer.
2. **Source class:** primary
3. **Invariant protected:** Exactly one document is authoritative per topic; the oracle summary carries orientation plus a pointer, never a competing copy of the owned detail.
4. **Failure prevented:** Divergent duplicate protocols where a stale summary copy contradicts the owner doc and agents cannot tell which one wins.
5. **Historical origin:** unknown [unknown]. Both `PORTABILITY.md` and `services/api-gateway/README.md` verified to exist.
6. **Mechanism vs principle:** mechanism: explicit "owns" / "is its source of truth" sentences embedded at the point where a topic is summarized, including cross-linking summary entities into the maintained map's namespace ("In the maintained dataflow graph it is nodes `API_GATEWAY_INTAKE` and `API_GATEWAY_DELIVERY`"); principle: summaries declare subordination to a named owner document rather than restating owned content; portability: high — ownership sentences work in any doc system; alternatives: front-matter ownership metadata, doc registries, link-only stubs; non-applicability: single-document projects with no ownership hierarchy.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE oraclecontent-03: Dated change anchors — "current behavior after the YYYY-MM-DD change"
1. **Rule as written:** "Current Gemini CLI/OAuth watchdog status after the 2026-04-30 change" — WORKFLOWS_AND_ROUTING.md § Bridge Model-Operation Events; also "after the 2026-05-30/31 changes", "after the 2026-04-28 rollout" (same section); "Jobs enqueued before the origin filter landed (2026-07-09) have NULL origin and remain visible everywhere." — OPERATIONS_AND_PITFALLS.md § API Gateway Jobs And Master Feed Visibility.
2. **Source class:** primary
3. **Invariant protected:** Every freshness-sensitive claim is pinned to the date of the change that made it true, so any artifact, run, or memory can be compared against that date to decide whether the claim applies.
4. **Failure prevented:** Undated "current behavior" prose that silently becomes false, and misdiagnosis of pre-change artifacts against post-change rules (e.g., treating a pre-2026-07-09 NULL-origin job as a filter bug).
5. **Historical origin:** The dated anchors correspond to real commits: `5306878` "Document Gemini CLI watchdog rollout" appears in both files' history; `890379c`/`05611f1` (origin filter + its docs) dated 2026-07-09 in git, matching the doc's parenthetical date. [documented]
6. **Mechanism vs principle:** mechanism: inline "after the YYYY-MM-DD change/rollout" phrases in section headers and lead sentences, plus a pervasive "Current …" / "now" present-tense voice marking freshness-sensitive statements; principle: timestamp behavioral claims with the change event that made them true, not the doc's edit date; portability: high; alternatives: per-section last-verified stamps, changelog links, version-range annotations; non-applicability: content that is definitionally timeless (math, external standards) or docs regenerated from source on every build.
7. **Activation model:** trigger-activated — trigger: a landed change that alters behavior readers might know from an earlier era.
8. **Conflicts:** none

### RULE oraclecontent-04: Era-aware interpretation of historical artifacts — absence-of-field rules keyed to change dates
1. **Rule as written:** "absence on an older run does not imply zero; it may mean the run predated the normalization/surfacing changes" — OPERATIONS_AND_PITFALLS.md § Cost Interpretation; also "older CLI/OAuth runs predate these sidecars, so absence alone does not prove the provider returned clean output" (§ Gemini CLI JSON Failure Debugging); "absence on older runs may mean the run predates the 2026-05-30 metadata persistence rather than that thinking was disabled" (§ JsonBlend Debugging); "older April 2026 runs may still show emotional tone on `cli + oauth_cli`" — WORKFLOWS_AND_ROUTING.md § Image2ImageJson Emotional Tone Context.
2. **Source class:** primary
3. **Invariant protected:** Persisted artifacts are interpreted against the code era that produced them, not against current code; a missing field on an old artifact is evidence of era, not of value.
4. **Failure prevented:** False regression reports and wrong debugging conclusions drawn from old runs that legitimately lack fields, sidecars, or routes introduced later.
5. **Historical origin:** unknown for the convention itself; individual instances carry their own dates (2026-05-30 metadata persistence, April 2026 route change). [inferred — the recurrence across independent topics suggests a deliberate house style]
6. **Mechanism vs principle:** mechanism: explicit "absence does not imply X; the run may predate Y" sentences co-located with each telemetry/schema description; principle: when persisted data outlives code changes, documentation must ship era-interpretation rules alongside current-behavior claims; portability: high wherever systems retain historical artifacts (databases, run logs, telemetry); alternatives: schema-version fields in the artifacts themselves, migration backfills that eliminate eras; non-applicability: systems that migrate or discard all historical data on every schema change.
7. **Activation model:** trigger-activated — trigger: a schema/telemetry/routing change that leaves previously persisted artifacts lacking the new shape.
8. **Conflicts:** none

### RULE oraclecontent-05: Intentionality markers on surprising behavior ("This is not a bug")
1. **Rule as written:** "…are intentionally hidden from the master-interface result feed and recent-runs rail via the `excludeOrigins=api` list filter. This is not a bug." — OPERATIONS_AND_PITFALLS.md § API Gateway Jobs And Master Feed Visibility; also "formatting differences against the stored request/result text are expected and intentional" (§ JSON Editor Overlay And Monaco); "do not treat a collapsed historical replay panel as missing composite data" (§ Mixed-Model Result Interpretation); "a failed current job with non-null cost … do not treat that as a display regression" (§ Cost Interpretation).
2. **Source class:** primary
3. **Invariant protected:** Deliberate behavior that superficially resembles a defect stays labeled as deliberate, so future agents neither "fix" it nor report it.
4. **Failure prevented:** Documentation-driven regressions: an agent reverses an intentional design (unhiding API jobs, "fixing" diff formatting) because the behavior pattern-matches a bug.
5. **Historical origin:** The feed-exclusion instance is dated: filter landed 2026-07-09 (`05611f1`), and the "not a bug" doc text landed in the same/adjacent commits (`05611f1`, `890379c`). Whether an actual false bug report motivated the phrasing is unknown. [corroborated for the practice existing at change time; inferred for motivation]
6. **Mechanism vs principle:** mechanism: explicit "intentional / not a bug / expected / do not treat as regression" sentences placed in the pitfalls doc under symptom-shaped headings; principle: document intent at exactly the places where behavior looks wrong, framed from the symptom the reader will observe; portability: high; alternatives: code comments at the implementing site, WONTFIX issue links, decision records; non-applicability: behavior that looks exactly as expected needs no marker — blanket use would dilute the signal.
7. **Activation model:** trigger-activated — trigger: shipping a deliberate behavior that predictably presents as a defect symptom.
8. **Conflicts:** none

### RULE oraclecontent-06: Live-state source-of-truth pointers for facts more volatile than the doc
1. **Rule as written:** "use local vLLM `/model` as the source of truth for the active served model" — WORKFLOWS_AND_ROUTING.md § Image2ImageJson (Candidate generation); also "older Qwen vLLM model names can still appear as compatibility fallback constants or explicit env overrides, but should not be treated as the live default" (same section); "verify the configured base URL reports healthy `/health`, `/ready`, and `/model` responses" (§ Camera geometry context).
2. **Source class:** primary
3. **Invariant protected:** Facts that change faster than the document's update cadence (the actively served model) are never asserted as constants; the doc points to a live query instead.
4. **Failure prevented:** Agents hard-coding or trusting a stale model name from docs or leftover code constants when the actually-served model has changed.
5. **Historical origin:** Commit `2d704b6` "Align vLLM guidance with Gemma 4 service" appears in WORKFLOWS_AND_ROUTING.md history, suggesting the pointer replaced a previous named-model constant after a service migration. [corroborated — doc text acknowledges superseded Qwen constants + git commit shows a realignment event]
6. **Mechanism vs principle:** mechanism: "use <live endpoint> as the source of truth" sentences, plus explicit warnings that surviving code constants are compatibility fallbacks, not the live default; principle: for volatile runtime facts, document the query that yields the current value, not the value itself; portability: high — applies to versions, endpoints, feature flags, deployed configs; alternatives: generated docs refreshed from the live system, status dashboards; non-applicability: facts pinned by the project itself (e.g., a deliberately pinned dependency — see oraclecontent-15 — is a constant worth documenting).
7. **Activation model:** risk-scale-dependent — condition: the fact's volatility exceeds the document's realistic update cadence.
8. **Conflicts:** none

### RULE oraclecontent-07: Atlas self-distrust clause for repo state — verify live before answering
1. **Rule as written:** "Do not rely on any historical branch or untracked-file snapshot in this atlas. Before answering a question that depends on current repo state: run `git status --short --branch` … treat any old session-specific dirtiness notes as historical only." — OPERATIONS_AND_PITFALLS.md § Local Repo State Check.
2. **Source class:** primary
3. **Invariant protected:** The document's authority is explicitly scoped: it is authoritative for behavior and pitfalls, never for the current dirtiness/branch state of the working tree.
4. **Failure prevented:** An oracle agent answering "file X is untracked / branch is Y" from an embedded snapshot that was true only in the session that wrote it.
5. **Historical origin:** unknown; the phrase "old session-specific dirtiness notes" implies such notes previously existed in the atlas and went stale. [inferred]
6. **Mechanism vs principle:** mechanism: a dedicated closing section instructing a specific live command (`git status --short --branch`) before any repo-state answer, and demoting all in-doc state snapshots to historical; principle: a maintained summary must carve out and disclaim the categories of fact it cannot keep current, and prescribe the live check that replaces it; portability: high — every long-lived doc has an equivalent "check reality first" category; alternatives: forbidding state snapshots in the doc entirely, auto-expiring session notes; non-applicability: immutable/archived documents that make no currency claim at all.
7. **Activation model:** always-active
8. **Conflicts:** none

**Git flag:** Did a concrete incident (a wrong answer sourced from stale session-state notes) precede the addition of the "Local Repo State Check" section, and when was it added?

### RULE oraclecontent-08: Per-topic code/doc anchor lists as verification targets
1. **Rule as written:** "Practical verification targets: — direct-form defaults and selectors: `web/components/input-form/useInputFormController.ts` …" — WORKFLOWS_AND_ROUTING.md § JsonBlend (Practical verification targets); also "Primary code/doc anchors:" (§ Portable Path Model) and the "Repo Areas Worth Knowing Cold" file list — PROJECT_BASELINE.md § Repo Areas Worth Knowing Cold.
2. **Source class:** primary
3. **Invariant protected:** Every behavioral summary remains falsifiable: the exact implementing files are named so a claim can be re-verified against current code instead of trusted on faith.
4. **Failure prevented:** Unfalsifiable prose whose drift from code is undetectable; agents guessing at implementation sites and verifying the wrong file.
5. **Historical origin:** unknown [unknown]. Spot-checked several listed paths; they exist.
6. **Mechanism vs principle:** mechanism: bulleted file-path lists ("anchors", "verification targets") appended per topic, grouped by concern; principle: pair every summarized claim with the source location that can confirm or refute it; portability: high; alternatives: inline permalinks, doc tests, literate references generated from code; non-applicability: docs describing external systems whose source is unavailable.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE oraclecontent-09: Rollback coordinates recorded alongside deliberate behavior changes
1. **Rule as written:** "Rollback reference: blanked schema-fill template values were introduced in `e45566f` … 2026-03-21. Restore that commit's `blankSchemaTemplateValues(...)` path in `web/server/image2image-json/run.ts` to switch back." — WORKFLOWS_AND_ROUTING.md § Image2ImageJson (CLIP behavior); also "rollback tag for the pre-condense state: `checkpoint-pre-condense-v6b`" (§ V6b condense stage).
2. **Source class:** primary
3. **Invariant protected:** When behavior was deliberately reversed or a risky stage added, the precise commit/tag and code path needed to restore the alternative remain recorded and executable.
4. **Failure prevented:** Irreversible-in-practice changes: a future regression needing the old behavior with nobody able to locate which commit held it or what the restore path is.
5. **Historical origin:** Verified: commit `e45566f` exists, dated 2026-03-21, message "Blank schema-fill template values for candidate prompts" — exactly matching the doc; tag `checkpoint-pre-condense-v6b` exists. [documented]
6. **Mechanism vs principle:** mechanism: inline "Rollback reference:" sentences naming commit hash, date, function, and file, plus pre-change checkpoint tags for larger stages; principle: document the undo coordinates of contested or risky decisions at decision time, while they are cheap to record; portability: high in any VCS-backed project; alternatives: revert-ready feature flags, ADRs with "how to reverse" sections; non-applicability: trivially re-derivable changes, or systems without stable history.
7. **Activation model:** trigger-activated — trigger: a deliberate behavior reversal, or landing a risky new stage whose rollback may be needed.
8. **Conflicts:** none

### RULE oraclecontent-10: Transitional values flagged with their retirement condition
1. **Rule as written:** "the `180s` ceiling is intentionally temporary and should be reduced after live queue evidence confirms the activity states are useful" — WORKFLOWS_AND_ROUTING.md § Bridge Model-Operation Events; echoed as "the current `180s` Gemini CLI hard ceiling is transitional and should be trimmed after live queue verification" — OPERATIONS_AND_PITFALLS.md § Bridge Model-Operation Event Troubleshooting.
2. **Source class:** primary
3. **Invariant protected:** Provisional constants are visibly marked as provisional, together with the named evidence that should trigger their revision — the doc carries its own future-update instruction.
4. **Failure prevented:** A transitional safety value silently ossifying into perceived design intent, or being "corrected" prematurely before the evidence it awaits exists.
5. **Historical origin:** Introduced with the 2026-04-30 watchdog change (commit `5306878` "Document Gemini CLI watchdog rollout" in both files' history). [documented]
6. **Mechanism vs principle:** mechanism: "intentionally temporary … should be reduced after <evidence>" phrasing repeated in both the routing doc and the pitfalls doc; principle: temporary decisions are documented with an explicit expiry/retirement condition rather than as bare facts; portability: high; alternatives: TODO/FIXME with issue links, feature-flag expiry dates, calendar-based review reminders; non-applicability: values that are genuinely final; also weakens if retirement conditions are never acted on (see git flag).
7. **Activation model:** trigger-activated — trigger: adopting a value known to be provisional pending named evidence.
8. **Conflicts:** none

**Git flag:** The 180s ceiling was flagged transitional on 2026-04-30 and is still documented as transitional on 2026-07-12 (~10 weeks). Has any commit revisited or trimmed it, and does the project ever retire values whose documented retirement condition fires? This tests whether the retirement-condition mechanism actually functions.

### RULE oraclecontent-11: Scope-limiting statements pre-empting overgeneralization
1. **Rule as written:** "do not describe the `2200` runtime-context cap as a global prompt budget" — WORKFLOWS_AND_ROUTING.md § Image2ImageJson (Prompt-context shaping, Operational takeaway); also "The `Convert to Paragraph` changes are global only for the run-page convert button flow. They are not automatically global for every possible manual job…" — OPERATIONS_AND_PITFALLS.md § Convert To Paragraph Scope; "it is not a global cross-job quota governor" — WORKFLOWS_AND_ROUTING.md § JsonBlend; "this `avoid` stripping is conversion-only" (§ Convert To Paragraph).
2. **Source class:** primary
3. **Invariant protected:** Each narrow fact carries its negative space: the most tempting over-broad reading is explicitly stated and denied at the point of documentation.
4. **Failure prevented:** Agents propagating a local cap/behavior as a global rule in answers, code, or downstream docs — a truth-decay mode where a fact stays literally true but its scope inflates.
5. **Historical origin:** unknown [inferred — recurrence across at least four unrelated topics indicates house style rather than coincidence]
6. **Mechanism vs principle:** mechanism: "do not describe X as…", "applies only to…", "not automatically global…" sentences co-located with the fact; principle: document what a fact does NOT cover whenever its name or surface suggests broader scope; portability: high; alternatives: precise naming that encodes scope, scope tables; non-applicability: facts whose scope is unambiguous from context.
7. **Activation model:** trigger-activated — trigger: a narrowly-scoped change whose name, UI surface, or symptom suggests global scope.
8. **Conflicts:** none

### RULE oraclecontent-12: Explicit coverage-boundary enumerations for partially rolled-out mechanisms
1. **Rule as written:** "Current rollout coverage boundary: covered: … covered locally but outside the shared bridge recorder: … deferred: … legacy/deprecated: …" — WORKFLOWS_AND_ROUTING.md § Bridge Model-Operation Events; mirrored as "Important limits:" list — OPERATIONS_AND_PITFALLS.md § Bridge Model-Operation Event Troubleshooting ("one-shot `run_single.py` fallback does not have live bridge-event forwarding…").
2. **Source class:** primary
3. **Invariant protected:** For any mechanism that exists on some execution paths and not others, the in/out/deferred/legacy sets are enumerated explicitly, so absence of the mechanism on a path is interpretable.
4. **Failure prevented:** Missing events/telemetry on an uncovered path being diagnosed as breakage; agents extending coverage assumptions to paths that were deliberately deferred.
5. **Historical origin:** Grew with the streaming/events rollout (commits `173bd70` "Update oracle docs for streaming rollout", `22dfaa9`, `5306878` in file history). [corroborated — multiple dated rollout commits plus the doc's own dated anchors]
6. **Mechanism vs principle:** mechanism: four-state classification lists (covered / covered-but-local / deferred / legacy-deprecated) plus "Important limits" and "Important limitation" blocks restating the uncovered set; principle: partial rollouts must document their boundary as data, because uncovered paths look identical to broken paths; portability: high for any incremental migration; alternatives: capability matrices, feature-flag dashboards; non-applicability: all-at-once switchovers with no mixed state.
7. **Activation model:** trigger-activated — trigger: a capability rollout that is incremental, leaving mixed covered/uncovered paths in production.
8. **Conflicts:** none

### RULE oraclecontent-13: "Operational takeaway" distillation blocks
1. **Rule as written:** "Operational takeaway: if a future timeout regression appears, verify the seconds-to-milliseconds conversion before chasing auth, region, or model selection" — OPERATIONS_AND_PITFALLS.md § Image2ImageJson CLIP And Schema-Template Debugging; the "Operational takeaway:" block recurs 4+ times in WORKFLOWS_AND_ROUTING.md (§ Manual batch, § Prompt-context shaping, § Seedance condenser).
2. **Source class:** primary
3. **Invariant protected:** Detail-dense sections end with the compressed decision-relevant residue — the one action or interpretation the reader must retain even if the details go stale.
4. **Failure prevented:** Readers extracting the wrong operative conclusion from dense factual sections; the actionable rule being lost when details are skimmed or partially outdated.
5. **Historical origin:** unknown [unknown]
6. **Mechanism vs principle:** mechanism: a labeled "Operational takeaway:" bullet block closing detail sections; principle: separate durable guidance from perishable detail by explicitly compressing each section into its action; portability: high; alternatives: TL;DR headers, summary-first ordering, key-point callouts; non-applicability: sections that are already single-fact.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE oraclecontent-14: Systematic disambiguation of near-identical concepts and artifacts
1. **Rule as written:** "`jobs.request_json` is the original queued request … A run folder `request.json` is the concrete execution request … and may reflect a selected candidate rather than the top-level request." — PROJECT_BASELINE.md § Queue Model (Important distinction); also "There are two different concepts to keep straight: provider selection … execution path…" — WORKFLOWS_AND_ROUTING.md § Execution Path Model; "There are two distinct JsonBlend surfaces to keep separate" (§ JsonBlend); "Keep render virtualization and retained-data windowing distinct" — PROJECT_BASELINE.md § Web UI Layout And Appearance; repeated in OPERATIONS_AND_PITFALLS.md § Queue Job Inspection and § JsonBlend Debugging.
2. **Source class:** primary
3. **Invariant protected:** Pairs of things that share a name, shape, or surface are documented as explicit contrasts wherever either member appears, so agents never treat one as evidence about the other.
4. **Failure prevented:** Conflation errors: reading a per-candidate `request.json` as the user's request, moving presentation logic into behavior seams, debugging the wrapper as if it were the direct surface.
5. **Historical origin:** unknown for the convention; the request_json distinction appears in both PROJECT_BASELINE.md and OPERATIONS_AND_PITFALLS.md, i.e., considered important enough to duplicate across the partition. [inferred]
6. **Mechanism vs principle:** mechanism: labeled "Important distinction:" / "two concepts to keep straight" contrast blocks, restated in every document where the confusable pair is load-bearing; principle: name-collisions and look-alike artifacts are a documented hazard class; the doc's job is to make the contrast explicit at each point of use; portability: high; alternatives: renaming to eliminate the collision (often impossible for persisted data), glossaries; non-applicability: domains without confusable twins.
7. **Activation model:** trigger-activated — trigger: two artifacts/concepts sharing a name or surface such that one is routinely mistaken for the other.
8. **Conflicts:** none

### RULE oraclecontent-15: Pitfalls pinned with reproduction versions and exhausted remedies
1. **Rule as written:** "a diff editor created inside a `display:none` ancestor permanently loses viewport word wrap … (reproduced on monaco 0.52 and 0.55; `updateOptions`, `diffWordWrap`, `layout()`, and model resets do not recover it)" — OPERATIONS_AND_PITFALLS.md § JSON Editor Overlay And Monaco; also "Pinned project version: `@google/gemini-cli@0.27.4` … later auto-updates may destabilize workflows" (§ Gemini CLI Stability) and "Gemini CLI is pinned in project docs to `@google/gemini-cli@0.27.4` as the known stable version" — WORKFLOWS_AND_ROUTING.md § Gemini Path Policy.
2. **Source class:** primary
3. **Invariant protected:** Each recorded trap carries the conditions under which it was reproduced (versions) and the remedies already tried and failed, so its continued applicability can be re-evaluated later and failed fixes are not retried.
4. **Failure prevented:** Re-derivation of an expensive trap from scratch; wasted retries of already-exhausted remedies; blind trust in a trap note after the pinned versions are long gone.
5. **Historical origin:** Monaco note added with the JSON editor overlay work (commit `697d2a6` "Update oracle atlas for the JSON editor diff overlay" in file history). [documented for when; the debugging effort behind it is implied by the exhausted-remedy list]
6. **Mechanism vs principle:** mechanism: pitfall entries embedding reproduced-on versions, the list of non-working remedies, the resulting hard rule ("Do not reintroduce `@monaco-editor/react` for diff views"), and rationale-bearing version pins; principle: a pitfall record must be falsifiable and self-aging — state when/where it was true and what was already tried, not just the prohibition; portability: high; alternatives: linked issue trackers with repro cases, regression tests encoding the trap; non-applicability: transient traps cheaper to rediscover than to document.
7. **Activation model:** trigger-activated — trigger: an expensive-to-rediscover trap is reproduced and worked around.
8. **Conflicts:** none

### RULE oraclecontent-16: Anti-regression contracts naming coupled surfaces and guarding tests
1. **Rule as written:** "Treat result-feed smoothness as a coupled set of surfaces, especially `ResultTimelineScroller.tsx`, … When changing this area, include focused checks around `web/lib/__tests__/master-result-timeline-retention.test.ts`, …" — PROJECT_BASELINE.md § Web UI Layout And Appearance (Master result feed anti-regression contract); also "anti-regression coverage lives in `web/server/image2image-json/__tests__/region-clip-debug.test.ts`" — WORKFLOWS_AND_ROUTING.md § Region-aware CLIP and CLIPSeg routing policy.
2. **Source class:** primary
3. **Invariant protected:** Known-fragile areas are documented as a contract: the coupled file set, the invariants that must survive edits, and the named tests that must be run when touching them.
4. **Failure prevented:** A locally-correct edit to one surface of a coupled set regressing a distant behavior (input lag after deep scrolling) because the coupling and its guard tests were invisible.
5. **Historical origin:** Commit `83a8f1e` "Document master result feed retention guardrails" appears in PROJECT_BASELINE.md history, indicating the contract was added as a deliberate guardrail-documentation act; whether a production regression preceded it is unconfirmed. [documented for the addition; inferred for the motivating incident]
6. **Mechanism vs principle:** mechanism: a named "anti-regression contract" block in the baseline doc listing coupled files, behavioral invariants, and specific test paths to run; principle: encode fragile-area coupling and its verification obligations in documentation that agents read before editing, not only in test infrastructure; portability: high; alternatives: CODEOWNERS-gated review, path-triggered CI suites, lint rules; non-applicability: loosely-coupled areas where any-file edits are safe.
7. **Activation model:** risk-scale-dependent — condition: surfaces with demonstrated coupled-regression risk (multi-file behavior emergent from several modules).
8. **Conflicts:** none

### RULE oraclecontent-17: Embedded adoption checklists for extending a mechanism to new coverage
1. **Rule as written:** "Future workflow adoption checklist: verify the workflow's production default is SDK/ADC … add a focused worker/protocol or queue-forwarding test before depending on live status events … validate with focused tests, `cd web && npm run lint`, … and build when TypeScript runtime files change" — WORKFLOWS_AND_ROUTING.md § Bridge Model-Operation Events.
2. **Source class:** primary
3. **Invariant protected:** Extending a partially-rolled-out mechanism to a new workflow follows a documented verification procedure, so coverage claims in the docs stay true as coverage grows.
4. **Failure prevented:** New adopters wiring a workflow into the events system incompletely (hints dropped in replay, unbounded event volume, CLI/OAuth leaking into SDK) and silently invalidating the documented coverage boundary.
5. **Historical origin:** Part of the streaming/events rollout documentation (commits `173bd70`, `5306878` era). [corroborated]
6. **Mechanism vs principle:** mechanism: a "Future workflow adoption checklist" bullet procedure inside the topic section, ending in concrete validation commands; principle: docs describing extensible mechanisms should embed the extension procedure and its acceptance checks, making future growth self-verifying; portability: high; alternatives: scaffolding scripts, CI conformance suites for adopters, PR templates; non-applicability: closed mechanisms not intended to gain adopters.
7. **Activation model:** trigger-activated — trigger: adopting the shared mechanism for a workflow not yet covered.
8. **Conflicts:** none

### RULE oraclecontent-18: Side-effect constraints on verification and debugging itself
1. **Rule as written:** "avoid live CLI/auth checks unless the user explicitly approves touching local auth/session state" — OPERATIONS_AND_PITFALLS.md § Bridge Model-Operation Event Troubleshooting; also "parse-candidate sidecars intentionally include candidate text for local debugging; do not paste them into reports unless the user asks and secrets/content sensitivity has been considered" (§ Gemini CLI JSON Failure Debugging); "interactive CLI sessions can update the installed version unexpectedly" (§ Gemini CLI Stability).
2. **Source class:** primary
3. **Invariant protected:** The act of verifying reality must not itself mutate sensitive state (auth sessions, pinned tool versions) or exfiltrate sensitive content (raw model text) — truth-checking is bounded.
4. **Failure prevented:** A diagnostic session invalidating local OAuth state, silently upgrading a pinned CLI, or leaking prompt/response content into shared reports.
5. **Historical origin:** unknown [inferred — the CLI auto-update warning reads like learned experience, but no dated evidence in these files]
6. **Mechanism vs principle:** mechanism: explicit consent gates ("unless the user explicitly approves") and content-sensitivity gates written into the debugging procedures; principle: verification procedures carry their own safety envelope — observations that can mutate state or move sensitive data require explicit authorization; portability: high, especially for agent-executed operations; alternatives: read-only diagnostic tooling, sandboxed reproduction environments; non-applicability: fully stateless, non-sensitive verification.
7. **Activation model:** risk-scale-dependent — condition: verification touches mutable auth/session state, auto-updating tools, or sensitive content.
8. **Conflicts:** none

### RULE oraclecontent-19: Recurring procedures delegated to maintained skills, not restated as prose
1. **Rule as written:** "If the caller gives you a queue job UUID, use the `prompthelper-job-lookup` skill." — OPERATIONS_AND_PITFALLS.md § Queue Job Inspection.
2. **Source class:** primary
3. **Invariant protected:** A recurring lookup procedure has one executable, separately-maintained home; the pitfalls doc routes to it rather than duplicating steps that would drift.
4. **Failure prevented:** Stale step-by-step lookup instructions in the summary diverging from the actual queue schema/tooling; each agent improvising its own inspection procedure.
5. **Historical origin:** unknown [unknown]. Verified `agents/prompthelper-job-lookup/` exists — the mechanism is real, not aspirational.
6. **Mechanism vs principle:** mechanism: a conditional routing sentence ("if the caller gives you X, use skill Y") followed only by interpretation caveats for manual fallback; principle: procedures that recur should live as maintained executable units, with docs providing routing plus manual-fallback interpretation rules; portability: medium — requires an agent/skill or script infrastructure; alternatives: runbooks, make targets, CLI subcommands; non-applicability: one-off procedures, or environments without an executable-procedure substrate.
7. **Activation model:** trigger-activated — trigger: caller presents a queue job UUID (generally: a recognized recurring-procedure input).
8. **Conflicts:** none

### RULE oraclecontent-20: Fixed-code vs persistent-damage separation — pitfall entries outlive their fixes
1. **Rule as written:** "pre-fix jobs may still point at already-corrupted upload files — the code fix prevents future corruption but does not restore damaged historical uploads" — OPERATIONS_AND_PITFALLS.md § VirtualCinematographer Debugging (Important historical note); also "A serious bug existed where VC preprocessing copied the downscaled artifact back onto the original upload path. That was fixed." — WORKFLOWS_AND_ROUTING.md § VirtualCinematographer (Critical bug fix).
2. **Source class:** primary
3. **Invariant protected:** After a data-corrupting bug is fixed, documentation preserves both facts: the code no longer corrupts, and previously-corrupted persisted data still exists; the pitfall entry is retained as a historical hazard, not deleted as resolved.
4. **Failure prevented:** Deleting the pitfall on "it's fixed" grounds and then misdiagnosing degraded historical outputs as a live regression; or conversely, re-fixing already-fixed code.
5. **Historical origin:** Commit `39a8e38` "Document VC video asset import safeguards" appears in both WORKFLOWS_AND_ROUTING.md and OPERATIONS_AND_PITFALLS.md history. [documented for the safeguard documentation; the bug itself is asserted in-doc without a date]
6. **Mechanism vs principle:** mechanism: paired statements — routing doc records the fix and current intended behavior; pitfalls doc retains an "Important historical note" describing surviving damage and the forensic checks (`ffprobe`, `sha256sum`) to detect it; principle: bug lifecycle and data lifecycle are documented separately; a fix closes the bug but opens a historical-data era that must remain documented; portability: high wherever bugs can damage persisted state; alternatives: data-repair migrations that eliminate the era, tombstone markers on damaged records; non-applicability: stateless systems where a fix leaves no residue.
7. **Activation model:** trigger-activated — trigger: fixing a bug that corrupted persisted data which was not (or cannot be) retroactively repaired.
8. **Conflicts:** none

### RULE oraclecontent-21: Legacy labeling of code surfaces that remain present but are not targets
1. **Rule as written:** "Treat these as legacy/deprecated project surfaces rather than target production coverage: `aistudio_api_key`, `googleai/*`, direct Google AI API-key Genkit branches" — OPERATIONS_AND_PITFALLS.md § Gemini API Key Removal; also "legacy/deprecated: Google AI API-key Gemini paths … Vertex ADC is the intended direct Google backend" — WORKFLOWS_AND_ROUTING.md § Bridge Model-Operation Events (rollout coverage boundary).
2. **Source class:** primary
3. **Invariant protected:** Code paths that still exist in the tree but are off-strategy are explicitly classified as legacy, so presence-in-code is never read as endorsement or as required coverage.
4. **Failure prevented:** Agents extending, testing, or documenting deprecated paths as if they were production targets; new work targeting the wrong backend because the old path still compiles and runs.
5. **Historical origin:** Tied to the ADC-first direction ("Current repo direction supports ADC-first Gemini", § Gemini API Key Removal); exact inception unknown. [inferred]
6. **Mechanism vs principle:** mechanism: "treat as legacy/deprecated … rather than target production coverage" classification sentences plus a named intended replacement ("Vertex ADC is the intended direct Google backend"); principle: documentation must record strategic direction over code paths, because code cannot express its own deprecation to a reader who only sees that it works; portability: high; alternatives: deprecation annotations in code, compiler warnings, removal; non-applicability: codebases that delete deprecated paths immediately.
7. **Activation model:** trigger-activated — trigger: a strategic direction change that leaves superseded paths physically present in the code.
8. **Conflicts:** none

### RULE oraclecontent-22: Seam-ownership boundaries with do-not-fork clauses route changes to the owning module
1. **Rule as written:** "visual placement, density, radius, compact layout, and palette-scope work belongs in layout components or appearance-scoped CSS … do not fork product behavior between `classic`, `compact`, and `prototype-dark`" — PROJECT_BASELINE.md § Web UI Layout And Appearance (Important boundary); also "feed refresh behavior is queue/dataflow behavior, not input-form controller behavior" (same section).
2. **Source class:** primary
3. **Invariant protected:** The documented decomposition (which module owns which concern) stays true because agents are routed to the owning seam before they edit; behavior stays single-sourced across presentation variants.
4. **Failure prevented:** Behavior drift between UI variants after someone patches one layout; presentation edits landing in the controller and vice versa, eroding the documented architecture until the baseline doc is false.
5. **Historical origin:** Boundary language appears after the InputForm controller refactor era (commits `7409b21` "Update oracle docs for InputForm controller refactor", `f708b4b` "Split compact appearance from dark theme" in PROJECT_BASELINE.md history). [corroborated]
6. **Mechanism vs principle:** mechanism: "Important boundary" blocks stating concern-to-module ownership plus explicit "do not fork behavior between variants" prohibitions; principle: a baseline document defends its own accuracy by routing future changes to the seams it describes — ownership statements are self-preserving; portability: medium-high — requires an architecture with intentional seams; alternatives: lint boundaries, module visibility rules, ADRs; non-applicability: pre-architecture prototypes where seams are still fluid.
7. **Activation model:** trigger-activated — trigger: a change request ambiguous between presentation-variant work and shared-behavior work.
8. **Conflicts:** none

### RULE oraclecontent-23: Reproduction recipes eliminate masking variables before verification
1. **Rule as written:** "if parity matters, clear: `PROMPTHELPER_GEMINI_API_KEY`, `GEMINI_API_KEY`, `GOOGLE_API_KEY` before launching the bridge so API-key fallback cannot hide a Vertex problem" — OPERATIONS_AND_PITFALLS.md § Gemini SDK ADC Reproduction Outside Frontend; also "do not assume the standalone shell inherited the frontend env; if needed, source `web/.env.local`" (same section) and the parity note in WORKFLOWS_AND_ROUTING.md § Camera geometry context ("standalone Python bridge scripts do not automatically inherit the frontend env").
2. **Source class:** primary
3. **Invariant protected:** When behavior is reproduced outside its native environment, the recipe controls the variables (env inheritance, silent fallbacks) that could make a broken path look healthy or a healthy path look broken.
4. **Failure prevented:** False verification: an API-key fallback silently masking a Vertex/ADC failure, or a missing env var producing a failure that does not exist in the real frontend path.
5. **Historical origin:** unknown [inferred — the specificity of "cannot hide a Vertex problem" suggests a lived debugging episode, but no dated evidence in these files]
6. **Mechanism vs principle:** mechanism: step-by-step standalone-reproduction sections listing env vars to source, vars to clear, and the exact provider/model/path to force; principle: verification against reality requires isolating the path under test — fallbacks and environment deltas are masking variables that must be explicitly neutralized; portability: high for any system with fallback chains or env-dependent routing; alternatives: hermetic test harnesses, fallback-disabled debug modes; non-applicability: systems with no fallback behavior and no environment sensitivity.
7. **Activation model:** trigger-activated — trigger: reproducing or verifying production behavior from outside its native environment (standalone script, eval harness).
8. **Conflicts:** none

### RULE oraclecontent-24: Co-commit discipline — oracle content docs update atomically with behavior changes
1. **Rule as written:** [paraphrase] Not written in these files; observed in git history: behavior-changing commits update code, tests, and the oracle content docs together — e.g., `05611f1` (2026-07-09) touches `web/server/queue/*` code, three test files, PROJECT_BASELINE.md, OPERATIONS_AND_PITFALLS.md, ATLAS.md, PROVENANCE_INDEX.md, and a dated RECENT_SESSION_DECISIONS file in one commit.
2. **Source class:** primary
3. **Invariant protected:** The content summaries never lag the code they summarize by more than zero commits for documented behaviors; doc state and code state share atomic history.
4. **Failure prevented:** The classic doc-drift mode where behavior changes land and documentation is updated later or never, leaving an interval where the oracle asserts falsehoods.
5. **Historical origin:** Corroborated across many commits in all three files' `git log --follow` output: mixed code+doc commits (`05611f1`, `890379c`, `39a8e38`, `e1c52be`, `80ffb1f`, `716a8a6`) alternate with pure doc-sync commits (`97a8431`, `db70a86`, `d8fe695` "docs: align oracle and architecture with current state"). [corroborated]
6. **Mechanism vs principle:** mechanism: same-commit updates of code, tests, content docs, atlas/index, and a dated session-decisions file; periodic dedicated "sync/align" commits as backstop; principle: documentation freshness is enforced at change time (atomic with the change) rather than by scheduled review; portability: high — reviewable in any VCS workflow; alternatives: CI checks requiring doc paths in behavior PRs, doc-review cadences, generated docs; non-applicability: docs intentionally maintained on a slower cadence (tutorials, marketing) where atomic coupling is overhead.
7. **Activation model:** always-active
8. **Conflicts:** none

**Git flag:** Is the co-commit discipline mandated by an instruction file (UPDATE_GUIDE.md sits in the same directory) or merely habitual? Measure: what fraction of behavior-changing commits since 2026-03 include oracle doc updates in the same commit vs. in trailing "sync" commits (`db70a86`, `d8fe695` suggest catch-up syncs happen)?

---

## Cluster observations

**Structural pattern of each document.**
- *PROJECT_BASELINE.md* is the stable-shape layer: system surfaces, architecture layers, seams and their ownership boundaries, the queue model, and a "Repo Areas Worth Knowing Cold" pointer list. It contains the anti-regression contract for the most fragile UI area and the load-bearing artifact disambiguation (jobs.request_json vs run-folder request.json). It carries almost no dates — stability is implied by its charter, with a "now" voice for recently-moved seams.
- *WORKFLOWS_AND_ROUTING.md* is the volatile layer and carries nearly all the freshness machinery: dated change anchors ("after the 2026-04-30 change"), rollout coverage boundaries (covered/deferred/legacy), transitional values with retirement conditions, rollback commits/tags, adoption checklists, per-topic "Practical verification targets", and "Operational takeaway" distillations.
- *OPERATIONS_AND_PITFALLS.md* is the interpretation layer: it is organized by symptom ("If a job exists in the queue but does not show…"), heavily uses intentionality markers ("This is not a bug"), era-interpretation rules for historical artifacts, reproduction recipes with masking-variable control, verification safety constraints, and closes with the atlas self-distrust clause (Local Repo State Check).

**Freshness practices observed.** Freshness is anchored to *change events*, not doc-edit dates: no file-level "last verified" stamp exists in any of the three files; instead, individual claims carry the date of the change that made them true, and git co-commits keep the "Current …" voice honest. The complement is a systematic set of aging valves: era-interpretation rules for old artifacts, "older X can still appear but is not the live default" notes, live-endpoint source-of-truth pointers for the most volatile facts, and the explicit repo-state disclaimer. The net effect: the documents are written to *fail safe as they age* — a reader comparing artifact dates to anchor dates can detect staleness locally.

**Anomalies / notable points.**
- OPERATIONS_AND_PITFALLS.md refers to itself as "this atlas" (§ Local Repo State Check) while a separate ATLAS.md exists in the same directory — the term "atlas" evidently names the whole oracle document system, not just ATLAS.md. Terminology ambiguity worth resolving in synthesis.
- The oracle directory also contains ATLAS.md, UPDATE_GUIDE.md, PROVENANCE_INDEX.md, SKILL.md, CHANNEL.md, HEADLESS_PROTOCOL.md, README.md, and 16 dated RECENT_SESSION_DECISIONS_*.md files (2026-03-12 through 2026-07-09) — the content summaries examined here are one tier of a larger layered system (other clusters own those files). Co-commits show PROVENANCE_INDEX.md and dated session files updating alongside the content docs, implying a provenance/decision-log tier feeding these summaries.
- The 180s transitional watchdog ceiling has been flagged "intentionally temporary" since 2026-04-30 with no evidence in these files of revisiting — the retirement-condition mechanism may be write-only in practice (git flag on oraclecontent-10).
- Every doc-referenced mechanism spot-checked was real: files, rollback commit (hash, date, and message match the doc exactly), rollback tag, skill directory. Zero aspirational references found — unusually high doc-to-reality fidelity for a specimen of this size.
- WORKFLOWS_AND_ROUTING.md embeds a measured performance justification for a route change ("about 28.7s on CLI/OAuth to about 7.2s on SDK/ADC") — decisions are recorded with the evidence that motivated them, which also lets a future reader re-test the premise.

**Candidate do-not-generalize items.**
- The specific four-state coverage vocabulary (covered / covered-but-local / deferred / legacy-deprecated) is shaped by this project's incremental bridge rollout; the *principle* (enumerate the boundary) generalizes, the exact taxonomy should not be prescribed.
- The "Repo Areas Worth Knowing Cold" list and canonical model-name tables are project inventory, not upkeep philosophy — carrying inventories inside a framework would itself create staleness liabilities.
- The skill-redirect mechanism (oraclecontent-19) presumes an agent-skill substrate; generalize only as "recurring procedures get one executable home."
- The zero-file-level-timestamp practice works here *because* co-commit discipline is strong (oraclecontent-24); recommending change-anchored freshness without atomic doc-commit discipline would be unsafe — the two mechanisms are a coupled pair and should be generalized together.
- The domain-interpretation guidance (e.g., "do not treat CLIP winner alone as the true semantic winner") is product analytics, not documentation upkeep; excluded from rules deliberately.
