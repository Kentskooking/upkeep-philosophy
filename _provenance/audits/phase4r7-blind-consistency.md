# Phase 4 R7 Blind Internal-Consistency Review

## Verdict

**FAIL**

| Severity | Count |
|---|---:|
| Blocker | 0 |
| Major | 1 |
| Minor | 3 |

The pass rule is zero blockers and zero majors. The one major finding makes this review a fail.

## Blind evidence boundary

This was a fresh, blind review of only these frozen portable sources:

- `portable/START.md`
- `portable/PRINCIPLES.md`
- `portable/STRUCTURES.md`
- `portable/METABOLISM.md`
- `portable/ADOPTION.md`

No `_provenance` content, prior audit or review report, repository history, issue history, non-portable project file, or external source was read. The review therefore tests only internal definitions, authority and truth semantics, activation and lifecycle reachability, ownership, routing, cross-references, and completion/certification logic. It does not validate the corpus against outside law, host policy, or field performance. No portable file was edited.

Severity meanings used here:

- **Blocker:** no coherent adoption, authority, or completion path remains for the corpus as a whole.
- **Major:** a contradiction or unreachable branch can change whether a material duty, authority boundary, or gate applies.
- **Minor:** a localized ownership, routing, or indexing inconsistency whose controlling rule remains recoverable from nearby or higher-authority text.

## Frozen-corpus fingerprints

The individual SHA-256 values matched the supplied baseline both before and after review.

| Portable file | Before | After | Result |
|---|---|---|---|
| `portable/START.md` | `f5dfaaea6c4f0708a06b457266c473d5e95aa780373641e6372eaa274a7af513` | `f5dfaaea6c4f0708a06b457266c473d5e95aa780373641e6372eaa274a7af513` | unchanged / matches |
| `portable/PRINCIPLES.md` | `0a9e4fc8139200a75d77dfbefcc7dbbcba72d671b6845e5014ea188db4aecebe` | `0a9e4fc8139200a75d77dfbefcc7dbbcba72d671b6845e5014ea188db4aecebe` | unchanged / matches |
| `portable/STRUCTURES.md` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | unchanged / matches |
| `portable/METABOLISM.md` | `ed90b3da723e8d8862e7414dc5c0ca20e09408689f15b55bc3c0f2a498f3ad72` | `ed90b3da723e8d8862e7414dc5c0ca20e09408689f15b55bc3c0f2a498f3ad72` | unchanged / matches |
| `portable/ADOPTION.md` | `76e4920047df507905ddc0a6c8fa8217c069bb0a1d762261fefa6e71bf686842` | `76e4920047df507905ddc0a6c8fa8217c069bb0a1d762261fefa6e71bf686842` | unchanged / matches |

The deterministic combined fingerprint was computed from the five relative paths in bytewise lexicographic order, with one `path<TAB>sha256<LF>` record per file, then SHA-256 over that manifest.

- Before: `5f2f1166289e4c9bd274fad4e51e0e549d66fb2ea8276015c3db5e42fc017aee`
- After: `5f2f1166289e4c9bd274fad4e51e0e549d66fb2ea8276015c3db5e42fc017aee`
- Result: unchanged and matches the supplied combined fingerprint.

## Findings

### R7-MAJ-01 — The high-stakes solo review-independence branch is unreachable

**Locations:** `PRINCIPLES.md` § The Conduct Envelope, especially § Delegated-Work Auditing; `STRUCTURES.md` § How Structures Earn Their Existence.

The Conduct Envelope says an envelope rule's existence condition controls whether it is in force and a duty trigger fires only once it is in force. Delegated-Work Auditing then establishes the containing existence condition as delegated work and explicitly says it is dormant in strictly solo, single-session work. Inside that dormant scope, **Choose review independence by declared risk** sets its duty trigger to “work is delegated or crosses the host's high-stakes threshold” and discusses a bounded exception for legitimate sole-operator contexts.

The `high-stakes` arm cannot activate the rule for solo work: it is a duty trigger, not an explicit earlier existence override, and the enclosing section has already made the rule dormant. Within delegated work, the `work is delegated` arm is already true, so the `or crosses ... high-stakes` arm adds no reachable state. The sole-operator exception text confirms an intended state that the stated activation model cannot enter.

**Consequence:** a strictly solo high-stakes certification can bypass the required recorded decision about review independence and the required bounded exception/compensating controls. Kernel review still applies, but this distinct risk-selected independence duty does not.

**Required repair:** give this rule an explicit independent existence condition covering `delegated work OR work crossing the declared high-stakes threshold, including solo work`, or move it to a separate envelope subsection with that scope. Keep the other delegated-report rules under their narrower delegated-only condition. Add a START route if high-stakes solo certification is meant to be directly discoverable.

