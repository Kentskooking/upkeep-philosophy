# Group: interpretation-pitfalls — Pitfalls, status labeling, and interpretation guardrails

**Scope.** This group consolidates the specimen's defenses against misreading: mechanisms that keep agents from mistaking residue for live behavior (legacy/status labeling, deprecated-identifier end-states), from judging old artifacts by new semantics (era boundaries, requested-vs-effective fields), from misreading absence as breakage (coverage boundaries), from conflating look-alikes, and from re-paying debugging costs already paid (failure-mode registries, pinned pitfalls, post-fix damage notes, verification baselines, healthy-vs-regression contrasts, verbatim recipes, fragile-zone contracts, freeze lists, debug-path isolation). 23 rules were originally assigned, consolidating into 15 principles; following the 2026-07-12 adjudication, P-08 (oraclecontent-15) is merged into P-provenance-records-10 — its heading remains below as a stub — while P-03 absorbed oraclecontent-03 from P-freshness-live-truth-07, leaving 14 active principles carrying 23 rules. All principles stand on primary evidence; none is recent-synthesis-only.

---

### P-interpretation-pitfalls-01: Status-label retired and non-primary surfaces in live docs; never erase all mention
- **Statement:** When a mechanism, path, or control is retired or non-primary but its residue remains visible in code, scripts, or diagnostics, mark its status explicitly (legacy / compatibility / deprecated / debug-only) in every live document that mentions it — do not delete all mention, and do not leave status implicit.
- **Merged from:** root-05, oraclecontent-21, dataflow-03 — three costumes of one invariant: retired env gates marked "legacy note" in root docs; off-strategy code paths classified "legacy/deprecated ... rather than target production coverage" in oracle docs; per-path status annotation (maintained/compat/deprecated/debug) in the dataflow map.
- **Sources:**
  - README.md § LLM Bridge Runtime (primary)
  - ARCHITECTURE.md § 10 (Legacy note) (primary)
  - project_structure.md § Runtime Configuration (Bridge) (primary)
  - agents/prompthelper-oracle/OPERATIONS_AND_PITFALLS.md § Gemini API Key Removal (primary)
  - agents/prompthelper-oracle/WORKFLOWS_AND_ROUTING.md § Bridge Model-Operation Events (rollout coverage boundary, legacy/deprecated class) (primary)
  - docs/dataflow-README.md § Important caveats + per-node `notes` in docs/dataflow-index.json (primary)
  - archive/GEMINI_archive_2026-07-12.md, Phase 6.3.3 entry amended in place with "later retired in Phase 12" (primary — the principle applied retroactively to a historical log entry)
  - UPKEEP_ATLAS.md reconciliation flag on the SSE contradiction (secondary — acknowledges the conflict below; not an independent statement of the principle, so not counted as corroboration)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Presence-in-code is never read as endorsement or liveness; agents encountering residue of a retired/non-primary surface can classify it as inert, compat-only, or debug-only without experimentation, and neither resurrect it nor delete residue that compatibility paths still need.
- **Failure prevented:** An agent sets a dead env gate expecting effect, re-implements a removed gate, extends a compatibility wrapper or debug shortcut as if primary, targets a deprecated backend because it still compiles, or "cleans up" references a legacy path still needs — the two symmetric errors (resurrect vs. over-delete) both stem from unlabeled status.
- **Historical origin:** root-05: env-gate removals around `a9e565c` (2026-03-06) and `3bdf6e5` (2026-03-09), legacy notes in all three root docs afterward [corroborated]. dataflow-03: caveats accreted with dated migrations (`3bd7f4f` 2026-04-23, `f7cae91` 2026-05-31, `890379c` 2026-07-09) [corroborated]. oraclecontent-21: tied to the ADC-first direction, inception unknown [inferred]. Archaeology: the Phase-12 SSE deletion is `a935bef` (2026-04-23) [documented] — see Conflicts.
- **Mechanism vs principle:** mechanism(s) observed: "Legacy note" paragraphs in each mentioning doc; "treat as legacy/deprecated ... rather than target production coverage" classification sentences naming the intended replacement; map-level caveat lists plus per-node status notes; retroactive amendment of archived log entries; principle: retirement is an explicit documented state, not an absence — while references survive anywhere, live docs must say "this is dead/non-primary and why it still appears"; portability: high — works in any doc system; alternatives: status enums on nodes, deprecation registries, runtime warnings when legacy knobs are set, code-level deprecation annotations; non-applicability: retirements that remove every reference atomically, greenfield systems with no legacy surface.
- **Activation model:** trigger-activated — trigger/condition: a control/path/route is decommissioned, retained as compat, or superseded strategically while references remain visible.
- **Conflicts:** one, documented — ARCHITECTURE.md's stale "global and per-job" SSE claim vs. dataflow-README's Phase-12 removal statement (full detail in returned conflicts list and Group notes).
- **Do-not-generalize:** no

