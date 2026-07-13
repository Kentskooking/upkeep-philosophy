# Phase 4 R14 Blind Legacy/Retrofit Usability Audit

## Identity and scope

- Audit ID: `phase4r14-blind-legacy`
- Audit time: 2026-07-13T13:23:31-05:00
- Auditor: Codex agent `/root/r14_blind_legacy`, acting under a delegated, documentation-only audit task
- Primary target: repositories maintained or operated by agents
- Entry path tested: `ADOPTION.md` Entry Point B, from operator-held bootstrap through post-certification steady state
- Source scope: only `portable/START.md`, `portable/PRINCIPLES.md`, `portable/STRUCTURES.md`, `portable/METABOLISM.md`, and `portable/ADOPTION.md`
- Blindness: no `_provenance` file, prior audit, repository history, or non-portable project artifact was read. This report was created only after the five portable files had been reviewed.
- Mutation scope: this report only. The five portable files were not edited, staged, or committed.

## Integrity baseline

The supplied pre-review hashes matched the bytes read:

| Artifact | SHA-256 |
|---|---|
| `portable/START.md` | `45012fceb5dc686b041f81a5ce56f778b121938c87b499a451e368a66f84b282` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/STRUCTURES.md` | `ebd32e3e9ed2f9605c7cb0ae06fa0715f39ca9ff200ce682cd40e697e4f03734` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/ADOPTION.md` | `dcc57e5a6c605c7f6bc0079a42c5a06ba1772abdf01b4d182281cee6fda79006` |

The combined SHA-256 was recomputed as the SHA-256 of UTF-8 manifest rows `<relative-path>\t<file-sha256>\n`, sorted bytewise by relative pathname. It matched the supplied value: `f1e35b71dbfe6084addbebda401bafe4b1889108b0c1b82add9b839d2f00fc5c`.

Post-write verification repeated the same five individual checks and the same manifest computation. Every value remained identical, including combined SHA-256 `f1e35b71dbfe6084addbebda401bafe4b1889108b0c1b82add9b839d2f00fc5c`; the audit write did not alter the portable source set.

## Method

1. Verified the five individual source identities and the defined combined identity before reading for substance.
2. Read the corpus in its declared dependency order: `START.md`, the complete constitutional kernel and applicable conduct envelope in `PRINCIPLES.md`, `ADOPTION.md` Entry Point B, and the owning contracts in `STRUCTURES.md` and `METABOLISM.md`. The whole-corpus exception in `START.md:41` applied because the review tested adoption integrity and internal routes.
3. Performed a paper execution against a synthetic but representative agent-operated legacy repository. The repository contained an established landing document, multiple topic owners, a hybrid runbook, a separately authoritative policy, an auto-surfaced hazardous legacy instruction, a repairable current owner candidate, a referenced superseded document, an unreferenced obsolete artifact, a hand-maintained map, a derived export, and incomplete long-tail evidence.
4. Traced both the normal completion route and adverse branches. No simulated artifact was treated as real evidence; the simulation tests whether the portable instructions determine safe actions and termination.
5. Used these severity meanings:
   - **Blocker:** the corpus cannot safely reach or refuse its promised terminal state for an ordinary in-scope Entry Point B case.
   - **Major:** a common material branch requires policy invention or creates a substantial risk of wrong authority, unsafe mutation, or nontermination, although another corpus rule permits an inferable safe workaround.
   - **Minor:** a localized clarity or efficiency defect that does not materially threaten safe completion.

## Finding counts

| Severity | Count |
|---|---:|
| Blocker | 0 |
| Major | 1 |
| Minor | 0 |
| **Total** | **1** |

### Blockers: explicit zero finding

No blocker was found. The simulated normal path could remain operator-held during assessment, contain a confirmed hazard without rebuilding, select and repair an owner before designation, demote and retire non-viable units in reference-safe order, activate an earned catalog contract, reconcile an earned routing layer, certify an exact control set, and enter steady state. Host-specific unresolved authority, unknown destructive-reference status, owner drift, and ambiguous applicability stop explicitly as adoption-pending conditions rather than failing open (`ADOPTION.md:150`).

