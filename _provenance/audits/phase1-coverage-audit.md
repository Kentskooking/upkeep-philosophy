# Phase 1 Coverage Audit — five-document re-read + cluster-observation sweep

- **Auditor:** coverage
- **Date:** 2026-07-12
- **Method:** Independently re-read, in full and before consulting the inventory: (1) `agents/prompthelper-oracle/UPDATE_GUIDE.md`, (2) `docs/dataflow-README.md`, (3) `agents/prompthelper-feature-integration/SKILL.md`, (4) `PORTABILITY.md`, (5) `UPKEEP_ATLAS.md` (all under the read-only specimen `~/projects/prompthelper-local`). Built my own rule list per document, then mapped every rule against `PRINCIPLE_INVENTORY.md` and the nine group files, reading the full records of every principle that cites these five documents. Separately read every `## Cluster observations` section in all twelve `extraction/*.md` cluster files and checked each substantive observation for a landing spot (principle, group note, or `CONTRADICTION_REGISTER.md` entry). Verified quoted source text against the specimen (read-only). No writes were made outside `_provenance/audits/`.

---

## Part A — Independent rule lists and coverage disposition

### A.1 UPDATE_GUIDE.md (oracle) — 15 distinct rules found; all covered, no distortion

| # | Rule (my reading) | Inventory home | Disposition |
|---|---|---|---|
| 1 | Keep the atlas current without becoming "another drifting documentation island" | P-authority-ownership-05 | covered; verbatim quote confirmed |
| 2 | Canonical responsibilities: one job per file | P-routing-doc-structure-05; P-change-propagation-03 | covered |
| 3 | Update workflow: read routing index → check repo state → read changed code before deciding | P-verification-evidence-01 (steps 1–3, 11 cited) | covered |
| 4 | Conditional re-checks (dataflow docs / PORTABILITY.md / UNIVERSAL_PRICING.md when touched) | P-change-propagation-05/-06 (conditional re-check steps cited) | covered |
| 5 | "Update only the affected oracle files" (surgical) | P-change-propagation-07 | covered |
| 6 | Entry-language changes propagate to launcher config (openai.yaml) and entry docs | P-change-propagation-04 (step 9 + § Which File To Update cited) | covered |
| 7 | Provenance policy: current docs first; session notes historical, not default routes | P-provenance-records-01/-02/-03 | covered |
| 8 | Mirror sync: diff -rq / cp -a / diff -rq; final diff clean before done | P-authority-ownership-04 | covered; archaeology (rule absent at pack creation, added d8fe695) is a genuine correction of naive reading |
| 9 | Request sandbox approval rather than skip the sync | P-authority-ownership-04 (quoted) | covered |
| 10 | Minimum verification commands before updating (git status/log, rg) | P-verification-evidence-01 mechanisms | covered |
| 11 | Which-file-to-update change-class table | P-change-propagation-03 | covered — but see finding F3 (count error: "twelve" vs actual eleven classes) |
| 12 | No huge pasted outputs / no copied source files / not a second source of truth | P-authority-ownership-05 | covered |
| 13 | "Do not claim a behavior is current unless you verified it or clearly marked it as historical" | P-verification-evidence-02 | covered |
| 14 | Installed mirror is never the authoring source | P-authority-ownership-04/-08 | covered |
| 15 | Sandbox config is the actual blast-radius control; "The markdown files only describe the policy." | P-agent-conduct-12 (+ P-agent-conduct-02 for the mode-scoped write widths) | covered; verbatim quote confirmed |

### A.2 docs/dataflow-README.md — 10 distinct rules found; all covered, no distortion

