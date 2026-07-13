# Phase 4 R8 bounded repair and freeze record

- **Date:** 2026-07-13
- **Basis:** accepted findings in `phase4r7-adjudication.md`
- **Repair shape:** one bounded internal-consistency repair; no architecture expansion, staging, or commit

## Repair ledger

| Finding | File / section | Invariant restored | Correction |
|---|---|---|---|
| `R7-MAJ-01` | `portable/PRINCIPLES.md § The Conduct Envelope` | A high-stakes solo certification can reach the risk-selected review-independence duty. | Moved review-independence selection out of the delegated-only subsection into its own conditional H3. Its existence condition now covers delegated work or a proposed high-stakes certification, including strictly solo work; low-risk solo work remains outside the gate. |
| `R7-MAJ-01` | `portable/START.md § What Applies To You Today` | A high-stakes solo operator can discover the gate without reading unrelated material. | Added a direct route to the Conduct Envelope before certification. |
| `R7-MIN-01` | `portable/START.md § Reading Order` and `§ What Applies To You Today` | Selective loading remains the ordinary rule while whole-corpus integrity audits have a compliant complete-reading path. | Scoped the no-all-five instruction to ordinary task use and named the adoption-integrity, route-integrity, internal-consistency, and self-application exception; added a route through corpus self-maintenance and metabolism self-application. |
| `R7-MIN-02` | `portable/METABOLISM.md § Rule Audit`, A8 | Retained audit/evidence output has a live general content owner even in solo work. | Made A8 own the general structured production record and its material caveats. The delegated envelope now adds cross-actor contract, attribution, verification-depth, and reliance fields rather than claiming the solo case. |
| `R7-MIN-02` | `portable/PRINCIPLES.md § The Conduct Envelope` | Conditional delegation conduct composes with the general evidence-record contract without false ownership. | Narrowed the delegated-output rule to the extra fields needed for delegated testimony and routed its base record to A8. |
| `R7-MIN-02` | `_provenance/inventory/DISPOSITION.md` | Trace ownership matches the repaired portable owner. | Moved P-verification-evidence-11 and P-provenance-records-25 from `PRINCIPLES.md § The Conduct Envelope` to `METABOLISM.md § Rule Audit`; both remain `merged-into-theme`, so category counts do not change. |
| `R7-MIN-03` | `portable/ADOPTION.md § Entry Point A: Greenfield` | An eligibility index cannot imply automatic activation. | Restored “after the contract is adopted” in the Propagation Loop watch row. |

The earlier accepted `R7-FWD-M01` repair to P-provenance-records-22 remains in the final disposition. No finding was waived.

## Frozen R8 candidate

The combined fingerprint is SHA-256 over a UTF-8 manifest in lexicographic path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Input | SHA-256 |
|---|---|
| `portable/START.md` | `82f8d29cc4dccd8e011bb24cfe60cd66a93a5a2bd3089d58aa6e4012e976efa4` |
| `portable/PRINCIPLES.md` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` |
| `portable/STRUCTURES.md` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` |
| `portable/METABOLISM.md` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` |
| `portable/ADOPTION.md` | `e3f1487f0411349c93deceb64d4931cad91a4827feeb29f14e0f7e2b36fe7e0f` |
| **Combined portable manifest** | `ac17b446fc86676129853e9cb2978296fa3a1457f6f50c56f33c8177e9ffa007` |
| `_provenance/inventory/DISPOSITION.md` | `21870db87d63f75e89c4c9d18d0215499bd69a873134cd5f8a3513116b979dec` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `887ae4c4dbe1376145efb8a971e669674ebc619aae704722a677ecbf32d8d379` |

Disposition counts remain **73 carried / 32 adapted / 19 merged-into-theme / 1 not-ported / 8 excluded / 7 merge stubs**. The two target moves change no category, strength, exclusion, or portable principle count.

## Pre-review mechanical checks

- `git diff --check`: pass, no output.
- Portable architecture: 5 files, 29 fixed H2 sections, no added H2 or sixth file.
- Portable section references: 185 checked, 0 malformed, 0 unresolved.
- Charter fields: 30 required fields across five files, 0 missing.
- Length ceilings: START 98/140; PRINCIPLES 169/250; STRUCTURES 262/500; METABOLISM 207/300; ADOPTION 161/250.
- Banned residue/date/hash/value sweep: 0 matches.
- Terminology: every required term present; `scope tier` absent.
- Exact nontrivial cross-file duplicate lines: 0.
- Disposition roster: 140 unique rows, 125 active, 8 exact exclusions, 7 valid stubs, 124 resolved targets, 1 reasoned active not-port.
- Separate Markdown trailing-whitespace scan: 0 matches at freeze.

Because four portable files changed, all seven tracks must run fresh against R8. Any later portable edit invalidates all R8 reports; any later disposition edit invalidates both R8 trace reports.
