# CONTRADICTION_REGISTER — Open disagreements carried forward to synthesis

Assembled 2026-07-12 by deduplicating and merging the consolidator conflict signals, the raw extraction-time conflict signals, and the conflicts recorded inside the nine group files (`inventory/groups/*.md`). Every register entry is a genuine, currently unresolved disagreement in the specimen's rule corpus; signals that turned out not to be genuine disagreements (resolved historical conflicts, overlap adjudications, evidence-hygiene corrections, deliberate design pairings) are listed at the bottom under **Dismissed signals** with one-line reasons. Historical-claim labels (documented / corroborated / inferred / unknown) are preserved. All entries share the status **open — resolution deferred to synthesis by design**, with one exception: CR-19 was marked **resolved** at the approved Phase 2 checkpoint (2026-07-12), because the single activation convention it requested was adopted as the revised taxonomy and applied across the inventory. 18 entries remain open.

**Group-code legend** (added 2026-07-12 adjudication, consistency audit Finding 5) — abbreviated pid forms `XX-NN` used below stand for `P-<group-name>-NN`: AO = authority-ownership, VE = verification-evidence, CP = change-propagation, SM = structured-maps, FL (also FLT) = freshness-live-truth, PR = provenance-records, AC = agent-conduct, RD (also RDS) = routing-doc-structure, IP = interpretation-pitfalls.

---

## CR-01 — Mirror-direction inversion between sibling skill packs
- **Competing rules/principles:** gov-11, oraclegov-02 vs services-18 · P-authority-ownership-04 vs P-authority-ownership-07
- **What disagrees:** The oracle pack declares repo-local authoring with installed mirrors derived and parity-verified (explicit, tracked since d8fe695, 2026-04-22). The job-lookup pack has the opposite arrangement: the installed copy is the original (mtimes 2026-04-20/28) and the repo copy was created later as a "Repo-local copy" (fe28ff3, 2026-07-07), with in-repo docs invoking the installed path. Authority on divergence is undeclared anywhere [unknown]; no sync mechanism exists beyond the one manual copy.
- **Apparent authority:** Oracle side — explicit, tracked policy. Job-lookup side — implicit, undeclared; the "copy" framing implying installed-as-source is [inferred].
- **Apparent freshness:** Oracle policy older (2026-04-22 origin, maintained since); job-lookup repo copy newer (2026-07-07). Copies byte-identical as of 2026-07-12 — currently benign, structurally unresolved.
- **Shared invariant:** One authoring source per pack with verifiably derived copies.
- **Local or universal:** Universal — any project deploying installed copies faces the direction question; per-pack divergence with one side undeclared is exactly how it recurs.
- **Status:** open — resolution deferred to synthesis by design

## CR-02 — The 2026-07-12 synthesis layer violates its own one-owner rule on day one
- **Competing rules/principles:** gov-03, gov-05, gov-23 · P-authority-ownership-02, P-authority-ownership-05, P-change-propagation-08
- **What disagrees:** AGENT_DOCUMENTATION_UPKEEP_REPORT.md restates UPKEEP_ATLAS.md's maintenance rules and definition-of-complete nearly verbatim, with wording drift already present on day one: the report's nine "Practical Definition Of Complete" bullets omit the atlas's "history is separated from current instructions" completion condition. The duplication is legal under the system's own rules only if the report is provenance-class (a dated snapshot), and no label states its class.
- **Apparent authority:** UPKEEP_ATLAS.md is the self-declared policy owner; the report's document class is unlabeled.
- **Apparent freshness:** Identical — both files dated 2026-07-12, both untracked.
- **Shared invariant:** One owner per policy statement; duplication only for labeled provenance-class snapshots.
- **Local or universal:** Universal pattern (review reports restating policy); locally unresolved.
- **Status:** open — resolution deferred to synthesis by design

