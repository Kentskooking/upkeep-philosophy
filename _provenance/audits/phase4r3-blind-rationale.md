# Phase 4 R3 — Blind Rationale And Activation-Completeness Audit

## Scope and integrity gate

This was a read-only blind review of exactly the five `portable/*.md` files named below. No audit, provenance, Git, or other project content was read. The only write was this report.

| File | SHA-256 | Frozen prefix | Result |
|---|---|---|---|
| `portable/START.md` | `bdd7822c6733f0c8d3d12367fb215ee4eff92f9521a283cb04239eddd81f864c` | `bdd7822c6733` | match |
| `portable/PRINCIPLES.md` | `04cd7339579919b3e78cc6273c75a903e86490910374849c4fb09bb41e3cea99` | `04cd73395799` | match |
| `portable/STRUCTURES.md` | `c17b6a5a7e2221ee83c6e5753769cb8bbb885e096da6791644c7cd809a9b7896` | `c17b6a5a7e22` | match |
| `portable/METABOLISM.md` | `3c894b3d553b567e85fabad03bf401920828cb824479b3215ec8f554ca82d6fc` | `3c894b3d553b` | match |
| `portable/ADOPTION.md` | `712de90a4e8a7ee9be5f1686004ce0c8c485ac5ccd4788f3019aaa592745495e` | `712de90a4e8a` | match |

## Method

Every normative rule or coherent rule cluster was tested for:

1. an imperative/actionable statement;
2. an invariant that can be evaluated;
3. an analytic failure prevented;
4. an existence condition;
5. an observable duty trigger distinct from the existence condition;
6. a duty owner;
7. non-applicability or retirement when the rule installs durable state or has a narrower conditional lifetime.

The twelve constitutional rules were additionally tested for a valid reason that no project state can make the rule inapplicable. Structure sections were checked end to end for adoption, attached constitution, decay detection, and retirement. Repeated defects are consolidated below into one repair unit rather than counted once per affected bullet. Rules not named in a finding met this review's rationale/activation test in their stated cluster.

Severity means: **BLOCKER** — the corpus cannot safely or coherently govern its own operation until repaired; **MAJOR** — a rule can remain dormant incorrectly, fire incorrectly, become impossible to satisfy, or maintain the wrong invariant; **MINOR** — ambiguity or overstatement weakens auditability without by itself breaking the lifecycle.

## Findings

### BLOCKER-1 — The corpus forbids the very way its portable rules become standing rules

