# Phase 4 traceability review — trace-forward (inventory → portable)

Reviewer: trace-forward. Date: 2026-07-12.
Direction audited: every approved inventory record → its claimed landing site in `portable/`. Question: was anything approved lost, distorted, or dispositioned to a place that does not contain it?

## Method

1. Read the full portable corpus (all five files) and `inventory/DISPOSITION.md`.
2. Worked group file by group file through all 125 active principles (`inventory/groups/*.md`), checking each pid's protected invariant, load-bearing statement clauses, stated dormancy/non-applicability conditions, rescope notes, and do-not-generalize flags against the portable text at the disposition's claimed `where`.
3. Checked the 8 excluded records (`inventory/EXCLUDED.md`) for resurrection as portable mandates, and confirmed their sanctioned residue routings are the only trace.
4. Checked all 18 open `CONTRADICTION_REGISTER.md` entries for the universal rule each was deferred to synthesis to state.
5. Verified the 7 merge stubs land through their canonical pids, and re-verified the six assembler-resolved rows and three drafter-flagged orphan confirmations named in DISPOSITION § Phase 4 attention items.
6. Calibrated caveat-handling findings against the user-approved constraints in `CHECKPOINT.md` (three amendments; § 6 do-not-generalize list) and the Phase 3 `synthesis-spec.md`.

Coverage tally: authority-ownership 9/9 · verification-evidence 11/11 · change-propagation 10/10 · structured-maps 15/15 · freshness-live-truth 7/7 · provenance-records 25/25 · agent-conduct 20/20 · routing-doc-structure 14/14 · interpretation-pitfalls 14/14 = **125/125 active pids checked**. 8/8 exclusions checked. 18/18 open CRs checked. 7/7 merge stubs checked.

## Headline result

**No approved principle is lost.** Every active pid's protected invariant is present in the portable corpus at (or reachable from) its dispositioned site, at recognizable strength. All disposition `where` claims resolve to real sections that actually carry the claimed content — no unhonored dispositions were found. The six assembler-resolved rows (VE-05, VE-11, VE-15, PR-01, VE-12, VE-14) and the three drafter-flagged CORE confirmations (VE-04 in kernel principle 5; AC-14 as "Enumerate and machine-enforce the protected core"; AC-18 as "Gate inbound lower-trust output") all verify present. The repaired PR-01 bullet ("Temporal segregation — in force from the first document") contains no dangling kernel cross-reference.

The findings below are one material caveat-handling gap (major) and four instances of dropped or diluted secondary caveats (minor). None rises to a blocker.

## Findings

### F1 (major) — Recent-synthesis-only content ported without its untested status stated

`CHECKPOINT.md § 6` (user-approved): "**Recent-synthesis-only content** (§ 3) ports only with its untested status stated." The portable corpus carries this content with no untested-status statement anywhere (no hedge, no strength qualifier; grep for untested/unproven/hypothesis over `portable/` is empty):

- **P-authority-ownership-08** → STRUCTURES.md § Mirrors And Derived Copies ("Derived material is non-authoritative unless labeled" + "Governance artifacts enter version control before being relied on"). The group record demands the flag stay visible ("the synthesis layer's generalization hypothesis over primary precedents, unproven as a general rule"); the bullet reads at the same authority as its heavily-evidenced neighbors.
- **P-provenance-records-16** → METABOLISM.md § When Not To Add Process (N3 form (a) known-gaps backlog; N2 automation admission rule — the restored clause is itself flagged "recent-synthesis-only, like its parent" in the group record). Both are stated at full strength.
- Flagged **sub-component**: the explicit placeholder-anchor ban (P-structured-maps-06) → STRUCTURES.md § Maps And Inventories, "Honest anchors" ("fake-precise placeholders are forbidden"), stated flat. (The other four flagged sub-components were handled correctly by *not* porting them: the 8-rung total order, the four-artifact co-update set, and the nine-condition conjunction do not appear; the "subordinate" wording is re-derived analytically as "yield to the maintained tier on conflict," which the disposition defensibly grounds in the no-upkeep exemption.)

Context and disposition rationale: DISPOSITION notes "Recent-synthesis-only status noted; carried as a conditional labeling rule, not history" (AO-08) and "neutralized by analytic rationale (no historical claim made)" (PR-16). That reading is in tension with the checkpoint wording ("ports only with its untested status stated"), and the synthesis-spec's zero-residue / analytic-only rules (§ 4–5) never authorize dropping the requirement — the spec simply never instructs drafters how to satisfy it, so it fell through. The flags survive only in `_provenance/`, which the portable corpus's adopters never see.

Suggested repair (cheap, residue-free): one analytic strength hedge per site — e.g., "this rule is newer and less field-tested than its neighbors; audit it early (METABOLISM.md § Rule Audit)" — or an explicit user sign-off recording the analytic-neutralization convention as a sanctioned amendment to CHECKPOINT § 6.

