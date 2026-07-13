# Phase 4 Blind Review — Legacy-Project Operator Simulation

**Reviewer:** blind-legacy (external, isolated)
**Date:** 2026-07-12
**Scope read:** exactly the five files in `/home/kentskooking/projects/upkeep-philosophy/portable/` — START.md, PRINCIPLES.md, STRUCTURES.md, METABOLISM.md, ADOPTION.md. Nothing else.

## Method

I role-played inheriting a 3-year-old repository: ~40 documents of unknown quality, some stale, some contradictory; an auto-loaded agent-instruction file with emphatic outdated claims ("LOCKED", "single source of truth"); two half-maintained architecture overviews covering the same topic; hand-listed inventories of things the filesystem can enumerate. I then executed ADOPTION.md § Entry Point B step by step against that scenario, checking each step for ambiguity, ordering defects, dispositions without criteria, unbounded effort, and uncovered realistic situations — and cross-checked ADOPTION.md's promises against the sections it routes to.

## What held up

To be fair before being adversarial, these promises were checked and are consistent:

- The watch-for table in ADOPTION.md tracks STRUCTURES.md's nine catalog sections one-for-one, as its charter promises.
- "Demotion precedes retirement" (ADOPTION § Triage) matches METABOLISM D1; "forward, date, explain, preserve" matches D2's invariant verbatim.
- The measured-decay instruction ADOPTION § Drift assessment step 5 cites does live at STRUCTURES.md § How Structures Earn Their Existence, and METABOLISM A2 cites the same home.
- Every cross-file section reference I resolved (START routes, PRINCIPLES envelope routes, STRUCTURES/METABOLISM cross-cites, ADOPTION cites) points at a heading that exists under that exact name.
- The kernel-first ordering is stated identically in START.md's triage table, ADOPTION § Entry Point B, and § Staged order step 1.

The framework's conceptual spine — signals before structure, demote before retire, reality above prose — is coherent. The failures below are almost all in Entry Point B's procedure, which is where a legacy team actually lives.

---

## Findings

### F1 — BLOCKER. No disposition produces an owner when no inherited document is current for a topic (the two-half-current-documents case)

**Where:** ADOPTION.md § Triage (lines 85–87) and § Staged order stage 3 (line 93).

