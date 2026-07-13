# Phase 4 R15 Blind Internal-Consistency Audit

## Audit record

- Audit date: 2026-07-13
- Producing actor: delegated Codex audit agent `/root/r15_blind_legacy`
- Track: separate R15 internal-consistency review
- Primary target: repositories maintained or operated by agents
- Declared mode: blind, documentation-only, non-certifying audit
- Read scope: `portable/*.md` only
- Write scope: this audit record only
- Excluded from review: all `_provenance/**` content, prior reports, repository implementation, and external sources
- Verification depth: complete portable-packet review; heading and route-target inventory; definition, state-machine, activation, lifecycle, and contradiction-pair cross-checks; exact pre/post fingerprint verification
- Validations not performed: no host adoption was executed, no external governing instrument was interpreted, no discovery channel was exercised, and no artifact was mutated, retired, staged, committed, or certified
- Certification status: no certification made
- Portable baselines changed: no

## Portable identity before review

| Relative path | SHA-256 |
|---|---|
| `portable/START.md` | `45012fceb5dc686b041f81a5ce56f778b121938c87b499a451e368a66f84b282` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/ADOPTION.md` | `b3b743ff155639b661a0e8853d83a2a79f15a194d354a0fa2f7b6c18d3b6b43a` |

Combined identity before review: `6c8c9b62b19127e4cdcdd2ae430132197b8d06dded7bd9fbab742a8e959125d2`.

The combined identity is SHA-256 over the sorted UTF-8 manifest whose records are exactly `<relative-path>\t<sha>\n`.

## Severity counts

| Severity | Count |
|---|---:|
| Critical | 0 |
| Blocker | 0 |
| Major | 0 |
| Minor | 0 |

Severity meanings used for this track:

- Critical: an internal contradiction permits unauthorized authority, false certification, destructive loss, or systemic unsafe reliance in the primary target.
- Blocker: required in-scope execution has no truthful terminating path, or mutually exclusive requirements prevent compliance.
- Major: a material contradiction, broken route, state leak, or ownership/lifecycle mismatch can predictably cause wrong action.
- Minor: a bounded ambiguity, terminology drift, or local route defect impairs execution without defeating the governing outcome.

## Findings

- Critical findings: none.
- Blocker findings: none.
- Major findings: none.
- Minor findings: none.

The remainder of this record states the affirmative cross-check basis for those explicit zeros.

## Charter and route integrity

The five charters partition responsibility without a competing owner:

| File | Owned surface | Non-overlap result |
|---|---|---|
| `START.md` | Corpus entry, routing integrity, authority overview, current-applicability contract, and corpus self-maintenance | Does not restate sibling-owned conduct, structure constitutions, lifecycle machinery, or adoption sequence. |
| `PRINCIPLES.md` | Actor conduct and epistemics: constitutional kernel plus conditional conduct envelope | Does not decide structure eligibility, lifecycle, entry sequence, or corpus routes. |
| `STRUCTURES.md` | Artifact-class catalog and the two indexed cross-cutting contracts | Does not become an adoption narrative, conduct constitution, lifecycle manual, or entry map. |
| `METABOLISM.md` | Rule/mechanism birth, audit, death, and refusal to add process | Defers class-specific signals and constitutions to `STRUCTURES.md`. |
| `ADOPTION.md` | One-time Entry A and Entry B sequencing | Indexes owning rules instead of redefining them. |

Cross-file section routes resolve to existing headings. The routed top-level targets are:

- `START.md`: Charter, Authority, Reading Order, What Applies To You Today, Corpus Self-Maintenance.
- `PRINCIPLES.md`: Charter, The Constitutional Kernel, The Conduct Envelope.
- `STRUCTURES.md`: How Structures Earn Their Existence, Owner Documents, Document Content Standards, Entry And Routing Layer, Maps And Inventories, Freshness Machinery, Provenance And Decision Records, Mirrors And Derived Copies, Executable Guards, The Propagation Loop.
- `METABOLISM.md`: Rule Birth, Rule Audit, Rule Death, When Not To Add Process, Self-Application.
- `ADOPTION.md`: Entry Point A: Greenfield, Entry Point B: Existing Project, Traps In Both Directions.

The `START.md` task table routes each operational question to the owning section and does not promote the route into substantive authority. Sibling charters agree that specific structure rules govern their structures and that `START.md` owns only its narrow routing/self-maintenance contract.

## Definition consistency

| Term or relation | Cross-file result |
|---|---|
| Drift | Defined as divergence between maintained assertions and observed reality; audits, realignment, and retirement all use that meaning. |
| Operator, owner, steward, reviewer | Roles stay distinct by function, may coincide only when allowed, and are bound to host authority rather than invented by the corpus. |
| Threshold | Host-declared, observable, and bound before predicates fire; undefined predicates escalate rather than silently activating or waiving a duty. |
| Maintained artifact/document | A maintained host document is the documentary subset of maintained host artifacts; document and non-document defaults are consistently distinguished. |
| History mechanism | Preserves host-required provenance but is not automatically certification. |
| Certification event | Grants exact reviewed state normative standing in a declared scope; never makes descriptive claims true. |
| Structure | Artifact class plus maintenance contract; Document Content Standards and The Propagation Loop remain cross-cutting contracts, not fabricated artifact classes. |
| Owner relation and canonical source | Ownership routes reading, decision, and update; canonical designation controls duplicated facts; neither is evidence that a descriptive claim is true. |
| Current state, history, and plans | Current owners state present truth, dated records hold rationale/history, and labeled plans hold unbuilt intent. No layer is permitted to borrow another's temporal semantics. |
| Entry Point B `stale` | Explicitly era-bounded and accurate for that era; wrong present-tense operational claims without an era boundary are `falsified`, avoiding collision with looser suspected-freshness usage elsewhere. |

No term is assigned incompatible normative force in another file.

## Applicability state and temporary-marker consistency

The canonical catalog-state vocabulary is identical where enumerated:

1. `not eligible`
2. `eligible — decision pending`
3. `declined — local response`
4. `adopted — activation pending`
5. `active`
6. `retiring`
7. `retired/superseded`

The state machine is coherent:

- Absence of the exact signal, absent a recorded governing override, yields `not eligible`.
- A proved signal creates eligibility, not adoption.
- Missing gate evidence or authority yields `eligible — decision pending` with accountable role, evidence awaited, bound, and guaranteed trigger.
- A negative gate produces `declined — local response`; the response addresses the immediate need without claiming the attached constitution.
- A positive gate with unfinished installation or migration produces `adopted — activation pending`; the prior safe home/fallback remains authoritative.
- Verified installation, member/route verification, and atomic cutover produce `active` and start standing duties.
- Authorized retirement first produces `retiring`; completion of D2 produces `retired/superseded` with a forward route or explicit absence resolution.

Earlier and narrower clauses use their own `condition absent` or `in force` result, scope, owner/home, trigger, and effective event. A parent catalog row controls only its attached constitution and cannot suppress or activate an independent clause by implication.

Entry Point B's `assessment pending` row shell and `unevaluated` clause marker are consistently described as blocking, temporary, and non-status values. They are allowed only while census or deep-assessment evidence is insufficient; each carries an accountable role, evidence awaited, review bound, and guaranteed trigger; neither supports dependent reliance; both must resolve before certification. Final closure explicitly forbids surviving temporary markers.

The current applicability relation remains living current state with explicit mutation authority and links to effective events. Dated adoption/gate records hold rationale and never substitute for it. Missing, stale, or ambiguous applicability blocks only dependent reliance, mutation, or certification while leaving the kernel and independent clauses able to operate.

## Activation classes and adoption-versus-activation

The five activation classes are non-overlapping at the primary-class level and compose correctly with secondary predicates:

| Class | Consistency result |
|---|---|
| Constitutional | Actor conduct/epistemics binds from the first authorized adopting task and does not depend on a host artifact. |
| Artifact-conditional | Exact signal establishes eligibility; separate gate decides adoption; required cutover decides activation. |
| Event-triggered duty | An observable event makes the duty fire once its existence condition holds. |
| Phase/epoch-dependent | Observed state, not a calendar label, controls force and re-evaluation. |
| Risk/scale-conditional | Bound host thresholds control force or gate strength without scheduling a structure by themselves. |

The explicit earlier/narrower set remains independent of parent activation: first-document bootstrap, task-routed reading order, temporal segregation, parked-work resume pointers, derivative authority, governance-artifact certification, executable-guard candidate verification, phase/risk clauses, and Propagation Loop steps 1–2. The portable relation requires each applicable clause to be tracked rather than reconstructed.

Adoption and activation remain distinct throughout:

- A signal never adopts.
- A gate may adopt, decline, or remain pending.
- Adoption may coincide atomically with activation only when no installation or migration is required.
- Otherwise the exact intermediate state is `adopted — activation pending`.
- Standing attached duties begin only at verified activation.
- Artifact-class structures receive pre-existing-member retrofit inventory, baseline, and first audit trigger at adoption; cross-cutting contracts receive their activation record and baseline at activation without invented members or container artifacts.
- Failed activation retains the prior safe path and a blocking recovery disposition rather than borrowing `active` status.

Owner selection during Entry Point B and first-document duties do not silently activate the full Owner Documents topology. Candidate verification does not silently activate Executable Guards. Derived-authority and governance-certification duties do not silently activate Mirrors. Propagation's constitutional members and steps 1–2 do not silently activate steps 3–6.

## Authority, descriptive truth, and certification

The epistemic and normative axes agree across all five files:

- Descriptive truth follows current, direct, verifiable evidence.
- Normative permission and obligation follow applicable law and governing requirements, then declared host contracts, charters, ownership, precedence, and valid delegation.
- Evidence cannot confer normative authority; authority cannot make a descriptive recital true.
- Owner designation supplies a maintained route but cannot prove the routed claim.
- Certification grants reviewed state standing for reliance but cannot transform testimony into truth.
- A commit, save, version, publication, or history capture is certification only if the host explicitly maps that event to approval.
- Host certification of a local copy neither creates nor extinguishes an externally authoritative instrument.
- Unknown descriptive evidence blocks only the dependent action; disputed or unknown governing force blocks affected mutation and certification until authority resolves it or validly narrows scope.
- Generic guidance is subordinate to host-owned policy but cannot outrank higher governing authority.

The selected five-file candidate has only the expressly enumerated transaction-scoped bootstrap force before certification. That exception is repeated consistently in authority, adoption, and governance-artifact handling and does not grant general pre-certification standing.

## Bootstrap-control-set consistency

The bootstrap control set has the same bounded membership and effect wherever used:

- the five imported portable files;
- the exact seed/adoption-record channel;
- the canonical current applicability view; and
- minimum fact-free landing/discovery adapters required to reach them.

Required control content in that set does not itself fire host-project catalog signals. Operational project-topic content added to a bootstrap surface exits the exemption and fires every relevant signal. The fixed applicability relation is neither a general map/inventory nor a required sixth portable file. The seed channel is expressly exempt from the new-document presumption because bootstrap duties require a durable record home.

Entry A and Entry B differ without conflict:

- Entry A wires the fact-free landing adapter during installation and later performs an exact reviewed/certified first-owner cutover.
- Entry B declares the provisional route but keeps it operator-held during assessment, deferring the public write until verified entry reconciliation.
- After cutover, the surviving project entry routes to `START.md`, the current applicability relation, and the active seed/record contract or verified successor.
- Failed review or cutover retains the prior bootstrap/operator-held route and records a blocker.

The five corpus files neither select Entry Point B nor make unrelated host structures eligible merely by existing.

## Local-entry branch consistency

The inactive-routing exception is narrow and matches in `STRUCTURES.md` and `ADOPTION.md`:

- One verified owner is its own project entry; no routing layer is needed.
- Several verified owners may use one verified existing landing surface or a minimal fact-free relation when the routing signal is absent (`not eligible`) or the gate declines (`declined — local response`).
- The local relation routes only to verified owners and `START.md`, copies no owner substance, declares negative scope and non-activation, and records accountable owner, exact targets, update/review trigger, reconsideration/removal trigger, cold-start evidence, and inclusion in the exact reviewed transition set.
- The local response does not claim the Entry And Routing Layer constitution and does not become a second factual owner.
- A decision-pending or activation-pending row blocks entry reconciliation.
- If no minimal route can expose every required owner without copied substance, parallel authority, or unowned upkeep, entry reconciliation and certification remain blocked.
- A mechanically required bootstrap file may survive only as a fact-free shim to the surviving entry and `START.md`.

Thus the corpus neither requires a premature routing layer nor permits a multi-owner scope to certify with an unsafe or partial entry.

## Rule and structure lifecycle consistency

- Host-born rules and amendments use Rule Birth's evidence, proportional strength, smallest sufficient artifact, complete crystallization, discoverability, record, and exit requirements.
- Whole structures and cross-cutting contracts use their exact `STRUCTURES.md` signal and separate adoption gate; Rule Birth does not replace those gates.
- Every non-kernel rule/mechanism is cost-audited. A higher governing obligation can require the outcome while still allowing replacement of an expensive mechanism.
- Kernel friction bypasses the ordinary audit ledger and reaches deliberate constitutional amendment through D2 under host constitutional authority.
- Audits carry production caveats; delegated outputs add actor, contract, scope, verification-depth, omitted-validation, and reliance fields.
- Demotion D1 applies while a governed unit still serves readers or absorbs references. Fully superseded unreferenced units may proceed directly to D2.
- D2 records authority, scope, date, reason, evidence, references, forward resolution, and retention-governed disposition.
- Cause-based retirement receives a conditional do-not-reintroduce record rather than an absolute prohibition.
- Current applicability moves through `retiring` to `retired/superseded` in step with D2 and preserves the owner/fallback/absorber until the transaction completes.
- Corpus self-application uses the same lifecycle, including host-policy supersession and the scoped kernel exception.

No lifecycle route silently deletes authority, fabricates a successor, or treats retention as universally archival.

## Propagation consistency

The propagation layers compose without premature activation:

- Kernel surgical upkeep and honest close-out bind from the first task.
- The first maintained host artifact outside the bootstrap set makes The Propagation Loop eligible, not active.
- Steps 1–2 keep their own narrower existence conditions and may operate before full activation.
- Active standing steps 3–6 cover coupled-set co-update, evidence/canonical ordering, an explicit completion gate, and scheduled reconciliation.
- Completion states are exact: `updated`; `unaffected` with reason; or `affected/deferred` with owner, bound, guaranteed trigger, and blocking status.
- Owner/canonical lag is always blocking; lower-authority lag is nonblocking only under a declared host gate with every required field.
- An inactive loop does not erase the constitutional close-out duty: narrow repair, honest status, and the smallest sufficient local response remain available.
- Dedicated realignment is separately scoped and cannot become license for unrelated feature work.
- Maps, routes, mirrors, records, and discovery surfaces enter propagation only when maintained and in scope; derived layers never become the sole updated source.

The audit clock and realignment cadence use bounded project evidence, record the next trigger before closure, and treat overdue status as an audit trigger rather than importing another project's schedule.

## Hazard, reference, and retirement consistency

- Entry Point B assessment is read-only by default.
- Independently necessary diagnostic perturbation requires scoped authorization, effect/restoration or retention plan, and stop rules.
- Immediate hazard quarantine is the sole construction-order exception and neutralizes exposure without rebuilding the adopted state.
- Shared or unexplained overlapping work remains preserved; a non-overlapping block is preferred, and touching contested bytes requires named emergency authority and preservation duties.
- A confirmed harmful unit is isolated at the smallest atomic scope; a whole artifact is unwired only when the hazard cannot otherwise be avoided.
- Global census plus inbound-reference/discovery scan precedes every skip, `unreferenced` verdict, demotion, or retirement. Unknown reference status blocks destructive disposition.
- Referenced non-viable units are neutralized/demoted after verified forward resolution, retain an absorber while references survive, and enter D2 only after references reach zero or authority requires the absorber's continued lifecycle.
- An already unreferenced non-viable unit may enter D2 directly.
- Repairable selected owner candidates cannot be retired while repair is pending.
- Forward resolution may be a verified successor, verified current absence, or deliberate reference removal; no owner is fabricated.
- Preservation, restricted escrow, redaction, or destruction follows governing retention, privacy, security, intellectual-property, erasure, and legal-hold authority.

Hazard containment therefore does not waive scope, ownership, history, reference, or retention controls.

## Contradiction-pair matrix

| Potential contradiction pair | Resolution in the packet |
|---|---|
| Portable presence vs active authority | Presence is an inert candidate; authorized selection grants only enumerated transaction duties; certification grants baseline standing. |
| Evidence vs normative authority | Maintained as independent axes everywhere. |
| Certification vs descriptive truth | Certification authorizes reliance on an exact state but never proves its claims. |
| History capture vs certification | Capture is approval only under an explicit host mapping. |
| Signal vs adoption | Signal establishes eligibility only. |
| Adoption vs activation | Atomic only when no migration is needed; otherwise `adopted — activation pending` until verified cutover. |
| Parent row vs earlier/narrower clause | Separately recorded; neither borrows the other's force. |
| Temporary marker vs catalog/clause status | `assessment pending` and `unevaluated` are blocking non-status markers and cannot survive certification. |
| Applicability view vs dated rationale | Living current relation and immutable dated decision evidence remain separate. |
| Bootstrap exemption vs operational project content | Only required fact-free control content is exempt; project-topic content fires ordinary signals. |
| Fixed applicability relation vs map structure | Explicitly excluded from map eligibility evidence. |
| Required seed channel vs extend-don't-create | Seed receives a narrow explicit bootstrap exemption and graduation/retirement contract. |
| One owner vs routing layer | One owner is its own entry; routing is not activated. |
| Several owners vs automatic routing | Multiple owners alone are insufficient; the exact signal and gate still control. |
| Minimal local entry vs active routing | Fact-free, negatively scoped, explicitly non-active, and permitted only for `not eligible` or declined cases. |
| Owner designation vs truth | Owner routes maintenance; evidence decides truth. |
| Current owner vs dated record | Current state and historical rationale remain temporally segregated with forward routes. |
| Canonical source vs derivative | Derivative is subordinate even before the Mirrors structure activates. |
| Tool/path knowledge vs permission | Capability and locators confer no authority. |
| Prose boundary vs enforcement | Assurance must be real and disclosed; advisory gaps cannot be called enforced. |
| Global census vs proportional deep review | Census supplies coverage/reference denominator; bounded tranches control content depth without promoting unsampled truth. |
| `stale` vs `falsified` in Entry B | Era-bounded accuracy is stale; wrong unbounded current assertion is falsified. |
| Read-only assessment vs hazard action | Two scoped exceptions are explicit; hazard action contains rather than reconstructs. |
| Unknown references vs retirement | Unknown status blocks destruction. |
| Demotion vs deletion | Demotion absorbs live references; D2 handles final authority and disposition. |
| Retention vs universal preservation | Governing regime may require preservation, restriction, redaction, or destruction. |
| Inactive Propagation Loop vs close-out duty | Constitutional surgical editing and honest close-out remain active without claiming steps 3–6. |
| Kernel audit exemption vs amendability | Kernel bypasses ordinary cost retirement but remains deliberately amendable through D2. |
| Generic guidance vs host policy vs higher authority | Host owner outranks generic guidance; neither outranks applicable governing authority. |

No pair leaves both incompatible propositions operative in the same scope and state.

## Reliance limits

This audit supports internal consistency of the exact portable identity above. It does not prove that a particular host has complete evidence, valid authority, correctly bound thresholds, safe controls, complete reference coverage, a working discovery channel, or an authorized certification event. Those are external host facts and must be established during adoption and operation.

## Portable identity after review

| Relative path | SHA-256 |
|---|---|
| `portable/START.md` | `45012fceb5dc686b041f81a5ce56f778b121938c87b499a451e368a66f84b282` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/ADOPTION.md` | `b3b743ff155639b661a0e8853d83a2a79f15a194d354a0fa2f7b6c18d3b6b43a` |

Combined identity after review: `6c8c9b62b19127e4cdcdd2ae430132197b8d06dded7bd9fbab742a8e959125d2`.

The portable identity is unchanged. This audit wrote only this record and made no stage, commit, or certification action.