### F2 (minor) — P-verification-evidence-05: two statement clauses thinned in the "adapted" port

Disposition: adapted → STRUCTURES.md § Executable Guards. The core (change-class-scoped runnable checks, run around the change plus periodic global runs, committed checks over checklists) is carried. Two clauses of the post-rescope statement are only approximated:

- "**every edit session — including doc-only edits — closes with a minimum mechanical check**": the portable only has guard-conditioned checking ("Guards run after each edit to their artifact") and the honesty gate; the universal minimum-mechanical-closer duty is absent. The record's mechanism line lists the specimen's universal closer as mechanism, but the clause itself is statement text, not flagged mechanism-only — so the narrowing is not fully licensed by the record's own flags.
- "**embedded runnable command lines are themselves volatile maintained content and need an owner and a refresh trigger**": covered only diffusely by "Prescribe only what runs" (Executable Guards) + "The refresh procedure is itself a maintained surface" (Freshness Machinery) + "Verification recipes… dated and owned" (Maps And Inventories). The specific command-map-is-documentation-with-a-freshness-liability point is not stated where the disposition claims it is.

### F3 (minor) — P-verification-evidence-14: single-incident evidence caveat dropped

The group record's assembler instruction: "evidence is a single instance; weight this as a promising practice, not an established norm." The portable states zero-context review as a full-strength Owner Documents constitution bullet (duty trigger: a substantial new document set lands) — indistinguishable in strength from multiply-evidenced neighbors, and in tension with the corpus's own METABOLISM B2 ("one incident justifies an entry, not a mandate"). The orchestrator's 2026-07-12 fix restored the content (correct — the earlier narrowing was a flagged loss) but restored it without the weight caveat.

### F4 (minor) — P-freshness-live-truth-08: fork-naming clause of the invariant not carried at its site

The record's protected invariant has three legs: (1) snapshot equals live policy as of last refresh, (2) **"every fork in default policy is named with its backward-compatibility rationale"**, (3) per-instance artifact backstop outranks the snapshot. Legs 1 and 3, the multi-copy owner-copy rule, and the mechanical-not-habitual refresh duty (CR-16) are all carried in "Volatile defaults as governed snapshots." Leg 2 is absent from that bullet and only diffusely inferable from "Intentionality markers" (Document Content Standards) and "Version-forked layers" (Owner Documents) — neither names default-set forks. The do-not-change-one-set-assuming-it-updates-the-other failure is likewise uncarried in specific form.

### F5 (minor) — P-agent-conduct-08: register caveat "observed pattern, not doctrine" not reflected

CR-18 (open, local): "Treat P-agent-conduct-08 as observed pattern, not doctrine" — deliberateness of the specimen practice is undetermined. The portable envelope bullet ("Heavyweight protocols are explicitly invoked") states the rule at the same strength as its well-evidenced siblings. DISPOSITION says the "weak-provenance caveat [is] handled by conditional phrasing," but the conditional phrasing present is an existence condition (a governed entry surface exists), not an evidentiary hedge. Low stakes — the rule is analytically sound and envelope rules are conditional by construction — but the register caveat left no trace.

## Exclusion check — 8/8 clean

No excluded record's content appears as a portable mandate; each residue routing is honored and is the only trace:

- **VE-07** (diagnosis ordering): no artifact-first diagnosis-order mandate anywhere; the routing residue lives only in "One executable home per recurring procedure" (owned by AO-07). Clean.
- **VE-08** (status flag ≠ success): only the sanctioned residue — "never claim completion from superficial signals — a document that renders is not a document that is true" (kernel 4, owned by CP-08). No consumer-fidelity run-verification mandate. Clean.
- **VE-10** (reproduction pinning / masking variables): absent entirely. Clean.
- **VE-16** (labeled eval set): absent; residues live where routed (Measurement honesty ← PR-05; Curation economics ← rescoped SM-16). Clean.
- **VE-17** (numeric evidence gate for tuning): absent. METABOLISM B2's evidence bar is spec-mandated framework content about *rule* strength (checkpoint/spec § Birth), not a resurrection of the product-tuning gate — different object. Clean.
- **AC-06** (one bounded increment / WIP limit): absent; residues only via CP-07 (attributable diffs), CP-10 (realignment as own scoped task), AC-09 (repair scoped to rejected set). Clean.
- **AC-07** (most-supervised automation defaults): absent; kernel 9/10 defaults are AC-02/AC-03 content (active pids), not AC-07's autonomy-knob policy. Clean.
- **AC-19** (metered budget frugality): no frugality/batching/cache-reuse mandate. "Metered resources"/"spend money" in the Safety Envelopes is AC-13's own consent content (present in that record's statement); degradation-reported-never-silent lives in CP-08's gate and the Optional-externals bullet (VE-12), both sanctioned. Clean.

## Contradiction register — 18/18 open entries carried

Each open entry's universal rule is stated in portable terms at the site the spec assigned (or, for local entries, the universal pattern behind them is stated):

