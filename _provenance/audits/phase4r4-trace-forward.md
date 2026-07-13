# Phase 4 R4 Forward Traceability Audit — Inventory To Portable Corpus

## Result

**FAIL** — 0 blockers, 3 majors, 2 minors. The pass criterion is zero blockers and zero majors.

The 140-record roster and disposition mechanics are complete and internally consistent. The failure is semantic: four active records marked `carried` are gated later than their authoritative inventory activation models, one carried recent-only qualification is not disclosed in the portable text, and two disposition rows overstate the strength or mechanism actually ported.

## Read scope and attestation

I read only `portable/` and `_provenance/`. Within `_provenance/`, substantive reads were limited to the current authoritative routing/index, checkpoint, contradiction, synthesis, inventory, exclusion, disposition, and nine group-record files listed in the hash manifest below. I did not read `.git`, the source repository, `_provenance/extraction/`, `_provenance/baselines/`, or prior audit reports. A filename-only `rg --files portable _provenance` discovery listed paths but did not read the contents of files outside the substantive set. I wrote only this report.

## Exact input hashes

### Portable corpus

| File | SHA-256 before audit |
|---|---|
| `portable/START.md` | `b7b26d1e976e4044dcf6c9391050dd06bd9c8bb7b5163c5e6deae2b86eae7765` |
| `portable/PRINCIPLES.md` | `d6d816dc8f5869fa12be97457c19655a5f16ed68ef9baf1ed4deb5d5d04f23e5` |
| `portable/STRUCTURES.md` | `83fdb1d5ce8ff799846e4171178d8a7184e4b57f1355e1414075ff9e927d30fc` |
| `portable/METABOLISM.md` | `254e9d4a8cadfa3d77fb273650a3098f18f64d56cd914c63940ffc4c819fa730` |
| `portable/ADOPTION.md` | `b71e69ee8a6a8ca894e5415eb8d304c3c14f615a77ea2eecba79919f6f690b7c` |

### Authoritative provenance set

| File | SHA-256 |
|---|---|
| `_provenance/README.md` | `e181287267ce7c87e9af4245e5db30dede3a8a10c88dd7e944681021354d82bd` |
| `_provenance/PRINCIPLE_INVENTORY.md` | `119f4f23359dbeaa54bb642fc18e742de61a0bc5e68dc7c876a52e6064fd9284` |
| `_provenance/inventory/DISPOSITION.md` | `93335e3fbb82d247880b4ec9dd8d00942349333d011e3f51cfce5449e1d54f2c` |
| `_provenance/inventory/EXCLUDED.md` | `fe66f6637a110733d3e28cb3d342e1962fee5e1ac9910fbc090e5cc71c9d0d8b` |
| `_provenance/inventory/groups/agent-conduct.md` | `48c42aadd0c41ac4c0d59843d3c356f53e5873748e9b05dd68cf9db6e7741ef8` |
| `_provenance/inventory/groups/authority-ownership.md` | `4cfd198ef7406b116eeab08cd18ea1b8a3abed9340c0e9b5b76dc6e027226264` |
| `_provenance/inventory/groups/change-propagation.md` | `521b52b114446d147f7038cb627560d8e3e5c09f15269d9f92bc76570079589c` |
| `_provenance/inventory/groups/freshness-live-truth.md` | `a1486459a3ea155fb619d956f4e8d10b4d5726fbe669250c6ea3efe85a7f95b2` |
| `_provenance/inventory/groups/interpretation-pitfalls.md` | `f30eb601b96ca29eab53c0be49dcb8b8b30d15d5b9baeee35b10b158fd9bbc56` |
| `_provenance/inventory/groups/provenance-records.md` | `3b9893b647c2b881b365d94c45aad96e0aa9b6e5601473a92412e5cf0ac8dadd` |
| `_provenance/inventory/groups/routing-doc-structure.md` | `9eeadbf057e7ff5fcb50f65324bce27e56313745775c8e30ca8e6d4bef638e24` |
| `_provenance/inventory/groups/structured-maps.md` | `5945d87d9fa1de6bdd82f86b1057d8db7828edd6f970cc20019bc9a4ecbdd6e3` |
| `_provenance/inventory/groups/verification-evidence.md` | `54bd24911c8797ddf051bafbc4180ba1e4b29f6253c907a73a5e272e90c257ca` |
| `_provenance/CHECKPOINT.md` | `7658869dad7e27e84d104c360ba82ca1e84406c72ddaa0519164ae69bfc9d803` |
| `_provenance/CONTRADICTION_REGISTER.md` | `5cdd3b2dc9502ea5b0f69532d8d14648c36fd3e42d66699c9411a83986f8ec8e` |
| `_provenance/synthesis-spec.md` | `40e0da88a5839d7180ee17852adcc125400ee9ba10d6c68718829ecf16c68eda` |

