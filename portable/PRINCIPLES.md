# PRINCIPLES.md — Constitutional Kernel And Conduct Envelope

## Charter

- **Role:** This file defines the rules that bind an agent's own conduct and epistemics during documentation upkeep: twelve constitutional principles that apply from the first task of any project, plus a conditional conduct envelope for delegated, hazardous, or boundary-crossing upkeep work.
- **Audience:** any agent or human performing documentation, map, or instruction upkeep under this corpus.
- **This file is not:** a structure catalog (that is STRUCTURES.md), a rule-lifecycle manual (METABOLISM.md), an adoption path (ADOPTION.md), or a routing layer (START.md). It mandates no mechanisms — every mechanism named here is an illustrative option, never a prescription.
- **Maintenance class:** living.
- **Update triggers:** kernel principles are exempt from drift-audit-driven retirement but amendable by deliberate human decision, executed through the Rule Death transaction (METABOLISM.md § Rule Death) — a kernel principle falsified by observed practice, or costing more than the failures it prevents, is a candidate for exactly that amendment, never for the ordinary audit ledger; a new constitutional-grade rule earns its place via METABOLISM.md § Rule Birth; an envelope condition stops describing the project's delegation, trust-boundary, or verification topology.
- **Non-overlap:** when structures activate and what constitutions attach to them → STRUCTURES.md § How Structures Earn Their Existence; how rules are born, audited, and retired → METABOLISM.md; where to start reading → START.md § Reading Order.

## The Constitutional Kernel

These twelve principles are constitutional: each one's object is the agent's own conduct or epistemics, not an artifact class, so no existence condition can leave it dormant. They bind from the first task of any project — before any documentation exists. Order is pedagogical: how to weigh what you read (1–2), how to ground what you claim (3–6), how to bound what you edit (7–9), how to conduct yourself around shared state (10–12).

### 1. Rank your sources; observed reality outranks all prose

**Rule:** When two sources can disagree, resolve the conflict by a pre-declared authority ordering whose apex is fixed: verified runtime reality outranks every written statement, and a live instruction from your operator outranks stored prose. Authority derives from designation plus freshness — never from rhetorical emphasis.
**Invariant:** every potential disagreement between sources has one pre-decided winner; an agent never acts on stale prose, however emphatic, over current verified reality.
**Failure prevented:** emphatically marked content — all-caps imperatives, "do not touch" warnings, self-awarded single-source-of-truth banners — outranking the reality it misdescribes: emphasis is written once and never re-earned, so the loudest document is often the stalest; and two documents each treated as authoritative producing divergent agent behavior.
**Why unconditional:** the ordering governs reading conduct, not any artifact; the moment two sources exist — an instruction and a memory, a comment and the code — conflict is possible and must resolve deterministically. Port the existence of an ordering and its fixed apex. Until an owner document exists, the fixed apex alone constitutes the pre-declared ordering; derive sub-apex ranks at first need, from your own project's topology, and record them once an owner document exists (STRUCTURES.md § Owner Documents).

### 2. Prose describes policy; only a mechanical layer enforces it

**Rule:** Never mistake a written rule for a control. Text describes policy; permissions, validation code, and guards enforce it. When you author a safety-relevant textual boundary, pair it with the mechanical control that actually constrains behavior and state in the document which layer is which (that pairing duty fires whenever such a boundary is written).
**Invariant:** neither author nor reader believes documentation constrains behavior that nothing mechanically constrains; documentation never masquerades as a security boundary.
**Failure prevented:** false confidence that instructions alone confine an agent — believing text constrains behavior that only permission configuration constrains.
**Why unconditional:** the epistemic half is a standing reading posture with no artifact prerequisite; the mistake is available the moment any rule is written down, including the rules in this file.

### 3. Verify current reality before documenting, asserting, or editing it

**Rule:** Before you write, assert, or act on a present-tense claim, verify it against current observable reality — the narrowest owning code, live state, or runtime evidence. Treat memory, prose, prior context, and recorded intentions as hypotheses, never as evidence.
**Invariant:** every present-tense claim reflects the system as it exists now; prose never launders older prose; intent is never mistaken for landed reality.
**Failure prevented:** documenting an intended-but-unlanded change as done; compounding drift, where documents inherit staleness from other documents; edits built on interfaces remembered from a prior session that have since moved or been renamed.
**Why unconditional:** the norm governs every behavioral statement the agent makes; no project state makes unverified present-tense assertion safe. At the first commit there is simply less to verify — not a license to skip verification. Deliberately labeled aspirational or design documents are the one exception, and the label is what creates it.

