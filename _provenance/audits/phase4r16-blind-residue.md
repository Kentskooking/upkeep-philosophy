# Phase 4 R16 Blind Residue And Portability Audit

## Audit contract

- Audit date: 2026-07-13 (America/Chicago).
- Producing actor: delegated Codex audit agent `/root/verify_git_validation`.
- Primary target: repositories maintained or operated by agents.
- Declared mode: blind, documentation-only, non-certifying review.
- Read scope: only `portable/START.md`, `portable/PRINCIPLES.md`, `portable/STRUCTURES.md`, `portable/METABOLISM.md`, and `portable/ADOPTION.md`.
- Excluded context: provenance records, prior audit reports, inventory material, implementation, and external sources were not read for this review.
- Verification depth: complete five-file semantic read plus a lexical and conceptual sweep for origin names, local paths, inherited mechanisms, runtime/operator assumptions, automatic discovery or loading assumptions, integration dependencies, specimen numbers, measured decay values, and examples promoted into universal requirements.
- Limitation: this is a specification review, not an adoption test against a particular repository. It establishes whether the portable text imposes unsupported origin-specific assumptions on its primary target; it does not prove that a host has supplied truthful evidence, valid authority, or working controls.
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

The candidate is portable for its declared primary target. It contains no origin-specific name, path, runtime, operator topology, auto-loading assumption, mandatory external integration, specimen measurement, or example elevated into a universal adoption signal. Broader host neutrality remains an expressly non-gating benefit.

| Severity | Exact count |
|---|---:|
| Blocker | 0 |
| Major | 0 |
| Minor | 0 |

No finding was rejected or waived; no severity-bearing finding was produced.

## Primary-target and scope test

`START.md` and `PRINCIPLES.md` state the operative audience as agents and maintainers working in repositories maintained or operated by agents. `ADOPTION.md` therefore begins by declaring a repository or repository sub-scope, while permitting a compatible host to name an analogous project or document class. That is a clear primary target, not a claim that every physical, manual, or no-version-control environment must pass the corpus's release gate.

The optional compatibility sentence in `START.md` is explicit: host-neutral wording and cheap, non-distorting compatibility outside the primary target are benefits, not mandatory design targets or adoption gates. Later examples of binders, signage, controlled notebooks, administrative review, physical controls, human handoffs, or host-native event identities are alternatives illustrating an outcome. Nothing requires the primary agent-operated repository design to distort itself to support them.

Result: pass.

## Origin and specimen-residue sweep

The five files name only their own stable corpus files and generic artifact classes. They contain no source-project, product, vendor, model, organization, repository, service, endpoint, database, platform, operating-system, or framework name; no host-local absolute location; no imported command sequence; no source commit or dated specimen; and no project-specific measured decay, cadence, threshold, or numeric performance value.

Numerals are structural principle, step, stage, and rule identifiers. Audit schedules, thresholds, and tolerated intervals must be established from the adopting host's own evidence and authority. The text expressly rejects importing another project's rates, lists, or mechanism-shaped examples.

Result: pass.

## Runtime, operator, discovery, and integration assumptions

- A work session may be performed by a person, process, or automated agent. A harness is optional, and an operator may be a person or an authorized process.
- Capability, location knowledge, and tool availability never imply permission. Mechanical enforcement is preferred only when feasible and authorized; administrative, manual, supervisory, physical, or independent-certification assurance remains valid when honestly disclosed.
- History and certification are defined by host outcomes and authority. Version-control vocabulary is illustrative and never required.
- Discoverability is tested at the host's actual point of need. Automated loading, a store landing route, an index, onboarding, signage, or a human handoff are possible channels; none is presumed.
- Optional external capabilities have both present and absent branches. The absent case requires a declared local fallback and visible degradation rather than a plan-gated or integration-gated hidden dependency.
- Procedures may be executable by a human, a machine, or a declared combination. Inherited procedures are statically assessed and are never executed merely for classification.
- Automation, maps, mirrors, stamps, routing layers, and provenance systems remain conditional. A mechanism's availability, inherited existence, or resemblance to another project cannot substitute for an eligibility signal and adoption decision.

Result: pass.

## Entry-selector portability

The entry selector uses host-neutral semantic categories: ambient governing authority, current transaction authorization, and locally retained project-specific material. Ambient authority governs either path without becoming an inherited artifact merely because it exists outside the repository. A locally retained implementation or interpretation is treated as project material because it needs factual, authority, ownership, reference, or lifecycle reconciliation. This distinction does not rely on a specific runtime, filesystem, version-control system, or policy-loading mechanism.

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
