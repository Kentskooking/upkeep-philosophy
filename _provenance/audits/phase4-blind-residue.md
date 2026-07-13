# Phase 4 Blind Review — Origin-Residue Hunt

**Reviewer:** blind-residue (external, isolated)
**Date:** 2026-07-12
**Scope:** exactly five files read — `portable/START.md`, `portable/PRINCIPLES.md`, `portable/STRUCTURES.md`, `portable/METABOLISM.md`, `portable/ADOPTION.md`. Nothing else in this repository or elsewhere was read. I have no knowledge of how the corpus was produced.
**Lens:** fingerprints of the producing context — proper nouns, tool-specific mechanics, biography-grade specificity, stack assumptions, idioms requiring unstated context, vocabulary used before definition.

## Verdict

The corpus is impressively scrubbed at the surface level: no product names, no vendor names, no literal commands, no file paths, no unexplained numbers. But the producing context is still legible through the wallpaper. Reading only these five files, I can reconstruct with high confidence that the corpus was distilled from: **an AI coding agent operating in a git repository, under a harness that auto-loads per-tool instruction files, with skill/command trigger configuration, at least one painful round-trip integration with an external SaaS tool that had plan-gated ("entitlement") features, a vendor whose external identifiers were renamed/removed/re-defaulted on its own schedule, a span-anchored machine-readable code map with automated anchor validation, and an append-only log document that decayed.** None of that is declared as an assumption; much of it is presented as universal law. No finding rises to blocker — nothing here would outright halt or actively deceive an adopting team — but six findings are major: undeclared environmental assumptions elevated to unconditional rules, and single-integration biographies generalized into rule clusters that a team outside the origin environment will find confusing or inapplicable as written.

---

## Major findings

