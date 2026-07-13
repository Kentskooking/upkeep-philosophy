# Phase 4 R12 bounded repair and freeze record

- **Date:** 2026-07-13
- **Basis:** accepted R11 residue findings in `phase4r11-adjudication.md`
- **Repair shape:** four empirical-scope wording repairs; no architecture or disposition change

## Repair ledger

| Finding | File / section | Invariant restored | Correction |
|---|---|---|---|
| `R11-RES-M2` | `portable/STRUCTURES.md § Entry And Routing Layer` | Verification state and current freshness remain distinct. | Removed “often freshest”; prior verified artifacts are first-class inputs only after their state identity and freshness still match the task. |
| `R11-RES-M3` | `portable/PRINCIPLES.md § The Constitutional Kernel` | Duties do not assume an actor-controlled final step exists. | Scoped honest close-out to tasks that reach a controllable close-out and named durable-state/resume recovery for interruption. |
| `R11-RES-M4` | `portable/PRINCIPLES.md § The Constitutional Kernel` | The corpus counts operating cost honestly. | Replaced the literally costless clean-state claim with “normally costs little.” |
| `R11-RES-M5` | `portable/METABOLISM.md § Rule Audit`; `portable/STRUCTURES.md § The Propagation Loop` | The backstop follows risk and uncertainty, not a universal empirical rate claim. | Replaced inevitable leakage language with “can leak” and “cannot alone prove zero residual drift.” |

`R11-RES-M1` is explicitly waived in the adjudication; no edit weakens the source-backed rejection or handoff invariants.

`_provenance/inventory/DISPOSITION.md` did not change: no principle moved, changed strength, or received a new non-port decision.

## Frozen R12 candidate

The combined fingerprint is SHA-256 over a UTF-8 manifest in bytewise lexicographic path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Input | SHA-256 |
|---|---|
| `portable/START.md` | `83f7ac5ee6f3708a4cf80d0510d0597afcf2f237bd7dcf96bfe274b1872c020c` |
| `portable/PRINCIPLES.md` | `afb9612c1f4b4e527050a55642844c4e51719a530149878c56ffb2db8a176c3f` |
| `portable/STRUCTURES.md` | `eca078119669edbeff59e3b6d7c0335a82cea6f4e95601c5a9d4c1da2981f55f` |
| `portable/METABOLISM.md` | `180ffb06b58338cd4ac1f73d061e9a703e482e022a682de6900db6d8592e2b08` |
| `portable/ADOPTION.md` | `649e64f11f20d70108f6cf0adca7fb0e8123a309000decadbab077c74e904297` |
| **Combined portable manifest** | `7695c4619e271143b9779000b522392bbc34aa1675049509084ce3f6ddc74449` |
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

All seven R12 tracks must use the fingerprints above. Any portable edit invalidates all seven; any disposition edit invalidates both trace reports.
