# Phase 4 Blind Review — Internal Consistency

- **Reviewer:** blind-consistency (external, isolated: read only the five files in `portable/`)
- **Date:** 2026-07-12
- **Corpus reviewed:** `portable/START.md`, `portable/PRINCIPLES.md`, `portable/STRUCTURES.md`, `portable/METABOLISM.md`, `portable/ADOPTION.md`
- **Method:** two full reads; complete section inventory per file; every `FILE.md § Section` cross-reference mechanically extracted and checked against the heading inventory and against the promised content; terminology tracked across files; each file checked against its own charter; corpus checked against its own rules.

## Verdict

The corpus is unusually disciplined for its size: all cross-references resolve to real sections, the non-overlap charters are largely honored, terminology (existence condition, duty trigger, adoption signal, attached constitution, canonical/derived, owner document) is defined once and mostly used consistently, and the routing layer genuinely routes rather than legislates. But it contains one direct, unresolvable contradiction at its most authoritative layer — PRINCIPLES.md says kernel principles are retired via METABOLISM.md § Rule Death while METABOLISM.md twice declares the kernel exempt from exactly those paths — and two systematic self-compliance failures: ADOPTION.md's watch-for table materially redefines several adoption signals it charters itself never to redefine (worst: the Propagation Loop, where the two files disagree about when the loop binds at all), and all three rule-bearing files claim a rule schema ("every rule states an existence condition and a duty trigger") that roughly ten of their own rules visibly violate. The remaining findings are polish-grade drift of exactly the kinds the corpus warns against in others.

## Findings

### F1 — BLOCKER — Kernel retirement: PRINCIPLES.md and METABOLISM.md issue opposite instructions

- **Where:** PRINCIPLES.md § Charter (line 9) vs METABOLISM.md § Charter (line 10) and § Self-Application (line 194); also START.md § Corpus Self-Maintenance (line 71).
- **Problem:** PRINCIPLES.md's charter names a kernel retirement path: "a kernel principle is falsified by observed practice or costs more than the failures it prevents (**retire it via METABOLISM.md § Rule Death**)." METABOLISM.md's charter says the opposite: "PRINCIPLES.md § The Constitutional Kernel is **exempt from the retirement paths below**"; and § Self-Application repeats it with a rationale that PRINCIPLES.md's own text falsifies: kernel rules "carry **no retirement signal**" — yet PRINCIPLES.md line 9 states precisely such a signal (falsified by practice, or cost exceeds failures prevented). START.md line 71 sides with PRINCIPLES.md ("Route to METABOLISM.md § Rule Audit, then METABOLISM.md § Rule Death if the audit confirms — **any of these five files included**"). A team that finds a kernel principle wrong gets a deadlock: the file that owns the principle says route it to Rule Death; the file that owns Rule Death says the kernel is exempt. The corpus's own tie-break machinery cannot resolve this — START.md § Charter only settles START-vs-sibling disagreements, and START.md § Authority ranks PRINCIPLES.md constitutional while METABOLISM.md owns rule lifecycle, so each file wins on its own turf.
- **Fix:** Decide the policy once and land it in all three places in one change. Either (a) the kernel is retirable like everything else: delete the exemption clauses at METABOLISM.md lines 10 and 194; or (b) the kernel is exempt: rewrite PRINCIPLES.md line 9's update trigger to name a distinct amendment procedure (not Rule Death) and scope START.md line 71's "any of these five files included" to exclude the kernel.

### F2 — MAJOR — ADOPTION.md's watch-for table redefines adoption signals it charters itself never to redefine

