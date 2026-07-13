# ADOPTION.md — Two Entry Points, One Discipline

## Charter

**Role.** The path from this corpus into a real project: what binds immediately, what waits for an adoption signal, and how to enter a project whose documentation already exists and may already have drifted.

**Audience.** Agents and maintainers making the first pass of adopting this corpus in a specific project.

**This file is not** a statement of the rules (PRINCIPLES.md owns conduct; STRUCTURES.md owns structures), not a structure catalog, not a rule-lifecycle manual (METABOLISM.md owns birth, audit, and death), and not the corpus entry map (START.md). It is an entry procedure: execute it once per project, and re-open it only to re-assess adoption state.

**Maintenance class: living.** Update triggers: STRUCTURES.md adds, renames, or retires a structure section (the watch-for table below must track its sections one-for-one); an adoption run in a real project exposes a missing step, a wrong ordering, or a trap this file does not name.

**Non-overlap.** Full adoption signals, attached constitutions, decay modes, and retirement signals live with each structure in STRUCTURES.md — the table here is an index into them, never a second definition. The retirement transaction is defined once, in METABOLISM.md § Rule Death; this file routes to it.

**Choosing an entry point.** The test is keyed to the project, never to the reader: Entry Point A applies when no project-authored documentation predates the project's adoption of this corpus; if any project-authored documentation, map, or agent instruction file does — however abandoned — the project is at Entry Point B, no matter how young the code is. The five corpus files themselves are not pre-existing documentation and never trigger Entry Point B. Adoption runs once per project: after the chosen entry closes, later-arriving agents enter through START.md § What Applies To You Today, never through this file. Both paths enforce the same invariant: structure matches the signals actually present in this project; the paths differ only in starting state.

## Entry Point A: Greenfield

*Existence condition: no project-authored documentation predates this project's adoption of the corpus. Duty trigger: the first commit.*

### Installation

Adoption has a physical step list; execute it once, at entry:

1. **Copy the five corpus files into the repository.** They live with the project they govern; a corpus outside the repository has no freshness anchor and no discoverability.
2. **Place them under version control.** Their freshness anchor is the project's history from this moment (START.md § Corpus Self-Maintenance) — an uncommitted corpus is undated. Committing is certification (kernel principle 10); an agent working for an authorizing operator commits only with that authorization (PRINCIPLES.md § The Conduct Envelope).
3. **Wire discoverability.** Verify that a fresh work session actually encounters START.md; if your tooling does not surface it, wire arrival explicitly (START.md § Corpus Self-Maintenance).
4. **Record the adoption date** in the seed record (METABOLISM.md § When Not To Add Process).

The same steps apply at Entry Point B, with one difference: step 3 waits for the staged order below, which reconciles inherited entry surfaces first.

### What binds at commit one

The constitutional kernel — PRINCIPLES.md § The Constitutional Kernel — binds in full from the first commit. It governs the agent's own conduct, not artifacts, so it has no adoption step, no setup cost, and no waiting condition. Read it before writing the project's first document; do not restate its rules inside your project's own documents — route to it.

The conditional rules of PRINCIPLES.md § The Conduct Envelope need no adoption step either: each carries its own existence condition and fires when that condition arises — delegating work, for example, can happen on day one.

Nothing else binds yet. Every structure in STRUCTURES.md is dormant until its adoption signal fires.

### What not to create yet

Ordinary documents — a readme, a how-to — are not cataloged structures: write them when the work needs them, and the kernel governs how; the catalog governs only structures with maintenance contracts. This section is about those structures.

Invariant: structure is adopted on an observed signal, never on aspiration (STRUCTURES.md § How Structures Earn Their Existence). In greenfield, each dormant structure's duty trigger is negative: when you feel the urge to build it, check the watch-for table — if the signal has not fired, do not build. Specifically:

- **No routing layer while one document suffices.** A routing layer routes between owner documents; with one document there is nothing to route. An entry map with a single destination can only restate that destination's content, making it a second source of truth that drifts against the first.
- **No freshness anchors you will not bump.** A stamp without declared semantics and a bump trigger asserts a guarantee no process backs. Readers trust it exactly until the first time it is wrong; from then on it converts "freshness unknown" into confident misinformation. Omit the stamp instead.
- **No decision log before the first rationale-loss pain.** A provenance record opened before anyone has needed one accretes indiscriminately — selectivity cannot be calibrated with zero consumers — and buries the first real rationale under ceremonial entries.
- **No maps before the first wrong turn.** A map of a project small enough to read whole duplicates what direct enumeration already provides, and hand-maintained copies of enumerable sets rot from the day they are written.
- **No mirrors before a second consumption location exists.** A derived copy with no second consumer is a sync burden with no payer; the first missed sync makes it silently wrong.
- **No executable guards before a real contract exists to validate.** Automation earns admission only when it validates a real contract without noisy churn (METABOLISM.md § When Not To Add Process).

