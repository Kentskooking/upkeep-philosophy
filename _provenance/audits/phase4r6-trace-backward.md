# Phase 4 R6 backward traceability audit

## Verdict

**PASS — 0 blockers, 0 majors, 0 minors.**

Every normative family in the frozen R6 portable corpus traces backward to at least one sanctioned basis: a dispositioned inventory family, the approved checkpoint/contradiction architecture, or an accepted and enacted Phase 4 repair. The three wordings introduced after R5 are bounded corrections to already-approved contracts; none creates a new inventory mandate, changes a disposition, raises normative strength, or revives excluded/source-local machinery.

## Frozen input fingerprint

| Portable file | SHA-256 |
|---|---|
| `START.md` | `b768d783b6977d0580773b17de2388be2fecad43110397c68816eab6b77bb0f8` |
| `PRINCIPLES.md` | `c166221dcbd8070c5ff3150e2f3f8983b0a68ece70a263b3379403381741c167` |
| `STRUCTURES.md` | `13a175097ead5c736355e3edf69bfb110bd3b58ee46c4ffc91e0ae0557290e5d` |
| `METABOLISM.md` | `66282e39b5025b292a562b6728f05bccd9cd3aa888941ceeb4ff98bb0a76d335` |
| `ADOPTION.md` | `648f0330b7728c94d6367ad3f49480edc6d9c16e6b5f932ff015fa9154aa9717` |

These hashes were recomputed before the audit. The same five-file fingerprint is required at closeout; no portable file is in this audit's write scope.

## Scope and method

- **Read scope:** `portable/` and `_provenance/` only. No source repository, working-tree history, or `.git` evidence was consulted.
- **Write scope:** this audit report only.
- **Trace basis:** `_provenance/CHECKPOINT.md`, `_provenance/PRINCIPLE_INVENTORY.md`, `_provenance/inventory/DISPOSITION.md`, `_provenance/CONTRADICTION_REGISTER.md`, `_provenance/synthesis-spec.md`, and the Phase 4 adjudication/fix records through R5.
- **Unit of review:** each portable section-level normative family, including conditions, duty triggers, gates, exceptions, failure branches, cross-file owner routes, and closure criteria. Repeated pointers were checked as pointers rather than counted as independent rules.
- **Backward test:** for each family, identify a dispositioned principle owner or approved architecture/contradiction resolution; then check that synthesis preserved the invariant without importing a specimen mechanism, local measured value, historical origin story, or stronger activation claim. Text introduced in the R5-to-R6 repair was tested separately.
- **Catalog rule:** the 125 active principles are a traceability catalog, not 125 portable prescriptions. A row can be carried, adapted, merged into a theme, or deliberately not ported with reason. Absence of a one-to-one sentence is not a defect; unexplained normative text, disposition loss, or strength inflation is.

## Coverage accounting

| Population | Checked | Result |
|---|---:|---|
| Portable files | 5 / 5 | covered |
| Portable section-level normative families | 29 / 29 | traced |
| Active inventory records | 125 / 125 at disposition/owner-family level | accounted for |
| Inventory merge stubs | 7 / 7 | resolve to named canonical rows; not treated as extra mandates |
| Mission-scope exclusions | 8 / 8 | remain outside the portable set; no resurrection found |
| Activation classes | 5 / 5 (`12` constitutional, `24` artifact-conditional, `76` event-triggered, `10` risk/scale-conditional, `3` phase-dependent) | architecture preserved |
| Contradiction resolutions | CR-01 through CR-19 | represented in their assigned owner families; CR-19 remains the approved activation convention |
| Phase 4 repair generations used as lineage | initial synthesis, R2, R3, R4, R5 | bounded and traceable |
| New R6 wording corrections | 3 / 3 unique corrections | traced; no disposition change |

## Normative-family crosswalk

