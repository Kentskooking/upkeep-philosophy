# Phase 1 Audit — Active-Source Grounding

**Auditor:** active-source
**Date:** 2026-07-12
**Scope:** All 140 principle records (138 active + 2 merge stubs) in `_provenance/inventory/groups/*.md` (9 files), read in full. Cross-referenced against `extraction/archaeology-standing.md` (retirement/consolidation history), the master index, and the read-only specimen at `/home/kentskooking/projects/prompthelper-local` (no writes performed against the specimen; verification was file-existence checks and read-only greps).

**Mandate:** classify every principle whose source list touches retired sources — `archive/AGENT_HANDOFF_archive_2026-07-12.md`, `archive/GEMINI_archive_2026-07-12.md`, pre-stub `AGENT_HANDOFF.md`/`GEMINI.md` content, or unindexed/vestigial docs (`add_providers_plan/`, `FIREBASE_GENKIT_SETUP.md`, `AGENT_CONSULT.md`, `cross_model_conversation.md`, `sdk_scratchpad.md`) — as RETIRED-DEPENDENT (normative support materially rests on retired sources; must be re-grounded or demoted) vs LEGITIMATE-HISTORICAL (the principle is about the retirement/consolidation/archiving metabolism and cites the event or git history as evidence of the mechanism — valid). Also flag citations of nonexistent files.

---

## Method

