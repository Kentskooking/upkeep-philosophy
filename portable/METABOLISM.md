# METABOLISM.md — How Rules Are Born, Audited, And Retired

## Charter

- **Role.** This file governs the lifecycle of upkeep rules and mechanisms themselves: how a rule earns its birth from observed drift, how it is audited against its ongoing cost, how it dies, and when the right act is to add no process at all.
- **Audience.** Any agent or maintainer about to create, evaluate, retire, or resist a rule, marker, checklist, stamp, guard, or documentation structure.
- **This file is not** a catalog of structures and their attached constitutions (that is STRUCTURES.md), not the constitutional kernel or conduct envelope (PRINCIPLES.md), not an adoption path (ADOPTION.md), and not a routing map (START.md).
- **Maintenance class:** living.
- **Update triggers:** a drift class no current rule covers is observed to recur; an audit finds a mechanism whose cost exceeds the drift it prevents; a rule, structure, or corpus file is demoted or retired; a lifecycle step prescribed here fails in practice.
- **Non-overlap.** STRUCTURES.md owns each structure class's adoption signals, attached constitution, decay modes, and retirement signals; this file owns the lifecycle machinery that applies across all of them. Where both speak, the more specific rule governs (START.md § Authority). PRINCIPLES.md § The Constitutional Kernel is exempt from drift-audit-driven retirement — no audit ledger retires a kernel rule — but remains amendable by deliberate decision of the host's constitutional authority, executed through the Rule Death transaction (D2); everything else in the corpus is subject to the full retirement paths below.

Every rule below is written invariant-first, with the failure it prevents, its existence condition (when it is in force), and its duty trigger (the event that fires it). Mechanisms named under a rule are illustrative options, never mandates.

## Rule Birth

A rule is a standing tax on every future reader and task, so birth is evidence-gated. Deliberate adoption ratifies this portable baseline on the analytic failures stated with its rules; B1–B4 govern host-born additions and later amendments. Whole structures use their owning eligibility signal and separate adoption gate instead — STRUCTURES.md § How Structures Earn Their Existence.

**B1 — Rules are born from declared evidence, never aspiration.**
- Invariant: every host-born or amended rule names an evidence basis applicable to its scope.
- Prevents: speculative process accreting without a cost-benefit ledger, and the inverse failure of waiting for avoidable local harm before honoring a governing or credible safety requirement.
- In force: wherever this corpus is adopted. Fires: on any impulse to add or amend a rule, checklist item, marker, or mechanism.
- Admissible bases: local failure, misdiagnosis, near-miss, or repeated question; an applicable law, contract, charter, or accreditation duty; credible external evidence for the same risk; or a hazard analysis showing that the first failure's consequence exceeds a host-declared threshold. Record the evidence class and authority with the rule.

**B2 — Match rule strength to evidence strength.**
- Invariant: scope and force never exceed the declared evidence basis.
- Prevents: one anecdote becoming blanket tax, or a binding external duty being weakened merely because no local incident has occurred.
- In force: wherever this corpus is adopted. Fires: when setting or revising rule strength.
- One local incident normally justifies an entry or trigger-scoped response, not a blanket mandate. A governing requirement binds to its stated scope; an external-evidence or hazard-analysis rule is limited to the matched risk and audited early. Count independent incidents, not mentions. A structure's exact signal controls eligibility, and its separate governing-mandate or recorded protection/risk/full-upkeep gate controls adoption; this heuristic overrides neither stage.

**B3 — Choose the smallest sufficient artifact for the signal.**
- Invariant: each drift signal is answered by the cheapest artifact that removes it; a standing rule is the last resort, not the first.
- Prevents: mandates where a one-line marker would do; cleanup passes "fixing" deliberate behavior; fabricated content papering over honest gaps.
- In force: wherever this corpus is adopted. Fires: when a drift signal has cleared B1 and B2 and needs a response.
- Signal-to-artifact matching (options):
  - A deliberate deviation, surprising-but-intentional behavior, or pending freeze that pattern-matches a defect → an intentionality marker at the point of temptation ("this is deliberate because X; change it only via Y"), so absence of change reads as decision, not neglect, and the change routes to its owner.
  - Content expected but honestly absent → a stub stating its own fill condition ("add X once Y exists") — honest absence over synthetic presence.
  - An expensive-to-rediscover trap → a pitfall or registry entry in the owning operational document (STRUCTURES.md § Maps And Inventories).
  - Out-of-scope drift noticed in passing → a gap-backlog entry (METABOLISM.md § When Not To Add Process), not a fix and not a rule.
  - Recurring, cross-cutting drift → a standing rule, crystallized per B4.

