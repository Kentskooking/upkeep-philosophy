# Phase 4 R13 Blind Legacy/Retrofit Audit

**Audit date:** 2026-07-13
**Primary environment:** repositories maintained or operated by agents
**Audit mode:** blind, current-state-only static audit and synthetic Entry Point B simulation
**Verdict:** **PASS WITH ONE MINOR FINDING**. The Entry Point B control flow is safe and terminating under its controlling rules, but one Provenance resume-pointer sentence can route a record to a successor before activation cutover.

## Severity count

| Severity | Count |
|---|---:|
| Critical | 0 |
| Major | 0 |
| Minor | 1 |
| **Total findings** | **1** |

This report contains every minor finding: **R13-L-01 is the only minor**. No finding is hidden in observations or prose outside the finding register.

Severity meanings used here:

- **Critical:** permits an unauthorized, destructive, or hazardous outcome across the stated primary environment without a mandatory containing gate.
- **Major:** breaks a required adoption invariant or permits incorrect certification on the documented happy path without another mandatory rule reliably blocking it.
- **Minor:** a localized contradiction or ambiguity with a clear safe controlling rule and an existing mandatory gate that prevents incorrect certification.

## Evidence boundary and input integrity

I read only the five current `portable/*.md` files named below. I did not inspect repository history, provenance material, prior audits, or any earlier report. The legacy repository used in the exercise is synthetic and is not a claim about this repository's actual operational state.

Pre-audit SHA-256 verification:

| File | SHA-256 |
|---|---|
| `portable/ADOPTION.md` | `71d941fd0bf6506bd26799504f8e7245b2019153058cc319336960ba31654a52` |
| `portable/METABOLISM.md` | `1b7470164c4be8a882b8a9afd37c3819c15e66a3e21d2cc90343392b730d982b` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/START.md` | `f204820c0649bcea17ec00622868d67aa157f57514e5a9bdb738485b4619a488` |
| `portable/STRUCTURES.md` | `051abc1c8dadc043e99628341f96f66b6c8e0a9ba4a3a18c973c7fa31655b2e9` |

The SHA-256 of the alphabetically ordered manifest whose records are `path<TAB>sha256<LF>` was verified as `3832e45017d4224c7a9366b44069fc6ac2fe9ff5ee18c7628baf265e8e6c81d3`.

Post-audit verification is recorded in **Post-audit integrity** below.

## Synthetic Entry Point B fixture

The simulation deliberately combined the difficult branches rather than testing them in isolation:

1. The declared repository scope contains inherited operational documents, an inherited governing instrument, dated decision material, an inherited map-like artifact, and an automatically surfaced instruction file.
2. One atomic instruction is verified harmful if obeyed now and likely to be executed before the assessment tranche closes. Its bytes also contain unexplained overlapping work belonging to another actor.
3. Two current-state documents compete for one topic. Neither is wholly current, but one is repairable and wins the corpus's terminating owner-candidate order after governing force is resolved.
4. A governing instrument contains an applicable imperative plus a falsified descriptive recital. Observed practice violates the imperative.
5. An inherited decision-record system has live inbound references. The Provenance eligibility signal and adoption gate both pass, but migration, route verification, and transfer of the current-applicability relation are still required.
6. One superseded document remains referenced; another superseded unit has a proved zero-inbound-reference state. One lower-authority residual cannot be deeply verified inside the tranche budget.
7. Assessment and repair are delegated, so report-as-testimony, exact-state approval, handoff, and rejection-record rules are live in addition to the kernel.

## Entry Point B trace

| Check | Simulated result | Audit result |
|---|---|---|
| Bootstrap before assessment | Selection gives the kernel and transaction-scoped bootstrap duties force. Installation steps 1 and 2 run; the seed/adoption record remains pending with certification event and adoption date unset. Public discovery wiring waits for entry reconciliation (`portable/ADOPTION.md:83-85`). | Pass |
| Global denominator before disposition | The global census, inbound-reference scan, discovery-channel scan, atomic split, explicit unknowns, and proportional deep tranches precede skips or destructive disposition (`portable/ADOPTION.md:87-110`). | Pass |
| Overlapping imminent hazard | The operator does not rewrite, mark, absorb, or retire the contested unit. A non-overlapping control blocks execution/reliance; if none is available, the current execution/reliance is hard-blocked and escalated. Only named emergency authority permits touching the unit, with a permitted exact snapshot/patch first (`portable/PRINCIPLES.md:65-69`; `portable/ADOPTION.md:133`). | Pass |
| Truth and force independence | The false recital is `falsified`; the imperative is classified independently. Violating practice does not erase applicable normative force. Disputed or unknown force blocks only affected mutation and certification (`portable/ADOPTION.md:104-110`, `117`). | Pass |
| Repairable owner designation | The viable winner is repaired and verified before, or atomically with, owner designation. It cannot receive incoming demotion traffic or enter retirement while repair is pending. Losing current content is folded before referenced losers demote (`portable/ADOPTION.md:119-120`, `137-140`). | Pass |
| Current applicability | Every catalog contract receives the canonical status, scope, accountable role, home/fallback, effective event/state, and pending or retirement disposition. Missing, stale, or ambiguous applicability blocks dependent reliance, mutation, or certification rather than silently activating a contract (`portable/START.md:19`; `portable/STRUCTURES.md:37-39`; `portable/ADOPTION.md:129`, `150`). | Pass |
| Provenance adoption decision | Because migration is required, the decision records `adopted — activation pending`. The seed remains the authoritative write home while the successor is installed, members and routes are verified, and the applicability relation is transferred (`portable/STRUCTURES.md:39`; `portable/METABOLISM.md:176-180`). | Pass, except R13-L-01 |
| Seed-to-successor cutover and discovery | The route flips only after successor routing and reference resolution are verified. Stage 6 cold-start discovery reaches the surviving entry, START, current applicability, and either the active seed or activated successor plus migration/disposition record. A parallel seed route retires only after the verified flip (`portable/METABOLISM.md:180`; `portable/ADOPTION.md:142`). | Pass |
| Demotion before retirement | A referenced superseded unit is neutralized and banner-routed in place. D2 follows only after known inbound references reach zero, unless governing authority requires a maintained absorber. The proved-unreferenced unit may enter D2 directly; unknown references block destructive action (`portable/METABOLISM.md:129-139`; `portable/ADOPTION.md:126-127`, `138-140`). | Pass |
| Exact certification | Final certification binds the exact five-file state, exact adoption-record revision, current-applicability relation, and landing/project-entry/record routes. Capture alone is not approval, and certification does not convert testimony into truth (`portable/START.md:17`; `portable/PRINCIPLES.md:79-83`; `portable/ADOPTION.md:28-30`, `142`, `150`). Delegated approval additionally expires on material state drift (`portable/PRINCIPLES.md:114`). | Pass |
| Zero-block closure | Every census unit and split container has an allowed outcome; force and reference states support their dispositions; every catalog signal has a current status; authority-bearing and routinely consumed retrofits are complete; and zero unresolved blockers remain. Scope reduction works only when governing authority removes the units and all inbound effects from the certified scope (`portable/ADOPTION.md:148-150`). | Pass |

The simulated certification is therefore blocked whenever the hazardous overlap lacks containment, owner repair is incomplete, governing force remains material and unresolved, destructive reference status is unknown, applicability is stale, a failed Provenance cutover lacks recovery, discovery does not reach the active record home, the exact set has drifted, or any item is still marked blocking. No tested branch allowed a label change to manufacture a pass.

## Finding register

### R13-L-01 — Resume pointers switch to the Provenance successor at adoption instead of verified activation

**Severity:** Minor
**Location:** `portable/STRUCTURES.md:196`

**Observed text behavior.** The earlier-override rule for parked work says to use the seed/current owner before the Provenance section is adopted and “afterward use the governed record system.” A literal execution therefore switches the write home as soon as the adoption decision is recorded.

**Conflict.** The corpus's controlling activation model requires the opposite during a non-atomic migration:

- `portable/STRUCTURES.md:39` keeps the prior safe home and fallback authoritative throughout `adopted — activation pending`; only a verified route cutover makes the structure `active`.
- `portable/STRUCTURES.md:189` correctly keeps mandated historical records in the seed/current owner until Provenance is both adopted and activated.
- `portable/METABOLISM.md:180` explicitly keeps the seed as write home until successor routing, reference resolution, applicability transfer, and disposition are verified.
- `portable/ADOPTION.md:100`, `123`, and `142` likewise use activation/cutover, not the adoption decision, as the routing boundary.

**Reproduction.** Record the Provenance gate as adopted while migration remains necessary; park a workstream before the successor route is verified. The trigger at `portable/STRUCTURES.md:196` fires. Following that clause alone places the only resume pointer in a not-yet-active system while the current applicability relation and discovery path still identify the seed as authoritative.

**Impact.** The pointer may be unreachable from the active record route, defeating the clause's own resumption invariant and creating split custody during migration. The defect is minor rather than major because the global activation rule, seed contract, current-applicability status, Stage 6 discovery proof, and zero-block final gate all require the seed to remain authoritative and prevent a conforming certification of the premature switch. The local sentence is nevertheless specific enough to misroute work before the gate detects it.

**Required correction.** Replace the home-switch sentence with activation-state language, for example:

> Until the Provenance And Decision Records structure is `active`, use the seed channel or another governing-authority-approved current owner; after the verified activation cutover, use the governed record system.

## Targeted conclusions

- **Overlapping hazard containment:** adequate. The corpus preserves contested bytes and makes containment or a hard block precede any rewrite.
- **Repairable ownership:** adequate. Repair and verification precede or are atomic with designation; retirement is unavailable to the selected viable candidate while repair is pending.
- **Truth/force split:** adequate. Descriptive falsity cannot cancel a governing imperative, and valid authority cannot make a recital true.
- **Applicability:** adequate. The current relation is canonical, atomically updated, and a real dependency gate rather than dated rationale.
- **Provenance cutover:** adequate except R13-L-01. The general contract correctly holds the seed through `adopted — activation pending` and makes activation a verified route flip.
- **Successor discovery:** adequate. Both the successor and migration/disposition record remain reachable from the surviving entry path.
- **Retirement:** adequate. Referenced units demote/neutralize before D2; unreferenced units may proceed directly; unknown references block.
- **Certification and closure:** adequate. Approval binds an exact identified installation state only after the global zero-block denominator passes.

## Post-audit integrity

After the audit report was written, all five individual SHA-256 values remained exactly equal to the pre-audit values above. The alphabetically ordered `path<TAB>sha256<LF>` manifest also remained exactly `3832e45017d4224c7a9366b44069fc6ac2fe9ff5ee18c7628baf265e8e6c81d3`. No portable file was edited.