## CR-03 — The pointer-vs-fact duplication boundary is practiced but nowhere stated
- **Competing rules/principles:** oraclegov-01, oraclegov-20, gov-03, gov-05 · P-authority-ownership-05, P-routing-doc-structure-05
- **What disagrees:** The oracle pack prohibits content duplication ("not a second source of truth"; single-role/no-second-copy discipline) yet deliberately replicates the canonical-doc pointer list and several hard rules (mirror sync, launcher-config check, provenance policy) N ways across README/SKILL/ATLAS/UPDATE_GUIDE. The system tolerates duplication of *pointers* while prohibiting duplication of *facts*, but the boundary is nowhere stated.
- **Apparent authority:** Both practices coexist in the same primary sources — no side outranks the other.
- **Apparent freshness:** Equal; both practices maintained in current tracked files.
- **Shared invariant:** Staleness of routing layers must never mislead about product behavior.
- **Local or universal:** Universal — every routed documentation system must decide what may be duplicated; a portable framework should state the boundary explicitly.
- **Status:** open — resolution deferred to synthesis by design

## CR-04 — Post-retirement routing residue: authority lists still name retired or decayed files
- **Competing rules/principles:** oraclecontent-02, root-13, root-18 · P-authority-ownership-05, P-routing-doc-structure-01, P-provenance-records-23, P-interpretation-pitfalls-01
- **What disagrees:** Working-tree oracle ATLAS.md § Primary Source Docs (edited 2026-07-12, not on this point) still lists GEMINI.md and AGENT_HANDOFF.md — now 5-line deprecation stubs — and the undated, partially falsified AGENT_CONSULT.md as "Primary Source Docs"; project_structure.md § Quick Pointers (edited the same day) still routes to GEMINI.md as "High-level docs/state." The routing index confers authority its members no longer merit.
- **Apparent authority:** The retirement stubs and AGENTS.md are the current authority statement; the routing lists are stale members of an otherwise-current authority layer.
- **Apparent freshness:** Same-day (2026-07-12) on both sides — the lists were edited that day but not on this point.
- **Shared invariant:** Routing/authority indexes reflect current authority.
- **Mitigation asymmetry:** The GEMINI/AGENT_HANDOFF references are absorbed by the redirect stubs by design, and UPKEEP_ATLAS pre-declares the stubs' removal condition (known-temporary). AGENT_CONSULT.md has no such absorber — "missed, not spared" by the retirement sweep [inferred].
- **Local or universal:** Local instance of a universal hazard — ownership/authority lists rot when authority moves; redirect stubs are the compensating control.
- **Status:** open — resolution deferred to synthesis by design

## CR-05 — Atomic doc-with-change norm vs the practiced eventual-consistency metabolism
- **Competing rules/principles:** gov-04, integration-07 vs oraclecontent-24, root-11 · P-change-propagation-01 vs P-change-propagation-10
- **What disagrees:** The codified norm (atlas 2026-07-12, untracked: "do not wait for a later documentation-only cleanup"; skill step tracked 2026-03-16) conflicts with six months of documented practice: only ~4% of product-code commits update oracle docs atomically [documented], trailing docs-only sync dominates, and dedicated realignment passes are an established metabolism (≥5 alignment commits 2026-02→2026-06 [corroborated]). Even the norm's best exemplar (3bd7f4f same-day doc migration, 2026-04-23) missed ARCHITECTURE.md's SSE claim, still stale at HEAD.
- **Apparent authority:** The atomic norm is stated policy; the eventual-consistency practice is primary git evidence of highest weight; UPDATE_GUIDE.md never mandated same-commit updates.
- **Apparent freshness:** Norm text is freshest (2026-07-12, untracked); the practice evidence spans 2026-02 through 2026-07.
- **Shared invariant:** Documentation converges to code truth.
- **Local or universal:** Universal — every project must choose or blend atomic coupling vs bounded-lag reconciliation. Kept as two principles (CP-01, CP-10) with the tension on the record; the honest composite the evidence supports is "atomic where cheap, bounded-lag reconciliation as guaranteed backstop, completion gate that names the lag."
- **Status:** open — resolution deferred to synthesis by design

