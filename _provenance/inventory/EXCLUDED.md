# EXCLUDED — Principles excluded from portable mission scope (2026-07-12 adjudication)

Eight principles were excluded from the portable framework at the Phase 2 adjudication (`audits/phase2-adjudication.md` § A1), applying the scope auditor's blocker findings (`audits/phase1-scope-audit.md` D1–D8). **These exclusions are mission-scope decisions — the framework's sole mission is keeping documentation, project maps, and agent-facing instructions truthful and aligned with reality — not judgments that the principles are wrong.** Each excluded record remains **in full** in its group file under an exclusion banner; nothing was deleted. Where an excluded record contained an in-scope fragment, the residue routing below names its surviving home so no fragment is re-created as a new principle where an owner already exists.

---

## P-verification-evidence-07 — Instance evidence before code inference (ordered, artifact-first diagnosis)

- **Reason (D1):** The statement prescribes an investigation *order* for diagnosing a specific run/job (canonical inspection tool → instance records → run artifacts → code; identify the failure class before patching). This is debugging methodology — the mission's own exclusion example ("debugging technique unrelated to doc truthfulness"). No documentation, map, or instruction artifact's truthfulness is governed; the specimen's docs merely *carry* the technique.
- **Residue routing:** the only doc-adjacent fragment (documentation routes recognized instance-inputs to the canonical lookup tool) is already owned by **P-authority-ownership-07**.
- **Full record:** `inventory/groups/verification-evidence.md` § P-verification-evidence-07.

## P-verification-evidence-08 — A status flag is not success evidence; verify at consumer fidelity

- **Reason (D2):** Statement and sole source (BATCH_IMAGE2IMAGE_DEBUG_RUNBOOK) govern verifying batch/queue *run* success via terminal artifacts vs a `completed` flag; the object is product runs, not documentation (motivating incident: the February 2026 product pipeline failure).
- **Residue routing:** the abstract insight as applied to doc upkeep — "do not claim documentation is aligned merely because Markdown renders" / superficial signal ≠ alignment evidence — is carried verbatim by **P-change-propagation-08**'s completion gate (post-merge home of P-verification-evidence-06 / gov-16).
- **Full record:** `inventory/groups/verification-evidence.md` § P-verification-evidence-08.

## P-verification-evidence-10 — Pin reproductions to the production path; neutralize masking variables

- **Reason (D3):** Reproduction hygiene — experimental/debugging methodology. Its only link to docs (bad reproductions produce wrong conclusions that might later be recorded) is an argument that would sweep all of software correctness into scope.
- **Residue routing:** the evidence-integrity flavor is already covered by **P-verification-evidence-09** (observed reality outranks authored belief) plus rescoped **P-verification-evidence-11**'s disclosure core.
- **Full record:** `inventory/groups/verification-evidence.md` § P-verification-evidence-10.

## P-verification-evidence-16 — Judgment-based behavior changes gated by a persistent labeled eval set

- **Reason (D4):** ML/heuristic product-QA change management — generic engineering process for product behavior (routing, object selection, blend weights, CLIPSeg math) with no documentation-alignment component. The eval worksheet as a *curated living artifact* is a different, rescopable principle — that content lives in rescoped P-structured-maps-16.
- **Residue routing:** recorded before/after comparisons → **P-provenance-records-05** (quantitative claims with comparability caveats); sustainable curation of the living worksheet → rescoped **P-structured-maps-16**.
- **Full record:** `inventory/groups/verification-evidence.md` § P-verification-evidence-16.

## P-verification-evidence-17 — Gate parameter tuning on declared minimum evidence quantity/diversity

- **Reason (D5):** Product parameter-tuning discipline (weights, thresholds, penalties; the ≥20-diverse-jobs bar) — same class as P-verification-evidence-16.
- **Residue routing:** the one documentation-shaped fragment — write the evidence bar down so "not enough evidence yet" is a documented state, not a per-agent judgment call — is noted under the provenance-records family (**P-provenance-records-08/14** documented-decision-state territory); it does not support a standalone principle in this framework.
- **Activation note:** the activation audit's proposed reclassification of this pid was mooted by the exclusion; no reclassification was applied.
- **Full record:** `inventory/groups/verification-evidence.md` § P-verification-evidence-17.

## P-agent-conduct-06 — One bounded, approved increment at a time

- **Reason (D6):** WIP-limiting/small-batch change management for phased code work ("work-in-flight never exceeds one reviewable unit") — generic change-management/orchestration process with no documentation object.
- **Residue routing:** the doc-legibility benefit (attributable diffs) is owned by **P-change-propagation-07** (surgical upkeep); "realignment passes are their own scoped task" by **P-change-propagation-10**; the bounded-increment lineage from the retired bootstrap protocol is recorded inside **P-agent-conduct-22**'s lesson text (see that record's Lineage note), not as a live principle.
- **Full record:** `inventory/groups/agent-conduct.md` § P-agent-conduct-06.

## P-agent-conduct-07 — Automation ships most-supervised; autonomy is opt-in per run

- **Reason (D7):** Agent-harness autonomy governance (manual commit prep, no auto repair loops, no model-as-reviewer) — runtime conduct that never touches documentation quality; no doc/map/instruction truthfulness invariant.
- **Residue routing:** none — no in-scope fragment identified.
- **Activation note:** the activation audit's proposed reclassification of this pid was mooted by the exclusion; no reclassification was applied.
- **Full record:** `inventory/groups/agent-conduct.md` § P-agent-conduct-07.

## P-agent-conduct-19 — Spend metered external budgets frugally; surface exhaustion

- **Reason (D8):** Pure resource-management runtime conduct (API-quota spending policy; the group notes call it "the thinnest evidence base in this group").
- **Residue routing:** the only doc-adjacent fragment — degradation is reported, never silent — is owned by the completion-gate principle **P-change-propagation-08** (post-merge home of P-verification-evidence-06's skips-surfaced-as-residual-risk clause).
- **Full record:** `inventory/groups/agent-conduct.md` § P-agent-conduct-19.
