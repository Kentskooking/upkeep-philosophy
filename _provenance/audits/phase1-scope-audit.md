# Phase 1 Scope Audit — mission-fit sweep of all active principles

- **Auditor:** scope (mission-scope auditor)
- **Date:** 2026-07-12
- **Inputs read in full:** `_provenance/PRINCIPLE_INVENTORY.md`; all nine `_provenance/inventory/groups/*.md` (138 active principles + 2 merge stubs); `_provenance/CONTRADICTION_REGISTER.md` (spot-checked for scope entries).
- **Nothing outside `_provenance/audits/` was written or modified. The specimen repo was not touched.**

## Mission definition applied

> The inventory feeds a project-agnostic framework whose sole mission is keeping documentation, project maps, and agent-facing instructions truthful and aligned with reality as a project evolves — including when structure should arrive, and the rule metabolism (birth, audit, retirement) with when-NOT-to-add-process as first-class content.

**Operationalization.** A principle is in scope if its *object* is documentation, maps/inventories, agent-facing instructions, or the provenance/record layer, and its *invariant* is truthfulness/alignment-with-reality (or structure-timing / rule metabolism / process-proportionality). Explicitly out per the mission: product/domain behavior dressed as a principle; generic software-engineering process with no documentation-alignment component; debugging technique unrelated to doc truthfulness; agent runtime conduct that never touches documentation quality. Explicitly sanctioned as borderline-keep: scope-preservation rules that protect unrelated work during upkeep operations.

**Verdict semantics.**
- **DROP** — out of scope entirely (severity: blocker). Any salvageable residue is named for merge elsewhere.
- **RESCOPE** — contains an in-scope core; the rescoped statement is given (severity: major).
- **KEEP-BORDERLINE** — in scope only via a stated argument, which must travel with the principle (severity: minor).
- **KEEP** — directly in scope; not listed individually except in the roster.

## Summary

| Verdict | Count |
|---|---|
| KEEP | 91 |
| KEEP-BORDERLINE | 28 |
| RESCOPE | 11 |
| DROP | 8 |
| **Total active** | **138** |

Distribution of trouble: **verification-evidence is the most misaligned group (11 of 17 flagged: 5 DROP, 5 RESCOPE, 1 borderline)** — much of it is verification-of-code-changes and debugging methodology, not doc-truthfulness discipline. **agent-conduct is borderline-heavy as predicted (16 of 23 KEEP-BORDERLINE, 3 DROP)** — most records survive only via the sanctioned scope-preservation / record-substrate / audit-leg arguments, which must be carried explicitly. **interpretation-pitfalls held up far better than expected (2 RESCOPE, 2 borderline, 11 clean keeps)** — its content is overwhelmingly documentation-of-misreading-hazards, which is squarely in mission. freshness-live-truth and change-propagation are essentially clean.

---

## DROP findings (blocker)

### D1. P-verification-evidence-07 — Instance evidence before code inference (artifact-first diagnosis)
- **Evidence seen:** Statement prescribes an investigation *order* for diagnosing a specific run/job ("canonical inspection tool → instance records → run artifacts → code; identify the failure class before patching"). Invariant: "Diagnosis rests on what actually ran." Sources are debugging checklists (image2image Debugging Checklist, jsonblend Common Debugging Order, oracle job-lookup-first hard rule). Failure prevented: "wrong-layer fixes."
- **Why out:** This is debugging methodology — the mission's own exclusion example ("debugging technique unrelated to doc truthfulness"). No documentation, map, or instruction artifact's truthfulness is governed; the docs merely *carry* the technique in the specimen.
- **Suggested fix:** Remove. The only doc-adjacent residue (route recognized instance-inputs to the canonical lookup tool) is already owned by P-authority-ownership-07.

### D2. P-verification-evidence-08 — A status flag is not success evidence; verify at consumer fidelity
- **Evidence seen:** Statement and sole source (BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK §Fast triage/§8/§9) govern verifying batch/queue *run* success via terminal artifacts vs a `completed` flag. Motivating incident is a product pipeline failure (February 2026).
- **Why out:** Run-outcome verification technique; the object is product runs, not documentation. The abstract insight as applied to doc upkeep ("do not claim documentation is aligned merely because Markdown renders") is already carried verbatim inside P-verification-evidence-06 (gov-16) and P-change-propagation-08's completion gate.
- **Suggested fix:** Remove; note in P-verification-evidence-06 that it subsumes the "superficial signal ≠ alignment evidence" clause.

