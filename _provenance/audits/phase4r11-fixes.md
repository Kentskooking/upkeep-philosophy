# Phase 4 R11 bounded repair and freeze record

- **Date:** 2026-07-13
- **Basis:** all accepted findings in `phase4r10-adjudication.md`
- **Repair shape:** one adoption-boundary cluster plus three bounded greenfield wording corrections; no architecture or disposition change

## Repair ledger

| Finding / cluster | File / section | Invariant restored | Correction |
|---|---|---|---|
| `R10-CONS-M01` | `portable/START.md § What Applies To You Today` | Repair routes cannot activate Propagation or Freshness before recorded adoption. | Branched both drift/falsification rows: constitutional narrow repair and honest close-out always apply; the full Propagation Loop or Freshness Machinery applies only after adoption; a fired signal opens its gate. |
| `R10-CONS-M01` | `portable/PRINCIPLES.md § The Conduct Envelope` | Record-like inheritance cannot terminate the sanctioned fallback. | Kept envelope-mandated records in the seed or another approved current owner until full Provenance adoption and activation. |
| `R10-CONS-M01` | `portable/STRUCTURES.md § Provenance And Decision Records` | Temporal segregation spans the eligible-but-unadopted interval. | Replaced the signal boundary with the actual adoption/activation boundary for the record home. |
| `R10-CONS-M01` | `portable/METABOLISM.md § Rule Death` | A decaying append-only log does not compel a full indexed system. | Routed current truth to verified owners and history to the smallest governed record response; made full Provenance conditional on its separate gate; retained reference-aware D2 ordering. |
| `R10-CONS-M01` | `portable/METABOLISM.md § When Not To Add Process` | A fired signal cannot graduate the seed or destroy its route. | Kept gap records in the fallback until full adoption; made the signal trigger the gate; required adopted successor migration/designation, verified routing/reference resolution, and retention disposition before seed retirement. |
| `R10-CONS-M01` | `portable/ADOPTION.md § Entry Point A: Greenfield` | The decision record stays reachable through the actual Provenance cutover. | Kept decisions in the seed until full adoption plus verified cutover, then routed to the governed successor. |
| `R10-CONS-M01` | `portable/ADOPTION.md § Entry Point B: Existing Project` | Legacy record routing and owner selection do not bypass catalog gates. | Replaced pre/post-signal record paths with pre/post-adoption paths; made fired Provenance signals trigger decisions only; distinguished minimum local owner designation from full Owner Documents adoption; added multi-owner topology to catalog-shaped tests; branched later drift on Propagation adoption. |
| `R10-CONS-M01` | `portable/METABOLISM.md § When Not To Add Process` | A new-home justification is not structure adoption. | Required the separate Owner Documents gate when a second logical home is proposed. |
| `R10-MIN-01` | `portable/ADOPTION.md § Entry Point A: Greenfield` | Higher governing authority remains reachable before a local signal. | Added the explicit same-outcome governing-override branch to both generic pre-signal clauses. |
| `R10-MIN-02` | `portable/STRUCTURES.md § How Structures Earn Their Existence` | Every adoption comparison includes full upkeep. | Added implementation to the opening implementation/reading/operation/maintenance cost summary. |
| `R10-MIN-03` | `portable/STRUCTURES.md § How Structures Earn Their Existence` | Corpus authority remains scoped. | Replaced “any project” with “an authorized adopting or adopted scope.” |

`_provenance/inventory/DISPOSITION.md` did not change: no principle moved, changed strength, or received a new non-port decision.

## Frozen R11 candidate

The combined fingerprint is SHA-256 over a UTF-8 manifest in bytewise lexicographic path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Input | SHA-256 |
|---|---|
| `portable/START.md` | `83f7ac5ee6f3708a4cf80d0510d0597afcf2f237bd7dcf96bfe274b1872c020c` |
| `portable/PRINCIPLES.md` | `d1382faaa21bb9737306e67d6344e7557bd35e596d568ddcd2c5854555a87fa2` |
| `portable/STRUCTURES.md` | `894a04a373adfd42e5226a43db1027fc7710e670b7895a7eecce38078bde8618` |
| `portable/METABOLISM.md` | `ffa2884ab4d9cfa71ef06ebb2d5dc508101e516df2093da8dd13c35a56e2fd20` |
| `portable/ADOPTION.md` | `649e64f11f20d70108f6cf0adca7fb0e8123a309000decadbab077c74e904297` |
| **Combined portable manifest** | `0d103b2abcd5f9587bebb4cb7662b6444ac21589d5064807fe47b14e3e3cb259` |
| `_provenance/inventory/DISPOSITION.md` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `887ae4c4dbe1376145efb8a971e669674ebc619aae704722a677ecbf32d8d379` |

Disposition counts remain **73 carried / 32 adapted / 19 merged-into-theme / 1 not-ported / 8 excluded / 7 merge stubs**.

## Pre-review checks

- `git diff --check`: pass, no output.
- Architecture/charters: 5 files, 29 fixed H2s, 30/30 charter fields.
- Portable section references: 189 checked, 0 malformed, 0 unresolved.
- Length ceilings: START 98/140; PRINCIPLES 169/250; STRUCTURES 262/500; METABOLISM 208/300; ADOPTION 161/250.
- Banned residue/date/hash/value sweep: 0 matches.
- Required terminology complete; `scope tier`: 0.
- Exact nontrivial cross-file duplicate lines: 0.
- Disposition: 140 unique rows, 125 active, 8 exact exclusions, 7 valid stubs, 124 resolved targets, 1 reasoned not-port.
- Separate Markdown trailing-whitespace scan: 0 matches at freeze.

All seven R11 tracks must use the fingerprints above. Any portable edit invalidates all seven; any disposition edit invalidates both trace reports.