- **Where:** ADOPTION.md § Watch-for table (lines 44–56) vs the owning STRUCTURES.md sections; charter claim at ADOPTION.md line 13 ("the table here is an index into them, **never a second definition**").
- **Problem:** Several rows are second definitions that materially contradict the owner:
  - **The Propagation Loop (worst).** ADOPTION.md line 56: earliest signal is "The first change that crossed more than one artifact **and missed one**." STRUCTURES.md § The Propagation Loop (line 232): "The **first maintained artifact exists**; the loop is then in force" — and two of its members are constitutional and "bind even earlier." A greenfield team following ADOPTION.md waits for its first missed propagation before treating documentation-as-part-of-the-change as binding; STRUCTURES.md says it was binding from the first maintained artifact. These are different policies, not paraphrases.
  - **Document Content Standards.** ADOPTION.md line 49 ("a document must first describe something retired, deprecated, partially rolled out...") vs STRUCTURES.md line 67 ("The first maintained document exists; each clause below then fires on its own duty trigger") — the row substitutes a sample of duty triggers for the existence condition.
  - **Owner Documents.** ADOPTION.md line 48 ("Two artifacts speak to the same topic and could disagree") vs STRUCTURES.md line 38 ("A **second document exists or is proposed**, or the same topic is about to be described in a second home") — the row drops the mere-second-document prong (which fires regardless of topic) and adds a fact-homing prong the owner does not state.
  - **Executable Guards.** ADOPTION.md line 55 (signal = a contract already **violated** despite prose) vs STRUCTURES.md line 212 (signal fires when a maintained artifact merely "**asserts** machine-checkable claims"; violation is only the second prong). Materially different thresholds.
  - **Entry And Routing Layer / Freshness Machinery.** Rows drop a prong each ("a second entry file is proposed", STRUCTURES.md line 88; "a stale fact was found by a reader rather than by a check", line 148) and mutate the remainder.
- **Fix:** Make the signal column quote the owning section's signal verbatim (first clause is enough), or reduce the column to pure pointers. The Propagation Loop row must change regardless: "the first maintained artifact exists."

### F3 — MAJOR — The corpus's own rule schema ("every rule states an existence condition and a duty trigger") is violated in all three files that assert it

- **Where:** Claims: START.md § Authority line 22 ("**Every rule** in [STRUCTURES.md and METABOLISM.md] states an existence condition and a duty trigger"); STRUCTURES.md § How Structures Earn Their Existence line 26 ("duty triggers are stated **per rule**"); METABOLISM.md line 12 ("**Every rule below** is written invariant-first, with the failure it prevents, its existence condition ... and its duty trigger"); PRINCIPLES.md § The Conduct Envelope line 102 ("**Each** states its existence condition ... and its duty trigger"); START.md § Corpus Self-Maintenance line 67 ("**Each rule** names its own duty trigger").
- **Problem:** Pointable violations of these universal claims:
  - STRUCTURES.md — no duty trigger stated: "Volatility partitioning" (line 49), "Maintained default" (line 50), "Portable locations" (line 119), "Hotspot lists" (line 128 — neither trigger nor failure-prevented), "Risk topology" (line 137), "Freeze lists" (line 138), "Run around the change and globally" (line 219).
  - METABOLISM.md — D4 (lines 146–150) has no invariant, no failure-prevented field, no existence condition; it self-describes as "analytic failure arcs," which is honest but sits under the line-12 claim that covers "every rule below."
  - PRINCIPLES.md envelope — "Separate the approver from the implementer" (line 109), "Ledgers over memory" (line 112), and "Own entitlement-gated integration state locally" (line 131) state only an in-force condition, no duty trigger.
  - START.md — "No stamps without semantics" (line 83) names no duty trigger, under a section header that promises each rule does.
- **Impact:** The dormancy model (START.md § Authority item 2: a rule whose existence condition does not hold is "dormant — not violated") is the corpus's load-bearing activation machinery; universal schema claims that fail on inspection teach readers to distrust exactly the fields the machinery depends on.
- **Fix:** Either add the missing duty triggers (most are one clause: e.g. "Duty trigger: partitioning or repartitioning the document" for Volatility partitioning) or soften each universal claim to match reality ("states an existence condition, and a duty trigger where one is separable").