| # | Portable normative family | Sanctioned backward basis | Trace result |
|---:|---|---|---|
| 1 | `START` — charter and five-file single-role topology | Approved checkpoint five-file architecture; synthesis single-role and zero-residue constraints | Exact corpus role and non-overlap are architectural, not an extra source-derived mandate. |
| 2 | `START` — descriptive/normative authority, selection, certification, and conflict blocking | P-authority-ownership-01; P-agent-conduct-03; R3-K1/K2/K5 | Separate authority axes and exact-set certification preserve the adjudicated authority model. |
| 3 | `START` — dependency-ordered reading and task routing | P-routing-doc-structure-01/-02/-03; P-authority-ownership-05; approved entry-map role | Routes remain fact-light, task-directed, and subordinate to sibling owners. |
| 4 | `START` — applicability triage and corpus self-maintenance/closeout | Kernel/envelope activation architecture; P-change-propagation-08/-10; R3-K9; R5-GF-01 | Kernel friction, non-kernel audit, and closeout route to their owners. The optional Propagation Loop is now branched correctly. |
| 5 | `PRINCIPLES` — twelve-rule constitutional kernel | Twelve constitutional inventory records and their disposition homes, including P-authority-ownership-01, P-verification-evidence-01/-02/-03/-09, P-change-propagation-07/-08, and P-agent-conduct-01/-02/-03/-12/-15/-23 | Kernel membership and strength match the approved 12-rule constitutional class; conditional material is not promoted into it. |
| 6 | `PRINCIPLES` — conduct-envelope activation contract | Approved CR-19 taxonomy; synthesis condition/trigger rule; R3-K2/K4 | Existence conditions, duty triggers, role binding, thresholds, dormant state, and seed fallback preserve conditional activation. |
| 7 | `PRINCIPLES` — delegated-work auditing | P-verification-evidence-11/-13; P-provenance-records-25; P-agent-conduct-04/-05/-09/-10/-11; R5-RES-01 | Testimony, independent verification, exact-state approval, negative verdicts/assertions, and structured provenance remain one owned theme. Human, process, and agent handoffs are all in scope. |
| 8 | `PRINCIPLES` — verification and record-maintenance safety envelopes | P-agent-conduct-13/-20; governing retention/security/privacy bounds; R3-K3 | Read-only/scoped authorization, preview/recovery, sensitive-content handling, resource closeout, and blocked/substitute branches are outcome-level and host-neutral. |
| 9 | `PRINCIPLES` — artifact identity, integrity, custody, transfer, and acceptance | P-agent-conduct-14/-16/-17/-18; R4-L4 | Canonical status follows declared authority and acceptance, not physical residence. Original transfer is governed; projections/structured changes remain examples. |
| 10 | `PRINCIPLES` — procedure homes and pre-gates | P-authority-ownership-07; P-agent-conduct-08/-21; P-routing-doc-structure-11 | Human and machine actors are both supported; heavyweight/pre-creation controls retain their conditions and early-audit qualification. |
| 11 | `PRINCIPLES` — cross-boundary coupling | P-structured-maps-03/-04/-12; P-routing-doc-structure-13/-14/-15; pointer-only dedup decisions | Stable identifiers, shared boundaries, sanctioned dependency surfaces, and seam ownership point to structural owners rather than duplicating them. |
| 12 | `PRINCIPLES` — diagnostic and consultation records | P-provenance-records-13/-23; P-interpretation-pitfalls-07/-10/-11/-12; do-not-generalize decisions | Durable-record duties and owner pointers are retained; specific probes, recipes, scratch layouts, and tools are not generalized. |
| 13 | `STRUCTURES` — eligibility, adoption, activation, measurement, and retirement | Approved checkpoint lifecycle; CR-19; R3-K2/K4; R4-L3/L5 | Signals create decision eligibility, not automatic universal mandates. Adoption requires authority or a value/risk case; decay uses bounded evidence rather than specimen constants. |
| 14 | `STRUCTURES` — owner documents | P-authority-ownership-02/-03/-06/-08; P-verification-evidence-12/-14; P-routing-doc-structure-04 through -15 | Canonical topic ownership, charters, boundaries, optional-external states, review evidence, and topology duties retain their conditions and owner. |
| 15 | `STRUCTURES` — document content standards | P-provenance-records-08/-14; P-interpretation-pitfalls-01 through -06, -09, -15 | Current/history/intent segregation, status residue, absence semantics, coverage, disambiguation, and damage-vs-fix duties trace to dispositioned rows. |
| 16 | `STRUCTURES` — entry and routing layer | P-authority-ownership-05; P-routing-doc-structure-01/-02/-03; CR-02/-03/-04; R3-K8 | One logical entry relation, pointer/fact boundary, cold discovery, and fact-free shim exception implement the approved topology. |
| 17 | `STRUCTURES` — maps and inventories | P-structured-maps-02 through -16; P-interpretation-pitfalls-07/-10 through -14; CR-06/-07 | Schema, identifiers, boundaries, claim classes, anchors, inventories, probes, and risk topology trace to rows; local hotspot lists and environment recipes are explicitly derived, never imported. |
| 18 | `STRUCTURES` — freshness machinery | P-freshness-live-truth-01 through -06/-08; P-interpretation-pitfalls-03; CR-08/-09/-10/-15/-16 | Live-vs-retained authority, stamp semantics, refresh triggers, instance backstops, and fork declarations match approved resolutions. Source decay numbers remain provenance-only. |
| 19 | `STRUCTURES` — provenance and decision records | P-provenance-records-01 through -09, -17/-18; CR-11/-12/-13; R2-F10 | History remains subordinate to current owner truth, visible correction replaces silent revision, recency requires pruning, and records alone do not activate an index. |
| 20 | `STRUCTURES` — mirrors and derived copies | P-authority-ownership-04/-08; CR-01; mechanism-neutral outcomes from CR-17/-18 | Direction, source/status labels, parity checks, pending lag, and reliance gates preserve the approved mirror contract without imposing browser, launcher, or repository machinery. |
| 21 | `STRUCTURES` — executable guards | P-verification-evidence-05/-15; P-structured-maps-10; CR-06/-07/-10; R3-K2/K3 | Guards are claim-scoped, actually runnable, cadence/coverage declared, and conditional on feasibility, authority, and cost/risk; checkability alone is not a mandate. |
| 22 | `STRUCTURES` — propagation loop | P-change-propagation-01 through -06/-09; P-change-propagation-08; CR-05/-14/-15; R3-K9; R4-L3/L7 | Enumeration, total routing, synchronization, authority-order propagation, honest closeout, and lag handling trace to accepted owners. Atomicity is a completion invariant with bounded pending states, not a false claim that every surface is always synchronous. |
| 23 | `METABOLISM` — rule birth | P-provenance-records-11/-13/-14/-23; P-change-propagation-10; R3-K2/K4 | Evidence, owner, condition/trigger, installation, removal footprint, record class, and first review form a complete birth transaction without promoting origin stories. |
| 24 | `METABOLISM` — rule audit and realignment | P-change-propagation-10; P-provenance-records-12/-24; contradiction warning-sign resolutions; R3-K9 | Audit is scheduled and self-applying, metadata mutation is governed, transitional markers need reevaluation, and realignment cannot license unrelated work. |
| 25 | `METABOLISM` — rule death | P-provenance-records-10/-19/-20/-21/-22; CR-11/-12/-13/-14; R3-K6 | Demotion, inbound-reference handling, preservation/destruction authority, rerouting, retirement, and lesson-only decay arcs retain lifecycle and retention bounds. |
| 26 | `METABOLISM` — anti-process gate and seed channel | P-change-propagation-07; P-provenance-records-15/-16; approved recent-only qualifications; R3-K5; R4-L1 | Extend-before-create, conditional automation, gap debt, evidence-not-vote-counting, and the pending non-authoritative seed are sanctioned. The seed is a host channel, not a required sixth file. |
| 27 | `METABOLISM` — self-application | P-change-propagation-10; approved kernel/non-kernel amendment split; R3-K4/K9 | The corpus applies its own birth/audit/death contract with scheduled owners and the constitutional amendment exception. |
| 28 | `ADOPTION` — greenfield installation, first-task binding, watch posture, and close gate | Approved five-file architecture and activation taxonomy; R3-K4/K5/K8; R4-L1/L3; R5-GF-02 | Exact-set pending installation, full seed contract, provisional route, first-document duties, signal decisions, and blocking closure trace to accepted repairs. Post-graduation decisions route to the governed successor. |
| 29 | `ADOPTION` — legacy census, classification, triage, staged reconciliation, zero-blocker closure, and symmetric traps | R2-F10/F13; R3-K1/K5/K7/K8/K9; R4-L2/L3/L5; all relevant structure/metabolism dispositions | Truth and normative-force axes are separate; sampling cannot create authority; diagnostic perturbation is bounded; catalog gates are discharged; decay is interval-bounded; certification requires zero unresolved blockers except a fully effect-removing authority-approved scope reduction. |

