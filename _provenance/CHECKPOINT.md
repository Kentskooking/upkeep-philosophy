# PHASE 2 CHECKPOINT — Upkeep-Philosophy Extraction

Date: 2026-07-12. Status: **APPROVED by the user on 2026-07-12, subject to three surgical amendments (recorded below and applied to this document, the register, and the index).** Phase 3 synthesis is authorized under the five-file architecture; a `_provenance/`-only commit was authorized with the message "Record Phase 2 upkeep philosophy checkpoint".

## Approval amendments (2026-07-12, user)

1. **Decay measurements stay in `_provenance/`.** The specimen-specific decay numbers (hand inventory of an enumerable set: accurate ~16 days, stale ~5.4 months; embedded repo-state snapshot: stale in ~5 weeks; lifecycle stamps: never bumped across 9 modifying commits) are provenance evidence and must not be carried into `portable/`. The portable corpus instead describes decay modes qualitatively and **teaches adopters to measure their own decay rates** (record structure creation dates; on each audit, measure time-to-first-stale; calibrate audit cadence to measured decay). § 5's STRUCTURES.md description is amended accordingly.
2. **The 125 principles are a traceability catalog, not 125 mandatory prescriptions.** Synthesis may merge records into themed statements or explicitly disposition them; the requirement is that every active principle receives a recorded disposition (carried at section X / merged into theme Y / deliberately not ported with reason) in `_provenance/inventory/DISPOSITION.md`, so the Phase 4 traceability review has a complete map. No 1:1 principle-to-portable-statement mapping is required.
3. **CR-19 is resolved.** The activation taxonomy it requested was adopted at adjudication and applied across the inventory; its status is now `resolved 2026-07-12`, and the register/index counts read 18 open + 1 resolved + 18 dismissed.

This checkpoint delivers everything the kickoff's Phase 2 requires, plus the results of the user-directed strict audit (active-source, mission-scope, dedup, activation) executed before this checkpoint was assembled.

---

## 1. The deduplicated Principle Inventory

`_provenance/PRINCIPLE_INVENTORY.md` (index) + `_provenance/inventory/groups/*.md` (full records).

**125 active principles** across 9 theme groups (per amendment 2, a traceability catalog for synthesis — every record gets a disposition, not a dedicated portable statement), distilled from 242 raw extracted rules (12 corpus clusters + 6 git-archaeology investigations, 47 archaeology findings). Every record carries: statement, merged-from rule ids, sources with classes, invariant protected, failure prevented (always filled, analytic), historical origin with evidence labels (documented/corroborated/inferred/unknown — never promoted), mechanism-vs-principle analysis with portability/alternatives/non-applicability, activation model, conflicts, do-not-generalize flag, and (new) mission-scope tier.

