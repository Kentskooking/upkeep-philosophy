# Phase 4 R9 bounded repair and freeze record

- **Date:** 2026-07-13
- **Basis:** two accepted usability minors in `phase4r8-adjudication.md`
- **Repair shape:** terminology and pending-date clarification only; no category, architecture, or trace-strength change

## Repair ledger

| Finding | File / section | Invariant restored | Correction |
|---|---|---|---|
| `R8-LEG-M1` | `portable/START.md § What Applies To You Today` | A suspected freshness problem is not accidentally pre-classified as the exact Entry Point B `stale` class. | Changed the current-state route to “drifted or outdated.” |
| `R8-LEG-M1` | `portable/ADOPTION.md § Entry Point B: Existing Project`, classification and triage | `stale` versus `falsified` is decidable, and healthy dated records do not fall into an operational demotion branch. | Declared the Entry Point B truth labels exact; stated that a wrong present-tense claim without an era boundary is `falsified`; limited demotion to era-bounded stale units still presented through a current route or referenced superseded non-owners; explicitly retained healthy dated records through their dedicated branch. |
| `R8-LEG-M2` | `portable/ADOPTION.md § Entry Point B: Existing Project`, installation start | Pending assessment cannot manufacture an adoption date. | Required a separate assessment-start time, an explicitly unset/pending adoption event and date, and population only at final authorized certification; copy and assessment time are expressly not adoption time. |

No disposition target, status, note, count, or portable architecture element changed in this repair.

## Frozen R9 candidate

The combined fingerprint is SHA-256 over a UTF-8 manifest in lexicographic path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Input | SHA-256 |
|---|---|
| `portable/START.md` | `3f9584055526babcff2da5ae4f3f35d62ba1cb6442e656f2ae220195cf0e2076` |
| `portable/PRINCIPLES.md` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` |
| `portable/STRUCTURES.md` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` |
| `portable/METABOLISM.md` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` |
| `portable/ADOPTION.md` | `42edb86ac0a15f6850cf12676cf702f36423016fedf0b2889fd22465d7b74598` |
| **Combined portable manifest** | `02500ce9b4cf3dd47c6dc93affb8f7cde4883c8982fb7396e538fb2a0375c2d8` |
| `_provenance/inventory/DISPOSITION.md` | `21870db87d63f75e89c4c9d18d0215499bd69a873134cd5f8a3513116b979dec` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `887ae4c4dbe1376145efb8a971e669674ebc619aae704722a677ecbf32d8d379` |

Disposition counts remain **73 carried / 32 adapted / 19 merged-into-theme / 1 not-ported / 8 excluded / 7 merge stubs**.

## Pre-review checks

- `git diff --check`: pass, no output.
- Architecture and charters: 5 files, 29 fixed H2 sections, 30/30 charter fields.
- Portable section references: 185 checked, 0 malformed, 0 unresolved.
- Length ceilings: START 98/140; PRINCIPLES 169/250; STRUCTURES 262/500; METABOLISM 207/300; ADOPTION 161/250.
- Banned residue/date/hash/value sweep: 0 matches.
- Required terminology: complete; provenance-only `scope tier`: 0.
- Exact nontrivial cross-file duplicate lines: 0.
- Disposition: 140 unique rows, 125 active, 8 exact exclusions, 7 valid stubs, 124 resolved targets, 1 reasoned not-port.
- Separate Markdown trailing-whitespace scan: 0 matches at freeze.

All seven R9 tracks must use the fingerprints above. Any portable edit invalidates all seven; any disposition edit invalidates both trace tracks.
