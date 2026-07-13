# Blind Residue Audit — Phase 4 R2

**Reviewer lens:** origin-residue hunter (external, blind — only the five portable files were read).
**Files reviewed:** `portable/START.md`, `portable/PRINCIPLES.md`, `portable/STRUCTURES.md`, `portable/METABOLISM.md`, `portable/ADOPTION.md`.
**Date:** 2026-07-12.

## Scan results — what is clean

Reporting only what I can point at; the negative space matters for a residue audit, so here is what the hunt did **not** find:

- **No product, tool, or vendor proper nouns** in any of the five files. No hosting platforms, trackers, editors, CI systems, or AI products are named.
- **No tool-specific commands, flags, or filesystem paths.** Version-control vocabulary (commit, branch, tag, working tree) is used generically and is explicitly declared and given a translation clause in START.md § Charter (assumed environment, clause a).
- **No underived numeric constants.** Every number is an internal count that checks out: "twelve constitutional principles" (PRINCIPLES.md has exactly 12), "four kinds" in the activation model (STRUCTURES.md:21–26 lists 4), ADOPTION.md's watch-for table tracks STRUCTURES.md's nine structure sections one-for-one, stage numbering in ADOPTION.md § Staged order is consistent. No cadences, thresholds, or team sizes are asserted; cadence is explicitly deferred to measured decay (STRUCTURES.md:34, METABOLISM.md A2).
- **Jargon is mostly defined at point of use:** "seam" (PRINCIPLES.md:154, STRUCTURES.md:57), "sidecar" (PRINCIPLES.md:155, STRUCTURES.md:56), "harness"/"drift"/"work session" (START.md:13), "compatibility echoes" (STRUCTURES.md:157).
- **One mechanism cluster explicitly declares its single-project origin** — "Mechanisms drawn from one integration shape — port the invariants and re-derive the mechanics from your own constraints" (PRINCIPLES.md:133). That is exactly the right disclosure practice, and the corpus's own "Wholesale mechanism import" trap (ADOPTION.md:136) reinforces it.

The residue that survives is subtler: vocabulary the declared-assumptions section does not actually cover, single incidents promoted into portable rules, and a recurring motif whose density betrays one origin story. Findings below, most severe first.

## Findings

### MAJOR-1 — The corpus claims exactly two environment assumptions, but its authority apex assumes a third: an executable system with a runtime

**Where:** START.md:13 ("The corpus assumes two things about its host, **and only these**") vs. PRINCIPLES.md:18 (kernel principle 1: "**verified runtime reality** outranks every written statement"), PRINCIPLES.md:32 ("the narrowest owning **code**, live state, or **runtime evidence**"), PRINCIPLES.md:63 ("'narrowest owner' resolves to **the code itself**"), STRUCTURES.md:221 ("wired to actually run — in the ordinary **test suite**"), STRUCTURES.md:245 (propagation step 4: "**runtime behavior** and the canonical source first"), STRUCTURES.md:157 ("live-runtime facts").

**Problem:** The assumed-environment section declares (a) version control and (b) agents/harness — and asserts those are the *only* assumptions, with a translation clause for (a) and a dormancy clause for (b). But the vocabulary the rules rely on assumes a software system with executable code, a runtime, and a test suite. This assumption gets neither a declaration nor a translation clause. Critically, it is not confined to conditional rules: the *fixed apex of the constitutional authority order* — the one thing kernel principle 1 says to port ("Port the existence of an ordering and its fixed apex") — is phrased as "verified **runtime** reality." For a project without a runtime (a docs-only repository, a policy handbook, a data archive, a book manuscript — all of which satisfy declared assumptions a and b), the apex of the entire framework is undefined vocabulary. START.md:19 phrases the same apex more neutrally ("your project's observed, verifiable reality"), so the two statements of the apex do not even use the same ontology. This reads like the origin environment (a software codebase) leaking into the one rule that binds unconditionally everywhere.

**Fix:** Either (i) add assumption (c) to START.md:13 — "project behavior is observable independently of its documentation" — with a translation clause like the one given for (a) (what "runtime", "code", "test suite" translate to in non-software projects), or (ii) reword the kernel-1 apex to "verified observed reality" to match START.md:19, and confine "runtime"/"test suite" vocabulary to rules with existence conditions (which the live-runtime-facts rule already does correctly via its risk/scale condition).

### MAJOR-2 — "Operator" is load-bearing in the constitutional apex but undefined; "user" appears once as an apparent synonym

