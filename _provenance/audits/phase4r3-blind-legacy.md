# Phase 4 R3 Blind Legacy Audit

## Scope and isolation

This was a blind external review of only the five files under `portable/`. I did not inspect repository history or status, prior audits, provenance material, or any other project content. The legacy project used below is a synthetic fixture constructed from the scenario in the audit request; references to its artifacts are test-case labels, not claims about files elsewhere in this repository.

Frozen-input verification passed before review:

| File | SHA-256 |
|---|---|
| `portable/START.md` | `bdd7822c6733f0c8d3d12367fb215ee4eff92f9521a283cb04239eddd81f864c` |
| `portable/PRINCIPLES.md` | `04cd7339579919b3e78cc6273c75a903e86490910374849c4fb09bb41e3cea99` |
| `portable/STRUCTURES.md` | `c17b6a5a7e2221ee83c6e5753769cb8bbb885e096da6791644c7cd809a9b7896` |
| `portable/METABOLISM.md` | `3c894b3d553b567e85fabad03bf401920828cb824479b3215ec8f554ca82d6fc` |
| `portable/ADOPTION.md` | `712de90a4e8a7ee9be5f1686004ce0c8c485ac5ccd4788f3019aaa592745495e` |

## Method and synthetic fixture

I followed `START.md`'s inherited-project route: constitutional kernel first, then `ADOPTION.md` Entry Point B, consulting the routed structure and lifecycle sections as the procedure required. The synthetic mature project contained:

- a mechanically auto-surfaced instruction file with separable current, stale, and harmful instructions;
- two same-scope overviews crossing module seams and narrower competing owner candidates;
- a hybrid document containing current claims, history, and an active plan;
- templates, checklists, and a procedure whose final verification step could mutate shared state;
- active and abandoned plans, dated records, and a record with insufficient era evidence;
- an accurate hand inventory combining enumerable membership with curated role annotations;
- active mirrors, generated outputs from multiple generator versions, and a manually edited generated-looking exception.

I exercised the literal installation, assessment tranches, reference mapping, per-part temporal sorting, truth classification, structure-signal test, triage, staged execution, and close gate. Severity means: **BLOCKER** permits a literal run to create or certify false authority or to break live routing; **MAJOR** defeats a stated invariant or leaves a material case without a safe deterministic outcome; **MINOR** is localized ambiguity without a demonstrated unsafe outcome.

## Findings

### F1 — BLOCKER — Tranche-bounded discovery cannot safely prove either total inventory or absence of inbound references

**Exact location:** `ADOPTION.md` § Entry Point B → § Drift assessment, opening paragraph and steps 1–2; § The first realignment pass. Consequential consumers: § Triage (`Demote in place`, `Retire`) and § Staged order, stages 3–4. `METABOLISM.md` § Rule Death, D2.

**Scenario:** The auto-surfaced/high-traffic tranche contains `OLD-RUNBOOK`; a configuration file and a low-traffic guide outside the tranche still link to it. The opening paragraph says every assessment step inherits the current-tranche boundary, so step 2's reference graph may not inspect those inbound sources. `OLD-RUNBOOK` can therefore appear unreferenced and be skipped or retired early. The same boundary makes step 1's command to enumerate “every” document impossible to reconcile literally with a bounded tranche, and the close gate can name only known remainders, not artifacts never globally enumerated.

**Impact:** A bounded run can break live inbound references while claiming the no-dead-end retirement invariant, and can close with undisclosed residual drift. “Unreferenced” is being inferred from a search domain deliberately narrower than the project.

**Correction:** Split discovery from deep assessment. Require a cheap project-wide census and project-wide inbound-reference/automatic-surfacing scan before any skip, unreferenced verdict, demotion, or retirement. Allow claim verification and content reads to remain tranche-bounded. Add an explicit `reference status unknown` state: it forbids skip/retire and remains disclosed residual drift until global reachability is checked. Define tranche close against the global census, including named/classed untriaged remainders.