1. Read `extraction/archaeology-standing.md` first for the 2026-07-12 stub-and-archive event, the earlier archive-before-rewrite events, rule-death evidence, and the unindexed-docs census (FIREBASE_GENKIT_SETUP.md vestigial; add_providers_plan/ vestigial/superseded; AGENT_CONSULT.md ambiguous/semi-active, unindexed by the corpus report; cross_model_conversation.md / sdk_scratchpad.md vestigial; cli_providers_info.md active-ish but unindexed).
2. Read all nine group files in full (every record's Statement, Sources, Net source class, Historical origin, Conflicts).
3. Grepped all group files for every retired/vestigial source name to build a complete citation census.
4. Verified existence in the specimen working tree of every distinct file path cited in any record's Sources list (~60 paths: root docs, oracle pack, all specialist packs, figma stack, dataflow triplet, phase-gate references, scripts, web/lib files, config, archives, stubs, output/playwright run dirs, all 15 RECENT_SESSION_DECISIONS files).
5. Spot-verified load-bearing active-grounding quotes read-only in the specimen (ARCHITECTURE.md:129 runtime-scan claim; project_structure.md:148 enumerator pointers; oracle ATLAS.md:317–320 stale primary-source listing; 5-line stubs; archive section headers `Operating Protocol (MUST FOLLOW)` / `Existing Prompt Inventory`; the retroactively amended Phase 6.3.3 entry at archive/GEMINI_archive_2026-07-12.md:212; absence of any CLAUDE.md).

---

## Citation census — every record touching a retired/vestigial source

Ten of 138 active principles cite a retired or vestigial source in their **Sources** list. No other record does (retired names appearing only inside Historical origin narratives or git-commit lists are noted separately below). None of the group files cites `add_providers_plan/`, `FIREBASE_GENKIT_SETUP.md`, `cross_model_conversation.md`, `sdk_scratchpad.md`, or `cli_providers_info.md` anywhere — confirmed by grep (negative result).

### Classified LEGITIMATE-HISTORICAL — valid, do NOT re-ground (8 pids)

| pid | retired citation | why valid |
|---|---|---|
| **P-routing-doc-structure-01** | live 5-line stubs of AGENT_HANDOFF.md/GEMINI.md; both archive copies; git working-tree state of the event | The principle IS the consolidation metabolism (retire per-tool entry files to stubs behind one tool-agnostic entry point). The stubs are current working-tree artifacts (verified 5 lines each); the archives and git state are the event evidence. Group notes already flag the single-uncommitted-session weakness correctly. |
| **P-provenance-records-19** | archive/GEMINI_archive_2026-07-12.md header banner | Principle is the demotion-in-place stage of the metabolism; the banner is the documented instance of the mechanism, paired with active figma primary sources (docs/figma/README.md etc., verified present). |
| **P-provenance-records-20** | live stubs + both archives (byte-identity claim) | Principle is the retirement transaction itself (forward, date, explain, preserve). The stubs/archives are the mechanism's primary evidence; record explicitly warns the event is uncommitted (weak spot #5). Exactly the sanctioned use. |
| **P-provenance-records-21** [RETIRED] | archive/GEMINI_archive_2026-07-12.md § SESSION LOG; GEMINI.md git history | Retired anti-pattern preserved as lesson; statement phrased as the portable lesson, not the retired rule. Citing the archived corpse and its 30-commit decay arc is the point. |
| **P-provenance-records-22** [RETIRED] | both archives (LOCKED markers); AGENT_HANDOFF.md git history | Same as above — the lock-outlives-truth arc is metabolism evidence. Verified `## Operating Protocol (MUST FOLLOW)` present in the archive. |
| **P-agent-conduct-22** [RETIRED] | archive/AGENT_HANDOFF_archive_2026-07-12.md § Operating Protocol; git history | Retired bootstrap protocol preserved as rule-death evidence; flagged do-not-generalize: yes; succession to P-agent-conduct-06/-10 labeled [inferred]. Correctly handled. |
| **P-freshness-live-truth-04** | archive/AGENT_HANDOFF_archive_2026-07-12.md § Existing Prompt Inventory, cited as "(primary, historical)" | Borderline case, resolved valid: the principle (reference the enumerator, never a hand list) is NOT about the metabolism, but the archive citation is the retired **counter-rule** — failure-mode evidence with a measured decay curve (accurate ~16 days, stale ~5.4 months), i.e. rule-death-by-replacement. Normative support is active and was verified in the specimen: ARCHITECTURE.md:129 ("Prompt discovery is runtime-scanned from frontmatter, not hardcoded") and project_structure.md:148 (enumerator entry points). The "(primary, historical)" label already prevents the archive from reading as active support. Also verified: `## Existing Prompt Inventory` exists in the archive at line 248. |
| **P-interpretation-pitfalls-01** | archive/GEMINI_archive_2026-07-12.md Phase 6.3.3 entry ("later retired in Phase 12") — 1 of 8 sources | The archive citation is an observed instance of the labeling practice applied retroactively to a historical log entry — verified verbatim at archive line 212. Normative support rests on six active primary sources (README, ARCHITECTURE § 10 Legacy note, project_structure, two oracle docs, dataflow README/index), all verified present. Not materially retired-dependent. |

### Flagged (2 pids)

**P-provenance-records-23 — RETIRED-DEPENDENT (vestigial-source class), already self-demoted — severity: minor.**
Sole cited source is `AGENT_CONSULT.md` (whole file) plus its git history. Verified in the specimen: the file exists, is headerless/undated (first line is the raw consult question), and is **not indexed by AGENT_DOCUMENTATION_UPKEEP_REPORT.md** (grep: zero hits); archaeology classifies it "ambiguous/semi-active … missed, not spared by the retirement sweep [inferred]"; its only inbound reference is the stale oracle ATLAS.md § Primary Source Docs list (verified: ATLAS.md lines 317–320 still list GEMINI.md, AGENT_CONSULT.md, AGENT_HANDOFF.md). The positive normative claim ("persist expensive external consults") therefore rests entirely on a vestigial, unindexed artifact. Mitigations already in place and confirmed accurate: activation model "possibly-unnecessary", Do-not-generalize: yes, the record itself frames the file as "the anti-pattern the specimen itself outgrew", and the master index carries it in the do-not-generalize list. **Disposition for adjudication:** keep only in demoted form, and re-ground the corrected positive half where the same rule demonstrably lives in ACTIVE sources — the dated, indexed consult/decision capture practice of `agents/prompthelper-oracle/RECENT_SESSION_DECISIONS_*.md` + `PROVENANCE_INDEX.md` (the record itself names this as "the corrected form of this mechanism"; it is the primary evidence base of P-provenance-records-02). If the assembler does not want a separate principle, fold the lesson into P-provenance-records-02 as its failure-mode evidence. Do not let the pid enter the portable framework as an independent, primary-supported rule.

**P-authority-ownership-01 — cites-retired, NOT retired-dependent — severity: minor.**
`archive/AGENT_HANDOFF_archive_2026-07-12.md § Operating Protocol (ordered reading protocol …) (primary, retired)` sits in the normative **Sources** list. The principle (authority ordering) is not a metabolism principle, so a retired source in Sources is misplaced even though it is honestly labeled "retired". Support does not materially rest on it: active tracked fragments carry the partial-ordering precedent on their own — oracle SKILL.md § First Read + § Hard Rules and UPDATE_GUIDE.md "not a second source of truth" (c6b0279, 2026-03-12; c799701, 2026-05-01) and the external-adjunct subordination commit 636aa2a (2026-06-11), all verified present/consistent. There is also a mild irony worth surfacing to the assembler: the cited retired protocol is the very document whose LOCKED/stale content the same record uses as the failure the ladder prevents. **Disposition:** demote the archive citation from Sources to Historical origin (where the same fact already appears); "both" net class and the recent-synthesis-only caveat on the 8-rung total order survive unchanged.

### Historical-origin-only mentions (no action needed)

Retired names appear only in Historical origin / Conflicts narrative (not Sources) in: P-authority-ownership-05 (GEMINI/AGENT_HANDOFF drift as prior "islands"), P-change-propagation-01 (commit 3bd7f4f touched GEMINI.md — git-history fact), P-provenance-records-02 (GEMINI.md failure arc as origin evidence for the negative half), P-provenance-records-11 (archived session log + AGENT_CONSULT as corroboration of the CLI pin), P-agent-conduct-10 (successor-in-spirit note, labeled [inferred]), P-routing-doc-structure-10 (archived GEMINI phase log for Phase-6 timing, labeled [inferred]). All correctly quarantined outside the Sources lists with evidence labels preserved. Valid.

---

## Nonexistent-source check

Every distinct file path cited in any Sources list was checked against the specimen working tree. **Zero missing files.** This includes both archive copies, both live stubs, AGENT_CONSULT.md, all 15 dated decision records, all oracle/figma/dataflow/specialist-pack/phase-gate/scripts/web-lib artifacts, and the two dated output/playwright run directories cited by P-provenance-records-25.

One citation-precision defect (minor): three records cite the image2image reference docs by abbreviated names that do not exist as files — `CANDIDATE_SCORING_REFERENCE.md` and `BRANCH_CONTEXT_REFERENCE.md`. The real files are `IMAGE2IMAGE_JSON_CANDIDATE_SCORING_REFERENCE.md` and `IMAGE2IMAGE_JSON_BRANCH_CONTEXT_REFERENCE.md` (verified by directory listing). Affected: verification-evidence P-05 (line 76) and P-07 (line 106); structured-maps P-05 (line 82). Other groups (change-propagation P-02/P-03, interpretation-pitfalls P-13 territory) use the full names — the inconsistency should be normalized so mechanical link-checking of the inventory doesn't false-positive. The abbreviations are resolvable from context (the directory is named in the same bullet), hence minor, not major.

---

## Negative results (documented for completeness)

- No principle cites `add_providers_plan/` or `FIREBASE_GENKIT_SETUP.md` (the two docs archaeology marks vestigial and the report does not index). Grep over all nine group files: zero hits.
- No principle cites `cross_model_conversation.md` or `sdk_scratchpad.md`. Zero hits.
- `cli_providers_info.md` (active-ish but unindexed per archaeology) is likewise uncited by any principle — noted because if a later pass re-grounds anything in it, its unindexed status should travel with the citation.
- The three untracked 2026-07-12 synthesis files (AGENTS.md, UPKEEP_ATLAS.md, AGENT_DOCUMENTATION_UPKEEP_REPORT.md) exist in the working tree; their "secondary / counted once" treatment is consistent across all nine group files. Auditing their epistemic weighting is another auditor's remit; from the active-source angle they are present and correctly never counted as corroboration of primary claims.
- The master index's summary rows for the flagged pids (P-provenance-records-23 do-not-generalize; retired trio P-21/P-22/P-agent-conduct-22) match the group records — no index/record divergence on retired-source status.

## Residual observations for the adjudicator (not findings)

1. The entire 2026-07-12 retirement event is uncommitted working-tree state; P-provenance-records-20 and routing-doc-structure group notes both flag that a reclone from origin erases the evidence. The inventory handles this honestly; the adjudicator may want a snapshot of the five event artifacts preserved under `_provenance/` before the specimen changes state. (Preservation would be a copy FROM the specimen, not a write to it.)
2. The stale oracle ATLAS.md § Primary Source Docs list (still naming GEMINI.md, AGENT_HANDOFF.md, AGENT_CONSULT.md — verified live at lines 317–320) is used as conflict evidence in at least four records (authority-ownership conflict 4, P-provenance-records-23, interpretation-pitfalls notes, routing-doc-structure-01). Group notes already request dedup at assembly; this audit confirms all four descriptions agree with the specimen.

## Verdict

The inventory is well-insulated against retired-source contamination: 8 of 10 retired-source citations are legitimate metabolism/failure-arc evidence, correctly labeled; the two flags are a self-demoted vestigial-source principle needing an explicit re-grounding pointer and one misplace-not-mislabel citation. No principle cites a nonexistent file; three records use abbreviated filenames that should be normalized.