Post-write verification reproduced every hash in both tables exactly; no audited input changed.

## Method

1. Re-read the five portable files in full at the hashes above.
2. Re-read the authoritative inventory index, all nine full-record group files, `EXCLUDED.md`, `DISPOSITION.md`, the approved checkpoint, contradiction register, and synthesis contract.
3. Parsed all PID table rows and group headings, then compared the inventory, group-file, exclusion, and disposition sets mechanically.
4. Validated every disposition type against the PID's inventory class, every `where` target against the actual portable top-level headings, and every merge-stub target against an active canonical PID.
5. For each of the 125 active PIDs, compared the authoritative group statement, scope tier, activation model, recent-only and do-not-generalize qualifications, disposition strength and owner, and the actual portable substance. `merged-into-theme` and `adapted` were credited when the protected invariant survived at the recorded qualification; no one-to-one portable sentence was required.
6. For each excluded PID, searched for the excluded operational rule and separately allowed only the generic residue routed by `EXCLUDED.md`. For each merge stub, verified both the route and the canonical record's substantive carrier.

## Mechanical reconciliation

### Record and disposition census

| Check | Result |
|---|---:|
| Inventory table rows | 140 |
| Unique inventory PIDs | 140 |
| Full-record group headings | 140 |
| Unique group-heading PIDs | 140 |
| Inventory/group set delta | 0 |
| Active PIDs | 125 |
| Excluded PIDs | 8 |
| Merge stubs | 7 |
| Disposition rows | 140 |
| Unique disposition PIDs | 140 |
| Missing/extra/duplicate disposition rows | 0 / 0 / 0 |
| Invalid class-to-disposition combinations | 0 |
| Invalid or unresolved portable `where` targets | 0 |

The 125 active dispositions consist of 80 `carried`, 22 `adapted`, 22 `merged-into-theme`, and 1 reasoned `not-ported` record. The remaining rows are 8 `excluded` and 7 `merge stub`.

### Merge-stub routes

All seven stubs route to the same active canonical PID in both `PRINCIPLE_INVENTORY.md` and `DISPOSITION.md`:

| Stub | Canonical PID |
|---|---|
| `P-verification-evidence-06` | `P-change-propagation-08` |
| `P-structured-maps-01` | `P-change-propagation-04` |
| `P-freshness-live-truth-07` | `P-interpretation-pitfalls-03` |
| `P-routing-doc-structure-12` | `P-change-propagation-07` |
| `P-routing-doc-structure-16` | `P-provenance-records-08` |
| `P-routing-doc-structure-17` | `P-provenance-records-07` |
| `P-interpretation-pitfalls-08` | `P-provenance-records-10` |

### Exclusions and sanctioned residue

The eight excluded PIDs match exactly across `PRINCIPLE_INVENTORY.md`, `EXCLUDED.md`, and `DISPOSITION.md`: `P-verification-evidence-07`, `-08`, `-10`, `-16`, `-17`, and `P-agent-conduct-06`, `-07`, `-19`. None of their excluded operational rules is ported. The portable corpus contains only the sanctioned generic residue named in `_provenance/inventory/EXCLUDED.md:7-54`: canonical procedure routing, honest completion rather than status-only evidence, evidence integrity/disclosure, comparability and sustainable curation, narrow attributable work, protocol-retirement lessons, and reported degradation. No actionable exclusion leak was found.

## Actionable findings