## CR-06 — Anchor integrity: rule born violated, under-validated, artifact unrepaired
- **Competing rules/principles:** gov-07, dataflow-06, dataflow-08, integration-08 · P-structured-maps-06, P-structured-maps-10, P-change-propagation-05
- **What disagrees:** Five `[1,999]` placeholder spans entered docs/dataflow-index.json inside a sanctioned same-commit code+map co-update (98a6997, 2026-07-07) before any written ban existed; the explicit prohibition first appears in untracked UPKEEP_ATLAS.md on 2026-07-12 (violation-then-rule [documented]), and the placeholders remain in the uncommitted working tree. The primary README has required real inclusive spans since 2026-03-14, but its post-edit checklist omits bounds checking — the exact blind spot where stale anchors accumulated across ≥5 refreshes (some stale since 2026-04-12); no bounds validator ever existed in the repo's history [corroborated]. File-level co-update discipline is real and dominant, yet the placeholders were born inside those very co-update commits.
- **Apparent authority:** The ban is freshest but secondary and untracked; the README rule is older, tracked, and under-enforced; the co-update commits are primary acts.
- **Apparent freshness:** Ban 2026-07-12; violation 2026-07-07; README contract 2026-03-14.
- **Shared invariant:** Anchors must be mechanically verifiable; the machine index truthfully describes source locations at every granularity a completion gate claims.
- **Local or universal:** Local instance of two universal patterns — validation rituals that skip a claim class let exactly that class drift, and co-update discipline at file granularity does not guarantee content fidelity at anchor granularity.
- **Status:** open — resolution deferred to synthesis by design

## CR-07 — Out-of-bounds anchor count: 12 vs 11
- **Competing rules/principles:** dataflow-06 vs gov-07 · P-structured-maps-06
- **What disagrees:** The dataflow extraction counted 12 stale (past-EOF) anchors; UPKEEP_ATLAS reports 11 — likely a counting-method difference (an off-by-one events-route anchor).
- **Apparent authority:** Neither side authoritative — no committed validator exists to adjudicate.
- **Apparent freshness:** Both counts dated 2026-07-12; the extraction is primary observation, the atlas secondary.
- **Shared invariant:** Anchor validity is a mechanically decidable fact.
- **Local or universal:** Local; resolves automatically once a validator is committed. Do not cite either number as exact.
- **Status:** open — resolution deferred to synthesis by design

## CR-08 — Stamp practice is bimodal within one repo, with no declared semantics anywhere
- **Competing rules/principles:** dataflow-10, figma-25 (broken instances) vs figma-17, domain-09, services-02 (maintained instances) · P-freshness-live-truth-05
- **What disagrees:** The identical freshness-stamp mechanism is maintained correctly (figma-code-map `updatedAt` matches last commit; UNIVERSAL_PRICING stamp aligned to catalog version) and demonstrably broken (model-inventory "Last reviewed" skipped in real migrations; dataflow-index `generated_at` bumped inconsistently even within one day; design-spec `generatedAt`/`status` frozen across nine modifying commits — documented drift, not deliberate freeze). No document states stamp semantics; coverage is per-document (PORTABILITY.md and the gateway README carry no stamp at all).
- **Apparent authority:** All primary; each artifact authoritative for itself — which is the problem: no repo-level rule governs the mechanism.
- **Apparent freshness:** Varies per artifact; the well-maintained instances carry the stronger evidence.
- **Shared invariant:** A stamp must never assert freshness it does not have.
- **Local or universal:** Local instance of a universal failure — stamps without declared semantics and a bump trigger assert false freshness.
- **Status:** open — resolution deferred to synthesis by design

