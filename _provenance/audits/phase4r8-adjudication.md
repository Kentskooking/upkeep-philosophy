# Phase 4 R8 adjudication

- **Date:** 2026-07-13
- **Reviewed portable fingerprint:** `ac17b446fc86676129853e9cb2978296fa3a1457f6f50c56f33c8177e9ffa007`
- **Disposition fingerprint:** `21870db87d63f75e89c4c9d18d0215499bd69a873134cd5f8a3513116b979dec`
- **R8 gate result:** not final; two accepted usability minors require a portable wording repair

## Completed track results

| Track | Blocker | Major | Minor | Result |
|---|---:|---:|---:|---|
| Blind greenfield | 0 | 0 | 0 | pass |
| Blind legacy / retrofit | 0 | 0 | 2 | pass with two minors |
| Blind internal consistency | 0 | 0 | 0 | pass; all four R7 defects absent |

The residue and rationale tracks were stopped before they wrote reports once the accepted legacy findings made their fingerprint non-final. The trace tracks had not started. R8 artifacts remain diagnostic history, not a claimed seven-track clean generation.

## Complete finding adjudication

| Finding | Decision | Rationale | Required correction | Trace effect |
|---|---|---|---|---|
| `R8-LEG-M1` — `stale` used both as a strict class and a colloquial condition | **Accepted** | `ADOPTION.md` gives `stale` an exact era-bounded truth-class meaning. Reusing it for an outdated present-tense operational document creates avoidable classification hesitation even though the later branches happen to produce safe outcomes. | In START, call the current-state condition drifted or outdated. In ADOPTION triage, describe demotion by operational role/supersession and still-live routing rather than by the strict `stale` label; retain the explicit healthy-record branch. | Wording only; no disposition target, status, or count changes. |
| `R8-LEG-M2` — pending adoption date implicit in Entry Point B | **Accepted** | Entry Point B establishes the seed record before assessment but defers certification. The broader corpus forbids treating copy or assessment time as adoption, yet a cold operator should not have to infer how to populate that field. | State that the pending record captures assessment-start time separately and leaves adoption/certification date explicitly unset until the authorized certification event. | Wording only; no disposition target, status, or count changes. |

No R8 finding was rejected or waived. The unique R8 finding set was **0 blockers / 0 majors / 2 minors**.

## Rerun decision

Both accepted repairs change portable text. The next frozen candidate is therefore R9, and all seven tracks must run fresh. R8's clean consistency result remains useful confirmation that the R7 major and three minors were fixed, but it is not reused as final same-state evidence.