### R4-FWD-01 — Major — P-authority-ownership-08 is placed behind a narrower, unrelated Mirrors activation signal

**Authoritative record and disposition:** `_provenance/inventory/groups/authority-ownership.md:153-166` activates the default-deny authority/labeling duty whenever generated, exported, ignored, or mirrored artifacts exist that agents might consult; reliance on governance material also requires corroborable history. `_provenance/inventory/DISPOSITION.md:26` marks the PID `carried` at `STRUCTURES.md § Mirrors And Derived Copies`, including source/refresh/status labeling and governance-history certification.

**Portable substance:** `portable/STRUCTURES.md:29` makes a section signal the existence condition for every child rule unless the child states an override. The Mirrors signal at `portable/STRUCTURES.md:203` fires only when content is actually consumed from a second location. The default-deny derivative rule and governance-artifact certification rule at `portable/STRUCTURES.md:209-210` state no earlier override.

**Mismatch:** A generated or ignored artifact may be consulted or relied on in its only location, and a governance artifact may be cited before any second consumption location exists. In those states the authoritative PID is active but its recorded portable owner is dormant. This is not merely merged wording: the existence condition has changed, while the disposition says comparable-strength carriage.

**Required correction:** Give the two bullets their own explicit existence conditions matching P-authority-ownership-08, or move the general default-deny and governance-certification duties to an always-reachable owner such as Owner Documents/Document Content Standards while leaving mirror direction and parity in Mirrors. Update the disposition owner if moved; retain the existing recent/early-audit qualification.

### R4-FWD-02 — Major — Four `carried` PIDs are silently delayed by their destination section's adoption signal

`portable/STRUCTURES.md:29` makes section-level signal inheritance normative. For the following PIDs, the authoritative record activates earlier than the destination section and the child rule contains no override:

| PID | Authoritative activation | Disposition | Portable delay |
|---|---|---|---|
| `P-routing-doc-structure-04` | Any operational document is authored; charter at birth (`_provenance/inventory/groups/routing-doc-structure.md:65-81`) | `carried`, Owner Documents (`_provenance/inventory/DISPOSITION.md:165`) | The full charter rule is at `portable/STRUCTURES.md:53`, behind the second-document/second-home signal at line 47. The first-document override at line 47 supplies purpose/audience and a maintenance contract, but not the PID's genre negations or use/avoid selection function. |
| `P-routing-doc-structure-02` | An agent enters any domain or multi-document pack (`_provenance/inventory/groups/routing-doc-structure.md:29-48`) | `carried`, Entry And Routing Layer (`_provenance/inventory/DISPOSITION.md:163`) | Task-routed order is at `portable/STRUCTURES.md:104`, behind the demonstrated-wrong-turn/repeated-question or second-entry signal at line 97. A multi-document pack can exist and be entered before either signal. START.md practices the rule only for this corpus, not every host domain pack. |
| `P-structured-maps-05` | A behavioral summary/operational document exists and is authored (`_provenance/inventory/groups/structured-maps.md:60-75`) | `carried`, Maps And Inventories (`_provenance/inventory/DISPOSITION.md:74`) | Grounding summaries in pointer maps is at `portable/STRUCTURES.md:132`, behind the actual-wrong-turn/recurring-migration/repeated-failure/governing-requirement signal at line 117. A behavioral summary can exist before any such event. |
| `P-provenance-records-09` | Work is deliberately parked or resumed (`_provenance/inventory/groups/provenance-records.md:134-146`) | `carried`, Provenance And Decision Records (`_provenance/inventory/DISPOSITION.md:112`) | Resume pointers are at `portable/STRUCTURES.md:190`, behind the rationale-loss/governing-requirement signal at line 179. Parking work does not itself necessarily satisfy that signal. |

**Mismatch:** These are not missing standalone sentences; the text exists. The trace defect is that a `carried` disposition promises the inventory's strength and activation, while section inheritance makes the duty dormant in states where the authoritative PID says it fires.

**Required correction:** For each row, either (a) state the PID's authoritative existence condition as an explicit child-rule override, or (b) deliberately keep the later portable gate but change the disposition to `adapted` (or `not-ported`) and record the activation narrowing and rationale. For P-routing-doc-structure-04, the cleanest substantive repair is to make the complete charter-at-birth contract part of the first-document override.