**Problem:** My two architecture overviews are each half-current. "Adopt as owner" requires "classified current" — neither qualifies. "Demote in place" fits both ("partially true"), but its instruction is "banner-route readers to the owner" — and after demoting both, **no owner for the architecture topic exists**. Stage 3 says owners are designated "from the adopt-as-owner survivors"; with zero survivors for a topic, the staged order silently produces a topic with no owner and two demotion banners pointing at nothing. There is no "repair then adopt" disposition (fix the better doc's stale claims during the realignment pass, then designate it), no merge disposition, and the natural workaround — write one new consolidated owner — appears to be *forbidden* by METABOLISM N1 (lines 156–160): the genuinely-new-owner criterion demands "no plausible existing home," and here there are two plausible existing homes. The team is halted at the exact center of the scenario this entry point exists for: a topic whose every inherited description has partially drifted is the *normal* legacy case, not an edge case.

**Fix:** Add a fourth disposition, "repair and adopt": choose one candidate (see F2 for the missing criterion), correct its drifted claims as part of the first realignment pass, adopt it as owner, and demote or fold in the sibling. State explicitly that consolidating N partial documents into one owner satisfies N1 (it reduces the document count and is the extend-don't-create move, not a violation of it).

### F2 — MAJOR. "Wins any competition for its topic" has no decision criterion

**Where:** ADOPTION.md § Triage, line 85.

**Problem:** When two inherited documents on one topic are *both* classified current (e.g., they spot-check clean on disjoint claims), the adopt-as-owner disposition says the winner is the one that "wins any competition for its topic" — with no criterion for winning. Recency? Completeness? Proximity to the code seam? Narrowness of scope? The single most consequential designation of the whole entry procedure — which document every future edit and reader routes to — is left to unstated judgment. Worse, the loser is to be "label[ed] … derived," which is factually false for an independently authored document with unique content; mislabeling it derived licenses its unique claims to be overwritten on the next sync-style edit.

**Fix:** Name the tie-break (suggested order: narrower scope wins; then closer anchoring to stable seams; then more recently verified) and require the choice be recorded with rationale as a provenance entry. For a loser with unique current content, prescribe "fold in, then demote/retire the shell" rather than a false "derived" label.

### F3 — MAJOR. Per-document atomicity has no split path for hybrid documents — a decay mode the corpus itself names

**Where:** ADOPTION.md § Drift assessment step 3 ("Assign each document exactly one class," line 72) and § Triage ("Per document, exactly one disposition," line 83); contradicting STRUCTURES.md § Owner Documents decay modes (line 59: "documents decay into spec/changelog/guide hybrids").

**Problem:** STRUCTURES.md correctly predicts that legacy documents are hybrids: half spec (stale), half changelog (accurate history), half how-to (current). Entry Point B then forces exactly one class and exactly one disposition onto the whole file. A document that is the *best available source* for topic X while falsified on topic Y can only be demoted whole (losing X's authority) or adopted whole (importing Y's falsehoods). There is no split/factor disposition — extract the current portion into (or as) the owner, demote or retire the rest.

**Fix:** Either add "split" as a disposition, or state that class and disposition attach per topic-claim-set within a document, with the document-level disposition derived from its parts.

### F4 — MAJOR. Triage consumes facts the assessment never collects ("still referenced," "partially true")

**Where:** ADOPTION.md § Drift assessment (steps 1–5, lines 70–79) vs § Triage (line 86).

**Problem:** The demote/retire split hinges on "stale **but still referenced**" and "**partially true**" — but no assessment step produces either fact. Step 3's taxonomy has no "partially true" class (see F3), and no step inventories inbound references at all, even though METABOLISM D2's retirement transaction requires forwarding "inbound references" and its existence condition is literally "a superseded document with inbound references." An operator reaches triage without the reference graph the dispositions require, then has to improvise a second assessment mid-triage.

**Fix:** Add an assessment step: "Map inbound references — auto-load mechanisms, links from other documents, links from code comments and tooling config — per document." Make "partially true" either a fifth class or an explicit note-field the classifier records.

### F5 — MAJOR. The stale/falsified boundary is undefined, yet it selects between demote and retire; a stale-and-unreferenced document has no disposition at all

**Where:** ADOPTION.md § Drift assessment step 3 (lines 74–75) and § Triage (lines 86–87).

**Problem:** "Stale — true of an earlier state; its facts predate known changes" and "falsified — asserts things observably untrue now" are not disjoint: virtually every stale document asserts things observably untrue now — that is what stale means. Two operators classifying my 40 documents will draw this line in different places, and the line carries the whole demote-vs-retire consequence. Separately, a document that is stale and has **no** inbound references satisfies neither demote ("stale but still referenced") nor retire ("falsified or vestigial") — it falls through the disposition set entirely.

**Fix:** Define the boundary by salvage value: *stale* = an accurate account of a named earlier era (era-labelable, worth demoting as reference); *falsified* = wrong even about the era it claims, or actively harmful if obeyed (retire). Extend the retire criterion to "or stale with no inbound references and no era value."

### F6 — MAJOR. The four-class taxonomy is present-truth-only, but the inventory includes dated records, templates, checklists, and plans — literal application retires healthy artifacts

**Where:** ADOPTION.md § Drift assessment step 1 (line 70, which explicitly inventories "checklist, template, and dated record") vs step 3 (lines 72–77); contradicting STRUCTURES.md § Provenance And Decision Records (temporal segregation, line 174) and PRINCIPLES.md kernel 3 (line 35, the aspirational-document exception).

**Problem:** A two-year-old, perfectly healthy decision record ("we rejected X because Y") is not *current* (it doesn't describe present state), reads as *stale* or *vestigial* under step 3, and therefore gets demoted or retired — stubbing out exactly the provenance layer the corpus elsewhere says to preserve verbatim. An inherited design doc describing unbuilt intent classifies as *falsified* ("asserts things observably untrue now") and gets retired, though kernel 3 explicitly carves out labeled aspirational documents. Templates and checklists make no present-tense claims at all, so the classifier has nothing to spot-check.

**Fix:** Add a temporal pre-sort before step 3: current-state documents → the four classes; dated records → adopt into the provenance layer (date, index, freeze — do not disposition by present truth); plans/designs → label aspirational per kernel 3; procedures/templates → classify by whether the procedure still works when executed.

### F7 — MAJOR. No expedited path for an actively auto-loaded falsified instruction file

**Where:** ADOPTION.md § Staged order (lines 91–95).

**Problem:** The scenario's most dangerous artifact — an agent-instruction file that every fresh session auto-loads, full of emphatic outdated claims — remains live and steering agents through the entirety of stages 2–4. The kernel's discount-emphasis rule protects the one operator who has read PRINCIPLES.md; it does nothing for every other session bootstrapped from the drifted file while the (potentially long, see F11) assessment runs. Drift assessment step 4 treats emphasis as a passive reading problem; nothing in the staged order authorizes or requires *immediate* mitigation of an artifact that is actively distributing falsehoods.

**Fix:** Add a hazard-priority rule to the staged order: any auto-surfaced instruction file classified stale or falsified is neutralized immediately upon classification — banner it, or unwire its auto-load — without waiting for stages 3–4. This is a narrow, justified exception to "assessment precedes construction," and should be stated as such.

### F8 — MAJOR. Staged order contradicts its own rationale: construction at stage 3 precedes the stage-4 rule "retire falsified documents before adding anything new"

**Where:** ADOPTION.md § Staged order, stages 3–4 (lines 93–94).

**Problem:** Stage 4's rationale is "New structure built beside standing falsehoods competes with them for authority." But stage 3 — designating owners, authoring charters they "likely lack," labeling copies derived — *is* adding new structure, and it happens before the falsified documents are retired. Either the rationale is wrong or the order is. (The real dependency is finer-grained: demotions need owners to route to, so demote after stage 3; retirements of falsified documents need nothing and should not wait.)

**Fix:** Split stage 4: retire falsified/vestigial documents immediately after assessment (new stage 3), then designate owners (stage 4), then demote (stage 5), then routing layer. Or keep the numbering and scope the rationale sentence to demotions.

### F9 — MAJOR. Adopting the corpus never executes START.md's own adoption-time duties: discoverability wiring and the one-entry-surface rule

**Where:** ADOPTION.md § Entry Point B (no step); vs START.md § Corpus Self-Maintenance "Discoverability is maintained, not assumed — Duty trigger: adopting the corpus" (line 81) and "One entry surface" (line 77); vs STRUCTURES.md § Entry And Routing Layer, "One tool-agnostic entry point" (line 92).

**Problem:** START.md says a discoverability duty fires *at adoption*: verify a fresh session actually encounters START.md, wire arrival explicitly. ADOPTION.md — the file that owns the adoption procedure — never mentions it; an operator executing Entry Point B end-to-end completes the entry ritual without ever wiring discovery. Worse, in this scenario the project already *has* a de facto entry surface: the auto-loaded instruction file. Dropping in START.md creates exactly the two-competing-entry-surfaces state the corpus forbids, and no step of Entry Point B says which survives or how they reconcile (presumably: the tool-loaded file becomes a stub routing to the surviving entry — but that is my inference, not the text's instruction).

**Fix:** Add a staged-order step (at or before stage 5): "Wire discovery: verify what fresh sessions load; reduce any inherited auto-loaded entry file to a route into the surviving entry surface (START.md § Corpus Self-Maintenance; STRUCTURES.md § Entry And Routing Layer)."

### F10 — MAJOR. Inherited structures are never tested against their adoption signals or attached constitutions — a current hand-listed inventory gets adopted as owner in direct contradiction of Freshness Machinery

**Where:** ADOPTION.md § Triage (line 85) and § Staged order (line 97, "the watch-for table above applies from then on" — i.e., only prospectively); vs STRUCTURES.md § Freshness Machinery, "Enumerable sets — reference the enumerator, never a hand-maintained copy of its output" (line 156) and § Maps And Inventories retirement signal, "the map becomes generatable from source — generate it and retire the hand-maintained copy" (line 142).

**Problem:** Triage tests only *truthfulness*. My hand-listed inventory of files happens to be accurate today, so it classifies *current* and is adopted as owner and canonical source — even though STRUCTURES.md says hand-maintained copies of enumerable sets "rot faster than any other content class" and should be replaced by the enumerator, and even though the maps section says a generatable map should be generated and the hand copy retired. Entry Point B has no step asking, per structure-shaped inherited artifact: does its adoption signal actually hold here, and does it meet its attached constitution? The result is the corpus certifying, at entry, artifacts its own catalog says should not exist.

**Fix:** Add a triage sub-step for structure-shaped artifacts (maps, inventories, registries, stamps, guards, mirrors): check the corresponding STRUCTURES.md section's adoption signal and retirement signals *before* the current/stale test; "current but unjustified or generatable" is a retirement (or regenerate-and-retire) case regardless of accuracy.

### F11 — MAJOR. Assessment and realignment effort is unbounded, with an internal contradiction about completeness

**Where:** ADOPTION.md § Drift assessment ("Run once, per document, over the complete inherited set," line 68; step 2's every-document-vs-everything competing-statement search, line 71; step 5's per-document history comparison, line 79) and § The first realignment pass ("one dedicated pass … every inventoried document classified and dispositioned, and any skip justified in writing," line 101).

**Problem:** Nothing bounds the work. Step 2 is effectively an all-pairs topic-collision search across documents, code comments, and configuration. Step 5 asks for per-document change-history archaeology. The realignment pass is framed as "one dedicated pass" executing *every* disposition end-to-end. At 40 documents this is days of work with no prioritization guidance (the auto-loaded file and the most-routed-to documents obviously should come first — the text never says so); at a realistic "thousands of files" scale (generated API docs, wiki exports, vendored docs) the procedure as written cannot terminate. The only relief valve — "any skip justified in writing" — has no criterion for what justifies a skip and flatly contradicts the assessment's own "complete inherited set" requirement. Strikingly, kernel 5 (PRINCIPLES.md line 46) states exactly the needed proportionality doctrine — smallest sufficient path, explicit stop rule — and Entry Point B never invokes it for the assessment itself.

**Fix:** (a) Invoke kernel 5 explicitly: the assessment is itself a verification task and gets a proportionality budget. (b) Permit bulk classification by class for generated/derived material (STRUCTURES.md § Mirrors already makes it non-authoritative by default — say the inventory may disposition such sets wholesale). (c) Allow the realignment pass to run in prioritized tranches — auto-loaded and high-traffic documents first — with the completion gate naming the untriaged remainder as disclosed residual drift. (d) Define the skip criterion (e.g., unreferenced + non-authoritative class).

### F12 — MAJOR. START.md routes "stale, falsified, or unowned" to a section that answers none of it; "unowned" is undefined and unhandled corpus-wide

**Where:** START.md § What Applies To You Today, line 58 ("A document is stale, falsified, or unowned → STRUCTURES.md § Freshness Machinery | then METABOLISM.md § Rule Death").

**Problem:** Freshness Machinery is about fact classification, stamps, anchors, and refresh procedures. It contains no guidance on what to do with a stale or falsified *document* (that lives in ADOPTION § Triage and METABOLISM D1/D2) and says nothing whatsoever about *unowned* documents. In fact, no file in the corpus defines what it means for a document to be unowned or how to assign ownership: "owner document" everywhere means the document owns a topic, while B4/B6/A4 in METABOLISM require rules and records to have "a named owner" — a person/role concept the corpus never grounds. My scenario's concrete case — a document that is perfectly current but that nobody maintains — arrives at this row and is routed to stamp policy.

**Fix:** Split the row: stale/falsified → ADOPTION.md § Triage (or METABOLISM.md § Rule Death directly). For "unowned," either add an ownership/maintainer clause to STRUCTURES.md § Owner Documents' "Declared maintenance contract" (who bumps stamps, who receives the intake channel, who audits) and route there — or delete the word from the row.

### F13 — MINOR. "Everything else waits for the assessment below" contradicts the conduct envelope's no-adoption-step conditionality

**Where:** ADOPTION.md § Entry Point B, line 64; vs § Entry Point A, line 25.

**Problem:** Entry A correctly says envelope rules "need no adoption step … each carries its own existence condition and fires when that condition arises." Entry B says only the kernel binds pre-assessment and "everything else waits." Read literally, delegating the drift assessment itself to subagents would not trigger Delegated-Work Auditing until after the assessment — plainly wrong, and plainly not intended.

**Fix:** "Everything structural waits for the assessment below; the conduct envelope fires on its own conditions here exactly as in greenfield."

### F14 — MINOR. Discount-emphasis is sequenced after classification, though it is an input to it

**Where:** ADOPTION.md § Drift assessment, step 4 (line 78) after step 3 (line 72).

**Problem:** Classification (step 3) is where an operator is most at risk of weighting emphatic text as current; the corrective posture arrives one step too late. As written, a literal executor classifies first, then discounts emphasis on an already-formed judgment.

**Fix:** Fold the emphasis rule into step 3 as a classification instruction, or move it to step 2.5 as a standing posture for the remaining steps.

### F15 — MINOR. METABOLISM D2's existence condition is narrower than the retirement ADOPTION mandates

**Where:** METABOLISM.md § Rule Death D2 (existence condition: "a superseded document **with inbound references**," line 137) vs ADOPTION.md § Triage (line 87: every falsified/vestigial document gets "the full structured transaction").

**Problem:** A falsified document with zero inbound references is formally outside D2's existence condition, so ADOPTION routes it to a transaction that, by its own terms, is not in force for it. Trivially reconcilable by a charitable reader, but the corpus elsewhere insists existence conditions are load-bearing (dormant ≠ violated), so the letter matters.

**Fix:** Widen D2's existence condition to "a superseded document," with inbound-reference forwarding as the clause that activates when references exist.

### F16 — MINOR. Staged order stage 5 reads as an unconditional instruction to build a routing layer

**Where:** ADOPTION.md § Staged order, stage 5 (line 95); vs STRUCTURES.md § Entry And Routing Layer adoption signal (line 88).

**Problem:** A numbered stage named "Routing layer last" implies the layer *will* be built as part of entry. STRUCTURES.md gates it on a signal: owners exist *and* agents demonstrably take wrong turns, or a second entry file is proposed. For a small inherited set, stage 5 as written induces exactly the aspiration-driven structure the traps section warns against.

**Fix:** "Routing layer last — and only if its adoption signal (STRUCTURES.md § Entry And Routing Layer) has fired; with few owners, the strongest owner is the entry point."

### F17 — MINOR. The classification "instruments" presume labels that pre-adoption documents by definition lack

**Where:** ADOPTION.md § Drift assessment, step 3 closing sentence (line 77).

**Problem:** "Status labels and era boundaries (STRUCTURES.md § Document Content Standards) tell you which era a claim belongs to before you test it against the present" — but a project that has not yet adopted the corpus will essentially never have written status labels or era boundaries to those standards. The instrument is offered as if reliably present; in a 3-year-old non-adopting repo it reads as a step that silently no-ops.

**Fix:** Rephrase as a heuristic: "Where any era hints exist — dates, version numbers, informal 'as of' phrasing — use the content standards' era-boundary lens to place claims before testing them; expect most inherited documents to lack them."

---

## Verdict

The corpus's doctrine is internally consistent and its cross-references resolve, but ADOPTION.md § Entry Point B — the one procedure a legacy team actually executes — is materially under-built for the mess it exists to handle. Its triage taxonomy and dispositions cover only the clean cases (wholly current, wholly stale-but-referenced, wholly falsified) and break on the normal ones: no path yields an owner when every inherited description of a topic has partially drifted (F1, blocker); the demote/retire split turns on an undefined boundary and on facts the assessment never gathers (F4, F5); healthy dated records and plans get misclassified for retirement (F6); accurate-but-unjustified inherited structures get canonized against the catalog's own rules (F10); the scenario's most dangerous artifact — an auto-loaded falsified instruction file — stays live with no expedited path (F7, F9); and effort is unbounded with the corpus's own proportionality principle never invoked (F11). A disciplined team would still extract value by leaning on PRINCIPLES.md and METABOLISM.md directly, but Entry Point B as written cannot be executed end-to-end on the stated scenario without inventing dispositions the text does not license.
