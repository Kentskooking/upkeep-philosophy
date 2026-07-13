# Phase 4 R3 trace-forward audit — inventory to portable

Reviewer: fresh trace-forward reviewer. Date: 2026-07-12.

## Scope and integrity gate

Read scope was limited to `portable/` and `_provenance/`. No sibling repository or git history was read. The audit direction was each active inventory PID to its single disposition and then to the portable owner claimed by that disposition. Exclusions and merge stubs were checked separately.

| File | SHA-256 | Frozen prefix | Result |
|---|---|---|---|
| `portable/START.md` | `bdd7822c6733f0c8d3d12367fb215ee4eff92f9521a283cb04239eddd81f864c` | `bdd7822c6733` | match |
| `portable/PRINCIPLES.md` | `04cd7339579919b3e78cc6273c75a903e86490910374849c4fb09bb41e3cea99` | `04cd73395799` | match |
| `portable/STRUCTURES.md` | `c17b6a5a7e2221ee83c6e5753769cb8bbb885e096da6791644c7cd809a9b7896` | `c17b6a5a7e22` | match |
| `portable/METABOLISM.md` | `3c894b3d553b567e85fabad03bf401920828cb824479b3215ec8f554ca82d6fc` | `3c894b3d553b` | match |
| `portable/ADOPTION.md` | `712de90a4e8a7ee9be5f1686004ce0c8c485ac5ccd4788f3019aaa592745495e` | `712de90a4e8a` | match |

Mechanical roster result: **140 rows, 140 unique PIDs, no duplicate PID**. Dispositions are 90 `carried`, 22 `merged-into-theme`, 12 `adapted`, 1 `not-ported`, 8 `excluded`, and 7 `merge stub`. The first four classes total the required **125 active PIDs**.

Coverage: authority-ownership 9/9 · verification-evidence 11/11 · change-propagation 10/10 · structured-maps 15/15 · freshness-live-truth 7/7 · provenance-records 25/25 · agent-conduct 20/20 · routing-doc-structure 14/14 · interpretation-pitfalls 14/14 = **125/125 active PIDs checked**. Also checked: **8/8 exclusions** and **7/7 merge stubs**.

## Findings

### MAJOR-01 — Three recent-synthesis claims port at full authority with their approved untested status erased

- **PIDs:** `P-authority-ownership-08`, `P-provenance-records-16`, and the recent-only placeholder-ban sub-component of `P-structured-maps-06`.
- **Portable locations:** `STRUCTURES.md § Mirrors And Derived Copies` (`Derived material is non-authoritative unless labeled`; `Governance artifacts enter version control before being relied on`); `METABOLISM.md § When Not To Add Process` (N2 and N3); `STRUCTURES.md § Maps And Inventories` (`Honest anchors`).
- **Evidence:** `CHECKPOINT.md § 3` classifies AO-08 and PR-16 as one-day-old, uncommitted, zero-cycle generalization hypotheses and flags SM-06's explicit placeholder ban as a recent-only sub-component. `CHECKPOINT.md § 6` is binding: recent-synthesis-only content “ports only with its untested status stated.” No untested/newer/less-tested/generalization-hypothesis qualification appears anywhere in `portable/`. The disposition notes instead say AO-08's status is “noted” and PR-16's status is “neutralized by analytic rationale”; neither satisfies the approved portable-status requirement, and SM-06's row does not disclose the issue.
- **Why major:** the rules exist at their claimed owners, but traceability overstates their evidentiary strength and violates a user-approved porting condition for three active inventory claims.
- **Correction:** state at each portable owner that the rule or clause is newer and less field-tested than neighboring rules and should be audited early; alternatively obtain and record a checkpoint amendment that explicitly waives the status-in-portable requirement. Then align the three disposition notes with that decision.

### MAJOR-02 — AC-17 and AC-18 mandatory invariants are demoted to optional illustrations while their dispositions claim a full thematic merge

- **PIDs:** `P-agent-conduct-17`, `P-agent-conduct-18`.
- **Portable location:** `PRINCIPLES.md § The Conduct Envelope`, `Artifact-Integrity Conduct`, especially the sentence introducing lines 135–137 as “conditional illustrations.”
- **Evidence:** AC-17's protected invariant is that a pristine reference baseline survives every work session and non-mutation is attested, not assumed. AC-18's protected invariant is that only machine-validated, human-approved, previewed patches may change canon and that apply tooling makes the safe path unavoidable. The portable section declares only two governing invariants: protected-semantic-core survival and no shadow canonical source. It then places `Never mutate the reference baseline` and `Gate inbound lower-trust output` below an explicit optional-illustration disclaimer. AC-17's baseline invariant is not entailed by either governing invariant. AC-18 retains validation and review in the no-shadow rule, but preview and safe-path-only application are optionalized. `DISPOSITION.md` nevertheless says AC-17 and AC-18 are `merged-into-theme`, describes their full rules as carried, and for AC-18 says the full rule was verified present.
- **Why major:** two active PIDs—one of them the drafter-flagged CORE AC-18—do not bind at the strength their inventory records and dispositions claim. This is more than mechanism substitution: the claimed invariants are optional.
- **Correction:** either promote outcome-level versions into the governing artifact-integrity rules (for example, preserve an untouched or provably recoverable baseline; require validation, independent review, preview, and a non-bypassable apply boundary when lower-trust output can reach canon), or change the rows to `adapted`/`not-ported` and state exactly which mandatory legs were demoted and why. AC-18's CORE status makes promotion the cleaner correction.

