# PRINCIPLE_INVENTORY — Master index of consolidated upkeep principles

Assembled 2026-07-12 from the nine theme-group consolidation files; regenerated the same day after the Phase 2 strict-audit adjudication (see Methodology § 2026-07-12 strict-audit revision). This index is a routing layer, not a second source of truth: every full record (statement, sources, invariant protected, failure prevented, historical origin with evidence labels, mechanism-vs-principle analysis, conflicts) lives in the linked group file.

## Methodology

- **Pipeline.** Twelve per-cluster extraction files (plus six git-archaeology files) (`extraction/*.md`, drawn from the read-only specimen repo `~/projects/prompthelper-local` plus git archaeology) were consolidated into nine theme groups (`inventory/groups/*.md`); this index was then assembled from those group files with a cross-group deduplication pass.
- **2026-07-12 strict-audit revision.** After assembly, seven Phase 1 audits (evidence, coverage, consistency, active-source, scope, dedup, activation) produced 95 findings, all adjudicated the same day in `audits/phase2-adjudication.md` (93 accepted, 1 rejected with the auditor's own fallback applied, 1 modified) and applied in staged passes logged action-by-action in `audits/phase2-fixes.md`. Net effect on this index: 8 records excluded as outside the mission's scope (roster and residue routing in `inventory/EXCLUDED.md`), 5 records absorbed by merges (P-verification-evidence-06 → P-change-propagation-08; P-structured-maps-01 → P-change-propagation-04; P-routing-doc-structure-12 → P-change-propagation-07; P-interpretation-pitfalls-08 → P-provenance-records-10; P-freshness-live-truth-07 → P-interpretation-pitfalls-03), 3 clause splits (moves between existing records; no new pids), 11 statements rescoped to the mission, and the activation taxonomy revised (see § Activation taxonomy) with ~30 records reclassified. Traceability is preserved everywhere: absorbed records are one-line MERGED INTO stubs, excluded records keep their full bodies under exclusion banners, rescoped records keep their pre-rescope statements verbatim, and every reclassified Activation line preserves its old value as "(previously: X)". Active count moved 138 → **125**; this index was regenerated wholesale from the group files after all edits landed.
- **ID scheme.** `P-<group-name>-NN`, numbered within each group in the order the group file presents them. Rule ids cited in records (`gov-NN`, `oraclegov-NN`, `figma-NN`, …) refer to extraction-layer rules; every extraction rule id is carried by exactly one principle's `Merged from` field (composite rules such as gov-17 are the noted exceptions, split by clause).
- **Cross-group merges performed at assembly (2):**
  1. `P-routing-doc-structure-17` (oraclecontent-13, operational-takeaway distillation) merged into **P-provenance-records-07** (decisions-07) — same labeled-distillation authoring convention in two document families; the provenance record has the documented, dated origin.
  2. `P-routing-doc-structure-16` (oraclecontent-11, state-and-deny overgeneralization) merged into **P-provenance-records-08** (decisions-14) — same scope-qualifier invariant and mechanism; the 2200-cap qualifier is literally the same sentence recorded in both homes; the provenance record has the documented, dated origin.
  The losing records are one-line stubs in `inventory/groups/routing-doc-structure.md`. Five further merges were executed at the 2026-07-12 adjudication under the same stub convention (see the strict-audit revision entry above), for 7 merge stubs in total. Notably NOT merged: gov-22 (P-provenance-records-16) and figma-11 (P-provenance-records-15) share a deep invariant but merging would launder gov-22's recent-synthesis-only status behind figma-11's primary support — kept separate per the consolidator's flag; and P-structured-maps-13 was NOT merged into P-change-propagation-03 (dedup MERGE-4 rejected — totality-across-classes vs completeness-within-one-class's-blast-radius; mutual cross-references added instead).