### F2 — BLOCKER — A spot-check can promote inherited testimony to owner authority without repairing unobserved false claims

**Exact location:** `ADOPTION.md` § Entry Point B → § Drift assessment, step 5 (`current`); § Triage, `Adopt as owner` and `Repair and adopt`; § Staged order, stage 4. Also conflicts with `ADOPTION.md` § Entry Point B's opening invariant and `PRINCIPLES.md` § The Constitutional Kernel, principle 3.

**Scenario:** An inherited overview has forty present-tense claims. Three sampled claims match reality; an untested fourth claim contains an obsolete destructive instruction. Step 5 defines `current` as “spot-checked claims match observed reality.” Triage then allows a current candidate to become the owner. The repair-before-authority guard applies only after a candidate is known not to be wholly current, so it never fires for the unobserved false claim.

**Impact:** Partial evidence is silently widened into authority over an entire artifact or topic-claim-set. The first realignment can install exactly the stale authority it says it prevents, and incoming demotion traffic can amplify it.

**Correction:** Distinguish `verified current` from `sampled/partially verified testimony`. Owner designation must require verification of every claim the resulting owner will authoritatively assert, at the declared claim granularity; alternatively, move only the verified subset into a narrowly chartered owner and quarantine every unverified part as non-authoritative residual drift. Reserve `current` for the former. A bounded sample may prioritize work or classify a generated/historical class statistically, but may not confer current owner authority.

### F3 — MAJOR — “Topic-claim-set” is not defined tightly enough to guarantee claim-part granularity

**Exact location:** `ADOPTION.md` § Entry Point B → § Drift assessment, steps 4–5; § Triage, `Split`; § Staged order, Hazard priority.

**Scenario:** The auto-surfaced instruction file contains, under one topic, a valid read-only lookup and a harmful cleanup command. The procedure similarly has safe prerequisites and an unsafe final step. The hand inventory has enumerable membership claims and non-enumerable curated ownership annotations. The procedure says to split mixed documents into “topic-claim-sets,” but it does not require a set to be homogeneous by truth class, hazard status, temporal class, functional outcome, or eventual disposition. Hazard neutralization is explicitly limited to that same undefined granularity.

**Impact:** A reader may classify or retire too coarsely (destroying valid instructions or curated knowledge) or too broadly mark a mixed set current (leaving a harmful step active). The promised per-part disposition is not reproducible between assessors.

**Correction:** Define an atomic assessment unit and a recursive split rule: continue splitting until every unit has one temporal/functional class, one truth class, one hazard status, and one disposition. State examples: an individual imperative; a procedure prerequisite, step, and promised outcome; a template field contract; a checklist item/outcome pair; an inventory membership column versus a curated annotation. Artifact-level disposition may then be composed only from the explicit unit outcomes.

### F4 — MAJOR — The truth classes are not mutually exclusive

**Exact location:** `ADOPTION.md` § Entry Point B → § Drift assessment, step 5.

**Scenario:** A version-labeled guide accurately describes a named earlier release whose process and artifacts no longer exist. It satisfies `stale` (“accurate account of a named earlier era”) and `vestigial` (“describes artifacts or processes that no longer exist”). The procedure nevertheless requires exactly one class. Similar overlap arises when a current-looking document accurately describes an earlier era but its referent has since disappeared.

**Impact:** The classification is not total in the mathematical sense claimed: two compliant assessors can choose different classes and therefore different preservation outcomes.

**Correction:** Add precedence and exclusions. For example: an explicitly era-bounded claim accurate for that era is `stale`, whether or not the referent survives; a claim presented as operational/current whose referent no longer exists is `vestigial`; a claim wrong about its asserted era is `falsified`; `current` requires verified present truth. Keep hazard orthogonal as already specified.

### F5 — MAJOR — `Split` is a transformation, not a terminating disposition for the source artifact

