# Blind External Review — Greenfield Operator Simulation

**Reviewer:** blind-greenfield (external, isolated)
**Date:** 2026-07-12
**Scope:** exactly five files in `/home/kentskooking/projects/upkeep-philosophy/portable/`: START.md, PRINCIPLES.md, STRUCTURES.md, METABOLISM.md, ADOPTION.md. Nothing else was read.
**Method:** role-played the first agent in a brand-new, empty repository whose team has adopted this corpus. Walked the first week — installation, first commit, first document, first delegated task, first change touching a documented fact, first temptation to add structure — and at every step asked whether the corpus's letter gives one unambiguous instruction. Every triage-table route and every cross-file section reference was resolved by hand. Findings are only what can be pointed at.

Line numbers refer to the files as read (1-indexed).

---

## Verdict

The corpus is unusually rigorous: every `§` cross-reference in all five files resolves to a real section; the constitutional/conditional split (existence condition vs duty trigger) is a genuinely workable activation model; and the kernel is actionable on day one. But the letter of the framework breaks down at exactly the boundary it claims to have designed hardest for — day zero of a greenfield adoption. The entry-point selector disqualifies Entry Point A in every real adoption (blocker), two files flatly contradict each other on whether kernel principles can be retired, several rules inside dormant sections declare themselves active early (or fire duties that are unsatisfiable at document #1), the adoption watch-for table restates activation signals differently from the catalog it claims merely to index, and the corpus's own most-recommended cheap move — "record the drift and watch" — has no permissible home anywhere in the five files. A charitable, experienced operator will route around all of this; the corpus's stated audience (a literal agent executing existence conditions and duty triggers as written) will not.

---

## Findings

### F1 — BLOCKER — Entry Point A is unreachable by its own letter; the entry test is also per-agent in a once-per-project procedure

**Where:** ADOPTION.md § Choosing an entry point (line 15), § Entry Point A existence condition (line 19), charter (line 9); START.md § What Applies To You Today row 1 (line 51); START.md § Corpus Self-Maintenance (line 67).

**Problem, part 1:** Line 15 is categorical: "Entry Point A applies only while the project has no documentation at all. If any documentation, map, or agent instruction file predates you — however abandoned — you are at Entry Point B, no matter how young the code is." But START.md line 67 states the corpus's own existence condition as "the corpus has been copied into a project" — i.e., in every adopting project, five documentation/agent-instruction files exist at the moment any agent first applies the framework. Read literally, "a project with no documentation at all" is false in every adoption, Entry Point A's existence condition never holds, and every adopter — including the greenfield one that START.md row 1 routes to Entry A — is diverted to Entry Point B, whose drift assessment must then run "per document, over the complete inherited set" (line 68: "A document you skip keeps its unexamined authority"), which includes classifying the corpus's own five files as current/stale/falsified/vestigial before doing anything else. The framework's very first routing decision misroutes its most common adopter.

**Problem, part 2:** The test is keyed to the agent ("predates *you*"), but the charter (line 9) says the entry procedure is executed "once per project." A second agent joining a healthy one-week-old project — README written by agent 1 last week — satisfies "documentation predates you" and is instructed to run a full Entry B drift assessment over a project already in greenfield steady state. The two sentences cannot both be followed.

**Fix:** (a) Explicitly exempt the corpus's own files from the entry test ("the five corpus files do not count as pre-existing documentation"). (b) Re-key the test to the project, not the reader: "if any project-authored documentation predates the project's adoption of this corpus, you are at Entry Point B." (c) State that once either entry procedure has closed, later-arriving agents enter through START.md's triage table, never through this file.

### F2 — MAJOR — Two files contradict each other on whether kernel principles can be retired

**Where:** PRINCIPLES.md charter, update triggers (line 9) vs METABOLISM.md charter non-overlap (line 10) and § Self-Application (line 194); also START.md § Corpus Self-Maintenance (line 71).

**Problem:** PRINCIPLES.md line 9 says a kernel principle "falsified by observed practice or cost[ing] more than the failures it prevents" is to be retired "via METABOLISM.md § Rule Death." METABOLISM.md line 10 says "PRINCIPLES.md § The Constitutional Kernel is exempt from the retirement paths below — it binds unconditionally," and line 194 repeats: "Nothing here is exempt except PRINCIPLES.md § The Constitutional Kernel, whose rules... carry no retirement signal." START.md line 71 adds a third voice: audit-on-friction routes to Rule Audit then Rule Death for "any of these five files included." An operator who concludes a kernel principle costs more than it prevents receives directly contradictory instructions on whether a retirement path exists at all. This is not a scoping nuance — one file names the exact procedure the other file forbids.

**Fix:** Pick one position and state it in both files. Either: kernel principles are auditable and retirable like everything else, but only via a deliberate amendment of PRINCIPLES.md through Rule Death (delete METABOLISM's exemption); or: the exemption is real, in which case delete the retirement clause from PRINCIPLES.md's update triggers and give falsified kernel principles a distinct amendment procedure.

### F3 — MAJOR — "Temporal segregation — in force from the first document" contradicts the activation meta-rule governing its own section

**Where:** STRUCTURES.md § Provenance And Decision Records, first constitution bullet (line 174) vs § How Structures Earn Their Existence, litmus paragraph (line 26) and the section's adoption signal (line 170).

**Problem:** Line 26 is categorical: "each section's adoption signal is the existence condition for every rule in that section." The Provenance section's adoption signal (line 170) is "The first rationale-loss pain... Not before." Yet the section's first rule declares itself "in force from the first document," with a duty trigger of "authoring any document (assign its temporal class at birth)." Both cannot be true. On day one, the greenfield operator authoring document #1 cannot determine whether the temporal-class-at-birth duty binds. (Note the asymmetry with the risk/scale-conditioned rules elsewhere — e.g., "Volatility partitioning," line 49 — which *narrow* their section signal, a consistent move; line 174 *broadens* it, which the meta-rule forbids.)

**Fix:** Either move temporal segregation into § Document Content Standards (adoption signal: first maintained document — which matches the rule's intent), or amend line 26 to "…unless a rule states its own earlier existence condition explicitly," and flag line 174 as such an exception.

### F4 — MAJOR — The watch-for table materially diverges from the STRUCTURES.md adoption signals it claims to index "one-for-one... never a second definition"

**Where:** ADOPTION.md § Watch-for table (lines 42–56) and charter (lines 11, 13) vs the corresponding STRUCTURES.md adoption signals.

**Problem:** ADOPTION.md's charter promises the table is "an index into them, never a second definition," yet several rows state different — sometimes much later — activation conditions than the catalog:

- **The Propagation Loop.** ADOPTION (line 56): "The first change that crossed more than one artifact and missed one — or a change class recurs often enough to precompute its routing." STRUCTURES (line 232): "The first maintained artifact exists; the loop is then in force." These differ by the entire early life of the project: per STRUCTURES the loop binds from document #1; per ADOPTION only after the first *missed* propagation.
- **Executable Guards.** ADOPTION (line 55) requires an observed violation ("a declared contract is violated despite prose stating it plainly"). STRUCTURES (line 212) activates on the mere existence of machine-checkable claims ("A maintained artifact asserts machine-checkable claims — locations exist, identifier sets match…"), with the violation only as a second disjunct.
- **Owner Documents.** ADOPTION (line 48): "Two artifacts speak to the same topic and could disagree." STRUCTURES (line 38): "A second document exists or is proposed" — any second document, same topic or not.
- **Freshness Machinery.** ADOPTION (line 52) requires a stale fact to have been found. STRUCTURES (line 148) also activates when a document merely "asserts facts that change on a schedule the document does not control."
- **Document Content Standards.** ADOPTION (line 49): first description of something retired/deprecated/era-bound. STRUCTURES (line 67): "The first maintained document exists."

This matters operationally because the greenfield path *instructs* the operator to use the table as the check ("when you feel the urge to build it, check the watch-for table — if the signal has not fired, do not build," line 31). A greenfield operator following their assigned route (START row 1 → kernel → ADOPTION Entry A) will adopt and defer structures on the wrong conditions without ever opening STRUCTURES.md. The charter's own update trigger (line 11) demands the table "track its sections one-for-one" — it tracks the section *names* one-for-one while restating their *signals* differently, which is exactly the "second definition" the non-overlap clause forbids.

**Fix:** Either quote each STRUCTURES adoption signal verbatim, or strip the second column to bare routes ("see STRUCTURES.md § X, adoption signal") and let the catalog be the only definition.

### F5 — MAJOR — No installation procedure anywhere, and "do not copy it into the project" invites the wrong reading

**Where:** ADOPTION.md § What binds at commit one (line 23); absence of any installation step in ADOPTION.md; START.md § Corpus Self-Maintenance, discoverability rule (line 81) and stamp rule (line 83).

**Problem:** ADOPTION.md's charter claims to own "the path from this corpus into a real project," yet no file states the physical adoption steps: copy the five files into the repository; commit them (their declared freshness anchor is "your version history from the moment of adoption," START.md line 83 — which silently requires them to be version-controlled); verify a fresh session actually encounters START.md. That last duty exists only in START.md § Corpus Self-Maintenance (line 81) — a section the operator has already routed *out of* by the time they execute the adoption procedure, and START.md's reading-order rule ("stop when your question is answered") makes returning unlikely. Compounding this, ADOPTION.md line 23 says of the kernel: "do not copy it into the project — route to it." The intended meaning is presumably "do not restate the kernel's text inside your project's own documents," but a cold reader deciding day-zero logistics can take it as "the corpus lives outside the repository," which breaks both the version-history freshness anchor and discoverability. On day zero I could not answer, from these five files, the concrete questions: do I commit these files? where do they live? how do future sessions find them?

**Fix:** Add an explicit installation step list at the top of Entry Point A (copy in, commit — with kernel principle 10's authorization requirement acknowledged — wire discoverability, record the adoption date). Reword line 23 to "do not restate its rules inside your project's own documents — route to PRINCIPLES.md."

### F6 — MAJOR — Mandated durable records have no permissible greenfield home; the "gap backlog" is load-bearing and never defined

**Where:** METABOLISM.md N3 (line 172), N6 (line 190), B3 (line 38), B6 (lines 53–57); ADOPTION.md line 40; PRINCIPLES.md § Conduct Envelope (lines 111, 112, 114); STRUCTURES.md § How Structures Earn Their Existence (line 30); vs METABOLISM.md N1 (line 160), ADOPTION.md line 35, PRINCIPLES.md kernel 11 (line 88).

**Problem:** The corpus's single most-recommended greenfield move — "record the drift and watch for recurrence" (ADOPTION line 40, N6, B3) — requires "a dated known-gaps backlog entry" (N3). But the gap backlog appears in no structure catalog section, has no adoption signal, no owner, no stated location, and no maintenance contract. Creating it collides head-on with the rest of the corpus: N1 makes any new documentation file "an exceptional act carrying a burden of justification"; ADOPTION line 35 forbids "a decision log before the first rationale-loss pain"; B6 demands every durable record be "dated, owned, and routed" with "index routing from the owning document set" — a document set that does not exist in week one. The same homelessness afflicts the conduct envelope, which is explicitly live on day one (ADOPTION line 25): rejection verdicts must be written "as a durable record" (line 111), multi-session orchestration requires "a durable state record" (line 112), and delegated outputs must "land... in a predictable, dated location" (line 114) — while kernel 11 pushes plans and orchestration state *out* of version control without telling the operator whether these mandated records are scratch or work product. And STRUCTURES line 30 orders "Record each structure's creation date at adoption" without saying where. In my simulated week one, the first delegated task's rejection record had no compliant destination: every candidate location violated some rule.

**Fix:** Define the gap backlog (and the envelope's record duties) once, with an explicit greenfield answer — e.g., declare a single dated records file the sanctioned seed of the future provenance structure, explicitly exempt from N1 and from the no-decision-log prohibition, with a default location and a note on whether it is versioned; state that structure creation dates live in the structure's own charter line.

### F7 — MAJOR — "Every document sits on a named trigger" is unsatisfiable at document #1 — a rule born violated by the framework's own design

**Where:** STRUCTURES.md § The Propagation Loop (line 245), with the loop in force from line 232; vs ADOPTION.md line 33 and METABOLISM.md A4 (line 97).

**Problem:** The loop is in force from "the first maintained artifact" (line 232). Line 245 then fires on "a document is created" and requires every maintained document to "appear in at least one named maintenance trigger — a routing row, a coupled-set manifest, a hotspot list, a realignment checklist." At document #1, every one of those trigger-carrying structures is dormant by its own adoption signal, and building the routing layer is explicitly *forbidden* while one document suffices (ADOPTION line 33: "No routing layer while one document suffices"). So the project's first document is born in violation of a rule in force — precisely the condition METABOLISM A4 (line 97) condemns: "A rule born violated: noncompliant on its first day, so it will never be enforced — fix the state first or do not install the rule."

**Fix:** Add one sentence to line 245: a single-document project satisfies this rule trivially (the document is its own entry point, per line 88); or scope the rule's existence condition to "once any trigger-carrying structure exists."

### F8 — MAJOR — Propagation Loop steps 1–2 demand pre-built machinery that adopt-on-signal forbids; "totality" is undefined and unachievable at greenfield

**Where:** STRUCTURES.md § The Propagation Loop, step 1 (line 238) and step 2 (line 239); vs METABOLISM.md B1 (line 20) and ADOPTION.md line 40.

**Problem:** Step 1's duty trigger is "a change touches more than one surface" — which fires on week one's first code+README change — and its rule states the surface set "is externalized as a maintained checklist... written down, not recalled per task." Read as written, the first multi-surface change obligates creating a maintained checklist, which contradicts both B1 (rules born only from observed drift) and the greenfield guidance to record-and-watch rather than build (ADOPTION line 40). Step 2 demands "an explicit, total mapping from change classes to the artifacts that must absorb them" and insists "Totality is the point" — but a greenfield team cannot enumerate change classes it has never observed without exactly the speculation B1 forbids, and the text never defines the domain over which the mapping must be total (all conceivable change classes? all observed ones? all enumerated ones?). The tension between "totality is the point" and "no observed drift, no rule" is real and unresolved anywhere in the five files.

**Fix:** Give steps 1–2 explicit existence conditions matching their actual signals (first missed multi-surface propagation; a change class recurring), and define totality as "total over the enumerated change classes, plus one named default owner for changes matching no class" — which preserves the no-orphan-updates intent without requiring clairvoyance.

### F9 — MINOR — Charter-at-birth and maintenance-class-at-birth never fire for document #1 (retroactivity gap)

**Where:** STRUCTURES.md § Owner Documents, "Charter at birth" (line 44) and "Declared maintenance contract" (line 47), vs the section's adoption signal (line 38); contrast ADOPTION.md line 85.

**Problem:** Both rules are dormant while the project has one document (adoption signal: "a second document exists or is proposed"). Their duty triggers — "authoring any operational document," "a document is created — assign its class at birth" — have already elapsed for document #1 by the time the section activates at document #2. No rule says to retrofit; the birth-keyed triggers can never fire again for it. Entry Point B explicitly retrofits inherited documents ("give it the charter and maintenance contract it likely lacks," ADOPTION line 85), so the corpus knows retrofit matters — the greenfield path just never says it.

**Fix:** Add an on-activation clause to § How Structures Earn Their Existence: when a section activates, pre-existing members of its artifact class are brought into compliance with birth-triggered rules at next touch.

### F10 — MINOR — "Maintained" is load-bearing and undefined, and the mechanism that would define it is dormant at document #1

**Where:** Term used in STRUCTURES.md lines 67, 148, 212, 232, 245 (and throughout); the classifying rule is line 47, dormant per line 38.

**Problem:** Activation of Document Content Standards, Freshness Machinery, Executable Guards, and the Propagation Loop all hinge on "the first maintained document/artifact," but maintenance class is assigned by an Owner Documents rule that is dormant until a second document is proposed. At one README, the operator cannot say from the text whether it is "maintained" — and therefore whether the Propagation Loop is in force.

**Fix:** Define the term once in § How Structures Earn Their Existence: any project-authored document not explicitly declared frozen or ephemeral is maintained.

### F11 — MINOR — Triage row misroutes "falsified" and "unowned" documents to Freshness Machinery

**Where:** START.md § What Applies To You Today (line 58).

**Problem:** The row "A document is stale, falsified, or unowned → STRUCTURES.md § Freshness Machinery" points at a section about stamps, anchors, and fact classification — machinery for keeping facts honest, not a procedure for handling a document already found falsified (that is ADOPTION Entry B triage / METABOLISM § Rule Death) or unowned (that is § Owner Documents and the named-trigger rule at line 245). Only the "stale fact found by a reader" case genuinely belongs to Freshness Machinery's adoption signal.

**Fix:** Split the row: stale → Freshness Machinery; falsified → METABOLISM § Rule Death (via demotion); unowned → STRUCTURES § Owner Documents.

### F12 — MINOR — Triage row 2's wording excludes inheritors of apparently healthy documentation

**Where:** START.md line 52.

**Problem:** "Inherited a project whose documentation has drifted" — but ADOPTION line 15 makes Entry B apply to *any* pre-existing documentation, drifted or not (the drift assessment is how you find out). An agent inheriting seemingly good docs matches no triage row and may skip the assessment Entry B says must precede construction.

**Fix:** Reword to "Inherited a project with any pre-existing documentation."

### F13 — MINOR — The genuinely-new-owner criterion cannot justify legitimate document splits

**Where:** METABOLISM.md N1 (line 160); cf. STRUCTURES.md line 49.

**Problem:** The sole discharge of the new-file burden is "a genuinely new invariant or contract with no plausible existing home." Ordinary documents — tutorials, runbooks, onboarding guides — carry no "invariant or contract," and a split forced by size or audience (a 2,000-line README) introduces no new invariant either. Taken literally, N1 never licenses a second document except for policy content, which will push teams toward monolith documents or silent noncompliance.

**Fix:** Add a second discharge clause for deliberate splits (size, audience, volatility), routed through volatility partitioning (STRUCTURES line 49), with the split recorded where document-set growth is governed.

### F14 — MINOR — Kernel 1's "pre-declared authority ordering" has no declaration home before the first owner document

**Where:** PRINCIPLES.md § 1 (lines 18–21).

**Problem:** The rule requires resolving conflicts "by a pre-declared authority ordering" and its invariant says "every potential disagreement between sources has one pre-decided winner" — but below the fixed apex, ranks are to be "record[ed]... in an owner document once one exists." In week one there is no owner document, no stated interim location, and hence nothing pre-declared below the apex; the invariant is unsatisfiable as written.

**Fix:** State that until an owner document exists, the fixed apex alone constitutes the ordering, and sub-apex ranks are derived and recorded at first need.

### F15 — MINOR — Entry B's staged order presents the routing layer as an unconditional stage

**Where:** ADOPTION.md § Staged order, stage 5 (line 95).

**Problem:** "Routing layer last — only once owners exist to route to" reads as the fifth mandatory stage of every entry, but STRUCTURES line 88 activates the routing layer only on observed wrong turns or repeated where-do-I-start (or a proposed second entry file). "Only once owners exist" is a necessary condition phrased where a sufficient one is expected; an operator finishing stage 4 will build the layer as the next step of the checklist.

**Fix:** Mark stage 5 explicitly conditional: "if and when its adoption signal fires (STRUCTURES.md § Entry And Routing Layer) — often never at entry."

### F16 — MINOR — Entry Point A is all prohibition; it never affirms that ordinary documents may simply be written

**Where:** ADOPTION.md § What not to create yet (lines 29–40) and § Watch-for table.

**Problem:** The greenfield path enumerates six things not to build and a standing duty to watch, but never states the positive complement: ordinary working documents (a README, agent instructions) are not "structures" in the catalog's sense and are created on need under kernel conduct. A literal operator, told that structure adopted on aspiration is drift and routed to N1's "exceptional act" framing by START row 3 for *any* new document, is left unsure whether writing anything at all is premature. First-document authorship is genuinely unregulated by the corpus — but nothing says so.

**Fix:** One sentence at the top of "What not to create yet": "Ordinary documents are not structure — write them when the work needs them; the kernel governs how. This section is about the catalog's maintained structures only."

---

## What held up under the simulation (for calibration, not padding)

- Every `§` route in START.md's triage table and every cross-file reference in all five files resolves to an existing section heading; no dead routes were found.
- Day 3 of the simulation (a change to a documented fact: rename a make target described in the README) was handled cleanly and unambiguously by kernel 3/4/7 plus Propagation Loop steps 4–5 and the triage row at START line 54.
- The delegation route (START line 56 → Conduct Envelope) resolves correctly, and the envelope's in-force conditions are individually well stated — the failures found were about record homes (F6), not about the conduct rules themselves.
- The kernel's twelve principles are genuinely actionable at commit one except for the F14 declaration-home gap.

## Summary table

| # | Severity | Location |
|---|---|---|
| F1 | blocker | ADOPTION.md § Choosing an entry point (15, 19, 9) |
| F2 | major | PRINCIPLES.md:9 vs METABOLISM.md:10,194 |
| F3 | major | STRUCTURES.md:174 vs :26,:170 |
| F4 | major | ADOPTION.md:42–56 vs STRUCTURES.md adoption signals |
| F5 | major | ADOPTION.md:23 + missing install procedure |
| F6 | major | METABOLISM.md N3/N6/B3/B6, PRINCIPLES.md:111–114, STRUCTURES.md:30 |
| F7 | major | STRUCTURES.md:245 |
| F8 | major | STRUCTURES.md:238–239 |
| F9 | minor | STRUCTURES.md:44,47 vs :38 |
| F10 | minor | "maintained" undefined (STRUCTURES.md passim) |
| F11 | minor | START.md:58 |
| F12 | minor | START.md:52 |
| F13 | minor | METABOLISM.md:160 |
| F14 | minor | PRINCIPLES.md:18–21 |
| F15 | minor | ADOPTION.md:95 |
| F16 | minor | ADOPTION.md:29–40 |
