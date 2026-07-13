# Phase 4 R10 bounded repair and freeze record

- **Date:** 2026-07-13
- **Basis:** accepted portability findings in `phase4r9-adjudication.md`
- **Repair shape:** one clustered actor/readership/decay generalization; no architecture or disposition-category change

## Repair ledger

| Finding | File / section | Invariant restored | Correction |
|---|---|---|---|
| `R9-OR-01` | `portable/PRINCIPLES.md § Charter`; `portable/METABOLISM.md § Charter` and `§ Self-Application` | The host's legitimate constitutional authority, not a universally required actor type, owns kernel amendment. | Replaced all three “deliberate human decision” clauses with “deliberate decision of the host's constitutional authority,” retaining the prohibition on ordinary-ledger retirement and the Rule Death transaction. |
| `R9-OR-02` | `portable/STRUCTURES.md § Maps And Inventories` | A structured artifact's definition serves its declared consumers without inventing a human consumer. | Required a maintained definition usable by declared consumers; a human-readable view is conditional on human consumption or governing accessibility/oversight. |
| `R9-OR-02` | `_provenance/inventory/DISPOSITION.md`, P-structured-maps-02 | Trace notes disclose the consumer-relative generalization honestly. | Kept `adapted` and its target; replaced the human-guide claim with the exact loss/condition now present in portable text. |
| `R9-OR-03` | `portable/STRUCTURES.md § Freshness Machinery` | Enumerable-copy risk is stated qualitatively without importing a universal rate ordering. | Replaced “rot faster than any other content class” with the independent refresh obligation and divergence condition. |
| `R9-OR-03` | `_provenance/inventory/DISPOSITION.md`, P-freshness-live-truth-04 | Trace notes cannot preserve an unsupported decay comparison. | Kept `carried`; stated that the enumerator rule and comparable force survive while measurements and any universal relative-rate ranking are excluded. |

No portable H2, file, target, status, or disposition count changed.

## Frozen R10 candidate

The combined fingerprint is SHA-256 over a UTF-8 manifest in bytewise lexicographic path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Input | SHA-256 |
|---|---|
| `portable/START.md` | `3f9584055526babcff2da5ae4f3f35d62ba1cb6442e656f2ae220195cf0e2076` |
| `portable/PRINCIPLES.md` | `5923a99115810639c52234ce0730c2c2dfe659ef73c62d4618ea3677530d1081` |
| `portable/STRUCTURES.md` | `5d78ca5995b755dc8d7ce11fc93d36fd1c38bccddcb48344bab734304e4661af` |
| `portable/METABOLISM.md` | `e514cc2b00ab01ff0e2b4cab21e71bc2e70398c59677971830225cda6fc34d0d` |
| `portable/ADOPTION.md` | `42edb86ac0a15f6850cf12676cf702f36423016fedf0b2889fd22465d7b74598` |
| **Combined portable manifest** | `c1453e9ae20c5aa45a2851b2713bdbe4d3a5d347ae077d2592187ae0a234edfc` |
| `_provenance/inventory/DISPOSITION.md` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `887ae4c4dbe1376145efb8a971e669674ebc619aae704722a677ecbf32d8d379` |

Disposition counts remain **73 carried / 32 adapted / 19 merged-into-theme / 1 not-ported / 8 excluded / 7 merge stubs**.

## Pre-review checks

- `git diff --check`: pass, no output.
- Architecture/charters: 5 files, 29 fixed H2s, 30/30 charter fields.
- Portable section references: 185 checked, 0 malformed, 0 unresolved.
- Length ceilings: START 98/140; PRINCIPLES 169/250; STRUCTURES 262/500; METABOLISM 207/300; ADOPTION 161/250.
- Banned residue/date/hash/value sweep: 0 matches.
- Required terminology complete; `scope tier`: 0.
- Exact nontrivial cross-file duplicate lines: 0.
- Disposition: 140 unique rows, 125 active, 8 exact exclusions, 7 valid stubs, 124 resolved targets, 1 reasoned not-port.
- Separate Markdown trailing-whitespace scan: 0 matches at freeze.

All seven R10 tracks must use the fingerprints above. Any portable edit invalidates all seven; any disposition edit invalidates both trace reports.
