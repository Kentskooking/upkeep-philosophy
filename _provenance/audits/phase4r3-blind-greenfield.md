# Phase 4 R3 — Blind Greenfield Adoption Audit

## Scope and method

This was a blind, read-only review of exactly the five files under `portable/`. No prior audits, provenance material, repository history, repository status, or other repository paths were read. The only repository write is this report.

Simulation: a brand-new, unrelated, non-software-capable project adopting the corpus at its first commit. I began at `START.md`, followed its first-commit route literally, and tested prerequisites, activation timing, physical installation, reachability, actionability, completion gates, proportionality, and command safety.

Frozen inputs (all matched the required prefixes and therefore the review continued):

| File | SHA-256 |
|---|---|
| `portable/START.md` | `bdd7822c6733f0c8d3d12367fb215ee4eff92f9521a283cb04239eddd81f864c` |
| `portable/PRINCIPLES.md` | `04cd7339579919b3e78cc6273c75a903e86490910374849c4fb09bb41e3cea99` |
| `portable/STRUCTURES.md` | `c17b6a5a7e2221ee83c6e5753769cb8bbb885e096da6791644c7cd809a9b7896` |
| `portable/METABOLISM.md` | `3c894b3d553b567e85fabad03bf401920828cb824479b3215ec8f554ca82d6fc` |
| `portable/ADOPTION.md` | `712de90a4e8a7ee9be5f1686004ce0c8c485ac5ccd4788f3019aaa592745495e` |

## Findings

### R3-01 — BLOCKER — The unconditional kernel requires mechanical controls that the corpus does not require a host to possess

- **Exact location:** `PRINCIPLES.md` § The Constitutional Kernel, principle 2 (“pair” every authored safety-relevant textual boundary with the mechanical control) and principle 11 (“machine configuration forbids” ephemeral artifacts); `START.md` § Charter, Assumed environment.
- **Failure scenario:** The simulated project keeps documents in a versioned service but has no programmable permission layer, ignore facility, validation runner, or technically capable maintainer. The corpus expressly permits an equivalent history mechanism and makes harness controls conditional on their presence, yet the constitutional kernel binds from the first task and supplies no availability condition for these two mechanical duties. As soon as the maintainer writes a safety boundary or creates a scratch note, literal compliance is impossible. The project cannot complete first-commit adoption without inventing technology or falsely describing prose as enforcement—the exact error principle 2 prohibits.
- **Correction:** Make mechanical pairing conditional on an available, authorized enforcement surface. Require the absent-control case to say explicitly that the boundary is advisory, identify the manual certification check or other local fallback, and disclose the residual risk. In principle 11, require machine exclusion where the history mechanism supports it and otherwise require an exact reviewed-file-set check at certification. Keep “never claim prose enforces” unconditional.

### R3-02 — BLOCKER — Installation itself ambiguously fires the structures declared dormant

- **Exact location:** `ADOPTION.md` § Entry Point A: Greenfield → Installation and What binds at commit one; `STRUCTURES.md` § How Structures Earn Their Existence (“Maintained”), § Owner Documents adoption signal, § Document Content Standards adoption signal, and § The Propagation Loop adoption signal; `START.md` § Corpus Self-Maintenance.
- **Failure scenario:** Installation copies five living documents, and step 4 creates the versioned seed record. The catalog says a first maintained document activates Document Content Standards and the Propagation Loop, while a second document activates Owner Documents. `START.md` also calls the copied corpus a living structure. `ADOPTION.md`, however, says “Nothing else binds yet” and does not exclude the five corpus files or the seed record from catalog signals (it excludes the corpus only from the A-versus-B entry-point test). A literal adopter has two incompatible paths: immediately retrofit and operate multiple structural constitutions during installation, or treat them as dormant and violate their stated signals. This changes the entire day-one workload and leaves no deterministic compliant route.
- **Correction:** Define the artifact universe used by host-project adoption signals. State explicitly whether imported corpus files and the sanctioned seed record count, and distinguish corpus self-application from host-document activation. Then give an installation timeline naming exactly which layers are active after each step and which next-touch retrofits, if any, are due.

### R3-03 — MAJOR — The numbered installation order cannot produce the compliant versioned installation it describes

- **Exact location:** `ADOPTION.md` § Entry Point A: Greenfield → Installation, actions 1–4; `METABOLISM.md` § When Not To Add Process → The seed record.
- **Failure scenario:** Action 2 places “them”—the five files from action 1—under version control before action 3 potentially creates or changes a discovery surface and before action 4 creates the seed record. The seed record’s own invariant says it is versioned. If action 2 means commit, the later installation artifacts are left outside that certification; if it means merely stage, the statement that an uncommitted corpus is undated remains true and the sequence does not say when the complete set is reviewed or committed. An adopter following the numbers can finish with an unversioned seed or discovery pointer.
- **Correction:** Make installation one explicit transaction: copy the five files; choose and create the seed record; add the discovery pointer/configuration; inspect the exact intended file set; run the cold-session discovery check; then, subject to authorization, certify all installation artifacts together. Define a pending state when authorization or the post-write discovery check is unavailable.

