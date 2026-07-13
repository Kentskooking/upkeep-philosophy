# Phase 4 R14 adjudication

- **Date:** 2026-07-13
- **Reviewed portable fingerprint:** `f1e35b71dbfe6084addbebda401bafe4b1889108b0c1b82add9b839d2f00fc5c`
- **Disposition fingerprint:** `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836`
- **R14 gate result:** fail; the blind legacy track found one major in certification-critical entry reconciliation

## Completed track results

| Track | Blocker / critical | Major | Minor | Result |
|---|---:|---:|---:|---|
| Blind greenfield / steady state | 0 | 0 | 0 | pass |
| Blind legacy / retrofit | 0 | 1 | 0 | fail |
| Blind residue / portability | 0 | 0 | 0 | pass |

The consistency, rationale, and two trace tracks did not run after the legacy major invalidated R14 as a possible final same-state generation. The three completed reports remain diagnostic history.

## Finding adjudication

| Finding | Decision and rationale | Owning correction | Trace effect |
|---|---|---|---|
| `L1` — Stage 6 omits the non-adopted, multiple-owner entry branch | **Accepted.** Several necessary verified owners can coexist while the routing-layer signal is absent or the full standing structure is declined. The general smallest-local-response rule makes a safe route inferable, but certification-critical entry shape must not depend on operator invention. | `STRUCTURES.md § Entry And Routing Layer`: define a minimal, fact-free local-response entry with negative scope, owner, exact targets, update/review and reconsideration/removal triggers, cold-start evidence, explicit non-activation, and a hard block when no safe route exists. `ADOPTION.md § Entry Point B: Existing Project`: add explicit active-layer, one-owner, non-active local-response, pending, and impossible-route branches to stage 6. | No inventory disposition or normative-strength change; this makes the existing two-stage/local-response and discovery invariants executable. |

R14 contains **0 blockers / 1 major / 0 minors**. The major is accepted and fixed in R15; no finding is rejected or waived.

## Rerun decision

The correction changes two portable files and the shared entry/routing contract. R14 is invalid as final evidence. R15 must run all seven tracks fresh against one new portable fingerprint; both traces must use the unchanged disposition fingerprint.
