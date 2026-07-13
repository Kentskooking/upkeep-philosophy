# Phase 4 R16 Blind Internal-Consistency Audit

## Audit contract

- Audit date: 2026-07-13 (America/Chicago).
- Producing actor: delegated Codex audit agent `/root/verify_git_validation`.
- Primary target: repositories maintained or operated by agents.
- Declared mode: blind, documentation-only, non-certifying review.
- Read scope: only `portable/START.md`, `portable/PRINCIPLES.md`, `portable/STRUCTURES.md`, `portable/METABOLISM.md`, and `portable/ADOPTION.md`.
- Excluded context: provenance records, prior audit reports, inventory material, implementation, and external sources were not read for this review.
- Verification depth: complete five-file read; cross-file route, authority, entry-selection, applicability, adoption/activation, owner, repair/retirement, certification, and lifecycle state-machine reconciliation; exact identity verification before and after report creation.
- Limitation: no host adoption, certification, discovery-channel execution, artifact mutation, or destructive disposition was performed. The review tests textual consistency and terminating paths, not the truth of an unspecified host's evidence.
- Certification status: no certification was made. This audit performed no staging or commit action and changed no controlled input.

## Portable identity before review

| Relative path | SHA-256 |
|---|---|
| `portable/ADOPTION.md` | `bfe21e2fa4745ad3ee269850ed033bf1f81d5b1ddacbcd51600924731c8a963c` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/START.md` | `4bb046d5230221d87a7f8e27de2081204d8c95c5944c6a9c6ca6796601737004` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |

Combined portable identity: `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e`.

The combined identity is SHA-256 over the bytewise path-sorted UTF-8 manifest whose records are exactly `<relative-path>\t<sha>\n`.

## Verdict

The five-file candidate is internally consistent. The entry selector has one stable transaction-start decision rule, ambient governing authority applies on both paths without itself triggering legacy reconciliation, and no subsequent bootstrap or transaction-created artifact changes the selected path. The selector agrees with the authority, truth, adoption, routing, and certification models elsewhere in the corpus.

| Severity | Exact count |
|---|---:|
| Blocker | 0 |
| Major | 0 |
| Minor | 0 |

No finding was rejected or waived; no severity-bearing finding was produced.

## Entry-selector truth table

| Transaction-start condition | Selected path | Authority treatment | Stability result |
|---|---|---|---|
| No non-corpus project artifact or retained local/project-specific governing or operational material exists | Entry Point A | Applicable ambient governing authority is identified, recorded, and obeyed | Later bootstrap-control artifacts do not switch the path |
| Any such pre-existing material exists, including code/configuration when documentation is absent | Entry Point B | Applicable ambient and locally retained governing material are separately classified and obeyed according to force | Authorship, medium, apparent age, truth, or authority does not evade assessment |
| Only current authorization or delegation to perform the adoption exists | Entry Point A if no other pre-existing material exists | The authorization governs the transaction; it is not reclassified as an inherited artifact | The authority needed to start adoption does not self-trigger retrofit |
| Corpus files or bootstrap-control artifacts are created during the transaction | The already selected path | Transaction-scoped corpus duties apply as declared | Self-created controls neither trigger Entry Point B nor change the selector |

After adoption closes, later work follows the scoped current applicability relation. Historical origin does not rerun entry; only a genuinely new declared scope starts a new selector decision. The rule therefore terminates and remains stable.

Result: pass.

## Ambient authority governs both paths without selecting retrofit

`ADOPTION.md` distinguishes a source of normative force from an artifact needing legacy reconciliation. Applicable law, a current externally maintained regulation, external contract, organization-wide policy, or current valid authorization can govern either path. Entry Point A's existence condition, Installation step 1, completion gate, and first-task duties all require that authority to be recorded and obeyed even in an otherwise empty scope. Entry Point B likewise starts the common installation transaction and states that applicable governing duties do not wait for assessment.

The distinction is consistent with `START.md`: its Entry Point A row expressly allows ambient authority, while its Entry Point B row keys off pre-existing project material. It is also consistent with the independent truth/authority axes: external authority can impose obligations without being a local descriptive artifact, while a retained local interpretation may need both factual and normative assessment.

Result: pass.

## Truth, authority, ownership, and certification

- Descriptive truth follows current evidence; normative force follows governing authority. Neither implies the other in `START.md`, the constitutional kernel, or Entry Point B classification.
- Owner designation supplies a maintained route but does not make the owner's claims true. Verification establishes descriptive fitness but does not confer authority.
- Certification gives an exact reviewed state normative standing in a declared scope but does not make its descriptive claims true. Saving, recording, publishing, or committing is not silently equated with certification.
- Unresolved evidence blocks only dependent mutation, reliance, or certification; unresolved lower-tier normative precedence blocks only affected mutation or certification. No rule creates a global freeze.

Result: pass.

## Eligibility, adoption, activation, and current applicability

The catalog state machine is consistent across `START.md`, `STRUCTURES.md`, and `ADOPTION.md`:

1. An exact signal or explicit governing override establishes eligibility.
2. The accountable role records either a same-outcome governing mandate or the protection/risk/full-upkeep comparison.
3. The role adopts, records `eligible — decision pending`, or declines with a local response.
4. An adopted contract needing migration remains `adopted — activation pending` while the prior safe home stays authoritative.
5. Only verified cutover marks it `active`; failure leaves the prior path live.
6. Retirement progresses through `retiring` to `retired/superseded` with a forward route or absence resolution.

Expressly earlier or narrower clauses carry their own condition state and cannot borrow the parent row's status. Entry Point B's `assessment pending` and `unevaluated` markers are explicitly non-catalog, non-reliance states that must resolve before certification. No transition creates contradictory standing duties.

Result: pass.

## Owner, repair, retirement, and route ordering

Entry Point B inventories and classifies before ordinary construction. A viable selected owner with repairable false claims is corrected and verified before or atomically with designation, and is barred from the retirement path while repair is pending. Referenced non-viable units are neutralized and demoted only after verified forward resolutions exist; retirement waits for reference resolution or an authorized absorber. This agrees with Rule Death and the `START.md` falsified-document route.

The discovery graph also agrees across files. Greenfield uses a fact-free bootstrap adapter until certified first-owner cutover. Retrofit keeps its provisional route operator-held until verified owners and entry shape exist. One owner is its own entry; several owners use either an active routing layer or the explicitly bounded minimal local response. Failed cutover leaves the prior route live.

Result: pass.

## Corpus ownership boundaries

The five charters and `START.md` authority order agree on ownership: PRINCIPLES governs conduct, STRUCTURES governs artifact-class constitutions and indexed contracts, METABOLISM governs rule lifecycle, ADOPTION sequences entry, and START owns routing and corpus self-maintenance. Cross-references defer rather than redefine sibling substance. `ADOPTION.md` remains a one-time path rather than a second law source.

Result: pass.

## Portable identity after review

| Relative path | SHA-256 |
|---|---|
| `portable/ADOPTION.md` | `bfe21e2fa4745ad3ee269850ed033bf1f81d5b1ddacbcd51600924731c8a963c` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/START.md` | `4bb046d5230221d87a7f8e27de2081204d8c95c5944c6a9c6ca6796601737004` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |

Combined portable identity after review: `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e`.

The before and after identities are identical. This audit wrote only this report and changed no portable file.
