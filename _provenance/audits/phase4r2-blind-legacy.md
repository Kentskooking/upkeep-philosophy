# Blind External Review — Legacy-Project Operator Simulation

- **Reviewer:** blind-legacy (external, isolated)
- **Date:** 2026-07-12
- **Scope read:** exactly the five files in `portable/`: START.md, PRINCIPLES.md, STRUCTURES.md, METABOLISM.md, ADOPTION.md. Nothing else in the repository was read.
- **Method:** role-played inheriting a 3-year-old repository with ~40 documents of unknown quality — some stale, some contradictory, an actively auto-loaded agent-instruction file with emphatic outdated claims, two half-current architecture overviews neither wholly right, hybrid spec/changelog documents, a hand-listed inventory of an enumerable set that happens to be accurate, old dated decision notes, templates, and thousands of generated files — and executed ADOPTION.md § Entry Point B mentally, step by step, following every route into the sibling files.

## Overall assessment

Entry Point B is conceptually strong for the legacy case: the proportionality budget with tranches and a disclosed-residual-drift close, the temporal pre-sort before the current-truth test, the discount-emphasis posture, the hazard-priority exception for auto-loaded falsehoods, and the structure-shaped extra test all address real phenomena of inherited repositories, and mostly in the right order (kernel → assess → retire → owners → demotions → entry surfaces → routing layer). But when the procedure is executed literally against the artifacts a real legacy repository actually contains, it produces one hazardous instruction, several artifact classes that receive a classification but no disposition, two internal ordering contradictions, and multiple points where the criterion needed to proceed is missing. Most of the failures cluster at exactly the artifact classes the procedure itself predicts are the norm (hybrids, part-current documents).

Verdict: **not yet safe to hand to an adopting team unsupervised; the skeleton is right, the failures are specific and fixable.**

---

## Findings

### F1 — BLOCKER. "Classify by executing them" instructs executing inherited procedures of unknown provenance, contradicting the consent-gated-perturbation envelope it never cites

**Location:** ADOPTION.md § Entry Point B → Drift assessment, step 4, fourth bullet ("Templates, checklists, and procedures — make no present-tense claims: classify by executing them — a procedure that still works when followed is current, whatever its age").

**Problem:** In the simulated repository the inherited procedures include 3-year-old runbooks whose side effects are unknown — plausibly deployment steps, data migrations, cleanup scripts. The step is an unqualified imperative to run them to see whether they "still work." PRINCIPLES.md § The Conduct Envelope (Consent-gated perturbation) mandates a read-only default posture and consent before any observation that mutates state, spends money, or launches automation — and it is in force here, since classification-by-execution touches shared live state. But step 4 neither cites that rule nor offers the sanctioned substitute channels the envelope names. By the corpus's own installation standard (METABOLISM.md B5: at the moment a duty trigger fires, the acting agent must be reading or deterministically routed to the rule), the protection effectively does not exist at the point where the hazard fires. Secondary defects in the same clause: (a) "executing" a *template* is undefined — a template is instantiated, not executed, and instantiation always "works," so the criterion classifies every template current; (b) the step is unbounded — executing every inherited procedure has no proportionality note, unlike the rest of the assessment.

**Failure scenario:** an adopting operator reaches step 4, finds `runbooks/reset-staging.md` from 2023, and executes it to classify it. It still "works."

**Fix:** reword to: "classify by dry-running, statically tracing, or executing them — execution only within the read-only/consent posture of PRINCIPLES.md § The Conduct Envelope (consent-gated perturbation), preferring read-only substitutes for any procedure with side effects; templates are classified by checking their referents still exist, not by instantiation; bound the work by the tranche budget above."

### F2 — MAJOR. The physical installation steps are unreachable from the Entry Point B route

**Location:** ADOPTION.md § Entry Point A: Greenfield → Installation (steps 1–4 plus the closing line "The same steps apply at Entry Point B…"); START.md § What Applies To You Today, row 2; START.md § Reading Order ("enter at the named section, not at the top").

**Problem:** START.md routes the inheriting operator to "ADOPTION.md § Entry Point B: Existing Project" and explicitly instructs entering at the named section, not the top of the file. The copy/commit/record-adoption-date/wire-discoverability step list lives only inside Entry Point A's subsection; § Entry Point B never mentions installation and never references § Installation. Stage 6 of the staged order recovers the discoverability duty, but "copy the five files into the repository," "place them under version control," and "record the adoption date in the seed record" are never encountered on the Entry B path. An operator who obeys the reading discipline adopts the corpus without committing it or recording the adoption date — the exact "uncommitted corpus is undated" failure step 2 warns about. Additionally, even for a reader who does find the list, the ordering of steps 1, 2, and 4 relative to the assessment is only implicit.