| CR | Universal rule in portable |
|---|---|
| CR-01 | Mirrors § "Declared direction, per pack" (undeclared direction is itself drift; sibling packs can invert) |
| CR-02 | Entry Layer § "The duplication boundary" (a report restating an owner must be a labeled dated snapshot) + Owner Documents decay mode |
| CR-03 | Entry Layer § "The duplication boundary" (pointers may replicate; facts may not) — boundary now explicitly stated |
| CR-04 | Entry Layer decay modes (routing lists rot when authority moves; redirect stubs are the compensating control; members without a stub absorber mislead) |
| CR-05 | Propagation Loop step 6 (atomic where cheap; bounded-lag reconciliation as guaranteed backstop; gate names the lag) + METABOLISM A3 |
| CR-06 | Maps § "Validated at every claim granularity" + Executable Guards § "Cover every claim class at gate granularity" (file-granularity co-update ≠ finer-granularity fidelity) |
| CR-07 | Executable Guards § "Contested counts mean no validator exists" (cite neither number as exact) |
| CR-08 | Freshness § "Stamps carry declared semantics and a bump trigger — or are omitted" |
| CR-09 | Freshness § "Choose the freshness anchor by coupling" (the missing selection rule, stated) + era-boundaries coupling clause |
| CR-10 | Executable Guards § "Prescribe only what runs" + Freshness § "A date alone is not proof" |
| CR-11 | Provenance § "Corrections carry revision markers" + METABOLISM A6 |
| CR-12 | METABOLISM A5 (marker + re-evaluation mechanism; naked marker is a placebo) + A4 warning sign |
| CR-13 | Provenance § "Recency layers are dated and pruned" |
| CR-14 | METABOLISM N1 (genuinely-new-owner criterion; "a document that declares itself the exception is making a claim to be tested") |
| CR-15 | Propagation Loop § "Every document sits on a named trigger" |
| CR-16 | Freshness § "Volatile defaults as governed snapshots" (one designated owner copy; mechanical, not habitual, refresh duty) |
| CR-17 | (local) consent gating: Safety Envelopes § "Consent-gated perturbation"; split-policy hazard: Owner Documents § "Shared boundaries, documented on both sides" |
| CR-18 | (local) Procedure Homes § "Heavyweight protocols are explicitly invoked" — but see F5 on the dropped evidentiary caveat |

CR-19 is resolved (activation taxonomy) and needs no portable statement; the taxonomy itself is carried at STRUCTURES § How Structures Earn Their Existence.

## Merge stubs — 7/7 carried through canonicals

VE-06→CP-08 (kernel 4 + Loop step 5) · SM-01→CP-04 (sync key, step 3) · RDS-12→CP-07 (extend-don't-create, kernel 7 + N1) · IP-08→PR-10 (D3's pinned reproduction conditions + exhausted remedies) · FL-07→IP-03 (write-side change-event anchoring, Document Content Standards § Era boundaries + the Freshness anchor-selection rule) · RDS-16→PR-08 (Scope qualifiers) · RDS-17→PR-07 (Operational takeaways). All present.

## Spot-verified strengths worth recording

- Do-not-generalize flags (5) are all honored: SM-09 hotspot lists carry "derive yours…; never import another project's"; PR-18's silent-revision mechanism is not ported (revision markers mandatory); PR-23 appears only as B6's dated-owned-indexed duty, not as an independent rule; AC-22 ports as the D4 epoch-scoped-protocols lesson only; IP-12 carries "Port this principle, never a specific recipe — recipes are environment-bound."
- Amendment 1 honored: no measured decay numbers in `portable/`; qualitative decay modes plus the measure-your-own instruction are present (STRUCTURES § How Structures Earn Their Existence; ADOPTION § Drift assessment step 5).
- Dormancy/non-applicability conditions survived compression: labeled-aspirational exception (kernel 3), authored-is-all-there-is (kernel 6), deliberate-versioning designation (kernel 11), low-stakes-solo dormancy (approver/implementer), regenerable-data dormancy (preview-first), zero-cost-recovery dormancy (baselines), trusted-same-repo dormancy (artifact integrity), this-machine operator-guide exemption (portable locations).
- The three drafter-flagged CORE pids (VE-04, AC-14, AC-18) confirmed present at their stated homes, as DISPOSITION asserts.

## Verdict

Trace-forward passes with one major finding. The portable corpus carries all 125 approved principles' invariants faithfully — including every rescope, clause split, and merged theme — honors all 8 exclusions, and states all deferred universal resolutions. The single material defect is procedural fidelity to the approved checkpoint: recent-synthesis-only content (AO-08, PR-16, and the placeholder-ban sub-component of SM-06) ports at full strength with no untested-status statement, contrary to CHECKPOINT § 6. Four minor caveat/clause dilutions (VE-05, VE-14, FL-08, AC-08) are worth one cheap editing pass but distort no invariant.