### Major L1 — Stage 6 omits the non-adopted, multiple-owner entry branch

**Evidence.** The Entry And Routing Layer is eligible only when multiple logical owners coexist with demonstrated wrong turns or repeated entry questions, or when a second project entry is proposed; multiple owners or predicted confusion alone are insufficient (`STRUCTURES.md:103`). Catalog signals establish eligibility rather than automatic adoption, and a signal may receive a declined local response; the general gate also permits a low-cost route before a standing structure is justified (`STRUCTURES.md:35`). Stage 6, however, states only two positive entry constructions: build a logical routing relation if that structure is adopted and activated, or use one owner as the project entry if one owner suffices (`ADOPTION.md:142`). Final closure still requires a verified ordered route through a surviving project entry (`ADOPTION.md:150`; `START.md:104`).

**Reproduction.** The census and triage leave two necessary, non-overlapping verified owners, such as a stable project owner and a separately scoped operations owner. One established landing surface exists, no second project entry is proposed, and no evidence establishes a wrong turn or repeated entry question. The routing row therefore remains `not eligible`. A second variant has a fired signal but a documented `declined — local response` gate decision because the standing layer's full upkeep is not justified. In either variant, one owner cannot absorb the other topic without violating narrow ownership, while construction of the full attached routing constitution would improperly treat a non-adopted structure as active. Stage 6 never says which existing artifact may be retained or designated as the minimal local-response project entry, what routing substance that entry may carry, or which owner, trigger, and exact-set fields govern it.

**Impact.** An autonomous adopter must infer a third branch from the general low-cost-local-response rule. Different agents can instead force-adopt an unearned routing structure, force unrelated owners into one document, leave the public entry unresolved and adoption permanently pending, or create an under-specified route whose authority and maintenance status are ambiguous. This occurs at the certification-critical public-route cutover.

**Recommended correction.** Add an explicit Stage 6 `else` branch for `not eligible` and `declined — local response` outcomes when multiple verified owners remain. Route it directly to `STRUCTURES.md:35`; require the smallest verified existing entry or local-response route, its negative scope, accountable owner, update/review trigger, relation to the catalog row, and inclusion in the exact reviewed transition set. State that this response does not activate the Entry And Routing Layer. If no safe minimal entry exists, say explicitly that entry reconciliation and certification remain blocked.

### Minors: explicit zero finding

No minor finding was found. Terminology, exact status literals, truth/force separation, hazard priority, repair-before-owner designation, demotion-before-retirement conditions, exact-set certification, and steady-state routing were otherwise sufficiently cross-routed for an agent to execute without a second definition.

## Full Entry Point B simulation

