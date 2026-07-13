# Phase 4 R4 Blind Rationale and Activation-Completeness Audit

## Result

**FAIL** — 0 blockers, 3 majors, 2 minors. The pass criterion is zero blockers and zero majors.

## Scope attestation

This was a fresh blind review. I read the complete contents of, and based this audit only on, these five portable files:

- `portable/START.md`
- `portable/PRINCIPLES.md`
- `portable/STRUCTURES.md`
- `portable/METABOLISM.md`
- `portable/ADOPTION.md`

I did not read prior audit reports, `_provenance`, `.git`, or any other existing file. A post-review hash command first attempted the same five basenames at the repository root; all five paths were nonexistent and returned only “No such file or directory,” so no additional file content was read. I then verified the authorized `portable/` paths. I wrote only this report.

## Immutable-input verification

| File | Before review | After review |
|---|---|---|
| `portable/START.md` | `b7b26d1e976e4044dcf6c9391050dd06bd9c8bb7b5163c5e6deae2b86eae7765` | `b7b26d1e976e4044dcf6c9391050dd06bd9c8bb7b5163c5e6deae2b86eae7765` |
| `portable/PRINCIPLES.md` | `d6d816dc8f5869fa12be97457c19655a5f16ed68ef9baf1ed4deb5d5d04f23e5` | `d6d816dc8f5869fa12be97457c19655a5f16ed68ef9baf1ed4deb5d5d04f23e5` |
| `portable/STRUCTURES.md` | `83fdb1d5ce8ff799846e4171178d8a7184e4b57f1355e1414075ff9e927d30fc` | `83fdb1d5ce8ff799846e4171178d8a7184e4b57f1355e1414075ff9e927d30fc` |
| `portable/METABOLISM.md` | `254e9d4a8cadfa3d77fb273650a3098f18f64d56cd914c63940ffc4c819fa730` | `254e9d4a8cadfa3d77fb273650a3098f18f64d56cd914c63940ffc4c819fa730` |
| `portable/ADOPTION.md` | `b71e69ee8a6a8ca894e5415eb8d304c3c14f615a77ea2eecba79919f6f690b7c` | `b71e69ee8a6a8ca894e5415eb8d304c3c14f615a77ea2eecba79919f6f690b7c` |

## Method

I traversed the five files in reading order and tested every normative principle, conduct rule, procedure, structure, lifecycle rule, and adoption step against six questions:

1. Is the protected invariant or failure prevented stated closely enough to audit the rule's continuing value?
2. Is the existence condition distinct from the duty trigger, and can two operators decide each from the same evidence?
3. Are accountable roles, thresholds, first-audit bounds, and recurring schedules either locally bound or unambiguously inherited from a cited general contract?
4. Can the rule or structure become dormant, retire, merge, or be superseded through a reachable route?
5. Are examples and host-specific mechanisms clearly optional rather than accidental universal mandates?
6. Can installation and later activation close only after all operational obligations are bound and evidenced?

I credited explicit section-wide inheritance: the general activation contract in `STRUCTURES.md`, generic lifecycle rules in `METABOLISM.md`, and bindings recorded under `START.md`/`ADOPTION.md` counted for child rules when their scope was unambiguous. I did not report stylistic duplication, merely implicit wording whose outcome was still decidable, or defects belonging only to other review tracks.

## Actionable findings

### R4-RAT-01 — Major — The structure activation rule contains two incompatible gates

**Citations:** `portable/STRUCTURES.md:17` requires a structure's expected protection value to exceed its upkeep cost. `portable/STRUCTURES.md:29-35` then says a section's exact signal controls activation and forbids inventing a second threshold. `portable/ADOPTION.md:51-53` reinforces that the exact signal must activate the structure even when it names only one event, without an unrecorded second threshold.

**Gap:** A literal adopter cannot tell whether a fired section signal is sufficient, or whether the adopter must also prove the value-over-upkeep predicate. The latter is itself an unbound threshold unless each section defines its evidence and decision owner. Two operators can therefore reach opposite conforming decisions from the same event: one activates on the exact signal, while the other declines because anticipated protection does not exceed upkeep.

**Failure enabled:** Conditional machinery can be both mandatory and forbidden for the same host state, so activation, certification, and later retirement are not reproducible.

**Required correction:** Choose one controlling semantic and state it once. Either (a) make value-over-upkeep an explicit, bound component of every section signal, naming evidence, decision role, and tie/escalation behavior; or (b) make the exact signal conclusive and move the value-over-upkeep comparison to the scheduled audit/retirement test. Align the opening rule, general activation contract, all section signals, and the `ADOPTION.md` watch table/completion gate to that choice.

### R4-RAT-02 — Major — Propagation Loop activation switches between “artifact” and “document” without defining their boundary