| # | Rule (my reading) | Inventory home | Disposition |
|---|---|---|---|
| 1 | Declared scope: included/excluded path list | P-structured-maps-07 | covered |
| 2 | Every Mermaid node id has a matching JSON `node_id` (parity contract) | P-structured-maps-01 | covered; 48=48 parity re-verified by consolidator |
| 3 | Caveats list: compat wrappers/deprecated endpoints labeled, never silently dropped | P-interpretation-pitfalls-01 | covered |
| 4 | JSON key-by-key reading contract (node_id/label/scripts/branches_on/downstream/notes) | P-structured-maps-02 | covered |
| 5 | Start from entry points; first meaningful routing decision, not every helper call (altitude) | P-structured-maps-08 | covered |
| 6 | Node-id stability; Mermaid+JSON node sets change together on material split/merge | P-structured-maps-03 + -01 | covered |
| 7 | Refresh line ranges when referenced block meaningfully moves | P-structured-maps-06 | covered; the "mechanical global validation" extension is honestly labeled as an archaeology-derived demand (violation-then-rule; no validator ever existed), not misattributed to the README |
| 8 | Ordered hotspot re-check list (worker.ts first; image2image pair together; phase-bounded clip re-check) | P-structured-maps-09 (do-not-generalize: yes) | covered; phase-bound retirement caveat carried |
| 9 | Deprecated/ambiguous paths recorded in scope.excluded or notes instead of silent omission | P-structured-maps-07 | covered |
| 10 | Post-edit maintenance check: parse JSON, compare id sets, spot-check new branches | P-structured-maps-10 | covered; its bounds-check blind spot is correctly logged (CR-06) |

### A.3 agents/prompthelper-feature-integration/SKILL.md — 14 distinct rules found; 13 covered, 1 missing (F2)

| # | Rule (my reading) | Inventory home | Disposition |
|---|---|---|---|
| 1 | Discovery Note: never assume harness auto-discovery; wire discovery explicitly | P-routing-doc-structure-03 | covered |
| 2 | Default stance: reuse/compose before creating; new abstraction only when nothing expresses it | P-routing-doc-structure-11 | covered |
| 3 | External adjunct subordinate to repo-owned policy; local fallback checklist | P-authority-ownership-06 | covered |
| 4 | **§ First Response: targeted clarifying questions only when the answer changes which pathway is extended; 1–3 questions; otherwise reasonable assumption and proceed** | **none** | **MISSING — see finding F2.** Not among integration-01..27; greps for "First Response"/"reasonable assumption"/"one to three" return nothing anywhere in `_provenance` |
| 5 | Map feature to nearest precedent; enumerate full travel path | P-change-propagation-02 | covered |
| 6 | § 1a integration checklist; "Do not assume a feature is complete because the runner works" | P-change-propagation-02 | covered; quote confirmed |
| 7 | Composition: consistent defaults across UI/schema/server; no second storage location; avoid-list | P-change-propagation-02; P-authority-ownership-03; P-routing-doc-structure-11 | covered |
| 8 | § 2a mandatory bridge/usage/cost guards; shared normalized schema over local token keys | P-verification-evidence-04 | covered; quote confirmed |
| 9 | Verify lightly but end to end; smallest set; no full suite w/o blast-radius reason | P-verification-evidence-03 | covered |
| 10 | Prompt the user to manually test locally (human-in-the-loop handoff) | P-verification-evidence-03 (mechanism: "human-in-the-loop manual-test handoff", via integration-06) | covered |
| 11 | § 4 docs are part of the integration work; narrowest doc; oracle only for stable knowledge; no new doc files | P-change-propagation-01/-07; P-routing-doc-structure-07/-12 | covered |
| 12 | Closeout: summary, targeted commit offer, never auto-commit | P-agent-conduct-03 | covered |
| 13 | Dirty-worktree stop-and-ask | P-agent-conduct-01 | covered |
| 14 | Minimal Output Standard: per-artifact report-or-justify ("...and a short reason for any that were not changed") | P-change-propagation-08 (with the f6ce05e 3h09m archaeology) | covered |

### A.4 PORTABILITY.md — 6 upkeep-relevant rules found; all covered, no distortion

