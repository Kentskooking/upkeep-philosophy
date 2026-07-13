# Phase 4 R15 backward traceability audit

- **Audit date:** 2026-07-13
- **Direction:** portable normative claim -> sanctioned ancestry
- **Audited portable identity:** `6c8c9b62b19127e4cdcdd2ae430132197b8d06dded7bd9fbab742a8e959125d2`
- **Disposition identity:** `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836`
- **Phase 4 approval-addendum identity:** `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64`
- **Verdict:** **PASS**
- **Findings:** **0 blockers / 0 majors / 0 minors**

Every normative claim in the five-file R15 candidate resolves to at least one of: an active inventory PID at the scope recorded in `inventory/DISPOSITION.md`; an approved contradiction resolution or the approved checkpoint architecture; or a decision in the dated `PHASE4_APPROVAL_ADDENDUM.md`. No portable claim revives an exclusion or the one active `not-ported` record, and no claim is stronger than its controlling ancestry without carrying the inventory's required limitation or early-audit status.

## Method and authority

I read all 912 lines of the current five-file portable set and treated an imperative, invariant, gate, status rule, required field, duty trigger, prohibition, lifecycle step, or normative precedence statement as a claim. Repeated clauses with the same owner were grouped only after their ancestry had been checked individually.

The evidence path was:

1. Recompute the portable, disposition, and approval-addendum identities before reading.
2. Trace direct portable owners through all 140 current disposition rows: 124 active mapped rows, one active `not-ported` row, eight exclusions, and seven merge stubs.
3. Verify every cited disposition target against the current H2 headings rather than trusting the ledger's assertion that the names once existed.
4. For claims that operationalize the corpus rather than own a unique PID, trace the claim through the approved five-file responsibilities, activation architecture, assigned contradiction resolutions, and the relevant inventory owners.
5. Read the contradiction register directly and check its resolved portable rule or its deliberate non-port of local detail.
6. Test the eight excluded doctrines and the active not-ported doctrine semantically and with distinctive-phrase searches against all five portable files.
7. Recompute the controlled identities after this report was created and check this report for trailing whitespace.

Prior audit verdicts were not accepted as evidence. The current portable text, current inventory/disposition records, current contradiction register, approved checkpoint/specification, exclusion roster, and dated approval addendum supplied the proof.

The addendum is the sole approval ancestry for the following three R15 policies:

- item 1: a signal establishes eligibility, while adoption requires a governing mandate or a recorded protection/risk/full-upkeep comparison;
- item 2: descriptive truth and normative authority are separate axes, neither implying the other;
- item 3: the primary mission and success target is repositories maintained or operated by agents, with cheap non-distorting compatibility elsewhere only a benefit.

Checkpoint amendment 3 is used below only for the activation taxonomy and CR-19. It is not used as ancestry for two-stage adoption, the truth/authority split, or primary scope.

## Disposition census and exact target check

The current disposition has exactly 140 unique PID rows:

| Disposition | Count |
|---|---:|
| carried | 73 |
| adapted | 32 |
| merged-into-theme | 19 |
| not-ported | 1 |
| excluded | 8 |
| merge stub | 7 |
| **Total** | **140** |

All 124 active, ported rows resolve to one of the 15 current top-level targets below. Mechanical comparison against the current H2 headings found **0 malformed or missing targets**. Brace notation abbreviates only the numeric suffix of the fully written PID prefix.