### F4 — MINOR — Executable Guards' first adoption-signal prong contradicts the structure-justification principle two screens above it

- **Where:** STRUCTURES.md § Executable Guards line 212 vs § How Structures Earn Their Existence line 17.
- **Problem:** Line 17: "a structure is justified only when the drift it prevents **already costs more** than its upkeep will," reinforced by "Adopt on signal, never on aspiration" (line 28). But the guards signal fires when "a maintained artifact asserts machine-checkable claims" — no drift, no incident, no cost has occurred; checkability is a property, not a signal. The other two prongs (checklist demonstrably let a class drift; two counts disagree) are genuine signals. ADOPTION.md's row noticed this and silently repaired it (see F2), which is how the two files came to disagree.
- **Fix:** Qualify prong 1 (e.g. "...asserts machine-checkable claims **and** manual verification has already proven unreliable or too costly") or delete it and let prongs 2–3 carry the section.

### F5 — MINOR — "START.md ... does not restate them" is falsified by START.md's own text

- **Where:** STRUCTURES.md § Entry And Routing Layer line 102 ("START.md is this corpus's own entry layer: it practices these rules and **does not restate them**") vs START.md § Corpus Self-Maintenance lines 77 and 81.
- **Problem:** START.md line 81 restates the "Discoverability is maintained, not assumed" rule under the identical heading with near-identical substance ("Verify that a fresh session actually encounters this file; ... wire arrival explicitly. A corpus no session loads does not exist.") vs STRUCTURES.md line 96 ("Verify how fresh sessions actually discover instructions, and wire discovery explicitly ... Documentation has zero value if the intended reader's tooling never loads it."). START.md line 77 likewise restates the one-entry-point rule including its rationale ("parallel entries drift apart and issue contradictory instructions") while claiming the rationale is "Taught, with rationale, at STRUCTURES.md § Entry And Routing Layer." These exceed the corpus's own duplication boundary ("one-line deference summaries may replicate freely; facts may not," STRUCTURES.md line 94).
- **Fix:** Trim the two START.md items to application-plus-pointer ("Duty trigger: X. Consolidate into this file / verify fresh-session arrival — rule and rationale: STRUCTURES.md § Entry And Routing Layer") or weaken line 102 to "and restates them only as its own attached constitution."

### F6 — MINOR — The demote/retire relationship is stated four ways across four locations

- **Where:** METABOLISM.md D1 title line 128 ("Demote in place **before (or instead of)** full retirement" — the owner); START.md line 73 ("demote the corpus file in place to a route toward it, **or** retire it"); METABOLISM.md § Self-Application line 199 ("demote the file in place (D1), **then** retire it as a structured transaction (D2)"); STRUCTURES.md line 32 ("demotion in place **first, then** the structured retirement transaction"); ADOPTION.md line 86 ("**demotion precedes retirement**") — while ADOPTION.md's own Retire disposition (line 87) sends falsified/vestigial documents straight to the structured transaction with no demotion step.
- **Problem:** The owner (D1) makes demotion optional and possibly terminal; three restatements harden it into a mandatory sequence; ADOPTION.md asserts the sequence in one line and violates it in the next. A team cannot tell whether a falsified corpus file may be retired directly.
- **Fix:** Align the three restatements to D1's "before (or instead of)" wording, or make them pure pointers to D1.

### F7 — MINOR — Freshness-anchor terminology: a two-idiom rule, a third idiom, and anchor/stamp conflation