When a signal seems near but has fired only once, there is a cheaper move than building: record the drift and watch for recurrence — the seed record is its day-one home (METABOLISM.md § When Not To Add Process).

### Watch-for table

The standing greenfield duty is watching, not building. When a signal fires, adopt the structure promptly and with its attached constitution from the named STRUCTURES.md section — structure adopted without its constitution is born drifting. Each section also defines the structure's decay modes and retirement signals; adopt with both in view. Record the structure's creation date at adoption — in its charter line or the seed record (METABOLISM.md § When Not To Add Process): it anchors the decay measurement STRUCTURES.md § How Structures Earn Their Existence requires.

The signal column quotes each structure's adoption signal from its owning STRUCTURES.md section — trimmed only for length, never for meaning; the owning section is the only definition.

| Structure | Adoption signal (quoted from its owning section) |
|---|---|
| STRUCTURES.md § Owner Documents | "A second document exists or is proposed, or the same topic is about to be described in a second home." |
| STRUCTURES.md § Document Content Standards | "The first maintained document exists; each clause below then fires on its own duty trigger." |
| STRUCTURES.md § Entry And Routing Layer | "Owner documents exist, and arriving agents demonstrably take wrong turns or repeatedly ask where to start; or a second entry file is proposed." |
| STRUCTURES.md § Maps And Inventories | "A wrong turn a map would have prevented has actually occurred; a migration class recurs because external identifiers move on their own schedule; the same failure is diagnosed twice." |
| STRUCTURES.md § Freshness Machinery | "A maintained document asserts facts that change on a schedule the document does not control; or a stale fact was found by a reader rather than by a check." |
| STRUCTURES.md § Provenance And Decision Records | "The first rationale-loss pain: a settled decision is relitigated, an odd choice cannot be classified as deliberate or accidental, an expensive diagnosis or consultation is re-purchased." |
| STRUCTURES.md § Mirrors And Derived Copies | "Content must actually be consumed from a second location." |
| STRUCTURES.md § Executable Guards | "A maintained artifact asserts machine-checkable claims; or a manual checklist has demonstrably let a claim class drift; or two counts of the same property disagree." |
| STRUCTURES.md § The Propagation Loop | "The first maintained artifact exists; the loop is then in force, each step firing on its own duty trigger." |

## Entry Point B: Existing Project

*Existence condition: any project-authored documentation, maps, or agent instructions predate this project's adoption of the corpus — the five corpus files themselves never count. Duty trigger: before the corpus is applied as guidance in that project — assessment precedes construction.*

Invariant: inherited documentation is testimony about a past state of the project, not evidence about its present. The failure this entry point prevents: adopting drifted documents as authority, which converts old errors into current instructions and hands them to every future reader.

The kernel binds here exactly as in greenfield — conduct needs no assessment. The conduct envelope likewise fires on its own conditions during the assessment, exactly as in greenfield: delegating the assessment itself triggers delegated-work auditing (PRINCIPLES.md § The Conduct Envelope). Everything structural waits for the assessment below.

### Drift assessment

The assessment is itself a verification task and gets a proportionality budget (PRINCIPLES.md § The Constitutional Kernel, principle 5): smallest sufficient path, explicit stop rule. Work in prioritized tranches — auto-loaded and high-traffic documents first, then what the most-consulted documents reference, then the long tail. Generated, derived, and mirrored classes may be dispositioned wholesale under their default non-authority (STRUCTURES.md § Mirrors And Derived Copies) — inventory the class, not each member. Skip criterion: a document that is unreferenced and belongs to a non-authoritative class may be skipped with a one-line justification. Whatever remains untriaged when the budget is spent is named in the completion gate as disclosed residual drift — never silently left authoritative.