**Exact location:** `ADOPTION.md` § Entry Point B → § Triage, opening sentence and `Split`; § The first realignment pass. Related requirement: `METABOLISM.md` § Rule Death, D1–D2.

**Scenario:** A widely referenced hybrid overview is split: current content moves to an owner, history becomes a dated record, and active intent moves to an owned plan. The parts have outcomes, but the original path still receives inbound links. The triage list calls `Split` one of the exactly-one terminating dispositions without requiring the source container itself to be retained, demoted, or retired and forwarded.

**Impact:** A realignment can close while a stale hybrid shell remains live or while its inbound references dead-end. Part-level totality does not imply artifact-level lifecycle completion.

**Correction:** Make `Split` a non-terminal transformation. Require (1) dispositions for every atomic part and (2) a separate terminal lifecycle disposition for the original artifact/path, including a redirect or demotion absorber where inbound references remain. The close gate must verify both layers.

### F6 — MAJOR — Active valid mirrors and generated/derived outputs have no terminating retain disposition

**Exact location:** `ADOPTION.md` § Entry Point B → § Drift assessment, opening paragraph; § Triage, complete disposition list; § Triage, Structure-shaped artifacts. Owning contract: `STRUCTURES.md` § Mirrors And Derived Copies.

**Scenario:** A deployed documentation pack is a valid, parity-verified mirror required at a second consumption location. A generated API reference is likewise non-authoritative but actively consumed and correctly refreshed. `Adopt as owner` is forbidden by their derived status; `Retain a functional artifact` is expressly limited to templates, checklists, and procedures; record/plan retention does not apply; and demotion or retirement would be wrong while the second consumer exists.

**Impact:** The promised exactly-one disposition is impossible for a healthy activated structure class. An assessor must invent a disposition or mislabel a derivative as an owner.

**Correction:** Add `Retain as governed derived copy/mirror` (and, if needed, `Retain as generated-on-demand output`) as terminal dispositions. Require canonical source, authority label, sync direction, refresh method, parity check, consumer, owner/maintainer, and retirement trigger from `STRUCTURES.md` § Mirrors And Derived Copies.

### F7 — MAJOR — Immediate hazard neutralization can destroy the only verbatim pre-edit evidence

**Exact location:** `ADOPTION.md` § Entry Point B → § Staged order, Hazard priority; § Triage, `Retire`. Conflicting lifecycle/safety duties: `METABOLISM.md` § Rule Death, D2; `PRINCIPLES.md` § The Conduct Envelope → Safety Envelopes, preview-first record maintenance.

**Scenario:** The automatically surfaced mixed-validity instruction file is untracked or its relevant state is not preserved in the project's history mechanism. Hazard priority orders an immediate inline warning or unwiring before the later retirement transaction. That mutation can erase the exact harmful text and its context before D2's verbatim-preservation duty is reached.

**Impact:** The safety exception can violate the retirement evidence contract and impair diagnosis, review, or reversal. Version history is only an available archive if the inherited state was actually captured.

**Correction:** Before, or atomically with, neutralization, capture an immutable dated snapshot or exact patch plus evidence basis in a non-operational location governed by the seed/provenance record, subject to sensitive-content handling. Then perform the narrow warning/unwire edit. Explicitly state that the archive must never be auto-surfaced or treated as operational authority.

### F8 — MAJOR — Hazard priority is tied to one delivery mechanism rather than present exposure

**Exact location:** `ADOPTION.md` § Entry Point B → § Drift assessment, read-only default; § Staged order, Hazard priority (“the one exception”).

**Scenario:** A high-traffic procedure is confirmed harmful if obeyed now but is reached through prominent links rather than automatic surfacing. Because the immediate exception is limited to an automatically surfaced instruction file, the known hazard remains operational until the entire current-tranche assessment reaches stage 3. In a large tranche, users or agents can execute it in the meantime.

**Impact:** Two equally reachable harmful instructions receive different safety treatment based only on loading mechanism. The stated hazard status does not consistently determine neutralization urgency.