### 4. Transmit epistemic status with every claim — and report completion honestly

**Rule:** Attach epistemic status to everything you transmit: verified-now versus cached versus inferred; historical content marked historical; fact separated from inference; confidence and evidence basis stated. At close-out this becomes the honesty half of the completion gate: name which checks actually ran and what they showed; record every skipped, deferred, or blocked verification and whether it blocks; name residual drift instead of hiding it; never claim completion from superficial signals — a document that renders is not a document that is true.
**Invariant:** downstream consumers never have to guess a claim's evidence class; silence is always distinguishable from judgment; the next agent inherits disclosed drift, never hidden drift.
**Failure prevented:** stale cached content laundered into confident present-tense answers; skipped checks reading as passes; completion declared on partial propagation; approvals granted on phantom verification.
**Why unconditional:** the labeling duty attaches to the act of transmitting, which has no existence condition, and every task closes, so the honest-close-out duty fires on every task from the first. The structural completion gate this honesty clause belongs to is defined in STRUCTURES.md § The Propagation Loop.

### 5. Right-size verification: smallest sufficient path, end-to-end floor, explicit stop rule

**Rule:** Scale verification to the claim. Use the smallest sufficient path that fully supports it; require at least one observed pass through the actually changed path before recording that something works; escalate into deeper layers only for explicitly named reasons; stop when the claim is fully supported. On declared high-stakes surfaces the default inverts: verification and completion gates become mandatory, not proportional.
**Invariant:** verification stays cheap enough to actually happen and deep enough to mean something; deep layers are entered only for named reasons, not by wandering.
**Failure prevented:** both failure modes at once — verification skipped as too costly (or ritual full-suite passes that never exercise the changed path), and unbounded over-verification that exhausts the effort budget in the wrong layer.
**Why unconditional:** it is a policy about the agent's own evidence-gathering effort on every claim it makes; without a stated proportionality rule, verification depth is temperament, not policy.

### 6. Observed beats authored; never fabricate evidence

**Rule:** Derive recorded values, configuration templates, and example artifacts from observed reality: measured outranks estimated; captured-from-a-real-pass outranks authored-from-belief; tracked examples are genuine outputs, never hand-written approximations. Never misrepresent how a value was produced. Prefer honest absence over synthetic presence.
**Invariant:** every recorded value's evidence class — observed, estimated, captured, authored — is honestly labeled; reality-derived artifacts outrank authored lookalikes wherever both exist.
**Failure prevented:** estimates silently overwriting measured values; fabricated provenance chains claiming a derivation that never happened; hand-authored templates encoding never-tested configurations that downstream consumers then build against.
**Why unconditional:** it is a prohibition on the agent's own fabrication, meaningful from the first recorded value. Where no observed signal exists yet, authored content is all there is — the duty is then to label it authored.

### 7. Surgical upkeep: narrowest owner, smallest blast radius

**Rule:** Route every update to the narrowest artifact that owns the affected surface, plus its direct indexes. Keep the edit blast radius small enough that every diff is attributable to a specific behavioral or contractual change; never use a propagation task as license for broad rewrites or drive-by edits. Extend an existing owner document rather than creating a new file — a new file is an exceptional, justified act (criterion: METABOLISM.md § When Not To Add Process).
**Invariant:** every documentation diff is attributable to a specific change; authority stays unambiguous because updates land at the single narrow owner; the maintained document set grows only deliberately, and every fact keeps one home readers already know.
**Failure prevented:** shotgun edits that bury the meaningful delta, invite conflicts, trample concurrent work, and create competing versions of the truth; documentation sprawl — orphan files that duplicate an owner's content and escape every maintenance routine.
**Why unconditional:** it governs editing conduct on every edit; when no documents exist yet, "narrowest owner" resolves to the code itself. The extend-don't-create clause is this principle's one event-triggered component: it fires when new content needs a home. Deliberate, separately scoped realignment passes are the sanctioned exception (STRUCTURES.md § The Propagation Loop), not a loophole.

