# Phase 4 R8 Blind Internal-Consistency Audit

**Audit date:** 2026-07-13
**Scope:** `portable/*.md` only
**Verdict:** **PASS** — zero blockers and zero majors.

## Blind boundary

This was a fresh blind review. I read only these five source files:

- `portable/START.md`
- `portable/PRINCIPLES.md`
- `portable/STRUCTURES.md`
- `portable/METABOLISM.md`
- `portable/ADOPTION.md`

I did not read `_provenance`, any prior audit or review report, or any prior finding history. The supplied expected fingerprints were used only as integrity baselines. I did not edit any `portable` file. The only write was this audit report; I made no staging operation and no commit.

## Methodology

1. Captured SHA-256 for every in-scope file and the combined manifest before substantive review.
2. Read all five files in dependency order: START, PRINCIPLES, STRUCTURES, METABOLISM, ADOPTION.
3. Built a cross-file ownership and route map from the charters, top-level headings, explicit section references, reading-order table, and greenfield watch table. Checked that every referenced file and named top-level target exists and that the watch table covers the nine STRUCTURES catalog owners one-for-one.
4. Normalized the corpus's defined concepts and compared every operational use relevant to this audit: descriptive truth, normative authority, owner, steward, reviewer, threshold, history mechanism, certification event, structure, maintained artifact/document, eligibility, adoption, activation, dormancy, duty trigger, audit output, demotion, repair, retirement, and exact reviewed state.
5. Traced both adoption entry paths and the steady-state paths as state machines. For each non-constitutional family, tested that an observable existence condition can make the rule live, that a separate event can fire the duty, that dormant rules remain nonviolations, and that an owner or blocking escalation exists.
6. Ran adversarial traces for the four specifically requested edge cases and for truth/authority separation, two-stage structure adoption, repair versus retirement, routing ownership, exact-state approval, drift-invalidated approval, and self-application.
7. Recomputed all fingerprints after writing this report.

## Finding counts

| Severity | Count |
|---|---:|
| Blocker | 0 |
| Major | 0 |
| Minor | 0 |

## Findings

None. No contradiction, unreachable mandatory duty, circular authority grant, ownerless live output contract, broken top-level route, or certification bypass was found.

## Consistency results

### Definitions and authority

| Concept | Consistency result |
|---|---|
| Descriptive truth | START § Authority and PRINCIPLES kernel principle 1 consistently make direct, current evidence controlling. ADOPTION § Drift assessment applies the same axis through mutually exclusive truth classes and preserves `unverified` when coverage is insufficient. Owner designation and certification never convert a claim into truth. |
| Normative authority | START § Authority, principle 1, Owner Documents, and ADOPTION's normative-force classification consistently derive force from governing sources and declared precedence. Practice, capability, location knowledge, descriptive correctness, and operator preference cannot waive higher authority. Unresolved force blocks only the affected mutation or certification. |
| Roles and thresholds | START § Charter distinguishes operator, owner, steward, and reviewer and permits role coincidence unless a governing or declared independence threshold separates them. STRUCTURES binds accountable roles and all risk/scale predicates at adoption; the Conduct Envelope supplies a blocking escalation when first activation precedes binding. |
| History and certification | A history mechanism preserves required sequence/provenance; certification is a separate host-authorized approval of an exact identified state for reliance in a declared scope. PRINCIPLES principle 10, both ADOPTION gates, and delegated approval rules preserve that separation and repeat that certification does not establish descriptive truth. |
| Structure and maintenance | STRUCTURES consistently reserves “structure” for an artifact class with a maintenance contract and expressly classifies Document Content Standards and The Propagation Loop as cross-cutting contracts, not artifact classes. Imported corpus files and the seed channel do not accidentally fire host-project catalog signals. |
| Current-state status | ADOPTION keeps truth class, normative force, harm-if-obeyed, and reference status orthogonal. Mixed artifacts must split or carry both axes, preventing a true description from acquiring authority or an authoritative imperative from making its recitals true. |

### Cross-file ownership and routing

