# _provenance — non-portable working artifacts

**This directory is non-portable and must never be bundled with the portable framework.**

Everything here retains full references to the origin project (PromptHelper, `/home/kentskooking/projects/prompthelper-local/`). It exists to make the portable corpus in `portable/` auditable: every portable claim should trace back to evidence recorded here.

Contents:

- `baselines/` — output- and source-repository Git baselines captured at task start, used to verify the source specimen was never modified.
- `extraction/` — Phase 1 raw extraction records, one file per corpus cluster, plus git-archaeology findings.
- `inventory/` — the deduplicated Principle Inventory (index at `../PRINCIPLE_INVENTORY.md`, full records under `inventory/groups/`).
- `audits/` — adversarial audit reports and fix logs for Phase 1, and later traceability/portability review artifacts.
- `PRINCIPLE_INVENTORY.md` — master index of consolidated principles.
- `CONTRADICTION_REGISTER.md` — logged conflicts and overlaps, deliberately left unresolved until synthesis.
- `PHASE4_APPROVAL_ADDENDUM.md` — the dated user approval that amends the Phase 4 synthesis authority without rewriting the Phase 2 checkpoint.

Rules for this directory:

1. Never copy content from here into `portable/` without stripping all origin references; `portable/` must contain zero origin residue.
2. Never edit the source repository; it is a read-only specimen.
3. Historical claims here carry labels (`documented`, `corroborated`, `inferred`, `unknown`) — never promote `inferred` to fact downstream.