**B4 — Crystallize completely or do not legislate.**
- Invariant: every installed rule is auditable — it can later be cost-tested, rescoped, or retired without archaeology.
- Prevents: vague rules with no invariant (nothing to test), no trigger (they fire never or always), and no owner (homeless or duplicated) — rules that cannot die and therefore accumulate.
- In force: wherever this corpus is adopted. Fires: when a standing rule is being written.
- A rule is complete only with all of: an imperative statement; the invariant it protects; the failure it prevents, stated analytically; its evidence basis; existence condition and duty trigger; an accountable role bound by the host; and placement in the narrowest existing owner document (PRINCIPLES.md § The Constitutional Kernel, surgical upkeep). The containing document owns the text; the bound role owes the duty.

**B5 — Installation must be discoverable: a rule its intended actor cannot reach does not operate.**
- Invariant: at the moment a duty fires, the acting person or agent is reading — or is deterministically routed to — its owner.
- Prevents: compliance-by-luck and guidance present but absent at the point of need. Never assume automation, training, a landing page, or a physical index supplies the route; verify the host's actual channel.
- Existence condition: rules are being installed into a document set. Duty trigger: installing or relocating a rule.
- Mechanisms (options): wire the owner document into the routing layer (STRUCTURES.md § Entry And Routing Layer); embed the rule in the template or procedure used at the point of action; test discoverability with a zero-context reader before calling installation done.

**B6 — Records are born dated, owned, and routed.**
- Invariant: every durable record can be freshness-checked and reached by retention and retirement sweeps.
- Prevents: undated, unowned records decaying into residue that outlives its truth — named by no index, skipped by every sweep, and misleading precisely because nothing governs it.
- Existence condition: durable records are being created. Duty trigger: creating any durable record — including persisting an expensive external consultation or analysis, which should be captured at receipt, but always as a dated, indexed, owned record with a maintenance class.
- Mechanisms (options): a host-native date or revision identity; owner and maintenance class in the record contract; index routing or the declared seed-channel pointer (STRUCTURES.md § Provenance And Decision Records).

**B7 — Record the exit at the entry.**
- Invariant: recovery, mitigation, or irreversibility is documented while the decision context is available.
- Prevents: experiments fusing into shared infrastructure until removal becomes impossible; irreversible-in-practice changes because nobody can locate the prior good state; re-diagnosing a known regression every time it bites.
- Existence condition: a mechanism, experiment, or contested decision is being installed. Duty trigger: installation or decision time — never retrospectively; also fires when a behavior is deliberately reversed, a risky stage lands, or a moving external dependency is pinned.
- Mechanisms (options): a removal recipe, host-native prior-state identifier, restore path, rollback procedure, or—where reversal is impossible—the mitigation and authority that accepted irreversibility.

## Rule Audit

Auditing is how the corpus stays cheaper than the drift it prevents. Every non-kernel rule and mechanism — including this file's — sits on the same ledger. Kernel friction bypasses this ledger and enters deliberate amendment evaluation under METABOLISM.md § Rule Death.

**A1 — The audit question: does the mechanism still cost less than the drift it prevents?**
- Invariant: every standing mechanism earns its keep on a current ledger, not a remembered one.
- Prevents: process accreting monotonically; upkeep whose upkeep dominates the work it protects.
- In force: wherever this corpus is adopted. Fires: on every audit pass, and whenever a rule is observed to be skipped, resented, or worked around — all three are evidence about cost.
- Cost = reading + obeying + maintaining. Benefit = drift prevented and governing risk discharged. Where higher authority mandates the outcome, audit and replace an expensive mechanism without purporting to retire the obligation. Otherwise a mechanism that fails the ledger has met a retirement signal — route it to METABOLISM.md § Rule Death.