**Where:** START.md:13 (vocabulary list defines only drift, harness, work session); PRINCIPLES.md:18 (kernel 1: "a live instruction from your **operator** outranks stored prose" — part of the fixed apex); PRINCIPLES.md:84, 108 ("authorizing operator", the pivot of the entire Delegated-Work Auditing subsection); PRINCIPLES.md:88 (kernel 11: "unless **the user** explicitly directs otherwise"); ADOPTION.md:115 ("protect only the **operator** who has read them"); STRUCTURES.md:123 ("this-machine **operator** guides" — a third, arguably different sense: a human at a console).

**Problem:** The lens check "does the declared-assumptions section cover the vocabulary the rules rely on" fails here. "Operator" appears in the unconditional kernel (twice, including in the authority apex itself) yet is never defined: is it the human supervising an agent, the team lead, the CI system that launched the job, the project owner? In a human-only team adopting this corpus (where assumption b's automation is absent and its rules dormant), kernel 1 still binds — and its "live instruction from your operator" clause has no referent the corpus supplies. Meanwhile kernel 11 switches to "the user" for what appears to be the same role, and STRUCTURES.md:123 uses "operator" in a plainly different sense. This is a fingerprint of an agent-harness origin where "operator" and "user" are ambient, pre-defined terms — written *about* that world rather than *for* any project.

**Fix:** Add **operator** to the START.md:13 vocabulary list (e.g., "the human or process with live authority over the current work session; in solo human work, the maintainer themselves"), replace "the user" at PRINCIPLES.md:88 with "operator" (or define both and distinguish them), and rephrase STRUCTURES.md:123 ("this-machine operator guides") to avoid overloading the term (e.g., "machine-local runbooks").

### MAJOR-3 — "Own plan-gated integration state locally" is one project's incident wearing a rule's clothing, and its vocabulary echoes into a second file

**Where:** PRINCIPLES.md:138 (fourth bullet of § Artifact-Integrity Conduct); echoed at STRUCTURES.md:158 ("externally owned facts — vendor pricing, third-party tool behavior, **plan-gated capability grants**").

**Problem:** This bullet narrates a biography: a team needed a capability "available only under an external provider's plan or subscription tier that the project lacks," recorded "that finding and the decision not to depend on the external mechanism," and planned that "if the capability is later adopted, populate the external side from the local record and read it back to compare." That is a decision record, not a portable rule — suspiciously particular in exactly the way this audit hunts for. The section's honest single-origin disclaimer (PRINCIPLES.md:133, "Mechanisms drawn from one integration shape") does not naturally cover it, because the bullet is not a mechanism for the section's two invariants at all: plan-gating is a *dependency-availability* concern, not a *round-trip-integrity* concern (nothing round-trips in the failure it prevents — "workflow blocked on a capability the project does not hold"). It is smuggled in under a disclaimer scoped to something else. The fingerprint is corroborated by "plan-gated capability grants" surfacing in STRUCTURES.md's freshness taxonomy as if it were a generic fact class alongside "vendor pricing" — the same incident's vocabulary appearing in two files. (By the corpus's own N4, restatement across files does not add generality.)

**Fix:** Cut the bullet. Its portable content already exists in generic form at STRUCTURES.md:60 ("Optional externals defined in both states": verify availability at use time, pre-declared local fallback, degradation reported) and the no-shadow-canonical-source invariant covers the readback-verify half. At STRUCTURES.md:158, either drop "plan-gated capability grants" from the example list or gloss it generically ("capabilities whose availability an external party controls").

### MINOR-4 — The "natural-language request matching" hazard is an undeclared harness-generation assumption

**Where:** PRINCIPLES.md:145 ("the live hazard in environments where procedures are triggered by automatic, loose matching of natural-language requests, which is where this rule earns its keep").

**Problem:** This sentence is written about a specific class of execution environment — one where an automated dispatcher pattern-matches natural-language requests onto expensive procedures. START.md's assumption (b) declares agents and harness controls generally, but nothing about NL-triggered procedure dispatch; a team running plain scripted automation will find the rule's stated raison d'être alien. To the sentence's credit, it scopes itself inline ("in environments where…"), and the rule's own existence condition is generic — so this is residue-visible rather than misleading.

**Fix:** Generalize the hazard clause to "environments where procedures can be invoked by loose or automatic matching of requests, rather than by deliberate selection," or extend START.md assumption (b) to name automatic procedure dispatch among harness properties (inheriting its dormancy clause).

### MINOR-5 — "Auto-loaded instruction files" is a structural dependency of Entry Point B, but the concept is never declared

**Where:** ADOPTION.md:83 (tranche priority: "auto-loaded and high-traffic documents first"), ADOPTION.md:86 (assessment step 2: "auto-load mechanisms that surface it to fresh sessions"), ADOPTION.md:115 (hazard priority is keyed entirely to "an auto-surfaced instruction file"), ADOPTION.md:122, ADOPTION.md:129; START.md:85.

**Problem:** The idea that tooling automatically injects certain instruction files into fresh work sessions is a fingerprint of a particular tooling generation (agent-harness instruction files). It is load-bearing: Entry Point B's triage priority, its reference-mapping step, and its *only* exception to assessment-precedes-construction are all keyed to it. START.md's assumption (b) covers "agents and harness controls" and grants dormancy where automation is absent, but never names instruction auto-loading, so a reader cannot tell from the declared assumptions that this concept is part of the contract vocabulary.

**Fix:** Extend START.md:13 assumption (b) by one clause: "…including, where present, tooling that automatically surfaces designated instruction files to fresh sessions" — which puts the hazard-priority rule squarely under the existing dormancy clause.

### MINOR-6 — "Sidecar allowlists" is a single architecture pattern promoted to a named catalog clause

**Where:** STRUCTURES.md:56; restated in the envelope index at PRINCIPLES.md:155.

**Problem:** Among owner-document clauses that are all artifact-generic (charters, exclusions, maintenance contracts, boundaries), one clause is dedicated to a specific deployment pattern, with incident-grade detail: "including deliberately unused **near-miss interfaces** as declared negative space." That phrase reads like the postmortem of one hidden-coupling event in the origin project. The clause is dormant-conditional and defines its term inline, so it cannot mislead — but it is the most biography-shaped entry in the catalog.

**Fix:** Fold it into "Declared exclusions" (STRUCTURES.md:50) as an illustrative case ("e.g., an auxiliary component beside a core documents its dependency surface as an allowlist, unused near-miss interfaces included"), and drop the dedicated bullet at PRINCIPLES.md:155 or generalize its label to "dependency surfaces of coupled components."

### MINOR-7 — The external-identifier-churn motif recurs in four places; the density reads as one origin incident amplified

**Where:** STRUCTURES.md:112 (Maps adoption signal: "a migration class recurs because external identifiers move on their own schedule"), STRUCTURES.md:131 ("Blast-radius inventories … an external identifier is added, renamed, removed, or re-versioned"), STRUCTURES.md:158 (externally owned facts), METABOLISM.md:62–63 (B7: "a moving external dependency is pinned"), METABOLISM.md:103–104 (A5, pinned/provisional values).

**Problem:** Each instance is individually well-generalized (any project consuming versioned vendor APIs fits). But the same drift story — an external party renames/re-versions identifiers on its own schedule and the project scrambles — appears as an adoption signal, a dedicated inventory rule, a fact class, and two lifecycle rules. That density is a fingerprint: one project evidently paid heavily for external-identifier churn. By the corpus's own N4 ("count incidents, not mentions"), the recurrence adds no generality; it does add reading weight, which slightly distorts the catalog's implied risk model for adopters whose dependencies are stable.

**Fix:** No content change required. Consider making one location (Blast-radius inventories) the owner of the motif and converting the other mentions into cross-references, so the motif reads as one rule cited elsewhere rather than four parallel rules.

### MINOR-8 — "A request as submitted plus the request as executed" — one system's fingerprint used as a canonical example, twice

**Where:** STRUCTURES.md:47 (One canonical source per duplicated fact: "two languages, prose plus code, **a request as submitted plus the request as executed**"); STRUCTURES.md:76 (the entire "Requested versus effective" clause).

**Problem:** In the example triple at line 47, the first two members are universal genres of duplication; the third is oddly particular — it presupposes a system with a request-translation/defaulting pipeline, the exact system the "Requested versus effective" clause (line 76) was evidently written about. Using the same specific system twice — once as a rule (fine; it is duty-triggered and dormant elsewhere) and once as a supposedly generic example — is how a biography colonizes a catalog.

**Fix:** At line 47, replace the third example with a genre-level one (e.g., "a value in configuration plus the same value quoted in prose") and let line 76 carry the requested-vs-effective case with a cross-reference.

### MINOR-9 — "Self-describing machine artifacts" prescribes one artifact-pair's shape as if it were the class

**Where:** STRUCTURES.md:118 ("ships a uniform entry schema documented in **a named human companion guide**, with **the most safety-critical doctrine embedded in the artifact itself**").

**Problem:** The rule's invariant (policy travels with the data) is generic, but the stated mechanism — a machine file paired with a named companion guide, doctrine embedded in the data — describes one specific registry-plus-guide arrangement from somewhere. Unlike the envelope's mechanism lists, this section carries no "illustrative option" marker (STRUCTURES.md's charter does not extend PRINCIPLES.md's blanket mechanisms-are-illustrative disclaimer to attached constitutions), so the companion-guide shape reads as mandated.

**Fix:** Rephrase to the invariant: "documents its entry schema for human readers, and embeds its most safety-critical policy in the artifact itself so the policy travels even when only the machine file is loaded" — dropping "a named human companion guide" as the required vehicle.

### MINOR-10 — Kernel 9 offers exactly one "illustrative" permission topology, and it is recognizably one harness's model

**Where:** PRINCIPLES.md:74 ("One illustrative topology: wide read access with a minimal default write surface, widened only in a declared mode tied to the task type").

**Problem:** Correctly labeled illustrative — but it is the only topology offered, and it precisely describes a specific agent-harness permission design (broad read, narrow write, mode-gated widening). A single "illustration" in a constitutional rule functions as a default recommendation. Faint residue; the label mostly defuses it.

**Fix:** Either add a second, structurally different illustration (e.g., "or: per-directory write grants issued per task") or drop the illustration and leave the rule's mechanism to the harness pairing already mandated in the same principle's closing sentence.

### MINOR-11 — Two terms are used before their defining sections, without pointers

**Where:** STRUCTURES.md:63 ("Charters erode as **recency content** accretes" — defined only at STRUCTURES.md:188, "Recency layers are dated and pruned"; the parallel use at STRUCTURES.md:102 does carry a pointer); STRUCTURES.md:30 ("**temporal-class** assignment" — the temporal classes are defined at STRUCTURES.md:178, § Provenance And Decision Records).

**Problem:** In a corpus that is elsewhere rigorous about defining or pointer-referencing terms at first use (seam, sidecar, harness all get inline definitions), these two forward references are gaps: a reader routed directly into § Owner Documents or § How Structures Earn Their Existence (which the routing model explicitly encourages — "enter at the named section, not at the top") meets both terms cold.

**Fix:** Add "(§ Provenance And Decision Records)" after both uses, matching the treatment already given at STRUCTURES.md:102.

### MINOR-12 — "Two counts of the same property disagree" is an incident-grade detail promoted to adoption-signal rank

**Where:** STRUCTURES.md:216 (Executable Guards adoption signal: "…or two counts of the same property disagree"); STRUCTURES.md:224 ("Contested counts mean no validator exists").

**Problem:** The other adoption signals in the catalog are broad drift classes; this one is a very specific scene — two documents citing different counts of the same thing — that reads like a particular argument someone once had (the rule even prescribes the aftermath: "until then, cite neither number as exact"). The rule is analytically justified ("a mechanically decidable property"), so it stands on its own; but its promotion into the section's adoption signal, coordinate with whole drift classes, is a residue-shaped emphasis choice.

**Fix:** Acceptable as-is; alternatively demote the count-dispute case out of the adoption signal (leaving "a maintained artifact asserts machine-checkable claims" to cover it) and keep "Contested counts" as the duty-triggered clause it already is.

## Verdict

No blockers. The corpus is unusually clean at the surface level a residue hunt normally feasts on — zero proper nouns, zero commands or paths, zero unexplained numbers — and it visibly knows about the porting problem (the "one integration shape" disclaimer, the hotspot-list "never import another project's," the "Wholesale mechanism import" trap). The residue that remains is second-order: (1) the declared-assumptions contract is narrower than the vocabulary the rules actually stand on — "runtime" at the constitutional apex, "operator" undefined, instruction auto-loading undeclared; and (2) a handful of single incidents from the origin project (plan-gated capability, sidecar near-miss interfaces, requested-vs-effective, count disputes, identifier churn) are promoted into or echoed across the portable text with more prominence than a generic derivation would give them. All are repairable with local edits; none requires restructuring.
