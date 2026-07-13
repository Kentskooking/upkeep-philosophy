# Phase 4 R13 Blind Greenfield / Steady-State Usability Audit

Date: 2026-07-13
Primary target: repositories maintained or operated by agents
Audit mode: fresh, blind, current-state review of only the five files under `portable/`; no history, provenance, prior report, or non-portable project guidance was consulted.

## Corpus identity

The supplied file identities matched before review:

| File | SHA-256 |
|---|---|
| `portable/START.md` | `f204820c0649bcea17ec00622868d67aa157f57514e5a9bdb738485b4619a488` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/STRUCTURES.md` | `051abc1c8dadc043e99628341f96f66b6c8e0a9ba4a3a18c973c7fa31655b2e9` |
| `portable/METABOLISM.md` | `1b7470164c4be8a882b8a9afd37c3819c15e66a3e21d2cc90343392b730d982b` |
| `portable/ADOPTION.md` | `71d941fd0bf6506bd26799504f8e7245b2019153058cc319336960ba31654a52` |

The bytewise UTF-8 aggregate over path-sorted `<path>\t<sha>\n` rows matched `3832e45017d4224c7a9366b44069fc6ac2fe9ff5ee18c7628baf265e8e6c81d3`. The same identities were rechecked after the audit report was written.

## Verdict and counts

The corpus has a strong core state model, but the truly empty greenfield state is not presently executable without choosing between contradictory routing requirements.

- **Blockers: 1**
- **Majors: 4**
- **Minors: 4**

Severity meaning for this audit:

- **Blocker:** an explicitly supported primary scenario has no unambiguous conforming terminal path.
- **Major:** a normal agent can select the wrong authority, state, or transition despite following the routed text.
- **Minor:** the intended outcome is recoverable from context, but a required state or handoff is not represented exactly enough for deterministic operation.

## What worked under stress

- Authorized selection and certification are cleanly separated. `START.md:17,27`, `PRINCIPLES.md:79-84`, `METABOLISM.md:176-180`, and `ADOPTION.md:23-30` consistently make the pre-certification transaction real without pretending that capture, saving, or a commit certifies the baseline.
- Initial certification binds an exact set rather than a vague working tree. The five portable files, exact seed/adoption-record revision, applicability relation, and discovery routes are all named in `ADOPTION.md:28,75,150`; delegated approval is also bound to the exact reviewed state and invalidated by drift (`PRINCIPLES.md:112-114`).
- Catalog adoption and activation are correctly distinct. `STRUCTURES.md:35-47` preserves the prior safe home and fallback through `adopted — activation pending`, requires verified cutover before `active`, and gives failure and retirement explicit dispositions.
- Descriptive truth, canonical routing, normative force, and certification are kept on separate axes almost everywhere. Entry Point B's truth/force classification and zero-blocker close are especially strong (`ADOPTION.md:89-150`).
- The current applicability relation can be hosted without a sixth portable file or a general map. Its fixed catalog scope and anti-map language are explicit (`START.md:19,100`; `STRUCTURES.md:37`).
- Structure signals establish eligibility rather than automatic adoption; the gate requires a governing mandate or a full value/risk/upkeep comparison. This is repeated consistently in `STRUCTURES.md:35-41` and `ADOPTION.md:44-71,129`.
- Section-level routes referenced during the audit resolve to current headings. Existing-project tranche stops, final scope closure, failed activation, and structured retirement all have explicit safe stopping states.

## Blocker

### B-1 — A greenfield scope with no host document cannot satisfy both discovery contracts

`ADOPTION.md` deliberately supports certification before any ordinary host document exists. Installation creates a direct fact-free route from the landing surface to START, the applicability relation, and the seed (`ADOPTION.md:25-28`); only the first ordinary maintained host document later becomes the project entry and replaces that provisional graph (`ADOPTION.md:38`). The greenfield completion gate therefore requires a surviving project entry only “when one exists” (`ADOPTION.md:75`).

The routing owner says something stricter. `START.md:19` requires the applicability relation to be routed from the project entry; `START.md:59` tells every steady-state reader to follow the surviving project entry first; and the corpus-owned discovery invariant requires a cold-start path through “the surviving project entry and then START.md” before adoption may close (`START.md:102`). START explicitly owns routing integrity and corpus self-maintenance (`START.md:9,35`), so an agent cannot safely dismiss those clauses as an adoption-path detail.

In a genuinely empty repository, no project entry exists. The agent must therefore do one of three non-conforming things: keep adoption pending forever, fabricate an entry before an owner exists (forbidden by `ADOPTION.md:46` and `STRUCTURES.md:103`), or ignore START's owner-level discovery gate. This is a terminal contradiction in the stated greenfield scenario.

**Required repair:** make the no-host-owner state explicit in START. Define the temporary route as `landing/fact-free adapter → START + applicability relation + seed`, state that it satisfies discovery until a first verified host owner exists, make `project entry` conditional in `START.md:19,59,100,102`, and prescribe the atomic later replacement already described in `ADOPTION.md:38`. This needs no sixth file and no general map.

## Majors

### M-1 — The canonical applicability relation cannot represent all independently live catalog clauses

START calls the relation the canonical current applicability source and gives one section-level status per structure or indexed contract (`START.md:19,59`). Yet `STRUCTURES.md:29` expressly makes several clauses live independently of their section's adoption state: the first-document charter, temporal segregation, task-routed reading order, parked-work resume pointers, derivative authority, governance-artifact handling, and Propagation Loop steps 1-2. Concrete earlier overrides appear at `STRUCTURES.md:53,110,189,196,215-216,253-254`.

Consequently, a row can truthfully say `not eligible` or `adopted — activation pending` while duties inside that row's owning section are already in force. None of the relation's required fields records those independently active clauses. A steady-state agent told to resolve applicability from the relation can suppress a live duty, or must reopen broad source text to reconstruct applicability, defeating the relation's purpose.

**Repair:** require each row to name independently in-force earlier/narrower clauses with scope, owner/home, trigger, and effective event; alternatively give those clauses indexed rows of their own. Make clear that the section status governs only the attached structure/contract, never its earlier overrides.

### M-2 — The post-adoption watch posture is placed behind a route that steady-state readers are told not to enter

`ADOPTION.md:57-71,75,144` says the watch-for table is the standing posture after both entry paths close. But `START.md:66` says not to re-enter ADOPTION after the scope is complete, and START contains no steady-state row for “a catalog signal may have fired,” “review not-eligible rows,” or “run the watch posture.” The applicability rows are not required to carry signal synopses.

This matters for task-local agents: a row can remain `not eligible` because the agent never loads the section containing the event it was supposed to notice. The corpus mandates current signal state (`START.md:100`) but hides its only compact observation index in the one-time procedure.

**Repair:** add a steady-state START route to `ADOPTION.md § Watch-for table` and say that consulting this index is not re-running adoption, or move the compact signal-routing table into START while keeping the owning definitions in STRUCTURES. No new file or general map is needed.

### M-3 — Later amendments to the five-file baseline lack an authoritative certification cutover

The initial installation has an exact review and certification boundary, and catalog structures have an excellent old-home/candidate/cutover/fallback model. The corpus's own later maintenance does not. `START.md:88` tells the steward to update the adopted corpus in the same bounded change and says pending candidates are non-authoritative; kernel principle 10 says an exact state must be reviewed before certification (`PRINCIPLES.md:79-84`). No self-maintenance clause says where the still-authoritative old exact set remains reachable while the routed five files contain candidate edits, what exact set is re-reviewed, what current pointer or certification identity flips, or what happens on failed certification.

In a shared agent-operated repository, editing the live routed files in place can expose an uncertified candidate to another reader while the adoption record still certifies the prior hashes. “Labeled pending” distinguishes status only if every reader reaches the label; it does not itself preserve an authoritative route or perform cutover.

**Repair:** reuse `STRUCTURES.md:39` for corpus amendments: old certified set remains authoritative and reachable; candidate is explicitly non-authoritative; review binds the exact five-file candidate plus affected routes/relation; the authorized certification event atomically advances the current certified identity/route; a failed or rejected cutover leaves the old route live and dispositions the candidate.

### M-4 — The governance-artifact rule asks host certification to create standing that may already come from higher authority

`STRUCTURES.md:216` requires every consultable governance or policy artifact to be captured, reviewed, and **certified** through the host boundary before it may be cited or relied on. Under the corpus definition, certification is the host-authorized event that gives an exact state normative standing (`START.md:17`). But `START.md:25` and `ADOPTION.md:81,85,103-110,117` correctly say applicable laws, contracts, charters, and other governing instruments retain force from the governing authority; applicable duties do not wait for project construction, and host practice cannot waive them.

A host cannot confer or withhold the normative standing of an already applicable external law or contract. It can authenticate an edition, capture a controlled reference copy, decide applicability, and certify a host-authored policy. The current wording can make an agent block compliance with a higher source merely because its repository copy has not received a host approval event.

**Repair:** split the rule. Host-authored governance candidates require host certification before gaining host standing. Externally authoritative instruments require authenticity, edition, applicability, scope, and precedence verification; inability to certify a local copy blocks reliance on that copy as exact evidence, not the obligation imposed by the authoritative source.

## Minors

### m-1 — `continue watching` has no exact current-applicability state or guaranteed revisit

`STRUCTURES.md:35` permits three gate decisions: adopt, continue watching, or use a local response. The canonical status vocabulary has no `eligible — watching` state (`START.md:19`; `STRUCTURES.md:37`; `ADOPTION.md:129`). `eligible — decision pending` is not exact once the accountable role has deliberately decided to watch, and no clause requires the watch decision to carry a bound or observable revisit trigger.

**Repair:** either define “continue watching” as `eligible — decision pending` and require owner, evidence awaited, bound, and guaranteed trigger, or add a distinct status with those fields.

### m-2 — Bootstrap-control artifacts are not all explicitly exempted from host catalog signals

The text says installation activates only corpus self-maintenance and the seed contract (`ADOPTION.md:38`). The explicit signal exemption, however, names only the five imported files and seed channel (`STRUCTURES.md:19,247`; `ADOPTION.md:26`). The required current applicability relation and fact-free discovery adapter are owned, maintained operational artifacts with update/removal triggers. Read literally, placing either outside the seed can make Document Content Standards or the Propagation Loop eligible during the installation that says host structures remain dormant.

**Repair:** explicitly classify the adoption record, current applicability relation, and fact-free bootstrap discovery adapter as corpus-control infrastructure for signal purposes until the first ordinary host artifact, or require temporary co-location in the exempt seed channel.

### m-3 — The provisional discovery pointer's owner does not get an explicit certification-time handoff

`ADOPTION.md:27` assigns the provisional pointer to the adoption operator until replacement by the first verified project entry. `START.md:86` says the corpus steward owns self-maintenance triggers after certification. If certification occurs before a host document exists, both statements apply for an arbitrarily long period, but no atomic step updates the pointer's recorded owner, state-transfer evidence, or fallback.

**Repair:** make certification transfer the pointer and its removal trigger from adoption operator to corpus steward/fallback, unless the certified adoption record expressly delegates otherwise.

### m-4 — Allowing the live relation inside the adoption record leaves mutable truth versus certified history underspecified

`START.md:19` allows the current applicability relation to live in the “current adoption record” while also saying dated records never hold this truth. `ADOPTION.md:28` and `METABOLISM.md:179` bind an exact seed/adoption-record revision to certification and forbid an unreviewed in-place status edit from masquerading as that certified state. The text does not define whether “current adoption record” is a separate living control surface, a live section beside immutable adoption evidence, or the same dated record.

**Repair:** require a logically explicit boundary: immutable certified adoption event/revision on one side, living current-applicability view on the other, with the live view pointing to the effective certified state or governing event. Co-location may remain allowed only if those authority and mutation semantics are explicit.

## Scenario result

| Scenario | Result |
|---|---|
| Authorized selection before certification | Pass: immediate transaction-scoped duties are distinct from normative baseline certification. |
| Exact initial certification | Pass: the reviewed artifact/revision/route set is explicit, and delegated approval is state-bound. |
| Truly empty greenfield adoption | **Blocked:** project-entry discovery requirements disagree. |
| First-host-document cutover | Pass after resolving B-1; the atomic provisional-route replacement is otherwise concrete. |
| Catalog signal → gate → activation | Pass with m-1/M-1 caveats; prior home and failure fallback are strong. |
| Steady-state task routing | Major caveat: watch-for signals are not reachable under the stated reading rule. |
| Truth versus authority | Pass except for governance-artifact certification conflation. |
| Existing-project termination | Pass: global census, scoped blockers, and zero-blocker certification are explicit. |
| Corpus amendment in steady state | Major caveat: no explicit old-certified-state/candidate/cutover transaction. |
| Retirement | Pass: demotion, absorbers, forward resolution, retention authority, and D2 closure are explicit. |

## Bottom line

The corpus is close to usable as an agent-facing operating constitution: initial exact-state control, signal gates, fallback during structure activation, truth/authority separation, and existing-project termination are unusually disciplined. The release-blocking issue is narrower but fundamental: START must recognize the no-project-entry greenfield epoch that ADOPTION already permits. After that, the highest-value repairs are to make the applicability relation total over earlier overrides, expose the watch posture through steady-state routing, give corpus amendments the same certified cutover discipline as host structures, and stop host certification from being confused with the independent force of external governing instruments.
