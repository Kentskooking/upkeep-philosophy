# METABOLISM.md — How Rules Are Born, Audited, And Retired

## Charter

- **Role.** This file governs the lifecycle of upkeep rules and mechanisms themselves: how a rule earns its birth from observed drift, how it is audited against its ongoing cost, how it dies, and when the right act is to add no process at all.
- **Audience.** Any agent or maintainer about to create, evaluate, retire, or resist a rule, marker, checklist, stamp, guard, or documentation structure.
- **This file is not** a catalog of structures and their attached constitutions (that is STRUCTURES.md), not the constitutional kernel or conduct envelope (PRINCIPLES.md), not an adoption path (ADOPTION.md), and not a routing map (START.md).
- **Maintenance class:** living.
- **Update triggers:** a drift class no current rule covers is observed to recur; an audit finds a mechanism whose cost exceeds the drift it prevents; a rule, structure, or corpus file is demoted or retired; a lifecycle step prescribed here fails in practice.
- **Non-overlap.** STRUCTURES.md owns each structure class's adoption signals, attached constitution, decay modes, and retirement signals; this file owns the lifecycle machinery that applies across all of them. Where both speak, the more specific rule governs (START.md § Authority). PRINCIPLES.md § The Constitutional Kernel is exempt from drift-audit-driven retirement — no audit ledger retires a kernel rule — but remains amendable by deliberate human decision, executed through the Rule Death transaction (D2); everything else in the corpus is subject to the full retirement paths below.

Every rule below is written invariant-first, with the failure it prevents, its existence condition (when it is in force), and its duty trigger (the event that fires it). Mechanisms named under a rule are illustrative options, never mandates.

## Rule Birth

A rule is a standing tax on every future reader and every future task, so birth is gated: no observed drift, no rule. For whole structures (files, maps, layers) the analogous gate is the adoption signal — STRUCTURES.md § How Structures Earn Their Existence; this section governs individual rules, markers, and mechanisms.

**B1 — Rules are born from observed drift, never from aspiration.**
- Invariant: every standing rule traces to a drift class actually observed in this project.
- Prevents: speculative process accreting faster than it can be audited; a rule with no real failure behind it has no cost-benefit ledger, so it can never be honestly retired.
- In force: wherever this corpus is adopted. Fires: on any impulse to add a rule, checklist item, marker, or mechanism.
- Drift signals that justify considering a rule (all observable events): a failure traced to missing or wrong guidance; a misdiagnosis — an agent "fixed" behavior that was deliberate; a near-miss caught only by luck or late review; the same question re-answered from scratch across tasks.

**B2 — Meet the evidence bar: one incident justifies an entry, not a mandate.**
- Invariant: a rule's strength is proportional to the observed recurrence of the drift it prevents.
- Prevents: single anecdotes hardening into blanket process that taxes every task to prevent a one-context failure.
- In force: wherever this corpus is adopted. Fires: when setting the strength and scope of a new rule.
- Prefer trigger-scoped rules ("when X occurs, do Y") over blanket rules ("always do Y"); a blanket rule needs evidence that the drift is context-independent. Count support in independent incidents, not mentions — see § When Not To Add Process.

**B3 — Choose the smallest sufficient artifact for the signal.**
- Invariant: each drift signal is answered by the cheapest artifact that removes it; a standing rule is the last resort, not the first.
- Prevents: mandates where a one-line marker would do; cleanup passes "fixing" deliberate behavior; fabricated content papering over honest gaps.
- In force: wherever this corpus is adopted. Fires: when a drift signal has cleared B1 and B2 and needs a response.
- Signal-to-artifact matching (options):
  - A deliberate deviation, surprising-but-intentional behavior, or pending freeze that pattern-matches a defect → an intentionality marker at the point of temptation ("this is deliberate because X; change it only via Y"), so absence of change reads as decision, not neglect, and the change routes to its owner.
  - Content expected but honestly absent → a stub stating its own fill condition ("add X once Y exists") — honest absence over synthetic presence.
  - An expensive-to-rediscover trap → a pitfall or registry entry in the owning operational document (STRUCTURES.md § Maps And Inventories).
  - Out-of-scope drift noticed in passing → a gap-backlog entry (§ When Not To Add Process), not a fix and not a rule.
  - Recurring, cross-cutting drift → a standing rule, crystallized per B4.

