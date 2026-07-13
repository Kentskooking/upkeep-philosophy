# Phase 4 R9 Blind Greenfield Usability Audit

## Record contract

- **Production date:** 2026-07-13, America/Chicago.
- **Producing actor:** R9 blind greenfield review agent (`/root/r9_greenfield`).
- **Record owner:** the commissioning Phase 4 audit operator.
- **Maintenance class:** frozen evidence record; any correction should be visibly marked or made by a forward-superseding record.
- **Purpose:** test whether an agent can operate the exact portable corpus snapshot from an empty declared repository scope through adoption and the later upkeep lifecycle without hidden context.
- **Evidence status:** direct static inspection and cold-path simulation of the exact hashes below. This report is decision evidence, not a host adoption, approval, or certification event.
- **Retention/routing:** the host-selected `_provenance/audits/` channel supplied by the commissioning task. No broader retention authority is inferred.

## Blind boundary

The review read only these product files:

- `portable/START.md`
- `portable/PRINCIPLES.md`
- `portable/ADOPTION.md`
- `portable/STRUCTURES.md`
- `portable/METABOLISM.md`

I did not read `_provenance`, prior audit reports, prior reviewer findings, corpus history, or implementation rationale. The supplied fingerprints were used only as snapshot-integrity oracles. The scenario was a cold, agent-operated repository scope with no inherited artifact or governing source; if that premise were false, the corpus itself correctly routes to Entry Point B instead.

The simulation was non-operational: it traced required decisions, records, routes, and gates but did not create a host adoption, host document, seed channel, certification, or retirement transaction. This avoids inventing host authority or mechanisms while still testing whether every required next action is reachable.

## Method

1. Hash the five files before review and hash the specified bytewise-lexicographic manifest.
2. Enter through `START.md` with no prior path knowledge.
3. Follow the dependency route through the constitutional kernel and `ADOPTION.md` Entry Point A.
4. Simulate selection, installation, the eligibility/adoption split, exact-state certification, the first maintained host document, ordinary upkeep, scheduled and friction-driven audit, and retirement.
5. At each stage, test for a named owner, observable trigger, required record, blocking rule, and terminating next route.
6. Separately stress the truth/authority split, high-stakes solo review, whole-corpus audit routing, general evidence-output ownership, and post-adoption duty firing.
7. Re-hash the five files after report creation and inspect the scoped worktree state for portable mutation or staging.

Severity policy was literal: any unreachable or unsafe required lifecycle path would be reported at its actual severity. Passing requires zero blockers and zero majors.

## Before-review integrity

| Input | Expected SHA-256 | Observed SHA-256 | Match |
|---|---|---|---|
| `portable/START.md` | `3f9584055526babcff2da5ae4f3f35d62ba1cb6442e656f2ae220195cf0e2076` | `3f9584055526babcff2da5ae4f3f35d62ba1cb6442e656f2ae220195cf0e2076` | yes |
| `portable/PRINCIPLES.md` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` | yes |
| `portable/STRUCTURES.md` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | yes |
| `portable/METABOLISM.md` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` | yes |
| `portable/ADOPTION.md` | `42edb86ac0a15f6850cf12676cf702f36423016fedf0b2889fd22465d7b74598` | `42edb86ac0a15f6850cf12676cf702f36423016fedf0b2889fd22465d7b74598` | yes |
| Combined lexicographic manifest | `02500ce9b4cf3dd47c6dc93affb8f7cde4883c8982fb7396e538fb2a0375c2d8` | `02500ce9b4cf3dd47c6dc93affb8f7cde4883c8982fb7396e538fb2a0375c2d8` | yes |

The combined manifest was serialized by sorting exact relative paths bytewise and concatenating UTF-8 lines of `<relative-path>\t<file-sha256>\n` in this order: `ADOPTION`, `METABOLISM`, `PRINCIPLES`, `START`, `STRUCTURES`.

## Cold lifecycle simulation