### R3-04 — MAJOR — The mandatory seed record has no installable location or minimum schema

- **Exact location:** `ADOPTION.md` § Entry Point A: Greenfield → Installation, action 4; `METABOLISM.md` § When Not To Add Process → The seed record; `METABOLISM.md` § Rule Birth, B6.
- **Failure scenario:** The adopter is told to record a date “in the seed record,” but no seed file exists among the five files and the routed section gives no filename, stable location, charter, owner field, maintenance class, intake/routing pointer, or minimal entry shape. B6 requires durable records to be dated, owned, routed, and maintenance-classed. Two equally reasonable adopters will create different sixth files, and some will put a date into an unrelated document, making later mandated records undiscoverable or noncompliant from birth.
- **Correction:** Supply a minimal seed-record installation recipe or template. It may permit a project-chosen path, but it must require that path to be declared from `START.md` or the actual project entry, and must define the file charter, named maintainer, maintenance class, date semantics, entry fields, and graduation rule. State that exactly one seed home is created.

### R3-05 — MAJOR — Entry Point A has no completion gate or state transition to steady state

- **Exact location:** `ADOPTION.md` § Entry Point A: Greenfield as a whole, especially Installation and Watch-for table; contrast `ADOPTION.md` § Entry Point B → The first realignment pass and `STRUCTURES.md` § The Propagation Loop → Close through the completion gate.
- **Failure scenario:** The charter says adoption runs once and later agents use `START.md`, but Entry Point A never says when adoption has closed. A maintainer may copy the files and stop before discoverability or the seed record; another may believe the generic propagation gate requires evaluating every dormant structure; neither has an acceptance test for transitioning to the watch-only steady state. Skipped authorization or an untestable fresh-session route also has no declared blocking effect.
- **Correction:** Add an explicit greenfield close gate: exact installation files identified and reviewed; all required files/history entries certified or labeled pending; fresh-session discovery observed (or blocked and adoption not closed); seed record reachable with the adoption anchor; kernel read; every signal created by installation itself resolved; checks and skips reported. State that passing this gate ends the one-time entry and activates the watch-for posture.

### R3-06 — MAJOR — File placement and no-harness discoverability are not actionable enough for a first-time adopter

- **Exact location:** `ADOPTION.md` § Entry Point A: Greenfield → Installation, actions 1 and 3; `START.md` § Corpus Self-Maintenance → Discoverability is maintained, not assumed and Routes must resolve.
- **Failure scenario:** “Into the repository” does not say whether the five files must stay together, retain their names, or live at a stable relative path. “Wire arrival explicitly” gives no baseline route for a human-only project with no harness. The adopter can scatter or rename the files, or place them in a folder no normal project session visits, while believing actions 1 and 3 are complete; the bare sibling-name/section routes then cease to be reachable in practice.
- **Correction:** Require the five files to remain co-located with stable names unless every route is updated. Require a pointer from the project’s actual landing surface. Define the no-harness fallback as a short human-visible route from the repository/store landing page to `START.md`, and define a cold-session test: begin only from the normal project entry and demonstrate reaching `START.md` and the first-commit row without prior path knowledge.

### R3-07 — MAJOR — The corpus gives conflicting instructions after a single observed incident

- **Exact location:** `ADOPTION.md` § Entry Point A: Greenfield, final paragraph of What not to create yet and Watch-for table row for Maps And Inventories; `STRUCTURES.md` § Maps And Inventories, Adoption signal; `METABOLISM.md` § Rule Birth, B2.
- **Failure scenario:** The map signal says one wrong turn a map would have prevented is sufficient (“has actually occurred”), so the watch-for instructions say to adopt promptly. Immediately above, `ADOPTION.md` says that when a signal “has fired only once,” record it and watch for recurrence. B2 reinforces that one incident justifies an entry, not a mandate. After the project’s first wrong turn, a literal maintainer cannot tell whether to build the map now or defer it; the two paths have opposite upkeep costs.
- **Correction:** Choose one threshold and use it consistently. If one wrong turn is sufficient for this structure, change the generic paragraph to “when no catalog signal has yet fired” and explain that structure-specific signals override the recurrence heuristic. If recurrence is required, change the map’s adoption signal to require the defined number of independent incidents.

### R3-08 — MAJOR — Executable Guards activate too early for a non-software-capable host and lack a feasibility escape

