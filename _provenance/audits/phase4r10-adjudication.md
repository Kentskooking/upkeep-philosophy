# Phase 4 R10 adjudication

- **Date:** 2026-07-13
- **Reviewed portable fingerprint:** `c1453e9ae20c5aa45a2851b2713bdbe4d3a5d347ae077d2592187ae0a234edfc`
- **Disposition fingerprint:** `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836`
- **R10 gate result:** fail; one consistency major and three greenfield minors require portable repair

## Completed track results

| Track | Blocker | Major | Minor | Result |
|---|---:|---:|---:|---|
| Blind greenfield | 0 | 0 | 3 | pass with three minors |
| Blind legacy / retrofit | 0 | 0 | 0 | pass |
| Blind internal consistency | 0 | 1 | 0 | fail |

The residue, rationale, and two trace tracks did not run after the consistency major invalidated R10 as a possible final same-state generation. The completed reports remain diagnostic history.

## Complete finding adjudication

| Finding | Decision | Rationale | Required correction | Trace effect |
|---|---|---|---|---|
| `R10-CONS-M01` — eligibility signals activate standing contracts or retire their fallback channels without the recorded adoption gate | **Accepted** | These are executable routes. A signal may open the decision but cannot activate Propagation, Freshness, or full Provenance, migrate retained records, or retire the seed. | Apply one boundary everywhere: use an adopted contract only after its gate; until verified Provenance cutover, retain the seed or another approved current owner. Branch START repair and later-drift routes on Propagation adoption. | Wording and route corrections only; no disposition status, target, strength, or count change. |
| `R10-MIN-01` — greenfield pre-signal shorthand omits the explicit governing-override branch | **Accepted** | A same-outcome governing mandate may require adoption before the local signal. The point-of-use negative instruction must not contradict that authority path. | Add the governing-override exception to both generic pre-signal clauses. | No disposition change. |
| `R10-MIN-02` — opening upkeep-cost summary omits implementation | **Accepted** | The controlling gate includes implementation, reading, operation, and maintenance. The summary must state the same complete comparison. | Add implementation to the summary. | No disposition change. |
| `R10-MIN-03` — activation taxonomy says the kernel binds in any project | **Accepted** | The corpus has authority only in an authorized adopting or adopted scope. | Scope the taxonomy shorthand to an authorized adopting or adopted scope. | No disposition change. |

No R10 finding was rejected or waived. The unique R10 finding set was **0 blockers / 1 major / 3 minors**.

## Root-cause scope

A focused same-boundary sweep found that the major's three examples were not exhaustive. The accepted correction therefore also covers:

- the second START repair row;
- the eligible-but-unadopted interval in temporal segregation and dated-record triage;
- the pre-adoption record fallback in the conduct envelope and gap records;
- seed graduation, successor verification, and retirement ordering;
- the append-only-log retirement lesson;
- later realignment after entry; and
- the distinction between selecting a minimum local owner and adopting the full multi-owner topology.

These are applications of `R10-CONS-M01`, not silently invented new findings. They restore the same approved two-stage invariant at every affected route.

## Rerun decision

The clustered repair touches all five portable files and shared adoption semantics. R10 is invalid as final evidence. R11 must run all seven tracks fresh against one new portable fingerprint; both trace tracks must use the unchanged disposition fingerprint above.