1. **Inventory.** Enumerate every prose document, map, inventory, agent instruction file, checklist, template, and dated record — wherever it lives, however abandoned it looks. A document skipped without a recorded justification keeps its unexamined authority.
2. **Map references and auto-loading.** Per artifact, record what loads or links to it: auto-load mechanisms that surface it to fresh sessions, links from other documents, references from code comments and tool configuration. Triage consumes this graph — the demote/retire split and the hazard-priority rule below both depend on it — and retirement's forwarding duty (METABOLISM.md § Rule Death) cannot be executed without it.
3. **Identify the implied owner.** For each artifact, name the topic it implicitly owns and whether a competing statement of that topic exists anywhere else — another document, code comments, configuration. Collisions found here are the raw material for owner designation in triage.
4. **Pre-sort by temporal class.** Not everything inherited claims to describe the present; sort before testing:
   - **Current-state documents** — claim present truth: go to step 5.
   - **Dated records** — history and rationale: test whether the record is honest about its own date, never whether it matches the present; adopt the healthy ones into the provenance layer — date, index, freeze (STRUCTURES.md § Provenance And Decision Records). Retiring a record for failing to describe today dismantles the provenance layer the corpus exists to protect.
   - **Labeled plans and designs** — unbuilt intent: label them aspirational and keep them out of the current-truth test (the labeled exception, PRINCIPLES.md § The Constitutional Kernel, principle 3).
   - **Templates, checklists, and procedures** — make no present-tense claims: classify by executing them — a procedure that still works when followed is current, whatever its age.
5. **Classify.** Assign each current-state document exactly one class — and where a document is a hybrid, classify per topic-claim-set and derive the document-level disposition from its parts (hybrids are the norm: the catalog itself predicts decay into spec/changelog/guide hybrids):
   - **current** — spot-checked claims match observed reality;
   - **stale** — an accurate account of a named earlier era: era-labelable, potentially worth keeping as reference;
   - **falsified** — wrong even about the era it claims to describe, or harmful if obeyed now;
   - **vestigial** — describes artifacts or processes that no longer exist.
   Standing classification posture: discount emphasis. Rhetorical intensity — capital letters, "critical", "never" — encodes the author's alarm at writing time, not present truth, and emphatic stale text misleads harder than plain stale text because readers weight it higher. Authority flows from classification and verification, never from tone. Heuristic: where era hints exist — dates, version numbers, informal "as of" phrasing — use the era-boundary lens (STRUCTURES.md § Document Content Standards) to place claims before testing them; expect most inherited documents to lack proper labels.
6. **Measure decay where history allows.** Compare each document's last substantive edit against the change history of what it describes; note the time-to-first-stale-fact per artifact class. This is the measured-decay input that calibrates audit cadence and stamp policy (STRUCTURES.md § How Structures Earn Their Existence).

### Triage

Per document — or per part, where step 5 classified per topic-claim-set — exactly one disposition:

- **Adopt as owner.** Classified current, and it wins any competition for its topic: designate it the owner document and canonical source, and give it the charter and maintenance contract it likely lacks (STRUCTURES.md § Owner Documents). When two current documents compete for one topic, break the tie in order: narrower scope wins; then closer anchoring to the stable module boundary (seam) it documents; then the most recently verified. Record the choice and its rationale as a provenance entry. A loser holding unique current content is folded into the owner, then demoted or retired — never labeled "derived", which is false for independently authored content and licenses overwriting its unique claims.
- **Repair and adopt.** No candidate for a topic is wholly current — the normal legacy case: pick the best candidate by the same tie-break, correct its drifted claims during the first realignment pass, then adopt it as owner; demote or fold in the siblings. Consolidating several partial documents into one owner explicitly satisfies METABOLISM.md § When Not To Add Process (N1) — it is the extend-don't-create move, not a violation of it.
- **Split.** A hybrid whose parts classify differently: factor the current portion into an existing owner — or designate it the owner — and demote or retire the remainder per its class.
- **Demote in place.** Stale and still referenced: mark its status and era, banner-route readers to the owner, and leave it where inbound references expect it (METABOLISM.md § Rule Death — demotion precedes retirement).
- **Retire.** Falsified or vestigial — or stale with no inbound references and no era value: run the full structured transaction — forward, date, explain, preserve (METABOLISM.md § Rule Death). Never delete in passing: an unrecorded removal is itself drift, invisible to everyone who still holds a reference.

**Structure-shaped artifacts take one extra test.** Maps, inventories, registries, stamps, guards, and mirrors are additionally tested against their own section's adoption and retirement signals (STRUCTURES.md) before any current/stale verdict is honored. A hand-maintained copy of an enumerable set that happens to be accurate today is still "current but generatable" — regenerate it and retire the hand copy; an accurate structure whose adoption signal never fired here is inherited aspiration, not signal.