| Stage | Agent path and required outcome | Result |
|---|---|---|
| Scope selection | `START.md` distinguishes a genuinely empty declared scope from any scope with an inherited descriptive or governing source. The former reaches Entry Point A; the latter cannot be laundered through greenfield and reaches Entry Point B. Selection activates the constitutional kernel for the authorized transaction and establishes the seed-record duty without yet granting the rest of the portable baseline standing. | Reachable and terminating. |
| Entry A host contract | Installation first requires scope, governing authority, store/history, distinct capture/review/certification/publication events, steward and fallback, landing surface, thresholds, first audit trigger, and the complete seed contract. Missing authority, discovery proof, or exact-set review leaves adoption explicitly pending. | No hidden prerequisite or false-complete route. |
| Placement and discovery | The five files and seed are bootstrap infrastructure, not evidence that unrelated host structures exist. The smallest fact-free landing route must reach `START.md` and the pending seed channel, and a cold reader must demonstrate that route before entry can close. | Avoids premature host structure and tests actual reachability. |
| Eligibility, then adoption | Each exact `STRUCTURES.md` signal establishes eligibility only. A separate recorded gate then requires the same-outcome governing mandate or a protection/risk/full-upkeep comparison. The accountable role chooses adoption, continued watching, or the smallest local response; an unresolved comparison leaves the structure unadopted. The Entry A watch table covers all seven artifact classes and both cross-cutting contracts one-for-one. | The two stages cannot collapse by resemblance, predicted risk, or mechanism availability. |
| Certification | The exact installation and landing-route set is reviewed and identified before the host-authorized certification event. Capture or commit alone is not approval. Certification gives normative standing only within the recorded scope and does not make descriptive claims true. Any unmet blocking item keeps Entry A open. | Review, revision capture, certification, publication, truth, and authority remain distinct. |
| First maintained host document | The complete single-document bootstrap and temporal-segregation override fire immediately: charter/selection function, temporal and maintenance class, maintainer, intake, and revisit trigger are required. The document becomes the project entry, replaces the provisional seed-pointer topology, and triggers another cold discovery check. Content Standards and the Propagation Loop become eligible for prompt gate decisions; they are not silently adopted. A second topic home, not the first document alone, makes multi-owner topology eligible. | Earlier duties fire without over-activating the catalog. |
| Ordinary upkeep | The kernel continues to require evidence-first claims, narrow-owner edits, protected shared state, task-bound write scope, and honest close-out. If the Propagation Loop has been adopted, its per-event steps and completion states fire; otherwise `START.md` explicitly falls back to the kernel and the recorded local response. Adopted content, structure, freshness, mirror, guard, and record clauses fire only on their named events or earlier overrides. | Post-adoption work has a usable minimum and no aspirational blanket burden. |
| Audit | Adoption records an initial trigger; adopted structures and cross-cutting contracts bootstrap their own conservative audit clock. Friction and named decay signs trigger earlier audit. A whole-corpus audit routes from `START.md` Corpus Self-Maintenance through all five files and then `METABOLISM.md` Self-Application, with kernel friction diverted to deliberate constitutional amendment rather than ordinary drift retirement. | Scheduled, event-driven, and whole-corpus routes all resolve. |
| Retirement | A live or referenced unit first demotes/neutralizes under D1; D2 then requires authority, effective date, reason, evidence, reference sweep, forward resolution, and retention-compliant history. An unreferenced fully superseded unit may go directly to D2. Route/discovery updates and a verified successor, current-absence statement, or deliberate reference removal prevent dead ends. Retired-for-cause mechanisms also receive a conditional do-not-reintroduce record. | Retirement is reversible where allowed, explicit where irreversible, and cannot silently delete authority or references. |

## Required edge probes

### Separate descriptive-truth and normative-authority axes

**Pass.** `START.md` Authority and kernel principle 1 define independent evidence and authority orders. Entry A records governing authority before certification; kernel principles 3, 6, and 10 prevent a reviewed or certified document from borrowing descriptive truth. Entry Point B independently confirms that the distinction survives mixed descriptive and imperative content. No route resolves a factual conflict by owner designation, rhetoric, observed practice, tool capability, or certification.

### High-stakes certification in a strictly solo topology