**B4 — Crystallize completely or do not legislate.**
- Invariant: every installed rule is auditable — it can later be cost-tested, rescoped, or retired without archaeology.
- Prevents: vague rules with no invariant (nothing to test), no trigger (they fire never or always), and no owner (homeless or duplicated) — rules that cannot die and therefore accumulate.
- In force: wherever this corpus is adopted. Fires: when a standing rule is being written.
- A rule is complete only with all of: an imperative statement; the invariant it protects; the failure it prevents, stated analytically; its existence condition and duty trigger; a named owner; and placement in the narrowest existing owner document (PRINCIPLES.md § The Constitutional Kernel, surgical upkeep).

**B5 — Installation must be discoverable: a rule agents never load does not exist.**
- Invariant: at the moment a rule's duty trigger fires, the acting agent is reading — or is deterministically routed to — the document that carries the rule.
- Prevents: compliance-by-luck; rules that exist only in their author's memory; guidance technically present but never surfaced. Never assume the execution environment auto-surfaces project documents.
- Existence condition: rules are being installed into a document set. Duty trigger: installing or relocating a rule.
- Mechanisms (options): wire the owner document into the routing layer (STRUCTURES.md § Entry And Routing Layer); embed the rule in the template or procedure used at the point of action; test discoverability with a zero-context reader before calling installation done.

**B6 — Records are born dated, owned, and routed.**
- Invariant: every durable record can be freshness-checked and reached by retirement sweeps.
- Prevents: undated, unowned records decaying into residue that outlives its truth — named by no index, skipped by every sweep, and misleading precisely because nothing governs it.
- Existence condition: durable records are being created. Duty trigger: creating any durable record — including persisting an expensive external consultation or analysis, which should be captured at receipt, but always as a dated, indexed, owned record with a maintenance class.
- Mechanisms (options): date in the filename or header; owner and maintenance class in the charter line; index routing from the owning document set (STRUCTURES.md § Provenance And Decision Records).

**B7 — Record the exit at the entry.**
- Invariant: reversibility is a documented property, captured while it is cheap.
- Prevents: experiments fusing into shared infrastructure until removal becomes impossible; irreversible-in-practice changes because nobody can locate the prior good state; re-diagnosing a known regression every time it bites.
- Existence condition: a mechanism, experiment, or contested decision is being installed. Duty trigger: installation or decision time — never retrospectively; also fires when a behavior is deliberately reversed, a risky stage lands, or a moving external dependency is pinned.
- Mechanisms (options): a one-sentence removal recipe in the entry-point document (what to delete for full removal), kept true by architectural severability; the undo handle recorded inline — a revision identifier plus restore path, a named pre-change checkpoint tag, a copy-ready rollback procedure beside the pin.

## Rule Audit

Auditing is how the corpus stays cheaper than the drift it prevents. Every rule and mechanism — including this file's — sits on the same ledger.

**A1 — The audit question: does the mechanism still cost less than the drift it prevents?**
- Invariant: every standing mechanism earns its keep on a current ledger, not a remembered one.
- Prevents: process accreting monotonically; upkeep whose upkeep dominates the work it protects.
- In force: wherever this corpus is adopted. Fires: on every audit pass, and whenever a rule is observed to be skipped, resented, or worked around — all three are evidence about cost.
- Cost = reading + obeying + maintaining, paid by every task the rule touches. Benefit = drift actually prevented: incidents caught, questions pre-answered, corrections avoided. A mechanism that fails the ledger has met a retirement signal — route it to § Rule Death.