**A2 — Bootstrap audit cadence, then calibrate it to bounded decay evidence.**
- Invariant: audit frequency responds conservatively to what this project's evidence can establish about staleness and detection lag.
- Prevents: audits too rare to catch decay before it misleads, or so frequent they become the churn they police.
- Existence condition: at least one maintained structure or indexed cross-cutting contract exists. Duty triggers: its adoption or activation; closing any audit; an audit becoming overdue; setting or revising stamp policy.
- At adoption of an artifact-class structure, or activation of an indexed cross-cutting contract, the bound steward records a conservative first time- or event-based audit trigger and the maximum tolerable lag. Each audit records bounded decay evidence under STRUCTURES.md § How Structures Earn Their Existence and schedules the next before closing. A clean audit is a lower bound, and an unknown invalidation time is an interval rather than a point. Retain or tighten the conservative cadence until comparable events, governing risk, or another declared evidence basis supports recalibration; never import another project's numbers.

**A3 — Dedicated realignment passes reconcile accumulated drift.**
- Invariant: divergence between documentation and reality is bounded in time — owner documents converge back to observed reality on a recurring cadence wherever per-change propagation may have leaked.
- Prevents: unbounded drift. Per-change discipline can leak and cannot alone prove zero residual drift; a system with no risk-justified backstop lets its first undetected leak compound silently.
- Existence condition: maintained documentation exists. Duty trigger: the first/next trigger recorded under A2 arrives; a burst of changes lands; an external event invalidates standing guidance; completion gates report deferred work; or measured decay says a pass is due.
- The realignment pass is its own separately scoped task — never a license attached to unrelated work, and never a substitute for the per-change loop it backstops (STRUCTURES.md § The Propagation Loop).

**A4 — Treat these warning signs as standing duty triggers.**
- Invariant: known decay modes are audited for by name, not awaited as incidents.
- Prevents: rediscovering each mechanism failure by paying for it.
- In force: wherever this corpus is adopted. Fires: each sign below, when observed, fires an audit of the mechanism showing it.
- Signs:
  - A transitional marker nobody re-evaluates — see A5.
  - A freshness stamp that stopped being bumped: the stamp now asserts freshness it does not have — repair its bump trigger or remove the stamp; a stamp without declared semantics and a bump trigger is not a freshness anchor (STRUCTURES.md § Freshness Machinery).
  - A checklist or validator with a claim-class blind spot: the artifact asserts a class of claims nothing checks, so the completion gate is overclaiming (STRUCTURES.md § Executable Guards).
  - A settled or locked decision with no owner, expiry, or unlock procedure — see METABOLISM.md § Rule Death, decay patterns (D4).
  - A recency layer that accretes then freezes: undated entries, nothing ever pruned (STRUCTURES.md § Provenance And Decision Records).
  - A rule born violated: noncompliant on its first day, so it will never be enforced — fix the state first or do not install the rule.
  - A rule whose existence condition holds and relevant trigger opportunities occur but whose duty still never fires: the trigger is wrong or the rule has no object — rescope it or retire it. Correct dormancy is not a warning sign.

**A5 — Transitional values pair their marker with a re-evaluation mechanism.**
- Invariant: provisional values are distinguishable from settled values, and each provisional value will actually be re-evaluated.
- Prevents: temporary margins ossifying into perceived design intent, and the mirror failure of premature "correction" before the awaited evidence exists. A retirement condition nobody re-evaluates is a placebo: the marker alone is write-only in practice, because nothing ever fires it.
- Existence condition: a provisional parameter or stopgap exists. Duty trigger: adopting a value known to be provisional (write side); the named evidence accruing (retire side).
- Mark the value transitional at birth, name the observable evidence that should retire or tighten it, and pair the marker with something that re-evaluates it: a scheduled check, a tracking item with a review date, an expiry that forces a decision.

**A6 — Correct the record visibly: silent rewrite makes the date a lie.**
- Invariant: the provenance layer itself does not lie — a date label on a record is a claim about what was known then, and it stays true.
- Prevents: fossilized errors cited as history; corrected records that no longer prove what was known at their labeled date, silently converting archives into unfalsifiable prose.
- Existence condition: dated records exist. Duty trigger: an audit or any reader finds a recorded claim wrong, incomplete, or stale.
- Correct it, but any in-place revision of a date-labeled record carries a visible revision marker, or the correction lands as a dated erratum or superseding entry. Within one record series, the newest dated correction controls reconstruction of what that series says; current status still resolves through observed evidence and the current owner. Record-content standards live at STRUCTURES.md § Provenance And Decision Records.