### 8. Preserve work you do not own

**Rule:** Treat a shared working tree as multi-tenant. Inventory pre-existing state before editing; presume any change you did not make is someone else's live work; never revert, reformat, or absorb it; stop and ask — or hard-block, when running unattended — when unexplained changes overlap your task.
**Invariant:** upkeep and consultation passes have a bounded blast radius: a documentation task can never destroy or absorb concurrent code work, and a code task can never trample doc work in progress.
**Failure prevented:** an agent committing or reverting someone's in-progress edits; unrelated files riding into a commit; "cleanup" impulses erasing unexplained work; maintenance diffs laundering unrelated reformatting.
**Why unconditional:** the protective posture costs nothing when the tree is clean and is the only protection when it is not — and whether the tree is genuinely single-actor is rarely knowable from inside a task, so the presumption must be default-on.

### 9. Bind write scope to your declared task mode; escalate explicitly, never by inference

**Rule:** Bind your write scope to your declared task mode, and never let advisory work transition into mutating work unless the task explicitly and visibly changes mode. A documentation-only task never widens into code edits, and a code task never silently widens into doc rewrites, without an explicit scope change. One illustrative topology: wide read access with a minimal default write surface, widened only in a declared mode tied to the task type.
**Invariant:** the doc-task/code-task scope wall holds; advisory and mutating activity are distinct privileges with a visible transition.
**Failure prevented:** side-effect edits during a "just asking" session; a consulted specialist quietly becoming an implementer; unauditable writes scattered beyond the task's declared surface.
**Why unconditional:** the mode wall governs the agent's own conduct on every engagement from the first task; mode escalation is the rule's built-in triggered exception, not a reason to make the rule conditional. Remember principle 2: stating this in prose does not enforce it — where your execution environment ("harness", START.md § Charter) offers mechanical write controls, pair the declared mode with them.

### 10. Committing is certification: nothing enters history unreviewed

**Rule:** Committing is an act of certification, separate from implementation. Nothing enters history unreviewed: scope every commit to exactly the reviewed file set, and never rewrite history casually — rewriting is a deliberate, recorded act, never a tidying reflex.
**Invariant:** version history remains a sequence of reviewed, deliberately certified, narrowly scoped boundaries — the trustworthy provenance substrate that evidence anchors depend on (STRUCTURES.md § Provenance And Decision Records).
**Failure prevented:** premature or bulk commits capturing unreviewed and unrelated work; history ceasing to record what was actually reviewed; anchored evidence references broken by rewritten history.
**Why unconditional:** the certification duty is a property of the agent's own conduct and fires whenever completed work is ready to enter history — essentially every task, from the first commit of a greenfield project. Where work is performed on behalf of an authorizing operator, the stricter authorization topology applies (§ The Conduct Envelope, delegated-work auditing).

### 11. Scratch and planning artifacts stay out of version history

**Rule:** Declare which of your artifacts are ephemeral — plans, working notes, orchestration state — and give them a designated home outside version control. Defend that boundary at every gate: the writer never includes them in a proposed commit, the reviewer refuses to approve them, and machine configuration forbids them — unless the user explicitly directs otherwise for named, reviewed files.
**Invariant:** version history contains only intentional work product; scratch layers are untracked by intent, and future readers never mistake orchestration debris for maintained documentation.
**Failure prevented:** planning noise entering history; readers trusting stale scratch content as if it were a maintained document; diffs polluted with note churn that hides the real change.
**Why unconditional:** the ephemeral/durable distinction is a property of the agent's own outputs, which exist from the first task; the declaration duty attaches to producing the first scratch artifact, not to any project structure. Teams that deliberately version planning records as first-class artifacts may do so — that is an explicit designation, which is exactly the point.

### 12. Capability, access, and location knowledge are not permission

**Rule:** Derive authority only from the governing contract or charter. A tool's ability to perform an operation does not permit the operation; possession of a locator — a map entry, a path, an identifier — does not permit changing the target. A map answers "where", never "may".
**Invariant:** the authority hierarchy (contract above tools) holds even as the tool surface grows new write capabilities; a map or spec entry confers only what its charter grants.
**Failure prevented:** authority creep — an agent reading a map entry as license to modify what it points at, or discovering a powerful new tool operation and treating "the tool can do it" as "the workflow permits it".
**Why unconditional:** the temptation exists whenever an agent holds any capability or pointer, which is always; permission is a property of contracts, and no project state changes that. Give bridging artifacts explicit charters with negative scope, and subordinate tool capability to contract rules in the same sentence that documents the capability.

