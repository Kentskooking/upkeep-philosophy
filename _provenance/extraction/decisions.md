# Extraction: Dated decision-record series (provenance metabolism)

- **Cluster key:** decisions
- **Title:** Dated decision-record series (provenance metabolism)
- **Files covered (all read in full):**
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_03_12.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_04_13.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_04_18.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_04_21.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_04_25.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_04_26.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_04_27.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_04_29.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_04_30.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_05_09.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_06_03.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_06_05.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_06_12.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_07_07.md
  - /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_07_09.md
- **Context files consulted read-only (they define the series' governing rules; all primary sources):** agents/prompthelper-oracle/PROVENANCE_INDEX.md, agents/prompthelper-oracle/UPDATE_GUIDE.md, agents/prompthelper-oracle/README.md; verification greps into prompthelper/providers/subprocess_watchdog.py; git ls-files and one git log --follow.
- **Tracking status:** all 15 dated files plus PROVENANCE_INDEX.md and UPDATE_GUIDE.md are git-tracked (verified via `git ls-files`). None of the evidence in this cluster depends on the untracked 2026-07-12 synthesis layer (AGENTS.md, UPKEEP_ATLAS.md, AGENT_DOCUMENTATION_UPKEEP_REPORT.md), which was not read.

---

### RULE decisions-01: Dated session-decision records preserve selective "why changed" provenance
1. **Rule as written:** "This file records the major behavior changes and why they matter." — /home/kentskooking/projects/prompthelper-local/agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_2026_03_12.md § (preamble); reinforced by "If future 'why changed?' context will matter, add or revise a dated session note and update PROVENANCE_INDEX.md" — agents/prompthelper-oracle/UPDATE_GUIDE.md § Provenance Policy.
2. **Source class:** primary
3. **Invariant protected:** the reasoning behind every consequential behavior change stays recoverable later, without polluting current-state docs with history.
4. **Failure prevented:** rationale loss — future maintainers relitigating settled decisions, undoing deliberate choices, or being unable to answer "which session introduced this and why" (a failure the series itself documented on 2026-04-26 when git archaeology found no written rationale for the old emotional-tone CLI route).
5. **Historical origin:** earliest dated file is 2026-03-12; UPDATE_GUIDE § Which File To Update still names the 03_12 file as the update target ("update RECENT_SESSION_DECISIONS_2026_03_12.md or create a new dated session file"), suggesting the series may have begun as a single rolling file later frozen into a per-date convention. [inferred]
6. **Mechanism vs principle:** mechanism: one markdown file per session date named `RECENT_SESSION_DECISIONS_<YYYY_MM_DD>.md` in the oracle folder, capturing landed decisions, why they matter, and how to act on them, indexed by topic in PROVENANCE_INDEX.md; principle: maintain a selective, dated decision log separate from current-state documentation, recording only changes whose "why" will matter later; portability: high — ADR-like decision logs work in any project with more than trivial churn; alternatives: formal ADRs, changelog-with-rationale, annotated git tags, issue-tracker decision labels; non-applicability: throwaway prototypes, or projects where git commit messages are already written richly enough to serve as the decision record.
7. **Activation model:** trigger-activated — trigger/condition: a session lands product decisions, bug fixes, or commits whose future "why changed?" context will matter (UPDATE_GUIDE's stated criterion); routine changes get no session note.
8. **Conflicts:** none (but see decisions-15 for the tension between dated snapshots and in-place revision).

**Git flag:** UPDATE_GUIDE.md names RECENT_SESSION_DECISIONS_2026_03_12.md as the file to "update" for new decisions. Did the series begin as one rolling file that was frozen into per-date files, and when was the per-date convention adopted? (git log on UPDATE_GUIDE.md and the 03_12 file around 2026-03/04 should show.)

### RULE decisions-02: Dated records are subordinate to current-owner docs; owner doc is updated first
1. **Rule as written:** "Dated session files are historical provenance, not default current-state docs. When behavior changes, update the owning current doc first." — agents/prompthelper-oracle/PROVENANCE_INDEX.md § How To Use This Index; same policy in UPDATE_GUIDE.md § Provenance Policy ("Do not route normal current-state questions through session notes by default.").
2. **Source class:** primary
3. **Invariant protected:** exactly one class of document answers "what is true now" (owner docs); the decision series answers only "why did it change"; the index routes bidirectionally between them by topic.
4. **Failure prevented:** history masquerading as current state — agents answering present-tense questions from stale session notes, and current docs bloating with narrative history. Also prevents write-order drift: a session note without the owner-doc update would leave current docs stale.
5. **Historical origin:** unknown as to when the subordination clause was introduced; present in PROVENANCE_INDEX.md and UPDATE_GUIDE.md as of their current tracked state. [unknown]
6. **Mechanism vs principle:** mechanism: PROVENANCE_INDEX.md "Topic Routing" lists, for each topic, "current docs" and "historical notes" side by side; UPDATE_GUIDE mandates owner-doc-first write ordering; principle: an explicit authority hierarchy where decision logs are read-only history subordinate to living owner documents, with a maintained index routing both directions; portability: high — any project with both living docs and a decision log needs this subordination or the log becomes a shadow source of truth; alternatives: freshness stamps on the log entries, auto-generated indexes, "superseded-by" links in each entry; non-applicability: projects whose only documentation IS the decision log (then it is the owner by default).
7. **Activation model:** always-active — the authority hierarchy governs every read and every write of the documentation system.
8. **Conflicts:** none

### RULE decisions-03: Never state a recorded fix or behavior as current without live-code re-verification
1. **Rule as written:** "do not describe the timeout-unit issue as already fixed unless the live adapter code has been re-verified in the current repo state" — RECENT_SESSION_DECISIONS_2026_04_18.md § Gemini SDK Timeout Mismatch Current Status; earlier form: "later live-code verification should still be consulted before claiming the fix is currently landed" — RECENT_SESSION_DECISIONS_2026_04_13.md § Gemini SDK Timeout Unit Pitfall.
2. **Source class:** primary
3. **Invariant protected:** claims of current behavior are always backed by the current repo state, never by a recorded intention.
4. **Failure prevented:** an intended-but-unlanded fix being reported as landed — precisely what nearly happened here: the 04_13 record notes the "intended fix," and the 04_18 record confirms the bug was still live in `gemini_sdk.py` five days later. Without the rule, the record itself would have propagated a false "fixed" claim.
5. **Historical origin:** born in the 2026-04-13 timeout-unit episode and hardened 2026-04-18 when live-code checking showed the intended fix had not landed. The same idiom recurs later: "do not claim there is an extra silent truncator after `request.json` unless that is re-verified in newer code" (04_25). [documented]
6. **Mechanism vs principle:** mechanism: records phrase unverified states as "intended" or "historical note," and add explicit "Current Status" sections plus do-not-claim-fixed clauses; principle: documentation records intentions and observations with distinct labels, and currency claims require re-verification against reality at claim time; portability: high — universal defense against docs describing the intended system rather than the actual one; alternatives: last-verified stamps, CI checks that assert documented behavior, doc lint requiring "verified at <commit>"; non-applicability: none material — any doc system making currency claims needs some form of this.
7. **Activation model:** trigger-activated — trigger/condition: an agent is about to assert that a recorded fix/behavior is current in the live code.
8. **Conflicts:** none

### RULE decisions-04: Anchor recorded decisions to verifiable evidence objects
1. **Rule as written:** [paraphrase] every substantive record ties its claims to commit hashes ("Commit Trail", "Relevant commits", "Recent commit anchors"), run ids and run directories, rollback tags, and commit-state caveats — e.g. RECENT_SESSION_DECISIONS_2026_03_12.md § Commit Trail; 2026_04_26.md § Observed Timing Improvement (run ids + run dirs); 2026_07_07.md ("rollback tag `checkpoint-pre-condense-v6b`"); 2026_07_09.md ("uncommitted at time of writing").
2. **Source class:** primary
3. **Invariant protected:** every historical claim in the record is independently checkable against git objects or run artifacts; the record never has to be trusted on its own authority.
4. **Failure prevented:** unfalsifiable history — records drifting from what actually landed, and future investigators unable to locate the exact change or reproduce the exact comparison a claim rests on.
5. **Historical origin:** present from the first file (03_12 "Commit Trail") and elaborated over time (per-topic commit anchors from 04_25, run-dir citations from 04_26, rollback tags and uncommitted-status caveats by 07_07/07_09). [documented]
6. **Mechanism vs principle:** mechanism: inline short git hashes, run UUIDs, `runs/<timestamp>_<workflow>` paths, named checkpoint tags, and explicit "(uncommitted at time of writing)" flags; principle: provenance entries cite durable, machine-resolvable evidence identifiers rather than prose descriptions of changes; portability: high (assumes stable VCS history); alternatives: PR/issue links, release versions, immutable artifact stores; non-applicability: history-rewriting workflows (frequent rebase/squash of published branches) break hash anchors.
7. **Activation model:** trigger-activated — trigger/condition: writing or revising a session record entry that makes a claim about landed work or measured runs.
8. **Conflicts:** none

### RULE decisions-05: Quantitative claims carry comparability caveats and a conservative headline
1. **Rule as written:** "the compared runs were not a perfectly identical A/B pair" — RECENT_SESSION_DECISIONS_2026_04_26.md § Observed Timing Improvement Was Large; and [paraphrase] 04_25 § Measured Speedup Headline separates a "Conservative headline" (~15%) from a "Best observed headline" (~19%).
2. **Source class:** primary
3. **Invariant protected:** recorded numbers keep their measurement context; future readers can tell how strong the evidence actually is.
4. **Failure prevented:** overclaiming from weak comparisons — a one-off best-case number hardening into "the" performance fact, or an imperfect A/B being cited later as controlled evidence.
5. **Historical origin:** first appears with the measured-speedup work of 2026-04-25/26; both files independently practice it. [documented]
6. **Mechanism vs principle:** mechanism: dual conservative/best headlines, explicit "important caution" paragraphs, run ids for both sides of each comparison; principle: performance and measurement claims in durable records are stated with their comparability limits and a deliberately conservative summary figure; portability: high; alternatives: benchmark harnesses with stored raw data, statistical confidence reporting; non-applicability: throwaway measurements never written into durable records.
7. **Activation model:** trigger-activated — trigger/condition: recording a measured comparison or performance claim in a durable document.
8. **Conflicts:** none

### RULE decisions-06: Record rejected alternatives and the reason for rejection at decision time
1. **Rule as written:** "Direct `queue.db` writes were rejected because the in-process worker only wakes via HTTP-triggered `scheduleQueue()` and a second SQLite writer duplicates validation." — RECENT_SESSION_DECISIONS_2026_07_09.md § API Gateway Sidecar (v1); likewise "Router navigation was rejected because the root page is force-dynamic..." — 2026_07_07.md § JSON Editor Diff Overlay.
2. **Source class:** primary
3. **Invariant protected:** the negative space of a decision — what was considered and why it lost — survives alongside the winner.
4. **Failure prevented:** future sessions re-proposing a rejected design without knowing why it was rejected, or (the observed inverse) being unable to determine whether an odd historical choice was deliberate. The 2026-04-26 record documents exactly this failure: "the design plan and nearby commits did not preserve a strong written rationale" for the old emotional-tone CLI route, forcing git archaeology that ended in a shrug.
5. **Historical origin:** early records (03_12–04_21) mostly record winners with a brief "Reason:"; dense rejection-rationale recording appears in the 07_07 and 07_09 records, after the 04_26 session experienced the cost of missing rationale first-hand. Causal link plausible but not stated anywhere. [inferred]
6. **Mechanism vs principle:** mechanism: "X was rejected because Y" sentences inline in the decision narrative, plus product course corrections recorded verbatim (07_07: "a blend's contradictions are the product"); principle: decision records capture rejected alternatives with rationale so the decision can be safely revisited or safely left alone; portability: high — this is the classic ADR "considered alternatives" clause; alternatives: formal ADR templates with mandatory alternatives sections, design-doc review checklists; non-applicability: decisions with no live alternative (forced by upstream constraint) need only the constraint recorded.
7. **Activation model:** trigger-activated — trigger/condition: a significant design alternative is rejected during a session that will get a decision record.
8. **Conflicts:** none

**Git flag:** Did the practice of recording rejection rationale measurably begin after the 2026-04-26 failed rationale-archaeology episode (i.e., is the inferred causal link real)? Compare pre- and post-04-26 session-note diffs and any commit messages referencing "rationale" or the emotional-tone route review.

### RULE decisions-07: Every historical entry is translated into present-tense operational guidance
1. **Rule as written:** [paraphrase] nearly every section from 2026-04-13 onward closes with an "Operational takeaway:" telling a future agent how to answer or act now — e.g. "if Gemini ADC requests time out suspiciously fast, verify timeout-unit conversion before assuming auth, model, or region is wrong" — RECENT_SESSION_DECISIONS_2026_04_13.md § Gemini SDK Timeout Unit Pitfall.
2. **Source class:** primary
3. **Invariant protected:** the decision log stays actionable — history is stored pre-digested into "what this means for how you behave," not as raw narrative the reader must re-derive conclusions from.
4. **Failure prevented:** provenance that is technically preserved but practically unusable; agents reading a change history and still answering or debugging incorrectly because the behavioral implication was never spelled out.
5. **Historical origin:** absent from the 2026-03-12 file; appears in 2026-04-13 and is near-universal in every file after — a documented format evolution within the series. [documented]
6. **Mechanism vs principle:** mechanism: a closing "Operational takeaway:" block per section (variants: "Operational rule", "Operational notes", "Operational interpretation"); principle: each provenance entry ends with an explicit behavioral consequence for future readers; portability: high; alternatives: ADR "consequences" sections, runbook cross-links, FAQ-style summaries; non-applicability: pure archival records kept only for audit/compliance where no future actor changes behavior based on them.
7. **Activation model:** trigger-activated — trigger/condition: writing a section of a session record (the format demands the takeaway).
8. **Conflicts:** none

### RULE decisions-08: Retired mechanisms get explicit do-not-reintroduce prohibitions
1. **Rule as written:** "do not reintroduce bounded retry or fixed candidate wall-clock behavior as the primary fix for slow but actively streaming Gemini candidate calls" — RECENT_SESSION_DECISIONS_2026_06_05.md § JsonBlend Candidate Generation Watchdog; likewise "the toolbar should not reopen the old sidebar drawer unless that is intentionally reintroduced" (04_27), "do not add broad array unwraps; this is intentionally limited..." (06_05).
2. **Source class:** primary
3. **Invariant protected:** deliberate retirements stay retired; narrow, gated fixes stay narrow — unless someone consciously reverses the decision.
4. **Failure prevented:** regression-by-helpfulness: a future agent seeing a symptom (slow call, missing drawer, array-shaped output) and "fixing" it by resurrecting the mechanism that was deliberately removed or by broadening a deliberately narrow guard.
5. **Historical origin:** visible from 2026-04-27 on; the 06_05 case documents the full metabolism — the fixed 90s wall-clock wrapper existed, was replaced by activity-based watchdogs, and the record legislates against its return. [documented]
6. **Mechanism vs principle:** mechanism: imperative "do not reintroduce/do not add/should not reopen" sentences in the record, usually paired with the escape hatch "unless that is intentionally reintroduced"; principle: when a mechanism is retired or scoped for cause, the record states the prohibition, the cause, and the condition for reconsidering; portability: high; alternatives: lint rules or tests that fail on reintroduction (the repo also does this — 04_29 cites an anti-regression test locking route policy), code comments at the seam; non-applicability: retirements that are enforced structurally (the old path no longer compiles) need less prose defense.
7. **Activation model:** trigger-activated — trigger/condition: future work touches a surface whose prior mechanism was deliberately retired or deliberately narrowed.
8. **Conflicts:** none

### RULE decisions-09: Transitional parameters are recorded with their retirement condition
1. **Rule as written:** "the `180s` hard ceiling is transitional and should be reduced after live queue evidence confirms watchdog activity states are reliable" — RECENT_SESSION_DECISIONS_2026_04_30.md § Gemini CLI Subprocess Watchdog Landed (Important interpretation).
2. **Source class:** primary
3. **Invariant protected:** provisional values are distinguishable from settled values, and the evidence that should change them is named.
4. **Failure prevented:** temporary safety margins ossifying silently into permanent behavior with nobody remembering they were placeholders.
5. **Historical origin:** documented 2026-04-30 with the watchdog landing. [documented]
6. **Mechanism vs principle:** mechanism: "transitional ... should be reduced after <named evidence>" clauses in the decision record; principle: every provisional parameter carries, at birth, the observable condition that should retire or tighten it; portability: high; alternatives: TODO-with-deadline conventions, feature-flag expiry, tracking issues with review dates; non-applicability: parameters that are genuinely arbitrary and cost-free to leave alone.
7. **Activation model:** trigger-activated — trigger/condition: the named evidence accrues (here: live queue evidence of reliable watchdog activity states).
8. **Conflicts:** none. Verified inline: as of 2026-07-12 the default is still `hard_timeout_seconds: Optional[float] = 180.0` (prompthelper/providers/subprocess_watchdog.py line 25) — ten weeks on, the retirement condition has not been executed, showing the mechanism records follow-ups but nothing enforces them.

**Git flag:** Was the transitional 180s watchdog ceiling ever revisited after 2026-04-30 (any commit reducing it, or recording the confirming/withholding queue evidence)? Code shows 180.0 still default on 2026-07-12; determine whether the condition was checked and consciously left, or simply forgotten.

### RULE decisions-10: Parked work records a resume-from pointer so settled findings are not relitigated
1. **Rule as written:** "if this work resumes later, start from the prompt-budget findings and the image2image modernization milestone summary rather than reopening old assumptions about the `2200` cap" — RECENT_SESSION_DECISIONS_2026_04_25.md § Phase 8 Was Intentionally Parked After Audit Work.
2. **Source class:** primary
3. **Invariant protected:** the boundary between what was settled and what was deferred is explicit; resumed work starts from the frontier, not from scratch.
4. **Failure prevented:** wasted re-derivation and regression to disproven assumptions when a deferred workstream resumes months later (e.g. re-treating the 2200 value as a global prompt budget after 04_25 disproved that).
5. **Historical origin:** documented 2026-04-25; the pattern recurs as explicit "Deferred:" lists (07_07) and "Recorded as v2 work, port/contract already chosen to accommodate it" (07_09). [documented]
6. **Mechanism vs principle:** mechanism: "intentionally parked/deferred" sections naming what was completed, what was deferred, and which artifacts to resume from; principle: deferral is itself a recorded decision, with an explicit resume-entry-point; portability: high; alternatives: tracking issues with context links, milestone docs, TODO files with state summaries; non-applicability: work abandoned permanently (record the abandonment reason instead).
7. **Activation model:** trigger-activated — trigger/condition: a workstream is deliberately parked, or a parked workstream is being resumed.
8. **Conflicts:** none

### RULE decisions-11: Session records preserve the verification recipe and the accepted-warning baseline
1. **Rule as written:** [paraphrase] records list the exact commands run to verify the session's work (04_29 § Verification From This Session; 04_30 § Verification from this session; 05_09 "Verification used during the portability work included ...") and the known-dirty state: "lint passes with existing `<img>` warnings in: ..." — RECENT_SESSION_DECISIONS_2026_04_29.md § Verification From This Session (Known lint state).
2. **Source class:** primary
3. **Invariant protected:** what "verified" meant for each landing is reproducible, and pre-existing noise is distinguishable from new regressions.
4. **Failure prevented:** future sessions either re-verifying blindly (not knowing which focused tests cover the surface) or misattributing pre-existing warnings as regressions introduced by their own change.
5. **Historical origin:** verification sections appear from 2026-04-29 onward; earlier files record decisions without the verification recipe. [documented]
6. **Mechanism vs principle:** mechanism: literal command lists (`node scripts/run-tests.mjs ...`, `npm run lint`, `git diff --check`, `python3 -m unittest ...`) plus "known lint state" notes; principle: durable records capture how a claim was verified and what imperfections were consciously accepted; portability: high; alternatives: CI job links, verification scripts checked into the repo (the repo also grew `scripts/verify_portability_layout.sh`, cited 05_09); non-applicability: fully CI-gated projects where the pipeline is the single verification record.
7. **Activation model:** trigger-activated — trigger/condition: closing a session whose landings were verified by hand-selected commands.
8. **Conflicts:** none

### RULE decisions-12: Persisted-data semantic changes get era-boundary annotations
1. **Rule as written:** "absence of thinking metadata on older runs may indicate pre-2026-05-30 artifacts rather than disabled thinking" — RECENT_SESSION_DECISIONS_2026_06_03.md § JsonBlend Thinking Metadata; likewise "absence on older runs may reflect older normalization, not literal zero usage" (04_18), "older failed jobs may still show `null` if they predate this persistence path" (04_27), "NULL for all pre-existing jobs ... stay visible everywhere" (07_09).
2. **Source class:** primary
3. **Invariant protected:** historical artifacts are interpreted under the semantics that produced them, not under today's semantics.
4. **Failure prevented:** misdiagnosis of old data as bugs — e.g. treating a pre-migration null cost as a display defect, or an absent field on an old run as a disabled feature — and the wasted debugging that follows.
5. **Historical origin:** recurs across four independent sessions (04_18, 04_21 zero-cost semantics, 04_27, 06_03, 07_09) whenever a persistence contract changed. [documented]
6. **Mechanism vs principle:** mechanism: prose era boundaries with dates or migration markers ("pre-2026-05-30 artifacts", "predates this persistence path", NULL-origin rows) in the record's interpretation guidance; principle: when the meaning of stored data changes, record the boundary so absence/zero/null on old artifacts is read by era; portability: high for any system with long-lived stored artifacts; alternatives: schema version fields in the data itself (the repo also does this: `execution_ledger_v1`), migration tables, backfill; non-applicability: systems that backfill or migrate all historical data at the moment semantics change.
7. **Activation model:** trigger-activated — trigger/condition: a change lands that alters the semantics of persisted artifacts without migrating the old ones.
8. **Conflicts:** none

### RULE decisions-13: Records route future debugging to named current owners, not to re-derivation
1. **Rule as written:** "stale master-interface result cards or recent-runs entries should be debugged through `docs/dataflow-index.json` node `WEB_MASTER_FEED`, `/api/queue/feed-events`, ..." — RECENT_SESSION_DECISIONS_2026_06_03.md § Master Feed Queue Events; likewise "start with `useInputFormController.ts` and the relevant `web/lib/input-form/*` helper before editing `InputForm.tsx`" (04_27) and the full surface-set + regression-test lists of 06_12.
2. **Source class:** primary
3. **Invariant protected:** the map from symptom to owning module/dataflow node/test suite stays explicit; historical entries defer to whatever currently owns the behavior.
4. **Failure prevented:** future agents editing the facade instead of the owner (e.g. patching `InputForm.tsx` instead of the controller hook), missing part of a multi-file seam, or skipping the regression tests that lock the contract.
5. **Historical origin:** grows across the series as the codebase modularized — strongest after the 04_27 controller extraction and the 06_03/06_12 feed work. [documented]
6. **Mechanism vs principle:** mechanism: operational takeaways naming exact files, maintained dataflow-graph node ids, and specific regression test files to run; principle: provenance entries point forward to current ownership structures instead of embedding duplicative detail that would go stale; portability: medium-high — requires that an ownership map (like the dataflow index) exists to point at; alternatives: CODEOWNERS, architecture decision maps, module-level READMEs; non-applicability: small codebases where ownership is obvious from layout.
7. **Activation model:** trigger-activated — trigger/condition: writing takeaways for a surface with a non-obvious owner, or debugging such a surface later.
8. **Conflicts:** none. (Referenced owners verified to exist: docs/dataflow-index.json, PORTABILITY.md, UNIVERSAL_PRICING.md, services/api-gateway/README.md, agents/playwright/PROMPTHELPER_BROWSER_CAPTURE_GUIDE.md.)

### RULE decisions-14: Records legislate exact terminology and scope qualifiers to prevent overclaims
1. **Rule as written:** "describe the catalog as the rate authority for in-scope estimated pricing / do not describe the normalization layer as the place where rates are decided" — RECENT_SESSION_DECISIONS_2026_04_21.md § Shared Pricing Catalog; likewise "do not describe the `2200` value as the overall prompt budget" (04_25), "do not describe or design this surface as `master.top_overlay_bar`" (06_05), "describe these as bounded hot-path improvements rather than one monolithic 'Phase 5' change" (04_25).
2. **Source class:** primary
3. **Invariant protected:** the words future agents use to describe the system match its actual scope — authority claims, caps, and names do not inflate in retelling.
4. **Failure prevented:** semantic drift: a scoped fact ("rate authority for in-scope estimated pricing") mutating into a global claim ("all pricing lives here"), which then misroutes edits and answers. The 04_21 record even pre-empts it: "this does not mean every conceivable pricing-related helper in the repo has been collapsed into one module."
5. **Historical origin:** first heavy use 2026-04-21; recurring idiom thereafter. [documented]
6. **Mechanism vs principle:** mechanism: paired describe-as / do-not-describe-as sentences and explicit scope disclaimers inside the record; principle: durable records fix the approved phrasing and scope of load-bearing claims, treating language itself as a maintained artifact; portability: high — especially valuable where LLM agents paraphrase docs; alternatives: glossaries, controlled-vocabulary sections in owner docs, canonical-names registries (the repo's Figma anchors serve this role for design); non-applicability: audiences that never paraphrase (pure machine consumers).
7. **Activation model:** trigger-activated — trigger/condition: describing or documenting a subsystem whose scope is easy to overstate (a named cap, an "authority," a renamed surface).
8. **Conflicts:** none

### RULE decisions-15: Dated records are living within their scope — revised in place and superseded forward
1. **Rule as written:** "add or revise the relevant dated session note and update PROVENANCE_INDEX.md" — agents/prompthelper-oracle/UPDATE_GUIDE.md § Provenance Policy; practiced forward-supersession: "The timeout-unit pitfall must still be treated as a live current-code issue" — RECENT_SESSION_DECISIONS_2026_04_18.md § Gemini SDK Timeout Mismatch Current Status (updating the 04_13 record's status in a new dated file).
2. **Source class:** primary
3. **Invariant protected:** the provenance layer itself does not lie — a session note that later proves wrong or incomplete gets corrected rather than left misleading.
4. **Failure prevented:** fossilized errors in the decision log being cited as history; also prevents the log's claims about "current status" going stale (each later dated file's status section supersedes earlier ones).
5. **Historical origin:** documented in git: RECENT_SESSION_DECISIONS_2026_04_27.md was revised on 2026-06-04 ("Split compact appearance from dark theme") and 2026-06-05 ("Update JsonBlend downstream watchdog instrumentation") — five weeks after its date label. File mtimes corroborate broader practice (04_13 finalized ~04-18 alongside the 04_18 file; 07_07 revised 07-09). [documented]
6. **Mechanism vs principle:** mechanism: two coexisting update paths — in-place revision of a dated file, and a new dated file superseding an earlier one's status claims — with no visible marker inside a revised file that it was edited after its date; principle: decision records are corrected when found wrong, and the newest dated statement wins on status questions; portability: medium — revisability is broadly useful, but silent in-place revision of date-labeled files weakens the archival guarantee others may assume; alternatives: append-only errata sections, "revised YYYY-MM-DD" stamps, superseded-by links; non-applicability: compliance/audit logs that must be immutable.
7. **Activation model:** trigger-activated — trigger/condition: a recorded claim is discovered to be wrong, incomplete, or stale.
8. **Conflicts:** partial conflict with the dated-snapshot premise of decisions-01/decisions-04: a file named for a session date that is silently rewritten weeks later no longer proves what was known on that date (the 04_27 file's content includes 06-04/05 revisions with no in-file revision marker). Both practices are sanctioned by UPDATE_GUIDE (current, tracked), so authority favors revisability; the tension is unacknowledged in the docs.

**Git flag:** Across the series, which dated files were materially revised after their label date, and were those revisions additive status corrections or substantive rewrites? Is there any implicit policy for choosing in-place revision versus a new superseding dated file? (Diff each dated file's first commit against HEAD.)

### RULE decisions-16: Reproductions must pin production-equivalent execution paths and disable silent fallbacks
1. **Rule as written:** "if testing frontend parity rather than generic Gemini access, clear Gemini API-key env vars before launch" — RECENT_SESSION_DECISIONS_2026_04_13.md § Standalone Bridge Reproduction Rule; context: "API-key envs cleared during parity runs so fallback cannot silently change the path" (§ Gemini Flash-Lite ADC Parity).
2. **Source class:** primary
3. **Invariant protected:** conclusions drawn from standalone reproductions are actually about the production path (same model, transport, auth mode, env source), not about a silently different fallback path.
4. **Failure prevented:** false parity results — e.g. an API-key fallback masking region-locking or ADC-specific behavior, leading to wrong conclusions being recorded about production. The 04_18 emotional-tone entry shows the payoff: the record flags that the CLI-routed branch has *different* reproduction and timeout characteristics than the ADC branches.
5. **Historical origin:** documented 2026-04-13 out of the parity-testing session where env inheritance assumptions failed. [documented]
6. **Mechanism vs principle:** mechanism: pre-launch env hygiene checklist (ensure `GOOGLE_CLOUD_PROJECT`/`GOOGLE_CLOUD_LOCATION`, provide ADC creds, clear API-key vars) recorded as a named "Reproduction Rule"; principle: a reproduction is only evidence if its execution path is pinned to production's and fallback paths are made impossible rather than merely unlikely; portability: high for any system with multi-path execution or credential fallbacks; alternatives: hermetic test harnesses, config assertions that fail loudly on path divergence; non-applicability: single-path systems with no fallback behavior.
7. **Activation model:** trigger-activated — trigger/condition: reproducing production behavior from a standalone tool/harness outside the production process.
8. **Conflicts:** none

### RULE decisions-17: Fresh-agent documentation review after a major subsystem lands
1. **Rule as written:** "A fresh-agent documentation review surfaced five gaps plus one behavior caveat; all were addressed." — RECENT_SESSION_DECISIONS_2026_07_09.md § Gateway Doc-Review Hardening (same day, follow-up).
2. **Source class:** primary
3. **Invariant protected:** new documentation is validated against a reader who has none of the authoring session's context — the docs must stand alone.
4. **Failure prevented:** context-blind gaps: docs that only make sense to their author (here it caught a wrong endpoint claim, missing security boundary, inaccurate retention description, missing endpoint reference, and a real behavior bug in cancel handling).
5. **Historical origin:** single documented occurrence, 2026-07-09; whether it is standing practice or a one-off is unknown. [documented (the instance); unknown (as standing practice)]
6. **Mechanism vs principle:** mechanism: spawning an agent with no session context to review the new subsystem's docs, then fixing every surfaced gap the same day; principle: documentation quality is tested by a zero-context reader before being considered done; portability: high — works with human reviewers or agents; alternatives: doc review checklists, "new engineer onboarding test", docs-as-code review gates; non-applicability: docs whose only consumer is their author.
7. **Activation model:** trigger-activated — trigger/condition: a major new subsystem and its documentation have just landed.
8. **Conflicts:** none

### RULE decisions-18: New subsystems are registered into the maintained maps and discoverability docs at landing time
1. **Rule as written:** "the gateway became maintained graph nodes `API_GATEWAY_INTAKE` and `API_GATEWAY_DELIVERY` in `docs/dataflow-map.mermaid` + `docs/dataflow-index.json` ... root `README.md` usage section and `project_structure.md` now point at the gateway." — RECENT_SESSION_DECISIONS_2026_07_09.md § Gateway Doc-Review Hardening.
2. **Source class:** primary
3. **Invariant protected:** every real subsystem is reachable from the maintained inventories (dataflow graph, portability contract, structure map, root README) — nothing operates off the map.
4. **Failure prevented:** shadow subsystems: components that exist and run but are invisible to agents navigating via the maps, and runtime state (services/api-gateway/data/) silently violating the portability snapshot contract because it was never classified.
5. **Historical origin:** practiced 2026-07-09 for the gateway; consistent with UPDATE_GUIDE steps 5–7 (re-check dataflow docs, PORTABILITY.md, UNIVERSAL_PRICING.md when a change touches their domains). [corroborated]
6. **Mechanism vs principle:** mechanism: adding named nodes to the dataflow map/index with scope/caveat lines, classifying the new runtime state in PORTABILITY.md as inside/outside the snapshot contract, and adding discoverability pointers to root README and project_structure.md; principle: landing a subsystem includes registering it in every maintained inventory whose domain it touches; portability: high wherever maintained maps exist; alternatives: auto-generated architecture inventories, service registries, monorepo manifest tooling; non-applicability: projects with no maintained maps (nothing to register into — though that is itself the gap).
7. **Activation model:** trigger-activated — trigger/condition: a new subsystem, service, or runtime-state directory is added to the repository.
8. **Conflicts:** none

---

## Cluster observations

### Structural patterns of the series
- **One file per session date**, named `RECENT_SESSION_DECISIONS_<YYYY_MM_DD>.md`, all in the oracle folder, all git-tracked. No two files share a date; no intra-day splitting observed (the 07_09 file explicitly covers "sessions of 2026-07-07 through 2026-07-09" for one workstream, showing the date label means "session series ending here," not strictly one calendar day).
- **Cadence:** 1 file in March, 8 in April (dense burst Apr 13–30), 1 in May, 3 in June, 2 in July. Gaps (mid-May, late June) could mean no qualifying decisions or no sessions — unknown. The selectivity criterion (only record what needs future "why" context) makes gap interpretation genuinely ambiguous.
- **Format evolution (documented, best primary window into the metabolism):**
  - 03_12: preamble + top-level "Commit Trail," per-topic "Reason:" bullets, no operational takeaways.
  - 04_13: "Operational takeaway" idiom born; also first named "Reproduction Rule" and first intended-vs-landed distinction.
  - 04_18: first explicit "Current Status" section revising a prior record's claim forward; the "Current behavior / Operational takeaway" two-beat becomes standard.
  - 04_21: scope-disclaimer language born ("this does not mean every conceivable...").
  - 04_25–04_26: measured-evidence discipline (conservative vs best headlines, run-id-cited comparisons, "not a perfectly identical A/B pair").
  - 04_29–04_30: "Relevant commits" per topic + "Verification from this session" command lists + known-lint-state baselines.
  - 05_09: records begin deferring explicitly to owner docs as "the source of truth" (PORTABILITY.md).
  - 06_03–06_12: routing to maintained dataflow-graph node ids; 06_12 is pure contract-language bullets (must/should), reading as an anti-regression contract snapshot more than a narrative.
  - 07_07–07_09: fullest ADR-like form — motivation, rejected alternatives with reasons, product course corrections quoted, hard-won gotchas, rollback tags, uncommitted-status caveats, deferred-work lists, and same-day doc-review hardening.
- **Rules born, changed, retired across the series (metabolism evidence):**
  - Born: verify-before-currency-claims (04_13→04_18); operational-takeaway format (04_13); measurement caveats (04_25/26); rejection-rationale recording (dense from 07_07).
  - Changed: emotional-tone routing rule — recorded as CLI "odd one out" on 04_18, rerouted to SDK/ADC on 04_26 with the old record left standing and the new one narrating the change and its evidence.
  - Retired with prohibition: fixed 90s candidate wall-clock wrapper (06_05, "do not reintroduce"); old sidebar palette drawer (04_27); append-only disk embedding cache (04_25).
  - Recorded-but-unexecuted follow-up: the "transitional" 180s watchdog ceiling (04_30) is still the code default on 2026-07-12 — retirement conditions are recorded but nothing schedules or enforces their re-evaluation.

### What gets recorded / what does not
- Recorded: landed behavior changes and why; commit hashes, run ids/dirs, rollback tags; measured comparisons with caveats; rejected alternatives; product course corrections; deferred work with resume pointers; interpretation guardrails for old artifacts (era boundaries); verification command recipes and accepted-warning baselines; hard-won environment gotchas; commit-state honesty markers ("uncommitted at time of writing").
- Not recorded (by policy or observation): authoritative current state (subordinated to owner docs); huge pasted command outputs and copied source files (UPDATE_GUIDE § What Not To Do); routine changes with no future why-value; user-facing product documentation.

### Relationship to owner documents
- Bidirectional routing exists and is maintained: PROVENANCE_INDEX.md § Topic Routing pairs "current docs" with "historical notes" per topic and § Session File Index summarizes each dated file; every dated file through 07_09 is indexed. Records route forward to owners (PORTABILITY.md "source of truth", dataflow node ids, ATLAS quick paths); owners route into history only via the index. Write ordering is owner-doc-first (decisions-02).
- The index is the consolidation mechanism: content is never merged or pruned across dated files; instead the index aggregates access by topic. No archive/redirect stubs, no consolidation of the April burst, no pruning despite the "RECENT_" name.

### Freshness practices observed
- No last-verified stamps inside dated files; freshness is handled by (a) forward-superseding "Current Status" sections in newer dated files, (b) in-place revision (documented via git for 04_27), and (c) the standing verify-in-live-code rule (decisions-03). Notably, in-place revisions leave no marker inside the file — the date in the filename is the only temporal claim, and it can be silently stale relative to content (see decisions-15 conflict).
- File mtimes in this working tree appear meaningful (each roughly matches its content era), corroborating that this checkout is the authoring environment; the 04_13 file's mtime equals the 04_18 file's to the minute, suggesting the 04_13 record was written or finalized retroactively during the 04_18 session. [inferred from mtimes + the 04_13 file's retrospective phrasing "Historical note from this session"]

### Anomalies
- UPDATE_GUIDE § Which File To Update still points new decisions at "RECENT_SESSION_DECISIONS_2026_03_12.md ... or create a new dated session file" — likely a fossil from when only one file existed (git flag on decisions-01).
- The 04_27 file is by far the largest (12.7KB) and its git history shows two post-date revisions; it functions partly as a living seam-map for the InputForm refactor rather than a pure session note — some owner-doc content may be living in a dated file, mildly against decisions-02's spirit.
- "RECENT_SESSION_DECISIONS" naming is vestigial relative to actual practice: nothing ages out; the March file is four months old and still first-class. The name suggests a rolling window that does not exist.
- Secondary-source overlap was NOT assessed for this cluster: no rule here cites AGENTS.md, UPKEEP_ATLAS.md, or AGENT_DOCUMENTATION_UPKEEP_REPORT.md; all source classes are primary on their own evidence. Cross-checking whether the 2026-07-12 synthesis layer restates these rules is left to the synthesis-cluster extraction.

### Candidate do-not-generalize items
- **The specific numeric values** (2200-char cap, 180s ceiling, 0.92 retention guard, 15%/19% headlines) are session facts, not principles; only the practices around them (scope discipline, retirement conditions, conservative headlines) generalize.
- **The "RECENT_" naming and no-pruning retention** should not be generalized as-is: the name misdescribes the mechanism, and indefinite retention works here because volume is low (15 files/4 months) and one index covers everything. Higher-volume projects would need consolidation or archiving the specimen never demonstrates.
- **Silent in-place revision of dated files** should not be generalized without adding revision markers; it works here only because a single maintainer holds all context. In a team setting it would corrupt the archival value of date labels.
- **Single-maintainer topology assumptions:** one file per date with no merge/conflict convention, commit-hash anchoring assuming no history rewrites, and mtime-meaningfulness all presume one author on one machine. The mechanism as implemented is not team-safe; the principles (decisions-01 through -14) are.
- **The oracle-folder placement and ~/.codex/skills mirror-sync context** (from UPDATE_GUIDE) is environment-specific plumbing belonging to another cluster; the decision-record principles do not depend on it.