**Citations:** `portable/STRUCTURES.md:19` defines maintained-project state in terms of a host-project document. The Propagation Loop signal at `portable/STRUCTURES.md:241` is the first maintained host **artifact**. The operational first-task route at `portable/ADOPTION.md:38` instead activates it on the first ordinary maintained host **document**, while the structure watch table uses the artifact formulation and the completion gate at `portable/ADOPTION.md:75` tests obligations created by the first ordinary host document.

**Gap:** “Maintained host artifact” is not given a scope that resolves whether source code, configuration, a database schema, or another non-document artifact fires the loop before any host document exists. The installation narrative and completion gate narrow the event to a document, but the canonical structure signal does not.

**Failure enabled:** Two adopters can start propagation at different times, and an installation can pass its stated document-based completion gate while an earlier artifact-based activation remains undischarged.

**Required correction:** Define `maintained host artifact` and its relationship to `host-project document`, then use one term in the canonical signal, first-task route, watch table, and completion gate. If non-document artifacts are intended to fire the loop, add their first-event obligations to the installation closure test; otherwise change the structure signal to “document.”

### R4-RAT-03 — Major — Installation can close with a named seed channel that lacks the seed contract

**Citations:** The seed contract at `portable/METABOLISM.md:174-178` requires a linked seed record with location, steward, purpose, intake rule, review trigger, and graduation/retirement rule. Installation step 1 in `portable/ADOPTION.md:14-25` asks the adoption record to name a seed-record channel, but does not require those contract fields or route the operator to N6. The installation completion gate at `portable/ADOPTION.md:75` tests that the seed channel is recorded, not that the N6 contract is complete and linked.

**Gap:** A pathname or empty backlog satisfies the adoption wording even if it has no accountable steward, intake boundary, review schedule, or exit path. Full-corpus reading exposes N6, but the operational installation checklist and its pass/fail gate permit closure without discharging it.

**Failure enabled:** The mandatory low-friction capture path can become an ownerless permanent sink immediately after installation, defeating the rule-birth and graduation controls it is meant to support.

**Required correction:** In installation step 1, link directly to N6 and require all six seed-contract fields. In the completion gate, replace “seed channel recorded” with “the linked N6 seed contract is complete, its steward accepts the role, and its first review trigger is scheduled.”

### R4-RAT-04 — Minor — The earlier temporal-segregation duty is absent from the operational first-document closure path

**Citations:** `portable/STRUCTURES.md:29` calls out an earlier duty override, and `portable/STRUCTURES.md:183` makes temporal segregation apply from the first ordinary maintained host document even before the full Provenance structure signal fires. The first-task summary at `portable/ADOPTION.md:38` lists the structures activated by that document but omits the override. The completion gate at `portable/ADOPTION.md:75` checks structure signals created by the first document, which does not necessarily include a duty expressly designed to precede its structure signal.

**Gap:** The rule is discoverable through a full read of `STRUCTURES.md`, but the operational route used to decide whether installation/first-task activation is complete does not name or test it.

**Failure enabled:** An adopter can honestly pass the stated first-task gate while leaving temporal claims mixed, then discover the duty only after provenance-loss evidence fires the broader structure.

**Required correction:** Add the temporal-segregation override to the `ADOPTION.md` first-task summary and require evidence of its discharge in the first-document completion gate, separately from the Provenance structure signal.

### R4-RAT-05 — Minor — Three conditional baseline rules lack a stated auditable failure or invariant

**Citations:** `portable/METABOLISM.md:16` says adoption ratifies the baseline on the analytic failures stated with its rules, and the rule-birth completeness contract at `portable/METABOLISM.md:41-45` treats invariant and failure prevented as necessary audit material. However, Portable locations (`portable/STRUCTURES.md:128`), Foreign namespaces annotate, never replace (`portable/STRUCTURES.md:211`), and Extension contracts precede adopters (`portable/STRUCTURES.md:256`) impose duties without stating their protected invariant or failure prevented. The last two also rely on nearby material rather than expressly identifying which trigger/inheritance supplies the rationale.

**Gap:** Nearby sections suggest likely purposes, but they do not determine the exact harm each rule is meant to prevent. That matters when A1 cost-tests a rule, when a host proposes an outcome-equivalent mechanism, and when D2 asks whether the original reason has vanished.

**Failure enabled:** A steward can neither demonstrate continued value nor distinguish a safe replacement from semantic weakening, so these narrow rules can persist ritualistically or be retired on incompatible assumptions.

**Required correction:** Add one local `Invariant` and `Failure prevented` sentence to each cited rule. For Foreign namespaces, also state explicitly that it inherits the Mirrors activation/touch trigger (or give its narrower identifier-introduction trigger). Keep the statements outcome-based so host-specific mechanisms remain optional.

## Severity accounting

| Severity | Count | Finding IDs |
|---|---:|---|
| Blocker | 0 | — |
| Major | 3 | R4-RAT-01, R4-RAT-02, R4-RAT-03 |
| Minor | 2 | R4-RAT-04, R4-RAT-05 |

No other actionable rationale, trigger, binding, schedule, retirement, example-as-mandate, or activation-closure gap survived the inheritance and operational-decidability tests.