- START owns entry routes and corpus self-maintenance; PRINCIPLES owns actor conduct; STRUCTURES owns catalog eligibility, attached constitutions, decay, and catalog retirement signals; METABOLISM owns rule/mechanism lifecycle; ADOPTION owns only the one-time entry sequence. Repeated material is either a route, a scoped application, or a clearly subordinate trimmed index—not a competing topic authority.
- Every named top-level section route resolves. The START task table routes each tested situation to the owning section, and the ADOPTION watch table has exactly one row for each of the nine catalog sections after `How Structures Earn Their Existence`: Owner Documents, Document Content Standards, Entry And Routing Layer, Maps And Inventories, Freshness Machinery, Provenance And Decision Records, Mirrors And Derived Copies, Executable Guards, and The Propagation Loop.
- The specificity rule is non-circular: START owns the precedence statement, STRUCTURES owns structure-specific requirements, and METABOLISM owns lifecycle transactions. No file uses a route as permission to mutate its destination.

### Two-stage adoption and reachability

The corpus keeps three different transitions distinct:

1. Authorized selection starts the corpus transaction and activates the constitutional kernel from the first task, plus any conditionally triggered pre-certification conduct and bootstrap duties.
2. Certification gives the exact portable set standing in the recorded adoption scope and starts the post-adoption steady state; copying or history capture alone does neither.
3. Each host structure or cross-cutting contract separately becomes eligible on its owning signal and becomes active only after a recorded governing-mandate or value/risk/full-upkeep decision. A fired signal is not adoption, inherited resemblance is not adoption, and an adopted contract's later duty triggers are not a second adoption gate.

Explicit earlier overrides remain bounded to their stated objects: the first-document charter, temporal segregation, derived authority, governance-artifact certification, task-routed domain reading, and parked-work resume pointers. Narrower phase/risk conditions and Propagation Loop steps 1–2 likewise override only their own rule. The default-trigger rule supplies a reachable event for adopted standing-state clauses that do not state a narrower trigger.

The family-level reachability check passed:

| Rule family | Live condition and firing path |
|---|---|
| Constitutional kernel | No artifact existence condition by design; selection makes it binding from the first task. Event-qualified components state their event. |
| Conduct Envelope | Each heading states its topology/risk condition; its clauses state a delegation, certification, perturbation, exchange, recurrence, boundary, or capture event. First activation binds an owner/threshold or blocks the gated action pending governing authority. |
| Catalog structures | Exact signal establishes eligibility; recorded adoption activates the attached constitution; explicit duty triggers or STRUCTURES' default relevant-touch trigger fire duties. Retrofit and audit-clock duties cover pre-existing members. |
| Cross-cutting contracts | Activation records bind scope, role, applicable clauses/steps, prior obligations, bound, and first audit trigger without inventing an artifact. Each clause or loop step then fires independently. |
| METABOLISM | B1–B7, A1–A8, D1–D4, N1–N6, and the seed record each identify an in-force/existence state and an observable impulse, creation, audit, finding, decision, retirement, or record event. B6 supplies ownership and routing to every durable record. |
| ADOPTION | Entry A and Entry B are mutually selected by inherited-scope state. Each has an explicit first-task/before-application trigger and a terminating gate; incomplete or blocked work remains pending rather than silently entering steady state. |

### Required edge-case traces

**1. High-stakes solo certification reaches risk-selected review without delegated rules.** START's high-stakes row routes directly to the Conduct Envelope. `Risk-Selected Review Independence` is in force when either work is delegated **or** a proposed certification crosses the declared high-stakes threshold, expressly including strictly solo work. In the solo trace, proposing certification fires the rule, the governing owner records the required review strength, and unavailable separation either blocks certification or requires an authorized, disclosed bounded exception with compensating controls. The adjacent `Delegated-Work Auditing` section has a separate existence condition and explicitly says it is dormant in strictly solo, single-session work. Therefore the solo path activates review selection without activating operator-authorized delegated certification, testimony re-verification, delegated ledgers, delegated handoffs, or delegated provenance fields.

**2. Selective reading has a bounded whole-corpus audit exception.** START § Reading Order makes task-directed, dependency-ordered selective loading the ordinary rule and says to stop when the question is answered. It expressly carves out only a declared whole-corpus adoption-integrity, route-integrity, internal-consistency, or self-application audit, for which all five files are read in the same dependency order because the claim set spans them. The declaration, five-file boundary, kernel write-scope rule, proportional verification rule, and explicit stop rule bound the exception; it does not authorize indiscriminate reading in ordinary tasks.