### MINOR-01 — VE-05's adapted port drops sanctioned baseline, universal-closer, and command-freshness clauses

- **PID:** `P-verification-evidence-05`.
- **Portable location:** `STRUCTURES.md § Executable Guards`, especially `Prescribe only what runs` and `Run around the change and globally`; diffuse secondary coverage in `§ Maps And Inventories` and `§ Freshness Machinery`.
- **Evidence:** the record's post-rescope statement and protected invariant require change-class-scoped runnable recipes, a pre-change baseline so old breakage is separable from new breakage, a minimum mechanical closer for every edit session including doc-only edits, and ownership/refresh triggers for embedded commands. The portable owner requires checks after edits and periodic global runs, but not a pre-change baseline or a universal minimum closer. Command freshness is only indirectly approximated. The record's own do-not-generalize note says the specific commands are local but the command-map plus baseline/closer pattern ports; the `adapted` disposition does not disclose all of this narrowing.
- **Correction:** add the portable baseline/closer/command-freshness outcomes, or expand the `adapted` note to identify each deliberately omitted leg and the approved reason for omission.

### MINOR-02 — VE-14's single-instance evidence caveat is lost

- **PID:** `P-verification-evidence-14`.
- **Portable location:** `STRUCTURES.md § Owner Documents`, `Zero-context review for new documentation`.
- **Evidence:** the group record says the evidence is one occurrence, standing-practice status is unknown, and the assembler should weight it as promising practice rather than established norm. The portable bullet makes every gap raised by a zero-context reader an unconditional defect and gives it the same authority as multiply supported neighboring rules. The disposition claims a full carry without the evidence-strength caveat.
- **Correction:** label the practice as an early-audit candidate or require resolution of every finding (fix, clarify, reject with rationale, or defer) rather than automatically accepting every gap as a defect; if full mandate strength is intended, record the explicit promotion rationale in provenance and disposition.

### MINOR-03 — FLT-08 loses the default-fork rationale leg of its stated invariant

- **PID:** `P-freshness-live-truth-08`.
- **Portable location:** `STRUCTURES.md § Freshness Machinery`, `Volatile defaults as governed snapshots`.
- **Evidence:** the inventory invariant has three legs: a refreshed current-state snapshot, every default-policy fork named with its backward-compatibility rationale, and an authoritative per-instance backstop. The portable owner strongly carries the snapshot, lockstep refresh, owner-copy, mechanical-refresh, and backstop duties, but never requires naming a default fork or its rationale. Generic intentionality-marker text elsewhere is not the claimed owner and does not name this case.
- **Correction:** add a clause requiring each intentionally divergent default set to name the fork and rationale, or change the row to `adapted` and route that leg explicitly to a real owner.

### MINOR-04 — AC-08's “observed pattern, not doctrine” caveat is not carried

- **PID:** `P-agent-conduct-08`.
- **Portable location:** `PRINCIPLES.md § The Conduct Envelope`, `Procedure Homes And Boundary Pre-Gates`, `Heavyweight procedures run only on deliberate selection`.
- **Evidence:** the group record says deliberateness is unknown, calls the source pattern “observed pattern, not doctrine,” and warns that it may be convention drift. The disposition says weak provenance is handled by conditional phrasing, but the portable condition only identifies when the rule activates; it does not qualify evidence strength. The rule is stated as settled doctrine.
- **Correction:** state that the invocation-policy form is a candidate to audit early, or record a reasoned promotion from observed pattern to portable doctrine and update the disposition note accordingly.

### MINOR-05 — RDS-07 is approved as phase-dependent but disposition and portable taxonomy relabel it risk/scale-conditional

- **PID:** `P-routing-doc-structure-07`.
- **Portable location:** `STRUCTURES.md § How Structures Earn Their Existence` and `§ Owner Documents`, `Volatility partitioning`.
- **Evidence:** the group record, master index, and approved checkpoint all classify RDS-07 as one of exactly three genuinely phase-dependent survivors: it activates when a corpus is mature enough that stable and volatile knowledge have measurably different change rates. The portable clause preserves that operative maturity condition but labels it `risk/scale`, while the activation model says every rule belongs to one of only four kinds and omits phase-dependent entirely. The disposition goes farther, claiming the record was carried “as risk/scale-conditional (maturity condition), not phase-scheduled.” This contradicts the sanctioned inventory classification even though the practical condition remains recognizable.
- **Correction:** restore `phase-dependent` to the portable activation taxonomy and this clause, or formally reclassify the inventory/checkpoint before claiming a risk/scale carry. Align the disposition note with the approved classification.