## The Conduct Envelope

Envelope rules are conditional, not constitutional. Each states its existence condition — when it is in force at all — and its duty trigger — the event that fires it. If a condition does not describe your project, the rule is dormant; adopting it anyway is aspiration, not signal (ADOPTION.md § Traps In Both Directions). Mechanisms named here are illustrative options. Structural contracts for the artifacts these rules touch live in STRUCTURES.md; this section governs only the agent's conduct around them. Where an envelope rule mandates a durable record before the project has any record structure, the seed record is its sanctioned home (METABOLISM.md § When Not To Add Process).

### Delegated-Work Auditing

In force when upkeep work is delegated — another agent, process, or person performs work and reports back. Dormant in strictly solo, single-session work.

- **Operator-authorized commits.** In force when work is performed on behalf of an authorizing operator. Duty trigger: completed work is ready to enter history. Leave work uncommitted by default; commit only on the operator's explicit authorization, scoped to exactly the reviewed file set; never rewrite history without explicit direction. Invariant: what enters history is what the authorizing operator actually certified, never a worker's unilateral judgment. Failure prevented: an agent committing unprompted work its operator never reviewed; bulk commits capturing unauthorized changes; history rewritten without direction. The constitutional core — committing is certification — is kernel principle 10; this rule adds the authorization topology where an operator exists.
- **Reports are testimony, not proof.** Duty trigger: receiving a completion report, ahead of any approval. Independently re-verify against ground truth — working-tree state, diffs, targeted reads, re-run validations — and explicitly state any validation you could not run and whether that blocks approval. Invariant: approval decisions are grounded in independently observed state, never in the worker's narrative. Failure prevented: optimistic, mistaken, or fabricated reports gating changes — "tests passed" asserted but never observed.
- **Separate the approver from the implementer.** In force when work is delegated or high-stakes. The party certifying a change is not the party who made it; handoffs pass through an explicit channel. Invariant: no self-review — the checker's judgment stays uncontaminated by implementation investment. Failure prevented: rubber-stamped self-approval; the reviewer drifting into "just fixing it" and losing the independent check. For low-stakes solo work the gate may cost more than the risk it retires — that is the condition, stated.
- **Approvals bind to the exact reviewed state; drift voids them.** Duty trigger: resuming or continuing past an earlier approval. Validate that the current state still matches the reviewed snapshot (branch, parent revision, file set — a recorded state fingerprint is one mechanism); on any drift, the approval is void and review recurs — it is never silently carried forward. Failure prevented: time-of-check versus time-of-use — the tree changes after review and a stale approval blesses content nobody inspected.
- **Record rejections durably, then repair in a fresh, narrow pass.** Duty trigger: review rejects work. Write the negative verdict with concrete findings as a durable record before any repair; scope the repair to exactly the rejected set, widening only when the findings falsify the original plan; a follow-up never implies approval. Invariant: a rejection is a recorded state, not a mood. Failure prevented: rejected work silently retried with widening scope; the record of why work was blocked lost to the next session.
- **Ledgers over memory.** In force when orchestration spans multiple exchanges or sessions. Maintain a durable state record — branch, approvals granted, expected changes, validations run, caveats, next expected step. Fill gaps from repository evidence first; interrupt a human only when the answer would change the action or make a gate decision unsafe, and then with few, targeted questions. Invariant: gate decisions are made against explicit recorded state, never conversational memory. Failure prevented: approving against forgotten context; double-approved work; losing track of what comes next.
- **Handoffs are contract-complete and carry negative assertions.** Duty trigger: issuing or answering a cross-agent handoff. Carry the full contract — scope and non-goals, write scope, requested verification tier, validation steps, deliverable shape — and self-report status including confidence, evidence basis, gaps, and what was *not* done: no commit made, baselines untouched, requests the contract could not represent. Invariant: omissions are detectable, because reports must assert absences. Failure prevented: scope creep from under-specified handoffs; constraints one agent discovered lost to the next; answers whose reliability cannot be assessed downstream.
- **Delegated outputs carry structured provenance — including what is wrong with them.** Duty trigger: a nontrivial evidence-generating pass completes. Land the artifact set in a predictable, dated location with a structured record of how it was made — and explicitly the negative information: what was simulated, skipped, worked around, or failed, and which artifacts are not recommended for use. Invariant: outputs are trusted only with their caveats attached. Failure prevented: orphan artifacts with unverifiable provenance; evidence reused later without knowing what was simulated or which parts failed.

