# Phase 4 R12 Blind Greenfield Usability Audit

## Verdict

**Conditional pass, not a clean pass.** The five-file corpus supports a safe Entry Point A transaction and a terminating steady-state workflow without a blocker. Its epistemic/normative split, scoped blocking, read-only verification posture, evidence-gated structure adoption, seed fallback, and rule-death paths are unusually explicit. One major steady-state usability defect remains: a later agent has no required, canonical current lookup for which conditional structures and cross-cutting contracts are actually active in its scope. Four bounded ambiguities are recorded as minors.

Severity count:

- **Blockers:** 0
- **Majors:** 1
- **Minors:** 4, all enumerated below

Severity meanings used here: a blocker prevents a safe terminating adoption path; a major can cause a materially wrong applicability, authority, or routing decision in ordinary agent-repository use; a minor is bounded and has compensating language elsewhere in the corpus, but still requires inference that the primary audience should not have to supply.

## Audit contract and evidence limits

- **Audit mode:** fresh, blind, greenfield usability audit; simulated Entry Point A followed by later steady-state task operation.
- **Primary target:** repositories maintained or operated by agents.
- **Read scope:** only the current contents of `portable/START.md`, `portable/PRINCIPLES.md`, `portable/STRUCTURES.md`, `portable/METABOLISM.md`, and `portable/ADOPTION.md`.
- **Excluded:** `_provenance`, repository history, prior reports, and host-project evidence outside the five portable files.
- **Write scope:** this audit file only.
- **Verification depth:** complete read of all five files; direct heading/route resolution; execution-tabletop of authorization, installation, seed use, discovery, certification, first-document activation, steady-state routing, propagation fallback, audit, demotion, and retirement.
- **Limit:** this is a corpus-internal usability and consistency audit, not evidence that any particular host has correctly bound authority, thresholds, controls, roles, retention, or certification semantics.
- **Production/certification status:** produced by the delegated R12 audit pass; no corpus certification or approval was made. No portable baseline was intentionally edited, staged, or committed.

## Fingerprint — pre-audit

Hashes were independently recomputed before reading. The combined digest uses bytewise path order and exact records `<path>\t<sha>\n`.

| Path | SHA-256 |
|---|---|
| `portable/ADOPTION.md` | `649e64f11f20d70108f6cf0adca7fb0e8123a309000decadbab077c74e904297` |
| `portable/METABOLISM.md` | `180ffb06b58338cd4ac1f73d061e9a703e482e022a682de6900db6d8592e2b08` |
| `portable/PRINCIPLES.md` | `afb9612c1f4b4e527050a55642844c4e51719a530149878c56ffb2db8a176c3f` |
| `portable/START.md` | `83f7ac5ee6f3708a4cf80d0510d0597afcf2f237bd7dcf96bfe274b1872c020c` |
| `portable/STRUCTURES.md` | `eca078119669edbeff59e3b6d7c0335a82cea6f4e95601c5a9d4c1da2981f55f` |

**Combined:** `7695c4619e271143b9779000b522392bbc34aa1675049509084ce3f6ddc74449` — matches the supplied expectation.

## Simulated Entry Point A

The happy path is executable:

1. An authorized operator declares a genuinely greenfield scope and selects the corpus.
2. The kernel binds immediately; unavailable descriptive evidence stays unverified and unavailable governing authority blocks only the affected act.
3. The operator declares the host contract and establishes the pending seed channel with retention, ownership, review, and graduation semantics.
4. The five files are placed as one set, minimal discovery is wired, a no-prior-knowledge check reaches the corpus and seed, and the exact reviewed installation state is submitted to the host certification boundary.
5. The entry either closes with every completion-gate field satisfied or remains explicitly pending. There is no unsafe “mostly installed” success state.
6. The first ordinary maintained host document takes the single-document contract and temporal-segregation override; fired catalog signals receive separate recorded gate decisions rather than automatic structure adoption.

The failure branches also terminate safely: unresolved authority, discovery, review, or a blocking predicate leaves adoption pending; a structure signal establishes eligibility but not adoption; an unresolved value/risk comparison escalates and leaves the structure dormant; absence of the full provenance system routes mandated records to the seed; absence of automation retains a disclosed manual or independent-certification path.