## R6 wording-specific trace

| R6 correction | Backward lineage | Strength/activation test | Result |
|---|---|---|---|
| `START.md`: documented-change closeout branches to the Propagation Loop only when that cross-cutting contract is adopted; otherwise it uses constitutional honest closeout and a recorded local response | R5-GF-01; P-change-propagation-08; `STRUCTURES.md` Propagation Loop adoption gate | Removes an accidental unconditional activation. It does not weaken completion honesty or add a structure. | traced, no new norm |
| `ADOPTION.md`: watch decisions use the active seed before graduation and its governed successor afterward | R5-GF-02 plus the duplicate R5 backward finding; R4-L1 seed lifecycle; `METABOLISM.md` seed graduation/retirement contract | Repairs a stale route while preserving one governed record channel. It does not prolong the seed or mandate a new artifact. | traced, no new norm |
| `PRINCIPLES.md`: delegated handoff trigger is `cross-actor or delegated` among people, processes, or agents | R5-RES-01; P-agent-conduct-11 and the delegated-work parent contract | Restores the already-approved actor universe; it does not enlarge the duty beyond an issued/answered delegated handoff. | traced, no new norm |

## Boundary and exception checks

- The checkpoint's first amendment is preserved: measured decay rates and source-repository half-lives remain provenance evidence; the portable corpus teaches adopters how to measure and bound their own decay.
- The checkpoint's second amendment is preserved: inventory membership never becomes automatic activation or a requirement for one portable sentence per PID.
- The checkpoint's third amendment is preserved: constitutional, artifact-conditional, event-triggered, risk/scale-conditional, and phase-dependent rules remain distinct; eligibility signals do not themselves compel adoption.
- All recent-only patterns retain an early-audit or provisional qualifier at their portable owner, including derivative reliance, zero-context review, placeholder bans, frozen-to-maintained subordination, heavyweight procedure entry, and automation/gap defaults.
- Do-not-generalize material remains outcome-level: local hotspot contents, concrete probe/recipe sets, protocol mechanics, scratch-file layouts, browser/capture policy, launcher invocation, repository commands, and specific external integrations were not promoted.
- P-authority-ownership-09 and the other seven mission-scope exclusions remain unported. Their portable residue, where any was sanctioned, is owned by separate active PIDs rather than smuggled back under generalized wording.
- The five-file topology remains closed: no sixth portable artifact, duplicate topic owner, or provenance-only prerequisite is introduced.

## Findings and counts

No actionable traceability defect was found.

| Severity | Count |
|---|---:|
| Blocker | 0 |
| Major | 0 |
| Minor | 0 |

**Final result: PASS.**

## 2026-07-13 ancestry and census erratum

Two statements above are corrected for the final Phase 4 gate:

- Phase 2 checkpoint amendment 3 authorizes only the five-class activation taxonomy. It does not authorize the later rule that eligibility does not compel adoption. The two-stage signal → eligibility → applicable mandate or recorded protection/risk/full-upkeep decision traces to `_provenance/PHASE4_APPROVAL_ADDENDUM.md` dated 2026-07-13. R4 L3 is repair history, not retroactive Phase 2 approval.
- P-authority-ownership-09 is the single active `not-ported` record. It is separate from the eight checkpoint exclusions: P-verification-evidence-07, P-verification-evidence-08, P-verification-evidence-10, P-verification-evidence-16, P-verification-evidence-17, P-agent-conduct-06, P-agent-conduct-07, and P-agent-conduct-19. Thus the correct accounting is eight excluded records plus one active not-port, each unported except for sanctioned residue owned by other active PIDs.

The final R7 backward trace uses the addendum and corrected census as controlling evidence.