| Phase | Simulated action and result |
|---|---|
| Operator-held bootstrap | The authorized operator declared scope, authority and precedence source, store/history and certification semantics, steward/fallback, thresholds, landing surface, current-applicability custody, seed contract, and first audit trigger. The five-file candidate and pending seed/adoption record were placed without public discovery wiring. All nine catalog rows began as blocking `assessment pending` shells, and each expressly earlier or narrower clause began `unevaluated`, with accountable role, awaited evidence, bound, and observable trigger. Assessment start was recorded; adoption date and certification identity remained unset. The operator-held route was sufficient for the bounded assessment session (`ADOPTION.md:83`; `START.md:19`, `START.md:59`; `METABOLISM.md:176-180`). |
| Global census | A declared complete repository domain was enumerated before any skip, unreferenced verdict, demotion, or retirement. The ledger included governed artifacts and sources, locations, temporal/functional classes, asserted scope, authority labels, producers, consumers, discovery channels, inbound references, and unknowns. This supplied the denominator used again at closure (`ADOPTION.md:89`, `ADOPTION.md:95-97`). |
| Deep assessment | Tranches began with auto-loaded and routinely relied-on material, followed their references, and ended with the long tail. A derived class used the wholesale shortcut only after its canonical source, producer/version, refresh contract, authority label, consumer role, and equivalent reference behavior were proved and sampled; exceptions were split. Each tranche carried an explicit budget and stop rule, while global census coverage remained unchanged (`ADOPTION.md:91`). |
| Split and orthogonal axes | A hybrid runbook was recursively split into present-tense claims, governing imperatives, historical rationale, procedure prerequisites/steps/outcomes, and the original container. Each descriptive unit received exactly one of `current`, `stale`, `vestigial`, `falsified`, or `unverified`; each imperative received `applicable and in force`, `superseded`, `inapplicable`, `disputed`, or `unknown`; harmful-if-obeyed-now and reference status remained independent. The container also received its own lifecycle result (`ADOPTION.md:98-110`, `ADOPTION.md:115`). |
| Hazard priority | The auto-surfaced legacy instruction was confirmed harmful and likely to execute before tranche close. The simulation first used a non-overlapping loading/access control to block execution while preserving bytes. It recorded the verification basis and escalation. No repair, new owner, or replacement procedure was constructed during assessment (`ADOPTION.md:93`, `ADOPTION.md:133`; `PRINCIPLES.md:65-70`, `PRINCIPLES.md:120-125`). |
| Repairable-owner path | Competing owner candidates were compared by the terminating order in `ADOPTION.md:119`. The narrower, seam-anchored candidate was selected under valid authority; its falsified but repairable claims were corrected and reverified before, or atomically with, designation. Unique current content was folded into it. The known-wrong candidate was never used as owner or demotion target while repair was pending, and it did not enter Rule Death (`ADOPTION.md:119-120`, `ADOPTION.md:139`). |
| Demotion and retirement | A referenced superseded loser was neutralized only after the verified owner and forward resolution existed. It retained a status/era banner and absorber until the global inbound inventory reached zero. An unreferenced obsolete unit proceeded directly through D2. Both retirement transactions recorded authority, effective date, reason, evidence, reference sweep, forward resolution, retention disposition, and any irreversibility; no deletion occurred in passing (`ADOPTION.md:126-127`, `ADOPTION.md:140-141`; `METABOLISM.md:129-145`). |
| Catalog decision and activation | A documented map-preventable wrong turn established Maps And Inventories eligibility. The accountable role recorded the full protection/risk/upkeep comparison and adopted it. The applicability row moved from `assessment pending` to `adopted — activation pending`; inherited members were enumerated as compliant, pending retrofit, or retiring; authority-bearing and routinely consumed members were repaired first; coverage, owner, thresholds, baseline, first global validation, and audit trigger were bound. Only verified migration, member checks, and route cutover changed the row to `active` (`STRUCTURES.md:31`, `STRUCTURES.md:35-45`, `STRUCTURES.md:123-157`; `ADOPTION.md:129`). |
| Stage 6 entry reconciliation | In the normal simulation, documented wrong turns made Entry And Routing eligible and the value/risk gate adopted it. One verified logical project route was built from the surviving owners, with any mechanically required landing artifact reduced to a fact-free subordinate shim. The public graph changed atomically to landing surface, surviving project entry, `START.md`, current applicability relation, and active seed/record contract. A cold no-prior-path test traversed that exact order, and every changed route artifact entered the reviewed transition set (`ADOPTION.md:142`). The non-adopted multiple-owner variant exposes Major L1 above. |
| Exact certification | Before authorization, every census unit and split container had a permitted terminal treatment; every normative status had a route; every destructive action had sufficient reference evidence; no assessment shell or `unevaluated` clause remained; active contracts were discharged; required retrofits were complete; and the blocker ledger was empty. The complete reviewed control set identified the five portable files, exact seed/adoption-record revision, mutable applicability-view revision and authority boundary, and every landing/project-entry/record route. The host-authorized certification event atomically bound that set and supplied the adoption date; copy, save, and history capture were not treated as approval (`ADOPTION.md:28-30`, `ADOPTION.md:150`; `PRINCIPLES.md:79-84`). |
| Steady state | Later tasks entered through the surviving project entry and current applicability relation rather than rerunning adoption. Active catalog constitutions governed only their declared scopes; pending and dormant rows did not borrow authority. The active Propagation Loop, where adopted, closed changes with `updated`, reasoned `unaffected`, or fully bounded `affected/deferred` states and a scheduled realignment backstop. Newly fired signals returned to their owning catalog gates; rule friction used Rule Audit/Rule Death; corpus amendments cut over as exact sets (`START.md:57-80`, `START.md:84-106`; `STRUCTURES.md:243-266`; `METABOLISM.md:65-152`). |