### R4-FWD-03 — Major — The carried recent-only subordination clause loses its mandatory qualification

**Authoritative qualification:** `_provenance/PRINCIPLE_INVENTORY.md:63-64` identifies the explicit “subordinate” wording in `P-routing-doc-structure-09` as a recent-synthesis-only sub-component. `_provenance/CHECKPOINT.md:37-39,64-68` requires recent-only content that ports to remain flaggable and carry its untested status. The full record repeats that caveat at `_provenance/inventory/groups/routing-doc-structure.md:151-166`. `_provenance/inventory/DISPOSITION.md:170` says the explicit subordination is carried as an analytic consequence.

**Portable substance:** `portable/STRUCTURES.md:56` requires frozen references to yield to the maintained tier on conflict, but gives this sub-clause no recent/less-field-tested label and no early-audit instruction. Nearby recent hypotheses elsewhere in the same file are explicitly labeled and scheduled for early audit (`portable/STRUCTURES.md:66,133,209,225`).

**Mismatch:** The outcome may be analytically defensible, but the approved evidence-strength qualification is part of the trace contract. The portable rule presents the recent-only strengthening with the same standing as primary-supported clauses.

**Required correction:** Either mark the explicit frozen-reference subordination clause as newer/less field-tested and require early audit, or remove that explicit strengthening and rely on the independently supported no-upkeep exemption plus the corpus's general current-evidence/owner authority rules. Update the disposition note to match the chosen treatment.

### R4-FWD-04 — Minor — P-change-propagation-02 is marked `carried` although checklist externalization was narrowed

**Authoritative record and disposition:** The rescoped statement requires the crossed-surface set to be externalized as a maintained checklist whenever a change crosses layers (`_provenance/inventory/groups/change-propagation.md:26-42`). `_provenance/inventory/DISPOSITION.md:56` marks it `carried` as externalized crossed-surface enumeration.

**Portable substance:** `portable/STRUCTURES.md:247` requires maintained externalization only after a multi-surface change has been missed once or a change class recurs. Before that, it requires ad hoc enumeration under the kernel.

**Mismatch:** The always-enumerate outcome survives, but the active record's maintained-externalization strength and activation do not. That may be a sound anti-process adaptation; it is not comparable-strength carriage.

**Required correction:** Change the disposition to `adapted` and state the recurrence/missed-change evidence gate, or restore the group record's externalization trigger in the portable rule. No standalone checklist prescription is required.

### R4-FWD-05 — Minor — P-agent-conduct-16's disposition still describes its demoted mechanism as mandatory

**Authoritative qualification:** The record's SUPPORTING scope line says the projection/payload machinery is engineering mechanism and only the no-shadow-authority invariant is in scope (`_provenance/inventory/groups/agent-conduct.md:270-284`). `_provenance/inventory/DISPOSITION.md:149` nevertheless says the merged theme carries “projections out, structured patches in, canonical whole never travels.”

**Portable substance:** `portable/PRINCIPLES.md:130-133` carries the protected semantic core and no-shadow-canonical outcomes. It correctly labels projections-out/changes-in as a conditional illustration at `portable/PRINCIPLES.md:135-139`, rather than a universal duty.

**Mismatch:** The portable substance honors the PID's scope qualification, but the trace row overstates it by describing the stripped mechanism as the carried rule.

**Required correction:** Rewrite the disposition note as an `adapted` outcome: no external representation becomes canonical; the protected core and gated ingress survive; narrow projections and structured patches are optional implementations. The portable text need not change.

## Severity accounting

| Severity | Count | Finding IDs |
|---|---:|---|
| Blocker | 0 | — |
| Major | 3 | R4-FWD-01, R4-FWD-02, R4-FWD-03 |
| Minor | 2 | R4-FWD-04, R4-FWD-05 |

Apart from these findings, the remaining active dispositions agree with the portable corpus at their recorded strength or explicitly documented adaptation/merge qualification. The inventory remains a traceability catalog; this audit does not require 125 standalone portable prescriptions.