| # | Rule (my reading) | Inventory home | Disposition |
|---|---|---|---|
| 1 | Exhaustive tiered state contract (tracked / moved separately / ignored / staged / manual bundle) | P-structured-maps-14 | covered |
| 2 | Ignored runtime state declared with deletion consequences (gateway `data/` ledger) | P-routing-doc-structure-06/-13 | covered |
| 3 | Path normalization helper: dry-run default, backup before rewrite, external paths reported and left alone | P-agent-conduct-20 | covered; quote confirmed |
| 4 | Verification guard before commit/push; fails on tracked state, tracked DBs, embedded machine-absolute paths (automated doc-truthfulness check) | P-verification-evidence-15 | covered |
| 5 | Repo-relative paths in persisted history; no machine-specific absolute paths | P-structured-maps-15 (with the deliberate operator-doc exemption preserved) | covered |
| 6 | Staged ADC removes hidden `$HOME` dependency in portability-sensitive flows | absorbed into 1/5 (state contract + no-host-specific-deps) | adequately covered; product-mechanism detail correctly not promoted |

### A.5 UPKEEP_ATLAS.md — 23 distinct rules found; 22 covered, 1 dropped clause (F1)

All eight philosophy principles, the authority ladder (with its total-order form correctly flagged recent-synthesis-only, including the "guide may impose a safe workflow but never overrules verified behavior unless it owns that contract" clause inside P-authority-ownership-01), the documentation classes (owner docs / maps / agent orientation / provenance / archive / generated), the change-trigger matrix with its definition of "review," the six-stage workflow (authority-ordered propagation, validate-alignment, close-out honesty), the dataflow and mirror contracts, freshness evidence ("a date alone is not proof"), all seven anti-drift rules, the known-gaps backlog ("a review queue, not permission to broaden unrelated work"), and the nine-condition definition of documentation-complete (flagged recent-only at that granularity) map to principles as indexed. The atlas self-exception to extend-don't-create is properly adversarially handled (CR-14), as is the report-duplicates-atlas day-one violation (CR-02).