### M1. Undeclared AI-agent-harness ecosystem assumption; tool-era vocabulary used undefined
**Where:** PRINCIPLES.md:27 and PRINCIPLES.md:77 ("harness", "the harness's mechanical write controls"); START.md:77 ("a second entry file … proposed or **generated per-tool**"); START.md:81 ("changing how **agent sessions load instructions**"); STRUCTURES.md:56 ("a tool, **skill**, or service"); STRUCTURES.md:92 ("greets arriving agents of any tooling"); STRUCTURES.md:175 ("dated **per-session** records").
**Problem:** The corpus claims to be project-agnostic, but its operational vocabulary fingerprints a specific 2024+ AI-coding-assistant ecosystem: "harness" (an agent execution environment with mechanical write controls) is used twice and never defined; "skill" is a named artifact class in exactly one agent-tooling convention; entry files "generated per-tool" describes the per-assistant instruction-file convention (each AI tool generating its own root instruction file); "agent sessions load instructions" and session-shaped provenance shards assume work happens in tool-mediated sessions that auto-load documents. A human team, or a team on different tooling, hits undefined jargon at load-bearing points (principle 9's enforcement clause depends on knowing what "the harness's mechanical write controls" are).
**Fix:** Declare the assumed environment once — in START.md § Authority or the PRINCIPLES.md charter — e.g. "this corpus assumes work is performed in sessions by agents whose execution environment ('harness') auto-loads instruction files; where that does not hold, read 'harness' as your execution environment and 'session' as a bounded work episode." Define "skill" or replace it with "optional capability."

### M2. Kernel principles 9–11 universalize one agent's operating agreement as unconditional constitutional law
**Where:** PRINCIPLES.md:72–91, especially PRINCIPLES.md:81 ("Leave work uncommitted by default; commit only on explicit authorization") and PRINCIPLES.md:84 ("binding from the very first commit of a greenfield project — **which an agent must not make unprompted**").
**Problem:** The kernel is defined (PRINCIPLES.md:14) as rules with "no existence condition" that bind "any agent or human." But principles 9–11 encode the working agreement of an AI agent operating in someone else's repository: a minimal default write surface granted by a mode system, work left uncommitted pending an external authorizer, commits as certification by an operator. For a human maintainer with commit rights — squarely inside the declared audience (PRINCIPLES.md:6) — "commit only on explicit authorization" has no referent: authorization from whom? The rationale sentence at line 84 is written explicitly *about* an agent, which is the clearest single sentence of origin residue in the corpus. This is an agent-topology rule wearing constitutional dress, contradicting the kernel's own admission test ("the rule's object is the agent's own conduct or epistemics, not an artifact class" — the object here is an authorization relationship that may not exist).
**Fix:** Keep the portable invariant constitutional (version history contains only reviewed, deliberate, narrowly scoped boundaries) and move the authorization topology (uncommitted-by-default, operator sign-off, mode-bound write surfaces) into the Conduct Envelope with an existence condition: "in force when work is performed on behalf of an authorizing operator."

### M3. Unstated hard dependency on commit-based version control, corpus-wide
**Where:** PRINCIPLES.md:79–91 (commits, history rewriting, "machine configuration forbids them"); START.md:83 ("Their freshness anchor is **your version history** from the moment of adoption"); ADOPTION.md:19 ("Duty trigger: **the first commit**"); STRUCTURES.md:201 ("Governance artifacts enter version control before being relied on"; "untracked or ignored"); METABOLISM.md:138 ("use version-control history as the archive").
**Problem:** The corpus assumes a commit/branch/tag/ignore-file VCS everywhere — including in its own self-maintenance contract (the corpus's freshness anchor *is* version history) and in the greenfield entry trigger. Documentation frequently lives outside VCS (wikis, hosted document stores); a team adopting this corpus for such a documentation set cannot execute several rules that claim to be unconditional, and the corpus's "no stamps" policy leaves its own files with no freshness anchor at all in that environment. This is a stack assumption inherited from the producing project, never declared.
**Fix:** One declared assumption in START.md ("this corpus assumes the documentation it governs is kept in a version-control system; where it is not, X substitutes as the freshness anchor and Y as the certification boundary"), plus a named fallback for the corpus's own freshness anchor.

### M4. Artifact-Integrity Conduct is a single integration's biography generalized into a rule cluster
**Where:** PRINCIPLES.md:123–131 (the whole "Artifact-Integrity Conduct" subsection), worst at PRINCIPLES.md:131 ("Own **entitlement-gated** integration state locally … records the **entitlement finding** and the non-dependency decision … populate it from the local record and read it back to compare"); echoed at STRUCTURES.md:116 ("Own the namespace") and STRUCTURES.md:202 ("Foreign namespaces annotate, never replace").
**Problem:** Five bullets of escalating specificity — least-privilege projections out, structured patch operations in, attested-untouched reference baselines, gated inbound output that "write[s] to a new location, never in place," and finally a rule about a capability "behind an external plan or entitlement the project lacks," with a prescribed local-record-then-readback-compare workflow. "Entitlement" is SaaS-plan vocabulary, used three times across the corpus and never defined. The detail gradient (readback verification of vendor-held state; recording "the entitlement finding") is not derivable from any generic principle stated here — it is the memory of one specific vendor integration, including its billing structure, promoted to generic conduct. An adopting team without such an integration reads five bullets of someone else's war story; a team with a *different* integration inherits mechanisms fitted to the original's constraints — exactly the "wholesale mechanism import" trap ADOPTION.md:108 warns against.
**Fix:** Compress to the two portable invariants (the artifact's semantic core survives anything the external system does; no external copy can become a shadow source of truth), keep one or two mechanisms explicitly labeled "illustrative, from one integration," and delete or gloss "entitlement."

### M5. "Heavyweight protocols are explicitly invoked" is LLM skill-trigger mechanics, unintelligible outside that toolchain
**Where:** PRINCIPLES.md:138.
**Problem:** Every load-bearing phrase in this rule — "a governed entry surface (a launcher, a **trigger configuration**)", "no implicit **trigger-matching**", "the canonical **invocation phrasing**, including its safe default modes, in versioned configuration rather than **re-improvising it per session**", "**auto-firing on loosely matching requests**" — describes natural-language trigger matching for agent commands/skills. Protocols that "auto-fire on loosely matching requests" are not a hazard class in generic software; they are a hazard class in LLM agent harnesses where skill descriptions pattern-match user requests. "Invocation *phrasing*" gives it away: only prompt-invoked machinery has canonical phrasing. A team outside that context cannot map this rule onto anything.
**Fix:** Either generalize the rule ("expensive multi-surface procedures run only on deliberate selection; record entry conditions and safe defaults in versioned configuration") or give it an honest existence condition naming the context: "in force when procedures are invoked by natural-language trigger matching."

### M6. METABOLISM.md D4 "decay arcs" are incident memoirs presented as analytic law — against the corpus's own evidence bar
**Where:** METABOLISM.md:147–150.
**Problem:** The three arcs carry fingerprint-level narrative detail: an append-only log that "eventually **stops receiving entries while work continues**" while "its single-source-of-truth claim rots"; a locked decision where "**no one is licensed to touch the marker**" (pairing with the verbatim "LOCKED" marker quoted at PRINCIPLES.md:20); and "a bootstrap or handoff protocol built for **executors without durable memory**, operating before owner documents matured" — an idiom that only denotes LLM sessions and is never defined. These read as three specific artifacts from the producing project's history, retold in generic dress and labeled "analytic failure arcs of whole mechanism classes." The corpus's own B2/N4 (METABOLISM.md:24–28, 174–178) forbids converting single incidents into blanket claims — yet D4 states class-level inevitabilities ("accretes unboundedly … eventually stops") with no stated evidence basis, and attaches duties to them.
**Fix:** Restate each arc at class level without the narrative furniture; define or replace "executors without durable memory" (e.g. "executors that retain no state between work episodes"); and either state the arcs' evidence basis or label them as observed patterns offered for recognition, not as analytic certainties.

---

## Minor findings

### m1. "Drift" — the corpus's central cost concept — is never defined
**Where:** first uses START.md:45 ("accumulated drift") and START.md:52; used throughout all five files ("drift class", "drift signal", "the drift it prevents" as the universal ledger denominator).
**Problem:** Every cost-benefit rule in the corpus is denominated in "drift," and the term is load-bearing in METABOLISM.md's entire lifecycle (B1: "no observed drift, no rule"), yet no file ever states what drift is. Vocabulary used before — in fact, without — definition.
**Fix:** One sentence at first use in START.md: "drift: divergence between what maintained artifacts assert and observed reality."

### m2. Verbatim-scented emphasis markers
**Where:** PRINCIPLES.md:20 — `"LOCKED", "MUST FOLLOW", "single source of truth"`; the "locked decision" motif recurs at METABOLISM.md:95 and 149.
**Problem:** "LOCKED" and "MUST FOLLOW" read like actual strings lifted from one project's documents (generic examples would be "IMPORTANT" or "DO NOT EDIT"), and the LOCKED motif recurring across two files suggests one specific memorable artifact.
**Fix:** Use obviously generic markers, or fewer quoted examples.

### m3. Incident narrative with epilogue in principle 2
**Where:** PRINCIPLES.md:27 — "a misconfigured harness granting wide write access during a believed-confined task, **discovered only after the damage**."
**Problem:** The trailing clause is storytelling, not analysis — the shape of a remembered incident, not a constructed example. (Also depends on undefined "harness"; see M1.)
**Fix:** State the failure class plainly: "believing instructions confine an agent that permissions do not."

### m4. "Queued form plus materialized form" — unglossed origin-specific example pair
**Where:** STRUCTURES.md:43.
**Problem:** In the list "two languages, prose plus code, queued form plus materialized form," the third pair is legible only to someone who knows the originating system (a job-queue/materialized-view or pending/applied split). The other two are universal; this one is biography.
**Fix:** Replace with a universally readable pair ("configuration plus the document describing it") or gloss it.

### m5. Span-anchored map format assumed
**Where:** STRUCTURES.md:212 (Executable Guards adoption signal: "**spans are in bounds**"); STRUCTURES.md:124 ("a **placeholder span** makes automated verification pass vacuously").
**Problem:** "Spans" presuppose a machine-readable map whose entries carry line/character ranges into source, with a validator that checks them — a specific artifact format from the producing project, stated as if every project's guards and anchors have span semantics.
**Fix:** Generalize: "references resolve to their targets; anchors are precise enough that verification cannot pass vacuously."

### m6. Vendor-churn vocabulary thread
**Where:** STRUCTURES.md:154 ("vendor pricing, third-party tool behavior, **entitlements**"); STRUCTURES.md:108 ("a migration class recurs because **external identifiers move on their own schedule**"); STRUCTURES.md:127 ("an external identifier is added, removed, or **re-defaulted**").
**Problem:** A consistent cross-file thread describes one saga: a vendor whose identifiers get renamed, removed, and *re-defaulted* (a give-away — default-changes are a hazard only for a specific kind of versioned external service), plus pricing and entitlements as the canonical examples of externally owned facts. Each rule is defensible; the recurring particulars are residue. "Entitlements" is never defined (see also M4).
**Fix:** Keep one generic formulation ("a third party renames, removes, or re-versions identifiers your artifacts reference") and define or drop "entitlements."

### m7. "Curation economics" reads as a regression-eval-suite biography
**Where:** STRUCTURES.md:129 — "a registry skewed to one **genre certifies changes** that regress everything else."
**Problem:** Registries in general do not "certify changes"; a registry whose entries gate change acceptance and whose "genre" balance matters is a regression/evaluation corpus. The rule is written about that artifact, using its vocabulary, without saying so.
**Fix:** Reword registry-neutrally ("a registry skewed toward one entry class protects only that class") or name the intended example.

### m8. "Requested versus effective" clause is one pipeline's shape as a generic content standard
**Where:** STRUCTURES.md:72.
**Problem:** "Configuration passes through translation layers" plus "absence semantics of artifacts produced under older schemas" describes a very particular system (layered config producing persisted run artifacts across schema eras) elevated to a standing document-content standard alongside genuinely universal clauses.
**Fix:** Fold it into the era-boundaries clause (STRUCTURES.md:71) as an example pattern, or generalize the wording.

### m9. Delegated-output metadata enumeration mirrors one pipeline's record schema
**Where:** PRINCIPLES.md:114 — "**simulated elements**, failures, **workaround flags**, artifacts not recommended for use."
**Problem:** The enumeration has the cadence of a specific provenance-record format (fields, not categories). "Workaround flags" in particular is a field name, not a concept.
**Fix:** Reduce to the concept: "including the negative information — what was simulated, skipped, worked around, or failed."

### m10. Imported jargon used undefined
**Where:** "sidecar" (STRUCTURES.md:52, PRINCIPLES.md:148); "seam" (STRUCTURES.md:53, PRINCIPLES.md:147, PRINCIPLES.md:149); "executable-procedure substrate" (PRINCIPLES.md:137); "compatibility echoes" (STRUCTURES.md:153).
**Problem:** "Sidecar" is container-ecosystem vocabulary; "seam" is refactoring-literature vocabulary; "substrate" and "compatibility echoes" appear to be the origin project's own coinages. All four are used at rule-defining points without definition — vocabulary before definition, and a stack scent.
**Fix:** Define each at first use or substitute plain terms ("auxiliary component," "module boundary," "a place to keep runnable procedures," "non-authoritative echoes of live values").

### m11. Hotspot-list shape mandates one project's migration situation
**Where:** STRUCTURES.md:128 — "with **pairing constraints and phase bounds that expire when their transition completes**."
**Problem:** The clause self-awarely says "derive yours from observed change concentration; never import another project's" — but that caveat covers the list's *content* while the rule still mandates the origin's *shape*: pairing constraints and phase-bounded entries presume a project mid-migration. A project not in a phased transition has nothing to put in those slots.
**Fix:** Make pairing constraints and phase bounds explicitly optional examples of list annotations.

---

## What I looked for and did not find

Reported for completeness, not as praise: no proper nouns of products, vendors, or people; no literal commands, flags, or paths; no unexplained numeric constants (the only numbers are the self-referential "twelve principles" and the mathematical "N−1"); no non-markdown file-format assumptions. Several passages actively defend against residue export ("Port this principle, never a specific recipe," STRUCTURES.md:136; "never import another project's," STRUCTURES.md:128; "Everything mechanism-shaped in this corpus is an illustrative option," ADOPTION.md:108) — the residue that remains is in the vocabulary, the example furniture, and the environmental assumptions, not in explicit prescriptions.