**Fix:** hoist § Installation above both entry points (it is entry-point-independent apart from step 3's timing), or open § Entry Point B with one line: "Execute Installation steps 1, 2, and 4 (§ Entry Point A) now, before the assessment; step 3 waits for stage 6 below."

### F3 — MAJOR. Hybrid spec/changelog documents cannot reach the disposition the procedure itself says they deserve

**Location:** ADOPTION.md § Drift assessment, steps 4 and 5; § Triage, "Split" disposition.

**Problem:** Step 4's temporal pre-sort is per-document; step 5's per-part clause ("classify per topic-claim-set") operates only *within* the four current-state classes (current/stale/falsified/vestigial). A hybrid spec/changelog — which step 5's own parenthetical declares the norm — is part current-state, part dated record. Its changelog half, forced through step 5, can only classify as "stale" ("an accurate account of a named earlier era") and then be demoted or retired at triage; but step 4 states the correct handling of dated records is adopt-into-the-provenance-layer (date, index, freeze) and warns that "retiring a record for failing to describe today dismantles the provenance layer the corpus exists to protect." The "Split" disposition ("demote or retire the remainder per its class") confirms the dead end: no path from a hybrid's history half to the freeze-into-provenance disposition exists. The procedure contradicts its own record-handling doctrine on its own declared-normal input.

**Fix:** make step 4's pre-sort per-part ("where a document mixes temporal classes, pre-sort per part; each part takes its class's test"), and extend "Split" to route dated-record parts to step 4's record test rather than to demote/retire.

### F4 — MAJOR. Templates, checklists, and procedures get a classification but no disposition; the realignment gate then cannot close

**Location:** ADOPTION.md § Drift assessment step 4 (fourth bullet); § Triage (the five dispositions); § The first realignment pass (completion gate).

**Problem:** Step 4's other non-current-state classes carry inline dispositions (dated records: adopt-into-provenance; plans: label aspirational). Templates/checklists/procedures get only a classification test (current or not) and are never routed to step 5 (which receives only current-state documents) nor matched by any triage row: "Adopt as owner" presumes a topic-owning document; "Demote in place" requires "stale and still referenced"; "Retire" requires falsified/vestigial/stale. A current template matches nothing. The first realignment pass's gate requires "every inventoried document classified **and dispositioned** or covered by a recorded skip" — and the skip criterion (unreferenced *and* non-authoritative class) does not cover a referenced template. Executed literally, the gate can never close over the scenario's templates.

**Fix:** add a disposition rule for procedure-class artifacts: current → adopt with a charter and maintenance class (they are maintained documents like any other, per STRUCTURES.md § How Structures Earn Their Existence "maintained" definition); non-current → demote or retire by the same referenced/unreferenced criterion as other documents.

### F5 — MAJOR. "Stale" and "falsified" overlap; "exactly one class" is undecidable for the most important artifact

**Location:** ADOPTION.md § Drift assessment, step 5, class definitions.

**Problem:** Falsified is defined disjunctively: "wrong even about the era it claims to describe, **or harmful if obeyed now**." Stale is "an accurate account of a named earlier era." An accurate-about-its-era operational instruction that is harmful if obeyed now — precisely the scenario's emphatic outdated agent-instruction file — satisfies both definitions simultaneously, yet step 5 demands "exactly one class" and the downstream dispositions diverge materially (demote-in-place and keep vs. full retirement transaction). No precedence rule is given. (Hazard priority fires on either classification, so the *neutralization* is unaffected — but the final disposition is undetermined.)

**Fix:** state a precedence rule ("harmful-if-obeyed-now dominates: classify falsified") or, cleaner, remove harm from the classification and make it a disposition modifier ("any class + harmful-if-obeyed → retire rather than demote").

### F6 — MAJOR. The ownership tie-break produces no decision in the central legacy case: two same-scope, cross-seam overviews

**Location:** ADOPTION.md § Triage, "Adopt as owner" (tie-break: "narrower scope wins; then closer anchoring to the stable module boundary (seam) it documents; then the most recently verified") and "Repair and adopt" ("pick the best candidate by the same tie-break").

**Problem:** For the scenario's two half-current architecture overviews, every criterion fails in turn: both have the same scope (the whole architecture) — tie; an architecture overview is by nature cross-seam, so "closer anchoring to the seam it documents" is inapplicable; and "most recently verified" is undefined for inherited documents whose first-ever verification is the spot-check happening *right now, in the same assessment, to both*. Neither document was ever previously verified, and both are verified simultaneously — the criterion cannot discriminate. The tie-break is exhausted with no output for exactly the case "Repair and adopt" calls "the normal legacy case."

**Fix:** add a terminal, always-decidable criterion — e.g., "then the candidate with the fewer falsified claims found at spot-check; then an explicit operator choice, recorded with rationale as the provenance entry the disposition already requires."

### F7 — MAJOR. Stage 3 retirement contradicts the D2 transaction it routes to, for referenced documents

**Location:** ADOPTION.md § Staged order, stage 3 ("Retire falsified and vestigial documents — before adding anything new… Retirement needs no owner to exist first"); METABOLISM.md § Rule Death, D2 ("no inbound reference dead-ends"; stub mechanism includes "pointer to the successor").

**Problem:** Triage's "Retire" row mandates "the full structured transaction — forward, date, explain, preserve." D2's forward clause activates whenever inbound references exist. A falsified document with inbound references (the scenario's contradictory documents are cross-referenced) retired at stage 3 has no successor to forward to — owners are designated only at stage 4. The operator must either violate D2's forward clause or violate stage 3's ordering; ADOPTION's flat assertion "Retirement needs no owner to exist first" is true only for the unreferenced subset, and the text does not say so.

**Fix:** split stage 3: "retire unreferenced falsified/vestigial documents fully now; referenced ones are neutralized now (hazard banner) and complete the D2 transaction immediately after stage 4, when their forward target exists" — or explicitly license a stub whose forward pointer is filled at stage 4 within the same pass.

### F8 — MAJOR. The staged order and the first realignment pass both claim to execute the dispositions, and repair-and-adopt owners gain authority before their corrections land

**Location:** ADOPTION.md § Staged order stages 3–5 vs § The first realignment pass ("a dedicated pass that executes the triage dispositions end-to-end — including the corrections repair-and-adopt owes"); § Triage, "Repair and adopt" ("correct its drifted claims during the first realignment pass, **then** adopt it as owner").

**Problem:** Two structural defects. (a) Containment is unspecified: stages 3–5 *are* triage dispositions (retire, designate owners, demote), yet the realignment pass — described after stage 7 — says it executes the dispositions end-to-end. Is the staged order the internal spine of the pass, or a prior phase the pass merely finishes? An operator cannot tell what work belongs to which task boundary, which matters because the pass must be "its own scoped task." (b) Ordering contradiction: triage says correct-then-adopt, but stage 4 designates owners "from the adopt, repair-and-adopt, and split survivors" while the corrections are owed to the later pass. In between, a document with known-wrong claims holds owner/canonical authority, receives demotion-banner traffic from stage 5 and entry-surface routing from stage 6 — newly conferred authority pointing at known drift, the exact failure Entry B exists to prevent.

**Fix:** state explicitly that stages 3–7 are the execution order *of* the first realignment pass (one scoped task, tranche-able), and require repair-and-adopt corrections to land before or atomically with owner designation at stage 4 — or require the designation to carry a visible "adopted with known drift, correction in progress" marker until the pass closes.

### F9 — MAJOR. The accurate hand-listed inventory: two adjacent rules give divergent dispositions on an unrecoverable historical fact

**Location:** ADOPTION.md § Triage, "Structure-shaped artifacts take one extra test" (both sentences); STRUCTURES.md § Maps And Inventories (adoption signal; retirement signal "the map becomes generatable from source").

**Problem:** For the scenario's hand-listed, currently-accurate inventory of an enumerable set, the paragraph's two sentences point opposite ways: "regenerate it and retire the hand copy" (outcome: a *generated* inventory survives) versus "an accurate structure whose adoption signal never fired here is inherited aspiration, not signal" (outcome: no inventory survives at all). Which applies turns on whether the Maps adoption signal ever fired — "a wrong turn a map would have prevented has actually occurred" — a fact about three years of undocumented project history that is typically unrecoverable, and the procedure offers no way to decide it and no default. Secondary gap: "regenerate it" implies building a generator mid-triage — automation whose admission METABOLISM.md N2 gates — with no route to that gate and in tension with stage 2's "build nothing on unclassified ground."

**Fix:** order the tests and make the deciding signal present-tense: "first test the adoption signal against *current* evidence (is the inventory consulted? would a present task take a wrong turn without it?); if the signal holds, regenerate (admitting the generator through METABOLISM.md N2) and retire the hand copy; if not, retire the structure without replacement — enumeration is the enumerator's job."

### F10 — MAJOR. Step 4 adopts inherited dated records "into the provenance layer" that, by its own adoption signal, may not exist yet

**Location:** ADOPTION.md § Drift assessment, step 4, second bullet ("adopt the healthy ones into the provenance layer — date, index, freeze"); STRUCTURES.md § Provenance And Decision Records (adoption signal: "The first rationale-loss pain… **Not before**"); STRUCTURES.md § How Structures Earn Their Existence (activation model; on-activation retrofit); METABOLISM.md § When Not To Add Process (seed record: "graduates into the full record system" only at the first rationale-loss pain).

**Problem:** In a project where no rationale-loss pain has yet been observed, the provenance structure's adoption signal has not fired and the seed record has not graduated — yet step 4 directs adopting the old decision notes "into the provenance layer," including building an index: construction of a structure ahead of its signal, the exact move § Traps calls structure-as-costume. Two deeper inconsistencies underneath: (a) dated records are omitted from the structure-shaped extra-test list ("maps, inventories, registries, stamps, guards, and mirrors"), so inherited *maps* get the aspiration test but inherited *record systems* do not — no reason is given; (b) STRUCTURES.md carries two activation theories that disagree here — the activation model says artifact-conditional rules activate "when the first member of the class exists" (inherited records are members, so the section is live), while the section's stated adoption signal says "not before the first rationale-loss pain." ADOPTION silently assumes one answer without resolving the conflict.

**Fix:** state explicitly which theory governs inherited members — the natural resolution is the activation model plus on-activation retrofit: "inherited dated records are pre-existing members of the provenance class; their existence activates the section, and they are brought into compliance (date, index, freeze) at the next touch — which triage is." Alternatively, hold healthy records frozen-in-place with a pointer from the seed record until the signal fires. Either way, add dated records to the structure-shaped extra-test list or say why they are exempt.

### F11 — MAJOR. Stage 6's "the surviving entry" is undefined, and the rule it cites does not cover the artifact it is applied to

**Location:** ADOPTION.md § Staged order, stage 6 ("enforce one entry surface — reduce any inherited auto-loaded entry file to a route into the surviving entry"); START.md § Corpus Self-Maintenance, "One entry surface" (duty trigger: "a second entry file **for the corpus** is proposed or generated per-tool"); § Staged order stage 7; STRUCTURES.md § Entry And Routing Layer.

**Problem:** Three defects compound. (a) "The surviving entry" is never identified: START.md (the corpus's entry)? the strongest project owner (which stage 7 says is the project's entry point when the routing-layer signal has not fired)? the inherited auto-loaded file itself? Each reading produces a different repository. (b) The cited START rule is scoped to second entry files *for the corpus*; the inherited auto-loaded agent-instruction file is the *project's* entry surface, outside that rule's stated trigger — stage 6 stretches a rule beyond the condition its owner declares. (c) Executed on the most natural reading (reduce the auto-loaded file to a route into START.md), fresh sessions lose their only auto-surfaced operational content and gain a route into a file that routes *only among the five corpus files* — START.md's triage table has no rows pointing at project owners — while stage 7 simultaneously forbids building the project routing layer that would fill that gap. Result: after a by-the-book stage 6, a fresh session can reach corpus policy but cannot reach the project's own conventions.

**Fix:** define the surviving entry explicitly, and permit the inherited auto-loaded file to *be* it: "the auto-loaded file survives as the single project entry surface; fold its operational content into owners (stage 4), then reduce it to routes — to START.md for corpus policy and to the project's owner documents for everything else." That satisfies one-entry-surface, discoverability, and stage 7 at once.

### F12 — MAJOR. Hazard priority is document-level while classification is per-part; ambiguous on exactly the scenario's auto-loaded hybrid file

**Location:** ADOPTION.md § Staged order, "Hazard priority" ("An auto-surfaced instruction file **classified** stale or falsified is neutralized immediately on classification — banner it, or unwire its auto-loading"); § Drift assessment step 5 (per-topic-claim-set classification); § Staged order stage 5 ("a demotion banner needs an owner to route to"); METABOLISM.md D1.

**Problem:** The scenario's auto-loaded instruction file is the predicted norm: a hybrid — partly current operational instructions, partly emphatic falsified claims. Step 5 classifies it per part; the hazard rule keys on a document-level classification and offers only document-level mechanisms. Unstated: (a) whether part-level falsification triggers neutralization at all; (b) how to neutralize without destroying the current instructions every fresh session still needs (unwiring auto-load removes them; a whole-file banner discredits them); (c) which of banner vs. unwire to choose — no criterion; (d) what a pre-owner "banner" even says — stage 5 states demotion banners need an owner to route to, and no owner exists during assessment, so the neutralization banner is a distinct, undefined artifact the corpus never specifies.

**Fix:** specify: part-level falsification of an auto-surfaced file fires the rule; the mechanism at part granularity is an inline warning banner on the falsified sections ("falsified — verified <date>; do not obey; owner pending"), explicitly defined as a route-less warning distinct from a D1 demotion banner; unwire auto-loading only when falsified content dominates or cannot be sectioned off.

### F13 — MINOR. Assessment steps 2 and 6 are phrased per-artifact without restating the proportionality the preamble established

**Location:** ADOPTION.md § Drift assessment, step 2 ("**Per artifact**, record what loads or links to it") and step 6 ("Compare **each document's** last substantive edit…").

**Problem:** The preamble's class-wholesale disposition ("inventory the class, not each member") and tranche budget plausibly govern the whole assessment, but the numbered steps read as unqualified per-artifact mandates. Over thousands of generated files, a literal reading of step 2 is unbounded reference-graph archaeology.

**Fix:** qualify both steps: "per artifact — at the class granularity established above, within the current tranche."

### F14 — MINOR. A current-classified tie-break loser with no unique content matches no demote/retire row

**Location:** ADOPTION.md § Triage — "Adopt as owner" ("A loser holding unique current content is folded into the owner, then demoted or retired"), "Demote in place" ("**Stale** and still referenced"), "Retire" ("Falsified or vestigial — or **stale** with no inbound references").

**Problem:** The fold-in sentence says the loser is "demoted or retired," but both target rows' stated conditions require staleness or worse — a *current* loser satisfies neither, and no criterion chooses between the two. (Also unaddressed: a current loser with *no* unique content, which the fold-in sentence does not cover at all.)

**Fix:** extend the fold-in sentence: "…then demoted (if still referenced) or retired (if not), regardless of its current classification — losing the ownership competition is itself the supersession event."

### F15 — MINOR. "Honest about its own date" has no test procedure or bound

**Location:** ADOPTION.md § Drift assessment, step 4, second bullet.

**Problem:** Verifying whether a 3-year-old decision note honestly reflects what was known at its labeled date requires version-history archaeology; no spot-check procedure, sample size, or proportionality note is given — in contrast to the current-truth test, which gets "spot-checked."

**Fix:** name the check ("sample the record's claims against version history at the labeled date; look for unmarked revisions — METABOLISM.md A6 treats those as findings") and bound it by the tranche budget.

### F16 — MINOR. Whether structure-constitution duty triggers observed during assessment fire immediately or defer is only implicit

**Location:** ADOPTION.md § Staged order, "Hazard priority — **the one exception** to assessment-precedes-construction"; STRUCTURES.md § Mirrors And Derived Copies ("discovering an unlabeled copy — remove or label it").

**Problem:** During the assessment the operator will observe events that are duty triggers of already-active structure constitutions — most acutely, thousands of unlabeled generated copies, whose Mirrors trigger says "remove or label." Read literally, that fires mass mutation mid-assessment. The "one exception" phrasing implies every other duty defers to triage dispositions, but this is never stated, and METABOLISM.md N3 (gap-recording is never scope license) is the natural rule to cite and is not cited.

**Fix:** one sentence in the assessment preamble: "structure duty triggers observed during assessment are recorded (N3) and absorbed by triage dispositions; only hazard priority acts immediately."

---

## What held up under the simulation (noted for calibration, not padding)

- The proportionality budget + tranches + disclosed-residual-drift close is exactly the right shape for a 40-document, thousands-of-generated-files inheritance, and the wholesale class disposition is stated *before* the step list.
- The temporal pre-sort (step 4) correctly protects old dated records from the current-truth test — the doctrine is right; only the hybrid path (F3) and the layer-activation question (F10) leak.
- "Discount emphasis" in step 5 and D4's "a lock with no unlock owner" jointly give the operator the correct posture toward the emphatic auto-loaded file, and hazard priority is the correct exception in the correct direction — it only needs part-granularity (F12).
- The structure-shaped extra test is the right idea for the accurate hand-listed inventory; it just needs an ordering between its two sentences (F9).
- Stage ordering 3→4→5 (retire before owners before demotions, "a demotion banner needs an owner to route to") is internally reasoned — the only ordering break found is the D2 forward clause at stage 3 (F7) and the repair-timing gap (F8).