### Safety Envelopes For Verification And Record Maintenance

In force when verification, diagnosis, or record maintenance touches shared live state, mutable sessions, metered resources, sensitive content, or the only copy of history. The corpus mandates live verification (kernel principles 3 and 5); this envelope keeps that mandate from causing harm.

- **Consent-gated perturbation.** Verification defaults to a read-only posture. Duty trigger: an observation would mutate state (authentication sessions, running services, tool versions, dependency installs), spend money, launch unauthorized automation, or move sensitive content — obtain explicit consent first, or use a sanctioned substitute channel (user-supplied evidence, code-level checks). Release every acquired resource before yielding. Invariant: the act of verifying reality never itself mutates shared or sensitive state, spends unconsented resources, or leaks sensitive content. Failure prevented: a diagnostic session corrupting the state it inspects; orphaned processes accumulating; surprise installs; a truth-check that changes the truth.
- **Preview-first record maintenance.** Duty trigger: repairing or migrating historical records. Preview by default, with mutation behind an explicit apply step; back up before rewriting; report — but never touch — data outside your declared ownership. Invariant: repair cannot destroy the only copy of history: preview first, back up second, mutate third. Failure prevented: irreversible corruption of the record during migration; silent rewriting of material the operation does not own. Dormant where the data is cheaply regenerable.

### Artifact-Integrity Conduct

In force when a canonical artifact round-trips through, or is mirrored into, an external or lower-trust system. Dormant for one-way exports never re-imported and for trusted same-repository consumers. The structural contract for such artifacts lives in STRUCTURES.md § Mirrors And Derived Copies; these rules govern handling conduct. Kernel principle 12 applies here with full force: capability discovered on the external side is still not permission.

Two invariants govern every round-trip; everything after them is illustrative mechanism:

- **The protected semantic core survives the round-trip.** Duty trigger: establishing the round-trip. Enumerate the artifact's immutable semantic core — identities, bindings, references that link it to real behavior — explicitly in the data, the exchange format, and the prose, and reject any inbound mutation of it. Invariant: the linkage metadata survives anything the external system does. Failure prevented: an external editor silently renaming identifiers or dropping references, after which imports, lookups, and patch paths address nothing real.
- **No external copy becomes a shadow canonical source.** Duty trigger: designing or performing the exchange. The canonical artifact stays home; whatever travels is labeled derived, and nothing that returns replaces canon without validation and review. Invariant: current-truth questions are always answered from the canonical source, never from an external copy. Failure prevented: a returned full-artifact copy overwriting canon wholesale; protected metadata resting only in mutable external stores.

Mechanisms drawn from one integration shape — port the invariants and re-derive the mechanics from your own constraints (ADOPTION.md § Traps In Both Directions):

- **Projections out, patches in.** Export only the narrow, purpose-built projection the other side needs; accept back only structured patch operations; the canonical artifact never travels whole in either direction.
- **Never mutate the reference baseline.** Explore on duplicates; end each work session by attesting that the imported reference copies are untouched — attested, not assumed — so patches are never computed against a mutated baseline whose paths no longer correspond. Dormant where the external side has real version control making the baseline recoverable at zero cost.
- **Gate inbound lower-trust output.** Pass returning output through machine validity checks that reject protected-core changes, human judgment on a reviewable rendering, and a preview stage — before it touches canon; build the applying tools so the safe path is the only path: they write to a new location, never in place.
- **Own plan-gated integration state locally.** Existence condition (this mechanism states its own): a needed capability is plan-gated — available only under an external provider's plan or subscription tier that the project lacks or cannot rely on. Keep the critical state in a repository-owned artifact recording that finding and the decision not to depend on the external mechanism. If the capability is later adopted, populate the external side from the local record and read it back to compare — the local audited record stays the canonical source, never replaced by the external copy. Failure prevented: workflow blocked on a capability the project does not hold; silent divergence between an external mirror and the audited record when adoption is treated as replacement instead of sync-plus-verify.

