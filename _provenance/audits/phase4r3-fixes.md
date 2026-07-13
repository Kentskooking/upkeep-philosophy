# Phase 4 R3 repair log

- **Repair basis:** `phase4r3-adjudication.md`
- **Repair shape:** one bounded, clustered pass; no staging or commit
- **Portable fingerprint before repair:** START `bdd7822c6733`; PRINCIPLES `04cd73395799`; STRUCTURES `c17b6a5a7e22`; METABOLISM `3c894b3d553b`; ADOPTION `712de90a4e8a`
- **Portable fingerprint after repair:** START `b7b26d1e976e`; PRINCIPLES `d6d816dc8f58`; STRUCTURES `83fdb1d5ce8f`; METABOLISM `254e9d4a8cad`; ADOPTION `b71e69ee8a6a`
- **Disposition impact:** trace notes and strengths were reconciled only where the portable owner, strength, qualification, or explicit non-port changed.

## Edit ledger

| File | Section | Cluster | Invariant restored | Change |
|---|---|---|---|---|
| `portable/START.md` | Charter and How To Use This Corpus | K1 / K3 | Descriptive truth and permission remain distinct, and host mechanisms are optional. | Narrowed host assumptions to artifacts, history, authority, and discoverability; defined roles; separated evidence history from adoption certification; made software and automatic loading conditional. |
| `portable/START.md` | Authority and activation | K1 / K5 / K8 | Copying cannot silently confer authority, and one logical entry relation has a terminating owner. | Limited START's owner role to routing and corpus self-maintenance; added explicit certification, pre/post-adoption routes, first-task activation, and one logical scoped entry relation. |
| `portable/PRINCIPLES.md` | Constitutional kernel | K1 / K3 | Reality decides facts while governing instruments decide authority. | Replaced the conflated authority ladder with epistemic and normative lanes; made unresolved authority conflicts blocking; generalized assurance, validation, and recovery outcomes beyond software and version control. |
| `portable/PRINCIPLES.md` | Conduct envelope | K3 / K4 | Controls have portable outcomes, bound roles, and safe fallbacks. | Added material-claim labels, certification separation, retention-governed scratch, risk-selected review independence, procedure precreation triggers, and a blocking rule for absent boundary contracts. |
| `portable/PRINCIPLES.md` | Baseline and ingress invariants | K3 / K5 | A host can recover its accepted baseline and cannot bypass adoption at ingress. | Promoted recoverable-baseline and non-bypassable-ingress outcomes while leaving their concrete mechanisms host-defined. |
| `portable/STRUCTURES.md` | Earning and activating structures | K2 / K4 / K5 | Corpus adoption and host structure signals are separate, observable events. | Defined activation kinds, a default trigger, bounded retrofit, roles, thresholds, first/next audits, and the lightweight single-owner default before multi-owner topology is earned. |
| `portable/STRUCTURES.md` | Owner, entry, and routing structures | K4 / K8 | Scoped authority is logically singular without prescribing one physical file. | Required one logical authority relation per scope, allowed controlled manifestations, defined exact routing signals, and constrained bootstrap shims to fact-free discovery. |
| `portable/STRUCTURES.md` | Maps, freshness, mirrors, guards, propagation | K2 / K3 / K9 | Every signal owns its threshold and every backstop has an actual firing event. | Added map triggers and overrides, recent-only early-audit labels, external-current versus authenticated-history evidence, supplemental freshness dimensions, host-native provenance, candidate-versus-admitted guards, and scheduled propagation backstops. |
| `portable/METABOLISM.md` | Rule Birth | K1 / K2 / K4 | Host-born rules can arise from all credible evidence classes without weakening the adopted baseline. | Accepted local recurrence, governing duties, credible external evidence, and consequence-based hazards; separately ratified the portable baseline; bound accountable roles and first/next audits. |
| `portable/METABOLISM.md` | Rule Audit and Death | K3 / K6 | Retirement is object-general and respects retention, security, reference, and temporal constraints. | Exempted the kernel from ordinary audit; generalized death to rules, mechanisms, sections, documents, and structures; added serving-reference checks, no-successor resolution, and retention-aware evidence handling. |
| `portable/METABOLISM.md` | Anti-process and provenance | K2 / K4 / K6 | Early-audit defaults remain provisional and provenance does not assume a file or tool. | Marked recent-only rules provisional, defined the seed as a host-approved durable channel, and generalized provenance outcomes to host-native evidence paths. |
| `portable/ADOPTION.md` | Shared installation contract | K5 | Installation is complete, scoped, and non-authoritative until certified. | Made installation one exact-set transaction with a pending state, certification event, scope, roles, thresholds, seed channel, landing route, and next audit; separated corpus bootstrap from host structure activation. |
| `portable/ADOPTION.md` | Entry Point B census and assessment | K2 / K7 | Legacy classification is global enough for reachability and atomic enough for safe decisions. | Added a cheap global census before tranches, homogeneous class eligibility, atomic assessment units, exclusive truth precedence, verification and hazard axes, and non-authoritative unverified states. |
| `portable/ADOPTION.md` | Entry Point B disposition and staging | K4 / K6 / K7 / K8 | Every assessed unit terminates without sample promotion or broken forward references. | Added sole-home and governed-derivative outcomes, made split nonterminal until container resolution, captured hazard evidence at matching granularity, ordered successor verification before retirement, and merged entry-shape decision with mutation. |
| `portable/ADOPTION.md` | Completion and steady state | K5 / K7 / K9 | Adoption closes only with total accounting and a live recurring control loop. | Added global census completion accounting, explicit project-entry survival, post-adoption steady state, owner-bound lag rules, and scheduled audit/propagation triggers. |
| `portable/ADOPTION.md` | Shared installation contract | K3 | A generic instruction cannot contain a banned origin-product token even through ordinary English homography. | Rephrased the five-file placement instruction after the pre-review residue sweep matched a banned product name; the interrupted review attempt was discarded before any report was produced. |
| `_provenance/inventory/DISPOSITION.md` | Trace-affected rows and summaries | K1-K9 | Dispositions describe the repaired claim strength and actual portable owner. | Reconciled early-audit qualifications, generalized mechanisms, outcome-level adaptations, owner moves, and the explicit non-port of P-authority-ownership-09; retained exactly one row per active PID. |

## Immediate repair checks

- `git diff --check`: pass, no output.
- Portable line counts: START 96; PRINCIPLES 166; STRUCTURES 260; METABOLISM 206; ADOPTION 157.
- Portable file count remains five.
- No file was staged or committed.
- Because shared definitions changed in every portable file, all seven review tracks must rerun; no R3 verdict carries forward.