**A2 — Calibrate audit cadence to measured decay, not to guesses.**
- Invariant: audit frequency tracks how fast this project's artifacts actually go stale.
- Prevents: audits too rare to catch decay before it misleads, or so frequent they become the churn they police.
- Existence condition: at least one maintained structure exists. Duty trigger: setting or revising audit cadence or stamp policy.
- Derive cadence and stamp policy from the decay you measure; the measurement instruction — creation dates recorded at adoption, time-to-first-stale-fact noted per audit — lives at STRUCTURES.md § How Structures Earn Their Existence.

**A3 — Dedicated realignment passes reconcile accumulated drift.**
- Invariant: divergence between documentation and reality is bounded in time — owner documents converge back to observed reality on a recurring cadence even where per-change propagation leaked.
- Prevents: unbounded drift. Per-change discipline always leaks; a system designed as if it will not leak has no backstop, and its first leak compounds silently.
- Existence condition: maintained documentation exists. Duty trigger: a burst of changes lands; an external event invalidates standing guidance; completion gates have been reporting deferred documentation work; measured decay (A2) says a pass is due.
- The realignment pass is its own separately scoped task — never a license attached to unrelated work, and never a substitute for the per-change loop it backstops (STRUCTURES.md § The Propagation Loop).

**A4 — Treat these warning signs as standing duty triggers.**
- Invariant: known decay modes are audited for by name, not awaited as incidents.
- Prevents: rediscovering each mechanism failure by paying for it.
- In force: wherever this corpus is adopted. Fires: each sign below, when observed, fires an audit of the mechanism showing it.
- Signs:
  - A transitional marker nobody re-evaluates — see A5.
  - A freshness stamp that stopped being bumped: the stamp now asserts freshness it does not have — repair its bump trigger or remove the stamp; a stamp without declared semantics and a bump trigger is not a freshness anchor (STRUCTURES.md § Freshness Machinery).
  - A checklist or validator with a claim-class blind spot: the artifact asserts a class of claims nothing checks, so the completion gate is overclaiming (STRUCTURES.md § Executable Guards).
  - A settled or locked decision with no owner, expiry, or unlock procedure — see § Rule Death, decay patterns (D4).
  - A recency layer that accretes then freezes: undated entries, nothing ever pruned (STRUCTURES.md § Provenance And Decision Records).
  - A rule born violated: noncompliant on its first day, so it will never be enforced — fix the state first or do not install the rule.
  - A rule whose duty trigger never fires: the trigger is wrong or the rule has no object — rescope it or retire it.

**A5 — Transitional values pair their marker with a re-evaluation mechanism.**
- Invariant: provisional values are distinguishable from settled values, and each provisional value will actually be re-evaluated.
- Prevents: temporary margins ossifying into perceived design intent, and the mirror failure of premature "correction" before the awaited evidence exists. A retirement condition nobody re-evaluates is a placebo: the marker alone is write-only in practice, because nothing ever fires it.
- Existence condition: a provisional parameter or stopgap exists. Duty trigger: adopting a value known to be provisional (write side); the named evidence accruing (retire side).
- Mark the value transitional at birth, name the observable evidence that should retire or tighten it, and pair the marker with something that re-evaluates it: a scheduled check, a tracking item with a review date, an expiry that forces a decision.

**A6 — Correct the record visibly: silent rewrite makes the date a lie.**
- Invariant: the provenance layer itself does not lie — a date label on a record is a claim about what was known then, and it stays true.
- Prevents: fossilized errors cited as history; corrected records that no longer prove what was known at their labeled date, silently converting archives into unfalsifiable prose.
- Existence condition: dated records exist. Duty trigger: an audit or any reader finds a recorded claim wrong, incomplete, or stale.
- Correct it — the newest dated statement wins on status questions — but any in-place revision of a date-labeled record carries a visible revision marker, or the correction lands as a dated erratum or superseding entry instead. Record-content standards live at STRUCTURES.md § Provenance And Decision Records.