- **Source-class convention.** "Secondary" means the three untracked 2026-07-12 synthesis files (AGENTS.md, UPKEEP_ATLAS.md, AGENT_DOCUMENTATION_UPKEEP_REPORT.md), always counted as ONE source regardless of repetition among them. Everything else — tracked docs, code, config, templates, git history, working-tree stubs/archives — is primary. "Both" = at least one primary source plus secondary restatement.
- **Shared-mechanism caution (2026-07-12 adjudication).** Two specimen artifacts are single mechanisms/sources cited by multiple principles and must never be counted as independent corroboration: the oracle HEADLESS_PROTOCOL.md `Confidence:` / `Verified against:` response fields (cited as the operative mechanism by P-verification-evidence-02, P-agent-conduct-11, and P-freshness-live-truth-02) and UPKEEP_ATLAS.md § 2 "Verify present behavior" (the single secondary source behind P-verification-evidence-01/-03 and P-freshness-live-truth-01/-02). One template and one sentence — however many principles legitimately cite them as sources for different rule ids.
- **Scope tiers (2026-07-12 adjudication).** Every active principle carries a mission-scope tier. Index-level declaration: any active record **without** an explicit `Scope tier` line is **CORE** — directly in mission scope. The KEEP-BORDERLINE records (phase1-scope-audit B1–B7, 28 pids) carry an explicit `Scope tier: SUPPORTING` line stating the one-sentence argument that keeps them in scope; P-provenance-records-23 carries `SUPPORTING (demoted; evidence vestigial)`. Eight records are excluded from portable scope entirely (exclusion banners in their group files; roster and reasons in `inventory/EXCLUDED.md`) — mission-scope decisions, not judgments that the principles are wrong.
- **Historical-claim labels** (documented / corroborated / inferred / unknown) are preserved verbatim inside the group records; nothing in this index promotes an inference to fact.
- **Conflicts** are indexed separately in `CONTRADICTION_REGISTER.md` (18 open entries + 1 resolved + 18 dismissed signals). Open entries carry status "open — resolution deferred to synthesis by design"; CR-19 was resolved at the approved Phase 2 checkpoint (2026-07-12) by the adoption of the revised activation taxonomy it requested.

## Activation taxonomy, revised 2026-07-12