**Pass.** `START.md` has an explicit high-stakes row, including strictly solo work, to the Conduct Envelope. Risk-Selected Review Independence is in force on the proposed certification and requires the governing owner to record the independence choice. If required separation is unavailable, certification blocks unless that owner authorizes a bounded exception with compensating controls and discloses the lost independence. This is a reachable gate, not an impossible two-person mandate or an implicit self-approval.

### Whole-corpus audit routing

**Pass.** The task-specific `START.md` row routes to Corpus Self-Maintenance, requires all five files, and terminates at `METABOLISM.md` Self-Application. Self-Application invokes A1/A2 for the portable set, preserves the kernel's amendment exception, and routes supersession through D1/D2. The corpus steward and next audit are bound at adoption, so the route has both an actor and a trigger.

### General evidence-output ownership

**Pass.** `METABOLISM.md` A8 explicitly owns the general retained-or-relied-on audit/evidence-output case and requires time/era, method and host context, nontrivial scope/per-item summary, material caveats, and a host-approved durable route. Its explicit handoff to B6 supplies date, owner, maintenance class, and reachability. Delegated-work provenance adds cross-actor fields only; it does not own or orphan the solo case.

### Post-adoption duty firing

**Pass.** The corpus distinguishes constitutional duties, earlier explicit overrides, adopted artifact-class constitutions, adopted cross-cutting contracts, and event/risk/phase triggers. In the simulated sequence, corpus self-maintenance fires after certification; the first-document bootstrap and temporal segregation fire on the first document; Content Standards and the Propagation Loop receive decisions rather than automatic activation; adopted clauses then fire on their named events. Dormant rules are not treated as violations, while undefined thresholds or unresolved ties cannot silently waive a gate.

## Findings

No blocker, major, or minor usability finding was observed in the tested snapshot. No concern was downgraded or omitted to obtain a passing result.

| Severity | Count |
|---|---:|
| Blocker | 0 |
| Major | 0 |
| Minor | 0 |

## Verdict

**PASS — 0 blockers, 0 majors, 0 minors.**

An agent starting with only the portable corpus can reach and complete the tested greenfield lifecycle while keeping truth separate from authority, eligibility separate from adoption, revision separate from certification, and adoption-time duties separate from post-adoption triggers. The required solo-review, whole-corpus audit, general evidence-record, upkeep, and retirement branches are explicit and terminating.

This verdict is a usability and internal-route finding for the exact hashed snapshot. It is not certification of any host adoption or a claim that unmodeled host law, authority, controls, or retention requirements have been satisfied.

## After-review integrity and close-out

| Input | Expected SHA-256 | Observed after SHA-256 | Match |
|---|---|---|---|
| `portable/START.md` | `3f9584055526babcff2da5ae4f3f35d62ba1cb6442e656f2ae220195cf0e2076` | `3f9584055526babcff2da5ae4f3f35d62ba1cb6442e656f2ae220195cf0e2076` | yes |
| `portable/PRINCIPLES.md` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` | yes |
| `portable/STRUCTURES.md` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | yes |
| `portable/METABOLISM.md` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` | yes |
| `portable/ADOPTION.md` | `42edb86ac0a15f6850cf12676cf702f36423016fedf0b2889fd22465d7b74598` | `42edb86ac0a15f6850cf12676cf702f36423016fedf0b2889fd22465d7b74598` | yes |
| Combined lexicographic manifest | `02500ce9b4cf3dd47c6dc93affb8f7cde4883c8982fb7396e538fb2a0375c2d8` | `02500ce9b4cf3dd47c6dc93affb8f7cde4883c8982fb7396e538fb2a0375c2d8` | yes |

- **Portable-file mutation:** none.
- **Other mutation:** this audit report was the only file created or edited by this review.
- **Staging:** none performed; this report is not staged.
- **Commit:** none performed.
- **Certification:** none performed.
- **Validations run:** complete read of all five files, task-route and heading-route inspection, the cold lifecycle trace above, five individual SHA-256 checks before and after, deterministic combined-manifest checks before and after, and scoped worktree/staging inspection.
- **Validations intentionally not run:** no prior-report comparison (blind boundary) and no live host adoption or destructive retirement exercise (no host authority or state). Neither limits the internal-route verdict for this exact portable snapshot.