## CR-09 — Two coexisting freshness idioms with no selection rule
- **Competing rules/principles:** oraclecontent-03 vs dataflow-10, domain-09, services-02 · P-interpretation-pitfalls-03 (post-merge home of the change-anchor idiom; formerly P-freshness-live-truth-07, merged at the 2026-07-12 adjudication) vs P-freshness-live-truth-05
- **What disagrees:** P-freshness-live-truth-05's artifact-level review/observation stamps (maps, pricing guide, service guides) coexist with P-interpretation-pitfalls-03's change-event anchors plus zero file-level stamps (oracle content docs, which rely on co-commit discipline instead — oraclecontent-24 coupling). Both protect reader-boundable staleness; no rule in the repo says when to use which, and the change-anchor idiom is only safe coupled with co-commit discipline.
- **Apparent authority:** Roughly equal — both are established primary practice in maintained documents.
- **Apparent freshness:** Roughly equal.
- **Shared invariant:** A reader can bound the staleness of any freshness-sensitive claim.
- **Local or universal:** Universal design tension for any documentation system; the two mechanisms must be generalized together with their couplings.
- **Status:** open — resolution deferred to synthesis by design

## CR-10 — Aspiration/practice gap on freshness-evidence machinery
- **Competing rules/principles:** gov-13 vs dataflow-15, domain-10 · P-freshness-live-truth-06
- **What disagrees:** The 2026-07-12 secondary layer prescribes a five-field freshness-evidence block "where practical" while itself admitting no automated check exists anywhere ("No general automated check was found..."); primary practice implements only fragments (embedded scope-matched refresh command; per-source `verified_on` stamps). The refresh pattern is itself demonstrably incomplete (FLUX/Together identifiers escape the grep).
- **Apparent authority:** Primary fragments are months-old tracked practice; the full prescription is secondary.
- **Apparent freshness:** Secondary side one day old and untracked; primary fragments tracked since 2026-04-22 (catalog) and earlier.
- **Shared invariant:** Staleness of high-volatility artifacts is discoverable by a reproducible mechanical check.
- **Local or universal:** Universal tension between prescribed evidence machinery and checks that actually run.
- **Status:** open — resolution deferred to synthesis by design

## CR-11 — Silent in-place revision of date-labeled decision files vs the dated-snapshot premise
- **Competing rules/principles:** decisions-15 vs decisions-01, decisions-04 · P-provenance-records-18 vs P-provenance-records-02/P-provenance-records-04
- **What disagrees:** The 04_27 session file was rewritten in place on 2026-06-04/05 with no in-file revision marker [documented], undermining the dated-snapshot/evidence-anchor premise of the same series (a hash-anchored, date-labeled file silently rewritten no longer proves what was known on that date). Both practices — in-place revision and forward-superseding dated files — are sanctioned by the same current tracked UPDATE_GUIDE; the tension is unacknowledged in the docs. Retroactive authoring (filename dates = session dates, not commit dates) compounds it.
- **Apparent authority:** Equal — one tracked UPDATE_GUIDE sanctions both sides.
- **Apparent freshness:** Equal.
- **Shared invariant:** The provenance layer itself does not lie.
- **Local or universal:** Universal — recurs in any project with revisable dated records; resolution requires revision markers or errata sections. (P-provenance-records-18 is do-not-generalize on the silent mechanism.)
- **Status:** open — resolution deferred to synthesis by design

## CR-12 — Transitional-value retirement conditions are write-only for numerics
- **Competing rules/principles:** decisions-09, oraclecontent-10 (rule) vs the specimen's own practice · P-provenance-records-12
- **What disagrees:** The rule marks provisional values transitional with named retiring evidence, but the 180s watchdog ceiling flagged "transitional" on 2026-04-30 was never revisited (~10.5 weeks; no commit, session note, or the 2026-07-12 audit layer mentions it; code still defaults 180.0) [documented]. Doc-level transitional framings DO get retired (c799701), but no numeric transitional value ever has; nothing schedules re-evaluation [corroborated].
- **Apparent authority:** The rule is stated in three primary docs; the non-practice is primary git absence-evidence.
- **Apparent freshness:** Clause dated 2026-04-29/30; non-review runs through 2026-07-12.
- **Shared invariant:** Provisional values are distinguishable from settled values and eventually resolved.
- **Local or universal:** Universal — the marker without an enforcement/re-evaluation mechanism is a placebo.
- **Status:** open — resolution deferred to synthesis by design