**A7 — Audit metadata is additive and computation-neutral.**
- Invariant: provenance and audit instrumentation on maintained artifacts (stamps, generation timestamps, evidence identifiers, source blocks) never changes how the artifact is computed or consumed.
- Prevents: instrumentation perturbing the behavior it audits; and the opposite failure — traceability withheld for fear of perturbation.
- Existence condition: maintained artifacts carry, or are gaining, audit metadata. Duty trigger: adding or extending such fields.
- Consequence: instrumenting for traceability is always safe and may be done freely during audits.

**A8 — Audit outputs are themselves records, caveats included.**
- Invariant: evidence produced by an audit or verification run is trusted only with its caveats attached.
- Prevents: orphan evidence artifacts acquiring authority they never earned; results reused later with no way to know what was mocked, skipped, or broken when they were produced.
- Existence condition: audits or evidence-generating runs produce durable outputs. Duty trigger: any nontrivial such run.
- The content rule is owned by PRINCIPLES.md § The Conduct Envelope (delegated outputs carry structured provenance, explicitly including the negative information); B6 applies to these records like any others.

## Rule Death

Death is a designed path, not an admission of failure. A corpus that cannot retire rules can only grow.

**D1 — Demote in place before (or instead of) full retirement.**
- Invariant: readers of a partially superseded artifact are steered to the live portion; superseded content is explicitly non-current and non-growing.
- Prevents: agents obeying dead sections as live instructions; effort and contract complexity accreting around obsolete anchors; premature deletion destroying reference points still in use.
- Existence condition: a still-in-use document or contract exists. Duty trigger: part of its content is superseded, or a successor artifact ships.
- Mechanisms (options): a prominent reroute banner steering readers past dead sections; an explicit "frozen baseline — do not expand" status on superseded anchors kept for reference. A demotion banner is also a diagnostic: it predicts a full retirement is due — treat it as a retirement signal with a clock running.

**D2 — Retire as a structured transaction: forward, date, explain, preserve.**
- Invariant: four properties hold at once — no inbound reference dead-ends; the retirement is dated; the reason is stated; history is preserved verbatim.
- Prevents: deletion breaking every inbound pointer and destroying the record; leaving the document live so agents keep obeying superseded instructions; "helpful" edits mutating archives into half-current hybrids.
- Existence condition: a superseded document. Duty trigger: its instructions no longer represent the current authority model. The forward clause — no inbound reference dead-ends — activates when inbound references exist; a superseded document with none still gets the dated, explained, preserved retirement.
- Mechanisms (options): replace the document with a short redirect stub — deprecated title, dated reason sentence, pointer to the successor, archive link — plus a dated verbatim archive copy; or use version-control history as the archive where the team accepts that. Never silently modernize archived content. Stubs are themselves lifecycle-managed: they live only until inbound references are deliberately rerouted, then are removed.

**D3 — Retired-for-cause mechanisms carry do-not-reintroduce prohibitions.**
- Invariant: deliberate retirements stay retired, and narrow guards stay narrow, unless someone consciously reverses the decision; the current design's non-obvious choices read as intentional, not as gaps.
- Prevents: regression-by-helpfulness — an agent seeing a symptom and resurrecting the mechanism that was deliberately removed, which code alone cannot warn against; retrying remedies already exhausted; trusting a trap note after its recorded conditions ceased to hold.
- Existence condition: a mechanism has been retired or deliberately narrowed for cause. Duty trigger: writing the retirement record; the entry then governs any future work touching that surface.
- Write the prohibition where the next maintainer will look, containing: the retired design; the failure it caused; the intentionality of the current design; the exit condition under which reintroduction may be reconsidered (conditional, never absolute); the conditions under which the failure was reproduced (versions, environment); and the remedies already tried and failed — so the entry stays falsifiable and self-aging instead of becoming permanent superstition.