- **Exact location:** `STRUCTURES.md` § Executable Guards, Adoption signal and Attached constitution; `ADOPTION.md` § Entry Point A: Greenfield → Watch-for table and “No executable guards before a real contract exists”; `METABOLISM.md` § When Not To Add Process, N2.
- **Failure scenario:** A basic maintained document can assert a link target, file location, or count, all explicitly listed as machine-checkable claim classes. The adoption signal therefore fires before any observed checklist failure, and the greenfield route says to adopt the structure promptly. The resulting structure must be a committed runnable check and must be wired to run. The simulated project has neither software capability nor a validation runner; even if it hires help, the guard may cost far more than manually checking one link. N2 filters noisy or non-contract automation but supplies no capability or cost escape once this signal has fired.
- **Correction:** Make the first machine-checkable claim trigger a scoped manual verification duty, not automatically the executable-guard structure. Activate executable guards when a manual check has failed, when high stakes justify them, or when a feasible guard passes an explicit benefit-versus-upkeep test. Define the durable manual fallback and require disclosure when automation is unavailable.

### R3-09 — MAJOR — Zero-context review can make documentation impossible for a solo project

- **Exact location:** `STRUCTURES.md` § Owner Documents → Attached constitution, “Zero-context review for new documentation”; `START.md` § Charter, Audience/Assumed environment.
- **Failure scenario:** Once a second project document exists, a solo maintainer produces a substantial new document set. The rule requires a reader with none of the authoring context before the set may be relied on, but the corpus assumes neither a team nor an available external reviewer and gives no fallback or definition of “substantial.” The maintainer cannot pass the gate, even for low-stakes work, without recruiting someone outside the project.
- **Correction:** State an existence condition based on stakes and reviewer availability, define “substantial,” and provide a bounded fallback such as a fresh-session/cold-context self-review after clearing authoring context, with the loss of independence disclosed. Reserve mandatory independent review for declared high-stakes or delegated work.

### R3-10 — MAJOR — “Epistemic status with everything” defeats the corpus’s own proportionality rule

- **Exact location:** `PRINCIPLES.md` § The Constitutional Kernel, principle 4 (“Attach epistemic status to everything you transmit”) and principle 5 (right-size verification).
- **Failure scenario:** A volunteer maintainer must literally label every factual sentence in an email, note, or routine update as verified-now, cached, inferred, or historical, including low-consequence statements unrelated to a decision. No threshold, default convention, or compact form is defined. This creates permanent communication overhead unrelated to claim risk, is likely to be skipped from day one, and triggers the corpus’s own audit warning for a rule born violated. Principle 5 cannot right-size the work because principle 4 says “everything.”
- **Correction:** Scope explicit status labels to material claims, uncertain claims, evidence used for decisions, and completion reports. Permit an identified default evidence convention for routine low-risk communication, while keeping explicit labels mandatory for inference, stale/cached evidence, historical claims, skipped checks, and residual drift.

### R3-11 — MINOR — “Adoption date” has no declared semantics despite the corpus’s rule against ambiguous dates

- **Exact location:** `ADOPTION.md` § Entry Point A: Greenfield → Installation, action 4; `START.md` § Corpus Self-Maintenance → No stamps without semantics; `STRUCTURES.md` § Freshness Machinery → Stamps carry declared semantics.
- **Failure scenario:** Copying, discoverability wiring, authorization, certification, and the fresh-session test can occur on different dates. The seed says only “adoption date,” so one maintainer records copy day and another records commit day. Later decay measurements start from incomparable anchors.
- **Correction:** Define the adoption date as one observable event (preferably the date of the certified installation revision, or the equivalent history event). If adoption is pending, record a pending-start date separately and do not treat it as the decay anchor.

### R3-12 — MINOR — The “ordinary documents are not cataloged structures” sentence obscures duties that fire on the first ordinary document

- **Exact location:** `ADOPTION.md` § Entry Point A: Greenfield → What not to create yet; `STRUCTURES.md` § Document Content Standards and § The Propagation Loop adoption signals.
- **Failure scenario:** A maintainer reads that a README or how-to is not a cataloged structure and concludes that only the kernel applies. Yet the first maintained README immediately satisfies the adoption signals for Document Content Standards and the Propagation Loop. The route does not explicitly send the maintainer to those attached constitutions at that moment.
- **Correction:** Say that an ordinary document is not a separate structure class, but its existence activates the two named cross-document structures. Route the reader directly to both sections and list the immediate birth/next-trigger duties.

## Command-safety result

No literal shell, CLI, deletion, history-rewrite, installation, authentication, or other executable command appears in the greenfield path. I therefore found no directly unsafe command string. The version-control action is nevertheless operationally ambiguous because it precedes seed/discovery creation and lacks a final exact-file-set certification gate; that is reported as R3-03 rather than as a command-injection or destructive-command issue.

## Counts and verdict

- **BLOCKER:** 2
- **MAJOR:** 8
- **MINOR:** 2
- **Total:** 12

**Verdict: FAIL — not safely adoptable from first commit by the simulated greenfield project.** R3-01 makes constitutional compliance impossible in an allowed no-control host, and R3-02 leaves the day-one activation state indeterminate. Even if those are resolved by local guesswork, the installation has no coherent transaction or close gate, and several mandatory mechanisms are not proportionate or reachable for a non-software-capable maintainer.
