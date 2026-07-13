# Phase 4 Blind Review — Rationale And Activation Completeness

**Reviewer:** blind-rationale (external, isolated)
**Date:** 2026-07-12
**Scope:** the five files of `/home/kentskooking/projects/upkeep-philosophy/portable/` only — START.md, PRINCIPLES.md, STRUCTURES.md, METABOLISM.md, ADOPTION.md. Nothing else was read.
**Lens:** for every rule — (a) stated, analytic rationale (failure prevented / invariant protected); (b) stated existence condition and duty trigger for every non-constitutional rule, consistent with the taxonomy in STRUCTURES.md § How Structures Earn Their Existence; (c) each constitutional claim justifies unconditionality without smuggling an existence condition; (d) no unconditional imperatives outside the kernel that should be conditional.

## Overall verdict

This corpus is unusually disciplined about the exact properties under review: nearly every rule states the failure it prevents, and most state a trigger. The kernel's twelve principles each carry an explicit "Why unconditional" — a discipline most rulebooks never attempt. But the taxonomy is enforced unevenly against the corpus's own completeness standard (METABOLISM.md B4 and the taxonomy's own "duty triggers are stated per rule" promise): every risk/scale-conditional rule in STRUCTURES.md is missing its duty trigger; several agent-conduct rules sit outside the kernel behind a vacuous existence condition ("wherever this corpus is adopted"); the corpus answers "can a kernel principle be retired?" contradictorily in two files; the risk/scale category's own definition ("never schedule structure by themselves") is contradicted by the catalog's practice; and ADOPTION.md's watch-for table paraphrases adoption signals nonequivalently to the STRUCTURES.md definitions it claims merely to index — including one row that flatly contradicts the owning section. No finding rises to blocker: every contradiction is resolvable by a diligent reader through the corpus's own authority rules, but several would materially mislead a team that trusts the nearest statement.

---

## Major findings

### M1. Kernel retirement is answered contradictorily across files
**Where:** PRINCIPLES.md § Charter, update triggers (line 9) vs METABOLISM.md § Charter Non-overlap (line 10), § Rule Audit A1 (line 70), § Self-Application (line 194).
**Problem:** PRINCIPLES.md's own update triggers say a falsified or cost-losing kernel principle should be retired "via METABOLISM.md § Rule Death." METABOLISM.md says the opposite twice: "PRINCIPLES.md § The Constitutional Kernel is exempt from the retirement paths below" (charter) and "Nothing here is exempt except PRINCIPLES.md § The Constitutional Kernel, whose rules govern agent conduct rather than artifacts and so carry no retirement signal" (Self-Application). A1 meanwhile claims "Every rule and mechanism — including this file's — sits on the same ledger," which the exemption contradicts. A team holding a kernel principle that demonstrably costs more than it prevents receives two incompatible instructions. The exemption's rationale is also a non sequitur: "governs agent conduct rather than artifacts" does not entail "cannot be falsified or cost-audited" — PRINCIPLES.md's update triggers concede exactly that.
**Fix:** Pick one position. Cleanest: kernel principles have no *existence-condition-based* dormancy but remain subject to falsification-driven retirement through a named path (Rule Death with an elevated evidence bar). State that in both files identically, and reword A1/Self-Application to match.

### M2. Every risk/scale-conditional rule in STRUCTURES.md is missing its duty trigger
**Where:** STRUCTURES.md — § Owner Documents "Volatility partitioning" (line 49) and "Maintained default" (line 50); § Maps And Inventories "Portable locations" (line 119), "Risk topology" (line 137), "Freeze lists" (line 138); § Freshness Machinery "A date alone is not proof" (line 159).
**Problem:** The taxonomy (§ How Structures Earn Their Existence, line 26) promises "duty triggers are stated per rule," and METABOLISM.md B4 makes a rule incomplete without "its existence condition and duty trigger." All six rules that carry the "Existence condition: risk/scale" override state only the existence condition; none states the event that fires the duty once in force. For "Volatility partitioning" and "A date alone is not proof" the omission is consequential: once the condition holds, nothing says when you actually perform the split or attach the verification machinery (on next edit? in a dedicated pass? at audit?). These rules fail the corpus's own B4 completeness test and could not be installed under the corpus's own metabolism.
**Fix:** Add an explicit duty trigger to each, e.g. Volatility partitioning: "Duty trigger: the next substantive edit to the affected document after the condition is observed, or the next realignment pass"; Portable locations: "Duty trigger: writing or reviewing any location reference"; Risk topology / Freeze lists: "Duty trigger: the demonstrating incident closes"; A date alone is not proof: "Duty trigger: creating or refreshing the high-volatility artifact."

### M3. Agent-conduct rules outside the kernel hide behind a vacuous existence condition
**Where:** METABOLISM.md B1 (line 21), B2 (line 27), B3 (line 33), A1 (line 72), A4 (line 90), N2 (line 165), N4 (line 177), N6 (line 189) — all "In force: wherever this corpus is adopted"; against STRUCTURES.md § How Structures Earn Their Existence litmus test (line 26): "If a rule is about the agent, it is constitutional."
**Problem:** "Wherever this corpus is adopted" is true of every rule in the corpus by definition; as an existence condition it distinguishes nothing and is therefore not a condition — it is an unconditional mandate wearing conditional syntax (lens (d)). Worse, these rules' objects are the agent's own legislative and evidentiary conduct (the impulse to add a rule, the weighing of evidence, the audit posture), so by the corpus's own litmus test they are constitutional — yet the taxonomy says constitutional rules "live in PRINCIPLES.md § The Constitutional Kernel, not here," and METABOLISM.md's rules are explicitly subject to the retirement paths the kernel is exempt from. The taxonomy cannot classify its own enforcement machinery.
**Fix:** Either (i) give these rules real existence conditions ("a rule, marker, or mechanism is being considered / exists"), or (ii) acknowledge a named class — constitutional-grade lifecycle rules that bind on adoption of the corpus itself — and reconcile the litmus test and the kernel-only claim with it. Do not leave "wherever this corpus is adopted" as the stated condition.

### M4. The risk/scale category's definition is contradicted by the catalog's practice
**Where:** STRUCTURES.md § How Structures Earn Their Existence (line 24): "Risk and scale modify how hard a gate is; they never schedule structure by themselves" — vs "Volatility partitioning" (line 49), "Maintained default" (line 50), "Portable locations" (line 119), "Risk topology" (line 137), "Freeze lists" (line 138).
**Problem:** At least five catalog rules use a risk/scale existence condition to schedule structure: volatility partitioning creates a layered document architecture, risk topology and freeze lists create maintained list artifacts, all activated by scale or risk conditions alone ("the corpus is mature enough that the two change rates measurably differ" has no incident, no drift signal — pure scale). This directly contradicts the category definition. An adopter trying to classify a proposed rule cannot tell whether risk/scale may or may not gate a structure's existence.
**Fix:** Either soften the taxonomy sentence ("risk/scale conditions gate structure only when stated as an observable condition of this project, and modify gate hardness elsewhere"), or reclassify those five rules as artifact-conditional with observable adoption signals (e.g., freeze lists: "a paid-for regression has occurred" is already an incident — lead with that).

### M5. "Declared high-stakes surfaces" have no declaration mechanism anywhere in the corpus
**Where:** PRINCIPLES.md kernel principle 5 (line 46): "On declared high-stakes surfaces the default inverts"; § The Conduct Envelope, "Separate the approver from the implementer" (line 109): "In force when work is delegated or high-stakes"; STRUCTURES.md taxonomy (line 24): "in force only under declared stakes, volatility, or topology conditions."
**Problem:** Three load-bearing activations hinge on stakes being "declared," but no rule in any file creates the duty to declare a surface high-stakes, names where the declaration lives, or gives its trigger. The nearest home — STRUCTURES.md "Risk topology" — is itself gated on "demonstrated coupled-regression risk," is never cross-referenced from principle 5, and covers fragility, not stakes. Until someone declares, the risk/scale rule class and principle 5's inversion are unobservably dormant: an adopting team cannot know whether the hard-gate regime applies to them, and the activation is exactly the "vague/unobservable" failure this taxonomy exists to prevent.
**Fix:** Add a declaration duty with a home — e.g., in § Owner Documents' attached constitution: "High-stakes surfaces are declared in the owning document; duty trigger: a surface is designated high-stakes, or an incident demonstrates stakes" — and cross-reference it from kernel principle 5 and the envelope.

### M6. Rules dormant through inherited section existence conditions that don't fit their object
**Where:** STRUCTURES.md § Mirrors And Derived Copies, "Governance artifacts enter version control before being relied on" (line 201); § Owner Documents, "Optional externals defined in both states" (line 56); against the taxonomy rule (line 26) "each section's adoption signal is the existence condition for every rule in that section."
**Problem:** By the taxonomy's inheritance rule, "Governance artifacts enter version control" is dormant until "content must actually be consumed from a second location" (the Mirrors adoption signal). But untracked governance artifacts are a hazard with or without any mirror — a project with zero mirrors that relies on an ignored policy file is exactly the failure the rule names, and per the taxonomy the rule is not in force there. Same shape for "Optional externals": an instruction referencing an optional tool can exist while the project still has one document, i.e., before the Owner Documents adoption signal fires. The rules' stated objects outrun their inherited existence conditions.
**Fix:** Give each rule its own existence condition override (the mechanism the risk/scale rules already use): Governance artifacts — "Existence condition: a governance or policy artifact exists outside version control"; Optional externals — "Existence condition: any instruction references an optional external capability." Or move the governance-artifact rule to a section whose signal fits.

### M7. ADOPTION.md's watch-for table states nonequivalent — in one case contradictory — versions of the adoption signals it claims only to index
**Where:** ADOPTION.md § Watch-for table (lines 46–56) vs the owning adoption signals in STRUCTURES.md (lines 38, 67, 108, 148, 170/174, 212, 232); ADOPTION.md charter (line 13): "the table here is an index into them, never a second definition."
**Problem:** Several rows are materially different definitions, not indexes:
- **The Propagation Loop** (line 56): table says the signal is "the first change that crossed more than one artifact and missed one" — i.e., wait for the first propagation failure. STRUCTURES.md (line 232) says the loop is in force from "the first maintained artifact." A team following the table defers the framework's central mechanism until it has already paid a drift incident. This is the sharpest row and flatly contradicts the owner.
- **Provenance And Decision Records** (line 53): the table omits the carve-out that "Temporal segregation" is "in force from the first document" (STRUCTURES.md line 174). A team trusting the row defers temporal segregation until the first rationale-loss pain, letting history mix into current documents from day one — the exact failure that clause prevents.
- **Executable Guards** (line 55): table requires "a declared contract is violated"; STRUCTURES.md (line 212) fires on machine-checkable claims merely being asserted, or two counts disagreeing — no violation needed.
- **Freshness Machinery** (line 52): table drops STRUCTURES.md's first disjunct ("facts that change on a schedule the document does not control") and reshapes the second.
- **Owner Documents** (line 48): table broadens "a second document exists or is proposed" to "two artifacts speak to the same topic," which fires on code-plus-document — a state the owner's signal does not cover.
- **Document Content Standards** (line 49) and **Maps And Inventories** (line 51) similarly paraphrase away disjuncts.
By the corpus's own "duplication boundary" rule (STRUCTURES.md line 94), an unlabeled restatement of an owner's substance is "a competing truth from the day it is written." This table is one.
**Fix:** Make each row either quote the owning signal verbatim or carry only a route ("see § X, adoption signal"). At minimum, correct the Propagation Loop row and add the temporal-segregation carve-out to the Provenance row.

### M8. Kernel principle 2's pairing duty smuggles an existence condition: an enforcement substrate
**Where:** PRINCIPLES.md § The Constitutional Kernel, principle 2 (lines 25–28); echoed in principle 9 (line 77): "pair it with the harness's mechanical write controls."
**Problem:** The epistemic half ("never mistake a written rule for a control") is genuinely unconditional and its "Why unconditional" covers it. But the affirmative duty — "when you author a safety-relevant textual boundary, pair it with the mechanical control that actually constrains behavior" — presupposes that a mechanical control layer (permissions, validation code, a harness) exists and is within the author's reach. In a project or environment with no enforcement substrate, the duty is undischargeable as written, and the rule does not say what satisfies it then (presumably: disclose that nothing enforces the boundary — which is what the invariant actually requires). The "Why unconditional" paragraph justifies only the epistemic half; the pairing mandate rides in unjustified. Principle 9's closing sentence assumes "the harness's mechanical write controls" with the same unstated prerequisite.
**Fix:** Split the duty's fallback into the rule: "pair it with the mechanical control where one is available; where none exists, state in the document that the boundary is unenforced" — mirroring STRUCTURES.md's own "where possible" phrasing in Declared exclusions (line 46).

### M9. Three envelope rules break the envelope's own promise to state a duty trigger
**Where:** PRINCIPLES.md § The Conduct Envelope intro (line 102): "Each states its existence condition — when it is in force at all — and its duty trigger — the event that fires it"; vs "Separate the approver from the implementer" (line 109), "Ledgers over memory" (line 112), "Own entitlement-gated integration state locally" (line 131).
**Problem:** All three state only an in-force condition; none states the firing event. For approver/implementer separation the omission matters: is the separation arranged at delegation time, at certification time, or continuously? For "Ledgers over memory": does the ledger duty fire per exchange, per gate decision, per session boundary? For entitlement-gated state: does the duty fire on discovering the entitlement gap, or on first depending on the capability? Each is a different operational regime, and the intro promises the reader will not have to guess.
**Fix:** Add triggers: separation — "Duty trigger: work is submitted for certification"; ledgers — "Duty trigger: any gate decision, and each session or exchange boundary"; entitlement state — "Duty trigger: the entitlement gap is discovered, and any later adoption of the external mechanism."

### M10. "Hotspot lists" has neither a stated rationale nor a duty trigger
**Where:** STRUCTURES.md § Maps And Inventories, "Hotspot lists" (line 128).
**Problem:** The rule mandates that update procedures name empirically change-concentrated locations with pairing constraints and phase bounds — but unlike every neighboring rule it states no failure prevented and no duty trigger. Under the lens it is an unjustified mandate with missing activation, and under METABOLISM.md B4 it is incomplete ("no invariant (nothing to test), no trigger (they fire never or always)"). The only guidance given is provenance ("derive yours from observed change concentration"), not justification.
**Fix:** Add both, e.g.: "Failure prevented: update passes that touch the easy surfaces and miss the locations where regressions actually cluster, so the same hotspot is rediscovered per incident. Duty trigger: an update procedure is written or revised; a change concentration is observed that the list does not name; a named phase bound's transition completes (remove it)."

---

## Minor findings

### m1. Kernel principles embed event-triggered components the four-kind taxonomy cannot classify
**Where:** STRUCTURES.md line 19 ("Every rule in this corpus is one of four kinds") vs PRINCIPLES.md principle 2 (pairing duty, line 25), principle 5 (high-stakes inversion, line 46), principle 7 (extend-don't-create, "this principle's one event-triggered component," line 63), principle 10 (certification duty, line 84).
**Problem:** The taxonomy presents the four kinds as exhaustive and exclusive, but four kernel principles contain per-event or risk-conditional duty components, which the kernel text itself names ("built-in triggered exception," "event-triggered component"). The composition is sensible; the taxonomy just never licenses it, so a careful reader auditing classification finds rules that are two kinds at once.
**Fix:** One sentence in the taxonomy: "A constitutional rule may contain event-fired duty components; the rule is never dormant, but a component's duty fires per event."

### m2. The section-signal inheritance claim is contradicted by its own overrides
**Where:** STRUCTURES.md line 26: "each section's adoption signal is the existence condition for every rule in that section" — vs the six risk/scale overrides (M2 list) and "Temporal segregation — in force from the first document" (line 174).
**Problem:** The sentence admits no exceptions, yet seven rules state their own existence conditions. The overrides are the right design; the blanket sentence is false as written.
**Fix:** "…is the existence condition for every rule in that section unless the rule states its own."

### m3. Impulse/temptation/urge duty triggers are agent-internal, not observable events
**Where:** METABOLISM.md B1 ("Fires: on any impulse to add a rule," line 21), N1 ("on any impulse to create," line 159); PRINCIPLES.md "Pre-gate trust-boundary expansion" ("a proposal — or temptation," line 139); ADOPTION.md § What not to create yet ("when you feel the urge to build it," line 31).
**Problem:** B1 itself insists drift signals be "all observable events," but these triggers fire on internal states no second party can observe or audit. For self-applied conduct rules this is arguably workable (the agent observes its own impulse), but it is a weaker observability class than the taxonomy elsewhere demands, and it makes compliance untestable in delegated settings.
**Fix:** Anchor each to the first observable act: "a rule, file, or mechanism is drafted or proposed" rather than the impulse preceding it, keeping the impulse language as advisory.

### m4. START triage row routes "unowned" documents to a section that doesn't handle ownership
**Where:** START.md § What Applies To You Today (line 58): "A document is stale, falsified, or unowned → STRUCTURES.md § Freshness Machinery."
**Problem:** Freshness Machinery covers volatile facts and staleness detection; it says nothing about unowned documents. The owning guidance for unowned documents is STRUCTURES.md § The Propagation Loop ("Every document sits on a named trigger," line 245) and § Owner Documents. The route resolves but to the wrong owner for a third of the row's condition.
**Fix:** Split the row: stale/falsified → Freshness Machinery; unowned → The Propagation Loop ("Every document sits on a named trigger").

### m5. "Instrumentation is additive" exists in two homes with two different existence conditions
**Where:** STRUCTURES.md § Executable Guards (line 221) and METABOLISM.md A7 (lines 112–116).
**Problem:** The same rule is stated fully in both places, with neither marked as pointer or acknowledged summary of the other — the corpus's own "One owner per topic" pattern violated in-house. Materially for this lens: the two copies carry different existence conditions (Guards' section signal vs A7's "maintained artifacts carry, or are gaining, audit metadata"), so the rule's activation depends on which copy you read.
**Fix:** Keep A7 as owner (its existence condition fits the object); reduce the Guards bullet to a route: "Instrumentation is additive — METABOLISM.md A7."

### m6. Trigger–duty mismatches: the stated trigger fires the wrong party or the wrong moment
**Where:** STRUCTURES.md — "Task-routed reading order" (line 95): authoring duty ("the entry layer prescribes…") with a reader-side trigger ("an agent enters a domain"); "Extension procedures travel with the mechanism" (line 247): embed-the-checklist duty triggered by "a new adopter joins," which is after the checklist was needed; "Volatile defaults as governed snapshots" (line 160): the designate-owner-copy-and-backstop duty is fired only by "a default or limit changes," not by creating the snapshot; "Status lifecycle, audited promotion" (line 126): only the promotion half has a trigger — the classify-proven-vs-candidate duty has none. METABOLISM.md B7 (line 62): fires on events ("a behavior is deliberately reversed… a dependency is pinned") that fall outside its own existence condition ("a mechanism, experiment, or contested decision is being installed").
**Problem:** In each case the duty as written cannot be discharged at the stated trigger, or the trigger arrives after the failure window. These are exactly the "trigger is wrong" defects METABOLISM.md A4 tells adopters to audit for.
**Fix:** Task-routed reading order — trigger: "creating or revising the entry layer." Extension procedures — trigger: "documenting a partially rolled-out mechanism that expects adopters." Volatile defaults — add "restating a volatile default (create the designation and backstop)" as first trigger. Status lifecycle — add "an entry is created (classify it)." B7 — widen the existence condition to "a reversible or provisional change is being made."

### m7. Propagation step 2's totality invariant has no trigger that can ever fire for the classes it exists to catch
**Where:** STRUCTURES.md § The Propagation Loop, step 2 (line 239).
**Problem:** The duty trigger is "a change matching an enumerated class lands," but the rule's stated point is totality — "a change class no artifact owns absorbs nowhere, and the corpus drifts there first." A change of an unenumerated class matches nothing and therefore never fires the trigger that would extend the mapping; the invariant's failure mode is precisely the blind spot of its own activation. The decay-modes note ("routing tables lag the newest change class") observes the symptom without fixing the trigger.
**Fix:** Add a second trigger: "a change matches no enumerated class — extend the mapping in the same change before routing."

### m8. D2's existence condition leaves reference-free retirements ungoverned, while ADOPTION mandates D2 for them
**Where:** METABOLISM.md D2 (line 137): "Existence condition: a superseded document with inbound references" — vs ADOPTION.md § Triage (line 87): "Retire. Falsified or vestigial: run the full structured transaction… (METABOLISM.md § Rule Death)."
**Problem:** A vestigial document with no inbound references leaves D2 dormant by its own condition, yet ADOPTION unconditionally routes every falsified/vestigial document through the full transaction, and STRUCTURES.md § Owner Documents' retirement signals say "never delete silently." What governs the no-references case is unstated.
**Fix:** Either drop "with inbound references" from D2's existence condition (the date/explain/preserve properties are still wanted), or add the no-references degenerate path ("no stub needed; dated reason in history suffices").

### m9. PRINCIPLES charter's "mandates no mechanisms" is contradicted by prescriptive envelope rules
**Where:** PRINCIPLES.md charter (line 7) and envelope intro (line 102) vs "Gate inbound lower-trust output" (line 130: "Pass it through machine validity checks… and a preview stage"; "Build the applying tools so the safe path is the only path"), "Ledgers over memory" (line 112), "Enumerate and machine-enforce the protected core" (line 127).
**Problem:** The charter twice claims every named mechanism is "an illustrative option, never a prescription," but several envelope rules state mechanism-shaped requirements in imperative voice with no "options:" framing (contrast METABOLISM.md, which labels its mechanism lists "Mechanisms (options):"). A reader cannot tell which envelope sentences are the portable requirement and which are the illustrative mechanism.
**Fix:** Adopt METABOLISM.md's convention in the envelope: state the invariant-level requirement, then prefix concrete machinery with "Mechanisms (options):".

### m10. START claims to carry no independent authority while carrying binding rules
**Where:** START.md § Authority item 5 (line 25): "This file carries no independent authority. It routes." — vs § Corpus Self-Maintenance (lines 65–83), eight binding rules with invariants and duty triggers.
**Problem:** The file-level no-authority claim is contradicted by a section of first-order policy in the same file (which the charter, line 9, does acknowledge as in-scope). A reader applying item 5 literally would refuse to cite § Corpus Self-Maintenance, whose rules live nowhere else.
**Fix:** Scope item 5: "The routing content carries no independent authority — cite destinations, never this map. § Corpus Self-Maintenance is the one exception: this file owns the corpus's own maintenance contract."

### m11. "Forward routing" carries an aphorism where its neighbors carry analysis
**Where:** STRUCTURES.md § Provenance And Decision Records, "Forward routing, both directions" (line 176).
**Problem:** The rule's stated rationale is "History may explain; it may never define" — a slogan, not the failure. The actual failure (the record series drifting into a shadow current-state document) appears only in the section's decay modes, detached from the rule.
**Fix:** Add one analytic sentence to the rule: "Without forward routing, readers answer current-state questions from history, and the record series becomes a shadow current-state document."

### m12. Kernel principle 12's closing sentence is artifact-conditional guidance inside a constitutional rule
**Where:** PRINCIPLES.md principle 12 (line 98): "Give bridging artifacts explicit charters with negative scope, and subordinate tool capability to contract rules in the same sentence that documents the capability."
**Problem:** The principle's unconditionality argument covers the epistemic posture (capability ≠ permission), which is sound. The closing imperative, however, mandates artifact content (charters with negative scope) — an artifact-conditional duty whose activation (bridging artifacts exist; a capability is being documented) is never stated, and whose natural home is STRUCTURES.md § Owner Documents (charters, sidecar allowlists), which already covers it.
**Fix:** Convert the sentence to a route: "The artifact-side contract lives at STRUCTURES.md § Owner Documents (charters, sidecar allowlists)."

### m13. ADOPTION.md loosens the taxonomy's terms in two places
**Where:** ADOPTION.md § What not to create yet (line 31): "each dormant structure's duty trigger is negative: when you feel the urge to build it…"; § What binds at commit one (line 25): envelope rules "each carries its own existence condition and fires when that condition arises."
**Problem:** Per the taxonomy, a dormant rule has no live duty, so a "duty trigger" of a dormant structure is a category error (the watching duty belongs to the adopter, not the structure); and line 25 conflates existence condition with duty trigger ("fires when that condition arises"), the exact distinction STRUCTURES.md line 26 is at pains to draw — and which three envelope rules genuinely lack triggers for (M9), making the reassurance additionally overstated.
**Fix:** Line 31: "the standing duty is the adopter's: on any urge to build, check the table." Line 25: "each carries its own existence condition and duty trigger and needs no adoption step."

### m14. D4 skips the invariant/condition/trigger format the file promises for every rule
**Where:** METABOLISM.md line 12 ("Every rule below is written invariant-first, with the failure it prevents, its existence condition… and its duty trigger") vs D4 (lines 147–150).
**Problem:** D4's three decay arcs carry embedded "Duty:" clauses but no invariant line, no existence condition, and no per-arc trigger in the promised format. Content is inferable; the file's own formatting contract is broken.
**Fix:** Either restate D4's arcs in the standard format or scope the line-12 promise ("every rule below except the D4 recognition duties, which are keyed to their arcs").

### m15. A cluster of judgment-worded triggers is softer than the taxonomy's standard
**Where:** STRUCTURES.md — "Declared exclusions" (line 46: "an owner whose silence *could be misread*"), "Zero-context review" (line 57: "a *substantial* new document set"), "Discoverability" (line 96: "fresh-session reach *matters*"), "Rejected alternatives" (line 179: "a *significant* alternative").
**Problem:** Each trigger requires an unoperationalized judgment call. These are defensible as written (some duties genuinely need judgment), but the corpus elsewhere shows how to anchor judgment to observables, and these four are where an auditing team will disagree about whether the duty ever fired.
**Fix:** Add one observable anchor per trigger, e.g. Zero-context review: "substantial = a new document set another agent is expected to act on without its author present."

---

## What passed the sweep cleanly (for calibration)

- All twelve kernel principles state rule, invariant, failure prevented, and an explicit unconditionality argument; principles 1, 3, 4, 6, 8, and 11 justify unconditionality soundly and smuggle nothing (principle 8's "costs nothing when clean, only protection when not, and single-actor status is unknowable from inside" is the model the others should meet).
- METABOLISM.md B1–B7, A1–A8 (A7's duplication aside), D1–D3, N1–N6 are formally complete against their own line-12 contract — invariant, failure, condition, trigger — and their rationales are analytic, not circular.
- STRUCTURES.md § Document Content Standards is the cleanest catalog section: all ten clauses carry an analytic failure statement and an observable duty trigger.
- The kernel/loop split of the completion gate (principle 4 owns the honesty duty unconditionally; Propagation Loop step 5 supplies the artifact list once artifacts exist) is a genuinely careful resolution of exactly the constitutional/conditional boundary this lens probes.
- All cross-file section routes checked in START.md and in-body citations resolve to real section headings.
