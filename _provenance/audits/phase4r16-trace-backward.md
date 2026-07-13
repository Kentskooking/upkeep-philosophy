# Phase 4 R16 backward traceability audit

- **Audit date:** 2026-07-13
- **Producing actor:** delegated trace-review subagent `/root/verify_reviews`
- **Review contract:** this R16 trace turn was freshly delegated after the candidate freeze with read scope `portable/` plus `_provenance/`; prior verdicts were not accepted as evidence. The actor was distinct from the primary executor and the blind-review actor, produced both R16 trace reports, and did not edit any controlled input.
- **Direction:** portable normative claim -> sanctioned ancestry
- **Audited portable identity:** `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e`
- **Disposition identity:** `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836`
- **Phase 4 approval-addendum identity:** `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64`
- **Verdict:** **PASS**
- **Findings:** **0 blockers / 0 majors / 0 minors**

Every normative claim in the five-file R16 candidate resolves to at least one of: an active inventory PID at the scope recorded in `_provenance/inventory/DISPOSITION.md`; an approved contradiction resolution or checkpoint architecture responsibility; or one of the three decisions in `_provenance/PHASE4_APPROVAL_ADDENDUM.md`. No claim revives an exclusion or the separate active `not-ported` record, and no claim is stronger than its controlling ancestry without carrying the required limitation or early-audit status.

## Method and authority boundary

I read all 912 lines of the current five-file candidate. An imperative, invariant, required field, gate, state transition, precedence statement, duty trigger, prohibition, lifecycle step, or certification condition was treated as a normative claim. Repeated clauses were grouped only after their individual ancestry was checked.

The evidence path was:

1. Recompute the five file hashes, combined portable identity, disposition identity, and addendum identity before reading.
2. Reconcile all 140 disposition rows to the 140 current group records and verify all mapped target H2s.
3. Trace direct claims through the 124 active mapped PIDs; resolve the seven stubs; test the eight exclusions and one separate active not-port.
4. Trace operational/architectural claims without unique PIDs through the approved five-file responsibilities, synthesis contract, relevant PIDs, and contradiction resolutions.
5. Treat the Phase 4 addendum as authority only for its three decisions, not as a catch-all source for later repair wording.
6. Recompute all controlled identities after report creation.

Earlier review verdicts were not accepted as evidence. Current portable text, inventory records, disposition, checkpoint, synthesis specification, contradiction register, exclusion roster, and dated addendum supplied the proof.

### Exclusive use of the Phase 4 addendum

The addendum is the sole approval ancestry for exactly these three policy changes:

1. a named observable signal establishes eligibility, while adoption requires an applicable governing mandate or a recorded protection/risk/full-upkeep comparison;
2. descriptive truth and normative authority are separate axes, neither implying the other;
3. repositories maintained or operated by agents are the primary mission and success target, while cheap non-distorting compatibility elsewhere is a benefit rather than a gate.

Checkpoint amendment 3 supplies only the activation taxonomy and CR-19 resolution. It is not ancestry for the two-stage adoption decision, truth/authority split, or primary target. Conversely, the R16 Entry A/B predicate repair and accounted-outcome clarification do **not** trace to the addendum; their ancestry is established separately below.

## Disposition census and exact targets

| Disposition | Count |
|---|---:|
| carried | 73 |
| adapted | 32 |
| merged-into-theme | 19 |
| not-ported | 1 |
| excluded | 8 |
| merge stub | 7 |
| **Total** | **140** |

All 124 active ported rows resolve to 15 current H2 targets. There are **0 malformed, missing, or multiply owned disposition targets**.