### P-interpretation-pitfalls-02: Prescribe the sanctioned end-state for deprecated identifiers
- **Statement:** For every deprecated or risky identifier that retains references, state the correct residual form (compatibility-alias-only, rollback-only, retain-until-intentional-migration) so surviving references are checkable against a normative target and sanctioned residue is distinguishable from regressions.
- **Merged from:** dataflow-13 (kept separate from P-01: labeling says *what* a thing is; this legislates *what its residue must look like*, making cleanup verifiable — a distinct, stronger invariant).
- **Sources:**
  - docs/model-inventory.md § Current Risk Flags + per-entry `Status:` lines (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Each deprecated identifier has a stated acceptable residual form; a grep hit on it can be judged sanctioned or regressive without reconstructing the migration's intent.
- **Failure prevented:** A deprecated ID is wrongly "cleaned up" (breaking a compatibility alias) or wrongly left live (sent to a vendor API as a dead model) — without the prescribed end-state both errors look identical.
- **Historical origin:** The gemini-3-pro-preview flag corresponds to `5f1f494` (2026-05-30, "Replace deprecated Gemini 3 Pro preview routing"); the qwen3 retention note entered at `2d704b6` (2026-06-12, diff verified). [corroborated]
- **Mechanism vs principle:** mechanism(s) observed: a "Current Risk Flags" section in the model inventory plus per-entry Status lines defining acceptable residual usage; principle: deprecation documentation states not just what is deprecated but what surviving references must look like — a checkable acceptance criterion for cleanup; portability: high; alternatives: lint allowlists for legacy identifiers, deprecation tickets with acceptance criteria, comments at each alias site; non-applicability: hard-cutover migrations with zero retained compatibility.
- **Activation model:** trigger-activated — trigger/condition: a vendor or the project deprecates/replaces an identifier while references remain in the codebase.
- **Conflicts:** none
- **Do-not-generalize:** no

### P-interpretation-pitfalls-03: Era-boundary annotations — interpret persisted artifacts by the semantics that produced them
- **Statement:** When a change alters the semantics or shape of persisted artifacts without migrating the old ones, record the era boundary (date or migration marker) and the interpretation rule alongside current-behavior claims: absence, zero, or null on an older artifact is evidence of era, not of value. On the write side, timestamp freshness-sensitive behavioral claims with the date of the change event that made them true ("current behavior after the YYYY-MM-DD change"), never the document's edit date — so any artifact, run, or reader memory can be compared against the anchor to decide which era's semantics apply.
- **Merged from:** oraclecontent-04, decisions-12 — the same rule in two costumes: oracle-pitfalls prose ("absence on an older run does not imply zero") and session-record era notes ("pre-2026-05-30 artifacts rather than disabled thinking"); several sentences are near-duplicates across the two file families. Absorbed at the 2026-07-12 adjudication: oraclecontent-03 (formerly P-freshness-live-truth-07, "Pin freshness-sensitive claims to the dated change event") — the write side of the same era-decidability mechanism; its own record conceded "the anchor doubles as an era boundary for interpreting persisted artifacts."
- **Sources:**
  - agents/prompthelper-oracle/OPERATIONS_AND_PITFALLS.md § Cost Interpretation; § Gemini CLI JSON Failure Debugging; § JsonBlend Debugging (primary)
  - agents/prompthelper-oracle/WORKFLOWS_AND_ROUTING.md § Image2ImageJson Emotional Tone Context (primary)
  - agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_06_03.md § JsonBlend Thinking Metadata; also 04_18, 04_27, 07_09 records (primary)
  - agents/prompthelper-oracle/WORKFLOWS_AND_ROUTING.md § Bridge Model-Operation Events — "Current Gemini CLI/OAuth watchdog status after the 2026-04-30 change"; "after the 2026-05-30/31 changes"; "after the 2026-04-28 rollout" (primary — inherited from P-freshness-live-truth-07)
  - agents/prompthelper-oracle/OPERATIONS_AND_PITFALLS.md § API Gateway Jobs And Master Feed Visibility — "Jobs enqueued before the origin filter landed (2026-07-09) have NULL origin and remain visible everywhere." (primary — inherited)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Historical artifacts are interpreted under the code era that produced them, never under today's semantics; a missing field on an old run is read as version skew; and every freshness-sensitive claim is pinned to the change event that made it true, so readers can locally decide whether a given artifact or memory predates or postdates the claim.
- **Failure prevented:** False regression reports and wasted debugging from old runs that legitimately lack fields/sidecars/routes introduced later — e.g., treating a pre-migration null cost as a display defect or an absent metadata field as a disabled feature; undated "current behavior" prose silently becoming false.
- **Historical origin:** Recurs across at least five independent dated sessions (04_18, 04_21, 04_27, 06_03, 07_09), each time a persistence contract changed [documented for the recurring practice]; the convention as a deliberate house style is a reading from that recurrence [inferred]. The write-side anchors are commit-verified: 5306878 "Document Gemini CLI watchdog rollout" appears in both files' history; 890379c/05611f1 (origin filter + docs) are dated 2026-07-09 in git, matching the doc's parenthetical date [documented].
- **Mechanism vs principle:** mechanism(s) observed: inline "absence does not imply X; the run may predate Y (YYYY-MM-DD)" sentences co-located with each telemetry/schema description, in both the oracle pitfalls layer and the dated decision records; inline "after the YYYY-MM-DD change/rollout" phrases in section headers and lead sentences plus a pervasive "Current ... / now" present-tense voice (the write side, inherited); principle: when persisted data outlives code changes, documentation must ship era-interpretation rules, not just current-behavior claims — and the claims themselves are anchored to change events rather than doc-edit dates; portability: high for any system with long-lived stored artifacts; alternatives: schema-version fields in artifacts (the specimen also does this: `execution_ledger_v1`), migration tables, backfills that eliminate eras, per-section last-verified stamps (weaker for era comparison — see P-freshness-live-truth-05); non-applicability: systems that migrate or discard all historical data at the moment semantics change; definitionally timeless content.
- **Activation model:** trigger-activated — trigger/condition: a landed change alters the semantics of persisted artifacts without migrating old ones (read side), or alters behavior that readers, artifacts, or agent priors might know from an earlier era (write side).
- **Conflicts:** none as contradiction. Inherited with oraclecontent-03: (a) the change-anchor idiom and P-freshness-live-truth-05's review/observation stamps are the repo's two coexisting freshness idioms with no rule assigning when to use which — CR-09, retargeted to this record at the 2026-07-12 adjudication; (b) a coupling warning: change-anchored freshness is only safe under co-commit discipline (oraclecontent-24 coupling, owned by the change-propagation group) — the two mechanisms must be generalized together.
- **Do-not-generalize:** no

### P-interpretation-pitfalls-04: Persist requested and effective values; inspect both before concluding a control was ignored
> **RESCOPED to mission (2026-07-12 adjudication)**
- **Statement:** Where configuration passes through translation layers, documentation must define the requested-vs-effective distinction and the absence semantics of artifacts produced under older schemas, so intent is never read as effect and absence is never read as value.
- **Pre-rescope statement (2026-07-12):** Where configuration passes through translation layers, persist both the requested value and the effectively-applied value in run artifacts, require inspecting them before concluding a control was ignored, and define what field absence means on artifacts from older schemas.
- **Rescope note:** the persist-both-fields instrumentation mandate is demoted to a mechanism/alternatives note (an observed mechanism of the specimen, not a portable mandate); the documentation-of-interpretation core kept above is P-03's era principle applied to layered configuration.
- **Merged from:** jsonblend-08 (kept separate from P-03: its core invariant is intent-vs-effect dual recording; only its second half — reading absence as version skew — overlaps the era principle, and that facet is cross-referenced rather than blended).
- **Sources:**
  - agents/jsonblend_agent_files/README.md § Recent operational change (primary)
  - agents/jsonblend_agent_files/JSONBLEND_COMMON_AGENT_GUIDE.md § Common Debugging Order, step 2 (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** The distinction between what was requested (`requested_thinking_level`) and what the backend applied (`effective_thinking_level`) is preserved in artifacts and honored during diagnosis.
- **Failure prevented:** Two symmetric errors: concluding a selector is broken because only the top-level request field was read; concluding a feature was disabled because an older artifact lacks fields the current schema emits.
- **Historical origin:** Thinking-metadata persistence and its doc guidance landed 2026-05-30–2026-06-03 (`32629e1` "Add JsonBlend V5 vLLM thinking control", `183fe57` "Update JsonBlend agent thinking metadata docs"). [documented]
- **Mechanism vs principle:** mechanism(s) observed: dual requested/effective fields persisted in imputation trace events, with doc text mandating their inspection and defining absence semantics; principle: layered configuration systems must record both intent and effect, and docs must define how to read artifacts produced under older schemas; portability: high for any layered config system with evolving telemetry; alternatives: schema-version stamps, artifact migration, strict versioned tooling; non-applicability: single-layer systems where request is effect by construction.
- **Activation model:** trigger-activated — trigger/condition: suspicion that a configuration selector was ignored, or any cross-era comparison of run artifacts.
- **Conflicts:** none
- **Do-not-generalize:** no

### P-interpretation-pitfalls-05: Enumerate the coverage boundary of partially rolled-out mechanisms
- **Statement:** For any mechanism that exists on some execution paths and not others, enumerate the boundary explicitly (covered / covered-with-caveats / deferred / legacy) so that absence of the mechanism on a path is interpretable data, not a suspected defect.
- **Merged from:** oraclecontent-12 (kept separate from P-03: same "absence is not breakage" family, but along the coverage axis rather than the time axis — it protects the interpretability of *where*, not *when*).
- **Sources:**
  - agents/prompthelper-oracle/WORKFLOWS_AND_ROUTING.md § Bridge Model-Operation Events (Current rollout coverage boundary) (primary)
  - agents/prompthelper-oracle/OPERATIONS_AND_PITFALLS.md § Bridge Model-Operation Event Troubleshooting (Important limits) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** The in/out/deferred/legacy sets of a partial rollout are enumerated where troubleshooters look, because uncovered paths look identical to broken paths.
- **Failure prevented:** Missing events/telemetry on an uncovered path diagnosed as breakage; coverage assumptions extended to deliberately deferred paths.
- **Historical origin:** Grew with the streaming/events rollout (commits `173bd70` "Update oracle docs for streaming rollout", `22dfaa9`, `5306878` in file history). [corroborated]
- **Mechanism vs principle:** mechanism(s) observed: four-state classification lists plus "Important limits" blocks restating the uncovered set in the pitfalls doc; principle: partial rollouts must document their boundary as data; portability: high for any incremental migration; alternatives: capability matrices, feature-flag dashboards; non-applicability: all-at-once switchovers with no mixed state.
- **Activation model:** trigger-activated — trigger/condition: an incremental capability rollout leaves mixed covered/uncovered paths in production.
- **Conflicts:** none
- **Do-not-generalize:** no

### P-interpretation-pitfalls-06: Disambiguate near-identical concepts and artifacts at every point of use
- **Statement:** Whenever two artifacts or concepts share a name, shape, or surface such that one is routinely mistaken for the other, document the contrast explicitly ("important distinction", "two concepts to keep straight") in every document where the confusable pair is load-bearing.
- **Merged from:** oraclecontent-14.
- **Sources:**
  - agents/prompthelper-oracle/PROJECT_BASELINE.md § Queue Model (Important distinction); § Web UI Layout And Appearance (primary)
  - agents/prompthelper-oracle/WORKFLOWS_AND_ROUTING.md § Execution Path Model; § JsonBlend (primary)
  - agents/prompthelper-oracle/OPERATIONS_AND_PITFALLS.md § Queue Job Inspection; § JsonBlend Debugging (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Look-alike pairs (queued `request_json` vs. run-folder `request.json`; provider selection vs. execution path; render virtualization vs. data windowing) are never treated as evidence about each other.
- **Failure prevented:** Conflation errors — reading a per-candidate `request.json` as the user's request, debugging the wrapper as if it were the direct surface, moving presentation logic into behavior seams.
- **Historical origin:** unknown for the convention; the request_json distinction is duplicated across the doc partition, indicating deliberate emphasis. [inferred]
- **Mechanism vs principle:** mechanism(s) observed: labeled contrast blocks restated in every document where the pair matters; principle: name-collisions and look-alike artifacts are a documented hazard class; the doc's job is to make the contrast explicit at each point of use; portability: high; alternatives: renaming to eliminate the collision (often impossible for persisted data), glossaries; non-applicability: domains without confusable twins.
- **Activation model:** trigger-activated — trigger/condition: two artifacts/concepts share a name or surface and a confusion incident is plausible or observed.
- **Conflicts:** none
- **Single-owner note (2026-07-12 adjudication):** this record keeps only disambiguation-at-point-of-use; the authority ruling on which of the `request_json`/`request.json` pair is authoritative is owned by P-authority-ownership-03 (P-verification-evidence-09 cross-references the same ruling instead of restating it).
- **Do-not-generalize:** no

### P-interpretation-pitfalls-07: Maintain accumulative known-failure-mode and negative-knowledge registries in the owning operational doc
- **Statement:** Keep a maintained inventory of known failure modes and false-but-plausible assumptions — symptom, cause, workaround, and named real (not hypothetical) examples — inside the operational document closest to where the failure recurs, and let it accrete as new failures are paid for.
- **Merged from:** domain-11, services-14, jsonblend-06 — one principle in three costumes: pricing-guide Symptom/Cause/Known-example registry; browser-capture and batch-runbook "Known Failure Modes" inventories; JsonBlend "Do Not Assume" / pitfalls / ranked-current-weaknesses lists (negative knowledge as first-class maintained content).
- **Sources:**
  - UNIVERSAL_PRICING.md § Common Failure Modes (primary)
  - agents/playwright/PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md § Known Failure Modes (primary)
  - BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § 7 Known Constraints and Failure Modes (primary)
  - agents/jsonblend_agent_files/JSONBLEND_COMMON_AGENT_GUIDE.md § Shared "Do Not Assume" List; § Shared Repo-Specific Pitfalls (primary)
  - agents/jsonblend_agent_files/JSONBLEND_V5_AGENT_GUIDE.md § V5 Current Weaknesses (primary)
  - AGENT_DOCUMENTATION_UPKEEP_REPORT.md § JsonBlend (secondary — names "pitfalls" and "fragility points" as the guides' function)
- **Net source class:** both — **Recent-synthesis-only:** no
- **Invariant protected:** Debugging costs already paid are preserved as recognizable symptom→cause→workaround signatures with real examples, in the doc a future debugger reads first; misleading signals and false assumptions stay written down and current.
- **Failure prevented:** Re-diagnosis of known hazards from scratch; re-introduction of fixed bug classes; repeated misdiagnosis from misleading metrics (`persistent_cache_hits=0` read as breakage); losing the lesson when the fixer leaves.
- **Historical origin:** Archaeology, two distinct dynamics both [documented]: (1) UNIVERSAL_PRICING.md's registry was written **retrospectively at guide creation** — guide created `1094bdf` 2026-04-22 22:13 already containing both "Known examples" verbatim; the helper-cost gap had been fixed ~4.5h earlier (`5c7397a` 17:41) and the parent-undercount fix family predates the guide (`baea813` 2026-03-06; `a3f5daa`/`cbf8751`/`bf3bb73` 2026-04-21). (2) The browser-capture guide's inventory **genuinely accretes**: created `018676e` 2026-06-04 with 7 entries; `b667410` 2026-07-07 appended exactly 2 (compositor-arg silent hang; `.next` build/dev-server corruption); triggering events for the append are [inferred] (landed one minute after a same-day Monaco/JSON-editor session). jsonblend-06 lists: inception unknown; entries demonstrably track events (`4fce139`/`dcf9196` 2026-04-24) [corroborated for maintenance practice].
- **Mechanism vs principle:** mechanism(s) observed: Symptom/Cause/Known-example sections; bullet hazard+symptom+workaround inventories; enumerated "Do Not Assume" lists and ranked current-weakness lists refreshed when optimizations change metric semantics; principle: negative knowledge is a maintained first-class artifact that accretes where the failure recurs; portability: high — every operational system accumulates misleading signals; alternatives: postmortem archives, issue-tracker labels, regression-test naming conventions, runbook "common false alarms"; non-applicability: systems too young to have incident history (entries would be speculative), throwaway projects whose failures never recur.
- **Activation model:** trigger-activated — trigger/condition: write duty when a failure mode/misleading behavior is diagnosed (or, per archaeology, batch-seeded at guide creation); read duty when an operation misbehaves or a metric is interpreted.
- **Conflicts:** minor evidence tension on the write trigger (per-fix accretion vs. retrospective batch seeding) — logged in the conflicts list; both dynamics are documented and compatible with the principle.
- **Do-not-generalize:** no

### P-interpretation-pitfalls-08: MERGED INTO P-provenance-records-10 (2026-07-12 adjudication)

### P-interpretation-pitfalls-09: Separate the fix from the damage — pitfall entries outlive their fixes
- **Statement:** When a fixed bug corrupted persisted data that was not retroactively repaired, keep both facts documented: the code no longer corrupts, and pre-fix artifacts may remain damaged — with forensic checks to tell the eras apart. Do not delete the pitfall on "it's fixed" grounds.
- **Merged from:** oraclecontent-20 (kept separate from P-03 and P-07: it protects the distinct invariant that bug lifecycle and data lifecycle are documented separately — a fix closes the bug but opens a historical-data era).
- **Sources:**
  - agents/prompthelper-oracle/OPERATIONS_AND_PITFALLS.md § VirtualCinematographer Debugging (Important historical note; `ffprobe`/`sha256sum` forensic checks) (primary)
  - agents/prompthelper-oracle/WORKFLOWS_AND_ROUTING.md § VirtualCinematographer (Critical bug fix) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** After a data-corrupting bug is fixed, documentation preserves both the fix and the surviving damage; the pitfall is retained as a historical hazard.
- **Failure prevented:** Deleting the pitfall as resolved and later misdiagnosing degraded historical outputs as a live regression; or conversely re-fixing already-fixed code.
- **Historical origin:** `39a8e38` "Document VC video asset import safeguards" appears in both files' history [documented for the safeguard documentation]; the bug itself is asserted in-doc without a date [inferred for its timing].
- **Mechanism vs principle:** mechanism(s) observed: paired statements — routing doc records the fix and intended behavior; pitfalls doc retains an "Important historical note" describing surviving damage plus forensic detection commands; principle: bug lifecycle and data lifecycle are documented separately; portability: high wherever bugs can damage persisted state; alternatives: data-repair migrations that eliminate the era, tombstone markers on damaged records; non-applicability: stateless systems where a fix leaves no residue.
- **Activation model:** trigger-activated — trigger/condition: fixing a bug that corrupted persisted data which was not (or cannot be) retroactively repaired.
- **Conflicts:** none
- **Do-not-generalize:** no

### P-interpretation-pitfalls-10: Record the verification recipe and the accepted-noise baseline
- **Statement:** For every verified landing, record the exact verification commands used and the accepted pre-existing noise (known warnings, tolerated lint state), so that "verified" is reproducible and new signal is mechanically separable from old noise.
- **Merged from:** decisions-11, image2image-13 — the same accepted-warning baseline (lint passing "with existing `<img>` warnings") is stated in both a dated session record and the specialist guide's Verification Commands section; one principle, two homes.
- **Sources:**
  - agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_04_29.md § Verification From This Session (Known lint state); also 04_30, 05_09 records (primary)
  - agents/image2image-json/IMAGE2IMAGE_JSON_AGENT_GUIDE.md § Verification Commands (Known lint state) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** What "verified" meant for each landing is reproducible (exact commands), and pre-existing accepted noise is distinguishable from noise a new change introduced.
- **Failure prevented:** Future sessions re-verifying blindly (not knowing which focused tests cover the surface), misattributing pre-existing warnings as new regressions, or burning a session "fixing" long-accepted warnings — and the inverse: dismissing a genuinely new warning as pre-existing.
- **Historical origin:** Verification sections appear in the decision-record series from 2026-04-29 onward; earlier records lack them. [documented] image2image-13's note inception: unknown.
- **Mechanism vs principle:** mechanism(s) observed: literal command lists (`node scripts/run-tests.mjs ...`, `npm run lint`, `git diff --check`) plus one-line "Known lint state" notes under the lint command; principle: durable records capture how a claim was verified and what imperfections were consciously accepted; portability: high but the baseline note is a freshness liability (asserts "currently" with no date — see Group notes); alternatives: lint baseline files consumed by tooling, ratcheting CI, CI job links; non-applicability: fully CI-gated projects where the pipeline is the single verification record, zero-warning policies where any noise is by definition new.
- **Activation model:** trigger-activated — trigger/condition: closing verified work when the verification was hand-selected commands and/or the baseline is not perfectly clean.
- **Conflicts:** overlap adjudication vs. P-11 logged in conflicts list (both document "expected noise"; kept separate because they serve different activities).
- **Do-not-generalize:** no

### P-interpretation-pitfalls-11: Ship observables with their interpretation function — decoded probes and healthy-vs-regression contrasts
- **Statement:** Pair every operational observable with its documented interpretation: copy-pasteable health probes whose likely failure outputs are pre-translated into causes and actions, and paired healthy-baseline vs. regression-signature lists so expected degradation is documented as loudly as failure.
- **Scope tier:** SUPPORTING — the in-scope face is the freshness bridge: the gap between "docs say it works" and "working now" is closable by a documented probe (kin to P-freshness-live-truth-03's disclaim-and-prescribe), and documenting expected noise prevents misreading reality against the docs; the decoded probes and contrasts themselves are operational-diagnosis mechanism (scope audit B7).
- **Merged from:** domain-20, services-08 — one principle in two costumes: a probe's decoding table (503 → upstream down; EADDRINUSE → stale instance) and a noisy pipeline's healthy/red-flag contrast are both doc-supplied functions from raw observation to diagnosis.
- **Sources:**
  - services/api-gateway/README.md § Start (health probe + named error-signature explanations) (primary)
  - BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § Fast triage (Healthy current behavior / Red flag regression); § 8 (candidate vs. final-failure taxonomy); § 10 Current Baseline Expectation (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** *Doc-facing, foregrounded 2026-07-12:* the gap between "docs say it works" and "working now" is closable by a documented probe, and expected noise is documented so reality is not misread against the docs. Agents never face raw output without a decoding key, and observed noise is classifiable as expected degradation vs. true regression without re-deriving the failure taxonomy.
- **Failure prevented:** Misdiagnosing an upstream-down condition as a service bug; debugging a stale process as if it were the edited code; false alarms on expected candidate timeouts; dismissing genuine regressions (non-JSON snippets, spurious `ERROR:` files) as ambient noise; category errors between candidate-level and final-level failures.
- **Historical origin:** Gateway probe+decode present from `d48e9e5` (2026-07-09) [documented]; runbook contrast distilled from the February 2026 batch debugging and maintained when model policy changed (`5f1f494` touched the doc) [documented].
- **Mechanism vs principle:** mechanism(s) observed: curl one-liners with named error-signature explanations in the Start section; paired healthy/red-flag lists, a "Non-obvious but expected" section, and a closing baseline-expectation section; principle: operational docs encode the interpretation function for observations, not just expected outputs — probes become diagnoses, and expected noise is documented as loudly as failure signatures; portability: high for anything that runs, especially noisy/nondeterministic pipelines; alternatives: `make doctor` scripts, structured status pages, alerting thresholds, triage decision trees; non-applicability: deterministic systems where any warning is by definition a failure. Maintenance cost: the baseline must be re-verified whenever model/runtime policy changes — demonstrably done here.
- **Activation model:** trigger-activated — trigger/condition: starting/verifying a service, or observing warnings/timeouts/errors in run logs that need classification.
- **Conflicts:** overlap adjudication vs. P-10 logged in conflicts list.
- **Do-not-generalize:** no

### P-interpretation-pitfalls-12: Where failure is silent, reproduce proven recipes verbatim and keep failed alternatives on record
- **Statement:** When an operation fails silently or diagnosis is expensive, record the empirically proven configuration verbatim and mandate exact reuse even for quick probes; record what was tried and failed, and mark the discredited generic path deprecated in writing so it is not re-tested.
- **Scope tier:** SUPPORTING — the in-scope core is recorded negative knowledge: proven recipe written down verbatim, failed alternatives kept on record, discredited path deprecated in writing (kin to P-provenance-records-10); the verbatim-reuse operational technique is mechanism, already flagged do-not-generalize (scope audit B7).
- **Merged from:** services-13.
- **Sources:**
  - agents/playwright/PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md § Known Failure Modes ("Always copy the full launch-args block, even for quick probes.") (primary)
  - agents/playwright/README.md § Current Known-Good Approach (generic cached Playwright CLI recorded as unreliable; direct local scripts blessed) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** *Record-facing, foregrounded 2026-07-12:* negative knowledge is recorded — the proven recipe verbatim, failed alternatives on record, the discredited path deprecated in writing. Capture attempts use the exact configuration proven against silent failure modes; the discredited generic path stays discredited in writing.
- **Failure prevented:** Omitting a compositor flag does not fail loudly (`page.goto` works but `waitForSelector`/`evaluate` hang indefinitely in WSL) — agents burn sessions on undiagnosable hangs, or drift back to the generic CLI wrapper whose failures were already paid for.
- **Historical origin:** Derived from the 2026-06-04 Figma baseline capture; the guide states its own provenance [documented]. Archaeology: the compositor-arg silent-hang entry was appended `b667410` 2026-07-07 (+9 lines), one minute after a Monaco diff-editor fix capping a same-day browser-verification session [documented for the append; inferred for the triggering event].
- **Mechanism vs principle:** mechanism(s) observed: a copy-paste-blessed launch-args block with per-hazard rationale, plus written deprecation of the generic wrapper for this app; principle: when failure is silent, fidelity to the proven recipe beats economical re-derivation, and negative results are recorded so they are not re-tested; portability: the meta-rule is high; the observed mechanism is low (WSL/Chromium-specific flag block); alternatives: a wrapper script encoding the flags so verbatim-copying is structural, environment pinning; non-applicability: environments with loud, fast failures where experimentation is cheap.
- **Activation model:** trigger-activated — trigger/condition: any attempt at the operation in the hazardous environment, explicitly including "quick probes."
- **Conflicts:** none
- **Cross-reference (2026-07-12 adjudication):** the failed-alternatives-on-record clause (record what was tried and failed; mark the discredited path deprecated in writing) belongs to the same negative-decision family as P-provenance-records-10, which absorbed P-interpretation-pitfalls-08 at the adjudication; the verbatim-recipe clause stays here.
- **Do-not-generalize:** yes — the load-bearing mechanism (the exact Chromium/WSL launch-args block and its specific hazards) is entangled with the origin environment; only the underlying principle (verbatim known-good recipe + recorded negative results) should port. Porting the mechanism itself would be cargo-culting flags into environments with different failure modes.

### P-interpretation-pitfalls-13: Document the risk topology — fragile zones carry edit prerequisites and anti-regression contracts
- **Statement:** Name the fragile, coupled, high-blast-radius zones of the codebase in the docs agents read before editing, and attach the prerequisites for touching them: the coupled file set, the invariants that must survive, the differential diagnosis required first, and the specific tests to run.
- **Merged from:** oraclecontent-16, jsonblend-13 — one principle in two costumes: a named "anti-regression contract" (coupled surfaces + invariants + guarding tests) and named-file conservatism directives paired with the failure taxonomy that must be understood before editing.
- **Sources:**
  - agents/prompthelper-oracle/PROJECT_BASELINE.md § Web UI Layout And Appearance (Master result feed anti-regression contract) (primary)
  - agents/prompthelper-oracle/WORKFLOWS_AND_ROUTING.md § Region-aware CLIP and CLIPSeg routing policy (named anti-regression test) (primary)
  - agents/jsonblend_agent_files/JSONBLEND_COMMON_AGENT_GUIDE.md § Shared Repo-Specific Pitfalls, item 2 ("Be conservative in `model-ops.ts`") (primary)
  - agents/jsonblend_agent_files/JSONBLEND_V5_AGENT_GUIDE.md § Recommended V5 Agent Posture (conservatism + three-way failure-class diagnosis prerequisite) (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Zones with asymmetric change cost (coupled UI surfaces, shared worker transport, normalization upstream of every projection) are modified only with the coupling, invariants, and failure taxonomy understood, and with the named guard tests run.
- **Failure prevented:** A locally-correct edit regressing a distant behavior because coupling was invisible; casual worker edits destabilizing the shared dev server; a normalization "fix" addressing the wrong member of three superficially similar failure classes and breaking the ones that worked.
- **Historical origin:** oraclecontent-16: contract added deliberately at `83a8f1e` "Document master result feed retention guardrails" [documented for the addition; motivating incident inferred]. jsonblend-13: unknown; the worker warning plausibly shares origin with the pack's reverted experiments [inferred].
- **Mechanism vs principle:** mechanism(s) observed: named contract blocks listing coupled files, behavioral invariants, and test paths; conservatism warnings naming exact files, each paired with the required differential diagnosis; principle: documentation grades the risk topology of the codebase and states the knowledge/verification prerequisite for entering each fragile zone; portability: high; alternatives: CODEOWNERS with mandatory review, path-triggered CI suites, protected-path gates, complexity budgets; non-applicability: uniformly low-stakes codebases, or teams whose review gates already encode the topology mechanically.
- **Activation model:** risk-scale-dependent — trigger/condition: the practice exists only for surfaces with demonstrated coupled-regression risk or outsized blast radius; day-to-day obedience is trigger-shaped (a planned change touches a named zone). Model disagreement between merged sources logged in conflicts list.
- **Conflicts:** activation-model disagreement between merged sources (oraclecontent-16 risk-scale-dependent vs. jsonblend-13 trigger-activated) — see conflicts list.
- **Do-not-generalize:** no

### P-interpretation-pitfalls-14: Maintain explicit do-not-break freeze lists for compatibility-critical surfaces
- **Statement:** Enumerate the surfaces and hard-won correctness properties that must not be casually changed (endpoint and field names, failure semantics, fixed invariants) as an explicit freeze list inside the operational document a modifying agent will read first — implicit invariants get refactored away.
- **Merged from:** services-05 (kept separate from P-13: a freeze list forbids change outright to protect external compatibility and settled fixes; the fragile-zone contract permits change under prerequisites — different invariant, different failure mode).
- **Sources:**
  - agents/vision-service/vision-service_guide.md § Compatibility Notes ("Do not casually change: ...") (primary)
  - BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK.md § TL;DR ("Do not break these invariants") (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Compatibility-critical surfaces and already-paid-for correctness properties are enumerated exactly where a future modifier will look; note the vision list freezes out "silent fallback behavior" specifically because it would corrupt the observable evidence trail other principles depend on.
- **Failure prevented:** A well-meaning refactor breaking drop-in compatibility for downstream callers, or reintroducing an already-fixed regression (raw stdout re-contaminating UI results; silent fallbacks masking backend failure).
- **Historical origin:** The runbook list is directly traceable to the February 2026 incident — each frozen invariant corresponds to a documented fix in the runbook's § 5 [documented]. The vision-guide list: unknown.
- **Mechanism vs principle:** mechanism(s) observed: enumerated freeze lists embedded in the operational guide for the surface; principle: an invariant only survives if written down where the modifier will look; portability: high; alternatives: contract tests, characterization tests, lint rules, CODEOWNERS-gated review; non-applicability: pre-consumer prototypes where breaking changes are free.
- **Activation model:** risk-scale-dependent — trigger/condition: downstream consumers require drop-in compatibility, or prior incidents proved the invariant easy to break accidentally.
- **Conflicts:** none
- **Do-not-generalize:** no

### P-interpretation-pitfalls-15: Mark debug/admin affordances non-production and forbid implicit fallback across the boundary
> **RESCOPED to mission (2026-07-12 adjudication)**
- **Statement:** Label every escape hatch (replay overrides, cap bypasses, debug paths) as non-production at its point of documentation, so debug affordances are never read as, or extended into, primary behavior. Where the project also enforces behavioral isolation (here: cost/auth separation), the doc states that rule and its owner — an instance of P-interpretation-pitfalls-14 freeze content — rather than the framework mandating the behavior rule itself.
- **Pre-rescope statement (2026-07-12):** Label every escape hatch (replay overrides, cap bypasses, debug execution paths) as non-production at its point of documentation, and forbid implicit fallback from an explicitly requested debug path to a production path — the boundary is crossed only deliberately.
- **Rescope note:** the labeling half is the principle; the no-implicit-fallback behavior rule is out-of-scope product design (the record itself admits it protects a behavioral isolation invariant, not merely interpretability) — referenced only as the documented protected invariant.
- **Merged from:** image2image-14 (kept separate from P-01: dataflow-03's "debug shortcut" annotation covers the labeling facet, but this principle protects a behavioral isolation invariant — cost/auth separation — not merely interpretability).
- **Sources:**
  - agents/image2image-json/IMAGE2IMAGE_JSON_AGENT_GUIDE.md § Request Controls; § Mixed Model; § Runtime Context Cap (primary)
  - agents/image2image-json/IMAGE2IMAGE_JSON_CANDIDATE_SCORING_REFERENCE.md § Mixed Model ("That breaks the project's cost/auth isolation rule.") (primary)
- **Net source class:** primary — **Recent-synthesis-only:** no
- **Invariant protected:** Every escape hatch remains labeled non-production, and explicit debug routing never silently falls back to production credentials/paths.
- **Failure prevented:** Debug affordances leaking into default behavior — e.g., adding SDK/API-key fallback to CLI/OAuth requests would silently convert a no-cost/admin path into a billed path; replayed candidate JSON mistaken for real model behavior.
- **Historical origin:** The scoring reference cites a pre-existing repo-wide norm by name ("the project's cost/auth isolation rule"), so the pack instance derives from an older project-level rule. [corroborated — two docs plus the named project rule]
- **Mechanism vs principle:** mechanism(s) observed: prose warnings attached to each escape hatch plus a hard prohibition on implicit fallback across the debug/production boundary; principle: escape hatches are enumerated, labeled non-production where documented, and fallback from explicit debug to production is forbidden rather than convenient; portability: high — every system grows debug backdoors; alternatives: type-level separation of debug requests, environment gating, runtime assertions rejecting fallback; non-applicability: none meaningful for systems with debug affordances.
- **Activation model:** artifact-conditional (previously: always-active; reclassified 2026-07-12 adjudication) — existence condition: an escape hatch (debug/admin affordance) exists or is being added. Duty trigger: the affordance is added or documented (label it non-production and state the no-implicit-fallback invariant at that moment); any edit near an escape hatch is bound by it thereafter — the invariant is standing for the artifact, not for the project (the record's own non-applicability concedes the conditioning: "none meaningful for systems with debug affordances"). (Record also rescoped per A2 — the labeling half is the principle.)
- **Conflicts:** none
- **Do-not-generalize:** no

---

## Group notes

**Merge decisions worth recording.**
- The largest judgment calls were the three "family" splits: (a) absence-interpretation split by axis — era/time (P-03), coverage/space (P-05), requested-vs-effective/layer (P-04) — kept separate because each protects a different reading of "the field isn't there"; (b) registry existence/accretion (P-07) split from entry quality bar (P-08) and from post-fix damage retention (P-09); (c) freeze lists (P-14, change forbidden) split from fragile-zone contracts (P-13, change permitted under prerequisites). An assembler wanting a coarser inventory could collapse (a) or (b) into super-principles, but each sub-rule fires on a different trigger and prescribes different doc content. (At the 2026-07-12 adjudication, P-08 merged into P-provenance-records-10 — the entry quality bar and the do-not-reintroduce family are one negative-decision-record invariant; P-07 and P-09 remain separate as adjudicated. In (a), P-03 absorbed the write-side change-event anchoring from P-freshness-live-truth-07.)
- domain-20 + services-08 were merged (P-11) on the strength of their extractions' own principle statements ("encode the interpretation function for observations" / "turning probes into diagnoses"). If the assembler prefers probe-decoding and noise-baselines as separate principles, the source split is clean: gateway README vs. batch runbook.
- jsonblend-08's second half (absence on older runs = version skew) restates P-03's rule nearly verbatim; it was kept with P-04 because its distinctive invariant is intent-vs-effect dual recording. Cross-reference, not duplication.

**Weak spots / things to double-check.**
- P-10's "Known lint state" mechanism is a freshness liability acknowledged in the extraction itself: it asserts "currently" with no date and no trigger re-verifies it. The specimen shows the same baseline duplicated in a session record and a specialist guide — if lint output changes, the two copies can diverge. The principle should port with a dating/ownership requirement the specimen lacks.
- P-07 archaeology shows two write dynamics: retrospective batch seeding at guide creation (UNIVERSAL_PRICING, entries written ~4.5h to ~7 weeks after their fixes) and genuine incremental accretion (browser-capture guide, +2 entries a month after creation). The principle holds either way, but "trigger-activated (write on fix)" overstates the observed discipline for the pricing registry; seeding-at-creation is an equally documented path into compliance.
- P-01 carries this group's only live documented contradiction (stale ARCHITECTURE.md SSE line, details in conflicts). The stale oracle ATLAS.md "Primary Source Docs" listing is owned by CR-04 in the register (single owner per the 2026-07-12 adjudication); this group's distinct point stands: it is a live instance of P-01's failure mode — fresh status-labeling debt created by the very event that produced the synthesis layer.
- Secondary-layer contribution to this group is thin by design: only P-07 has genuine secondary support (upkeep report naming pitfalls/fragility as the JsonBlend guides' function). UPKEEP_ATLAS's flag on the SSE contradiction was deliberately NOT counted as secondary support for P-01, since it evidences the conflict, not the principle. Nothing in this group is recent-synthesis-only.
- services-13/P-12 is the group's only do-not-generalize record; the flag applies to the mechanism (WSL/Chromium flag block), not the stated principle.
- oraclecontent-15's Gemini CLI version pin sits at the boundary with the freshness/volatility group (a pinned constant is the sanctioned exception to "defer volatile facts to live sources," cf. oraclecontent-06/dataflow-16 owned elsewhere). No conflict, but the assembler should check the two groups state the exception consistently. (oraclecontent-15 now lives in P-provenance-records-10 after the 2026-07-12 adjudication merge; the boundary note traveled with it.)