- **Where:** STRUCTURES.md § Freshness Machinery line 158 vs START.md line 83; ADOPTION.md lines 34 and 110.
- **Problem:** STRUCTURES.md line 158 declares "**Two** anchor idioms exist" (review stamps; change-event anchors) and requires every freshness-sensitive claim to carry one anchor "**chosen by this rule**." START.md line 83 then declares the corpus's anchor to be a third idiom the selection rule does not sanction: "your version history from the moment of adoption." (Freshness Machinery's retirement signals gesture at version-control metadata, line 164, but the selection rule does not admit it.) Separately, ADOPTION.md uses "freshness anchor" where the stamp species is meant: "No freshness anchors you will not **bump**" (line 34) and "A freshness anchor whose ... **bump trigger** [is] undeclared" (line 110) — bump triggers are a property of stamps (STRUCTURES.md line 157); change-event anchors have no bump trigger, they have co-update coupling. The same stamp rationale is thereby restated three times (STRUCTURES.md line 157; ADOPTION.md lines 34 and 110) with drifting terms, twice within one file.
- **Fix:** Add version-control-history/regenerated artifacts as a named third idiom in the anchor-selection rule (START.md already relies on it); in ADOPTION.md say "stamp" where stamp is meant and collapse the duplicate trap bullet into a pointer.

### F8 — MINOR — START.md routes "unowned" (and "falsified") documents to a section that covers neither

- **Where:** START.md § What Applies To You Today line 58: "A document is stale, falsified, or unowned → STRUCTURES.md § Freshness Machinery."
- **Problem:** Freshness Machinery owns volatile-fact staleness (classification, stamps, anchors, refresh). It says nothing about unowned documents — that is STRUCTURES.md § The Propagation Loop ("Every document sits on a named trigger," line 245) and § Owner Documents — and nothing about wholesale falsified documents, whose disposition lives in ADOPTION.md § Entry Point B (triage: retire) and METABOLISM.md § Rule Death. The route's target does not contain what the row promises for two of its three cases.
- **Fix:** Split the row: stale → Freshness Machinery; falsified → METABOLISM.md § Rule Death (via ADOPTION.md § Triage where inherited); unowned → STRUCTURES.md § The Propagation Loop, "Every document sits on a named trigger."

### F9 — MINOR — "Charter at birth" is guaranteed to be born violated in greenfield

- **Where:** STRUCTURES.md § Owner Documents: adoption signal line 38 vs "Charter at birth" line 44; METABOLISM.md A4 line 97; ADOPTION.md line 44.
- **Problem:** The section is dormant "while the project has one document," so the first operational document is authored with no charter duty. When the second document activates the section, "Charter at birth" (duty trigger: authoring any operational document) is already noncompliant for document #1, and no retrofit duty is stated. The corpus's own machinery names this arc a defect twice: METABOLISM.md A4 ("a rule born violated: noncompliant on its first day ... fix the state first or do not install the rule") and ADOPTION.md line 44 ("structure adopted without its constitution is born drifting"). Entry Point B has a retrofit clause ("give it the charter ... it likely lacks," ADOPTION.md line 85); greenfield has none.
- **Fix:** Add an activation duty to § Owner Documents ("on activation, retrofit charters to documents that predate it") or scope "Charter at birth" to activate with the first document rather than the second.

### F10 — MINOR — Constitutional principle 7 routes to a criterion that is dormant at the moment it is first needed

- **Where:** PRINCIPLES.md § 7 line 60 ("a new file is an exceptional, justified act (criterion: METABOLISM.md § When Not To Add Process)") vs METABOLISM.md N1 line 159 ("In force: **from the first owner document**").
- **Problem:** Principle 7 is unconditional and, per its own text, applies before any documents exist ("'narrowest owner' resolves to the code itself"). So the creation of the project's very first documentation file is governed by principle 7 and routed to N1 for its justification criterion — but N1 declares itself not yet in force at that moment. The constitutional rule points at a dormant test exactly once, at the event that matters most in greenfield.
- **Fix:** Set N1's in-force clause to "wherever this corpus is adopted" (matching B1–B4), or have principle 7 state the greenfield resolution inline ("the first document justifies itself by the same criterion").

### F11 — MINOR — No corpus file names the intake channel its own rule requires of living documents

