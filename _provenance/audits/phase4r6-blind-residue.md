# Phase 4 R6 Blind Origin-Residue and Portability Audit

## Verdict

**PASS** — 0 blockers, 0 majors, 0 minors.

The frozen R6 portable corpus remains usable in manual, physical, non-software, non-agentic, no-version-control, and no-automation hosts. Its mandatory requirements specify outcomes and controls; software-, repository-, agent-, or automation-shaped language is either an example, an optional implementation, or explicitly dormant when the corresponding mechanism is unavailable.

## Scope and isolation

This was a fresh blind read of exactly these five portable files:

- `portable/START.md`
- `portable/PRINCIPLES.md`
- `portable/STRUCTURES.md`
- `portable/METABOLISM.md`
- `portable/ADOPTION.md`

No prior audit, provenance material, repository metadata, report, or other project file was consulted. This report is the only file written. The review tested the prose as a portable governance corpus, not as documentation for any presumed source implementation.

## Frozen input hashes

| Portable file | SHA-256 |
|---|---|
| `portable/START.md` | `b768d783b6977d0580773b17de2388be2fecad43110397c68816eab6b77bb0f8` |
| `portable/PRINCIPLES.md` | `c166221dcbd8070c5ff3150e2f3f8983b0a68ece70a263b3379403381741c167` |
| `portable/STRUCTURES.md` | `13a175097ead5c736355e3edf69bfb110bd3b58ee46c4ffc91e0ae0557290e5d` |
| `portable/METABOLISM.md` | `66282e39b5025b292a562b6728f05bccd9cd3aa888941ceeb4ff98bb0a76d335` |
| `portable/ADOPTION.md` | `648f0330b7728c94d6367ad3f49480edc6d9c16e6b5f932ff015fa9154aa9717` |

## Scenario tests

| Host scenario | Fresh portability test | Result |
|---|---|---|
| Manual human-run system | Apply ownership, review, change control, evidence, and maintenance through people, forms, registers, and signed procedures. | PASS. People are valid actors; human-executable procedures, manual review, supervision, administrative controls, and manual certification are all supported. |
| Physical-only controlled corpus | Maintain a canonical binder or controlled packet with signage, indexes, custody, copy direction, revision records, and physical evidence coordinates. | PASS. The corpus admits physical landing surfaces, binder indexes, controlled notebooks, physical registers, original transfer, custody controls, and physical retention or destruction. |
| Non-software operational system | Apply the kernels to a service, policy, facility, laboratory, or administrative process without source code, APIs, tests, or deployment machinery. | PASS. Requirements concern authoritative state, responsibility, evidence, review, reversibility, safe release, and maintenance outcomes. Software examples do not become prerequisites. |
| Non-agentic organization | Assign all action to named staff, committees, reviewers, and established business processes; use no autonomous agent. | PASS. The corpus recognizes people and processes as actors and permits role coincidence unless separation is required. Delegation and handoff rules operate across people, processes, or agents rather than requiring agents. |
| No version control | Track change through a numbered revision register, case record, signed change sheet, controlled notebook, or equivalent history system. | PASS. Certification is separated from the history-writing mechanism. Commits, branches, tags, and releases are examples rather than required primitives; host-native state identity and retention remain sufficient. |
| No automation | Perform assurance through trained review, independent certification, checklists, physical controls, and administrative procedure. | PASS. Executable guards are expressly conditional on an automation surface and remain dormant or unclaimed when none exists. Manual and independent assurance remain valid. |
| Sparse host capabilities | Begin with only a designated authority, a discoverable artifact, a maintenance method, and whatever history the host requires. | PASS. Unavailable optional structures remain dormant. Broader outcomes are implemented host-appropriately or recorded as gaps with residual risk rather than simulated by false mechanism claims. |

## Mechanisms versus outcomes

The review found a consistent separation:

- Mandatory outcomes include discoverability, authority, ownership, evidence, reviewability, safe change, reversibility where required, certification, bounded retention, and ongoing maintenance.
- Digital projections, duplicate workspaces, structured change sets, generated maps, machine-readable mappings, executable checks, repository history, and software-specific implementations are presented as examples or conditional mechanisms.
- The corpus explicitly forbids claiming a structure merely because an unavailable mechanism cannot be implemented. It requires either a host-appropriate implementation or an honest gap and residual-risk record.
- Artifact-specific requirements can be expressed through forms, registers, companion guides, controlled records, signage, custody, and other physical or administrative devices; no file-system runtime is presumed.

No clause was found whose stated outcome secretly depended on a software runtime, autonomous agent, source repository, machine parser, or executable harness.

## Origin-shaped signal and residue review

No concrete source-origin residue was found.

- No vendor, product, model, browser, framework, repository, service, or source-project names appear in the portable corpus.
- No source paths, job identifiers, environment-specific commands, runtime versions, machine coordinates, deployment topology, or implementation-specific incident facts appear.
- No imported dates, percentages, durations, measured decay rates, operational thresholds, or specimen-specific numeric findings appear.
- Numbered sections, ordered kernels, corpus cardinality, and abstract recurrence language are intrinsic organizational or eligibility rules, not leaked specimen measurements.
- Decay and review thresholds are deliberately host-declared or host-measured rather than fixed from an originating environment.
- Terms such as file, path, diff, tree, commit, branch, tag, code, guard, agent, and harness occur only where the surrounding text generalizes the required outcome, labels the term as an example, supports multiple actor classes, or makes the mechanism conditional. None imposes an origin-specific dependency.

## Findings and counts

| Severity | Count | Findings |
|---|---:|---|
| Blocker | 0 | None. |
| Major | 0 | None. |
| Minor | 0 | None. |

## Final determination

**PASS.** The five frozen R6 portable files contain no actionable origin-residue or portability defect. A reader can instantiate their governance outcomes in manual, physical, non-software, non-agentic, no-version-control, and no-automation settings without inventing missing technical infrastructure or weakening the stated controls.

## 2026-07-13 scope erratum

This R6 report used manual, physical, non-agentic, and no-version-control applicability as a required verdict gate. The later user approval in `_provenance/PHASE4_APPROVAL_ADDENDUM.md` establishes repositories maintained or operated by agents as the primary mission and success-test scope. Broader host-neutral compatibility remains a useful stress-test result when cheap and non-distorting, but it is not a mandatory universal design target or Phase 4 audit gate. R7 applies the corrected scope; this section preserves the original R6 test as historical evidence.