## CR-13 — "Not a changelog" charters vs growing undated recency delta lists
- **Competing rules/principles:** jsonblend-02, image2image-01 (charters) vs jsonblend-05, image2image-06 (delta lists) · P-routing-doc-structure-04 vs P-provenance-records-17
- **What disagrees:** Both specialist-pack READMEs declare "not a changelog" while maintaining growing, undated "Recent operational change(s)" lists with no pruning or dating policy: the jsonblend list grows unboundedly (~25 undated bullets) while the image2image list demonstrably accreted then froze at the 2026-04-29 state despite later behavior changes [documented]. The mechanism erodes its own charter without a retention rule.
- **Apparent authority:** The charter is the apparent authority; both sides live in the same primary READMEs.
- **Apparent freshness:** Equal (same files); the frozen image2image list is stale content inside a current file.
- **Shared invariant:** Entry points orient arriving readers without becoming history.
- **Local or universal:** Universal — entry documents attract recency content. Note: the pruning/dating clause in P-provenance-records-17's statement is synthesis-added guidance derived from the observed failure, not source text.
- **Status:** open — resolution deferred to synthesis by design

## CR-14 — Extend-not-create rule vs the atlas's self-exception
- **Competing rules/principles:** integration-11 (primary rule) vs UPKEEP_ATLAS.md line 225 (self-exception) · P-change-propagation-07 (post-merge home of integration-11; formerly P-routing-doc-structure-12, merged at the 2026-07-12 adjudication)
- **What disagrees:** The tracked, unqualified rule (2026-03-16: do not create new documentation files when an existing maintained doc should be extended) vs the untracked 2026-07-12 atlas restatement carving an exception for itself ("except when establishing a genuinely new cross-repository contract such as this atlas") — recent-synthesis-only and self-interested.
- **Apparent authority:** Primary rule older and tracked; the exception is secondary and justifies its own document's existence.
- **Apparent freshness:** Atlas fresher (2026-07-12) but untracked.
- **Shared invariant:** Deliberate, justified doc-set growth.
- **Local or universal:** Universal — every synthesis layer must justify its own creation against an extend-don't-create rule; the open general question is "what qualifies as a genuinely new owner?"
- **Status:** open — resolution deferred to synthesis by design

## CR-15 — ARCHITECTURE.md's SSE claim vs the maintained dataflow docs (live primary-vs-primary)
- **Competing rules/principles:** dataflow-03 (the contradiction), gov-22 (the backlog that records and defers it) · P-interpretation-pitfalls-01
- **What disagrees:** ARCHITECTURE.md still claims SSE streams exist "for global and per-job updates" while docs/dataflow-README.md § Important caveats states the global /api/queue/events stream was removed in Phase 12; disk check confirms the dataflow docs (route directory exists but is empty). Archaeology [documented]: deletion a935bef (2026-04-23); ARCHITECTURE.md's line introduced fbc56d0 (2026-02-07) and never reworded — stale, not regressed — surviving doc passes on 04-22, 04-23 (deletion day), and 06-12 because ARCHITECTURE.md sat on no queue/SSE maintenance trigger.
- **Apparent authority:** Per the specimen's own authority ladder, the maintained dataflow docs outrank ARCHITECTURE.md here; the atlas (secondary) adds a trigger row and queues reconciliation rather than resolving it.
- **Apparent freshness:** dataflow-README last touched 2026-07-09 and disk-verified; ARCHITECTURE.md line stale since 2026-04-23.
- **Shared invariant:** Coexisting-path status must be truthfully labeled.
- **Local or universal:** The instance is local; the failure class — a doc named by no maintenance trigger goes silently stale — is universal.
- **Status:** open — resolution deferred to synthesis by design (deferred to the backlog by the specimen itself)