**A7 — Add audit metadata only through a verified compatible extension point.**
- Invariant: instrumentation never changes identity, signature, computation, consumption, schema validity, or retention class.
- Prevents: the audit perturbing its subject, and traceability being withheld when a safe channel exists.
- Existence condition: a maintained artifact is gaining audit metadata. Duty trigger: before adding or extending it.
- Verify owner authority, schema/consumer tolerance, integrity semantics, and round-trip behavior. If any cannot be proved, keep the metadata in a separately linked record. Validate the chosen path before relying on it and retain a recovery plan.

**A8 — Audit outputs are themselves records, caveats included.**
- Invariant: evidence produced by an audit or verification run is trusted only with its caveats attached.
- Prevents: orphan evidence artifacts acquiring authority they never earned; results reused later with no way to know what was mocked, skipped, or broken when they were produced.
- Existence condition: audits or evidence-generating work produce output that will be retained or used for a decision. Duty trigger: before that output is relied on or stored.
- This rule owns the general case. Attach a structured production record at the point of record: time or era; the method and host context needed to interpret it; a scope or per-item summary when nontrivial; and every material caveat, including simulated elements, skips, failures, workarounds, limitations, and artifacts not recommended for use. Route it through a host-approved durable channel under the governing retention regime. B6 applies like it does to every durable record.
- When another actor or process produced the output under delegation, PRINCIPLES.md § The Conduct Envelope adds the cross-actor contract, attribution, verification-depth, and reliance fields; that conditional rule does not own the solo case.

## Rule Death

Death is a designed path, not an admission of failure. A corpus that cannot retire rules can only grow.

**D1 — Demote in place while an artifact still serves readers or references.**
- Invariant: readers of a partially superseded artifact are steered to the live portion; superseded content is explicitly non-current and non-growing.
- Prevents: agents obeying dead sections as live instructions; effort and contract complexity accreting around obsolete anchors; premature deletion destroying reference points still in use.
- Existence condition: a still-used or referenced governed unit exists. Duty trigger: part is superseded, or a forward resolution becomes available.
- Mechanisms (options): a reroute banner; a frozen non-growing status. At creation record the accountable role, inbound-reference inventory, target state, and review-by event. Demotion precedes retirement only while the unit must serve readers or absorb references; an unreferenced fully superseded unit may proceed directly to D2.

**D2 — Retire any governed unit as a structured transaction.**
- Invariant: the unit — rule, mechanism, section, artifact, document, or structure — loses authority with an effective date and reason; inbound references resolve to a verified successor, an explicit no-successor/current-absence statement, or deliberate reference removal; permitted history remains reconstructable.
- Prevents: dead references, obsolete authority, fabricated successors, and retirement erasing evidence or violating governing retention/privacy/security duties.
- Existence condition: a governed unit is irreparably falsified, hazardous, superseded or deliberately not selected through an authorized owner decision, prohibited, dissolved, or no longer earns its cost. Duty trigger: the authorized owner approves retirement; kernel amendments require the host's deliberate constitutional authority, never the ordinary audit ledger.
- Record scope, authority, date, reason, evidence, reference sweep, and forward resolution. Preserve prior text or evidence when allowed; governing retention, privacy, security, intellectual-property, erasure, and legal-hold rules may require restricted escrow, redaction, a non-sensitive rationale, or destruction with only the permitted tombstone. Record irreversibility when no recovery exists. Path-bearing stubs are optional reference absorbers, owned and reviewed until their inbound list is cleared; partial rule retirement updates internal references without pretending the whole owner document died.

