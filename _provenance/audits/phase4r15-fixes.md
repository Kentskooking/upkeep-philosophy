# Phase 4 R15 bounded repair and freeze record

- **Date:** 2026-07-13
- **Basis:** accepted `L1` in `phase4r14-adjudication.md`
- **Repair shape:** one entry-reconciliation branch correction; no architecture expansion and no disposition change

## Repair ledger

| Cluster | File / section | Invariant restored | Correction |
|---|---|---|---|
| Non-active multiple-owner entry | `portable/STRUCTURES.md § Entry And Routing Layer` | Two-stage adoption can decline a standing routing layer without leaving verified owners undiscoverable. | Defined the smallest verified existing or fact-free local-response entry, with exact targets, negative scope, accountable owner, update/review and reconsideration/removal triggers, cold-start evidence, catalog-state linkage, and explicit non-activation; unsafe or unowned routes block certification. |
| Stage-6 totality | `portable/ADOPTION.md § Entry Point B: Existing Project` | Every verified owner topology reaches a declared entry result or an explicit block. | Added branches for an active routing layer, one sufficient owner, multiple owners under `not eligible` or `declined — local response`, a decision/activation-pending row, and the absence of any safe minimal route. Included the selected entry in the exact reviewed transition set. |

`_provenance/inventory/DISPOSITION.md` did not change: the repair adds no principle, moves no portable target, and changes no normative strength.

## Frozen R15 candidate

The combined fingerprint is SHA-256 over a UTF-8 manifest in bytewise lexicographic path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Input | SHA-256 |
|---|---|
| `portable/START.md` | `45012fceb5dc686b041f81a5ce56f778b121938c87b499a451e368a66f84b282` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/ADOPTION.md` | `b3b743ff155639b661a0e8853d83a2a79f15a194d354a0fa2f7b6c18d3b6b43a` |
| **Combined portable manifest** | `6c8c9b62b19127e4cdcdd2ae430132197b8d06dded7bd9fbab742a8e959125d2` |
| `_provenance/inventory/DISPOSITION.md` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` |

Disposition counts remain **73 carried / 32 adapted / 19 merged-into-theme / 1 not-ported / 8 excluded / 7 merge stubs**.

## Pre-review checks

- `git diff --check`: pass, no output.
- Architecture/charters: 5 files, 29 fixed H2s, 30/30 charter fields.
- Portable section references: 199 checked, 0 malformed, 0 unresolved.
- Length ceilings: START 106/140; PRINCIPLES 169/250; STRUCTURES 268/500; METABOLISM 208/300; ADOPTION 161/250.
- Banned residue/date/hash/value sweep: 0 matches.
- Required terminology complete; `scope tier`: 0.
- Exact nontrivial cross-file duplicate lines: 0.
- Disposition: 140 unique rows, 125 active, 8 exact exclusions, 7 valid stubs, 124 resolved targets, 1 reasoned not-port.
- Separate tracked-and-untracked Markdown trailing-whitespace scan: 0 matches at freeze.

All seven R15 tracks must use the fingerprints above. Any portable edit invalidates all seven; any disposition edit invalidates both trace reports.