### D3. P-verification-evidence-10 — Pin reproductions to the production path; neutralize masking variables
- **Evidence seen:** Statement is a reproduction-hygiene procedure (clear fallback env vars, control env inheritance so "fallbacks cannot make a broken path look healthy"). Sources: ADC reproduction pitfall sections and the 2026-04-13 "Standalone Bridge Reproduction Rule."
- **Why out:** Experimental/debugging methodology. Its only link to docs is that bad reproductions produce wrong conclusions that might later be recorded — an argument that would sweep all of software correctness into scope.
- **Suggested fix:** Remove. If the assembler wants the evidence-integrity flavor, it is already covered by P-verification-evidence-09 (observed reality outranks authored belief) plus P-verification-evidence-11's disclosure core.

### D4. P-verification-evidence-16 — Judgment-based behavior changes gated by a persistent labeled eval set
- **Evidence seen:** Statement gates changes to "routing, object selection, blend weights, CLIPSeg math" on consulting a labeled eval set and recording before/after comparisons. Sole source: IMAGE2IMAGE_JSON_REGION_CLIP_EVAL.md.
- **Why out:** ML/heuristic product-QA change management — generic engineering process for product behavior; no documentation-alignment component. (The eval worksheet as a *curated living artifact* is a different, rescopable principle — see P-structured-maps-16.)
- **Suggested fix:** Remove. Residues: recorded before/after comparisons → P-provenance-records-05 (quantitative claims with caveats); sustainable curation → rescoped P-structured-maps-16.

### D5. P-verification-evidence-17 — Gate parameter tuning on declared minimum evidence quantity/diversity
- **Evidence seen:** Statement forbids tuning "weights, thresholds, penalties" below a declared evidence bar (≥20 diverse jobs). Sources are the same eval doc plus per-knob tuning warnings.
- **Why out:** Product parameter-tuning discipline; same class as D4.
- **Suggested fix:** Remove. The one documentation-shaped residue — "write the evidence bar down so 'not enough evidence yet' is a documented state, not a per-agent judgment call" — can be noted under P-provenance-records-08/14 territory (documented decision states) if the assembler wants it; it does not support a standalone principle in this framework.

### D6. P-agent-conduct-06 — One bounded, approved increment at a time
- **Evidence seen:** Statement is WIP-limiting/small-batch change management for phased code work ("work-in-flight never exceeds one reviewable unit"); sole source is the phase-gate skill's headless mode.
- **Why out:** Generic change-management/orchestration process; no documentation object. The doc-legibility benefit (attributable diffs) is already owned by P-change-propagation-07 (surgical upkeep), and the "realignment passes are their own scoped task" idea by P-change-propagation-10.
- **Suggested fix:** Remove; record the succession note (bounded-increment lesson from retired P-agent-conduct-22) under P-agent-conduct-22's lesson text rather than as a live principle.

### D7. P-agent-conduct-07 — Automation ships most-supervised; autonomy is opt-in per run
- **Evidence seen:** Statement governs autonomy defaults of an orchestration tool (manual commit prep, no auto repair loops, no model-as-reviewer). Sources: phase-gate skill + plan template.
- **Why out:** Agent-harness autonomy governance — runtime conduct that never touches documentation quality. No doc/map/instruction truthfulness invariant.
- **Suggested fix:** Remove.

### D8. P-agent-conduct-19 — Spend metered external budgets frugally; surface exhaustion
- **Evidence seen:** Statement is an API-quota spending policy (reuse cache, batch calls, stop-and-report on rate limits); sole source is the Figma MCP Call Budget section; group notes call it "the thinnest evidence base in this group."
- **Why out:** Pure resource-management runtime conduct. The only doc-adjacent residue — degradation is reported, never silent — is already owned by P-verification-evidence-06 (skips surfaced as residual risk).
- **Suggested fix:** Remove.

---