**D3 — Retired-for-cause mechanisms carry do-not-reintroduce prohibitions.**
- Invariant: deliberate retirements stay retired, and narrow guards stay narrow, unless someone consciously reverses the decision; the current design's non-obvious choices read as intentional, not as gaps.
- Prevents: regression-by-helpfulness — an agent seeing a symptom and resurrecting the mechanism that was deliberately removed, which the implementation alone cannot warn against; retrying remedies already exhausted; trusting a trap note after its recorded conditions ceased to hold.
- Existence condition: a mechanism has been retired or deliberately narrowed for cause. Duty trigger: writing the retirement record; the entry then governs any future work touching that surface.
- Write the prohibition where the next maintainer will look, containing: the retired design; the failure it caused; the intentionality of the current design; the exit condition under which reintroduction may be reconsidered (conditional, never absolute); the conditions under which the failure was reproduced (versions, environment); and the remedies already tried and failed — so the entry stays falsifiable and self-aging instead of becoming permanent superstition.

**D4 — Recognize the decay patterns of mechanism classes early, while retirement is still cheap.**
Each pattern below is derived from the mechanism's structure, not from any asserted history: given the structure, the decay follows. Recognize the pattern at adoption time and pre-plan the retirement.
- *Append-only logs used as long-term memory.* Structure: append-only, nothing pruned, current state mixed with history and reference material. Consequence, by construction: unbounded growth, rising read cost, and eventual abandonment — entries stop while work continues, so the log's single-source-of-truth claim fails exactly where it is trusted most. Duty: treat its decay signals — reroute banners, in-place rewrites, contradictory entries — as retirement signals. Move current truth to its verified owner and historical rationale to the seed or smallest governed dated-record response; if STRUCTURES.md § Provenance And Decision Records is eligible, decide its separate adoption gate before constructing an indexed system. Demote the log while it must absorb references, then complete D2 when forward resolution and governing retention permit.
- *A lock with no unlock owner.* Structure: a marker that stops churn on a settled decision, with no owner, expiry, or unlock procedure. Consequence, by construction: when reality reverses the decision, the falsification cannot be processed — no one is licensed to touch the marker — while its emphasis keeps earning reader trust, so the most emphatic content converges on being the most wrong. Duty: any settled or locked decision carries an owner, an expiry, or an unlock procedure. Corollary: rhetorical intensity is not freshness — current descriptive reliability requires evidence and freshness at the designated owner, while normative authority comes from governing sources, never typography.
- *Memory protocols for memoryless executors.* Structure: a bootstrap or handoff protocol that exists to carry state for executors without durable memory. Consequence, by construction: it is scaffolding, obsolete the moment durable state exists somewhere better — matured owner documents or the durable implementation itself. Duty: give every such protocol a retirement signal at birth, and audit it whenever the conditions that demanded it weaken.

## When Not To Add Process

This section is a peer of the other three, not an appendix. The strongest metabolism is the one that declines to grow.

**N1 — Extend an existing owner before creating a document.**
- Invariant: the document set grows only by deliberate, justified acts; every topic has one declared logical authority relation.
- Prevents: parallel homes splitting authority over a topic; routing-layer bloat; orphan documents that no maintenance trigger names and that therefore rot silently.
- In force: from the first owner document. Fires: on any impulse to create a new documentation file.
- A new document is an exceptional act carrying a burden of justification, discharged in exactly two ways: (a) the genuinely-new-owner criterion — a genuinely new invariant or contract with no plausible existing home; or (b) a deliberate split of an existing owner's content along size, audience, or volatility lines, routed via volatility partitioning (STRUCTURES.md § Owner Documents). Either way the act is recorded where document-set growth is governed and re-tested at the next audit. Apply the test to the content, not the framing — a document that declares itself the exception is making a claim to be tested like any other.
- Either justification permits proposing the new home; it does not substitute for STRUCTURES.md § Owner Documents. A second logical home still fires that structure's eligibility signal and requires its recorded adoption gate before the full topology contract activates.

**N2 — The automation admission rule (provisional default; audit early).**
- Invariant: every automated check validates a real contract, and its failures demand action.
- Prevents: noisy churn — a check whose output is routinely ignorable trains every reader to ignore all checks, a net loss for the whole guard layer; and prescribed-but-never-run checks, which assert coverage that does not exist (STRUCTURES.md § Executable Guards).
- In force: wherever this corpus is adopted. Fires: when proposing an automated check, generator, or sweep.
- Admit automation only where it validates a real contract without creating noisy churn. If the contract is not crisp enough to validate mechanically, fix the contract first or do not automate.