**3. General solo audit outputs have a live owner; delegated outputs add conditional fields.** METABOLISM A8 expressly owns the general case whenever audit/evidence output will be retained or used for a decision. It requires the production context, scope where nontrivial, and all material caveats, routes the result through a host-approved durable channel, and incorporates B6. B6 requires every durable record to be dated, owned, maintained/classified, and routed. Thus a solo audit output is not ownerless. Only when another actor or process produced material output under delegation does PRINCIPLES' delegated-output clause add the delegating contract, producing actor/process, exact scope, declared verification depth, validations that could not run, reliance limit, and reconciliation with handoff certification/baseline status. The conditional extension does not displace or own the solo contract.

**4. The Propagation Loop watch row preserves post-adoption firing.** ADOPTION's watch row retains both halves of the owning signal: the first maintained host artifact makes the contract eligible, and, **after the contract is adopted, each step fires on its own duty trigger**. This matches STRUCTURES § The Propagation Loop and prevents the row from being misread as a one-time installation-only obligation. Steps 1–2 keep their narrower existence conditions; steps 3–6 and the document-trigger/backstop clauses remain reachable on later changes, close-out, scheduled realignment, untriggered-document discovery, and overdue events.

### Repair, demotion, retirement, and self-application

- A viable live owner with repairable false claims routes to evidence-based repair and verification; it cannot receive owner authority, incoming demotion traffic, or project-entry routing while known wrong. Repair can occur before or atomically with designation.
- A referenced superseded unit demotes in place and routes forward. Direct retirement is available when no absorber is needed. Retirement requires authorized approval, reason, effective date, reference sweep, forward resolution or explicit absence, and retention-compliant evidence disposition.
- Falsification alone does not force death: START and ADOPTION reserve Rule Death for irreparable, hazardous, superseded/unselected, prohibited, dissolved, or otherwise non-viable units. This agrees with D2. Owner/canonical drift remains blocking at completion.
- Kernel friction bypasses the ordinary audit ledger but remains reachable through deliberate constitutional amendment using D2. All non-kernel corpus rules and mechanisms remain auditable and retireable; valid dormancy is explicitly not decay.

### Certification closure

Both entry paths preserve an exact-set boundary, real review, recorded authority, discovery proof, and host-mapped certification semantics. Greenfield remains pending when authorization, discovery, or exact-set review is unavailable. Existing-project adoption cannot close until the global census is dispositioned, governing-force and reference blockers are resolved, authority-bearing/routinely consumed retrofits are complete, and zero blocking items remain; only an authorized scope reduction that removes the affected units and inbound effects can narrow that gate. Later material drift voids prior approval and requires review again. No path equates save, version, commit, publication, owner designation, or true description with certification.

## Fingerprint verification

The combined fingerprint was computed from the lexicographically sorted manifest serialized as one line per file in the form `portable/<name>\t<sha256>\n`, then SHA-256 hashed.

| File | Expected | Before | After | Result |
|---|---|---|---|---|
| `portable/START.md` | `82f8d29cc4dccd8e011bb24cfe60cd66a93a5a2bd3089d58aa6e4012e976efa4` | `82f8d29cc4dccd8e011bb24cfe60cd66a93a5a2bd3089d58aa6e4012e976efa4` | `82f8d29cc4dccd8e011bb24cfe60cd66a93a5a2bd3089d58aa6e4012e976efa4` | Match |
| `portable/PRINCIPLES.md` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` | Match |
| `portable/STRUCTURES.md` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | Match |
| `portable/METABOLISM.md` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` | Match |
| `portable/ADOPTION.md` | `e3f1487f0411349c93deceb64d4931cad91a4827feeb29f14e0f7e2b36fe7e0f` | `e3f1487f0411349c93deceb64d4931cad91a4827feeb29f14e0f7e2b36fe7e0f` | `e3f1487f0411349c93deceb64d4931cad91a4827feeb29f14e0f7e2b36fe7e0f` | Match |
| Combined lexicographic manifest | `ac17b446fc86676129853e9cb2978296fa3a1457f6f50c56f33c8177e9ffa007` | `ac17b446fc86676129853e9cb2978296fa3a1457f6f50c56f33c8177e9ffa007` | `ac17b446fc86676129853e9cb2978296fa3a1457f6f50c56f33c8177e9ffa007` | Match |

**Integrity conclusion:** all supplied before baselines matched on initial observation, and every per-file and combined fingerprint matched again after the audit. The portable corpus was not mutated.

## Final verdict

**PASS.** Blockers: **0**. Majors: **0**. Minors: **0**. The corpus is internally consistent across the tested definitions, authority model, two-stage adoption, truth/authority axes, existence/duty reachability, cross-file ownership, repair/retirement paths, routing, and certification semantics, including all four mandated edge cases.