Adopted at the Phase 2 adjudication (`audits/phase2-adjudication.md` § F1, accepting the activation audit's root-cause finding; cross-referenced from CONTRADICTION_REGISTER.md CR-19, which itself requested a single convention). Litmus test: **if a rule's object is the agent's own behavior, it is constitutional; if its object is an artifact class, it activates when the first member of that class exists.** Each re-annotated record separates its **existence condition** (when the rule comes into force at all) from its **duty trigger** (the event that fires its duty once in force).

- **constitutional** — object is the agent's own conduct or epistemics; binds every task from the first commit of any project; no existence condition. (Legacy label: `always-active`.)
- **artifact-conditional** — object is an artifact class; dormant until the first member exists, standing constitution of that artifact thereafter; retired with it. (Subtype of trigger-activated: the trigger is the artifact's creation.)
- **event-triggered duty** — fires per observable event (unchanged from `trigger-activated`).
- **risk/scale-conditional** — in force only under stakes/volatility/topology conditions (unchanged from `risk-scale-dependent`).
- **phase-dependent** — genuinely maturity-bound, reserved for rules whose *lesson* is epoch-scoped (e.g., P-provenance-records-21).

Reclassifications under this taxonomy (~30, per adjudication § F2) are marked on each record's Activation line and preserve the old value as "(previously: X)". Group-file activation lines that were NOT reclassified keep their legacy labels, which map onto the taxonomy as noted above; the per-group tables below reproduce each record's Activation value as written. Two special cases: P-agent-conduct-12 is split (epistemic half constitutional; pairing/labeling duty artifact-conditional), and the former `possibly-unnecessary` classification is retired — its only holder, P-provenance-records-23, is now event-triggered and demoted per the adjudication's MODIFIED resolution. The reclassifications proposed for P-agent-conduct-07 and P-verification-evidence-17 were mooted by their A1 exclusions (noted in `inventory/EXCLUDED.md`); the notes for merged P-verification-evidence-06 and P-routing-doc-structure-12 were applied to their post-merge homes (P-change-propagation-08 and P-change-propagation-07 respectively).

## Summary statistics

**125 active principles** across 9 groups (140 records minus 7 merge stubs — 2 assembly-time, 5 adjudication-time — minus 8 excluded records). Per group: authority-ownership 9 · verification-evidence 11 · change-propagation 10 · structured-maps 15 · freshness-live-truth 7 · provenance-records 25 · agent-conduct 20 · routing-doc-structure 14 · interpretation-pitfalls 14.

| Activation model (taxonomy revised 2026-07-12 — see § Activation taxonomy) | Count |
|---|---|
| constitutional (legacy label: always-active) | 12 |
| artifact-conditional | 24 |
| event-triggered duty (legacy label: trigger-activated) | 76 |
| risk/scale-conditional (legacy label: risk-scale-dependent) | 10 |
| phase-dependent | 3 |
| possibly-unnecessary | 0 (classification retired) |

*Activation table recomputed 2026-07-12 (adjudication stage F) and re-verified against the group files at the stage-5 index regeneration, over the 125 post-adjudication active principles — merge stubs and the 8 excluded records are not counted. P-agent-conduct-12 is split (epistemic half constitutional, duty half artifact-conditional) and is counted once, under constitutional. Legacy labels on unreclassified records map onto the taxonomy per § Activation taxonomy. Phase-dependent survivors: P-provenance-records-21, P-agent-conduct-22, and P-routing-doc-structure-07 — the adjudication's expected shape (§ F3) listed two, but P-routing-doc-structure-07 was confirmed phase-dependent by the activation audit and appears in no § F2 reclassification list, so it stands.*

| Net source class | Count |
|---|---|
| primary only | 84 |
| both (primary + 2026-07-12 secondary) | 39 |
| secondary only | 2 |

*Source-class table recomputed 2026-07-12 (stage-5 index regeneration) over the 125 active principles. Previous state (138 active): 94 / 42 / 2 — the 13 records removed from the active set were 10 primary (the 8 exclusions plus merged P-freshness-live-truth-07 and P-interpretation-pitfalls-08) and 3 both (merged P-verification-evidence-06, P-structured-maps-01, P-routing-doc-structure-12); their source material was inherited by the canonical records per the merge convention.*

| Mission-scope tier (2026-07-12 adjudication) | Count |
|---|---|
| CORE (default — every active record without an explicit tier line) | 96 |
| SUPPORTING (explicit per-record line with the in-scope argument) | 29 |
| EXCLUDED (full records retained under banners; see inventory/EXCLUDED.md) | 8 |

*The 29 SUPPORTING records are the 28 KEEP-BORDERLINE pids (phase1-scope-audit B1–B7) plus P-provenance-records-23, demoted per the active-source audit (`SUPPORTING (demoted; evidence vestigial)`). CORE + SUPPORTING = the 125 active principles; the 8 EXCLUDED records are outside the portable set entirely.*

- **Recent-synthesis-only: 2** — P-authority-ownership-08 (derived material non-authoritative unless labeled) and P-provenance-records-16 (known-gaps backlog). Both are one day old, untracked, and have survived zero maintenance cycles. Additionally, five otherwise-supported principles carry recent-synthesis-only **sub-components** that must stay flaggable: the 8-rung total order in P-authority-ownership-01 (only the distributed partial orderings are tracked); the Figma four-artifact co-update set in P-change-propagation-04; the nine-condition completion conjunction in P-change-propagation-08; the explicit placeholder-anchor ban in P-structured-maps-06; the explicit "subordinate" wording in P-routing-doc-structure-09.
- **Do-not-generalize: 5** — P-structured-maps-09 (hotspot list is pure local knowledge), P-provenance-records-18 (silent in-place revision presumes single-maintainer topology), P-provenance-records-23 (undated root scratch file is the anti-pattern the specimen outgrew), P-agent-conduct-22 (retired 2026-era stateless-executor protocol), P-interpretation-pitfalls-12 (WSL/Chromium flag block is environment-entangled). In each case an underlying principle ports; the mechanism must not.
- **Retired principles preserved as lessons: 3** — P-provenance-records-21 (append-only session log), P-provenance-records-22 (locks without unlock protocols), P-agent-conduct-22 (bootstrap loop). Statements lead with the portable lesson rather than the retired rule (P-agent-conduct-22's lesson is the retirement arc of an epoch-scoped protocol, so its statement leads with that lesson and keeps the protocol shape as context — softened 2026-07-12 per the consistency audit).

---

## authority-ownership — [inventory/groups/authority-ownership.md](inventory/groups/authority-ownership.md)

| pid | title | scope tier | activation model | net source class | recent-only | do-not-generalize |
|---|---|---|---|---|---|---|
| P-authority-ownership-01 | Maintain an explicit authority ordering over sources, with runtime reality above all prose | CORE | always-active | both | no (total-order form flagged) | no |
| P-authority-ownership-02 | One owning document per topic; every other document routes to the owner instead of restating it | CORE | artifact-conditional (previously: always-active) | both | no | no |
| P-authority-ownership-03 | Designate one canonical source for every fact or contract that exists in multiple artifacts; label all other copies derived | CORE | artifact-conditional (previously: always-active) | primary | no | no |
| P-authority-ownership-04 | Author in one canonical location; deployed mirrors are derived, synced directionally, and parity-verified before completion | CORE | trigger-activated | both | no | no |
| P-authority-ownership-05 | Orientation and synthesis layers are compressed indexes — route to evidence, never become a second source of truth | CORE | artifact-conditional (previously: always-active) | both | no | no |
| P-authority-ownership-06 | Project-owned policy outranks external or generic guidance; consult adjuncts only after the native ownership path is mapped | CORE | trigger-activated | both | no | no |
| P-authority-ownership-07 | Give each recurring inspection procedure one canonical executable home; documentation routes to the tool instead of restating its steps | SUPPORTING | trigger-activated | primary | no | no |
| P-authority-ownership-08 | Derived, generated, exported, ignored, or mirrored material is non-authoritative unless explicitly labeled | CORE | artifact-conditional (previously: always-active) | secondary | **yes** | no |
| P-authority-ownership-09 | Own entitlement-gated integration state locally; treat vendor-mechanism adoption as sync-from-local plus readback verification | SUPPORTING | risk-scale-dependent | primary | no | no |

## verification-evidence — [inventory/groups/verification-evidence.md](inventory/groups/verification-evidence.md)

| pid | title | scope tier | activation model | net source class | recent-only | do-not-generalize |
|---|---|---|---|---|---|---|
| P-verification-evidence-01 | Verify current reality before documenting, asserting, or editing it | CORE | always-active | both | no | no |
| P-verification-evidence-02 | Transmit epistemic status with every claim | CORE | always-active | primary | no | no |
| P-verification-evidence-03 | Right-size verification — smallest sufficient path, end-to-end floor, explicit stop rule | CORE · rescoped 2026-07-12 | always-active | both | no | no |
| P-verification-evidence-04 | High-stakes shared contracts get mandatory, non-optional verification gates | CORE · rescoped 2026-07-12 | risk-scale-dependent | primary | no | no |
| P-verification-evidence-05 | Ship executable, change-class-scoped verification and run it around the change | CORE · rescoped 2026-07-12 | trigger-activated | primary | no | no |
| P-verification-evidence-06 | MERGED INTO P-change-propagation-08 (2026-07-12 adjudication) | — | — | — | — | — |
| ~~P-verification-evidence-07~~ | ~~Instance evidence before code inference — ordered, artifact-first diagnosis~~ | **EXCLUDED** (A1; see inventory/EXCLUDED.md) | ~~trigger-activated~~ | ~~primary~~ | ~~no~~ | ~~no~~ |
| ~~P-verification-evidence-08~~ | ~~A status flag is not success evidence — verify at consumer fidelity~~ | **EXCLUDED** (A1; see inventory/EXCLUDED.md) | ~~trigger-activated~~ | ~~primary~~ | ~~no~~ | ~~no~~ |
| P-verification-evidence-09 | Observed reality outranks authored belief; never fabricate provenance, examples, or evidence class | CORE | always-active | both | no | no |
| ~~P-verification-evidence-10~~ | ~~Pin reproductions to the production path and neutralize masking variables~~ | **EXCLUDED** (A1; see inventory/EXCLUDED.md) | ~~trigger-activated~~ | ~~primary~~ | ~~no~~ | ~~no~~ |
| P-verification-evidence-11 | Simulate minimally, purpose-restricted, and disclose every simulation in the record | CORE · rescoped 2026-07-12 | trigger-activated | primary | no | no |
| P-verification-evidence-12 | Probe external capability at use time; degrade only through declared, reported paths | CORE · rescoped 2026-07-12 | trigger-activated | primary | no | no |
| P-verification-evidence-13 | Delegated-work reports are testimony — approvers re-verify against ground truth | SUPPORTING | trigger-activated | primary | no | no |
| P-verification-evidence-14 | Test new documentation against a zero-context reader before calling it done | CORE | trigger-activated | primary | no | no |
| P-verification-evidence-15 | Back declared contracts with an executable guard that also checks the docs themselves | CORE | trigger-activated | primary | no | no |
| ~~P-verification-evidence-16~~ | ~~Judgment-based behavior changes are gated by a persistent labeled eval set with recorded before/after comparisons~~ | **EXCLUDED** (A1; see inventory/EXCLUDED.md) | ~~trigger-activated~~ | ~~primary~~ | ~~no~~ | ~~no~~ |
| ~~P-verification-evidence-17~~ | ~~Gate parameter tuning on a declared minimum quantity and diversity of evidence~~ | **EXCLUDED** (A1; see inventory/EXCLUDED.md) | ~~phase-dependent~~ (reclassification mooted by exclusion) | ~~primary~~ | ~~no~~ | ~~no~~ |

## change-propagation — [inventory/groups/change-propagation.md](inventory/groups/change-propagation.md)

| pid | title | scope tier | activation model | net source class | recent-only | do-not-generalize |
|---|---|---|---|---|---|---|
| P-change-propagation-01 | Documentation moves with the change | CORE | trigger-activated | both | no | no |
| P-change-propagation-02 | Enumerate every crossed layer before editing; never patch one layer | CORE · rescoped 2026-07-12 | trigger-activated | both | no | no |
| P-change-propagation-03 | Precompute change-class-to-owner routing | CORE | trigger-activated | both | no | no |
| P-change-propagation-04 | Coupled artifact sets carry explicit co-update manifests | CORE | trigger-activated | both | no (Figma set flagged) | no |
| P-change-propagation-05 | Maintained maps and inventories absorb every path and subsystem change at landing | CORE | trigger-activated | both | no | no |
| P-change-propagation-06 | Propagate in authority order, source-of-truth first, ending with a consistency sweep | CORE | trigger-activated | both | no | no |
| P-change-propagation-07 | Surgical upkeep — narrowest owner, smallest blast radius | CORE | always-active (constitutional — confirmed; inherited extend-not-create clause event-triggered) | both | no | no |
| P-change-propagation-08 | Completion is an explicit gate with per-artifact report-or-justify | CORE | trigger-activated (event-triggered duty; inherited honesty clause constitutional, previously: trigger-activated) | both | no (nine-condition form flagged) | no |
| P-change-propagation-09 | Embed the extension procedure where the mechanism grows | CORE | trigger-activated | primary | no | no |
| P-change-propagation-10 | Dedicated realignment passes reconcile accumulated drift | CORE | trigger-activated | primary | no | no |

## structured-maps — [inventory/groups/structured-maps.md](inventory/groups/structured-maps.md)

| pid | title | scope tier | activation model | net source class | recent-only | do-not-generalize |
|---|---|---|---|---|---|---|
| P-structured-maps-01 | MERGED INTO P-change-propagation-04 (2026-07-12 adjudication) | — | — | — | — | — |
| P-structured-maps-02 | Machine-readable artifacts ship self-describing — uniform documented schema plus a named human guide | CORE | artifact-conditional (previously: always-active) | both | no | no |
| P-structured-maps-03 | Identifiers and keys consumed across boundaries are frozen contracts — change them only when the concept changes | SUPPORTING | artifact-conditional (previously: always-active) | both | no | no |
| P-structured-maps-04 | Own the canonical identifier namespace — foreign-system IDs annotate, never replace | CORE | artifact-conditional (previously: always-active) | primary | no | no |
| P-structured-maps-05 | Ground documentation claims in maintained pointer maps into authoritative code | CORE | artifact-conditional (previously: always-active) | primary | no | no |
| P-structured-maps-06 | Code anchors must be real, current, and honestly precise — never fake-precise placeholders, and never trusted to manual refresh alone | CORE | trigger-activated | both | no (placeholder ban flagged) | no |
| P-structured-maps-07 | Declare the map's boundary explicitly; record every exclusion with its reason | CORE | artifact-conditional (previously: always-active) | primary | no | no |
| P-structured-maps-08 | Fix a documented abstraction altitude for maps; derive coverage from entry points inward | CORE | trigger-activated | primary | no | no |
| P-structured-maps-09 | Encode where change concentrates — an ordered, empirically ranked hotspot re-check list inside the update procedure | CORE | trigger-activated | primary | no | **yes** |
| P-structured-maps-10 | Coordinated artifacts get a defined post-edit validation pass — machine-executed where the artifact can afford it | CORE | trigger-activated | both | no | no |
| P-structured-maps-11 | Map entries carry a status lifecycle; promotion to authoritative status is an audited, reviewed event | CORE | trigger-activated | primary | no | no |
| P-structured-maps-12 | Bind cross-system contracts to purpose-built stable abstraction layers, never to volatile internals | SUPPORTING | artifact-conditional (previously: always-active) | primary | no | no |
| P-structured-maps-13 | For recurring migration classes driven by external volatility, precompute and maintain the blast-radius inventory | CORE | trigger-activated | both | no | no |
| P-structured-maps-14 | Classify every inventory entry and every category of state by the handling action it demands — exhaustively, so nothing is ambiguous | CORE | artifact-conditional (previously: always-active) | both | no | no |
| P-structured-maps-15 | Durable artifacts are machine-portable — locations relative to a stable root, never host-specific paths | CORE · rescoped 2026-07-12 | risk-scale-dependent | primary | no | no |
| P-structured-maps-16 | Curate living labeled datasets for sustainable accretion — cheap entries, refinement driven by new failure modes, deliberate diversity | CORE · rescoped 2026-07-12 | event-triggered (previously: phase-dependent) | primary | no | no |

## freshness-live-truth — [inventory/groups/freshness-live-truth.md](inventory/groups/freshness-live-truth.md)

| pid | title | scope tier | activation model | net source class | recent-only | do-not-generalize |
|---|---|---|---|---|---|---|
| P-freshness-live-truth-01 | Live-runtime introspection outranks prose and checked-in config for deployment-dependent facts | CORE | risk-scale-dependent | both | no | no |
| P-freshness-live-truth-02 | Externally owned volatile facts are re-verified at their external primary source at use time | CORE | trigger-activated | both | no | no |
| P-freshness-live-truth-03 | A maintained document disclaims the fact categories it cannot keep current and prescribes the live check that replaces them | CORE | artifact-conditional (previously: always-active) | primary | no | no |
| P-freshness-live-truth-04 | Reference the enumerator, never a hand-maintained copy of its output | CORE | artifact-conditional (previously: always-active) | primary | no | no |
| P-freshness-live-truth-05 | Freshness stamps and embedded provenance need declared semantics and a reliable bump trigger | CORE | trigger-activated | primary | no | no |
| P-freshness-live-truth-06 | Make drift detectable with reproducible evidence — a date alone is not proof | CORE | risk-scale-dependent | both | no | no |
| P-freshness-live-truth-07 | MERGED INTO P-interpretation-pitfalls-03 (2026-07-12 adjudication) | — | — | — | — | — |
| P-freshness-live-truth-08 | Volatile defaults are documented only as explicitly current-state snapshots with a lockstep refresh duty and an authoritative verification backstop | CORE | trigger-activated | both | no | no |

## provenance-records — [inventory/groups/provenance-records.md](inventory/groups/provenance-records.md)

| pid | title | scope tier | activation model | net source class | recent-only | do-not-generalize |
|---|---|---|---|---|---|---|
| P-provenance-records-01 | Segregate current truth from dated history and recorded intent | CORE | artifact-conditional (previously: always-active) | both | no | no |
| P-provenance-records-02 | Keep a selective, dated decision record of why things changed | CORE | trigger-activated | both | no | no |
| P-provenance-records-03 | Provenance points forward to current owners, in both directions | CORE | trigger-activated | primary | no | no |
| P-provenance-records-04 | Anchor recorded claims to durable, machine-resolvable evidence identifiers | CORE | trigger-activated | primary | no | no |
| P-provenance-records-05 | Quantitative claims carry comparability caveats and a conservative headline | CORE | trigger-activated | primary | no | no |
| P-provenance-records-06 | Record rejected alternatives, with the reason, at decision time | CORE | trigger-activated | primary | no | no |
| P-provenance-records-07 | Close every historical entry and detail-dense section with present-tense operational guidance | CORE | trigger-activated | primary | no | no |
| P-provenance-records-08 | Legislate exact terminology and scope qualifiers — state and deny the tempting overgeneralization where the fact lives | CORE | trigger-activated | primary | no | no |
| P-provenance-records-09 | Parked work records a resume-from pointer | CORE | trigger-activated | primary | no | no |
| P-provenance-records-10 | Retired mechanisms carry do-not-reintroduce prohibitions with cause and exit condition | CORE | trigger-activated | primary | no | no |
| P-provenance-records-11 | Record the undo handle — rollback coordinates and recovery commands at decision time | CORE | trigger-activated | primary | no | no |
| P-provenance-records-12 | Transitional values carry their retirement condition — and need a re-evaluation mechanism | CORE | trigger-activated | primary | no | no |
| P-provenance-records-13 | Experiments are born with their removal footprint documented | SUPPORTING | trigger-activated | primary | no | no |
| P-provenance-records-14 | Mark deliberate deviations, surprising-but-intentional behavior, and pending freezes as intentional — at the point of temptation | CORE | trigger-activated | primary | no | no |
| P-provenance-records-15 | Requests that exceed the contract become explicit gap-list debt, never silent force-fits | CORE | trigger-activated | primary | no | no |
| P-provenance-records-16 | Keep a known-gaps backlog — admit drift explicitly, without scope license | CORE | trigger-activated | secondary | **yes** | no |
| P-provenance-records-17 | Surface recent behavior deltas at the entry point, updated in lockstep — with a pruning/dating discipline | CORE | trigger-activated | primary | no | no |
| P-provenance-records-18 | Correct the record when it proves wrong — newest dated statement wins | CORE | trigger-activated | primary | no | **yes** |
| P-provenance-records-19 | Demote superseded content in place before (or instead of) full retirement | CORE | event-triggered (previously: phase-dependent) | primary | no | no |
| P-provenance-records-20 | Retire documents as a structured transaction — forward, date, explain, preserve | CORE | trigger-activated | both | no | no |
| P-provenance-records-21 | [RETIRED ANTI-PATTERN] Do not rely on an append-only session log as long-term inter-session memory | CORE | phase-dependent | primary | no | no |
| P-provenance-records-22 | [RETIRED ANTI-PATTERN] Never mark a decision settled without an owner, expiry, or unlock procedure | CORE | event-triggered (previously: phase-dependent) | primary | no | no |
| P-provenance-records-23 | Persist expensive external consultations — but as dated, indexed, owned records | SUPPORTING (demoted; evidence vestigial) | event-triggered (previously: possibly-unnecessary) | primary | no | **yes** |
| P-provenance-records-24 | Audit/provenance metadata is additive and computation-neutral | CORE · rescoped 2026-07-12 | artifact-conditional (previously: always-active) | primary | no | no |
| P-provenance-records-25 | Run outputs carry structured provenance — including what is wrong with them | SUPPORTING | trigger-activated | primary | no | no |

## agent-conduct — [inventory/groups/agent-conduct.md](inventory/groups/agent-conduct.md)

| pid | title | scope tier | activation model | net source class | recent-only | do-not-generalize |
|---|---|---|---|---|---|---|
| P-agent-conduct-01 | Preserve work you do not own in a shared worktree | SUPPORTING | always-active | both | no | no |
| P-agent-conduct-02 | Bind write scope to declared task mode; escalation is explicit, never inferred | SUPPORTING | always-active | both | no | no |
| P-agent-conduct-03 | Nothing enters version history without explicit, targeted approval | SUPPORTING | always-active / constitutional (previously: trigger-activated) | both | no | no |
| P-agent-conduct-04 | Separate the reviewer/approver from the implementer | SUPPORTING | risk-scale-dependent | primary | no | no |
| P-agent-conduct-05 | Approvals are fingerprinted to the exact reviewed state; drift voids them | SUPPORTING | trigger-activated | primary | no | no |
| ~~P-agent-conduct-06~~ | ~~One bounded, approved increment at a time~~ | **EXCLUDED** (A1; see inventory/EXCLUDED.md) | ~~risk-scale-dependent~~ | ~~primary~~ | ~~no~~ | ~~no~~ |
| ~~P-agent-conduct-07~~ | ~~Automation ships in its most-supervised configuration; autonomy is opt-in per run~~ | **EXCLUDED** (A1; see inventory/EXCLUDED.md) | ~~always-active~~ (reclassification mooted by exclusion) | ~~primary~~ | ~~no~~ | ~~no~~ |
| P-agent-conduct-08 | Heavyweight protocols are explicitly invoked; the launcher is a governed entry surface | SUPPORTING | artifact-conditional (previously: always-active) | primary | no | no |
| P-agent-conduct-09 | Record rejections durably, then repair in a fresh, narrowly scoped run | SUPPORTING | trigger-activated | primary | no | no |
| P-agent-conduct-10 | Keep a durable orchestration ledger; reconstruct gaps from repository evidence before asking | SUPPORTING | trigger-activated | primary | no | no |
| P-agent-conduct-11 | Inter-agent handoffs are contract-complete, templated, and carry required negative assertions | SUPPORTING | trigger-activated | primary | no | no |
| P-agent-conduct-12 | Text describes policy; a mechanical layer enforces it — never confuse the two | CORE | split: epistemic half constitutional, pairing/labeling duty artifact-conditional (previously: always-active) | primary | no | no |
| P-agent-conduct-13 | Verification carries its own safety envelope — consent-gated perturbation, sensitive-content care, cleanup | SUPPORTING | risk-scale-dependent | primary | no | no |
| P-agent-conduct-14 | Enumerate the immutable semantic core of round-tripped artifacts and machine-enforce it | CORE | artifact-conditional (previously: always-active) | primary | no | no |
| P-agent-conduct-15 | Capability, access, and location knowledge are not permission | SUPPORTING | always-active | primary | no | no |
| P-agent-conduct-16 | Exchange least-privilege projections across trust boundaries — never the canonical whole | SUPPORTING | artifact-conditional (previously: always-active) | primary | no | no |
| P-agent-conduct-17 | Never mutate the reference baseline — explore on duplicates and attest non-mutation | SUPPORTING | trigger-activated | primary | no | no |
| P-agent-conduct-18 | Gate inbound lower-trust output through machine validation, human approval, and preview — and build the tools so the safe path is the only path | CORE | trigger-activated | primary | no | no |
| ~~P-agent-conduct-19~~ | ~~Spend metered external budgets frugally; surface exhaustion instead of absorbing it~~ | **EXCLUDED** (A1; see inventory/EXCLUDED.md) | ~~trigger-activated~~ | ~~primary~~ | ~~no~~ | ~~no~~ |
| P-agent-conduct-20 | Maintenance operations on historical data default to dry-run, back up before mutating, and refuse out-of-ownership targets | SUPPORTING | trigger-activated | primary | no | no |
| P-agent-conduct-21 | Pre-gate trust-boundary expansion on named prerequisites, recorded where the boundary is documented | SUPPORTING | trigger-activated | primary | no | no |
| P-agent-conduct-22 | [Retired in specimen 2026-07-12] Stateless-executor bootstrap loop — read state, act small, write back, report | SUPPORTING | phase-dependent | primary | no | **yes** |
| P-agent-conduct-23 | Scratch and planning artifacts stay out of version history | CORE | always-active | primary | no | no |

## routing-doc-structure — [inventory/groups/routing-doc-structure.md](inventory/groups/routing-doc-structure.md)

| pid | title | scope tier | activation model | net source class | recent-only | do-not-generalize |
|---|---|---|---|---|---|---|
| P-routing-doc-structure-01 | Consolidate parallel per-tool agent entry files into one tool-agnostic entry point | CORE | event-triggered (previously: phase-dependent) | both | no | no |
| P-routing-doc-structure-02 | Prescribe a task-routed entry reading order into every domain and document pack | CORE | trigger-activated | both | no | no |
| P-routing-doc-structure-03 | Make instruction discoverability explicit — never assume the harness surfaces repo-local docs | CORE | trigger-activated | both | no | no |
| P-routing-doc-structure-04 | Open every operational document with a self-declared charter — purpose, audience, genre, and activation triggers | CORE | artifact-conditional (previously: always-active) | primary | no | no |
| P-routing-doc-structure-05 | Single-role documents with explicit non-overlap clauses against adjacent look-alikes | CORE | artifact-conditional (previously: always-active) | primary | no | no |
| P-routing-doc-structure-06 | Declare exclusions explicitly — what a document or service does not own or support, naming the owner | CORE | artifact-conditional (previously: always-active) | primary | no | no |
| P-routing-doc-structure-07 | Partition knowledge by volatility and question type; stability-gate the durable layer | CORE | phase-dependent | both | no | no |
| P-routing-doc-structure-08 | Version-forked subsystems get a shared doc layer plus per-version layers with explicit difference statements | CORE | trigger-activated | both | no | no |
| P-routing-doc-structure-09 | Every document declares its maintenance contract — living guides name intake channels; frozen references carry exemptions and subordination | CORE | artifact-conditional (previously: always-active) | both | no ("subordinate" wording flagged) | no |
| P-routing-doc-structure-10 | Declare which of several parallel surfaces is the maintained default | CORE | risk-scale-dependent | primary | no | no |
| P-routing-doc-structure-11 | Growth of expensive parallel-pathway categories is change-controlled — compose before creating | SUPPORTING | event-triggered (previously: always-active) | primary | no | no |
| P-routing-doc-structure-12 | MERGED INTO P-change-propagation-07 (2026-07-12 adjudication) | — | — | — | — | — |
| P-routing-doc-structure-13 | Adjacent owners document a shared boundary on both sides and update it together | CORE | trigger-activated | primary | no | no |
| P-routing-doc-structure-14 | Sidecars couple to the core only through its public contract, documented as an explicit allowlist | SUPPORTING | artifact-conditional (previously: always-active) | primary | no | no |
| P-routing-doc-structure-15 | Record concern-to-module seam ownership with do-not-fork clauses so the documented decomposition defends itself | SUPPORTING | trigger-activated | primary | no | no |
| P-routing-doc-structure-16 | MERGED INTO P-provenance-records-08 | — | — | — | — | — |
| P-routing-doc-structure-17 | MERGED INTO P-provenance-records-07 | — | — | — | — | — |

## interpretation-pitfalls — [inventory/groups/interpretation-pitfalls.md](inventory/groups/interpretation-pitfalls.md)

| pid | title | scope tier | activation model | net source class | recent-only | do-not-generalize |
|---|---|---|---|---|---|---|
| P-interpretation-pitfalls-01 | Status-label retired and non-primary surfaces in live docs; never erase all mention | CORE | trigger-activated | primary | no | no |
| P-interpretation-pitfalls-02 | Prescribe the sanctioned end-state for deprecated identifiers | CORE | trigger-activated | primary | no | no |
| P-interpretation-pitfalls-03 | Era-boundary annotations — interpret persisted artifacts by the semantics that produced them | CORE | trigger-activated | primary | no | no |
| P-interpretation-pitfalls-04 | Persist requested and effective values; inspect both before concluding a control was ignored | CORE · rescoped 2026-07-12 | trigger-activated | primary | no | no |
| P-interpretation-pitfalls-05 | Enumerate the coverage boundary of partially rolled-out mechanisms | CORE | trigger-activated | primary | no | no |
| P-interpretation-pitfalls-06 | Disambiguate near-identical concepts and artifacts at every point of use | CORE | trigger-activated | primary | no | no |
| P-interpretation-pitfalls-07 | Maintain accumulative known-failure-mode and negative-knowledge registries in the owning operational doc | CORE | trigger-activated | both | no | no |
| P-interpretation-pitfalls-08 | MERGED INTO P-provenance-records-10 (2026-07-12 adjudication) | — | — | — | — | — |
| P-interpretation-pitfalls-09 | Separate the fix from the damage — pitfall entries outlive their fixes | CORE | trigger-activated | primary | no | no |
| P-interpretation-pitfalls-10 | Record the verification recipe and the accepted-noise baseline | CORE | trigger-activated | primary | no | no |
| P-interpretation-pitfalls-11 | Ship observables with their interpretation function — decoded probes and healthy-vs-regression contrasts | SUPPORTING | trigger-activated | primary | no | no |
| P-interpretation-pitfalls-12 | Where failure is silent, reproduce proven recipes verbatim and keep failed alternatives on record | SUPPORTING | trigger-activated | primary | no | **yes** |
| P-interpretation-pitfalls-13 | Document the risk topology — fragile zones carry edit prerequisites and anti-regression contracts | CORE | risk-scale-dependent | primary | no | no |
| P-interpretation-pitfalls-14 | Maintain explicit do-not-break freeze lists for compatibility-critical surfaces | CORE | risk-scale-dependent | primary | no | no |
| P-interpretation-pitfalls-15 | Mark debug/admin affordances non-production and forbid implicit fallback across the boundary | CORE · rescoped 2026-07-12 | artifact-conditional (previously: always-active) | primary | no | no |