## CR-16 — JsonBlend defaults: three copies, no designated owner, habit-based lockstep
- **Competing rules/principles:** jsonblend-04, image2image-04 · P-freshness-live-truth-08 (vs the ownership rules of P-authority-ownership-03)
- **What disagrees:** The jsonblend pack states its defaults in three pack files with no designated owner copy among them (currently consistent — a latent drift surface), and the pack's lockstep refresh habit demonstrably lapsed for the 2026-07-07 v6b condense stage (documented in the dataflow docs and oracle atlas but not the pack) even though the documented default values themselves stayed accurate per archaeology. image2image-04's defaults block has never been stress-tested by an actual default change.
- **Apparent authority:** Undeclared among the three copies — that absence is the dispute.
- **Apparent freshness:** Pack last commit 2026-06-12 vs the adjacent feature landing 2026-07-07 elsewhere.
- **Shared invariant:** Multi-copy current-state snapshots need a designated owner copy and a mechanical (not habitual) refresh duty.
- **Local or universal:** Local instance; universal pattern.
- **Status:** open — resolution deferred to synthesis by design

## CR-17 — Playwright prohibition vs the sanctioned capture pack: policy split across two docs
- **Competing rules/principles:** image2image-09 vs the agents/playwright pack (services-17 context) · P-agent-conduct-13
- **What disagrees:** agents/image2image-json instructs "do not use Playwright in this repo unless explicitly requested" while agents/playwright is a sanctioned capture pack. Read together they are consistent (consent gating plus use-when/avoid-when scoping; the capture pack excludes itself as a normal verification path) — but neither document cross-references the other's stance, so an agent loading only one gets half the policy.
- **Apparent authority:** Both primary and current.
- **Apparent freshness:** Both current.
- **Shared invariant:** Browser automation in the shared environment only by explicit intent.
- **Local or universal:** Local conflict (documentation-topology gap rather than substantive disagreement, but a real split-policy hazard).
- **Status:** open — resolution deferred to synthesis by design

## CR-18 — Launcher invocation-policy asymmetry
- **Competing rules/principles:** integration-27 · P-agent-conduct-08
- **What disagrees:** Oracle and feature-integration launchers carry `allow_implicit_invocation: false` from creation (2026-03); the phase-gate launcher (2026-05-03, revised twice) has no policy block. Whether this is a deliberate stance or convention drift is [unknown]; no repo document discusses invocation policy at all.
- **Apparent authority:** All primary configuration; no documentary authority exists on either side.
- **Apparent freshness:** March-2026 convention vs May-2026 skill; none revisited.
- **Shared invariant:** Deliberate activation of heavyweight protocols.
- **Local or universal:** Local (harness-specific). Treat P-agent-conduct-08 as observed pattern, not doctrine.
- **Status:** open — resolution deferred to synthesis by design