**D4 — Recognize the decay patterns of mechanism classes early, while retirement is still cheap.**
Each pattern below is derived from the mechanism's structure, not from any asserted history: given the structure, the decay follows. Recognize the pattern at adoption time and pre-plan the retirement.
- *Append-only logs used as long-term memory.* Structure: append-only, nothing pruned, current state mixed with history and reference material. Consequence, by construction: unbounded growth, rising read cost, and eventual abandonment — entries stop while work continues, so the log's single-source-of-truth claim fails exactly where it is trusted most. Duty: treat its decay signals — reroute banners, in-place rewrites, contradictory entries — as retirement signals, and replace it with owner documents plus dated, indexed provenance records (STRUCTURES.md § Provenance And Decision Records) before the pattern completes.
- *A lock with no unlock owner.* Structure: a marker that stops churn on a settled decision, with no owner, expiry, or unlock procedure. Consequence, by construction: when reality reverses the decision, the falsification cannot be processed — no one is licensed to touch the marker — while its emphasis keeps earning reader trust, so the most emphatic content converges on being the most wrong. Duty: any settled or locked decision carries an owner, an expiry, or an unlock procedure. Corollary: rhetorical intensity is not freshness — authority comes from designation plus freshness, never from typography.
- *Memory protocols for memoryless executors.* Structure: a bootstrap or handoff protocol that exists to carry state for executors without durable memory — automated workers that retain no memory between work sessions. Consequence, by construction: it is scaffolding, obsolete the moment durable state exists somewhere better — matured owner documents, the codebase itself. Duty: give every such protocol a retirement signal at birth, and audit it whenever the conditions that demanded it weaken.

## When Not To Add Process

This section is a peer of the other three, not an appendix. The strongest metabolism is the one that declines to grow.

**N1 — Extend an existing owner before creating a document.**
- Invariant: the document set grows only by deliberate, justified acts; every topic has exactly one plausible home.
- Prevents: parallel homes splitting authority over a topic; routing-layer bloat; orphan documents that no maintenance trigger names and that therefore rot silently.
- In force: from the first owner document. Fires: on any impulse to create a new documentation file.
- A new document is an exceptional act carrying a burden of justification, discharged in exactly two ways: (a) the genuinely-new-owner criterion — a genuinely new invariant or contract with no plausible existing home; or (b) a deliberate split of an existing owner's content along size, audience, or volatility lines, routed via volatility partitioning (STRUCTURES.md § Owner Documents). Either way the act is recorded where document-set growth is governed and re-tested at the next audit. Apply the test to the content, not the framing — a document that declares itself the exception is making a claim to be tested like any other.

**N2 — The automation admission rule.**
- Invariant: every automated check validates a real contract, and its failures demand action.
- Prevents: noisy churn — a check whose output is routinely ignorable trains every reader to ignore all checks, a net loss for the whole guard layer; and prescribed-but-never-run checks, which assert coverage that does not exist (STRUCTURES.md § Executable Guards).
- In force: wherever this corpus is adopted. Fires: when proposing an automated check, generator, or sweep.
- Admit automation only where it validates a real contract without creating noisy churn. If the contract is not crisp enough to validate mechanically, fix the contract first or do not automate.

**N3 — Gap-recording is never scope license.**
- Invariant: discovering drift never mutates the current task's scope; known drift is on the record and routed to a named future pass.
- Prevents: two opposite failures — hidden drift (a gap known to one agent, invisible to the next) and scope creep (agents "fixing" everything they notice) — plus silent force-fits that stretch contracts ad hoc.
- Existence condition: work is being done under a declared scope. Duty trigger: observing out-of-scope drift, or receiving a request the current contract or schema cannot express.
- Two forms: (a) out-of-scope drift → a dated known-gaps backlog entry naming the drift, the future pass that should absorb it, and constraints on how — a review queue, never permission to broaden current work; (b) a contract-exceeding request → an enumerated gap entry beside the contract, with the unrepresentable part delivered in an explicitly non-canonical form if needed — so contract expansion stays an intentional, reviewed act. Before any record structure exists, entries land in the seed record, below.