### R7-MIN-01 — The reading rule has no exception for the corpus-wide audit required by self-application

**Locations:** `START.md` § Reading Order; `METABOLISM.md` § Self-Application.

START categorically says not to load all five files. Self-Application directs maintainers to audit these five files, and a cross-file consistency, ownership, or route audit can require comparing all five. Dependency-order and stop-when-answered language does not supply an exception when the answer itself depends on the complete set.

**Consequence:** ordinary task routing is clear, but corpus-wide consistency review has no fully compliant reading path under the corpus's own entry rule.

**Required repair:** scope the prohibition to ordinary task-directed use and explicitly permit the complete set for a declared corpus-wide adoption-integrity, route-integrity, or self-application audit.

### R7-MIN-02 — A general audit-output rule claims a delegated-only content owner

**Locations:** `METABOLISM.md` § Rule Audit, A8; `PRINCIPLES.md` § The Conduct Envelope, Delegated-Work Auditing.

A8 applies whenever audit or evidence-generating output will be retained or used for a decision, including solo work. It says its content rule is owned by the Conduct Envelope rule **Delegated outputs carry structured provenance**. That alleged owner is inside Delegated-Work Auditing, whose existence condition makes it dormant for solo work.

**Consequence:** A8 and B6 still impose enough local duties to prevent an operational hole, but the cross-file ownership claim is false for non-delegated audit output and gives the wrong maintenance destination for the general rule.

**Required repair:** either make a general evidence-output content rule live outside Delegated-Work Auditing and route A8 there, or state that A8 owns the solo case while the envelope adds fields only for delegated outputs. The unconditional epistemic-status and evidence rules in the kernel are also a valid general route.

### R7-MIN-03 — The Propagation Loop watch-for quotation drops the adoption prerequisite

**Locations:** `ADOPTION.md` § Entry Point A: Greenfield, Watch-for table; `STRUCTURES.md` § The Propagation Loop.

The watch-for table says its signal column quotes each owning eligibility signal without changing meaning. Its Propagation Loop row reads: “The first maintained host artifact exists; each step then fires on its own duty trigger.” The owner instead says: “The first maintained host artifact exists ... **After the contract is adopted**, each step fires on its own duty trigger.” The table removes that adoption clause and grammatically joins eligibility directly to duty firing.

The paragraph immediately above the table correctly preserves the separate adoption gate, and STRUCTURES is declared the only definition, so the controlling rule is recoverable.

**Consequence:** a quick-path reader can read the index as automatic activation on eligibility, contrary to the corpus's two-stage eligibility/adoption model.

**Required repair:** restore “after the contract is adopted” in the row, or quote only the eligibility sentence and leave post-adoption firing out of the signal column.

## Consistency checks with no additional finding

| Check | Result |
|---|---|
| Definitions and role vocabulary | `owner`, `steward`, `reviewer`, `maintained`, `structure`, `cross-cutting contract`, `history mechanism`, and `certification event` remain usable across the five files. |
| Descriptive truth versus normative authority | The axes remain separate in START, the kernel, structure contracts, existing-project assessment, and certification semantics. Verification never grants authority; certification never makes a description true. |
| Two-stage eligibility and adoption | STRUCTURES consistently owns exact signals and the adoption gate; ADOPTION normally indexes rather than redefines them. Earlier overrides and the seed/corpus bootstrap are expressly named. R7-MIN-03 is the sole index defect found. |
| Activation, existence, and duty triggers | Artifact constitutions activate after adoption; explicitly earlier/narrower rules identify their own conditions; envelope and lifecycle rules otherwise separate existence from firing events. R7-MAJ-01 is the sole material unreachable activation branch found. |
| Repair, demotion, and retirement ordering | Viable false owners route to repair before or atomically with designation; non-viable units route to structured retirement; referenced units retain a neutralized absorber or demote after a verified forward resolution. Unknown reference status blocks destructive disposition. |
| Cross-file ownership | START owns routes/self-maintenance, PRINCIPLES conduct, STRUCTURES artifact constitutions, METABOLISM lifecycle, and ADOPTION one-time sequencing. R7-MIN-02 is the sole ownership mismatch found. |
| Section references and routing targets | Every explicit `FILE.md § Section` target reviewed resolves to an existing named section. The ADOPTION watch-for table covers the nine catalog owners one-for-one. |
| Completion and certification | Capture/revision remains distinct from review/certification; certification binds an exact identified state without asserting descriptive truth; blocking owner/canonical drift remains blocking; Entry Point B requires zero unresolved blockers or an authorized scope reduction removing all inbound effects. |

## Finding inventory completeness

The four findings above are the complete finding set from this blind pass: **0 blockers, 1 major, 3 minors**. No advisory or uncounted concern is being withheld from the totals.