**Exception — dropped clause:** § Known Gaps / Freshness automation: **"Add focused automation only where it can validate a real contract without creating noisy churn."** Extracted as a named sub-rule of gov-22 (extraction/gov.md line 233) but not carried by P-provenance-records-16 (gov-22's only home), whose statement compresses the sub-rules to "constraints on how." No other principle carries it: greps for "real contract"/"noisy churn" across `inventory/` and the register hit nothing. See finding F1.

---

## Part B — Cluster-observation sweep (all 12 extraction files)

Observations that DID land (verified): pointer-vs-fact duplication boundary (CR-03); atlas self-exception (CR-14); authority-marker inversion / "designation plus freshness, not typography" (P-authority-ownership-01 statement, P-provenance-records-22); negative-assertion reporting and dual-channel verdicts (P-agent-conduct-11); exit-code semantics (P-interpretation-pitfalls-11); frozen-doc-requires-maintained-mirror coupling (P-routing-doc-structure-09 do-not-generalize); change-anchored-freshness + co-commit-discipline coupled pair (P-freshness-live-truth-07 conflicts + group notes); tool-loaded files attract state accretion (P-routing-doc-structure-01 origin, labeled inferred); phase-bounded procedure steps must be retired (P-structured-maps-09); prose/live redundancy both-halves warning (P-freshness-live-truth-08); two-tier implementer/reviewer verification pairing (P-verification-evidence-03 ↔ -13, resolved-by-design conflict note); stamp-semantics nuance (P-freshness-live-truth-05); "not a changelog" vs delta lists (CR-13); anchor count 12-vs-11 (CR-07, correctly refuses to adjudicate); untracked-synthesis meta-caveat (systematically enforced via recent-synthesis-only flags).

Observations that did NOT land (findings F5–F8 below): now/still density as a measurable drift indicator (root); ownership of embedded hardcoded command lines (oraclegov); the general gitignored/untracked-evidence lesson (gov — present only as a P-authority-ownership-08 origin caveat); ungoverned retention of evidence artifacts referenced by durable records (image2image — present only as a do-not-generalize aside in P-structured-maps-16).

---

## Part C — Findings

### F1 — MAJOR — mission-critical when-NOT-to-add-process clause dropped at consolidation
- **Where:** P-provenance-records-16 (inventory/groups/provenance-records.md) vs extraction/gov.md line 233 vs UPKEEP_ATLAS.md § Known Gaps / Freshness automation.
- **Problem:** The specimen's only general automation-admission rule — "Add focused automation only where it can validate a real contract without creating noisy churn" — was extracted as a gov-22 sub-rule but appears nowhere in the inventory. P-16's statement reduces it to "constraints on how." The corpus otherwise argues the opposite direction only (P-structured-maps-10: prefer committed executable checks; P-verification-evidence-15: guards back contracts). The mission statement makes when-NOT-to-add-process first-class content; this is its clearest specimen articulation.
- **Suggested fix:** Restore the clause as an explicit element of P-provenance-records-16's statement, or better, as a flagged sub-component/companion principle in verification-evidence or structured-maps ("automation admission rule: an automated check must validate a real contract; reject checks whose output is churn"), marked recent-synthesis-only like its parent.

### F2 — MINOR — feature-integration § First Response never extracted
- **Where:** agents/prompthelper-feature-integration/SKILL.md § First Response; extraction/integration.md (rules 01–27); no inventory record.
- **Problem:** The clarifying-question discipline (ask only when the answer changes which existing pathway is extended; 1–3 questions; scope/placement/persistence focus; otherwise assume-and-proceed) is a distinct rule in one of the five audited documents with no corresponding extraction rule or principle, and no recorded out-of-scope decision. P-agent-conduct-10 already quotes the phase-gate sibling ("Ask a concise question only when the missing information would make a commit gate unsafe") — a second independent primary source that would have generalized cleanly ("interrupt the human only when the answer changes the action"). Scope is arguable (interaction protocol vs doc upkeep), which is why this is minor rather than major — but the omission is currently silent.
- **Suggested fix:** Either extract and fold into P-agent-conduct-10 (or a small new agent-conduct principle) with the two-source support, or record an explicit exclusion rationale in extraction/integration.md's observations.

### F3 — MINOR — count error: "twelve change classes" in P-change-propagation-03
- **Where:** inventory/groups/change-propagation.md, P-change-propagation-03 sources line ("twelve change classes each mapped to owning file(s)"); same error originates in extraction/oraclegov.md cluster observations ("The 12-row 'Which File To Update' table").
- **Problem:** UPDATE_GUIDE.md § Which File To Update contains eleven top-level change classes (lines 70–92; the portability entry's two sub-bullets are one class). In an inventory that elsewhere refuses to adjudicate a 12-vs-11 dispute (CR-07) and warns against citing uncommitted counts as exact, an incorrect count in a source citation is worth fixing.
- **Suggested fix:** Change to "eleven change classes" (or "eleven change-class bullets") in P-change-propagation-03 and note the extraction-layer origin of the error.

### F4 — MINOR — master index methodology miscounts the extraction layer
- **Where:** PRINCIPLE_INVENTORY.md § Methodology ("Thirteen per-cluster extraction files").
- **Problem:** There are twelve per-cluster extraction files (dataflow, decisions, domain, figma, gov, image2image, integration, jsonblend, oraclecontent, oraclegov, root, services) plus six archaeology files. "Thirteen" matches neither count.
- **Suggested fix:** Correct to "twelve per-cluster extraction files (plus six git-archaeology files)" or state explicitly what the thirteenth is.

### F5 — MINOR — orphaned observation: "now/still" temporal-language density as a measurable drift indicator
- **Where:** extraction/root.md § Cluster observations ("a future framework should treat 'now/still' density as a measurable drift indicator"); no landing spot in any group, group note, or register entry.
- **Problem:** A substantive, portable drift-detection heuristic with an explicit hand-off to the framework phase is currently invisible to synthesis. Exclusion may be by design (it is extractor recommendation, not specimen rule), but nothing records that decision.
- **Suggested fix:** Add as a mechanism/alternatives note under P-freshness-live-truth-06 (make drift detectable), clearly labeled extractor-derived, or log the deliberate exclusion.

### F6 — MINOR — orphaned observation: embedded command lines have no ownership rule
- **Where:** extraction/oraclegov.md § Anomalies (the `rg` line in UPDATE_GUIDE § Minimum Verification Commands "hardcodes repo-specific search roots... no rule assigns ownership of keeping that command line current").
- **Problem:** Runnable commands embedded in maintenance procedures are themselves rot-prone maintained artifacts; the inventory acknowledges the liability only inside P-verification-evidence-05's do-not-generalize note, without the ownership/refresh-trigger insight.
- **Suggested fix:** Extend P-verification-evidence-05 (verification commands are part of the documentation) with an explicit clause that embedded command surfaces need the same owner/refresh treatment as any volatile fact, citing the oraclegov anomaly.

### F7 — MINOR — the untracked/ignored-evidence lesson stayed a caveat instead of becoming portable content
- **Where:** extraction/gov.md § Anomalies ("claims about ignored material are structurally single-source"); extraction/root.md (the whole 2026-07-12 event is uncommitted; "the working tree itself is the primary artifact"); carried only as origin caveats in P-authority-ownership-08 and P-provenance-records-20.
- **Problem:** The generalizable rule — governance/synthesis artifacts must enter version control (or equivalent corroborable storage) before they can be relied on or corroborated; gitignoring a doc makes every claim about it single-source — is demonstrated twice by the specimen but exists nowhere as statement-level content.
- **Suggested fix:** Add as an explicit sub-clause of P-authority-ownership-08 or a freshness-live-truth mechanism note; at minimum flag for the synthesis phase.

### F8 — MINOR — orphaned observation: ungoverned retention of referenced evidence artifacts
- **Where:** extraction/image2image.md § Anomalies (b) — eval worksheet embeds absolute `runs/...` evidence paths "whose retention is not governed by anything in the pack"; acknowledged only inside P-structured-maps-16's do-not-generalize.
- **Problem:** Durable records that cite evidence artifacts need a retention/ownership rule for that evidence, or the record's falsifiability rots independently of the doc. Adjacent principles (P-provenance-records-04 evidence identifiers; P-structured-maps-16 curation) each carry half.
- **Suggested fix:** Note under P-provenance-records-04 that evidence-identifier durability implies a retention expectation on the identified artifacts, citing the image2image anomaly.

---

## Part D — Explicit negative results (what was checked and NOT found wrong)

- No blocker-level findings: no principle citing these five documents makes a false or unsupported claim; every quoted source line I spot-checked against the specimen matched verbatim (drifting-island, sandbox blast-radius sentence, report-or-justify bullet, mandatory-guards sentence, scope.excluded step 9, placeholder-anchor ban, portability guard conditions, atlas line 49/225 references, "5-line stub" — accurate as a physical line count of the actual stubs).
- No material distortion found. The riskiest compressions were checked specifically: P-structured-maps-06 does not misattribute mechanical validation to dataflow-README (labels it an archaeology-derived demand); P-authority-ownership-01 does not launder the 8-rung total order (flagged recent-only at sub-component level); P-change-propagation-04's Figma set, P-change-propagation-08's nine-condition gate, and P-routing-doc-structure-09's "subordinate" wording are all correctly sub-flagged; P-verification-evidence-03 correctly preserves both the smallest-sufficient ceiling and the end-to-end floor rather than flattening integration-06.
- Coverage from the five documents is otherwise complete against my independent rule lists (15 + 10 + 14 + 6 + 23 rules; 66 of 68 fully covered, F1 clause-level, F2 rule-level).
- The contradiction register correctly holds the coverage-adjacent tensions I re-derived independently (CR-02, CR-03, CR-06, CR-07, CR-13, CR-14, CR-15, CR-16).
