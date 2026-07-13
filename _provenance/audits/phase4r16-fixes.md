# Phase 4 R16 scoped correction and freeze record

- **Date:** 2026-07-13
- **Basis:** post-R15 orchestrator review identified one major portable entry-partition defect and two minor precision defects; the user then approved the scoped correction
- **Superseded portable fingerprint:** `6c8c9b62b19127e4cdcdd2ae430132197b8d06dded7bd9fbab742a8e959125d2` (R15)
- **Frozen R16 portable fingerprint:** `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e`
- **Disposition fingerprint:** `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` (unchanged)
- **Approval-addendum fingerprint:** `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` (unchanged)

## Finding adjudication

| ID | Severity | Decision | Owning location | Rationale and correction |
|---|---|---|---|---|
| F1 | Major | accepted | `ADOPTION.md § Charter`, `ADOPTION.md § Entry Point A: Greenfield`, `ADOPTION.md § Entry Point B: Existing Project`; `START.md § Reading Order`, `START.md § What Applies To You Today` | R15 incorrectly made any applicable governing source select Entry B. The selector is now fixed from transaction-start project material: ambient governing authority governs both paths without itself triggering legacy reconciliation, while pre-existing project artifacts or retained local/project-specific governing or operational material select Entry B. |
| F2 | Minor | accepted | `ADOPTION.md § Entry Point B: Existing Project` | “Every unit receives one terminal disposition” contradicted permitted skips and bounded non-authoritative residuals. Every unit and original container now receives an accounted closing outcome: terminal retain/demote/retire, justified skip, or bounded residual satisfying the final closure contract. Split alone remains incomplete. |
| F3 | Minor | accepted | `_provenance/audits/phase4r15-trace-forward.md` | “Two target-only changes” was imprecise because both notes also changed. An append-only dated correction now says “two target changes without status changes” and preserves the historical sentence. |

No finding changes a portable principle's disposition, target, or normative strength. `_provenance/inventory/DISPOSITION.md` therefore remains byte-for-byte unchanged.

## Repair ledger

| File / section | Invariant restored | Correction |
|---|---|---|
| `ADOPTION.md § Charter` | Governing authority binds both paths; legacy reconciliation is selected by inherited project state, not ambient authority. | Defined ambient governing authority and pre-existing project material; fixed selection at transaction start; excluded current transaction authorization and newly created bootstrap controls from Entry B triggers; listed code/configuration and retained local governing/operational examples. |
| `ADOPTION.md § Entry Point A: Greenfield` | A governed empty repository remains greenfield. | Entry A now requires no pre-existing project material while expressly requiring ambient authority to be recorded and obeyed. |
| `ADOPTION.md § Entry Point B: Existing Project` | Existing code, configuration, documentation, instructions, or retained local governing/operational material still receives full legacy reconciliation. | Entry B now keys to pre-existing project material, and its opening invariant distinguishes claims in that material from ambient authority. |
| `START.md § Reading Order`, `START.md § What Applies To You Today` | The entry map deterministically routes the same state to the same entry procedure. | Replaced governing-source presence with the transaction-start pre-existing-project-material test and retained the authority obligation on Entry A. |
| `ADOPTION.md § Entry Point B: Existing Project` | Nonterminal but bounded closure states are not mislabeled terminal dispositions. | Replaced the terminal-only statement with complete accounted-outcome language and reaffirmed that split alone cannot complete a unit or container. |
| `_provenance/audits/phase4r15-trace-forward.md` | Historical audit precision is corrected without rewriting history. | Appended a dated erratum distinguishing target changes without status changes from note-only changes. |

## Required scenario results

| Scenario | Deterministic result |
|---|---|
| Empty personal repository with valid adoption authorization | Entry Point A; authorization governs the transaction and is not inherited project material. |
| Empty repository subject to applicable external law or organization policy, with no project material to reconcile | Entry Point A; the authority is identified, verified, recorded, and obeyed in the host contract. |
| Repository preloaded with a project-specific policy or controlled procedure | Entry Point B; the retained local material is inventoried and reconciled. |
| Existing code or configuration with no documentation | Entry Point B; implementation/configuration is pre-existing project material. |
| Existing documentation, maps, or instructions | Entry Point B; those artifacts receive legacy assessment and disposition. |

## Frozen R16 identity

The combined fingerprint is SHA-256 over a UTF-8 manifest in bytewise lexicographic path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Input | SHA-256 |
|---|---|
| `portable/ADOPTION.md` | `bfe21e2fa4745ad3ee269850ed033bf1f81d5b1ddacbcd51600924731c8a963c` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/START.md` | `4bb046d5230221d87a7f8e27de2081204d8c95c5944c6a9c6ca6796601737004` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |
| **Combined portable manifest** | `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e` |
| `_provenance/inventory/DISPOSITION.md` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` |

## Pre-review checks

- `git diff --check`: pass, no output.
- Architecture/charters: 5 portable files, 29 fixed H2 sections, 30/30 charter fields.
- Portable section references: 201 checked, 0 malformed, 0 unresolved.
- Length ceilings: START 106/140; PRINCIPLES 169/250; STRUCTURES 268/500; METABOLISM 208/300; ADOPTION 161/250.
- Banned residue/value sweep: 0 matches.
- Required terminology complete; prohibited `scope tier`: 0.
- Exact nontrivial cross-file duplicate lines: 0.
- Disposition: 140 unique rows, 125 active, 8 exact exclusions, 7 valid merge stubs, 124 resolved targets, 1 reasoned not-port.
- Pre-freeze tracked-and-untracked Markdown trailing-whitespace scan: 0 matches across 158 in-scope files.

The portable edit invalidates R15 as the final same-state gate. All seven R16 tracks must use the frozen identities above. Any further portable edit invalidates the entire R16 generation; any disposition edit invalidates both R16 trace tracks.