## Explicit not-port check

`P-authority-ownership-09` is the sole active `not-ported` row. **Clean.** The reason is concrete: the entitlement-gated local-record plus later vendor-populate/readback sequence is one integration incident that round-two adjudication declined to generalize. No vendor/plan-specific doctrine remains in `portable/`. Its sanctioned generic residue is not lost:

- one canonical source per duplicated fact: `STRUCTURES.md § Owner Documents`;
- directional sync and parity verification: `STRUCTURES.md § Mirrors And Derived Copies`;
- project policy before external guidance: `STRUCTURES.md § Owner Documents`;
- optional externals defined in present and absent states with reported fallback: the same owner section;
- no returned external copy becomes canon without validation/review: `PRINCIPLES.md § The Conduct Envelope`.

## Exclusions — 8/8 clean

No excluded record was resurrected as a portable mandate, and each sanctioned residue is either present only at its named active owner or intentionally absent:

| Excluded PID | Result |
|---|---|
| `P-verification-evidence-07` | Artifact-first diagnosis order absent; only the AO-07 executable-procedure routing residue remains. |
| `P-verification-evidence-08` | Consumer-fidelity run-success gate absent; only CP-08's “superficial signal is not completion” documentation residue remains. |
| `P-verification-evidence-10` | Production-path reproduction/masking-variable method absent; evidence-integrity principles remain under VE-09/VE-11. |
| `P-verification-evidence-16` | Product eval-set gate absent; measurement honesty and sustainable registry curation remain under PR-05/SM-16. |
| `P-verification-evidence-17` | Minimum quantity/diversity parameter-tuning gate absent; no standalone replacement principle was created. |
| `P-agent-conduct-06` | WIP-limiting bounded-increment mandate absent; attributable diffs, separately scoped realignment, and the retired-protocol lesson remain under their active owners. |
| `P-agent-conduct-07` | Supervised-default/autonomy-opt-in runtime policy absent; no residue was sanctioned. |
| `P-agent-conduct-19` | Frugality/cache/batching quota policy absent; only independently owned consent and reported-degradation rules remain. |

## Merge stubs — 7/7 clean

Each stub points to an extant active canonical row, and its absorbed invariant is present at that canonical's portable owner:

- `P-verification-evidence-06` → `P-change-propagation-08` (honest completion gate).
- `P-structured-maps-01` → `P-change-propagation-04` (co-update manifest plus synchronization key).
- `P-freshness-live-truth-07` → `P-interpretation-pitfalls-03` (era/change-event anchoring).
- `P-routing-doc-structure-12` → `P-change-propagation-07` (extend the narrow owner before creating).
- `P-routing-doc-structure-16` → `P-provenance-records-08` (scope qualifier and denied overgeneralization).
- `P-routing-doc-structure-17` → `P-provenance-records-07` (operational takeaway).
- `P-interpretation-pitfalls-08` → `P-provenance-records-10` (do-not-reintroduce prohibition with cause and exit condition).

## Clean active cases

**115/125 active PIDs have a complete, honest forward trace with no finding in this audit.** Clean counts by group:

| Group | Clean / active |
|---|---:|
| authority-ownership | 8 / 9 |
| verification-evidence | 9 / 11 |
| change-propagation | 10 / 10 |
| structured-maps | 14 / 15 |
| freshness-live-truth | 6 / 7 |
| provenance-records | 24 / 25 |
| agent-conduct | 17 / 20 |
| routing-doc-structure | 13 / 14 |
| interpretation-pitfalls | 14 / 14 |

Notable clean cases include the six assembler-resolved rows (`P-verification-evidence-05`, `-11`, `-12`, `-14`, `-15`, `P-provenance-records-01`) for row ownership and content presence—the VE-05/VE-14 findings above concern strength/caveat honesty, not missing rows; the drafter-flagged `P-verification-evidence-04` and `P-agent-conduct-14`; all ten change-propagation records; all fourteen interpretation-pitfalls records; every do-not-generalize mechanism exclusion; and all cross-owner pointers named by double-disposition reconciliation.

## Counts and verdict

| Severity | Count |
|---|---:|
| BLOCKER | 0 |
| MAJOR | 2 |
| MINOR | 5 |
| **Total** | **7** |

**Verdict: FAIL — two unresolved majors.** The census, unique ownership, sole explicit not-port, all exclusions, and all merge stubs are structurally sound. Forward trace fails because three recent-only claims lose a binding approved evidence-status qualification, and two artifact-integrity PIDs are represented only as optional mechanisms while their dispositions claim their mandatory invariants were merged at full strength. The five localized minors should be corrected in the same trace-honesty pass.