## CR-19 — Consolidated: activation-model framing divergences inside merged principles
- **Competing rules/principles:** framing-level splits inside 22 itemized merges (count updated from "~20" at the 2026-07-12 index-regeneration recheck, after the consistency audit's P-FLT-05 line item was added); each was resolved locally by keeping the model that best fits the protected invariant — sometimes the minority framing; per-merge rationale in the group records — and none is substantive (the standing declaration exists constitutively while its read/write duty fires on a trigger or scales with risk). (Preamble reworded 2026-07-12 adjudication, consistency audit Finding 4: several line items kept a minority or judgment-based framing, so "better-evidenced" misdescribed them.) Affected merges and their local resolutions:
  - P-authority-ownership-03 (root-02, services-04 trigger vs domain-02, figma-03 always) — kept always-active
  - P-verification-evidence-01 (oraclegov-06, oraclegov-11, decisions-03 trigger vs gov-02, integration-01 always) — kept always-active
  - P-verification-evidence-03 (integration-06 risk-scale vs gov-19, oraclegov-12 always) — kept always-active
  - P-change-propagation-08 ⟵ merged P-verification-evidence-06 at the 2026-07-12 adjudication (gov-16 always vs integration-25 trigger) — kept trigger-activated (better-evidenced, machine-enforced)
  - P-verification-evidence-09 (domain-03 always vs domain-18, figma-23 trigger) — kept always-active
  - P-verification-evidence-15 (root-03 always vs domain-13 trigger) — kept trigger-activated for the guard practice; boundary invariant remains constitutional
  - P-change-propagation-01 (integration-07, oraclecontent-24 always vs gov-04 trigger) — kept trigger-activated
  - P-structured-maps-03 (root-09 always vs dataflow-05, services-09 trigger) — kept always-active
  - P-structured-maps-07 (dataflow-02 always vs figma-13 trigger) — kept always-active
  - P-freshness-live-truth-01 (services-01, jsonblend-12 always vs oraclecontent-06, dataflow-16, image2image-05 risk-scale vs gov-21 trigger) — kept risk-scale-dependent
  - P-freshness-live-truth-05 (dataflow-10, figma-17 always vs the kept model) — kept trigger-activated; the bump duty is event-driven (line added 2026-07-12 adjudication, consistency audit Finding 3 — the record's "divergence logged" pointer previously had no line item here)
  - P-freshness-live-truth-06 (dataflow-15 trigger vs gov-13, domain-10 risk-scale) — kept risk-scale-dependent with the trigger nested
  - P-provenance-records-01 (gov-08, decisions-02 always vs oraclegov-08 trigger) — kept always-active with the write duty triggered
  - P-provenance-records-07 (decisions-07 trigger vs oraclecontent-13 always — introduced by the assembly-time cross-group merge) — kept trigger-activated
  - P-agent-conduct-01 (gov-17 always vs integration-14 trigger) — kept always-active
  - P-agent-conduct-13 (oraclecontent-18, services-17 risk-scale vs image2image-09 trigger) — kept risk-scale-dependent
  - P-routing-doc-structure-02/-06/-07/-09/-11 (oraclegov-04, domain-07, image2image-02, jsonblend-01, services-12; oraclecontent-01, integration-10; domain-08, services-03; jsonblend-11, figma-18; root-04, integration-03) — better-evidenced model kept in each
  - P-interpretation-pitfalls-13 (oraclecontent-16 risk-scale vs jsonblend-13 trigger) — kept risk-scale-dependent; read-side obedience noted as trigger-shaped
- **What disagrees:** Whether a norm is a standing constitutional stance, a trigger-fired duty, or a risk-scaled condition — the recurring write-duty vs read-duty ambiguity.
- **Apparent authority / freshness:** Varies per merge; recorded in each group record. No substantive invariant is disputed anywhere.
- **Shared invariant:** In every case both framings protect the identical invariant.
- **Local or universal:** Universal as a modeling question; trivial in local consequence. The framework phase should adopt a single convention (e.g., "invariant constitutional; duties trigger-shaped; existence conditions risk-scaled") rather than re-litigating per principle.
- **Taxonomy adopted (2026-07-12 adjudication, § F1):** the convention this entry requested now exists — see PRINCIPLE_INVENTORY.md § "Activation taxonomy, revised 2026-07-12" (constitutional / artifact-conditional / event-triggered duty / risk-scale-conditional / phase-dependent, with each re-annotated record separating its existence condition from its duty trigger). ~30 records were reclassified under it at adjudication stage F, each Activation line preserving "(previously: X)"; the per-merge local resolutions itemized above stand as the historical record of the pre-taxonomy state.
- **Status:** **resolved 2026-07-12** (user-approved checkpoint amendment) — the requested convention exists and has been applied; the itemized per-merge divergences remain recorded here and in the group records as framing history only. No further synthesis action required beyond using the adopted taxonomy.

---

## Dismissed signals

Signals reviewed and excluded from the open register, with reasons. Historical labels preserved; the underlying evidence remains in the group records.

1. **gov-19/oraclegov-12/integration-06 vs integration-16** (smallest-sufficient vs full re-verification) — resolved by deliberate two-tier maker/checker design in the phase-gate skill; both halves must be preserved together (VE-03/VE-13), no winner needed.
2. **integration-05 vs integration-06/oraclegov-12** (proportionality vs mandatory guards) — resolved by explicit risk scaling within the same primary document (VE-03/VE-04); default-plus-hardened-surfaces is design, not conflict.
3. **figma-23 README-vs-exports** ("no example exports tracked" vs a tracked patch payload) — RESOLVED by git archaeology [documented]: the tracked payload is empty ("operations": []) and self-described as a local review artifact; the README remains accurate on its own terms.
4. **root-10** (hand-maintained prompt inventory vs live enumerator pointers) — historical, resolved by the 2026-07-12 retirement; decay measured (~16 days accurate, ~5.4 months stale) and preserved as evidence in FL-04.
5. **root-15 / gov-09** (append-only session log vs selective provenance) — historical, resolved by 2026-07-12 tombstoning; failure arc preserved as PR-21.
6. **root-16** (LOCKED "sole provider is Gemini CLI" vs multi-provider reality) — historical, resolved by retirement; the lesson (authority from designation + freshness, never typography; locks need unlock protocols) preserved as PR-22.
7. **root-17** (GEMINI reroute banner vs archived handoff protocol) — historical; the fresher banner took precedence until both were retired together 2026-07-12.
8. **root-14** (bootstrap protocol vs current authority model) — historical, resolved by the documented 2026-07-12 stub-and-archive retirement; preserved as AC-22.
9. **decisions-06 origin story** (04-26 archaeology failure → rejected-alternatives practice) — evidence-hygiene correction, not a rule conflict: the causal link was downgraded to unknown by archaeology; do not promote the origin story downstream.
10. **gov-22 vs figma-11 overlap** — shared deep invariant but deliberately NOT merged, to keep gov-22's recent-synthesis-only status flaggable (PR-16 vs PR-15); an adjudication, not a disagreement.
11. **decisions-11/image2image-13 vs services-08 overlap** — adjudicated: change-verification baseline (IP-10) and runtime triage baseline (IP-11) protect different activities; residual risk (the duplicated, undated lint baseline can diverge) is logged inside IP-10.
12. **domain-11 vs services-14 write-trigger evidence tension** — both retrospective batch seeding and incremental accretion are documented paths into compliance with IP-07; no source contradicts another.
13. **services-01** (guide prose snapshot + config.yaml vs live runtime) — resolved in-document by explicit subordination (snapshot = expected default, live endpoint = truth); FL-01 preserves both halves.
14. **services-10** (guides hardcode machine paths while artifacts must not) — scoped, deliberate asymmetry between durable artifacts and this-machine operator docs (SM-15); consistent by construction.
15. **dataflow-08 vs figma-15 rigor disparity** — a disparity, not a disagreement: both sides authoritative for their own artifact, and the secondary layer acknowledges the gap and proposes a validator; carried as evidence inside SM-10 (and the enforcement gap itself is registered via CR-06).
16. **figma-24** (Figma four-artifact co-update set) — recent-synthesis-only authority caveat with no contradicting practice (prior coverage admitted inconsistent); flag carried inside CP-04, which has independent primary support.
17. **jsonblend-11** ("subordinate to the maintained main guides" wording) — compatible strengthening by the synthesis layer (exemption implies lower authority); flagged as recent-synthesis-only in RD-09, not a contradiction.
18. **gov-15 vs dataflow-14** (tests grouped in tier 1 vs tests-after-runtime ordering) — a refinement within the tier, not a contradiction; both put runtime first (CP-06).