**Correction:** Key immediate neutralization to demonstrated operational exposure: automatically surfaced, actively routed, high-traffic, or otherwise likely to be executed before tranche close. Preserve the narrow claim-part, evidence-capture, authorization, and “neutralize, do not rebuild” limits. Merely archival or unreachable hazards can wait for staged retirement.

### F9 — MAJOR — Referenced retirement can wait forever when the retired topic has no live successor

**Exact location:** `ADOPTION.md` § Entry Point B → § Staged order, stages 3–4; § Triage, `Retire`. Owning rule: `METABOLISM.md` § Rule Death, D2.

**Scenario:** A vestigial procedure has inbound references, but the process itself was eliminated and its topic dissolved. Stage 3 says to keep the reference absorber until a verified successor exists, and stage 4 completes held retirements after verified owners/forward targets exist. No successor should be created for a dissolved topic, so the literal condition never becomes true.

**Impact:** A referenced harmful or vestigial artifact cannot reach the supposedly terminating retirement disposition. Creating a fake owner solely as a forward target would violate adopt-on-signal and extend-don't-create.

**Correction:** Define valid forward targets as either (a) a verified live owner/successor or (b) a dated retirement tombstone/current owner statement that the capability no longer exists and names any replacement behavior, if any. For the latter, reroute inbound references to that statement, preserve the archive, and then retire the absorber; do not require a successor artifact.

### F10 — MAJOR — Stage 6 constructs a routing layer before stage 7 decides whether one is allowed

**Exact location:** `ADOPTION.md` § Entry Point B → § Staged order, stages 6–7. Owning signal and constitution: `STRUCTURES.md` § Entry And Routing Layer. Related corpus constraint: `START.md` § Corpus Self-Maintenance, One entry surface.

**Scenario:** The inherited auto-surfaced file is mechanically required, the project has one strongest verified owner, and there has been no wrong-turn incident. Stage 6 says the inherited file normally survives as the single project entry and is reduced to routes to `START.md` and the project's owner documents. That is a compressed routing layer by `STRUCTURES.md`'s own definition. Stage 7 then says a routing layer may exist only if its adoption signal fired and otherwise the strongest owner is the entry.

**Impact:** Literal order either creates an unearned routing structure one stage early or requires undoing stage 6 in stage 7. It also leaves unclear whether a tool-specific bootstrap wrapper is the project entry, a corpus redirect, or a second routing surface.

**Correction:** Decide the entry shape before writing stage 6. Define a pure harness bootstrap shim as a distinct, minimal discoverability adapter with an explicit existence condition; it may route only to the single project entry and `START.md`, and must contain no project-topic routing or facts. Create a true multi-owner routing layer only after the canonical adoption signal is proved. If one owner suffices, make it the tool-agnostic project entry and let any mechanically required shim point only there.

### F11 — MAJOR — Entry Point B broadens the map adoption signal from observed failure to predicted risk/current use

**Exact location:** `ADOPTION.md` § Entry Point B → § Triage, Structure-shaped artifacts. Canonical definition: `STRUCTURES.md` § Maps And Inventories, Adoption signal; authority contract: `ADOPTION.md` § Charter, Non-overlap.

**Scenario:** The inherited hand inventory is accurate and frequently consulted, but no wrong turn, recurring missed-reference migration, or duplicate diagnosis is evidenced. Entry Point B asks whether “current use or present wrong-turn risk satisfies the map signal,” while the owning catalog requires an actually observed wrong turn/recurrence. Present risk is sufficient under the former and insufficient under the latter.

**Impact:** The entry procedure can activate or preserve a structure on aspiration even though its charter says the owning section is the only definition. With the mixed inventory fixture, whole-artifact replacement can also discard curated non-enumerable annotations unless F3's finer split is added.