### Staged order

**Hazard priority — the one exception to assessment-precedes-construction.** An auto-surfaced instruction file classified stale or falsified is neutralized immediately on classification — banner it, or unwire its auto-loading — without waiting for later stages. Every fresh session it bootstraps while triage runs receives its falsehoods; the reading-posture defenses protect only the operator who has read them. This exception is narrow: neutralize, do not yet rebuild.

1. **Kernel conduct** — immediately, before any assessment.
2. **Assessment** — before any construction; build nothing on unclassified ground.
3. **Retire falsified and vestigial documents** — before adding anything new. New structure built beside standing falsehoods competes with them for authority and inherits the distrust they have earned. Retirement needs no owner to exist first.
4. **Owners and canonical sources** — designate them from the adopt, repair-and-adopt, and split survivors.
5. **Demotions** — after owners, because a demotion banner needs an owner to route to.
6. **Reconcile entry surfaces.** Execute the corpus's adoption-time duties (START.md § Corpus Self-Maintenance): verify what fresh sessions actually load and wire discovery of START.md explicitly; enforce one entry surface — reduce any inherited auto-loaded entry file to a route into the surviving entry (STRUCTURES.md § Entry And Routing Layer).
7. **Routing layer** — only if its own adoption signal has fired (STRUCTURES.md § Entry And Routing Layer); with few owners, the strongest owner is the entry point, and building the layer anyway is the aspiration trap. An entry map over unclassified documents launders drift into authority: it lends the map's apparent freshness to every stale target.

After stage 7 the project is in greenfield steady state: the watch-for table above applies from then on.

### The first realignment pass

The entry ritual: a dedicated pass that executes the triage dispositions end-to-end — including the corrections repair-and-adopt owes — and closes with a completion gate: every inventoried document classified and dispositioned or covered by a recorded skip or tranche boundary, with the untriaged remainder named as disclosed residual drift. Run it as its own scoped task, not as a side effect of feature work; interleaving the two makes both illegible. At scale, run it in the same prioritized tranches as the assessment — auto-loaded and high-traffic documents first — each tranche closing through the same gate. It is the same realignment mechanism the corpus prescribes for accumulated drift (STRUCTURES.md § The Propagation Loop; METABOLISM.md § Rule Audit) — an existing project simply owes one at entry. When it closes, the project has a defensible baseline, and drift after this point is handled by the propagation loop, not by heroic cleanup.

## Traps In Both Directions

Each trap below is one disguise of the same failure: structure justified by something other than an observed signal from this project.

- **Structure as costume.** Adopting structure to feel rigorous. Aspiration-driven structure has no drift to prevent, so its maintenance cost is pure loss — and once neglected, it becomes drift itself. Test: name the observed signal and the incident behind it. If you cannot, you do not have one.
- **Wholesale mechanism import.** Porting another project's mechanisms — including any example mechanism in this corpus. Mechanisms encode the constraints of the project that evolved them; transplanted without those constraints, they enforce the wrong thing with full precision. Port the principle; re-derive the mechanism from your own constraints. Everything mechanism-shaped in this corpus is an illustrative option, never a mandate.
- **Entry map before owners.** A routing layer built before owner documents exist has nothing to route to, so it states facts instead — becoming, on day one, the second source of truth it exists to prevent (STRUCTURES.md § Entry And Routing Layer).
- **Stamps without bump triggers.** A freshness anchor whose semantics and bump trigger are undeclared decays into an unnoticed lie the first time nobody bumps it (STRUCTURES.md § Freshness Machinery). If you will not maintain the trigger, omit the anchor: a missing stamp is honest ignorance; a stale stamp is false confidence.
- **Ceremonial completion gates.** Declaring a completion gate you will not enforce. A gate's entire value is that passing it is evidence; the first tolerated false "done" converts the gate to decoration and every later pass to noise (PRINCIPLES.md § The Constitutional Kernel). Declare only the gates you will hold, and make them name what they skip.
- **Corpus above reality.** Treating this corpus as an authority over the project's observed reality. The authority order points the other way (START.md § Authority): observed reality outranks all prose, this corpus included. Where the corpus and reality disagree, reality wins — and the corpus is the artifact to amend, demote, or retire (METABOLISM.md § Self-Application).
