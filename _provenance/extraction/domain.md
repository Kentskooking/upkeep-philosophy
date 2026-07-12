# Extraction: Narrow domain owner documents

- **Cluster key:** domain
- **Title:** Narrow domain owner documents (pricing, portability, api-gateway)
- **Files covered:**
  - /home/kentskooking/projects/prompthelper-local/UNIVERSAL_PRICING.md (2 commits: created 1094bdf 2026-04-22; stamp+catalog update dd97de2 2026-05-20)
  - /home/kentskooking/projects/prompthelper-local/PORTABILITY.md (5 commits: 54ed928 2026-02-14 → 890379c 2026-07-09)
  - /home/kentskooking/projects/prompthelper-local/services/api-gateway/README.md (2 commits, both 2026-07-09: created d48e9e5, hardened 890379c)
- **Supporting artifacts examined (read-only):** config/model-pricing.json (structure + embedded maintenance metadata), scripts/verify_portability_layout.sh, services/api-gateway/package.json + scripts/capture-template.ts + templates/, ARCHITECTURE.md (grep for freeze statements), parity test files, secondary-layer references (grep only).
- **Verification results inline:** every file, script, test, and command referenced by a rule below was confirmed to exist on disk unless stated otherwise. No aspirational mechanisms found in this cluster.

---