| Exact portable target | Rows | PID ancestry |
|---|---:|---|
| `PRINCIPLES.md § The Constitutional Kernel` | 14 | `P-authority-ownership-01`; `P-verification-evidence-{01,02,03,04,09}`; `P-change-propagation-{07,08}`; `P-agent-conduct-{01,02,03,12,15,23}` |
| `PRINCIPLES.md § The Conduct Envelope` | 16 | `P-authority-ownership-07`; `P-verification-evidence-13`; `P-agent-conduct-{04,05,08,09,10,11,13,14,16,17,18,20,21}`; `P-routing-doc-structure-11` |
| `STRUCTURES.md § Owner Documents` | 15 | `P-authority-ownership-{02,03,06}`; `P-verification-evidence-{12,14}`; `P-routing-doc-structure-{04,05,06,07,08,09,10,13,14,15}` |
| `STRUCTURES.md § Document Content Standards` | 9 | `P-provenance-records-08`; `P-interpretation-pitfalls-{01,02,03,04,05,06,09,15}` |
| `STRUCTURES.md § Entry And Routing Layer` | 4 | `P-authority-ownership-05`; `P-routing-doc-structure-{01,02,03}` |
| `STRUCTURES.md § Maps And Inventories` | 21 | `P-structured-maps-{02,03,04,05,06,07,08,09,10,11,12,13,14,15,16}`; `P-interpretation-pitfalls-{07,10,11,12,13,14}` |
| `STRUCTURES.md § Freshness Machinery` | 7 | `P-freshness-live-truth-{01,02,03,04,05,06,08}` |
| `STRUCTURES.md § Provenance And Decision Records` | 11 | `P-provenance-records-{01,02,03,04,05,06,07,09,11,17,18}` |
| `STRUCTURES.md § Mirrors And Derived Copies` | 2 | `P-authority-ownership-{04,08}` |
| `STRUCTURES.md § Executable Guards` | 2 | `P-verification-evidence-{05,15}` |
| `STRUCTURES.md § The Propagation Loop` | 7 | `P-change-propagation-{01,02,03,04,05,06,09}` |
| `METABOLISM.md § Rule Birth` | 3 | `P-provenance-records-{13,14,23}` |
| `METABOLISM.md § Rule Audit` | 5 | `P-verification-evidence-11`; `P-change-propagation-10`; `P-provenance-records-{12,24,25}` |
| `METABOLISM.md § Rule Death` | 6 | `P-provenance-records-{10,19,20,21,22}`; `P-agent-conduct-22` |
| `METABOLISM.md § When Not To Add Process` | 2 | `P-provenance-records-{15,16}` |
| **Total** | **124** | **Every active ported PID exactly once** |

`START.md` and `ADOPTION.md` intentionally own no unique PID disposition. The checkpoint approved their responsibilities inside the five-file architecture; it did not pre-approve every later procedure sentence. Their claims are therefore traced as architecture implementations and composites of the direct PID owners below, not laundered through an invented disposition.

## R16 repair ancestry

### Entry A/B partition is an architectural clarification

The R16 selector is not a new principle and does not depend on a new addendum decision.

- The Phase 2 checkpoint approved one `ADOPTION.md` containing two declared entry points: greenfield and retrofit. It says they differ by starting state and share one objective—matching structure to signals actually present.
- The synthesis contract's success test explicitly requires both a brand-new empty repository and an unrelated legacy repository to terminate safely. It assigns the greenfield negative-setup path and the retrofit inventory/assessment/triage path to `ADOPTION.md`, while assigning authority routing to `START.md`.
- The existing authority model requires applicable law, contract, charter, ownership, and valid delegation to govern every task. Authority therefore binds both entry paths; its ambient existence cannot itself be legacy material to reconcile.
- Pre-existing code, configuration, documentation, instructions, and retained local/project-specific governing or operational material are part of the legacy starting state because they can affect descriptive truth, normative status, ownership, references, or lifecycle. Sending that state to Entry B instantiates the approved retrofit side rather than creating a third doctrine.
- Fixing the selection at transaction start, excluding current transaction authorization, and excluding bootstrap-control artifacts created by the transaction make the two approved paths mutually exclusive and prevent the adoption procedure from switching its own starting state mid-run.

The portable authority content used by this clarification already traces through `P-authority-ownership-01` at its adapted scope, kernel principles 1 and 12, `P-agent-conduct-{02,03}`, and the checkpoint-assigned START/ADOPTION responsibilities. Addendum item 2 controls the later explicit truth/authority axis separation; it is not needed to invent or authorize the A/B selector itself.

### Accounted outcomes clarify the approved retrofit close

The R16 triage sentence also adds no principle. The checkpoint and synthesis contract already require a retrofit assessment, triage into adopt/demote/retire paths, staged adoption, and a realignment completion gate. The current procedure already permits a justified skip and a bounded, owned, non-authoritative unverified residual, while its final scope gate forbids unresolved blockers. Replacing “every unit receives one terminal disposition” with complete accounted-outcome language removes a contradiction among those existing branches. It preserves:

- terminal retain/demote/retire through the owner and Rule Death contracts;
- justified skip only after complete reachability/reference evidence;
- bounded non-authoritative residuals with owner, bound, guaranteed trigger, and nonblocking status;
- a separate lifecycle outcome for every split container;
- split as normalization, never a completed outcome;
- zero unresolved blockers before certification.