| Exact portable target | Rows | PID ancestry |
|---|---:|---|
| `PRINCIPLES.md § The Constitutional Kernel` | 14 | `P-authority-ownership-01`; `P-verification-evidence-{01,02,03,04,09}`; `P-change-propagation-{07,08}`; `P-agent-conduct-{01,02,03,12,15,23}` |
| `PRINCIPLES.md § The Conduct Envelope` | 16 | `P-authority-ownership-07`; `P-verification-evidence-13`; `P-agent-conduct-{04,05,08,09,10,11,13,14,16,17,18,20,21}`; `P-routing-doc-structure-11` |
| `STRUCTURES.md § Owner Documents` | 15 | `P-authority-ownership-{02,03,06}`; `P-verification-evidence-{12,14}`; `P-routing-doc-structure-{04,05,06,07,08,09,10,13,14,15}` |
| `STRUCTURES.md § Document Content Standards` | 9 | `P-interpretation-pitfalls-{01,02,03,04,05,06,09,15}`; `P-provenance-records-08` |
| `STRUCTURES.md § Entry And Routing Layer` | 4 | `P-authority-ownership-05`; `P-routing-doc-structure-{01,02,03}` |
| `STRUCTURES.md § Maps And Inventories` | 21 | `P-structured-maps-{02,03,04,05,06,07,08,09,10,11,12,13,14,15,16}`; `P-interpretation-pitfalls-{07,10,11,12,13,14}` |
| `STRUCTURES.md § Freshness Machinery` | 7 | `P-freshness-live-truth-{01,02,03,04,05,06,08}` |
| `STRUCTURES.md § Provenance And Decision Records` | 11 | `P-provenance-records-{01,02,03,04,05,06,07,09,11,17,18}` |
| `STRUCTURES.md § Mirrors And Derived Copies` | 2 | `P-authority-ownership-{04,08}` |
| `STRUCTURES.md § Executable Guards` | 2 | `P-verification-evidence-{05,15}` |
| `STRUCTURES.md § The Propagation Loop` | 7 | `P-change-propagation-{01,02,03,04,05,06,09}` |
| `METABOLISM.md § Rule Birth` | 3 | `P-provenance-records-{13,14,23}` |
| `METABOLISM.md § Rule Audit` | 5 | `P-change-propagation-10`; `P-verification-evidence-11`; `P-provenance-records-{12,24,25}` |
| `METABOLISM.md § Rule Death` | 6 | `P-agent-conduct-22`; `P-provenance-records-{10,19,20,21,22}` |
| `METABOLISM.md § When Not To Add Process` | 2 | `P-provenance-records-{15,16}` |
| **Total** | **124** | **Every active ported PID exactly once** |

`START.md` and `ADOPTION.md` intentionally own no unique PID disposition. That is not a coverage hole: the checkpoint assigns START the corpus entry/authority/self-maintenance role and assigns ADOPTION the one-time greenfield/retrofit operational path. Their claims are checked separately below. The same is true of charters, `STRUCTURES.md § How Structures Earn Their Existence`, and `METABOLISM.md § Self-Application`: those sections instantiate the approved architecture and point to, rather than duplicate, the substantive owners.

## Backward coverage by portable file

### `START.md`

| Claim family | Sanctioned ancestry | Result |
|---|---|---|
| Charter, narrow role, sibling non-overlap, task-routed entry | Approved START responsibility; `P-routing-doc-structure-{01,02,03,04,05}` and `P-authority-ownership-05` | traced |
| Primary operating environment and compatibility posture | Addendum item 3 only | traced |
| Descriptive/normative vocabulary and independent authority axes | Addendum item 2; the narrowed descriptive-evidence residue of `P-authority-ownership-01`; certification distinctions from `P-agent-conduct-03` | traced |
| History capture versus certification, exact reviewed state, immutable certified event | `P-agent-conduct-{03,05}`; `P-authority-ownership-08`; `P-provenance-records-{01,02,03,04,18}` | traced |
| Current applicability relation, exact catalog states, separate earlier/narrower clauses, pending shells, and verified cutovers | Approved START “what applies today” and STRUCTURES activation responsibilities; checkpoint amendment 3/CR-19 only for existence-condition versus duty-trigger taxonomy; addendum item 1 for eligibility/adoption separation; `P-authority-ownership-{02,03,05}`, `P-routing-doc-structure-{01,03,09}`, `P-change-propagation-08`, and `P-provenance-records-{01,02}` | traced |
| Authority section and transaction-scoped selection versus certified standing | Addendum items 1 and 2; `P-agent-conduct-03`; `P-authority-ownership-08` | traced |
| Reading order and task triage | Approved START responsibility; `P-routing-doc-structure-{02,03}`; all destination rules resolve to current owning sections in the 124-row ledger | traced |
| Living corpus, atomic five-file amendments, demotion, narrow growth, routes, discoverability, applicability maintenance, and stamp semantics | Approved corpus self-maintenance responsibility; `P-authority-ownership-{02,03,05,08}`, `P-routing-doc-structure-{01,03,04,05,09}`, `P-change-propagation-{01,03,04,08,10}`, `P-freshness-live-truth-05`, CR-03, CR-05, and CR-08 | traced |