**Locations:** `METABOLISM.md:16-28` (especially B1 “observed in this project” and B2's evidence bar); `STRUCTURES.md:17,30-34,42,71,92,112,152,174,198,216,236`; `ADOPTION.md:38,53,57,63-71,141-144`.

**Failure:** B1 requires every standing rule to trace to drift actually observed in the adopting project, and B2 says one incident justifies an entry rather than a mandate. Adoption nevertheless imports a corpus full of standing mandates, some unconditional and others activated wholesale by a single event: the second document being proposed, one wrong turn, the first rationale-loss pain, any machine-checkable claim, or the first maintained artifact. `ADOPTION.md:57` orders prompt adoption of the entire attached constitution, while `ADOPTION.md:53` says a signal that has fired only once should be recorded and watched for recurrence. The corpus therefore gives the same adopter mutually exclusive instructions: do not legislate from portable or single-incident evidence, and install a portable rule set/structure constitution on exactly that basis. The cost condition at `STRUCTURES.md:17` (“drift ... already costs more”) is also not established by most catalog signals.

**Repair:** Define two explicitly different evidence paths: (a) a small portable constitutional baseline justified by context-independent analytic failure, with each kernel rule showing why its failure is genuinely topology-independent; and (b) host-born conditional rules/structures requiring local incidents and a cost comparison. For each catalog signal, state the required evidence cardinality and cost test. Make `ADOPTION.md:53` apply only to signals whose owning definition requires recurrence. If a one-incident exception is intended, name and justify it in B2. Do not activate a whole attached constitution unless the signal analytically entails each installed duty.

### BLOCKER-2 — The corpus's own rules have no named duty owners, violating its rule-completeness gate

**Locations:** `METABOLISM.md:41-45` (B4); charters at `START.md:3-15`, `PRINCIPLES.md:3-10`, `STRUCTURES.md:3-13`, `METABOLISM.md:3-12`, and `ADOPTION.md:3-15`; representative ownerless duties at `START.md:73-85`, `PRINCIPLES.md:108-115`, `STRUCTURES.md:46-61`, `METABOLISM.md:69-85`, and `ADOPTION.md:23-28`.

**Failure:** B4 makes a “named owner” mandatory for every installed rule. The five charters name audiences and subject ownership but no person, role, or standing process that owns execution, audit, amendment, or retirement. Most bullets use an unbound imperative or “agent/maintainer,” which identifies possible actors, not the accountable duty owner. This is especially fatal for cadence, realignment, review, demotion, and retirement duties: no one is accountable for noticing or firing them. The corpus is therefore noncompliant on its first day under its own completeness rule.

**Repair:** Add a portable owner-binding convention to the corpus charter (for example: adopter must bind `corpus steward`, `document owner`, `change owner`, `reviewer`, and `operator` roles in the seed record before relying on the corpus). Then attach one of those roles to every rule cluster, with an explicit fallback/escalation owner. Distinguish the document that owns rule text from the role that owes the duty.

### BLOCKER-3 — Audit and realignment have no bootstrap event, so the promised drift bound can be infinite

**Locations:** `STRUCTURES.md:34,247-249,253-255`; `METABOLISM.md:67-85,202-204`; `ADOPTION.md:103,137`.

**Failure:** A2 fires only when someone is already “setting or revising” cadence and says cadence must be derived from measured decay. Decay is measured on audits, but nothing requires the first audit or the initial cadence. A3 fires on bursts, invalidating external events, reported deferrals, or when measured decay says a pass is due; a stable-looking project can experience none of these observable events after a quiet leak. Propagation step 6 calls realignment “guaranteed” and `STRUCTURES.md:249` calls “the next realignment pass” a trigger that is always available, but availability is not a trigger and no next pass is scheduled. Thus a first stale fact can persist forever, contradicting A3's bounded-time invariant and the propagation loop's backstop claim.

**Repair:** At adoption/first maintained document, require the named steward to set a conservative first audit date or bounded change-count threshold in the seed record. The first audit supplies decay data; every audit must schedule the next one before close-out. State a maximum permissible lag until enough data exists and make overdue cadence itself a duty trigger. Propagation step 6 must identify the owner and one guaranteed observable firing mechanism.

### BLOCKER-4 — “Audit metadata is always safe” is a false universal that authorizes unsafe mutation

**Locations:** `STRUCTURES.md:225`; `METABOLISM.md:112-116`.

**Failure:** Both rules assert that adding fields is strictly additive/computation-neutral and conclude that instrumentation is “always safe” and may be done freely. In strict schemas, signed or hashed artifacts, positional formats, size-limited payloads, code generation inputs, and consumers that reject unknown fields, additive metadata changes computation or consumption. The imperative therefore authorizes a mechanism on the strength of an invariant that is often false; the prevented-failure analysis considers perturbation but simply assumes it away.

**Repair:** Replace the universal with a preconditioned duty: metadata may be added only after verifying the owning schema permits it, all consumers tolerate it, integrity/signature semantics are preserved, and round-trip behavior is unchanged. Otherwise store metadata in a linked sidecar/record owned by the provenance layer. Require a pre/post consumer validation and define rollback. Remove “always safe” and “freely.”

### BLOCKER-5 — Rule Death cannot retire the individual rules and mechanisms repeatedly routed to it

**Locations:** `METABOLISM.md:10,69-73,124-150,200-206`; `PRINCIPLES.md:9`; `START.md:75-79`; `STRUCTURES.md:11,36`; `ADOPTION.md:13`.

**Failure:** D2's existence condition is only “a superseded document” and its transaction is document-shaped (forward pointer, archive copy). Elsewhere D2 is the required path for amending one kernel principle, retiring one rule, killing one mechanism, or retiring a structure while its owner file remains live. D1 covers partially superseded content but does not provide a terminating transaction for an individual rule. The central lifecycle therefore has no executable death path for most of the objects it claims to govern, and kernel amendment is formally impossible without treating all of `PRINCIPLES.md` as superseded.

**Repair:** Generalize Rule Death by object type. Define explicit transactions for (a) a rule within a living owner, (b) a mechanism/artifact, (c) a structure class, (d) an entire document/corpus, and (e) a constitutional amendment. Each path needs owner, authority, inbound-reference sweep, effective date, rationale, preserved prior text/evidence, successor or explicit no-successor state, and a terminating trigger for removing temporary redirects. Keep D2's document transaction as one subtype.

### MAJOR-1 — The claimed pre-declared authority order is incomplete exactly when lower-tier conflict first occurs

**Locations:** `PRINCIPLES.md:18-21`; `START.md:18-29`.

**Failure:** Principle 1's invariant says every potential disagreement has a pre-decided winner. Its rationale then allows the project to have only a fixed apex until an owner exists and directs agents to derive sub-apex ranks “at first need.” Two stored sources below the apex can disagree before either is verifiable and before an owner exists; there is no pre-decided winner, and deriving rank after seeing the dispute is not pre-declaration. The invariant and activation story conflict.

**Repair:** Supply a complete portable fallback order for the pre-owner state (for example: live operator within authority, directly observed primary artifact, designated temporary owner, newest independently verified source, otherwise unresolved/block) and require recording host-specific refinements before relying on a lower-tier source. State that unresolved ties block mutation rather than inviting ad hoc ranking.

### MAJOR-2 — Mandatory mechanisms are presented as illustrations, including mechanisms that may not exist

**Locations:** `START.md:13`; `PRINCIPLES.md:7,25,77,88-91,102,133-137`; `METABOLISM.md:12`; `ADOPTION.md:144`.

**Failure:** The charters say mechanisms are illustrative, yet principle 2 mandates pairing every safety-relevant textual boundary with a mechanical control, principle 11 mandates machine configuration that forbids scratch files, and the artifact-integrity “illustrations” use direct imperatives (“Export only,” “Never mutate,” “Gate ... through”) and prescribe tools that write to a new location. A host may have no such mechanical control, automation, duplicate-safe baseline, or configurable ignore layer; `START.md:13` makes automation rules dormant when automation does not exist, but these constitutional duties contain no such existence branch. The action can be impossible while the rule remains unconditional.

**Repair:** Separate invariant from admissible mechanisms. Require the author to identify an available enforcing layer; if none exists, label the boundary advisory, disclose the gap, and block claims that enforcement exists. Make machine configuration conditional on an available control surface. Rewrite artifact-integrity mechanics as explicitly selected profiles with existence conditions and a host-derived alternative path.

### MAJOR-3 — Consent authorizes mutation while the safety invariant says verification never mutates

**Location:** `PRINCIPLES.md:119-122`.

**Failure:** The duty says obtain explicit consent before a mutating observation, which permits the observation after consent. The invariant then says verification “never itself mutates shared or sensitive state,” an absolute prohibition. The same action is both permitted and an invariant violation. “Release every acquired resource before yielding” is also unconditional even where the authorized purpose is to leave a service/resource running for the next step.

**Repair:** State the invariant as “no mutation, spend, disclosure, or retained resource without scoped consent and a declared restoration/retention plan.” Define the default read-only branch, the consented-mutation branch, and the sanctioned-substitute branch. Release resources unless the consent explicitly authorizes their continued lifetime and names the owner/cleanup trigger.

### MAJOR-4 — Procedure-home activation is circular and can remain dormant forever

**Locations:** `PRINCIPLES.md:139-146` (especially 143-144).

**Failure:** “One executable home” is in force only when a maintained runnable-procedure home already exists, so a recurring procedure without such a home never triggers creation or consolidation. “Heavyweight procedures” requires a governed entry surface before the duty to create that entry surface can fire; on initial creation, the existence condition is not yet true. Both clauses protect only projects that already possess the mechanism they are supposed to govern.

**Repair:** Use pre-creation signals. For a recurring procedure, fire when the same procedure is written or performed a second time; assign an owner to choose/create the canonical executable home or document why no runnable home is feasible. For heavyweight procedures, fire when the procedure is proposed or first becomes invocable, before exposing it. Add retirement signals when recurrence ends, the procedure becomes cheap, or the entry surface is removed.

### MAJOR-5 — Cross-boundary conduct requires an owning contract that may not exist

**Locations:** `PRINCIPLES.md:148-155`; `STRUCTURES.md:42`.

**Failure:** Before any cross-boundary edit, the actor must load “the owning contract.” A first boundary can exist while Owner Documents is dormant or while no contract has been recorded. The duty has no absent-contract branch and no owner authorized to create one, so it either becomes impossible or silently does nothing at the riskiest first edit.

**Repair:** Add a branch: if no owning contract exists, stop the cross-boundary edit, identify the current authority from observed artifacts/operator, and either record the minimum contract in the narrowest existing owner or obtain explicit authorization for a new owner. Name who resolves the block and when the temporary contract retires.

### MAJOR-6 — The first ordinary document falls through contradictory structure rules

**Locations:** `STRUCTURES.md:19,30,40-51,67-71,232-249`; `ADOPTION.md:34,38,42,57,63-64,71`.

**Failure:** `STRUCTURES.md:19` makes every project-authored document maintained by default, the first maintained document activates Content Standards and the Propagation Loop, and `STRUCTURES.md:42` says the lone document owns everything by default. `ADOPTION.md:38` says nothing beyond the kernel/envelope binds yet, while line 42 says ordinary documents are not cataloged structures and only the kernel governs them. Owner Documents—including charter, maintainer, maintenance class, and intake channel—remains dormant until a second document, so the first document may be maintained and propagated indefinitely without an accountable maintainer/charter. The next-touch retrofit does not cure a first document never touched again.

**Repair:** Define the first maintained document as a minimal owner immediately, with a lightweight charter, maintenance class, named maintainer, and next-touch/realignment trigger. Reserve the second-document signal for multi-owner designation, collision rules, routing, and canonical/derived relationships. Correct `ADOPTION.md:38-42` to state exactly which first-document clauses activate.

### MAJOR-7 — Executable Guards activates from mere checkability, without the stated cost/evidence gate

**Locations:** `PRINCIPLES.md:44-49`; `STRUCTURES.md:17,32,212-224`; `METABOLISM.md:24-39,162-166`; `ADOPTION.md:51,70`.

**Failure:** The adoption signal says any maintained artifact asserting a machine-checkable claim activates the guard structure, and Adoption says to adopt on the signal. This does not show drift, recurrence, cost advantage, or that automation is the smallest sufficient verification path. It conflicts with proportional verification, B2/B3, and the automation admission rule. A single low-value resolvable link can therefore mandate a committed runnable guard layer.

**Repair:** Make mere checkability a candidate signal, not activation. Require either demonstrated manual drift/recurrence or a costed showing that a tiny guard is cheaper than continued manual verification, plus a crisp contract and routine execution path. Alternatively split “validate on demand” from the standing Executable Guards structure and reserve structure activation for admitted automation.

### MAJOR-8 — Narrow risk/scale rules have neither an observable firing event nor local retirement

**Locations:** `STRUCTURES.md:53-54,123,141-142,163`; compare section retirement at `STRUCTURES.md:65,146,168`.

**Failure:** Volatility partitioning, maintained-default selection, portable locations, risk topology, freeze lists, and high-volatility verification machinery state narrower existence conditions but no duty trigger. They also do not say what to dismantle when measurable change-rate differences vanish, parallel surfaces equalize, cross-machine consumption ends, demonstrated risk is retired, external consumers disappear, or volatility falls. Section-level retirement signals do not cover all these negated conditions. Durable mechanisms can therefore activate late by judgment and persist after their rationale disappears.

**Repair:** For each clause add: the measurement/event that first establishes the condition; the role that records the determination and executes the duty; a re-evaluation trigger; and the condition-negation event that demotes/removes the mechanism. Do not use “risk/scale” as both existence test and trigger.

### MAJOR-9 — Routing duties fire at the wrong time and miss discovery-topology changes

**Locations:** `STRUCTURES.md:92-104` (especially 99-100); `METABOLISM.md:47-51`; contrast `START.md:83-85`.

**Failure:** “Task-routed reading order” fires when an agent enters a domain, after the entry layer needed to route that agent should already have been correct; the action owed on each entry is unclear. Generic discoverability fires only when an instruction file is created or moved, not when the harness/tooling changes, a surfaced wrapper is retired, or a fresh-session test begins failing. B5 likewise applies only while installing/relocating a rule. The corpus-specific START rule has the missing tooling-change trigger, but host routing and installed rules do not.

**Repair:** Fire route creation/update when an owner/topic is added, renamed, split, or retired and when a wrong turn reveals a missing route. Fire discoverability verification on installation, relocation, entry-wrapper change, harness/session-loading change, and periodic zero-context audit. The duty owner should repair before the next fresh session is authorized to rely on the entry layer.

### MAJOR-10 — Periodic validation and guard execution have no cadence owner or firing mechanism

**Locations:** `STRUCTURES.md:127-133,220-224` (especially 129,132,223).

**Failure:** Maps must receive periodic global validation and guards must run periodically, but neither clause states a duty trigger, schedule-selection rule, overdue condition, or owner. Hotspot lists are also a standing property without a creation/update trigger. “Periodically” can mean never while the artifact continues to claim validation coverage.

**Repair:** At structure activation, require the named artifact owner to select an event- or time-based cadence, record it beside the validation contract, and schedule the first run. Every run schedules the next; overdue status voids freshness/coverage claims and triggers audit. Fire hotspot-list creation after measured concentration or a repeated expensive search, and update it when concentration data changes.

### MAJOR-11 — Present-tense “operational takeaways” inside history violate temporal segregation

**Locations:** `STRUCTURES.md:172-190` (especially 178-180 and 184).

**Failure:** Temporal segregation says records hold history, current-state questions terminate at the owner, and history may never define. The operational-takeaway rule requires every record entry/detail-dense section to close with present-tense guidance. That guidance is a second current-state statement inside a frozen historical artifact and has no update trigger when the current owner changes, creating exactly the shadow-current document the section's invariant forbids.

**Repair:** Make the takeaway either (a) explicitly historical (“action implied at record date”), or (b) a route to a labeled section in the current owner, with only a non-substantive prompt to re-check it. If a current snapshot is retained in a record, give it a snapshot date, canonical owner, and invalidation/update trigger; do not call the record frozen.

### MAJOR-12 — Undefined severity/size predicates make several triggers capable of firing always or never

**Locations:** `PRINCIPLES.md:46,110,115,119,159`; `STRUCTURES.md:61,163`; `METABOLISM.md:121`; `ADOPTION.md:85`.

**Failure:** “Declared high-stakes,” “nontrivial evidence-generating pass,” “substantial new document set,” “high-volatility,” knowledge “worth keeping,” and “high-traffic” materially change mandatory gates and record duties but have no declaring role, decision criteria, or place where the classification is recorded. A worker can self-classify away a gate; a cautious worker can make it universal. This is the vague-trigger failure B4 says produces rules that fire never or always.

**Repair:** Add a shared classification contract with owner, measurable/illustrative criteria, declaration timing (before work), recorded location, default when uncertain, and appeal/escalation path. For “nontrivial,” enumerate the minimum properties that require a durable output record. Tie retirement to declassification.

### MAJOR-13 — The seed record does not satisfy the record contract it exists to satisfy

**Locations:** `METABOLISM.md:53-57` (B6), `174-178`; `STRUCTURES.md:51,178-181`; `ADOPTION.md:28,53,79,94`.

**Failure:** B6 requires every durable record to be dated, indexed, owned, and assigned a maintenance class. The seed rule requires only one dated versioned file with dated entries; it names no accountable owner, charter, maintenance class, route/discovery location, intake rule, or retirement-sweep hook. The first mandatory adoption-date entry therefore can create an unowned record that fails the very B6 invariant the seed is meant to make satisfiable.

**Repair:** Define a minimum seed charter: purpose/negative scope, named steward, living/frozen semantics per entry, stable route from START/project entry, intake format, next-review trigger, and graduation/retirement transaction. Require installation to verify that retirement sweeps enumerate it. If indexing is intentionally deferred, state the seed pointer as the temporary index and define when it is replaced.

### MAJOR-14 — Existing-project assessment can preserve unexamined authority and overclaim sampled content as current

**Locations:** `ADOPTION.md:77,85-103` (especially 87,89,97-102); `PRINCIPLES.md:30-42`.

**Failure:** The entry invariant says inherited documentation is testimony, not present evidence, but `ADOPTION.md:89` says an unjustifiably skipped document “keeps its unexamined authority.” Authority cannot safely depend on whether the assessor wrote a skip note. Separately, the “current” class is awarded when spot-checked claims match; this converts a bounded sample into current authority for the whole topic-claim-set, conflicting with the kernel's requirement that every present-tense claim reflect current reality. The tranche/stop rule needs uncertainty, not categorical laundering.

**Repair:** Quarantine every inherited artifact from operational authority until positively classified, regardless of assessor bookkeeping. A skipped/untriaged item remains “unverified testimony,” and its prior routes should warn rather than confer authority. Use “sampled-current” with sample scope/confidence, or limit authoritative adoption to claim classes fully verified at the gate; name all unsampled claims as residual uncertainty.

### MAJOR-15 — “Next-touch” retrofit does not uphold the no-permanent-exemption invariant

**Location:** `STRUCTURES.md:28-30`.

**Failure:** The invariant says activation leaves no permanently exempt members, but retrofit fires only at the next touch. An obsolete or rarely touched pre-existing member can remain noncompliant forever while still being read. There is no inventory, deadline, reader warning, or backstop sweep for untouched members.

**Repair:** On activation, enumerate pre-existing members and mark them pending retrofit. Require either immediate treatment of authority-bearing/high-traffic members or a bounded retrofit deadline; until treated, label them pre-activation/unverified. Put untouched members on the guaranteed audit/realignment trigger and retire those that never justify retrofit.

### MAJOR-16 — Corpus self-maintenance gives two incompatible existence conditions

**Location:** `START.md:69-77`.

**Failure:** The corpus is described as earning existence when truthfulness must survive more than one session or agent, but the next sentence says every rule in the section is in force whenever the corpus is merely copied. A copied single-session reference therefore both lacks the stated adoption signal and activates all maintenance duties. The “living, never aspiration” invariant can also force mutation of a corpus the adopter has not yet chosen to operate.

**Repair:** Choose one condition. Prefer: copying creates an inert candidate; an explicit adoption act plus the multi-session/multi-agent need activates the corpus and records owner/date. If copying itself is adoption, remove the other signal and justify why even a one-session host needs the standing liability. Define uninstall/retirement for copied-but-not-adopted candidates.

### MAJOR-17 — The extension checklist is created only after the first adopter already needed it

**Location:** `STRUCTURES.md:249-251`.

**Failure:** A partially rolled-out mechanism that expects new adopters must embed an adoption checklist, but the duty trigger is “a new adopter joins.” At that event the joining actor needed the preconditions, wiring steps, and acceptance procedure before acting. The trigger is one event too late and the initial mechanism can be published without its extension contract.

**Repair:** Fire when a mechanism first becomes partially rolled out or declares that it accepts future adopters, before the next adopter can join. Also fire on changes to prerequisites/wiring/acceptance and retire the checklist when rollout closes or extension is prohibited.

### MAJOR-18 — Temporary demotion and redirect artifacts have no terminating owner or deadline

**Locations:** `METABOLISM.md:128-138`; `STRUCTURES.md:96,102,104`; `ADOPTION.md:114,127-130`.

**Failure:** D1 says a demotion banner starts “a clock running,” and D2 says redirect stubs live until inbound references are deliberately rerouted. No one owns the clock, no bound is set, and no event requires an inbound-reference sweep. Demotions/stubs can therefore become permanent residue while still being treated as an active retirement path.

**Repair:** At demotion/redirect creation, record owner, inbound-reference inventory, target state, review-by date or change-count bound, and removal trigger. Overdue status fires A4/audit. Permit a permanent compatibility stub only by explicit classification with its own maintenance/retirement contract.

### MINOR-1 — The commit trigger is overstated as applying to essentially every task

**Location:** `PRINCIPLES.md:79-84`.

**Failure:** The actual trigger—completed work ready to enter history—is coherent, but the rationale says this is “essentially every task.” Read-only review, diagnosis, abandoned work, and explicitly uncommitted handoffs are counterexamples. The overstatement weakens the claimed unconditional analysis.

**Repair:** Delete “essentially every task” and say the constitutional posture is unconditional while the certification duty fires only when a history boundary is proposed.

### MINOR-2 — The mirror authority heading implies labeling can make a derivative authoritative

**Location:** `STRUCTURES.md:202-206` (especially 204).

**Failure:** “Derived material is non-authoritative unless labeled” grammatically permits a label to confer authority, while the body and canonical-source rules require derivatives to remain subordinate even when labeled. This can reverse direction by interpretation.

**Repair:** Rename to “Derived material remains non-authoritative and must be labeled,” then state that labels disclose source/refresh/authority but cannot elevate a copy above canon.

### MINOR-3 — The existing-project tie-break does not always terminate

**Location:** `ADOPTION.md:107-110` (especially 109).

**Failure:** The final tie-break is an explicit operator choice and is claimed to “always” terminate. The operator may be absent, unauthorized, or decline to choose. This is a missing blocked state, not a guaranteed termination.

**Repair:** Add “if the authorized operator is unavailable or declines, classification remains unresolved and no candidate gains owner authority”; record the blocker and escalation owner.

### MINOR-4 — Principle 2 states an invariant about readers' beliefs that no duty owner can verify

**Location:** `PRINCIPLES.md:23-28`.

**Failure:** “Neither author nor reader believes” is not an artifact or conduct invariant an agent can establish; a reader's belief is outside the rule owner's control. This makes compliance non-falsifiable even though the adjacent artifact claim is testable.

**Repair:** State the invariant as an observable property: every safety boundary identifies its policy layer, enforcing control (or absence), owner, and verification path, and no document claims enforcement beyond verified controls.

## Coverage summary

| File | Rule clusters checked | Principal result |
|---|---:|---|
| `START.md` | charter/authority; reading/routing; 7 self-maintenance duties | authority routing is mostly actionable; corpus activation and ownership are incomplete |
| `PRINCIPLES.md` | 12 kernel principles; delegated-work auditing; safety; artifact integrity; procedure homes; cross-boundary conduct; diagnostic records | several kernel rationales are sound, but the authority fallback, unavailable-control branch, consent invariant, conditional triggers, and owner bindings fail |
| `STRUCTURES.md` | activation model plus 9 structure sections | every section names adoption/decay/retirement at section level, but first-document activation, risk-rule deactivation, cadence, record segregation, and guard admission are incomplete or conflicting |
| `METABOLISM.md` | B1-B7; A1-A8; D1-D4; N1-N6; seed; self-application | lifecycle vocabulary is strong, but local-evidence self-application, audit bootstrap, object-complete death, owner assignment, and safe instrumentation fail |
| `ADOPTION.md` | entry selection; greenfield installation/negative duties/watch table; existing assessment/triage/staging/gate; traps | physical entry is sequenced, but its “nothing else binds,” first-document, single-incident, and unexamined-authority rules conflict with owning files |

## Counts and verdict

| Severity | Count |
|---|---:|
| BLOCKER | 5 |
| MAJOR | 18 |
| MINOR | 4 |
| **Total** | **27** |

**Rationale verdict: FAIL.** Several categorical mandates lack support at the strength imposed, most notably portable/local evidence, automatic guard adoption, and computation-neutral instrumentation.

**Activation-completeness verdict: FAIL.** Named owners are systematically absent; multiple duties have circular, late, vague, or missing triggers; the audit backstop has no first firing event; and narrower conditional mechanisms lack local retirement.

**Structure lifecycle verdict: FAIL.** Section-level adoption/decay/retirement headings are present for all catalog structures, but they do not produce a complete operating lifecycle for first documents, risk/scale subrules, periodic checks, next-touch retrofits, redirect residue, or individual rule death.

**Overall verdict: BLOCKED / not portable as a self-governing normative corpus at the frozen hashes.** Repair BLOCKER-1 through BLOCKER-5 before treating the corpus as authoritative. Then repair the major activation paths and re-run a blind rationale/activation audit against new frozen hashes.