### RULE domain-01: One document owns one domain's operational truth, declares its use-triggers, and states its altitude
1. **Rule as written:** "This document is the implementation playbook for PromptHelper pricing. Use it when: [five triggers] ... This is intentionally more operational than ARCHITECTURE.md and project_structure.md." — /home/kentskooking/projects/prompthelper-local/UNIVERSAL_PRICING.md § Purpose. Same pattern implicit in PORTABILITY.md (whole-doc scope) and services/api-gateway/README.md (opening contract paragraph). Secondary layer routes to all three as owners (AGENTS.md routing table rows 24–25; UPKEEP_ATLAS.md lines 48–50, 108–109; AGENT_DOCUMENTATION_UPKEEP_REPORT.md lines 174, 180, 186).
2. **Source class:** both
3. **Invariant protected:** For each volatile domain there is exactly one place an agent must read to act correctly, and that place knows what it is (operational vs architectural altitude) and when it applies.
4. **Failure prevented:** Agents synthesizing domain behavior from scattered or higher-altitude documents; duplicate competing descriptions of the same domain drifting apart; wasted context reading architecture docs for operational tasks.
5. **Historical origin:** UNIVERSAL_PRICING.md created 2026-04-22 as "Add universal pricing implementation guide" (1094bdf); PORTABILITY.md created 2026-02-14 with the snapshot tooling (54ed928); gateway README created with the service 2026-07-09 (d48e9e5) — docs born with or shortly after their domains. [documented for dates; the deliberate "one owner per domain" intent is inferred from the pattern's repetition]
6. **Mechanism vs principle:** mechanism: a markdown file per domain with a Purpose section listing "Use it when" triggers and an explicit subordination line to architecture docs; principle: single-owner documents for domain truths, self-declaring scope, activation triggers, and altitude; portability: high — any project with more than one volatile domain can adopt it; alternatives: doc-ownership metadata in a registry, CODEOWNERS-style doc ownership map, wiki namespaces per domain; non-applicability: single-domain or very small projects where one README suffices.
7. **Activation model:** always-active — the ownership claim holds at every moment, not just during edits.
8. **Conflicts:** none

### RULE domain-02: Volatile facts live in one authoritative data artifact; every other layer resolves through it
1. **Rule as written:** "`config/model-pricing.json` is the rate authority for in-scope estimated pricing." and "If you are tempted to add a hardcoded price in workflow code, the answer is almost certainly 'no.'" — UNIVERSAL_PRICING.md § Core Rules (rule 1, 3) and § Practical Rule Of Thumb; elaborated in § What Belongs Where ("Do not put it in workflow code if it is: a new hardcoded pricing table").
2. **Source class:** primary
3. **Invariant protected:** A price exists in exactly one editable location; resolvers in both languages (Python bridge, TS Gemini — all four modules verified present) read the same catalog, so a rate change is one edit.
4. **Failure prevented:** Divergent hardcoded rates scattered across workflows going stale independently; cross-language pricing disagreement; unauditable rate origins.
5. **Historical origin:** Catalog and guide introduced together 2026-04-22 (1094bdf); catalog note says it "starts from the JsonBlend V5 pricing shape and expands it," implying consolidation of previously local pricing shapes. [corroborated — guide + catalog notes + dual-language resolver code]
6. **Mechanism vs principle:** mechanism: a versioned JSON catalog (`catalog_id`, `catalog_version`) loaded by runtime resolvers in each language, plus a § What Belongs Where placement decision table; principle: single source of truth for volatile external facts, with an explicit placement rubric so contributors know which layer owns which kind of change; portability: high — the SSOT-plus-placement-rubric pattern generalizes to any config-like truth; alternatives: database-backed config service, env-var injection, code constants with a lint rule; non-applicability: facts that are genuinely per-callsite or never change.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE domain-03: Observed reality outranks estimates, and provenance must never be fabricated
1. **Rule as written:** "1. If the provider payload already contains observed `total_cost_usd`, trust it. 2. Otherwise estimate from the runtime catalog. ... Do not invent catalog provenance for a path that did not actually use estimated pricing." — UNIVERSAL_PRICING.md § Observed vs Estimated Precedence; restated independently in config/model-pricing.json `notes`: "Observed provider-reported total_cost_usd should continue to take precedence over estimated catalog totals when available."
2. **Source class:** both (also named in AGENT_DOCUMENTATION_UPKEEP_REPORT.md line 174 as owned precedence; primary corroboration is doc + catalog notes, which are independent primary artifacts)
3. **Invariant protected:** Recorded costs are the most truthful available value, and every recorded value's evidence class (observed vs estimated) is honestly labeled.
4. **Failure prevented:** Estimates silently overwriting real provider-billed amounts; audit trails claiming catalog derivation for values that came from elsewhere (falsified evidence chains).
5. **Historical origin:** Present in both guide and catalog from their 2026-04-22 introduction. [corroborated]
6. **Mechanism vs principle:** mechanism: a three-step precedence order in the pricing pipeline plus a prohibition on attaching catalog provenance fields to non-catalog paths; principle: an explicit evidence hierarchy — measured data beats derived data, and metadata about how a value was produced must reflect what actually happened; portability: high — applies to any system mixing measured and estimated values (metrics, costs, benchmarks, doc claims); alternatives: storing both values side by side with a preference flag, confidence scoring; non-applicability: domains where no observed signal ever exists.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE domain-04: Audit metadata is additive and computation-neutral
1. **Rule as written:** "These fields exist for auditability. They must not change pricing math." — UNIVERSAL_PRICING.md § Provenance Fields (covering `estimated_cost_catalog_id`, `estimated_cost_catalog_version`, `estimated_pricing_model_id`, etc.).
2. **Source class:** primary
3. **Invariant protected:** Provenance can be added, extended, or backfilled freely without altering results; results can be traced to catalog version and matched rule after the fact.
4. **Failure prevented:** Audit instrumentation changing the behavior it audits; fear of adding traceability because it might perturb outputs.
5. **Historical origin:** unknown [unknown]
6. **Mechanism vs principle:** mechanism: a fixed set of `estimated_*` fields attached at rate-resolution time, declared side-effect-free; principle: observability/traceability channels must be strictly read-only with respect to the computation they describe; portability: high — a general instrumentation principle; alternatives: separate audit log stream, event sourcing; non-applicability: none obvious — the principle is near-universal.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE domain-05: Changing a deliberate behavior freeze requires a coordinated update set: this guide + ARCHITECTURE.md + parity tests
1. **Rule as written:** "These are intentional compatibility decisions and should not be changed casually ... If you change one of these, update: this file, ARCHITECTURE.md, relevant parity tests." — UNIVERSAL_PRICING.md § Deliberate Behavior Freezes.
2. **Source class:** both (UPKEEP_ATLAS.md line 108 independently lists the co-update set "UNIVERSAL_PRICING.md; relevant architecture text and parity tests" for pricing changes)
3. **Invariant protected:** The frozen behaviors (Anthropic long-context disabled; TS Gemini long-context off unless requested) are described identically in the operational guide, the architecture doc, and the executable tests — three artifacts that would otherwise drift.
4. **Failure prevented:** A freeze being flipped in code while docs still promise the old behavior, or one doc updated while parity tests still pin the stale behavior — split-brain between prose and executable truth.
5. **Historical origin:** Verified real, not aspirational: ARCHITECTURE.md lines 332–333 carry the same two freeze statements verbatim in spirit; parity tests exist (tests/test_bridge_pricing_gemini_shared_parity.py, web/server/usage/__tests__/geminiSharedParity.test.ts). Commit dd97de2 (2026-05-20) demonstrates the coordinated-update discipline in practice: one commit touched the guide, catalog, docs/model-inventory.md, both resolvers, parity fixtures, and tests. [documented]
6. **Mechanism vs principle:** mechanism: an in-doc enumerated update list naming the exact artifacts that must move together; principle: deliberately frozen decisions carry an explicit co-update manifest spanning prose and tests, so unfreezing is an atomic multi-artifact act; portability: high — "if you change X, also update Y and Z" lists work anywhere; alternatives: CI check that diffs doc/test/code together, ADRs with linked test IDs; non-applicability: behaviors with a single representation.
7. **Activation model:** trigger-activated — trigger/condition: someone changes one of the enumerated frozen behaviors.
8. **Conflicts:** none

### RULE domain-06: Validate against executable reality before calling domain work done; don't reason only from source
1. **Rule as written:** "Before calling pricing work done, validate the relevant cases ... For code changes, prefer the relevant targeted checks rather than only reasoning from source: Python pricing tests ... TypeScript pricing/parity/provenance tests ... `./web/node_modules/.bin/tsc -p web/tsconfig.json --pretty false`." — UNIVERSAL_PRICING.md § Validation Checklist.
2. **Source class:** primary
3. **Invariant protected:** Claimed completeness of a pricing change is backed by named observable checks (case list + specific field assertions + named test suites), not by an agent's reading of the code. Verified: the tsc binary and the named test files exist.
4. **Failure prevented:** Plausible-looking changes that break the zero-cost, partial-aggregate, or queue-consistency edge cases the checklist enumerates; LLM-style "it should work" completion claims.
5. **Historical origin:** unknown; the checklist's edge cases mirror the § Common Failure Modes registry, suggesting it was distilled from real defects. [inferred]
6. **Mechanism vs principle:** mechanism: a case-enumeration checklist plus concrete commands and minimum field assertions inside the owner doc; principle: the domain owner document carries its own definition-of-done as executable verification, ranked above reasoning-from-source; portability: high; alternatives: CI gates, pre-merge checklists in PR templates; non-applicability: purely prose domains with nothing executable — though even those can enumerate manual checks.
7. **Activation model:** trigger-activated — trigger/condition: a change touching the pricing domain is about to be declared complete.
8. **Conflicts:** none

### RULE domain-07: The owner doc prescribes a reading order into the domain
1. **Rule as written:** "If you are touching pricing, start here: [8 source files] ... Then read: ARCHITECTURE.md, project_structure.md." — UNIVERSAL_PRICING.md § Source Files To Read First. All eight files verified present.
2. **Source class:** primary
3. **Invariant protected:** An agent entering the domain loads the authoritative implementation files (catalog first) before the higher-altitude docs, in a maintained order.
4. **Failure prevented:** Agents starting from architecture prose or stale memory and editing the wrong layer; context spent on wrong files first.
5. **Historical origin:** unknown [unknown]
6. **Mechanism vs principle:** mechanism: an ordered file list with "start here / then read" staging; principle: domain owners curate an entry path (code-first, docs-second here) rather than leaving discovery to search; portability: high; alternatives: index pages, "further reading" graphs, IDE bookmarks; non-applicability: trivially small domains.
7. **Activation model:** trigger-activated — trigger/condition: an agent begins work touching the domain.
8. **Conflicts:** none

### RULE domain-08: Owner documents state explicitly what they do NOT own
1. **Rule as written:** "Still intentionally out of scope here: non-Gemini TypeScript pricing families ... broader cross-language parity ... DB backfill policy for historical rows." — UNIVERSAL_PRICING.md § In-Scope Runtime Pricing Surfaces. Same pattern: PORTABILITY.md § State Contract ("Ignored runtime state (intentionally outside the snapshot contract)"); api-gateway README § State, retention, and portability ("`data/` ... is **not** part of the PromptHelper portability snapshot contract").
2. **Source class:** primary
3. **Invariant protected:** The boundary of each document's authority is legible; a gap in coverage is a declared gap ("intentionally out of scope"), distinguishable from an accidental omission.
4. **Failure prevented:** Agents assuming the owner doc's silence means a behavior doesn't exist; scope creep where the doc is later "fixed" to cover things it deliberately excluded; two docs both believed authoritative for the same edge.
5. **Historical origin:** The gateway/PORTABILITY boundary language was sharpened in 890379c (2026-07-09, "Harden API gateway docs ... from review findings"). [documented for that instance; the general practice is inferred]
6. **Mechanism vs principle:** mechanism: "intentionally out of scope" / "not part of the X contract" sections inside each owner doc; principle: authority boundaries are declared negatively as well as positively — non-ownership is written down; portability: high; alternatives: a central ownership matrix; explicit "see instead" redirects; non-applicability: none significant.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE domain-09: The owner doc carries a last-reviewed stamp, bumped with substantive domain changes
1. **Rule as written:** "Last reviewed: 2026-05-19" — UNIVERSAL_PRICING.md, line 3 (document header).
2. **Source class:** primary
3. **Invariant protected:** A reader can judge the guide's staleness at a glance, and the stamp tracks real review events, not cosmetic edits.
4. **Failure prevented:** Trusting a stale operational playbook; inability to tell whether "Current State" still is the current state.
5. **Historical origin:** documented — git shows the stamp changed 2026-04-22 → 2026-05-19 inside commit dd97de2 (2026-05-20, "Add Gemini 3.5 Flash model option"), i.e. it was bumped as part of a substantive pricing change, and its value matches the catalog's `catalog_version`/`last_reviewed_on` (2026-05-19), keeping doc stamp and data-artifact version aligned. [documented]
6. **Mechanism vs principle:** mechanism: a dated header line manually bumped alongside catalog updates; principle: freshness metadata on domain-owner docs, updated when the domain (not just the prose) changes, and aligned with the version stamp of the owned data artifact; portability: high; alternatives: git-mtime badges, CI-enforced staleness alerts, review-due dates; non-applicability: docs whose truth is fully mechanically verified (stamps add little where CI proves currency).
7. **Activation model:** trigger-activated — trigger/condition: a substantive change to the owned domain (observed: catalog/model change) or a deliberate review pass.
8. **Conflicts:** partial-practice inconsistency rather than a doc conflict: PORTABILITY.md and services/api-gateway/README.md carry no freshness stamp at all, so the stamp practice is per-document, not cluster-wide. UNIVERSAL_PRICING.md (stamped, older) vs gateway README (unstamped, newest) — freshness is only machine-legible for one of the three owners.

### RULE domain-10: Externally sourced facts carry per-source verification stamps inside the data artifact itself
1. **Rule as written:** [paraphrase] The pricing catalog embeds `last_reviewed_on`, `verified_against_official_sources_on`, and an `official_sources` array where each provider pricing URL carries its own `verified_on` date — /home/kentskooking/projects/prompthelper-local/config/model-pricing.json (top-level fields; 11 `verified_on` stamps observed; Google sources verified 2026-05-19, OpenAI 2026-04-20 — stamps are staggered per source).
2. **Source class:** primary
3. **Invariant protected:** Every mirrored external fact (provider list prices) is traceable to a named official source and a date on which it was checked against that source.
4. **Failure prevented:** Silently stale mirrored prices with no way to tell which provider's rates were last confirmed; re-verifying everything because nothing records what was verified when.
5. **Historical origin:** Present since catalog introduction (1094bdf, 2026-04-22); OpenAI stamps (2026-04-20) predate Google's later re-verification (2026-05-19), showing the stamps are actually maintained per-source over time. [corroborated — structure plus differential dates]
6. **Mechanism vs principle:** mechanism: JSON fields `official_sources[].{url, verified_on}` plus artifact-level review dates; principle: data mirrored from volatile external authorities records its source and last-verification date at the granularity of the source, enabling targeted re-verification; portability: high — any cached external truth (API pricing, limits, model IDs, legal text) benefits; alternatives: a separate SOURCES.md, automated scrapers with diff alerts; non-applicability: internally generated facts with no external authority.
7. **Activation model:** risk-scale-dependent — condition: the facts are mirrored from external authorities that change on their own schedule (provider pricing volatility); low-volatility mirrors would not warrant per-source stamps.
8. **Conflicts:** none

### RULE domain-11: Known failure modes are registered with symptom, cause, and named historical examples
1. **Rule as written:** [paraphrase] § Common Failure Modes enumerates four failure patterns each with Symptom/Cause, citing real instances: "Known example: the original single-candidate `Image2ImageJsonPrompt` gap"; "Known examples: pre-fix `Image2ImageJsonBlendPrompt`; generic batch parents before queue-side aggregation." — UNIVERSAL_PRICING.md § Common Failure Modes.
2. **Source class:** primary
3. **Invariant protected:** Institutional memory of past defects stays attached to the domain doc, so recurring symptoms are recognizable and their known causes checkable.
4. **Failure prevented:** Re-introducing and re-diagnosing the same class of bug (early-return undercount, parent undercount, false-null, stale totals) from scratch; losing the lesson when the person who fixed it leaves.
5. **Historical origin:** The "pre-fix"/"original ... gap" phrasing indicates the entries postdate real fixed bugs. [inferred]
6. **Mechanism vs principle:** mechanism: a Symptom/Cause/Known-example registry section in the owner doc; principle: post-incident knowledge is written into the domain owner as a recognition catalog, with real (not hypothetical) examples named; portability: high; alternatives: postmortem archives, regression-test naming conventions, runbooks; non-applicability: brand-new domains with no incident history yet.
7. **Activation model:** trigger-activated — trigger/condition: a domain defect is discovered/fixed (registry gains an entry) or a matching symptom reappears (registry is consulted).
8. **Conflicts:** none
**Git flag:** Locate the fix commits for the `Image2ImageJsonPrompt` helper-cost gap and the `Image2ImageJsonBlendPrompt` parent undercount to confirm the registry entries postdate real defects and to establish whether the registry was written at fix time or retrofitted when the guide was created (guide creation 1094bdf 2026-04-22 already contains them?).

### RULE domain-12: Every category of local state has a declared portability tier (explicit state contract)
1. **Rule as written:** "PromptHelper is intentionally split into portable code and separately moved local state." plus the § State Contract enumeration (Tracked in Git / Moved separately / Ignored runtime state / Staged external state / Manual model bundle) — PORTABILITY.md § Portability Tiers and § State Contract.
2. **Source class:** both (UPKEEP_ATLAS.md line 49 and AGENT_DOCUMENTATION_UPKEEP_REPORT.md line 180 independently name portable-state boundaries/snapshot behavior as this doc's owned truth)
3. **Invariant protected:** For any path in the repo, its portability class (and therefore how it moves between machines, or deliberately doesn't) is written down; nothing is ambiguous between "tracked", "snapshot-moved", "staged", and "ignored".
4. **Failure prevented:** Secrets/state committed to git; runs or auth state silently lost in a clone because nobody knew it wasn't in the repo; machine-specific state assumed portable.
5. **Historical origin:** Introduced 54ed928 (2026-02-14, "Separate local state from git and add snapshot tooling"); tightened 08eed30 (2026-04-18, "Tighten portability snapshot contract"); extended for the gateway 890379c (2026-07-09). [documented]
6. **Mechanism vs principle:** mechanism: a tiered contract section listing exact paths per tier, matching export/import scripts (all four scripts verified present); principle: an explicit, exhaustive contract classifying all state by how it survives relocation, co-maintained with the tooling that implements it; portability: high — the tier taxonomy generalizes to any project with local state; alternatives: .gitignore comments only, backup manifests; non-applicability: stateless projects.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE domain-13: A mechanical guard verifies the state contract (and doc path-portability) before commit/push
1. **Rule as written:** "Run this before commit/push: `./scripts/verify_portability_layout.sh`. It fails if: anything under `runs/` or `uploads/` is tracked beyond `.gitkeep`; any `.db`/`.sqlite*` file is tracked; anything under `.portable_state/` is tracked; portability-sensitive tracked files embed the current machine's absolute repo path" — PORTABILITY.md § Portability Verification Guard.
2. **Source class:** primary
3. **Invariant protected:** The declared state contract (domain-12) is machine-checked, not just prose. Verified: the script exists and implements exactly these checks; notably its fourth check greps README.md, PORTABILITY.md, project_structure.md, and sample payload files for the current machine's absolute repo root — i.e. documentation truthfulness/portability is itself under automated verification.
4. **Failure prevented:** Contract/reality drift where the doc claims state separation but a DB or upload quietly becomes tracked; docs containing paths that are lies on any other machine.
5. **Historical origin:** unknown precisely; plausibly added or hardened in 08eed30 "Tighten portability snapshot contract" (2026-04-18) or 9a913b1 "Harden portable path persistence" (2026-05-09). [inferred]
6. **Mechanism vs principle:** mechanism: a shell guard run manually before commit/push, asserting over `git ls-files` and grepping docs for machine-specific literals; principle: contracts stated in prose get an executable verifier, and the verifier checks the docs themselves for machine-local truth leakage; portability: high; alternatives: pre-commit hooks, CI jobs, lint rules; non-applicability: none significant where a contract exists.
7. **Activation model:** trigger-activated — trigger/condition: about to commit/push.
8. **Conflicts:** none
**Git flag:** Did the guard (or any of its four checks) originate from an actual incident — e.g. a tracked `.db`/upload or a machine-absolute path leaking into a tracked doc? Check when scripts/verify_portability_layout.sh appeared and what motivated 08eed30 and 9a913b1.

### RULE domain-14: Post-relocation data repair is dry-run by default and backs up before rewriting
1. **Rule as written:** "The helper is dry-run by default. To write changes, pass `--apply`; it backs up `runs/queue.db` and changed `runs/**/*.json` files under `state_backups/` before rewriting. ... external media paths outside the repo are reported and left unchanged." — PORTABILITY.md § Stored History Path Normalization.
2. **Source class:** primary
3. **Invariant protected:** Historical state repair (normalizing absolute paths after a checkout moves) cannot destroy the only copy of history: preview first, back up second, mutate third; out-of-contract paths are reported, never touched.
4. **Failure prevented:** Irreversible corruption of run history during migration; silent rewriting of external paths the tool doesn't own.
5. **Historical origin:** Likely tied to 9a913b1 "Harden portable path persistence" (2026-05-09). [inferred]
6. **Mechanism vs principle:** mechanism: a Python helper with `--apply` gating and automatic `state_backups/` copies (script verified present); principle: maintenance operations on historical records default to non-destructive preview, take backups before mutation, and refuse to touch data outside their declared ownership; portability: high; alternatives: transactional migrations, snapshot-before-migrate policies; non-applicability: regenerable data where loss is cheap.
7. **Activation model:** trigger-activated — trigger/condition: historical `runs/` state imported into a different checkout path.
8. **Conflicts:** none

### RULE domain-15: Adjacent owners document the shared boundary on both sides and update it together
1. **Rule as written:** PORTABILITY.md § State Contract: "`services/api-gateway/data/` — ... deleting this directory loses API-job-id lookup, polling, and pending automatic delivery ... Delete it only when no gateway jobs are active ..."; mirrored in services/api-gateway/README.md § State, retention, and portability: "`data/` is gitignored and is **not** part of the PromptHelper portability snapshot contract (`PORTABILITY.md`)."
2. **Source class:** primary
3. **Invariant protected:** When one domain's state sits at another owner's boundary (gateway runtime state vs the portability snapshot contract), both owner docs describe the same boundary with consistent consequences and cross-reference each other.
4. **Failure prevented:** A reader of only one doc making a destructive call (deleting `data/`, or expecting the snapshot to carry it); the two docs drifting into contradictory accounts of who owns the directory.
5. **Historical origin:** documented — both files were updated in the same commit, 890379c (2026-07-09, "Harden API gateway docs and cancel semantics from review findings"), which added the gateway entry to PORTABILITY.md's ignored-state list; the commit message attributes the change to review findings.
6. **Mechanism vs principle:** mechanism: mirrored boundary paragraphs with mutual cross-references, edited in one commit; principle: cross-domain boundaries are documented redundantly-but-consistently on both sides and treated as a single unit of update; portability: high; alternatives: one canonical boundary doc both sides link to (avoids the dual-maintenance cost this mechanism accepts); non-applicability: boundaries nobody operates across.
7. **Activation model:** trigger-activated — trigger/condition: a component introduces or changes state/behavior adjacent to another owner's contract.
8. **Conflicts:** none — the two descriptions were checked against each other and agree in substance and consequences.
**Git flag:** Commit 890379c says "from review findings": what review process produced those findings (human review? agent doc-review pass?), and did it update both owner docs in one pass by stated policy or by convenience? This bears on whether dual-sided boundary maintenance is a deliberate rule or a one-off.

### RULE domain-16: The sidecar couples to the core only through the core's public contract
1. **Rule as written:** "without touching the PromptHelper core codebase ... The gateway talks to PromptHelper **only** through its existing HTTP endpoints: POST /api/upload ..., POST /api/queue/enqueue ..., GET /api/queue/[id] ... the upstream `/api/queue/[id]/results` route is batch-only and is not used." — services/api-gateway/README.md, opening section.
2. **Source class:** primary
3. **Invariant protected:** The gateway's entire dependency surface on the core is three named public endpoints — so core internals can change freely, and the doc even records which nearby endpoint is deliberately NOT used and why.
4. **Failure prevented:** Hidden coupling (direct DB reads, internal imports) that breaks silently when the core evolves; future maintainers "helpfully" wiring the gateway into internals; misuse of the batch-only results route.
5. **Historical origin:** Stated at service creation, d48e9e5 (2026-07-09); the "batch-only and is not used" clarification came in the same-day hardening 890379c. [documented]
6. **Mechanism vs principle:** mechanism: a README contract paragraph enumerating the exact upstream endpoints used and one deliberately unused; principle: integration surfaces are documented as explicit allowlists, including negative statements about tempting-but-wrong interfaces; portability: high; alternatives: API client modules as the only import path, contract tests; non-applicability: components intended to share internals.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE domain-17: Trust-boundary expansion is gated on named prerequisites, recorded where the boundary is documented
1. **Rule as written:** "Do **not** bind non-loopback interfaces or expose it on a tailnet until authentication and remote file upload/download exist (see 'Future'). WSL2 localhost forwarding already makes the loopback port reachable from the Windows side ...; treat that as the intended reach." — services/api-gateway/README.md § Security and trust boundary.
2. **Source class:** primary
3. **Invariant protected:** The current security posture (unauthenticated, loopback-only, full-filesystem-permission caller trust) is stated bluntly, its actual reach (including the WSL2 nuance) is stated precisely, and the conditions under which it may change are enumerated and cross-linked to the Future section.
4. **Failure prevented:** Someone exposing an unauthenticated token-spending, arbitrary-file-read/write service to a network because the docs undersold the risk or never said when exposure becomes acceptable.
5. **Historical origin:** Section present from creation and hardened same day (d48e9e5 → 890379c, both 2026-07-09, the latter "from review findings"). [documented]
6. **Mechanism vs principle:** mechanism: a security-boundary section pairing a hard prohibition with named unlock prerequisites and a pointer to the recorded future plan; principle: risky capability expansions are pre-gated in documentation — "not until X and Y exist" — so the unlock condition survives personnel and context changes; portability: high; alternatives: feature flags with enforced prerequisites, deployment policy checks; non-applicability: services already behind platform-level auth.
7. **Activation model:** trigger-activated — trigger/condition: a proposal or temptation to bind non-loopback interfaces / expose the service beyond the machine.
8. **Conflicts:** none

### RULE domain-18: Templates are captured from known-good observed runs; the authoritative artifact is distinguished from its derived lookalike
1. **Rule as written:** "each is a captured `jobs.request_json` from a known-good run (the source of truth for a run's settings) ... Do **not** copy a run folder's `request.json` into a template — that file is the concrete post-processing execution request ..., not the queued request." Also: "Provider settings are fixed by the templates ... To change these, re-capture the template." — services/api-gateway/README.md § Adding a workflow to the API and § Submitting jobs.
2. **Source class:** primary
3. **Invariant protected:** Gateway request templates reflect configurations proven to work (run in the UI first, then captured via `npm run capture-template`), and maintainers know which of two similar-looking artifacts is authoritative. Verified: capture-template script exists (services/api-gateway/scripts/capture-template.ts) and templates/ holds exactly the five workflow JSONs the README's table lists.
4. **Failure prevented:** Hand-authored or wrong-artifact templates encoding never-tested settings; the subtle bug of capturing the materialized execution request (defaults filled, contexts baked) instead of the reusable queued request; config drift fixed by hand-editing instead of re-observation.
5. **Historical origin:** Procedure documented at service creation, d48e9e5 (2026-07-09). [documented]
6. **Mechanism vs principle:** mechanism: a capture script keyed by queue job UUID plus an explicit warning distinguishing `jobs.request_json` (authoritative) from `request.json` (derived); principle: configuration is derived from observed working reality rather than authored from belief, and near-identical artifacts get an explicit authority ruling — the same observed-over-authored hierarchy as domain-03, applied to configuration; portability: high; alternatives: golden-config tests, config generated from a validated run log; non-applicability: configs with no runnable reference reality.
7. **Activation model:** trigger-activated — trigger/condition: registering a new workflow in the API or changing a template's provider settings.
8. **Conflicts:** none

### RULE domain-19: Unbuilt plans are quarantined under an explicit "recorded, not yet implemented" label
1. **Rule as written:** "## Future (recorded, not yet implemented)" followed by batch submission, multipart upload/auth ("all prerequisites for Tailscale exposure"), and auto-cleanup — services/api-gateway/README.md § Future.
2. **Source class:** primary
3. **Invariant protected:** Every capability the README describes outside this section exists; aspiration is present (so intent isn't lost) but structurally impossible to mistake for current behavior.
4. **Failure prevented:** Doc-reality drift where readers or agents act on features that don't exist; loss of the security-prerequisite plan that domain-17 depends on.
5. **Historical origin:** Present from d48e9e5 (2026-07-09). [documented]
6. **Mechanism vs principle:** mechanism: a labeled Future section that other sections cross-reference (the security boundary points into it); principle: strict segregation of is-state from intended-state within one document, with the intended-state explicitly marked as unimplemented; portability: high; alternatives: issue trackers, ROADMAP.md; non-applicability: none — though external trackers can substitute.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE domain-20: Operational docs pair executable probes with interpretations of their failure outputs
1. **Rule as written:** "`curl -s http://127.0.0.1:8900/health` ... `ok:false` with status 503 means the PromptHelper web server is not reachable — start it first; the gateway does not run jobs itself." and "The gateway does not hot-reload — restart it after code or template changes (`EADDRINUSE` on 8900 means an old instance is still running)." — services/api-gateway/README.md § Start.
2. **Source class:** primary
3. **Invariant protected:** The gap between "the docs say it works" and "it is working right now" is closable with a copy-pasteable probe, and the two most likely bad outputs (503, EADDRINUSE) are pre-translated into causes and actions.
4. **Failure prevented:** Misdiagnosing an upstream-down condition as a gateway bug; debugging a stale process as if it were the edited code; agents asserting service health from configuration instead of observation.
5. **Historical origin:** Present from d48e9e5 (2026-07-09). [documented]
6. **Mechanism vs principle:** mechanism: health endpoint + curl one-liner + named error-signature explanations in the Start section; principle: verification commands ship with a decoding table for their failure modes, turning probes into diagnoses; portability: high; alternatives: `make doctor` scripts, structured status pages; non-applicability: none significant for anything that runs.
7. **Activation model:** trigger-activated — trigger/condition: starting the service, debugging it, or verifying a change against the running system.
8. **Conflicts:** none

---

## Cluster observations

**The narrow-owner pattern is real and three-layered.** Each document owns one domain and expresses ownership three ways: positive scope (Purpose/"Use it when"), altitude ("intentionally more operational than ARCHITECTURE.md"), and negative scope ("Still intentionally out of scope here"). The secondary synthesis layer (AGENTS.md, UPKEEP_ATLAS.md, AGENT_DOCUMENTATION_UPKEEP_REPORT.md — all untracked, created 2026-07-12) routes to these documents but adds no rules not already present in them for this cluster; every rule above stands on primary evidence, and no rule here is recent-synthesis-only.

**Ownership extends below prose.** The pricing domain shows ownership at three altitudes: the doc owns the procedures, the JSON catalog owns the facts (with its own version, review stamps, per-source `verified_on` dates, and notes that restate the doc's precedence rule), and parity tests own the executable truth. The doc's "Last reviewed" stamp and the catalog's `catalog_version` carry the same date (2026-05-19), which suggests stamp alignment across the doc/data pair is deliberate.

**Coordinated updates are practiced, not just prescribed.** Commit dd97de2 (2026-05-20) changed guide + catalog + docs/model-inventory.md + both language resolvers + parity fixtures + tests in one commit; commit 890379c (2026-07-09) changed both sides of the gateway/portability boundary in one commit. The § Deliberate Behavior Freezes co-update list is therefore descriptive of actual practice.

**Evidence hierarchies recur in three guises:** observed cost beats estimated cost (domain-03); captured known-good `jobs.request_json` beats hand-authored or derived `request.json` (domain-18); richer recoverable child aggregates beat stale persisted legacy totals (UNIVERSAL_PRICING.md § Case 4 / failure mode 4 — recorded here as context, since it is product behavior expressing the same precedence philosophy). The shared shape: reality-derived artifacts outrank authored or stale ones, and evidence class must never be misrepresented (no invented provenance).

**Freshness practice is uneven.** Only UNIVERSAL_PRICING.md carries a "Last reviewed" stamp; PORTABILITY.md and the gateway README have none. Possible readings: the stamp practice postdates PORTABILITY.md's creation and the gateway README was too new to need one (created and hardened the same day); or stamps are reserved for docs mirroring volatile external facts. Flagged implicitly under domain-09's conflict note — a generalizing framework should decide whether stamps are per-volatility or universal.

**Verification is graded by domain risk.** Pricing (money, external volatility): checklist + named test suites + typecheck command. Portability (data loss): a guard script that runs before commit and even greps the docs for machine-local paths — automated doc-truthfulness checking. Gateway (new, operational): curl probes with failure interpretation. The verification investment tracks the cost of being wrong.

**Anomalies / notes:**
- UNIVERSAL_PRICING.md's stamp says 2026-05-19 but the commit landed 2026-05-20 01:25 — the stamp records the verification date of catalog sources, not the commit date. Not a defect; worth knowing when interpreting stamps.
- PORTABILITY.md predates the pricing guide by two months and evolved through 5 commits including one incidental touch (f522920, a feature commit) — owner docs here are living files edited alongside features, not periodically rewritten.
- The gateway README embeds unusual amounts of contract precision for a README (error-code tables, outcome matrices). Both gateway commits are the same day and the second cites "review findings" — a same-day harden-from-review cycle at component birth.

**Candidate do-not-generalize items:**
- The specific four checks of verify_portability_layout.sh (e.g. `.gitkeep` placeholder assertions, rg-based path grep) are shaped by this repo's runs/uploads layout and WSL2 single-machine reality; generalize the "executable contract guard incl. doc-path check" principle, not the check list.
- The WSL2 loopback-forwarding note (domain-17) is machine-topology-specific; the generalizable part is "state the boundary's actual reach, including surprising defaults," not the WSL2 fact.
- The `execution_ledger_v1` contract details, zero-cost `oauth_cli` semantics, and parent-aggregation rules (UNIVERSAL_PRICING.md Core Rules 4–6, § Explicit Zero-Cost Semantics, integration patterns A–D) are product pricing behavior, deliberately not recorded as upkeep rules here.
- Dual-sided boundary documentation (domain-15) carries a real dual-maintenance cost; before generalizing, the git flag on 890379c should establish whether it is policy or a one-off, since a single canonical boundary doc is a cheaper alternative.
- The "run it in the web UI first, then capture" template flow (domain-18) presumes an interactive reference implementation exists; the principle (config from observed reality) generalizes, the mechanism doesn't always.