### `PRINCIPLES.md`

The constitutional kernel's twelve displayed principles resolve through the 14 direct owners in the target ledger. Kernel principle 1's final two-axis form is controlled by addendum item 2; it does not port the inventory's specimen-specific runtime apex or total ladder. Exact-set certification in principles 10 and 11 retains `P-agent-conduct-{03,23}` but weakens “every commit certifies” to the host's explicit certification mapping, as the disposition requires.

The conduct envelope resolves through its 16 direct owners. Cross-boundary headings that refer to map, owner, record, mirror, or lifecycle contracts contain routing pointers rather than second normative homes. Conditionality, host-defined controls, authorized original transfer, risk-selected independence, and the manual-control fallbacks preserve every adapted PID's narrowing. The limited-evidence invocation-policy rule remains explicitly an early-audit default.

### `STRUCTURES.md`

`How Structures Earn Their Existence` is the approved lifecycle architecture made executable:

- the five activation classes and existence-condition/duty-trigger split trace to checkpoint amendment 3 and CR-19 only;
- the signal -> eligibility -> recorded mandate/comparison -> adoption/decline sequence traces to addendum item 1 only;
- adoption/activation cutover, current-state publication, retrofit, audit baseline, measured local decay, and structured retirement implement the checkpoint's structure-attached constitution, qualitative-decay, and retirement architecture using the owner, routing, certification, provenance, and completion PIDs identified above.

Every catalog constitution then resolves to its exact target-row PID set. Adoption signals, decay modes, and retirement signals are the approved per-structure schema, not additional free-standing doctrines. The file contains no specimen decay number and no local mechanism mandate.

The R15 local-response entry addition is fully composite rather than a new principle:

- `STRUCTURES.md § Entry And Routing Layer`, “Minimal local entry without an active routing layer,” and `ADOPTION.md` stage 6 use addendum item 1 for the legitimate `not eligible`/`declined — local response` branch;
- one logical entry and a fact-free route trace to `P-routing-doc-structure-01`, `P-authority-ownership-05`, and CR-03;
- verified owner targets trace to `P-authority-ownership-{02,03}`;
- cold-start discoverability traces to `P-routing-doc-structure-03`;
- negative scope, accountability, maintenance/review, and removal conditions trace to `P-routing-doc-structure-{04,05,06,09}` and the approved retirement architecture;
- exact-set review and blocking disposition trace to `P-agent-conduct-{03,05}` and `P-change-propagation-08`.

The branch explicitly says it does not activate or claim the routing-layer constitution and blocks certification when no fact-free, owned, complete route exists. It therefore closes an entry totality gap without converting an eligibility signal into a mandate or adding a new artifact class.

### `METABOLISM.md`

Rule Birth, Audit, Death, and When Not To Add Process resolve through all 16 direct owners in the target ledger. The remaining lifecycle framework is the checkpoint's approved metabolism responsibility. In particular:

- evidence-gated, right-sized birth and complete crystallization trace through the Rule Birth PIDs, the kernel's evidence/scope owners, and the checkpoint rule-birth contract;
- local decay measurement contains no imported specimen number and follows checkpoint amendment 1;
- the realignment backstop, visible corrections, and transitional-value re-evaluation resolve CR-05, CR-11, and CR-12 at their assigned sections;
- the genuinely-new-owner criterion resolves CR-14 without preserving the synthesis layer's specimen self-exception;
- the automation and known-gap rules remain labeled provisional/early-audit where their disposition requires it;
- Self-Application is the checkpoint-approved duty to audit and retire this corpus under its own metabolism, with the constitutional-amendment exception routed through valid host authority rather than ordinary drift retirement.

### `ADOPTION.md`

The checkpoint explicitly assigns this file no unique PIDs and requires it to operationalize the two starting states. Its four top-level sections trace as follows:

| Section / claim family | Sanctioned ancestry | Result |
|---|---|---|
| Charter and A/B selection | Approved one-document/two-entry-point architecture; addendum item 3 for primary repository scope; addendum item 2 for inherited descriptive versus governing material | traced |
| Greenfield installation, exact certification set, seed route, and discovery test | Approved greenfield path and START role; `P-agent-conduct-03`; `P-authority-ownership-08`; `P-routing-doc-structure-{01,03}`; `P-provenance-records-{13,14,23}` | traced |
| Kernel now; structures only after eligibility, gate, and cutover | Approved lifecycle architecture; addendum item 1 only for the two-stage decision; checkpoint amendment 3 only for activation classes | traced |
| “What not to create” and watch-for table | Exact STRUCTURES owners and signals; checkpoint's required greenfield negative list; CR-08 stamp rule | traced |
| Existing-project census, atomic-unit assessment, truth classification, and separate normative-force classification | Approved retrofit assessment/triage architecture; content-standard PIDs; kernel evidence PIDs; addendum item 2 only for the independent axes | traced |
| Owner selection, repair, demotion, retirement, and catalog-shaped extra test | Owner, routing, provenance, and lifecycle PID owners; approved retrofit staged order; addendum item 1 for catalog adoption | traced |
| Local-response entry stage | Composite ancestry enumerated in the STRUCTURES subsection above | traced |
| Final zero-blocker scope gate and exact installation/discovery gate | Approved first-realignment/entry-completion architecture; kernel honest-status and narrow blocking; exact-state certification and discoverability PIDs | traced |
| Traps | Checkpoint's explicit trap list; owning STRUCTURES and METABOLISM rules | traced |

The elaborate steps are sequencing and completeness conditions over those owners. They do not create a second definition of a structure signal: the charter and watch table explicitly subordinate each synopsis to its STRUCTURES owner.

## Contradiction-resolution ledger

The portable text correctly omits provenance-only CR identifiers while carrying the approved universal resolution.

| Register item | Portable resolution or deliberate treatment | Result |
|---|---|---|
| CR-01 | Mirrors declare canonical/derived direction per pack, edit canonically, synchronize outward, and verify parity. | resolved |
| CR-02 + CR-03 | One owner; routes/pointers may repeat only as fact-free relations; substantive facts do not; provenance snapshots remain labeled records. | resolved |
| CR-05 + CR-15 | Propagate atomically where proportionate, permit only disclosed bounded lower-authority lag, require the completion gate and scheduled reconciliation, and put every maintained document on a real trigger. | resolved |
| CR-06 + CR-07 | Honest non-vacuous anchors, assurance over every material claim class at gate granularity, and unresolved status until an admitted validator settles contested exact results. | resolved |
| CR-08 | A stamp requires declared semantics, owner, and bump trigger; otherwise omit it. | resolved |
| CR-09 | Artifact review stamps and change-event anchors have distinct selection conditions; change anchors require the coupling that updates them with the change. | resolved |
| CR-10 | Prescribe only machinery that actually runs; automation still passes the cost/risk admission rule and may have a named non-automated complement. | resolved |
| CR-11 | Correct dated records with a visible revision marker, erratum, or forward-superseding entry; never silently rewrite the dated premise. | resolved |
| CR-12 | Transitional values name retiring evidence and a real re-evaluation mechanism. | resolved |
| CR-13 | Recency layers are bounded, dated, updated with the change, and pruned. | resolved |
| CR-14 | A new file requires a genuinely new invariant or contract with no plausible existing owner; no atlas-specific self-exception ports. | resolved |
| CR-16 | Volatile multi-copy snapshots have one owner/canonical relation and a declared effective refresh/synchronization duty. | resolved |
| CR-19 | The approved five-class taxonomy separates existence conditions from duty triggers. This is the only use of checkpoint amendment 3. | resolved at checkpoint and used as approved |
| CR-04 | The named local stale-file instance does not port. Its universal routing/authority-list hazard is covered by `P-authority-ownership-05`, `P-routing-doc-structure-{01,03}`, and current-route maintenance. | local detail omitted; residue traced |
| CR-17 | The named Playwright topology does not port. Its in-scope consent and explicit-selection residue is owned by `P-agent-conduct-13`; no browser-specific doctrine appears. | local detail omitted; residue traced |
| CR-18 | The launcher-specific asymmetry does not port. The `P-agent-conduct-08` residue appears only as an explicitly limited-evidence, early-audit deliberate-selection rule. | local detail omitted; residue traced |

## Strength and provenance checks

The adaptations most exposed to accidental strengthening were checked against both the disposition note and current wording:

- `P-authority-ownership-01`: no runtime/software apex and no eight-rung total order; addendum item 2 controls the two-axis replacement.
- `P-agent-conduct-03`: a commit or capture is not certification unless the host explicitly maps it to approval.
- `P-agent-conduct-12` and `P-routing-doc-structure-06`: mechanical enforcement is preferred when feasible, not universally required; administrative/manual controls and a disclosed advisory gap remain legal.
- `P-authority-ownership-08`: default-deny derivative status and governance-boundary claims remain marked newer/recent and early-audit.
- `P-verification-evidence-14`: zero-context review is risk/availability-conditioned, supplies evidence rather than automatic defects, and remains marked less field-tested.
- `P-structured-maps-06`: the explicit placeholder ban remains marked newer/less field-tested.
- `P-structured-maps-09`: hotspot content must be derived from the adopting project's measurements and may not be imported.
- `P-routing-doc-structure-09`: frozen-to-maintained subordination remains marked newer/less field-tested.
- `P-agent-conduct-08`: deliberate-selection policy remains a limited-evidence early-audit default.
- `P-provenance-records-{15,16}`: automation admission and gap-recording remain provisional early-audit defaults.
- `P-agent-conduct-22`: only the generic epoch-scoped retirement lesson ports; the retired bootstrap mechanism does not.

No unsupported strengthening was found.

## Exclusions and the active not-ported record

The eight checkpoint exclusions are exactly:

1. `P-verification-evidence-07`
2. `P-verification-evidence-08`
3. `P-verification-evidence-10`
4. `P-verification-evidence-16`
5. `P-verification-evidence-17`
6. `P-agent-conduct-06`
7. `P-agent-conduct-07`
8. `P-agent-conduct-19`

No portable rule prescribes their excluded cores: artifact-first product debugging order; consumer-fidelity product-run success testing; production-path reproduction hygiene; persistent product-evaluation gates; minimum tuning sample/diversity; generic one-increment WIP limits; harness autonomy policy; or quota-frugality policy. The only surviving fragments are the documented in-scope residues under their existing owners: procedure routing, honest completion, evidence integrity, comparison/registry records, surgical scoped work, and explicit degradation reporting. `P-agent-conduct-07` has no residue and none appears.

The single active not-ported record is `P-authority-ownership-09`. No entitlement-gated vendor-record creation, later population, or readback procedure appears in the portable corpus. Generic canonical-source, directional-mirror, optional-external, and local-fallback rules remain attributable to `P-authority-ownership-{03,04,06}` and `P-verification-evidence-12`, exactly as the disposition records; they do not recreate the rejected integration incident as doctrine.

Result: **8/8 exclusions absent at excluded strength; 1/1 active not-ported record absent.**

## Findings

- **Blockers: 0.** No normative claim lacks sanctioned ancestry; no required approval identity is wrong; no exclusion or active not-port is revived.
- **Majors: 0.** No section-level mapping is missing, no contradiction resolution is reversed, and no adapted PID is materially strengthened.
- **Minors: 0.** No target typo, status-label loss, provenance qualifier loss, or trace imprecision was found.

No repair is required.

## Fingerprints and post-write stability

The combined portable hash is SHA-256 over a UTF-8 manifest in bytewise lexicographic relative-path order, with each line exactly `<relative-path>\t<file-sha256>\n`.

| Controlled input | SHA-256 before report write | SHA-256 after report write |
|---|---|---|
| `portable/ADOPTION.md` | `b3b743ff155639b661a0e8853d83a2a79f15a194d354a0fa2f7b6c18d3b6b43a` | `b3b743ff155639b661a0e8853d83a2a79f15a194d354a0fa2f7b6c18d3b6b43a` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/START.md` | `45012fceb5dc686b041f81a5ce56f778b121938c87b499a451e368a66f84b282` | `45012fceb5dc686b041f81a5ce56f778b121938c87b499a451e368a66f84b282` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |
| **Combined portable manifest** | `6c8c9b62b19127e4cdcdd2ae430132197b8d06dded7bd9fbab742a8e959125d2` | `6c8c9b62b19127e4cdcdd2ae430132197b8d06dded7bd9fbab742a8e959125d2` |
| `_provenance/inventory/DISPOSITION.md` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` | `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` |

Post-write conclusion: all eight controlled identities are byte-for-byte stable. Creating this report changed none of the portable, disposition, or approval-addendum inputs.