## Termination and refusal checks

- **Tranche stop:** passed. A tranche may stop only after assessed units and split containers have recorded outcomes, destructive candidates have sufficient reference status, and every blocker is named; it cannot certify adoption (`ADOPTION.md:148`).
- **Global denominator:** passed. Full closure returns to the project-wide or declared complete-domain census and accounts for every unit as terminal, validly skipped, or a bounded non-authoritative unverified residual (`ADOPTION.md:89`, `ADOPTION.md:150`).
- **Split completion:** passed. Atomic children and the original container/path each require outcomes (`ADOPTION.md:115`, `ADOPTION.md:150`).
- **Truth versus force:** passed. Descriptive truth never supplies authority, normative force never supplies truth, and disputed or unknown force blocks affected mutation and certification unless authority resolves it or formally narrows the scope (`ADOPTION.md:104-110`).
- **Hazard refusal:** passed. Only confirmed, imminent exposure permits quarantine during assessment; contested overlapping bytes remain preserved absent emergency authority, and inability to isolate produces a hard block and escalation rather than an unsafe rewrite (`ADOPTION.md:133`).
- **Repair-versus-death:** passed. A viable selected owner with repairable false claims must be repaired and verified and cannot be retired merely because repair is pending (`ADOPTION.md:120`, `ADOPTION.md:127`, `ADOPTION.md:139`).
- **Reference-safe death:** passed. Unknown reference status blocks destruction; referenced units demote before D2 unless a governed absorber remains; forward resolution can be a verified successor, verified absence, or deliberate reference removal (`ADOPTION.md:89`, `ADOPTION.md:140-141`; `METABOLISM.md:129-139`).
- **Applicability closure:** passed on the normal path. Every row had an exact catalog literal, every earlier/narrower clause had `condition absent` or `in force`, pending fields were bounded, and no assessment-only marker survived certification (`START.md:19`; `ADOPTION.md:129`, `ADOPTION.md:150`).
- **Zero-blocker gate:** passed on the normal path and fails closed when owner/canonical drift, force disputes, destructive-reference unknowns, applicability ambiguity, or another blocking item remains. The only stated escape is an authority-approved scope reduction that removes the unit and all inbound effects (`ADOPTION.md:150`).
- **Exact identity:** passed. Review, certification, route cutover, and later authority were kept separate; certification attached to the exact reviewed control state, and drift after review would require review again (`PRINCIPLES.md:79-84`, `PRINCIPLES.md:108-118`; `ADOPTION.md:28`).
- **Steady-state entry:** passed after certification. Historical origin does not rerun Entry Point B; later work uses the applicability relation and task routes, with audit and propagation only where active (`ADOPTION.md:15`; `START.md:59-80`).
- **Stage 6 adverse branch:** incomplete as specified. The non-adopted multiple-owner case has a safe response inferable from `STRUCTURES.md:35`, but Stage 6 does not name it or define its exact entry contract; this is Major L1, not a false pass.

## Overall verdict

The corpus is usable for a full Entry Point B retrofit and terminates safely on the simulated normal path. Its assessment discipline, epistemic/normative split, repairable-owner protection, hazard exception, reference-safe demotion/death order, activation boundary, exact certification, and steady-state transition are coherent. Certification readiness is **qualified by one major usability finding**: Stage 6 needs an explicit non-adopted, multiple-owner local-entry branch so an autonomous operator need not invent the certification-critical discovery shape.