**The seed record — the sanctioned day-one home for mandated records.**
- Invariant: every record this corpus mandates has a compliant home from day one — a single dated, versioned records file, the sanctioned minimal seed of the provenance structure (STRUCTURES.md § Provenance And Decision Records).
- Prevents: mandated records left homeless because every candidate location violates some rule — drift observations with nowhere to land, envelope verdicts written nowhere, structure creation dates unrecorded — and ad hoc record files scattering where no index or sweep will ever reach them.
- Existence condition: the corpus is adopted and the provenance record structure has not yet activated. Duty trigger: the first record any rule mandates — a drift observation or gap-backlog entry (B3, N3, N6), an envelope record (rejection verdicts, ledgers, delegated-output provenance — PRINCIPLES.md § The Conduct Envelope), a structure creation date or the adoption date (STRUCTURES.md § How Structures Earn Their Existence; ADOPTION.md).
- The seed record is explicitly exempt from N1's new-file burden and from ADOPTION.md's no-decision-log-before-pain rule: it is not a decision log opened on aspiration but the container the corpus's own mandates require. Keep it one file, with dated entries. When the provenance structure's adoption signal fires — the first rationale-loss pain — the seed record graduates into the full record system: it is the seed of that structure, never a parallel home beside it.

**N4 — Evidence is not vote-counted.**
- Invariant: a rule's support is measured in independent incidents, not in mentions.
- Prevents: self-reinforcing policy — one observation restated through summaries, mirrors, and derived copies acquires the apparent weight of many, then justifies a mandate nothing earned.
- In force: wherever this corpus is adopted. Fires: when weighing whether drift is recurrent enough to legislate (B2), and when auditing an existing rule's support (A1).
- A claim repeated in ten derived documents has exactly the weight of its one canonical source. Count incidents; discount restatements.

**N5 — One owner beats one more checklist.**
- Invariant: structural gaps are fixed structurally; checklists carry only what structure cannot.
- Prevents: checklist bloat that reminds agents forever about a drift class an ownership assignment would have removed.
- In force: from the first owner document. Fires: when recurring drift at a surface tempts a new checklist item.
- First ask whether the surface lacks an owner document or a named maintenance trigger (STRUCTURES.md § Owner Documents). Assigning ownership removes the drift class; a checklist item merely nags about it.

**N6 — When in doubt, run the metabolism.**
- Invariant: uncertainty about a rule is resolved by evidence, not by defensive legislation.
- Prevents: anecdotes converting directly into permanent tax; the corpus outgrowing its own auditability.
- In force: wherever this corpus is adopted. Fires: whenever it is unclear that a drift signal warrants a rule.
- Record the drift (gap backlog or registry entry), keep working, and watch for recurrence. Recurrence converts an anecdote into a drift class with data; premature legislation converts it into standing cost with none.

## Self-Application

This corpus is subject to its own metabolism, with one scoped exemption: kernel rules (PRINCIPLES.md § The Constitutional Kernel) govern agent conduct rather than artifacts and so carry no retirement signal — they are exempt from drift-audit-driven retirement, but they remain amendable by deliberate human decision, executed through the Rule Death transaction (D2). Kernel friction observed in practice routes to that amendment decision, never to the ordinary audit ledger.

- Audit these five files on the same ledger as any structure (A1), on a cadence calibrated to your project's measured decay (A2).
- Extend these files rather than creating parallel policy documents; N1 applies to the corpus itself, and the corpus claims no exemption from it.
- A rule here whose duty trigger never fires in your project has met warning sign A4: rescope it or retire it.
- When the host project codifies its own policy superseding a file here, that is a retirement signal: demote the file in place (D1), then retire it as a structured transaction (D2) — including this file. START.md § Corpus Self-Maintenance holds the corpus's charter-level triggers; ADOPTION.md § Traps In Both Directions covers the inverse failure of treating this corpus as an authority above your project's observed reality.
- Rules retired from this corpus for cause get do-not-reintroduce entries (D3) like anything else — with an exit condition, because a rule wrong for the project today may be earned by tomorrow's drift.
