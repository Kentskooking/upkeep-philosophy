# START.md — Entry Map For The Documentation-Upkeep Corpus

## Charter

**Role.** The single entry point and routing layer for this five-file corpus: it routes you to the file that owns your question and states the corpus's own maintenance contract.

**Audience.** Any agent or maintainer working in a project that has adopted this corpus — arriving with a task, not with time to read five files.

**This file is not** a policy document, a summary of its siblings, or a second home for any rule stated elsewhere. It holds routes and the corpus's own maintenance contract, nothing else. If a sentence here appears to disagree with a sibling file, the sibling wins.

**Maintenance class.** Living. Update triggers: § Corpus Self-Maintenance.

**Assumed environment.** The corpus assumes two things about its host, and only these: (a) project artifacts live in a version-controlled repository — teams keeping documentation in another store must name an equivalent history mechanism as their freshness anchor and certification boundary, and rules phrased in version-control vocabulary (commit, branch, tag, working tree) translate to it; (b) work may be performed by human maintainers and by automated agents operating under an execution environment — a **harness** — with configurable permissions; rules that reference agents or harness controls are dormant where no such automation exists. Vocabulary used throughout the corpus: **drift** — divergence between what maintained artifacts assert and observed reality; **harness** — the execution environment that runs an agent and enforces its permissions; **work session** — one bounded episode of work by one agent or maintainer.

**Non-overlap.** Conduct rules live in PRINCIPLES.md; the structure catalog in STRUCTURES.md; rule lifecycle in METABOLISM.md; entry paths for new and existing projects in ADOPTION.md. This file teaches none of them.

## Authority

Your project's observed, verifiable reality outranks this corpus. If a rule here contradicts what you can verify about the project in front of you, the verified reality wins — a generic rulebook enforced against reality yields documentation that is internally compliant and false. Treat the mismatch as an audit signal and route it to METABOLISM.md § Rule Audit.

Within the corpus:

1. **PRINCIPLES.md is constitutional.** Its kernel binds every task from the first commit, unconditionally; its conduct envelope binds whenever its stated conditions hold.
2. **STRUCTURES.md and METABOLISM.md are conditional layers.** Every rule in them states an existence condition and a duty trigger. A rule whose existence condition does not hold in your project is dormant — not violated. Enforcing a rule before its artifact class exists produces process without an object.
3. **ADOPTION.md is a path, not a law.** It sequences the other files' rules for two starting states; once you are past entry, the underlying rules govern, not the sequence.
4. **The more specific conditional rule governs its structure.** Where a general rule and a structure-specific rule could both apply to one artifact, apply the structure-specific one.
5. **This file carries no independent authority.** It routes. Cite the destination, never this map.

The general form of this ordering — an explicit authority order over sources, with observed reality on top — is kernel law: PRINCIPLES.md § The Constitutional Kernel.

## Reading Order

Do not read this corpus linearly, and do not load all five files. Load in dependency order and stop when your question is answered:

1. This file — § What Applies To You Today names your entry row.
2. PRINCIPLES.md § The Constitutional Kernel — the one unconditional read; it binds before, during, and after everything else.
3. The file your triage row names — enter at the named section, not at the top.
4. Any further sibling only when its own charter says your task is in its scope.

What each sibling owns:

| File | Owns |
|---|---|
| PRINCIPLES.md | Conduct binding every task (the kernel), plus conditional conduct for delegated, hazardous, or boundary-crossing upkeep work (the envelope). |
| STRUCTURES.md | The structure catalog: when each documentation structure earns its existence, its attached constitution, its decay modes, its retirement signals. |
| METABOLISM.md | Rule birth, rule audit, rule death — and when not to add process at all. |
| ADOPTION.md | The two entry paths: a brand-new project, and a project with any pre-existing documentation. |

## What Applies To You Today

