# Phase 4 R13 adjudication

- **Date:** 2026-07-13
- **Reviewed portable fingerprint:** `3832e45017d4224c7a9366b44069fc6ac2fe9ff5ee18c7628baf265e8e6c81d3`
- **Disposition fingerprint:** `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836`
- **R13 gate result:** fail; one blocker, five majors, and ten minors require one bootstrap/applicability/activation repair pass

## Completed track results

| Track | Blocker / critical | Major | Minor | Result |
|---|---:|---:|---:|---|
| Blind greenfield | 1 | 4 | 4 | fail |
| Blind legacy / retrofit | 0 | 0 | 1 | pass with one minor |
| Blind internal consistency | 0 | 1 | 5 | fail |

The residue, rationale, and trace tracks did not run after the greenfield blocker and shared activation major invalidated R13 as a possible final same-state generation. The three completed reports remain diagnostic history.

## Complete finding adjudication

Every finding below is accepted. None is rejected, waived, or left unresolved. Overlapping findings share one correction rather than receiving parallel rules.

| Finding | Decision and rationale | Owning correction | Trace effect |
|---|---|---|---|
| `B-1` — empty greenfield cannot satisfy both discovery contracts | **Accepted.** A project entry cannot precede its first host owner. | `START.md § Charter`, `§ What Applies To You Today`, and `§ Corpus Self-Maintenance`; `ADOPTION.md § Entry Point A: Greenfield`: use landing → fact-free bootstrap adapter → START/current applicability/seed until the first verified owner atomically becomes the project entry. | Entry/bootstrap architecture only; no disposition move. |
| `M-1` — applicability cannot represent independently live clauses | **Accepted.** A parent catalog state cannot decide an earlier or narrower clause. | `START.md § Charter`; `STRUCTURES.md § How Structures Earn Their Existence`; both ADOPTION paths: publish every expressly earlier/narrower clause separately with condition status, scope, owner/home, trigger, and effective event. | Preserves the approved activation taxonomy; no disposition move. |
| `M-2` — steady-state readers cannot reach the watch posture | **Accepted.** Signal monitoring continues after entry without rerunning adoption. | `START.md § What Applies To You Today`: route completed scopes to the Watch-for synopsis in `ADOPTION.md § Entry Point A: Greenfield` and the owning STRUCTURES section. | No disposition change. |
| `M-3` — later corpus amendments lack exact-state cutover | **Accepted.** Candidate bytes cannot silently replace the certified five-file state. | `START.md § Corpus Self-Maintenance`: preserve the prior exact certified set and route, label the complete candidate pending, certify the successor atomically, and retain the prior set on failed cutover. | Checkpoint architecture and certification invariant; no disposition change. |
| `M-4` — host certification is asked to create external authority | **Accepted.** External authority and host-authored policy require different proof paths. | `STRUCTURES.md § Mirrors And Derived Copies`: host candidates cross the host certification boundary; external instruments require authenticity, edition, applicability, scope, and precedence verification, and a local-copy defect does not erase an independently established obligation. | Phase 4 truth/authority split; no disposition move. |
| `m-1` — indefinite watching lacks state and revisit | **Accepted.** A fired but undecided signal needs a terminating pending state. | `STRUCTURES.md § How Structures Earn Their Existence`; `ADOPTION.md § Entry Point A: Greenfield`: exact `eligible — decision pending` state with evidence awaited, accountable role, bound, and guaranteed trigger. | No disposition change. |
| `m-2` — bootstrap signal exemptions are incomplete | **Accepted.** Required control artifacts must not self-activate unrelated host structures. | `STRUCTURES.md § How Structures Earn Their Existence`; `ADOPTION.md § Entry Point A: Greenfield`: define the bounded bootstrap control set and remove the exemption when operational project-topic content is added. | No disposition change. |
| `m-3` — provisional discovery owner lacks certification handoff | **Accepted.** A pointer cannot remain owned by a finished adoption operator. | `ADOPTION.md § Entry Point A: Greenfield`: certification transfers the pointer to the steward/fallback or an explicit delegate; the first verified project entry remains the removal trigger. | No disposition change. |
| `m-4` — mutable applicability truth is conflated with certified history | **Accepted.** A living current view and an immutable certified event need a declared boundary. | `START.md § Charter` and `§ Corpus Self-Maintenance`; `ADOPTION.md § Entry Point A: Greenfield`: certify an exact view revision, keep later updates in an authorized mutable boundary, and link each state to its effective event. | No disposition change. |
| `R13-L-01` — resume pointers switch at adoption | **Accepted.** The seed/current owner remains the write home through activation pending. | `STRUCTURES.md § Provenance And Decision Records`: switch resume pointers only after verified activation cutover. | No disposition change. |
| `MAJ-01` — local clauses collapse adoption into activation | **Accepted.** Standing duties and successor write homes must not operate during `adopted — activation pending`. | `STRUCTURES.md § Provenance And Decision Records`, `§ Mirrors And Derived Copies`, and `§ The Propagation Loop`; `ADOPTION.md § Entry Point A: Greenfield` and `§ Entry Point B: Existing Project`: use verified activation for standing constitutions, Propagation steps 3–6, Owner Documents, content clauses, and foreign-namespace duties; preserve deliberately earlier transition clauses. | No disposition change; strength is preserved by precise lifecycle timing. |
| `MIN-01` — structure baseline is delayed to activation | **Accepted.** Artifact-class clocks start with the adoption inventory, while cross-cutting clocks start at activation. | `ADOPTION.md § Entry Point A: Greenfield` and `§ Entry Point B: Existing Project`: restate the asymmetric timing exactly. | No disposition change. |
| `MIN-02` — applicability literals drift | **Accepted.** Operator-facing state values must match the canonical vocabulary exactly. | `START.md § What Applies To You Today`; `ADOPTION.md § Entry Point B: Existing Project`: use the seven exact lowercase literals and separate evidence fields. | No disposition change. |
| `MIN-03` — START overstates catalog-relation control | **Accepted.** Transaction conduct and earlier/narrower clauses do not borrow their force from the catalog row. | `START.md § What Applies To You Today`: limit the assertion to catalog-conditioned branches and preserve independent conditions. | No disposition change. |
| `MIN-04` — governance guard hides bootstrap exception | **Accepted.** The exact selected candidate must be usable for enumerated transaction duties without becoming generally authoritative. | `STRUCTURES.md § Mirrors And Derived Copies`: add the narrow selection-derived bootstrap exception and deny every other pre-certification reliance. | No disposition change. |
| `MIN-05` — bootstrap exemption is inconsistent across signals | **Accepted.** Document Content Standards and Propagation must test the same bounded set. | `STRUCTURES.md § Document Content Standards` and `§ The Propagation Loop`; `ADOPTION.md § Entry Point A: Greenfield`: reuse the bootstrap-control definition in both signals and their synopses. | No disposition change. |

The complete R13 finding set is **1 blocker / 5 majors / 10 minors**. All are assigned to the R14 repair; none is waived.

## Rerun decision

The repair changes shared bootstrap, applicability, authority, activation, and certification rules across three portable files. R13 is invalid as final evidence. R14 must run all seven tracks fresh against one new portable fingerprint; both traces must use the unchanged disposition fingerprint.
