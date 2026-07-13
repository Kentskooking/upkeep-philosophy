# Phase 4 R13 Blind Internal-Consistency Audit

## Scope and method

This was a fresh, text-internal audit of exactly the five current portable documents. No provenance, history, prior audit, or non-portable substantive source was read. The review traced definitions, section routes, activation classes, applicability states, transaction-time force, adoption/activation cutovers, record write homes, preservation and hazard handling, propagation gates, truth and normative-force classes, assurance coverage, and demotion/retirement paths.

Input identity at audit start:

| Path | SHA-256 |
|---|---|
| `portable/ADOPTION.md` | `71d941fd0bf6506bd26799504f8e7245b2019153058cc319336960ba31654a52` |
| `portable/METABOLISM.md` | `1b7470164c4be8a882b8a9afd37c3819c15e66a3e21d2cc90343392b730d982b` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/START.md` | `f204820c0649bcea17ec00622868d67aa157f57514e5a9bdb738485b4619a488` |
| `portable/STRUCTURES.md` | `051abc1c8dadc043e99628341f96f66b6c8e0a9ba4a3a18c973c7fa31655b2e9` |

The combined SHA-256 of bytewise rows `<path>\t<sha>\n`, ordered by pathname, was `3832e45017d4224c7a9366b44069fc6ac2fe9ff5ee18c7628baf265e8e6c81d3`, matching the supplied identity.

## Verdict and exact counts

- Critical: **0**
- Major: **1**
- Minor: **5**
- Total findings: **6**

The corpus is broadly coherent, but it is not internally clean. One repeated lifecycle error can make an `adopted — activation pending` contract behave as though it were `active`. The five minor findings are bounded wording/timing defects whose owning rules otherwise make the intended outcome recoverable.

## Major finding

### MAJ-01 — Operative local clauses collapse adoption into activation

The governing lifecycle is unambiguous at the general layer: `adopted — activation pending` is not `active` (`START.md:19,59`); artifact constitutions govern only after the adoption decision **and** any required activation transaction (`STRUCTURES.md:24`); and only verified cutover starts standing duties (`STRUCTURES.md:39`). Several operative clauses contradict that boundary:

- `STRUCTURES.md:196` sends resume-pointer writes to the governed provenance system “after” the section is adopted. That conflicts with `STRUCTURES.md:39,189`, `METABOLISM.md:180`, and `ADOPTION.md:100,123`, which keep the seed or prior approved owner as write home through verified provenance cutover.
- `STRUCTURES.md:247` says every Propagation Loop step fires after the contract is adopted. That can impose steps 3–6, including the blocking completion gate at `STRUCTURES.md:257`, while the applicability relation still says activation pending. `ADOPTION.md:71` repeats the same premature trigger.
- `ADOPTION.md:119` says the full Owner Documents constitution applies after adoption, while `ADOPTION.md:139` correctly says only verified activation makes the topology live.
- `ADOPTION.md:64` similarly says Document Content Standards clauses fire once “adopted,” although the owning definition at `STRUCTURES.md:82` says they fire after the contract is active.

Impact: during a non-atomic installation, a pending record system can receive authoritative writes before its route flip, a pending propagation contract can block completion before its scope and obligations are installed, and inherited members can appear to borrow a constitution before retrofit/cutover verification. These are action-changing conflicts, not merely vocabulary drift.

Recommended repair: change each local standing-duty or write-home transition to `active` / “after verified activation.” Preserve the deliberately earlier transition duties—adoption inventory, retrofit bounds, baseline/audit setup—and the explicitly named earlier overrides; those are not standing-contract activation.

## Minor findings

### MIN-01 — Artifact baseline timing is stated at activation instead of adoption

`STRUCTURES.md:43,45` requires an artifact-class structure's creation/baseline date and first audit trigger at **adoption**; cross-cutting contracts take their baseline at **activation**. `ADOPTION.md:57` instead says an artifact-class structure receives its creation/baseline anchor “once active.” A long activation-pending transaction can therefore lack the clock that is meant to bound it.

Recommended repair: make the path restate the asymmetric owner rule exactly: structure baseline and first audit trigger at adoption; cross-cutting baseline and trigger at activation. An active record may continue to carry those fields, but activation is not their first due time for a structure.

### MIN-02 — The canonical applicability-state literals drift in routed text

`START.md:19` defines the canonical states as exact lower-case literals, including `eligible — decision pending`, `declined — local response`, and `adopted — activation pending`. `START.md:59` puts the capitalized variant `Adopted — activation pending` in code formatting. `ADOPTION.md:129` instructs an applicability update using different phrases—“eligible with decision pending,” “declined with gate evidence and smallest local response,” and “adopted with activation pending.” The added evidence fields are valid record content, but they are not state names.

Recommended repair: reproduce the seven canonical literals verbatim everywhere an operator is told what value to record, then describe gate evidence/local response as separate required fields.

### MIN-03 — START overstates what the catalog applicability relation controls

`START.md:59` says “Every conditional branch below” uses the catalog applicability relation. The same table contains Conduct Envelope branches at `START.md:71-72`, whose force comes from authorized corpus selection and their own conditions (`START.md:27,31`; `ADOPTION.md:36`), not from a catalog row. The corpus also has explicitly earlier structure clauses whose own existence conditions govern before their parent contract is active (`STRUCTURES.md:29`).

Recommended repair: say “Every catalog-conditioned branch below” (or equivalent), and expressly preserve transaction-time envelope conditions and named earlier overrides. A stale catalog relation should block only catalog-dependent action, not suppress independently in-force conduct.

### MIN-04 — The governance-artifact certification guard leaves its bootstrap exception implicit

`START.md:27` and `ADOPTION.md:30,34,36` deliberately give a selected, uncertified corpus candidate narrowly transaction-scoped force so that the first certification can be reached without pretending the baseline is installed. `STRUCTURES.md:216`, an earlier-override clause, broadly requires every governance or policy artifact to be captured, reviewed, and certified before it is cited or relied on. Applied literally to the five-file candidate, that forbids the very pre-certification reliance the bootstrap contract authorizes.

The more-specific transaction rule and the distinction between temporary transaction force and standing normative force make the intended result recoverable, so this is minor rather than a second major. The guard should nevertheless state the exception rather than require readers to derive it across owners.

Recommended repair: exempt only the exact transaction-scoped bootstrap duties whose force derives from the authorized selection event, while reiterating that the candidate remains pending and non-authoritative for every other reliance until certification.

### MIN-05 — The bootstrap artifacts excluded from host catalog signals are not enumerated consistently

`STRUCTURES.md:19,247` expressly exempts the five imported files and the seed channel from firing host-project signals. Installation also necessarily creates or maintains the current applicability relation and fact-free discovery/project-entry routes (`START.md:19`; `ADOPTION.md:25,27`). Those artifacts satisfy the broad definition of maintained host artifact, yet `ADOPTION.md:38` says the first **ordinary** maintained host document is what makes Document Content Standards and the Propagation Loop eligible. “Ordinary” is not part of the owning signals, and `START.md:19` only expressly exempts the applicability relation from Maps And Inventories.

Recommended repair: define the bootstrap exclusion once to cover the required corpus-control relation and fact-free discovery adapters (and only their required control content), then reuse that definition in the Propagation and Document Content Standards signals. Operational project content added to those surfaces should still fire the normal signal.

## Cross-checks that passed

- **Routes:** every explicit `FILE.md § Section` route resolves to a current top-level section in the named portable file. No dangling section route was found.
- **Catalog coverage:** the ADOPTION watch-for table has one row for each of the seven artifact-class structures and both indexed cross-cutting contracts; it neither omits nor invents a catalog owner.
- **Applicability transitions:** aside from the literal drift and premature-activation sites above, eligibility, decision, activation-pending, active, retiring, and retired/superseded transitions compose coherently. Retirement changes the current relation at authorization and D2 completion, with owner/fallback/reference absorption retained in between.
- **Hazard versus preservation:** the kernel's preserve-overlapping-work rule (`PRINCIPLES.md:67`) and Existing Project hazard priority (`ADOPTION.md:93,133`) agree: prefer non-overlapping containment, require named emergency authority before touching contested bytes, preserve an allowed recoverable state, and otherwise hard-block only affected execution or reliance.
- **Propagation blocking:** once active, steps 3, 5, and 6 agree that owner/canonical lag is always blocking and only lower-authority lag can be bounded and explicitly nonblocking. Existing Project closure uses the same owner/bound/guaranteed-trigger/nonblocking shape.
- **Taxonomy composition:** constitutional, artifact-conditional, event-triggered, phase/epoch, and risk/scale dimensions compose without a second implicit activation class. Explicit earlier overrides and narrower predicates are distinguishable from parent-contract activation.
- **Truth and force classes:** Entry Point B's `current`, `stale`, `vestigial`, `falsified`, and `unverified` truth classes are mutually routable once atomic splitting is honored; pure imperatives and mixed units have explicit handling. Hazard and reference status remain orthogonal, and normative force never derives from descriptive truth.
- **Guard coverage:** Executable Guards distinguishes a scoped verification duty from guard eligibility, requires combined assurance over every material claim class, names non-automated complements for omitted classes, and invalidates only the affected coverage claim when overdue. No false claim that manual assurance is an executable guard was found.
- **Demotion and retirement:** D1 demotion remains a reference-absorption state, while D2 is the authority-removal transaction; direct D2 is permitted only when no live reference absorber is required. Existing Project staging and corpus self-demotion use the same ordering.
- **Affected blocking:** descriptive unknowns, normative disputes, unknown references, applicability uncertainty, and deferred propagation consistently block only the action or certification that depends on them, except that final adoption correctly treats any blocker affecting the certified scope as scope-blocking unless governing authority removes all inbound effects through a formal scope reduction.

## End-state integrity

Post-write verification confirmed that all five portable hashes and the sorted combined hash remain identical to the audit-start values. No portable file was edited, staged, or committed by this audit; the only written artifact is this report.