- **Where:** STRUCTURES.md § Owner Documents, "Declared maintenance contract" line 47 ("Living documents name their update triggers **and an intake channel for new observations**") vs the charters of all five files.
- **Problem:** All five files declare themselves living and name update triggers; none names an intake channel — where a maintainer's new observation (a trap ADOPTION.md doesn't name, a decay mode STRUCTURES.md doesn't list) should land pending incorporation. Since the corpus declares itself a structure bound by its own attached constitution (START.md line 67) and Owner Documents is active in any five-document corpus, this is a visible practice-what-it-teaches gap.
- **Fix:** One sentence in START.md § Corpus Self-Maintenance naming the channel (e.g. the host project's gap backlog per METABOLISM.md N3) on behalf of all five files, or one clause per charter.

### F12 — MINOR — PRINCIPLES.md charters itself as mandating no mechanisms, then mandates mechanisms

- **Where:** PRINCIPLES.md § Charter line 7 ("It mandates no mechanisms — every mechanism named here is an illustrative option, **never a prescription**") vs § Artifact-Integrity Conduct lines 127 and 130.
- **Problem:** "machine-reject any inbound mutation of it" (line 127) and "Build the applying tools so the safe path is the only path: **they write to a new location, never in place**" (line 130) are imperative mechanism prescriptions, not flagged as illustrative — unlike the envelope's other mechanism mentions, which are consistently hedged ("a recorded state fingerprint is one mechanism," line 110). The genre negation is honored everywhere except these two clauses.
- **Fix:** Restate as invariants with the mechanism demoted to an option ("inbound mutations of the protected core must not reach canon — machine rejection is the standard mechanism"), or flag the two clauses illustrative.

### F13 — MINOR — STRUCTURES.md promises that Rule Audit "treats unmarked revisions as an audit finding"; Rule Audit never quite says so

- **Where:** STRUCTURES.md § Provenance And Decision Records line 183 vs METABOLISM.md A6 (lines 106–110) and A4's warning-sign list (lines 91–98).
- **Problem:** A6 prohibits silent rewrites and governs how corrections are made, but its duty trigger is "a recorded claim is found wrong, incomplete, or stale" — the discovery of a wrong claim, not the discovery of an unmarked revision. A4's enumerated standing warning signs, the natural home for "treat X as an audit finding," omit unmarked revisions. The cross-reference promises content that is only implicit at the target.
- **Fix:** Add a sign to A4 ("a date-labeled record revised without a visible revision marker") or soften line 183 to "silent rewrites violate METABOLISM.md § Rule Audit (A6)."

## Checks that passed

Reported for completeness; not padding — each was a hunted failure class that did not materialize.

- **Cross-reference resolution:** every `FILE.md § Section` reference in all five files (extracted mechanically) resolves to a real heading. No route points nowhere. The content-promise failures found are F8 and F13 only.
- **ADOPTION.md's one-for-one claim:** the watch-for table has exactly nine rows matching STRUCTURES.md's nine catalog sections (the divergence is in the signal column, F2, not the row set).
- **Kernel count and grouping:** "twelve principles" is accurate; the pedagogical grouping (1–2, 3–6, 7–9, 10–12) matches the content.
- **Authority model:** START.md § Authority, PRINCIPLES.md kernel 1, and ADOPTION.md "Corpus above reality" state the same ordering (observed reality above all prose, corpus included) with no drift.
- **Canonical/derived, owner document, routing layer, retirement signal, attached constitution:** used consistently with their defining sections throughout.
- **Terms used before definition:** START.md uses adoption signal, existence condition, duty trigger, attached constitution before their owning definitions, but glosses each inline at first use (lines 22, 67) — acceptable for an entry map.
- **Genre negations:** honored except as noted in F5 and F12. START.md's Authority section stating the authority model is sanctioned by STRUCTURES.md § Entry And Routing Layer line 92 ("states the authority model").
- **Stamplessness:** the corpus carries no freshness stamps and declares why and what replaces them (START.md line 83) — self-consistent except for the anchor-idiom mismatch (F7).