| Your situation | Start at | Then |
|---|---|---|
| First commit of a new project | PRINCIPLES.md § The Constitutional Kernel | ADOPTION.md § Entry Point A: Greenfield — especially what not to create yet |
| Inherited a project with any pre-existing documentation, drifted or apparently healthy | PRINCIPLES.md § The Constitutional Kernel | ADOPTION.md § Entry Point B: Existing Project — assess before you edit |
| About to create a new document, map, index, or registry | METABOLISM.md § When Not To Add Process | STRUCTURES.md § How Structures Earn Their Existence, then the section for that structure class |
| Closing out a change that touched anything documented | STRUCTURES.md § The Propagation Loop | Pass its completion gate before reporting done |
| A rule here feels costlier than the drift it prevents | METABOLISM.md § Rule Audit | METABOLISM.md § Rule Death, if the audit confirms |
| Delegating upkeep work, or approving a delegated report | PRINCIPLES.md § The Conduct Envelope | — |
| Two documents disagree, or emphatic prose contradicts verified behavior | PRINCIPLES.md § The Constitutional Kernel (authority order) | STRUCTURES.md § Owner Documents |
| A document has gone stale | STRUCTURES.md § Freshness Machinery | METABOLISM.md § Rule Death, if demotion or retirement is due |
| A document is falsified — it asserts things observably untrue | METABOLISM.md § Rule Death | ADOPTION.md § Entry Point B: Existing Project, if found during entry triage |
| A document is unowned — no declared maintainer or maintenance contract | STRUCTURES.md § Owner Documents | — |
| Content must exist in more than one place (export, deployed copy, second surface) | STRUCTURES.md § Mirrors And Derived Copies | — |
| Recording why something changed, or correcting the record | STRUCTURES.md § Provenance And Decision Records | — |
| Tempted to add structure to feel rigorous, or to import mechanisms wholesale | ADOPTION.md § Traps In Both Directions | — |

If no row fits, read the sibling charters — each file opens by declaring what it is for and what it is not — and enter through the closest match.

## Corpus Self-Maintenance

This corpus practices what it teaches: it is itself a structure, with an adoption signal (your project's documentation must stay truthful across more than one session or agent, so truthfulness can no longer rest on one author's memory), an attached constitution (the five charters plus the rules below), decay modes (routes that no longer resolve; files left standing after the host project supersedes them), and retirement signals (stated below). Existence condition for every rule in this section: the corpus has been copied into a project. Each rule names its own duty trigger.

**The corpus is living.** Invariant: these five files describe upkeep policy your project actually operates, never an aspiration. A corpus treated as read-only reference decays into exactly the stale authority it warns against. Duty trigger: any trigger below fires — edit the corpus as part of that same piece of work.

**Audit on friction.** Duty trigger: a rule here proves wrong against observed reality, stays dormant with no prospect of activation, or costs more than the drift it prevents. Route to METABOLISM.md § Rule Audit, then METABOLISM.md § Rule Death if the audit confirms — any of these five files included. One exception: kernel rules are exempt from drift-audit-driven retirement but amendable by deliberate human decision, executed through the Rule Death transaction — kernel friction routes to that amendment decision, never to the ordinary audit ledger. METABOLISM.md § Self-Application states the full contract.

**Demote on supersession.** Duty trigger: the host project codifies its own policy owning a topic a corpus file covers. The host policy becomes the owner document; demote the corpus file in place to a route toward it, or retire it via METABOLISM.md § Rule Death. Invariant: no corpus file lingers as a competing truth beside host-owned policy. Retirement signal for the whole corpus: host-owned policy covers every topic here — this corpus succeeds by making itself redundant.

**Extend, don't create — applied to the corpus itself.** Duty trigger: an improvement to the corpus is proposed. Land it in the narrowest of these five files; a sixth file is justified only by a genuinely new invariant or contract with no plausible home in the existing five (METABOLISM.md § When Not To Add Process).

**One entry surface.** Duty trigger: a second entry file for the corpus is proposed or generated per-tool. Consolidate into this file instead, and reduce any parallel entry to a route pointing here — parallel entries drift apart and issue contradictory instructions. (Taught, with rationale, at STRUCTURES.md § Entry And Routing Layer.)

**Routes must resolve.** Duty trigger: a sibling file gains, renames, or retires a top-level section, or a file is added or retired. Update this map in the same change; a route to a section that no longer exists is drift.

**Discoverability is maintained, not assumed.** Duty trigger: adopting the corpus, or changing how agent sessions load instructions. Verify that a fresh session actually encounters this file; if your tooling does not surface it, wire arrival explicitly. A corpus no session loads does not exist. (Taught at STRUCTURES.md § Entry And Routing Layer.)

**No stamps without semantics.** These files carry no freshness stamps, because a stamp nobody bumps is worse than none (STRUCTURES.md § Freshness Machinery). Their freshness anchor is your version history from the moment of adoption — date and audit them from it. Where documentation lives outside version control, the equivalent history mechanism named under § Charter (assumed environment) is the anchor instead.