**N3 — Gap-recording is never scope license (provisional default; audit early).**
- Invariant: discovering drift never mutates the current task's scope; known drift is on the record and routed to a named future pass.
- Prevents: two opposite failures — hidden drift (a gap known to one agent, invisible to the next) and scope creep (agents "fixing" everything they notice) — plus silent force-fits that stretch contracts ad hoc.
- Existence condition: work is being done under a declared scope. Duty trigger: observing out-of-scope drift, or receiving a request the current contract or schema cannot express.
- Two forms: (a) out-of-scope drift → a dated known-gaps backlog entry naming the drift, the future pass that should absorb it, and constraints on how — a review queue, never permission to broaden current work; (b) a contract-exceeding request → an enumerated gap entry beside the contract, with the unrepresentable part delivered in an explicitly non-canonical form if needed — so contract expansion stays an intentional, reviewed act. While the full provenance structure is not active, entries land in the seed record or another governing-authority-approved current owner, below.

**The seed record — the sanctioned adoption-day channel for mandated records.**
- Invariant: every mandated record has one host-approved durable channel before the full provenance structure activates. It may be an existing register, controlled notebook, case system, database, or a new minimal file; format and cardinality are not universal.
- Prevents: homeless records and ad hoc channels unreachable by owners or retirement sweeps.
- Existence condition: governing authority selects the corpus for an authorized adoption transaction and the full provenance structure is not active. Duty triggers: selection establishes the channel; then every rule that mandates a record. Before certification the channel and its contents are pending, non-authoritative testimony owned by the adoption operator. Certification binds the exact reviewed seed/adoption-record revision through an external event identity or an atomic certify-and-status transition; an unreviewed in-place status edit is never the certified state, and certification does not change the evidence class of earlier claims.
- At selection, declare the channel's provisional fact-free route from the project landing surface, accountable steward, retention/history mechanism, purpose and negative scope, date semantics, intake fields, first review trigger, graduation/retirement path, and custody of the current applicability relation. Entry Point B may keep that route operator-held during assessment; its entry-reconciliation stage must atomically bind and verify the route from the surviving project entry before certification. This minimal channel is exempt from N1 because corpus duties require it. A fired provenance signal triggers the separate gate in STRUCTURES.md § How Structures Earn Their Existence. If the full structure is declined or undecided, preserve the seed or approved current owner and record that current status and local response. If adopted, mark `adopted — activation pending`, keep the seed as write home, migrate or designate it into the governed system, verify successor routing and reference resolution, transfer the applicability relation to its declared current owner without a discovery gap, and disposition prior records under governing retention. The verified route flip marks the structure `active`; only then may a parallel seed route retire, while its migration/disposition record remains reachable.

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
- Record the evidence, keep within scope, and apply B1: watch local anecdotes for recurrence, but route governing requirements, applicable external evidence, and consequence-based hazards through their own declared evidence path. Uncertainty never licenses defensive legislation or ignoring higher authority.

## Self-Application

This corpus is subject to its own metabolism, with one scoped exemption: kernel rules (PRINCIPLES.md § The Constitutional Kernel) govern agent conduct rather than artifacts and so carry no retirement signal — they are exempt from drift-audit-driven retirement, but they remain amendable by deliberate decision of the host's constitutional authority, executed through the Rule Death transaction (D2). Kernel friction observed in practice routes to that amendment decision, never to the ordinary audit ledger.

- Audit these five files on the same ledger as any structure (A1), on a cadence calibrated to your project's measured decay (A2).
- Extend these files rather than creating parallel policy documents; N1 applies to the corpus itself, and the corpus claims no exemption from it.
- A rule here meets warning sign A4 only when its existence condition holds, relevant opportunities occur, and its duty still never fires; valid dormancy is not decay.
- When the host project codifies its own policy superseding a file here, that is a retirement signal: demote the file in place under D1 while it remains used or must absorb inbound references; otherwise proceed directly to the D2 transaction. This applies even to this file. START.md § Corpus Self-Maintenance holds the corpus's charter-level triggers; ADOPTION.md § Traps In Both Directions covers the inverse failure of treating this corpus as an authority above your project's observed reality.
- Rules retired from this corpus for cause get do-not-reintroduce entries (D3) like anything else — with an exit condition, because a rule wrong for the project today may be earned by tomorrow's drift.