## RESCOPE findings (major)

### R1. P-verification-evidence-03 — Right-size verification
- **Evidence seen:** Statement mixes claim-verification proportionality (oracle Stop Rule — in scope, and central to the mission's when-NOT-to-add-process theme) with a code-shipping test floor ("at least one observed end-to-end pass through the actually changed path before shipping" — feature-integration skill).
- **Rescoped statement:** "Right-size the verification behind any claim entering documentation or a record: smallest sufficient path that fully supports the claim, escalation into deeper layers only for explicitly named reasons, and an explicit stop rule; a claim that something works may enter a record only after at least one observed pass through the actual path."
- **Fix:** Reframe the end-to-end floor as an evidence standard for recorded claims, not a code-shipping gate; keep the proportionality core.

### R2. P-verification-evidence-04 — Mandatory gates on high-stakes shared contracts
- **Evidence seen:** Statement mandates code-conformance checks (cost math, auth modes, provider routing, usage schemas) against a single authoritative implementation — code change control with no doc object; sole source is the integration skill's bridge/routing/usage guard checklist.
- **Rescoped statement:** "On named high-stakes shared surfaces, verification and completion gates are mandatory, not proportional — stakes invert the right-sizing default." Attach as the risk-modifier of rescoped P-verification-evidence-03 (its analog for doc upkeep: mandatory mirror-parity, map-promotion, and completion gates on named surfaces).
- **Fix:** Strip the product-contract content; keep only the stakes-invert-proportionality rule, or merge into P-03 as a clause.

### R3. P-verification-evidence-05 — Ship executable change-class-scoped verification; run it around the change
- **Evidence seen:** Statement is dominated by run-the-tests discipline (baseline before, focused checks after, go/no-go checklist) for code changes; in-scope fragments: verification commands are maintained *content of owner documents*, and every edit session including doc-only edits closes with a minimum mechanical check.
- **Rescoped statement:** "Owner documents carry named, copy-pasteable, change-class-scoped verification recipes as maintained content (a command map is documentation with its own freshness liability), and every edit session — including doc-only edits — closes with a minimum mechanical check."
- **Fix:** Recenter on docs-as-carrier-of-verification; drop the generic test-execution choreography.

### R4. P-verification-evidence-11 — Simulate minimally, purpose-restricted, disclosed
- **Evidence seen:** Statement leads with mocking methodology ("fake the least you can; prefer real data reshaped"); the in-scope core is the final clause — disclosure in the record so simulated artifacts can never enter the evidence pool as real.
- **Rescoped statement:** "Every simulated or mocked element in an evidence-producing run is disclosed in the run record at the point of record, so no simulated artifact can later be read as real system behavior."
- **Fix:** Keep disclosure as the principle; demote fidelity-budget methodology to mechanism notes.

### R5. P-verification-evidence-12 — Probe external capability at use time; declared, reported degradation
- **Evidence seen:** Merge of a toolchain no-op probe (generic runtime robustness, phase-gate) with the external-skills README that doubles as its own degraded-mode checklist (agent-instruction content). The group notes themselves call this "the group's most debatable merge."
- **Rescoped statement:** "Agent-facing instructions that reference an optional external capability must define behavior for both the present and absent cases (reference-without-dependency, with a local fallback checklist) and require that any degradation be reported, never silent."
- **Fix:** Keep only the instruction-content half; the probe-the-toolchain half is out of scope. Note overlap: P-authority-ownership-06 already carries the degraded-mode local-substitute clause — consider merging the residue there.

### R6. P-change-propagation-02 — Enumerate every crossed layer before editing; never patch one layer
- **Evidence seen:** Statement and failure list are code-integration completeness ("the runner executes but the schema rejects the field, the queue drops it, the detail view never renders it") — generic cross-layer wiring discipline. The in-scope fragments: documentation and maps are enumerated surfaces "on equal footing," and the affected-surface set is externalized as a checklist rather than recalled.
- **Rescoped statement:** "The set of surfaces a change crosses is externalized as a maintained checklist that lists documentation and maps as surfaces on equal footing with code layers; a change is not complete at the layer where the symptom appeared."
- **Fix:** Rescope to the externalized-enumeration-including-docs core; the code-wiring completeness content duplicates generic engineering and is otherwise carried by P-change-propagation-01/03.

### R7. P-structured-maps-15 — Durable artifacts machine-portable; relative paths
- **Evidence seen:** Object is product run artifacts ("run records, result JSON, summaries") — data-portability engineering. The doc-side rule (docs must not embed machine-local lying paths) already lives in P-verification-evidence-15's guard. The specimen itself shows the in-scope instance: the eval worksheet (a doc artifact) embedding ungoverned absolute run paths (flagged in P-verification-evidence-16 weak spots).
- **Rescoped statement:** "Durable records and provenance artifacts (decision records, eval worksheets, capture logs, maps) reference locations relative to a stable root, never host-specific absolute paths, so the record stays true after relocation; this-machine operator guides are deliberately exempt."
- **Fix:** Swap the object from product data artifacts to the framework's own record/artifact layer; preserve the deliberate operator-guide exemption.

### R8. P-structured-maps-16 — Living labeled datasets curated for sustainable accretion
- **Evidence seen:** Object is an ML eval/label set (cap labeling effort, diversity, novelty-driven refinement) — data curation for product QA. But the curation-economics insight is exactly what keeps in-scope living registries (pitfall registries P-interpretation-pitfalls-07, known-gaps backlogs, example corpora) alive.
- **Rescoped statement:** "Living curated registries in the documentation system (failure-mode registries, example corpora, gap lists) are curated for sustainable accretion: cheap entries, unknowns legitimized in the schema, refinement spent only where new failure modes appear, deliberate diversity — accretion over completeness."
- **Fix:** Rescope object from labeled ML datasets to maintained doc-system registries; cross-link P-interpretation-pitfalls-07.

### R9. P-interpretation-pitfalls-04 — Persist requested and effective values; inspect both
- **Evidence seen:** First clause mandates product telemetry design ("persist both the requested value and the effectively-applied value in run artifacts") — instrumentation engineering. In-scope clauses: docs must define what field absence means on artifacts from older schemas, and must document the requested-vs-effective distinction so diagnosis honors it.
- **Rescoped statement:** "Where configuration passes through translation layers, documentation must define the requested-vs-effective distinction and the absence semantics of artifacts produced under older schemas, so intent is never read as effect and absence is never read as value." (The persist-both-fields mechanism becomes an alternatives note, not a mandate.)
- **Fix:** Move the persistence mandate to mechanism notes; keep the documentation-of-interpretation core (which is P-03's era principle applied to layered config).

### R10. P-interpretation-pitfalls-15 — Mark debug/admin affordances non-production; forbid implicit fallback
- **Evidence seen:** The record itself admits the second half "protects a behavioral isolation invariant — cost/auth separation — not merely interpretability." Forbidding runtime fallback from a debug path to a production path is product behavior design (billed vs unbilled execution paths).
- **Rescoped statement:** "Label every escape hatch (replay overrides, cap bypasses, debug paths) as non-production at its point of documentation, so debug affordances are never read as, or extended into, primary behavior." Where the project also enforces behavioral isolation, the doc states that rule and its owner (an instance of P-interpretation-pitfalls-14 freeze content).
- **Fix:** Keep the labeling half; reclassify the no-implicit-fallback behavior rule as out-of-scope product design, referenced only as the documented invariant being protected.

### R11. P-provenance-records-24 — Audit/provenance metadata additive and computation-neutral
- **Evidence seen:** Sole source is UNIVERSAL_PRICING.md's runtime pricing fields ("must not change pricing math") — product instrumentation hygiene. The group notes themselves say it "may fit better in a verification/observability group." But the framework's own mechanisms (freshness stamps, `generated_at`, provenance blocks embedded in machine maps) need exactly this constraint.
- **Rescoped statement:** "Provenance/audit metadata added to maintained artifacts (stamps, source blocks, evidence ids) is strictly additive and must never change how the artifact is computed or consumed — so instrumenting the doc system for traceability is always safe."
- **Fix:** Swap the object from product computation to the doc-system's own artifacts; the pricing instance becomes an illustration only.

---

## KEEP-BORDERLINE findings (minor) — the argument must travel with the principle

### B1. Scope preservation during upkeep operations — P-agent-conduct-01, P-agent-conduct-02, P-agent-conduct-03
- **Argument (per the mission's sanctioned example):** ac-01 (preserve others' work in a shared worktree) and ac-02 (write scope bound to declared task mode — including the gov-17 doc-task/code-task scope wall) bound the blast radius of upkeep and consultation tasks so documentation passes cannot trample code or concurrent work, and vice versa. ac-03 (nothing enters history without targeted approval) additionally protects version history as the provenance substrate the framework's evidence anchors depend on (P-provenance-records-04's hash anchors presume no rewrites), and its commit-scoped-to-reviewed-set clause is scope preservation at the commit boundary.
- **Fix:** Keep, but state the doc-upkeep-facing rationale in each statement; without it these read as generic agent-harness conduct.

### B2. Audit machinery for delegated upkeep — P-agent-conduct-04, P-agent-conduct-05, P-agent-conduct-09, P-agent-conduct-10, P-agent-conduct-11, P-verification-evidence-13
- **Argument:** The mission makes audit a first-class leg of the rule metabolism. Maker/checker separation (ac-04), approval-to-reviewed-state binding (ac-05), durable recorded rejection verdicts with narrowly scoped repair (ac-09), a durable state ledger reconstructed from repo evidence before interrupting humans (ac-10), contract-complete handoffs with mandatory negative/epistemic assertions (ac-11), and independent re-verification of delegated-work reports (ve-13) are, respectively: the audit role split, audit freshness, audit provenance, records-over-memory, truthful transmission, and the audit act itself — as applied to upkeep work performed by agents. ac-11's templates are themselves maintained agent-facing instruction artifacts; ac-10 is the mechanized successor of the retired session log (metabolism evidence).
- **Caveat:** For ac-04 and ac-05 the argument is thin — as written they are code-phase change control; DROP is defensible if the framework does not model approval workflows. If kept, they should be consolidated toward a single "upkeep work is audited: independent checker, state-bound approvals, recorded verdicts" principle rather than five orchestration rules.
- **Fix:** Keep with the audit-leg argument recorded; consider consolidation at synthesis.

### B3. Canonical-artifact trust pipeline — P-agent-conduct-15, P-agent-conduct-16, P-agent-conduct-17
- **Argument:** All three protect the truthfulness/integrity of a canonical maintained map/spec (docs/figma) across a trust boundary: charters with negative scope on bridging artifacts and "a map entry is not permission" (ac-15) govern how map artifacts may be read; projections-out/patches-in (ac-16) exists to prevent an external copy becoming a shadow source of truth (an authority-ownership invariant); baseline immutability with attestation (ac-17) preserves the ground-truth reference that keeps the canonical spec diffable and verifiable. The mechanisms (payload builders, duplicate-then-explore) are engineering; the invariants are doc-authority invariants. (ac-14 and ac-18 were judged cleanly in scope — they directly enumerate and gate the protected semantic core of a canonical documentation artifact.)
- **Fix:** Keep; foreground the authority/map-integrity invariant in each statement; flag the tool-capability half of ac-15 as generic conduct.

### B4. Safety envelopes on framework-mandated operations — P-agent-conduct-13, P-agent-conduct-20, P-agent-conduct-21
- **Argument:** The framework itself mandates live verification (P-freshness-01/02, P-verification-01) and maintenance passes over records/archives (P-change-propagation-10, P-provenance-records-20). ac-13 (verification carries consent/sensitivity/cleanup envelope) and ac-20 (maintenance on historical records defaults to dry-run + backup + declared ownership) are the safety envelopes on exactly those mandated operations — the same shape as the sanctioned scope-preservation example. ac-21 survives on a different ground: it is a documentation pattern (blunt posture statement + prohibition + named unlock prerequisites recorded in the owning doc, cross-linked to the recorded plan), kin to P-provenance-records-10/12.
- **Fix:** Keep, with the coupling stated: these exist because the framework's verification/maintenance mandates would otherwise induce harm. ac-21 could alternatively be folded into the P-provenance-records-10/12 family as "pre-gated change prohibitions with unlock conditions."

### B5. Instruction-surface governance and protocol metabolism — P-agent-conduct-08, P-agent-conduct-22
- **Argument:** ac-08's own record frames it as "routing metadata is part of the documentation system" — invocation policy is versioned agent-facing instruction content, and gating heavyweight protocols behind explicit invocation is process-proportionality (when-NOT-to-fire-process), with the specimen's launcher asymmetry a documented drift instance. ac-22 is preserved as a retired-rule record; its mission value is the metabolism arc (an entry protocol that died when the codebase became the durable state), not the stateless-executor loop itself — the record already says exactly this via its do-not-generalize flag.
- **Fix:** Keep; for ac-22 ensure the portable statement stays the retirement lesson, never the loop.

### B6. Tool/architecture-flavored borderlines outside agent-conduct — P-authority-ownership-07, P-authority-ownership-09, P-structured-maps-03, P-structured-maps-12, P-routing-doc-structure-11, P-routing-doc-structure-14, P-routing-doc-structure-15
- **Argument, per pid:**
  - **auth-07:** the operative content is documentation routing recurring procedures to one executable home *so prose procedures cannot drift from schema/tooling*; the invest-in-a-tool half is mechanism, not principle.
  - **auth-09:** the object is a maintained project map (figma-code-map.json); the principle governs where its canonical copy lives vs a vendor-held mirror and the readback reconciliation — authority-ownership of a map; the vendor-entitlement content is only the trigger.
  - **sm-03:** identifier stability per se is code/API design; the in-scope face is that maps/records stay truthfully joinable to code and history, and that docs explicitly defend load-bearing legacy conventions against well-meaning normalization.
  - **sm-12:** anti-corruption-layer architecture is engineering; the in-scope face is a rule about what maps/contracts may anchor to (stable seams, volatile internals named as forbidden anchors) — which directly determines the map's freshness cost and truth half-life.
  - **rds-11:** governs code-pathway growth, but its stated invariant is documentation-economic ("the census stays small enough that maintained maps and checklists can enumerate them all"; every exception "carries a paper trail") — structure-timing / when-NOT-to-add content.
  - **rds-14:** the sidecar coupling rule is architecture; the in-scope face is the documentation pattern — the dependency surface documented as an explicit allowlist including deliberately unused near-miss interfaces (declared negative space).
  - **rds-15:** the do-not-fork behavior rule is architecture; the in-scope face is the record's own principle sentence — "a baseline document defends its own accuracy by routing future changes to the seams it describes."
- **Fix:** Keep all seven with the doc-facing invariant foregrounded; do not let the engineering halves port as framework mandates.

### B7. Record-content borderlines — P-provenance-records-13, P-provenance-records-25, P-interpretation-pitfalls-11, P-interpretation-pitfalls-12
- **Argument, per pid:**
  - **prov-13:** the documented-removal-footprint half is squarely in scope (an experiment's exit is a documented property — metabolism); the architectural-severability mandate ("isolated adapters, no broadening shared infrastructure") is engineering advice and should be demoted to mechanism.
  - **prov-25:** capture-run provenance logs are records the specimen's reading orders treat as first-class reading material; requiring structured provenance *including negative information* is record truthfulness. The capture-tooling specifics are mechanism.
  - **ip-11:** decoded probes/healthy-vs-regression contrasts are operational-diagnosis content, but the in-scope face is the freshness bridge — "the gap between 'docs say it works' and 'working now' is closable by probe" (kin to P-freshness-03's disclaim-and-prescribe) and documenting expected noise prevents misreading of reality against docs.
  - **ip-12:** the verbatim-recipe reuse mandate is operational technique; the in-scope core is recorded negative knowledge — proven recipe written down verbatim, failed alternatives kept on record, discredited path deprecated *in writing* (kin to P-provenance-records-10). Already do-not-generalize on mechanism.
- **Fix:** Keep with the record/doc-facing halves foregrounded; demote the operational halves.

---

## Full verdict roster

### authority-ownership
| pid | verdict |
|---|---|
| P-authority-ownership-01 | KEEP |
| P-authority-ownership-02 | KEEP |
| P-authority-ownership-03 | KEEP |
| P-authority-ownership-04 | KEEP |
| P-authority-ownership-05 | KEEP |
| P-authority-ownership-06 | KEEP |
| P-authority-ownership-07 | KEEP-BORDERLINE (B6) |
| P-authority-ownership-08 | KEEP |
| P-authority-ownership-09 | KEEP-BORDERLINE (B6) |

### verification-evidence
| pid | verdict |
|---|---|
| P-verification-evidence-01 | KEEP |
| P-verification-evidence-02 | KEEP |
| P-verification-evidence-03 | RESCOPE (R1) |
| P-verification-evidence-04 | RESCOPE (R2) |
| P-verification-evidence-05 | RESCOPE (R3) |
| P-verification-evidence-06 | KEEP |
| P-verification-evidence-07 | DROP (D1) |
| P-verification-evidence-08 | DROP (D2) |
| P-verification-evidence-09 | KEEP |
| P-verification-evidence-10 | DROP (D3) |
| P-verification-evidence-11 | RESCOPE (R4) |
| P-verification-evidence-12 | RESCOPE (R5) |
| P-verification-evidence-13 | KEEP-BORDERLINE (B2) |
| P-verification-evidence-14 | KEEP |
| P-verification-evidence-15 | KEEP |
| P-verification-evidence-16 | DROP (D4) |
| P-verification-evidence-17 | DROP (D5) |

### change-propagation
| pid | verdict |
|---|---|
| P-change-propagation-01 | KEEP |
| P-change-propagation-02 | RESCOPE (R6) |
| P-change-propagation-03 | KEEP |
| P-change-propagation-04 | KEEP |
| P-change-propagation-05 | KEEP |
| P-change-propagation-06 | KEEP (dataflow-14's code/test-tier ordering is a refinement carried inside an in-scope doc-propagation principle; acceptable) |
| P-change-propagation-07 | KEEP |
| P-change-propagation-08 | KEEP |
| P-change-propagation-09 | KEEP |
| P-change-propagation-10 | KEEP |

### structured-maps
| pid | verdict |
|---|---|
| P-structured-maps-01 | KEEP |
| P-structured-maps-02 | KEEP |
| P-structured-maps-03 | KEEP-BORDERLINE (B6) |
| P-structured-maps-04 | KEEP |
| P-structured-maps-05 | KEEP |
| P-structured-maps-06 | KEEP |
| P-structured-maps-07 | KEEP |
| P-structured-maps-08 | KEEP |
| P-structured-maps-09 | KEEP |
| P-structured-maps-10 | KEEP |
| P-structured-maps-11 | KEEP |
| P-structured-maps-12 | KEEP-BORDERLINE (B6) |
| P-structured-maps-13 | KEEP |
| P-structured-maps-14 | KEEP (the state contract is itself a maintained inventory/contract document) |
| P-structured-maps-15 | RESCOPE (R7) |
| P-structured-maps-16 | RESCOPE (R8) |

### freshness-live-truth
| pid | verdict |
|---|---|
| P-freshness-live-truth-01 … 08 | KEEP (all eight; the group is squarely in mission) |

### provenance-records
| pid | verdict |
|---|---|
| P-provenance-records-01 … 12 | KEEP |
| P-provenance-records-13 | KEEP-BORDERLINE (B7) |
| P-provenance-records-14 … 23 | KEEP (incl. both retired lessons P-21/P-22 and P-23 — rule metabolism is first-class in the mission) |
| P-provenance-records-24 | RESCOPE (R11) |
| P-provenance-records-25 | KEEP-BORDERLINE (B7) |

### agent-conduct
| pid | verdict |
|---|---|
| P-agent-conduct-01 | KEEP-BORDERLINE (B1) |
| P-agent-conduct-02 | KEEP-BORDERLINE (B1) |
| P-agent-conduct-03 | KEEP-BORDERLINE (B1) |
| P-agent-conduct-04 | KEEP-BORDERLINE (B2, thin — DROP defensible) |
| P-agent-conduct-05 | KEEP-BORDERLINE (B2, thin — DROP defensible) |
| P-agent-conduct-06 | DROP (D6) |
| P-agent-conduct-07 | DROP (D7) |
| P-agent-conduct-08 | KEEP-BORDERLINE (B5) |
| P-agent-conduct-09 | KEEP-BORDERLINE (B2) |
| P-agent-conduct-10 | KEEP-BORDERLINE (B2) |
| P-agent-conduct-11 | KEEP-BORDERLINE (B2) |
| P-agent-conduct-12 | KEEP (doc-system meta-rule: documentation never masquerades as enforcement) |
| P-agent-conduct-13 | KEEP-BORDERLINE (B4) |
| P-agent-conduct-14 | KEEP (protected semantic core of a canonical doc artifact) |
| P-agent-conduct-15 | KEEP-BORDERLINE (B3) |
| P-agent-conduct-16 | KEEP-BORDERLINE (B3) |
| P-agent-conduct-17 | KEEP-BORDERLINE (B3) |
| P-agent-conduct-18 | KEEP (gate on external edits entering a canonical doc artifact) |
| P-agent-conduct-19 | DROP (D8) |
| P-agent-conduct-20 | KEEP-BORDERLINE (B4) |
| P-agent-conduct-21 | KEEP-BORDERLINE (B4) |
| P-agent-conduct-22 | KEEP-BORDERLINE (B5 — keep only as retirement lesson) |
| P-agent-conduct-23 | KEEP (doc-corpus hygiene: scratch never mistaken for maintained docs) |

### routing-doc-structure
| pid | verdict |
|---|---|
| P-routing-doc-structure-01 … 10 | KEEP |
| P-routing-doc-structure-11 | KEEP-BORDERLINE (B6) |
| P-routing-doc-structure-12 | KEEP |
| P-routing-doc-structure-13 | KEEP |
| P-routing-doc-structure-14 | KEEP-BORDERLINE (B6) |
| P-routing-doc-structure-15 | KEEP-BORDERLINE (B6) |
| P-routing-doc-structure-16/17 | merge stubs — n/a |

### interpretation-pitfalls
| pid | verdict |
|---|---|
| P-interpretation-pitfalls-01 … 03 | KEEP |
| P-interpretation-pitfalls-04 | RESCOPE (R9) |
| P-interpretation-pitfalls-05 … 10 | KEEP |
| P-interpretation-pitfalls-11 | KEEP-BORDERLINE (B7) |
| P-interpretation-pitfalls-12 | KEEP-BORDERLINE (B7) |
| P-interpretation-pitfalls-13 | KEEP (documentation structure for fragile-zone knowledge — where invariants must be written) |
| P-interpretation-pitfalls-14 | KEEP (same: "an invariant only survives if written down where the modifier will look") |
| P-interpretation-pitfalls-15 | RESCOPE (R10) |

---

## Auditor notes

1. **The verification-evidence group needs restructuring, not deletion.** Its in-scope spine (verify-before-document, epistemic status, honest close-out, observed-over-authored, zero-context doc review, executable doc-truth guards) is strong. But five principles are debugging/QA technique and five more need rescoping toward claims-and-records. After adjudication the group would shrink to ~7 clean + ~5 rescoped principles.
2. **agent-conduct's high borderline density is structural, not a consolidation error:** the specimen's conduct rules were extracted from agent-instruction files, so they arrive costumed as doc content. The adjudicator should require every kept borderline to carry its argument in the record (invariant sentence rewritten doc-facing), else they will read as generic harness policy in the portable framework and invite scope creep.
3. **interpretation-pitfalls needed the least surgery** despite the pre-audit expectation: its principles are documentation-of-misreading-hazards, which is core mission (docs staying truthfully interpretable as reality moves).
4. **No inference promoted to fact:** all judgments above cite record content (statements, invariants, sources, group notes) as seen; where a record itself admits an out-of-scope invariant (ip-15's "behavioral isolation invariant," prov-24's "may fit better in an observability group," ve-12's "most debatable merge"), that admission is used as evidence.
5. **Duplication watch for the adjudicator:** several DROP/RESCOPE residues are already owned elsewhere (D1→auth-07; D2→ve-06/cp-08; R5→auth-06; R7's doc-side→ve-15). Applying fixes should not re-create the residue as a new principle where an owner exists.
