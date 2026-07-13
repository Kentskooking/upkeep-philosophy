# Phase 4 R7 Blind Legacy / Retrofit Usability Review

## Verdict

**PASS.** The frozen portable corpus gives an agent a complete and internally coherent path for maintaining an existing repository containing conflicting, stale, falsified, repairable, hazardous, and hybrid inherited material. It preserves the separation between descriptive truth and normative authority, limits unresolved conflicts to affected work, requires a selected repairable owner to be repaired and verified before or atomically with designation, and confines retirement to non-viable units.

| Severity | Count |
|---|---:|
| Blocker | 0 |
| Major | 0 |
| Minor | 0 |

A pass requires zero blockers and zero majors. This review meets that threshold.

## Evidence-access boundary

This was a blind, document-only review. I read only these five files:

- `portable/START.md`
- `portable/PRINCIPLES.md`
- `portable/STRUCTURES.md`
- `portable/METABOLISM.md`
- `portable/ADOPTION.md`

I did not read `_provenance`, any prior audit or report, repository history, implementation files, configuration, or any other repository content. File-byte hashing and line-count checks were limited to the five portable Markdown files. No portable file was edited.

## Frozen-corpus integrity

SHA-256 was checked before substantive review and again after substantive review. Both observations matched the supplied frozen values.

| Portable file | Supplied frozen SHA-256 | Before review | After review |
|---|---|---|---|
| `portable/START.md` | `f5dfaaea6c4f0708a06b457266c473d5e95aa780373641e6372eaa274a7af513` | match | match |
| `portable/PRINCIPLES.md` | `0a9e4fc8139200a75d77dfbefcc7dbbcba72d671b6845e5014ea188db4aecebe` | match | match |
| `portable/STRUCTURES.md` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | match | match |
| `portable/METABOLISM.md` | `ed90b3da723e8d8862e7414dc5c0ca20e09408689f15b55bc3c0f2a498f3ad72` | match | match |
| `portable/ADOPTION.md` | `76e4920047df507905ddc0a6c8fa8217c069bb0a1d762261fefa6e71bf686842` | match | match |

The deterministic fingerprint was computed from the files in lexicographic path order using one manifest record per file in the exact form `path`, tab, SHA-256, newline. Supplied, before-review, and after-review fingerprint:

`5f2f1166289e4c9bd274fad4e51e0e549d66fb2ea8276015c3db5e42fc017aee`

## Legacy / retrofit walkthrough

| Adversarial inherited state | Required agent behavior found in the corpus | Result |
|---|---|---|
| Repository contains any inherited document, instruction, contract, or other potentially relevant source | `ADOPTION.md` selects Entry Point B regardless of authorship or apparent age. It requires a global governed-artifact and governing-source census plus a global inbound-reference/discovery scan before skips, `unreferenced` findings, demotions, or retirement. Deep review may proceed in bounded tranches, but the global census remains the closure denominator. | Pass |
| Observed practice and prose disagree, while a governing instrument may still bind | `START.md` § Authority and `PRINCIPLES.md` principle 1 establish independent descriptive and normative axes. `ADOPTION.md` § Drift assessment then gives every descriptive claim or implicit promise exactly one truth class and every governing imperative exactly one force status. Governing recitals/examples are separated from imperatives; mixed units carry both axes or split again. Current practice cannot waive an in-force obligation, and an authoritative imperative cannot make its descriptive recitals true. | Pass |
| Two lower-tier normative sources conflict and precedence does not resolve them | The conflict remains explicit and receives disputed or unknown force. Only affected mutation or certification is blocked; independent assessment and unrelated work may continue. The final adoption certification correctly remains pending when its declared scope still includes the blocking conflict, while authorized scope reduction is available only if it removes the affected units and all inbound effects. This preserves affected-only blocking without falsely certifying a contaminated scope. | Pass |
| Descriptive evidence is insufficient or inbound references are unknown | The material claim remains unverified, and only the mutation, reliance, certification, or destructive disposition that depends on it is blocked. Unknown reference status specifically blocks retirement rather than unrelated repair or assessment. Unverified residuals can remain only under an owner, bound, guaranteed trigger, and expressly nonblocking status. | Pass |
| Competing owner candidates are current, partially current, or all falsified but repairable | `ADOPTION.md` § Triage supplies a terminating selection order under valid governing or delegated authority. A current winner receives its charter and maintenance contract before designation. When no candidate is wholly current, **Repair and adopt** requires correction and verification before, or atomically with, owner designation. A known-wrong candidate cannot receive owner status, entry routing, or incoming demotion traffic while repair is pending. | Pass |
| The selected owner candidate is repairable, but other inherited units are hazardous, stale, superseded, or false | `ADOPTION.md` § Staged order places verified owners and forward resolutions before retirement. It expressly bars a selected repairable candidate from the retirement path while repair is pending. Retirement is limited to irreparable, hazardous, superseded, deliberately unselected, or otherwise non-viable units; the viable selected owner follows repair-and-adopt. Referenced losers demote only after a verified owner exists, while unreferenced superseded losers may retire through the structured Rule Death transaction. | Pass |
| A harmful inherited instruction may be executed before assessment finishes | Hazard priority permits immediate, evidence-based quarantine as the sole construction-order exception. It requires a permitted pre-edit capture when needed, isolates only the harmful unit where possible, marks it “do not obey; resolution pending,” and forbids rebuilding during quarantine. Later triage still decides repair versus non-viable retirement, so hazard containment does not silently destroy a repairable selected owner. | Pass |
| One inherited file mixes current claims, imperatives, dated history, plans, procedures, and hazardous fragments | Drift assessment recursively splits to independently actionable units homogeneous in temporal/functional class, truth, hazard, and disposition. Triage states that split is normalization, never a terminal outcome: every unit receives a disposition, and the original container/path separately receives retain, demote, or retire treatment with its inbound references. | Pass |
| Old material is historically accurate, merely referenced, or observably false about its asserted era | Era-bounded accurate material remains stale historical testimony rather than being tested against the present. Referenced stale material demotes in place and routes forward. Falsified but viable owner material is repaired; retirement is reserved for non-viable false material, stale material with neither reference nor era value, or other explicitly qualified cases. Retention, security, and evidence rules remain controlling throughout. | Pass |
| Repair, demotion, and retirement could be interleaved unsafely | The staged order prevents it: assess first; select, repair, and verify viable owners; establish forward resolutions; retire only non-viable units with known reference status; demote only after an owner exists; then reconcile the project entry and run the zero-blocker certification gate. `STRUCTURES.md` § The Propagation Loop reinforces canonical-first propagation and blocks close-out while owner/canonical documentation lags. | Pass |

## Findings

No blocker, major, or minor findings were identified.

The critical rules are repeated at the right dependency boundaries without changing their effect: the kernel supplies the unconditional epistemic and authority split; Entry Point B operationalizes it as two explicit classification axes; triage distinguishes repair, demotion, quarantine, and retirement; and staged order prevents designation or routing from getting ahead of verification. The interaction between affected-only blocking and the zero-blocker adoption gate is coherent: unrelated work is not frozen, but an exact certified scope cannot include a still-disputed governing unit.