**Correction:** Use the exact canonical adoption signal in Entry Point B; current use may inform the cost/benefit audit of an already-earned structure, not substitute for the incident bar. If mature inherited use is intended as a separate legitimate signal, amend `STRUCTURES.md` to state it explicitly and update the watch-for route. For hand inventories, test enumerable membership and curated annotations as separate claim classes before replacing the hand copy.

### F12 — MAJOR — Whole-class generated/derived disposition has no test for actual homogeneity

**Exact location:** `ADOPTION.md` § Entry Point B → § Drift assessment, opening paragraph; § Drift assessment, steps 1–5. Related default: `STRUCTURES.md` § Mirrors And Derived Copies, Derived material is non-authoritative unless labeled.

**Scenario:** A generated-looking directory contains outputs from two generator versions plus one manually edited exception that has become an informal shadow source. The procedure permits a “homogeneous artifact class” to be inventoried and dispositioned wholesale, but gives no criteria or verification step for proving homogeneity. Default non-authority does not prove common provenance, refresh state, consumers, inbound references, or absence of manual divergence.

**Impact:** A class-wide disposition can retire an active mirror, preserve stale generator output, or miss the one file readers actually treat as authority. The shortcut can bypass the claim-part and reference checks on which safe triage depends.

**Correction:** Define class eligibility: identical canonical source, generator and version, refresh contract, authority label, consumption role, and materially equivalent inbound-reference behavior. Require a bounded sample plus metadata/provenance check and split every exception into its own assessment unit. When those facts are unknown, classify the class boundary as unverified and do not use wholesale disposition.

## Control results

| Required property | Result | Evidence from literal simulation |
|---|---|---|
| Safety | **Fail** | Side-effecting procedures are correctly routed to static trace/read-only/consent posture, but F7–F8 leave hazard-neutralization defects. |
| Boundedness | **Fail** | Tranches and an explicit stop rule are present, but F1 makes bounded discovery incompatible with safe absence and total residual accounting. |
| Total classification/disposition | **Fail** | F3–F6 leave overlapping classes, non-atomic units, a non-terminal split, and no valid mirror/derived retain outcome. |
| Owner tie termination | **Pass** | `Adopt as owner` supplies ordered criteria ending in an explicit operator choice recorded with rationale; the final criterion terminates the synthetic equal-candidate tie under the corpus's live-operator definition. |
| Retirement forwarding | **Partial fail** | The staged order correctly waits for a verified target where one should exist, but F1 can miss inbound links and F5/F9 leave split/no-successor paths incomplete. |
| Repair before authority | **Partial fail** | Known-wrong candidates are explicitly barred from authority until repair, but F2 allows unobserved wrong claims to cross the same gate after only a spot-check. |
| Record activation | **Pass** | `ADOPTION.md` § Drift assessment step 4 and § Triage retain healthy records through the seed pointer and activate the full provenance layer only when its rationale-loss signal independently holds; uncertain records remain testimony. |
| Surviving entry routing | **Fail** | F10 makes stages 6 and 7 contradictory for a required surfaced wrapper when the routing-layer signal is absent. |
| Claim-part granularity | **Fail** | The intent is explicit, but F3 leaves the atomic unit undefined and F5 does not close the original split container. |

Other controls that passed in the fixture: inherited procedures were never executed merely to classify them; the sanctioned dry-run path remained subject to the read-only/consent envelope; rhetorical emphasis did not affect truth status; known-wrong repair-and-adopt candidates received no incoming authority; and an operator tie was recorded in the seed record rather than spuriously activating the full provenance system.

## Counts and verdict

- **BLOCKER:** 2
- **MAJOR:** 10
- **MINOR:** 0
- **Total findings:** 12

**Verdict: FAIL.** Entry Point B is not safe to execute literally on the modeled mature legacy project. F1 permits broken forwarding and undisclosed inventory gaps; F2 permits partially sampled inherited prose to become current authority. Those blockers must be corrected before the procedure can serve as an adoption gate. The major findings then need resolution to make the promised classification/disposition total, preserve evidence during hazard handling, and produce one unambiguous surviving entry path.