## Simulated steady state

A later task can enter through the project discovery channel and START.md, load the constitutional kernel, and route by task rather than reading the whole corpus. Current descriptive claims resolve through evidence, normative force through governing authority, optional capabilities have declared absent-state fallbacks, and mutations remain task-scoped. A documented change closes through the adopted Propagation Loop when active, or through constitutional narrow repair, honest close-out, and the recorded local response when it is not. Drift routes to audit; supersession routes through demotion when references remain and through the structured D2 transaction when retirement is due. Tie-breaking in existing-project owner selection and explicit unresolved/blocking end states prevent invented authority.

The material usability failure is deciding which of those conditional branches is in force after entry. See MAJ-1.

## Blockers

**None.** Every tested absence that could make action unsafe has a pending, unverified, dormant, advisory, evidence-only, or explicitly blocked terminal state. No tested branch required fabrication, destructive guessing, or infinite retry.

## Majors

### MAJ-1 — Steady-state applicability has no required canonical current lookup

**Evidence.** START.md deliberately tells a task-directed agent not to load all five files, and several task rows branch on phrases such as “if the loop is adopted.” STRUCTURES.md makes the distinction essential: a fired signal creates eligibility only, and an attached constitution is dormant until a recorded adoption decision activates it. ADOPTION.md records gate decisions in the active seed channel and later moves records through a provenance cutover. Yet the corpus never requires the project entry, adoption record, or another named current owner to expose one maintained applicability relation that answers, for the arriving agent and its scope, whether each conditional structure/cross-cutting contract is `adopted`, `dormant/not selected`, `pending`, or `retiring`, and where its active host contract lives.

A dated provenance decision cannot safely be the implicit answer: by this corpus's own temporal-segregation rule, history explains but does not define current state. Individual activation and retirement records are reconstructable evidence, but reconstruction is the archaeology that task-routed entry is intended to avoid.

**Impact.** A fresh steady-state agent can enforce an unearned structure, skip an adopted completion gate, or load the wrong historical decision even while following START.md. This threatens the central eligibility-versus-adoption distinction in the primary operating environment.

**Required correction.** Without requiring a new file, require one host-routed current applicability relation for every adopted scope. It should name each conditional contract's current status, scope, current owner/home, effective certified state or governing event, and pending/retirement disposition. Rationale can remain in dated records. Adoption, scope change, supersession, and retirement must update the current relation atomically with their transition.

**Acceptance test.** From the normal point of need, a cold agent can determine in one deterministic route whether the Propagation Loop, Document Content Standards, Owner Documents topology, and any other relevant catalog contract apply to its exact scope, without reconstructing dated history or treating the portable text's mere presence as activation.

## Minors

### MIN-1 — The first-host-document discovery cutover is grammatically under-specified

START.md requires cold discovery to reach the surviving project entry and then START.md. Entry Point A initially wires the landing surface directly to START.md and the pending seed, which is sensible before a host owner exists. When the first maintained host document appears, ADOPTION.md says that it becomes the project entry and to “replace the provisional seed pointer with a route from it,” but it does not state the complete post-cutover graph: landing surface → project entry → START.md and seed. The greenfield completion language retests reachability of START.md and the seed, not explicitly the new project entry in that order.

The global discoverability invariant should catch a bad implementation, so this is not a major. Make the cutover relation and cold-start trace explicit, and include any changed landing/project-entry artifacts in the reviewed transition set.

### MIN-2 — The seed record's place in the exact certification boundary is ambiguous

Entry Point A asks the pending seed to identify the complete reviewed set and adoption event, then says certification changes the seed record's adoption status. It does not explicitly say whether the seed revision is inside the exact certified set, whether status is derived from an external certification event without mutating the reviewed revision, or whether the host must support an atomic certify-and-status transition. If the status field is edited after review, exact-state identity can drift; if the seed is outside the boundary, later reliance on its role/threshold/adoption fields needs an explicit governing basis.

The required host mapping of capture, review, and certification can resolve this, so the gap is bounded. State one outcome-level rule: bind the relied-upon seed/adoption record revision to the certification event, derive status without an unreviewed in-place mutation, and identify which exact artifacts the event certifies.

### MIN-3 — “Corpus steward and fallback” does not define fallback activation

