# Phase 4 R16 Blind Greenfield Operator Simulation

**Review date:** 2026-07-13

**Producing actor:** delegated review subagent `/root/r14_prefreeze_consistency`

**Review contract:** This R16 report-writing turn was freshly delegated after the candidate freeze. Its permitted read scope was only `portable/`; `_provenance/`, inventory material, and prior audit reports were excluded. The actor was distinct from the primary executor and the trace-review actor, produced both R16 greenfield and legacy reports, and did not edit any controlled input.

**Track:** blind greenfield usability

**Verdict:** PASS — 0 blockers, 0 major findings, 0 minor findings.

## Blind-review boundary

This review read only the five files in `portable/`. It did not read provenance, inventory, prior reviews, or synthesis history. The test treated the portable text as the operator's complete instruction set and did not infer missing rules from any outside source.

## Frozen candidate at entry

| File | SHA-256 before review |
|---|---|
| `portable/START.md` | `4bb046d5230221d87a7f8e27de2081204d8c95c5944c6a9c6ca6796601737004` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/ADOPTION.md` | `bfe21e2fa4745ad3ee269850ed033bf1f81d5b1ddacbcd51600924731c8a963c` |

**Deterministic combined portable fingerprint:** `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e`

## Method

The simulation began with no prior corpus knowledge. It used `START.md` to enter the kernel, resolved the adoption path solely from the transaction-start state defined in `ADOPTION.md`, and then walked the selected installation, applicability, structure-decision, discoverability, certification, and completion duties. Five boundary cases were run independently so that neither authority nor the existence of documentation could be used as a proxy for the actual entry criterion.

## Required entry-selection cases

| Case | Observed transaction-start state | Selected entry | Decidable basis and required handling |
|---|---|---|---|
| 1. Empty personal scope plus valid current authorization or delegation | No non-corpus project artifact and no retained local/project-specific governing or operational material; the operator has valid current authority to perform adoption | **Entry Point A** | Current authorization or delegation is transaction authority, expressly not inherited project material. The operator records and obeys it in the host contract. The selected path remains fixed for this transaction. |
| 2. Empty scope plus applicable external law or organization-wide policy | No pre-existing project material; ambient governing authority applies | **Entry Point A** | Applicable law and externally maintained regulation, contract, or organization-wide policy govern both paths but do not alone select B. The operator identifies, verifies, records, and obeys them. A retained local project-specific implementation or interpretation would change the starting facts and select B, but none exists in this case. |
| 3. Preloaded project policy or controlled procedure | A local/project-specific governing or operational instrument existed before adoption began | **Entry Point B** | Project-specific policy and controlled procedures are explicit examples of pre-existing project material. Their apparent truth, age, authorship, or force cannot move the case to A; B assesses descriptive truth and normative force separately. |
| 4. Existing code or configuration with no documentation | Non-document project artifacts existed before adoption began | **Entry Point B** | Code and configuration are explicit examples of pre-existing project material. Documentation absence is irrelevant to the selector; the material must be inventoried and reconciled. |
| 5. Existing documents, maps, or agent instructions | Project artifacts existed before adoption began | **Entry Point B** | Each class is explicit pre-existing project material. Existing maps or instructions do not prove their own truth, authority, eligibility, adoption, or activation; B assesses them before promotion or reliance. |

All five cases produced one result without discretionary reinterpretation. `START.md` and `ADOPTION.md` state the same selector. Ambient authority never erases its obligations, but it also never masquerades as inherited project material. Conversely, the absence of documentation never hides existing code or configuration from B.

## Greenfield execution simulation

1. **Cold start and authority:** `START.md` routes the first task to the constitutional kernel and then to the A/B selector. The operator separates descriptive truth from normative authority and blocks only actions or certification that depend on unresolved facts or authority conflicts.
2. **Stable transaction boundary:** Entry Point A is fixed from the transaction-start state. The five corpus files and the bootstrap-control artifacts created during this transaction do not retroactively select B. A first host document created later therefore fires its own duties and structure signals without changing the already selected entry path.
3. **Host and seed contract:** Installation step 1 yields a concrete checklist: scope, authority, history and certification semantics, landing surface, steward and fallback, thresholds, applicability owner/home, audit trigger, and the complete seed contract. The seed gives mandated records a durable pending home without presuming the full provenance structure.
4. **Exact installation set:** The operator places the five files, initializes the current-applicability relation, and wires the minimum fact-free discovery route. The bootstrap set is narrowly exempt from host-project structure signals; adding project-topic substance would end that exemption.
5. **Eligibility versus adoption:** Every catalog signal changes only eligibility. Adoption requires either a same-outcome governing mandate or a recorded comparison showing that expected protection or risk reduction justifies full implementation, reading, operation, and maintenance upkeep. If evidence is unavailable, the exact pending status includes an owner, evidence awaited, decision bound, and guaranteed trigger. A signal alone cannot compel a structure.
6. **Activation cutover:** Where installation is needed, adoption leaves the contract at `adopted — activation pending`; prior safe routes remain live until verified cutover. Only that cutover makes the contract `active`. Earlier or narrower clauses are tracked independently rather than borrowing the parent row's status.
7. **First-document transition:** The first maintained host document receives the complete first-document charter and temporal-segregation duties. It becomes the candidate project entry, but the fact-free bootstrap route remains live until exact-set review and certification atomically designate and route through the verified owner.
8. **Certification and close:** The operator certifies only the exact reviewed file, record, applicability, and route state through the host-authorized event. Entry Point A remains open if authorization, discovery proof, exact-set review, a fired-signal decision, or an active duty is missing. A save, copy, or history write is not silently treated as certification.

## Adversarial probes

| Probe | Result |
|---|---|
| Treat current delegation as a pre-existing local artifact | Rejected by the explicit transaction-authorization exception; A remains selected when the scope is otherwise empty. |
| Treat external law or organization-wide policy as proof that B must run | Rejected; it is ambient authority that governs both paths. Its obligations are still recorded and obeyed. |
| Treat a locally retained project policy as merely ambient | Rejected; a project-specific retained instrument, implementation, or interpretation is pre-existing project material and selects B. |
| Let copied corpus files or current-transaction seed artifacts switch A to B | Rejected by the bootstrap-control exception and fixed transaction-start selector. |
| Let an eligibility signal automatically mandate a structure | Rejected throughout `STRUCTURES.md` and `ADOPTION.md`; the separate adoption gate remains required. |
| Treat certification as proof of descriptive truth | Rejected; review/certification and descriptive verification are separate axes. |
| Require a version-control-specific, automated, or physical-host mechanism | Rejected; the primary target is an agent-maintained or agent-operated repository, while mechanisms remain host-selected and outcome-bound. |

## Findings and verdict

No step required information available only outside the portable corpus, and no tested state selected conflicting entry paths. The operator could determine what binds immediately, what remains pending, which structure decisions must be recorded, and what prevents certification.

- **Blockers:** 0
- **Major findings:** 0
- **Minor findings:** 0
- **Verdict:** PASS

## Frozen candidate at exit

| File | SHA-256 after review |
|---|---|
| `portable/START.md` | `4bb046d5230221d87a7f8e27de2081204d8c95c5944c6a9c6ca6796601737004` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/ADOPTION.md` | `bfe21e2fa4745ad3ee269850ed033bf1f81d5b1ddacbcd51600924731c8a963c` |

**Deterministic combined portable fingerprint after review:** `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e`

The review did not modify any portable file.

## Correction — 2026-07-13

The producing actor recorded above, `/root/r14_prefreeze_consistency`, had prior provenance and review exposure in its retained session, including an earlier read of `_provenance/audits/phase4r13-blind-consistency.md`. This report is therefore retained as historical review but is not accepted as fresh-blind evidence. Its statements about the R16 report-writing turn's portable-only filesystem reads do not satisfy the kickoff requirement that a fresh subagent receive no provenance or prior-review context.

The accepted replacement for the greenfield usability track is `_provenance/audits/phase4r16b-blind-greenfield.md`, produced by the new clean-context actor `/root/r16b_greenfield`. R16B is a same-fingerprint evidence rerun, not R17; this correction does not alter the original R16 review trace or the portable candidate.