Verification history: the inventory survived seven adversarial audits (evidence fidelity, coverage, consistency, active-source dependence, mission scope, cross-group dedup, activation rigor) producing 95 findings — all adjudicated in `audits/phase2-adjudication.md` (93 accepted, 1 rejected with the auditor's own fallback, 1 modified), applied in staged passes (`audits/phase2-fixes.md`), and re-verified by an independent recheck (zero residual problems; active count 125 confirmed by mechanical census). The evidence audit found only 3 minor precision defects in a 16-principle stratified sample — the factual layer held.

Strict-audit outcomes, per the user directive:
- **Mission scope:** 8 principles excluded (debugging methodology, product QA gates, generic agent-harness governance — full records retained under banners; roster + residue routing in `inventory/EXCLUDED.md`); 11 statements rescoped to the mission (pre-rescope statements preserved); 28 borderline principles kept as SUPPORTING tier, each carrying the explicit one-sentence argument that keeps it in scope. Final tiers: **96 CORE / 29 SUPPORTING / 8 EXCLUDED.**
- **Active-source:** the inventory correctly uses retired sources only as metabolism evidence; two demotions applied (the vestigial AGENT_CONSULT-based principle; one archive citation moved from Sources to Historical origin). All ~60 other cited source paths verified to exist.
- **Dedup:** 5 further merges applied (completion-gate, coupled-artifact-sets, narrowest-owner/extend-don't-create, prohibition-with-exit-condition, era-anchoring families), 1 proposed merge rejected as over-consolidation, 3 clause-level splits, 4 annotation-level fixes (including a shared-mechanism caution so one template cited by three principles is never counted as independent corroboration).
- **Activation:** taxonomy revised (see § 4).

## 2. The Contradiction Register

`_provenance/CONTRADICTION_REGISTER.md`: **18 open entries + 1 resolved + 18 dismissed signals** (with dismissal reasons); open entries deliberately unresolved until synthesis. CR-19 (activation-framing divergences) was resolved at approval: the single convention it requested is the adopted activation taxonomy (amendment 3). Each entry records competing rules, apparent authority, apparent freshness, shared invariant, and local-vs-universal classification. The richest for the framework: CR-05 (codified atomic doc-with-change norm vs six months of measured eventual-consistency practice — only ~4% of product commits update docs atomically; realignment passes carry the load), CR-03 (pointer-vs-fact duplication boundary practiced but nowhere stated), CR-08/09/10 (freshness stamps bimodal within one repo; two coexisting freshness idioms with no selection rule; prescribed evidence machinery vs checks that actually run), CR-11 (silent in-place revision of dated records vs the dated-snapshot premise), CR-14 (the synthesis layer's self-exception to extend-don't-create).

## 3. Evidence summary — primary vs recent synthesis

Of 125 active principles: **84 primary-only, 39 primary+secondary ("both"), 2 secondary-only.** The three secondary docs (AGENTS.md, UPKEEP_ATLAS.md, the corpus report) are untracked files created the day of extraction; repetition among them was always counted as one source.

- **Recent-synthesis-only principles (2), labeled as required:** P-authority-ownership-08 (derived material non-authoritative unless labeled) and P-provenance-records-16 (known-gaps backlog). Both are one day old, uncommitted, and have survived zero maintenance cycles — treat as the synthesis layer's untested generalization hypotheses.
- **Recent-synthesis-only sub-components (5), flagged inside otherwise-supported principles:** the 8-rung total authority order; the Figma four-artifact co-update set; the nine-condition completion conjunction; the explicit placeholder-anchor ban; the explicit "subordinate" wording.
- **Secondary-layer verdict:** for verification, freshness, and change-propagation content, the 2026-07-12 synthesis is demonstrably codification of practiced, tracked norms (group-by-group verdicts in the group files), not invention. Its few genuine inventions are exactly the flagged items above.

## 4. Lifecycle verdict — the founding question answered from evidence

**The three-phase lifecycle (Exploration → Consolidation → Maintenance) is not confirmed as the organizing scheme.** The inventory supports a different activation model, adopted formally in the index's revised taxonomy:

1. **A small constitutional kernel (12 principles)** binds from the first commit of any project — rules whose object is the agent's own conduct or epistemics: verify-before-claim, transmit epistemic status, right-sized verification, observed-over-authored, honest completion gates, narrowest-owner edits, authority ordering with runtime on top, preserve-unrelated-work, scope binding, commit-as-certification, prose-is-not-enforcement, temporal segregation of truth/history/intent.
2. **The dominant pattern (24 artifact-conditional + most of the 76 event-triggered principles) is structure-attached:** a rule is dormant until the first member of its artifact class exists (a routing layer, a map, a mirror, a decision log, a charter-bearing doc), then acts as that structure's standing constitution until the structure is retired. The litmus test that separates the kernel from these: *rule about the agent → constitutional; rule about an artifact class → activates with the artifact.*
3. **Structure adoption in the specimen was signal-triggered, never phase-scheduled:** entry-doc drift → oracle pack (month 2); routing complexity → the maintained map triplet (month 2); append-only-log decay → dated decision records (month 2); documented falsity of parallel entry files → the stub-and-archive retirement (month 6). Each structure arrived with its constitution on day one.
4. **Risk/scale conditions (10 principles) modify gate hardness** (mandatory vs proportional), and **3 genuinely phase-dependent lessons** survive (the append-only log's epoch, the bootstrap-protocol epoch, volatility partitioning of mature corpora).

**So the answer to "when should structure arrive?": when its named adoption signal fires — and each structure carries its own constitution while it lives, plus decay modes and retirement signals for when it should die.** Phases are emergent from accumulated structures, not the governing variable. The framework will present the specimen's phase story as narrative evidence only.

## 5. Proposed corpus architecture — 5 files, each one responsibility

The corpus practices what it preaches (routing layer separate from policy; single-role files; charters; no unearned files). Detail in `audits/phase2-checkpoint-design-notes.md`.

1. **START.md** — entry map + corpus charter: what this is, authority model over the corpus itself, task-routed reading order, "what applies to you today" triage, and the corpus's self-maintenance contract.
2. **PRINCIPLES.md** — the constitutional kernel with invariant + failure prevented + *why unconditional* for each; plus a bounded conduct-envelope section compressing the SUPPORTING tier into conditions.
3. **STRUCTURES.md** — the structure catalog (the operational answer to the founding question): per structure class — adoption signal, attached constitution, decay modes **described qualitatively, with an instruction that adopters measure their own decay rates** (amendment 1: the specimen's measured half-lives remain in `_provenance/` as evidence and do not port), and retirement signals.
4. **METABOLISM.md** — rule birth (drift-class detection → crystallized rule with activation condition → installed, discoverably), audit (does the mechanism still cost less than the drift it prevents — with evidence-derived warning signs: write-only markers, stamps without bump triggers, checklist blind spots, locks without unlock protocols, recency lists without pruning, born-violated rules), death (demote in place → stub+archive transaction → reroute → retire stubs), and **when NOT to add process as first-class content** (extend-don't-create, the automation admission rule, gap-recording without scope license, evidence-not-vote-counting).
5. **ADOPTION.md** — one document, two declared entry points (answering the kickoff's explicit question: greenfield and retrofit share one doc, because both reduce to "match structure to the signals actually present"; they differ only in starting state). Greenfield: kernel now, structures on signal, explicit what-NOT-to-set-up-yet. Retrofit: drift-assessment procedure, triage (adopt/demote/retire), staged adoption, trap list.

Kickoff's second explicit question — do lifecycle, activation triggers, and rule metabolism belong together? — answered: activation/triggers live in STRUCTURES.md (they are properties of structures), metabolism in METABOLISM.md (it governs rules/process, a different object); a 3-file compression was considered and rejected because each file would then carry two responsibilities, violating the single-role principle the corpus teaches.

## 6. Do-not-generalize list

- **Principle-level (5):** P-structured-maps-09 (empirical hotspot list — pure local knowledge); P-provenance-records-18 (silent in-place revision — presumes single-maintainer topology); P-provenance-records-23 (undated root scratch file — the anti-pattern the specimen outgrew; demoted, vestigial evidence); P-agent-conduct-22 (2026-era stateless-executor bootstrap — the specimen itself retired it; only the retirement lesson ports); P-interpretation-pitfalls-12 (WSL/Chromium flag block — environment-entangled; only verbatim-recipe + recorded-negative-results ports).
- **Mechanism-level, pervasive:** port principles, never mechanisms. Named: the 8 specific ladder rungs; harness paths and cp/diff idioms; the named external adjunct and its domain list; the three-file map format; numeric values (20-job evidence gate, 180s watchdog, call quotas); vendor specifics (Figma seat tiers, model IDs); single-maintainer mechanisms (undated delta lists, mtime dating, markerless revisions); template field vocabularies.
- **Recent-synthesis-only content** (§ 3) ports only with its untested status stated.

## 7. Repository baseline comparisons

- **Source (`prompthelper-local`): byte-for-byte untouched.** Same HEAD (890379ce), same branch, `git status` output identical, working-tree diff sha256 identical, all untracked-file checksums identical. Full record: `baselines/source-checkpoint-comparison.md`. No concurrent changes occurred — nothing to report or attribute.
- **Output (`upkeep-philosophy`):** contains exactly the kickoff file plus `_provenance/` work (all currently uncommitted/untracked). No stray artifacts. Note for the user: the inventory's own principles argue that governance artifacts should enter version control before being relied on; committing `_provenance/` is recommended and awaits your say-so, since committing was not explicitly authorized.

## 8. Confirmation

**`portable/` does not exist and has never been written.** Phase 3 begins only on approval of this checkpoint.

---

## Approval record

Items 1–4 below were approved as presented on 2026-07-12, subject to the three amendments recorded at the top of this document; item 5 was answered affirmatively for `_provenance/` only, with the commit message "Record Phase 2 upkeep philosophy checkpoint".
1. The 125-principle inventory as the sanctioned evidence base (including the 8 mission-scope exclusions and 29 SUPPORTING-tier assignments) — approved as a traceability catalog (amendment 2).
2. The lifecycle verdict (kernel + signal-triggered, structure-attached activation; three-phase lifecycle demoted to narrative) — approved.
3. The 5-file portable architecture (START / PRINCIPLES / STRUCTURES / METABOLISM / ADOPTION) — approved (STRUCTURES decay content per amendment 1).
4. The do-not-generalize list — approved.
5. Commit authorization — `_provenance/` only.

## Later Phase 4 approval

The user approved three later decisions for the Phase 4 final candidate on 2026-07-13; they are recorded in [PHASE4_APPROVAL_ADDENDUM.md](PHASE4_APPROVAL_ADDENDUM.md). That addendum amends the controlling synthesis authority where stated without changing this checkpoint's historical account of what Phase 2 approved.