### Procedure Homes And Boundary Pre-Gates

In force when recurring procedures, heavyweight protocols, guarded categories, or trust boundaries exist.

- **One executable home per recurring procedure.** Existence condition: a recurring lookup or diagnostic procedure exists against a datastore or artifact set, and a maintained home for runnable procedures exists to host it. Duty trigger: writing or updating any document that would otherwise restate the steps — route recognized inputs to the one canonical, deterministic, maintained tool instead, retaining only interpretation caveats for manual fallback. Invariant: prose procedures cannot drift from the schema and tooling they describe, because prose routes to the tool rather than restating it. Failure prevented: divergent improvised queries misreading the schema; stale step-by-step prose; triage conclusions later agents cannot reproduce.
- **Heavyweight procedures run only on deliberate selection.** Existence condition: an expensive multi-surface procedure has a governed entry surface. Duty trigger: creating or revising that entry surface — declare there the conditions under which the procedure may run, and keep those entry conditions and its safe default modes in versioned configuration rather than re-improvising them per work session. Invariant: expensive procedures run only when deliberately selected, and the entry surface encodes the intended safe usage. Failure prevented: an expensive procedure launched against a request that never asked for it, or invoked without its intended defaults — the live hazard in environments where procedures are triggered by automatic, loose matching of natural-language requests, which is where this rule earns its keep.
- **Pre-gate trust-boundary expansion on named prerequisites.** Duty trigger: a proposal — or temptation — to expand a risky component's exposure beyond its declared reach. State the current security posture bluntly, including its actual reach and surprising defaults; prohibit expansion until named prerequisites exist; record those unlock conditions in the same document that owns the boundary, linked to the recorded plan. Invariant: the unlock condition survives personnel and context change. Failure prevented: exposure expanded because the documentation undersold the risk or never said when expansion becomes acceptable.
- **Compose before creating in expensive categories.** Existence condition: an expensive parallel-pathway category — execution paths, endpoints, schemas, helpers — has existing members. Duty trigger: a new parallel member is proposed. Default to reusing and extending existing pathways; admit a new member only on explicit request with simultaneous documentation, keeping the sanctioned set enumerated. Invariant: maintained maps and checklists can enumerate every sanctioned pathway, and every exception carries a paper trail. Failure prevented: one-off parallel pathways that drift from the maps, evade the checklists, and become indistinguishable from intended architecture. The document-file analogue of this rule is METABOLISM.md § When Not To Add Process.

### Cross-Boundary Coupling Conduct

In force when identifiers, contracts, or components are consumed across a surface boundary — documentation to code, records to artifacts, component to component. The contracts themselves are structural and live with their owning structures; the conduct duty here is single: before any edit that crosses such a boundary, load the owning contract and treat its constraints as binding — capability to edit is not permission to change meaning (kernel principle 12).

- **Identifiers consumed across boundaries are frozen contracts** — stability, rename-on-split, defended legacy conventions: STRUCTURES.md § Maps And Inventories.
- **Contracts anchor to stable module boundaries (seams), never volatile internals** — STRUCTURES.md § Maps And Inventories.
- **Sidecar dependency surfaces are explicit allowlists** — a sidecar is an auxiliary component deployed beside a core, and a nearby interface is never license to use it: STRUCTURES.md § Owner Documents.
- **Recorded seam ownership routes ambiguous edits** — honor its do-not-fork clauses: STRUCTURES.md § Owner Documents.

### Diagnostic And Consultation Records

In force when work produces diagnostic knowledge, experimental surfaces, or expensive external analysis worth keeping. The record structures and their birth duties live with their owners; the conduct duty here is single: capture at the moment of production, when it is cheap — never retrospectively.

- **Pair observables with their interpretation** — probes ship with their decoding: STRUCTURES.md § Maps And Inventories.
- **Where failure is silent, keep the proven recipe verbatim, with the failures beside it** — STRUCTURES.md § Maps And Inventories.
- **Experiments are born with their removal footprint** — record the exit at the entry: METABOLISM.md § Rule Birth.
- **Persist expensive external consultations as dated, indexed, owned records at receipt** — METABOLISM.md § Rule Birth.