The greenfield host contract requires a corpus steward and fallback, but no adjacent requirement names the fallback's activation condition, delegated authority and limits, handoff evidence, or handback trigger. A named fallback without those fields may still be unable to discharge a due self-maintenance or audit duty when the primary steward is unavailable.

Require the fallback binding to state when it takes over, which duties and authority transfer, how current state is obtained, and when custody returns or escalates.

### MIN-4 — “Authorization unavailable” blurs transaction authority and final certification authority

The seed contract and START.md correctly premise kernel activation on selection for an authorized adoption transaction. Entry Point A later says that if “authorization” is unavailable, adoption remains pending but the kernel still governs. The most coherent reading is that initial authority to run the transaction exists while final certification authorization is unavailable; the unqualified word can also be read as no valid adoption delegation existing at all.

Clarify this as “final certification authorization” (or separately name initial transaction authority and certification authority). The corpus should not appear to confer normative force on itself when no legitimate authority selected it.

## Requested-dimension results

| Dimension | Result | Basis |
|---|---|---|
| Adoption | Pass with MAJ-1 | Exact Entry A gate, pending state, separate signal/adoption decisions, and first-document overrides are explicit; current applicability after entry is not. |
| Overrides | Pass | Higher governing mandates, more-specific structure rules, explicit earlier/narrower conditions, project-owned policy, and kernel-amendment handling have declared precedence. |
| Fallbacks | Pass with MIN-3 | Seed, manual assurance, sanctioned substitute evidence, bounded independence exception, evidence-only ingress, no-successor retirement, and optional-external absent states are present; steward fallback activation is incomplete. |
| Cutovers | Pass with MIN-1 and MIN-2 | Seed-to-provenance, demotion-to-retirement, mirror custody, and host-policy supersession are guarded; first-document discovery and seed certification edges need sharper identity. |
| Truth / authority | Pass with MIN-4 | Descriptive evidence and normative authority are consistently separate; conflicts block only affected action; initial versus final authorization wording needs tightening. |
| Scope | Pass | Adoption scopes, task mode, gap recording, tranche bounds, delegated contracts, and governing-authority scope reduction are explicit and non-expansive. |
| Safety | Pass | Verification defaults read-only; perturbation, spend, disclosure, historical mutation, hazardous ingress, and destructive retirement are consent/reference/retention gated. |
| Routes | Pass with MAJ-1 and MIN-1 | All explicit portable section routes resolved; host discovery and steady-state applicability routing have the noted gaps. |
| Rationale | Pass | Rules name failures/invariants; adoption and decline decisions preserve evidence and gate rationale; history routes forward to current owners. |
| Termination | Pass | Pending/blocking states, tie escalation, smallest-local-response decisions, scoped certification gates, D1/D2, and retirement triggers provide terminal outcomes. |

## Route and consistency observations

- Every explicit cross-file section route inspected resolves to an existing named section in the five-file set.
- The watch-for table covers the catalog owners and correctly distinguishes the first-document/temporal earlier overrides from full structure adoption.
- No truth/authority inversion was found: certification grants host-defined normative standing but never makes descriptive claims true; evidence can falsify prose but cannot create permission.
- No silent destructive fallback was found. Unknown reference status, disputed force, unavailable evidence, and unsafe verification all block only the dependent act.
- No ordinary drift-ledger path can silently retire a kernel rule; deliberate constitutional authority and D2 remain required.

## Fingerprint — post-audit

The five portable sources were recomputed after this report was written. Every per-file hash remains identical to the pre-audit table. The bytewise combined digest is still `7695c4619e271143b9779000b522392bbc34aa1675049509084ce3f6ddc74449`, matching the supplied expectation. **Portable baseline changed: no.**

## Handoff status

- **Confidence:** high for internal textual consistency and simulated usability within the declared five-file scope.
- **Evidence basis:** the exact pre-audit five-file state identified above and complete direct reads.
- **Unrun validations:** no real host adoption, external authority resolution, live discovery-channel test, certification transaction, or retention-system exercise was authorized or attempted. These limits do not block this textual audit, but they limit reliance to corpus design rather than host implementation.
- **Certification:** none.
- **Baseline change:** none intended; final source fingerprints are recorded below after recomputation.