Those controls trace through `P-verification-evidence-02`, `P-change-propagation-08`, `P-authority-ownership-{02,03,05}`, the Rule Death PIDs, and the checkpoint-approved first-realignment path. No disposition or addendum scope changes.

## Backward coverage by portable file

### `START.md`

| Claim family | Sanctioned ancestry | Result |
|---|---|---|
| Charter, narrow role, sibling non-overlap, task-routed entry | Approved START responsibility; `P-routing-doc-structure-{01,02,03,04,05}`; `P-authority-ownership-05` | traced |
| Primary agent-repository target and non-gating broader compatibility | Addendum item 3 only | traced |
| Descriptive/normative vocabulary and independent axes | Addendum item 2 only for the split; adapted `P-authority-ownership-01`; certification distinctions from `P-agent-conduct-03` | traced |
| History capture versus certification and exact reviewed state | `P-agent-conduct-{03,05}`; `P-authority-ownership-08`; `P-provenance-records-{01,02,03,04,18}` | traced |
| Applicability relation, exact catalog states, separate clauses, pending shells, and verified cutovers | Approved START/STRUCTURES responsibilities; amendment 3/CR-19 for taxonomy only; addendum item 1 for eligibility/adoption separation; owner/routing/completion PIDs | traced |
| Authority and transaction selection versus certified standing | Existing authority model and `P-agent-conduct-03`; addendum item 2 only where truth and authority are expressly separated | traced |
| Reading order, including the corrected A/B rows | Approved START and ADOPTION responsibilities; `P-routing-doc-structure-{02,03}`; R16 architectural clarification above | traced |
| Living corpus, atomic amendments, demotion, growth, routing, discoverability, and stamps | Approved self-maintenance responsibility; owner/routing/change/freshness PIDs; CR-03, CR-05, and CR-08 | traced |

### `PRINCIPLES.md`

The twelve displayed kernel principles resolve through the 14 direct target rows. Kernel principle 1's final two-axis form is controlled by addendum item 2 and does not port the specimen-specific runtime apex or total authority ladder. Principles 2, 9, 10, and 11 retain the disclosed host-control and certification outcomes while explicitly dropping universal mechanical, permission-tier, commit-as-certification, and machine-exclusion mechanisms at the adapted scope recorded in the disposition.

The conduct envelope resolves through its 16 direct target rows. Cross-boundary references route to structural owners rather than creating duplicate normative homes. Conditionality, host-defined controls, authorized original transfer, risk-selected review independence, and manual-control fallbacks preserve the adapted losses. The limited-evidence invocation-policy rule remains visibly early-audit.

### `STRUCTURES.md`

`STRUCTURES.md § How Structures Earn Their Existence` implements the approved architecture:

- the five activation classes and existence-condition/duty-trigger distinction use checkpoint amendment 3 and CR-19 only;
- signal -> eligibility -> mandate/comparison -> adoption/decline uses addendum item 1 only;
- applicability publication, adoption/activation cutover, retrofit, audit baselines, local decay measurement, and structured retirement combine checkpoint architecture with the direct owner, routing, evidence, provenance, and completion PIDs.

Every catalog constitution resolves to its exact target-row population. Per-section adoption signals, decay modes, and retirement signals are the approved catalog schema, not unsupported free-standing principles. No imported decay number or local mechanism mandate appears.

The minimal local-response entry branch is composite: addendum item 1 permits legitimate `not eligible` and `declined — local response` states; one fact-free entry relation uses `P-routing-doc-structure-01`, `P-authority-ownership-05`, and CR-03; verified owner targets use `P-authority-ownership-{02,03}`; cold-start discovery uses `P-routing-doc-structure-03`; negative scope and maintenance use owner-document PIDs; exact-state review and blocking status use `P-agent-conduct-{03,05}` and `P-change-propagation-08`. It claims no active routing-layer constitution and blocks when no safe complete local route exists.

### `METABOLISM.md`

Rule Birth, Audit, Death, and When Not To Add Process resolve through all 16 direct target rows. The surrounding lifecycle framework is the checkpoint-approved METABOLISM responsibility. In particular:

- evidence-gated birth, right-sized strength, complete crystallization, and discoverability use the Rule Birth owners and kernel evidence/scope rules;
- local decay measurement follows checkpoint amendment 1 without imported numbers;
- realignment, visible corrections, and transitional-value re-evaluation resolve CR-05, CR-11, and CR-12;
- the genuinely-new-owner criterion resolves CR-14 without importing the synthesis artifact's self-exception;
- automation admission and gap recording remain provisional/early-audit;
- Self-Application instantiates the approved duty to govern the corpus by its own metabolism, with constitutional amendment reserved to valid host authority.

### `ADOPTION.md`

| Claim family | Sanctioned ancestry | Result |
|---|---|---|
| Charter and corrected A/B selector | Checkpoint-approved one-document/two-starting-state architecture, synthesis contract, existing authority model, and R16 clarification above | traced |
| Greenfield installation, seed route, exact certification set, and discovery | Approved greenfield/START responsibilities; `P-agent-conduct-03`; `P-authority-ownership-08`; routing and record-birth PIDs | traced |
| Kernel now; structures only after eligibility, gate, and cutover | Approved lifecycle architecture; addendum item 1 only for the two-stage decision; amendment 3 only for taxonomy | traced |
| Negative setup list and watch table | Checkpoint-required greenfield content; exact STRUCTURES owners/signals; CR-08 | traced |
| Existing-project census, atomic assessment, truth classes, and normative-force classes | Approved retrofit assessment; content/evidence PIDs; addendum item 2 only for independent axes | traced |
| Accounted closing outcomes, owner repair, demotion, retirement, and split-container closure | Approved retrofit triage/completion architecture; owner, honest-status, reference, and lifecycle PIDs; R16 clarification above | traced |
| Catalog-shaped extra test | Addendum item 1 for catalog adoption; exact STRUCTURES owners | traced |
| Entry-shape reconciliation and local response | Composite routing/owner/discoverability ancestry stated above | traced |
| Zero-blocker final gate and exact installation/discovery certification | Approved first-realignment close; honest-status, narrow-blocking, exact-state certification, and discoverability PIDs | traced |
| Traps | Checkpoint's explicit trap list and owning STRUCTURES/METABOLISM rules | traced |

The procedural detail sequences and closes existing owners. It does not redefine a catalog signal or invent a sixth responsibility.

## Contradiction-resolution ledger

| Register item | Current portable treatment | Result |
|---|---|---|
| CR-01 | Per-pack canonical/derived direction, canonical authoring, outward synchronization, parity verification. | resolved |
| CR-02 + CR-03 | One owner; only fact-free routes/pointers repeat; substantive facts do not; snapshots remain labeled history. | resolved |
| CR-05 + CR-15 | Proportionate atomic propagation, disclosed bounded lower-authority lag, completion gate, scheduled reconciliation, and real triggers. | resolved |
| CR-06 + CR-07 | Honest non-vacuous anchors, assurance across material claim classes, and unresolved exact results until an admitted validator exists. | resolved |
| CR-08 | Stamps require semantics, owner, and bump trigger; otherwise omit. | resolved |
| CR-09 | Review stamps and change-event anchors have separate selection conditions; change anchors require real coupling. | resolved |
| CR-10 | Prescribe only assurance machinery that runs; automation still passes cost/risk admission and may have a named non-automated complement. | resolved |
| CR-11 | Dated records receive a visible revision, erratum, or superseding entry; no silent rewrite. | resolved |
| CR-12 | Transitional values name retiring evidence and a real re-evaluation mechanism. | resolved |
| CR-13 | Recency layers are bounded, dated, same-cycle updated, and pruned. | resolved |
| CR-14 | New files require a genuinely new invariant/contract or deliberate approved split; no specimen self-exception ports. | resolved |
| CR-16 | Multi-copy snapshots have one scoped owner/canonical relation and an effective refresh/synchronization duty. | resolved |
| CR-19 | Five-class taxonomy separates existence conditions from duty triggers. | resolved at checkpoint |
| CR-04 | Local stale-file details do not port; universal routing-authority maintenance remains under its own PIDs. | local detail omitted; residue traced |
| CR-17 | Browser-specific topology does not port; consent and explicit-selection residue remains under its own PIDs. | local detail omitted; residue traced |
| CR-18 | Launcher-specific asymmetry does not port; deliberate selection remains a limited-evidence early-audit rule. | local detail omitted; residue traced |

## Strength and qualification checks

The highest-risk adapted or newly qualified rows remain at their sanctioned strength:

- `P-authority-ownership-01`: no runtime/software apex or total eight-rung ladder; addendum item 2 controls the two-axis replacement.
- `P-agent-conduct-03`: capture or commit is not certification unless the host maps it to approval.
- `P-agent-conduct-12` and `P-routing-doc-structure-06`: mechanical control is preferred when feasible, not universal; other disclosed assurance remains valid.
- `P-agent-conduct-14`: protected-core outcome survives without mandatory redundant enumeration or machine enforcement.
- `P-authority-ownership-08`: default-deny derivative and governance-boundary clauses remain newer/recent and early-audit.
- `P-verification-evidence-14`: zero-context review is conditional evidence, not an automatic verdict, and remains less field-tested.
- `P-structured-maps-06` and `P-routing-doc-structure-09`: recent-only strengthening remains marked less field-tested and early-audit.
- `P-structured-maps-09`: hotspot content must be locally measured and never imported.
- `P-agent-conduct-08` and `P-provenance-records-{15,16}`: invocation, automation, and gap policies remain limited/provisional and early-audit.
- `P-agent-conduct-22`: only the generic epoch-scoped retirement lesson ports.

No unsupported strengthening was found.

## Eight exclusions plus one separate active not-port

The eight checkpoint exclusions are exactly:

1. `P-verification-evidence-07`
2. `P-verification-evidence-08`
3. `P-verification-evidence-10`
4. `P-verification-evidence-16`
5. `P-verification-evidence-17`
6. `P-agent-conduct-06`
7. `P-agent-conduct-07`
8. `P-agent-conduct-19`

Their excluded cores remain absent: artifact-first product-debugging order; consumer-fidelity product-run success testing; production-path reproduction hygiene; persistent product-evaluation gates; minimum tuning sample/diversity; generic one-increment WIP limits; harness autonomy policy; and quota-frugality policy. Sanctioned in-scope residues remain under existing PIDs; `P-agent-conduct-07` has no residue and none appears.

The **separate active not-ported record** is `P-authority-ownership-09`. No entitlement-gated vendor-record creation, later population, or readback procedure appears. Generic canonical-source, directional-mirror, optional-external, and local-fallback rules remain attributable to `P-authority-ownership-{03,04,06}` and `P-verification-evidence-12`; they do not recreate that incident as doctrine.

Result: **8/8 checkpoint exclusions absent at excluded strength; 1/1 separate active not-ported record absent.**

## Findings

- **Blockers: 0.** No normative claim lacks sanctioned ancestry; no controlled approval identity is wrong; no excluded or active not-ported doctrine is revived.
- **Majors: 0.** No section-level mapping is missing, no contradiction resolution is reversed, and no adapted PID is materially strengthened.
- **Minors: 0.** No target typo, status loss, addendum-scope error, ancestry imprecision, or fingerprint mismatch was found.

No repair is required.

## Fingerprints and post-write stability

The combined portable hash is SHA-256 over a UTF-8 manifest in bytewise lexicographic relative-path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Controlled input | SHA-256 before report write | SHA-256 after report write |
|---|---|---|
| `portable/ADOPTION.md` | `bfe21e2fa4745ad3ee269850ed033bf1f81d5b1ddacbcd51600924731c8a963c` | `bfe21e2fa4745ad3ee269850ed033bf1f81d5b1ddacbcd51600924731c8a963c` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/START.md` | `4bb046d5230221d87a7f8e27de2081204d8c95c5944c6a9c6ca6796601737004` | `4bb046d5230221d87a7f8e27de2081204d8c95c5944c6a9c6ca6796601737004` |
| `portable/STRUCTURES.md` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` | `48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd` |
| **Combined portable manifest** | `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e` | `b7f152eca7efe123bec4d2a24a5e69f1873badf28f4b5b6cfeb683384725092e` |
| `_provenance/inventory/DISPOSITION.md` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` | `dfa9f29d32f5f1edc18b6a2e927f1008e7e469b65c4d2b5d9c8ac4a71c4dbc64` |

Post-write conclusion: all eight controlled identities are byte-for-byte stable. Creating this report changed none of the portable, disposition, or approval-addendum inputs.

## Final determination

**PASS.** Every R16 portable normative claim has sanctioned ancestry at no greater strength than approved. The Entry A/B and accounted-outcome repairs clarify the checkpoint-approved adoption architecture rather than adding doctrine; the addendum remains reserved to its three decisions; eight exclusions and the separate active not-port remain absent; and all controlled identities match the frozen R16 state.
