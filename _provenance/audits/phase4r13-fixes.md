# Phase 4 R13 bounded repair and freeze record

- **Date:** 2026-07-13
- **Basis:** all accepted findings in `phase4r12-adjudication.md`
- **Repair shape:** one current-applicability/cutover cluster plus bounded consistency and sequencing fixes; no architecture expansion or disposition change

## Repair ledger

| Cluster | File / section | Invariant restored | Correction |
|---|---|---|---|
| Current applicability | `portable/START.md § Charter`, `§ What Applies To You Today`, `§ Corpus Self-Maintenance` | A cold steady-state agent can decide which conditional contract applies without historical archaeology. | Added one scoped, canonical current relation with exact statuses and fields, project-entry routing, unknown-state behavior, and atomic transition triggers; explicitly excluded a sixth file or general map implication. |
| Transaction authority | `portable/START.md § Authority`; `portable/ADOPTION.md § Entry Point A: Greenfield` | Bootstrap duties derive from valid authorized selection, while certification remains distinct. | Enumerated transaction-scoped route, seed, entry-validity, and actually-triggered envelope force; clarified unavailable final certification authorization. |
| Discovery/certification/fallback | `portable/ADOPTION.md § Entry Point A: Greenfield`; `portable/START.md § Corpus Self-Maintenance` | The exact reviewed state, current applicability, active record home, and stewardship remain reachable and authorized. | Added ordered discovery graph, exact seed/adoption revision binding, atomic status rule, fallback takeover/limits/state/handoff fields, and successor-aware cold checks. |
| Adoption/activation/cutover | `portable/STRUCTURES.md § How Structures Earn Their Existence`; `portable/METABOLISM.md § When Not To Add Process`; both ADOPTION paths | Adoption cannot borrow active status before installation and route verification. | Added `adopted — activation pending`; kept prior write home until verified cutover; made route flip the active event; preserved migration/disposition evidence after seed-route retirement. |
| Completion precedence | `portable/STRUCTURES.md § The Propagation Loop` | One deferred coupled member receives one blocking verdict. | Made step 3 use step 5's fields/status; owner/canonical lag always blocks, lower-authority lag follows the host-permitted branch. |
| Hazard/preservation intersection | `portable/PRINCIPLES.md § The Constitutional Kernel`; `portable/ADOPTION.md § Entry Point B: Existing Project` | Imminent harm is contained without silently acquiring authority over contested work. | Preferred non-overlapping containment; required named emergency authority to mutate overlap; otherwise preserve, hard-block affected execution/reliance, and escalate. |
| Activation taxonomy | `portable/STRUCTURES.md § How Structures Earn Their Existence` | The approved five-class taxonomy remains primary while triggers and predicates compose honestly. | Recast labels as primary activation classes and explained secondary event, phase, and risk dimensions. |
| Truth classification | `portable/ADOPTION.md § Entry Point B: Existing Project` | Descriptive truth does not imply canonical or normative status. | Defined `current` for any assessed unit's verified asserted-current claims and kept authority/derivation separate. |
| Signal-table honesty | `portable/ADOPTION.md § Entry Point A: Greenfield` | The index does not claim paraphrases are quotations. | Relabeled all nine cells as meaning-preserving synopses and removed quotation styling. |
| Guard totality | `portable/STRUCTURES.md § Executable Guards` | Every gate claim has assurance without pretending one automated guard covers everything. | Assigned totality to the combined assurance plan; required explicit complements and owners for each guard omission. |
| Retirement order | `portable/ADOPTION.md § Entry Point B: Existing Project` | Referenced units preserve forward resolution before D2. | Reordered stage 4 to neutralization/demotion and stage 5 to direct or post-reference-clearance retirement. |

`_provenance/inventory/DISPOSITION.md` did not change: no principle moved, changed strength, or received a new non-port decision.

## Frozen R13 candidate

The combined fingerprint is SHA-256 over a UTF-8 manifest in bytewise lexicographic path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Input | SHA-256 |
|---|---|
| `portable/START.md` | `f204820c0649bcea17ec00622868d67aa157f57514e5a9bdb738485b4619a488` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/STRUCTURES.md` | `051abc1c8dadc043e99628341f96f66b6c8e0a9ba4a3a18c973c7fa31655b2e9` |
| `portable/METABOLISM.md` | `1b7470164c4be8a882b8a9afd37c3819c15e66a3e21d2cc90343392b730d982b` |
| `portable/ADOPTION.md` | `71d941fd0bf6506bd26799504f8e7245b2019153058cc319336960ba31654a52` |
| **Combined portable manifest** | `3832e45017d4224c7a9366b44069fc6ac2fe9ff5ee18c7628baf265e8e6c81d3` |
| `_provenance/inventory/DISPOSITION.md` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `887ae4c4dbe1376145efb8a971e669674ebc619aae704722a677ecbf32d8d379` |

Disposition counts remain **73 carried / 32 adapted / 19 merged-into-theme / 1 not-ported / 8 excluded / 7 merge stubs**.

## Pre-review checks

- `git diff --check`: pass, no output.
- Architecture/charters: 5 files, 29 fixed H2s, 30/30 charter fields.
- Portable section references: 193 checked, 0 malformed, 0 unresolved.
- Length ceilings: START 104/140; PRINCIPLES 169/250; STRUCTURES 266/500; METABOLISM 208/300; ADOPTION 161/250.
- Banned residue/date/hash/value sweep: 0 matches.
- Required terminology complete; `scope tier`: 0.
- Exact nontrivial cross-file duplicate lines: 0.
- Disposition: 140 unique rows, 125 active, 8 exact exclusions, 7 valid stubs, 124 resolved targets, 1 reasoned not-port.
- Separate Markdown trailing-whitespace scan: 0 matches at freeze.

All seven R13 tracks must use the fingerprints above. Any portable edit invalidates all seven; any disposition edit invalidates both trace reports.
