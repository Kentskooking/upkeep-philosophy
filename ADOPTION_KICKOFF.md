# General Adoption Kickoff

## Charter

**Role.** This is a project-agnostic launcher for adopting the adjacent five-file documentation-upkeep corpus into a declared target scope. It establishes the source/target boundary, selects the correct entry path, binds the host-specific questions the portable corpus cannot answer, and stops at the appropriate approval gates.

**Audience.** An agent or maintainer asked to incorporate this corpus into an empty, new, or existing project.

**This file is not** a sixth portable corpus file, an adopted policy, a certification event, a project template, or authority to modify either repository. The five files under `portable/` own the substantive rules. If this launcher conflicts with them, the portable corpus wins.

**Distribution status.** This launcher belongs to the distribution repository, outside `portable/`, and normally remains there as a read-only invocation source. Do not install it as part of the target's bootstrap control set. If host mechanics require a temporary local copy, classify that copy under the host retention regime strictly as non-authoritative transaction scratch outside the bootstrap and certified sets, and disposition it before certification. If a persistent local entrance is required, create only the minimum fact-free adapter permitted by `START.md`; do not relabel this substantive launcher as that adapter. If the host instead retains or relies on the launcher beyond the transaction, treat it as an ordinary host document and apply every resulting ownership, maintenance, signal, and disposition duty.

**Use when.** Beginning a new adoption transaction against a declared target. **Avoid when.** Performing ordinary work after adoption or maintaining the portable corpus itself.

**Maintenance class.** Living distribution adapter. The distribution repository's corpus steward maintains it through that repository's normal review channel. Recheck it whenever a portable filename, entry-selection rule, host-contract field, bootstrap boundary, reading route, or certification gate changes. It remains subordinate to the portable set and must be reviewed for route and semantic parity before distribution.

## Invocation Contract

### Zero-Parameter Quick Start

For ordinary whole-repository adoption, run the agent from the target repository's normal working root and give it this one canonical invocation. Replace only the launcher path; the remaining lines tell the agent how to resolve and record the defaults:

```text
Follow <path-to-distribution>/ADOPTION_KICKOFF.md to adopt the adjacent five-file corpus into the current repository. Use the launcher's zero-parameter defaults, preserve all pre-existing work, and stop at every authorization and certification gate.
Target root: the one unambiguous current repository root
Declared adoption scope: the whole current repository
Authority for this transaction: the current operator's explicit adoption request is supplied intent; establish its governing basis and limits before any write
Mode: assessment-and-plan
Corpus source: the directory containing the invoked launcher and its adjacent portable/ directory
```

Before entering the preflight, verify the exact five-file source and record its deterministic identity. The scope default applies only because the canonical invocation says `current repository`; do not apply it to a vaguely named project, monorepo subset, document-store scope, or session with multiple plausible roots. The operator request is not proof of higher authority and cannot waive an applicable constraint.

Do not default the entry point, host roles, thresholds, layout, landing surface, history or certification mapping, applicability owner, seed location, or any other host fact. Derive Entry Point A or B only from the target's transaction-start evidence under § Preflight And Entry Selection, and record every host binding as supplied, verified, proposed-pending, or blocking under § Bind The Host Contract.

Zero-parameter means zero required setup fields, not zero host decisions or approval gates. If the source, target, whole-repository scope, transaction authority, transaction-start state, existing-adoption state, or ownership of overlapping work cannot be established unambiguously, continue only with safe read-only orientation, state the proposed binding and evidence needed, and stop before dependent mutation. Do not infer that the distribution checkout itself is the target merely because it is the current root. If source and target overlap, distinguish an explicitly supplied in-target candidate from accidental self-adoption before writing; unresolved overlap is blocking.

The quick start grants no additional permission beyond `assessment-and-plan`. In particular, it does not authorize source edits, inherited-material repair, an existing project's public-route changes, certification, staging, committing, pushing, publishing, destructive disposition, or unrelated cleanup. Produce the required first-pass dossier and stop at § Approval And Continuation Gate unless the operator later authorizes an exact continuation.

### Explicit Bindings And Overrides

Prefer to run the adoption agent from the target project's normal working root. To override a safe default, to adopt less than the whole current repository, or when a default cannot be resolved, use the canonical invocation above and supply a replacement value for each affected labeled line: `Target root`, `Declared adoption scope`, `Authority for this transaction`, `Mode`, or `Corpus source`. An omitted value retains its default only when that default remains unambiguous; otherwise it is unresolved and blocks dependent mutation.

In either invocation form, `assessment-and-plan` is the default mode. It permits read-only preflight and, only under established authorization after the target, scope, and transaction authority are recorded, the bootstrap-control writes required by the selected entry procedure. It does not authorize repair of inherited material, public route changes in an existing project, certification, staging, committing, publishing, or unrelated cleanup.

If the target root is not supplied, propose the current project root only when it is unambiguous. Do not infer that the distribution checkout itself is the target merely because it is current. If source and target roles overlap materially, or if the target, scope, or authority is materially ambiguous, continue with safe read-only orientation, state a proposed binding, and stop before the dependent mutation. Never infer authority from filesystem access, tool capability, or knowledge of a path.

## Fixed Boundaries

- Treat the corpus source as read-only during adoption. Do not edit `portable/`, `_provenance/`, this launcher, or source history.
- Write only inside the declared target and only within the current task mode.
- Treat all pre-existing target changes as another actor's work. Capture target state before editing and stop on unexplained overlap.
- Do not stage, commit, publish, release, certify, delete, demote, or retire anything unless the operator separately authorizes that exact action and scope.
- Install only the five portable files as the corpus candidate. Whatever authorized transport materializes them, exclude `_provenance/`, this launcher, and the corpus-construction kickoff from the target's bootstrap control set.
- Do not edit the copied five-file candidate to add project-specific bindings. Keep host state in the target's adoption/seed channel, current applicability relation, surviving owner documents, or another host-approved control boundary.
- Do not preselect a directory layout, project entry, state-file cardinality, map, registry, provenance system, mirror, guard, or automation mechanism.

## Preflight And Entry Selection

Before copying bootstrap material or treating the corpus as selected:

1. Resolve the corpus source and verify that its portable set contains exactly these sibling files:
   - `START.md`
   - `PRINCIPLES.md`
   - `STRUCTURES.md`
   - `METABOLISM.md`
   - `ADOPTION.md`
2. Record an exact source identity. Use the host's available revision identity and a deterministic identity for each of the five files; do not assume a commit, tag, or release alone is certification.
3. Resolve the target root and declared scope. Capture its current state, history/index state when applicable, and pre-existing material before installing anything.
4. Identify applicable governing authority and the authorization basis for the adoption transaction. Keep descriptive truth and normative authority separate.
5. Inspect the target for a certified adoption or a durable pending adoption transaction covering the declared scope:
   - If adoption is certified, do not rerun entry unless a genuinely new scope is being adopted. Route ordinary work through the target's surviving project entry when one exists; otherwise use the certified fact-free landing adapter until first-owner cutover. From either surviving entry route, continue to `START.md`. Route a successor corpus through `START.md` § Corpus Self-Maintenance's exact-set amendment path.
   - If adoption is pending, validate and resume its recorded source identity, target baseline, entry point, scope, approvals, and current state. Do not recompute its entry point from today's bootstrap artifacts.
   - Only a scope with no covering adoption transaction selects a new entry point from its transaction-start state.
6. For a new adoption transaction, fix the entry point from the target state at transaction start:
   - **Entry Point A — Greenfield:** no pre-existing project material exists in the declared scope.
   - **Entry Point B — Existing Project:** non-corpus project artifacts or retained local/project-specific governing or operational material exist that must be inventoried or reconciled because they may affect descriptive truth, normative status, ownership, references, or lifecycle. This includes existing code or configuration when documentation is absent and those effects apply.
7. Do not count ambient law, externally maintained regulation, external contracts, organization-wide policy, current transaction authorization, or bootstrap-control artifacts created by this transaction as pre-existing project material merely by themselves. Record and obey applicable authority on either path.
8. Record the selected or resumed entry point and the evidence supporting it. Do not switch paths because corpus/bootstrap files are later added.

## Required Reading

Read in dependency order and use section routes rather than paraphrased copies:

1. `portable/START.md`
2. `portable/PRINCIPLES.md` § The Constitutional Kernel
3. The selected section of `portable/ADOPTION.md`
4. `portable/STRUCTURES.md` § How Structures Earn Their Existence
5. `portable/METABOLISM.md` § When Not To Add Process

Additionally:

- Read `portable/PRINCIPLES.md` § The Conduct Envelope whenever the current adoption work is delegated, before delegating further work, or before a proposed certification crosses the host's declared high-stakes threshold, including strictly solo work. Give every delegate the complete scope and non-goals, write boundary, verification depth, validation steps, and deliverable shape; require its report to state confidence, evidence basis, gaps, certification status, and any baseline changes. Record the governing owner's review-independence decision or authorized bounded exception before the affected certification.
- Read each owning catalog section needed to resolve its applicability row and every expressly earlier or narrower clause. A synopsis is not the authority.
- Before proposing certification, perform a whole-corpus adoption-integrity and route-integrity review in the dependency order prescribed by `START.md`.

## Bind The Host Contract

Record each binding below as supplied, verified, proposed-pending, or blocking. A proposal is not approval.

- declared target and adoption scope;
- governing authority and precedence;
- project store and history/retention mechanism;
- distinct capture, review, certification, and publication events;
- corpus steward and fallback;
- fallback takeover condition, delegated duties, authority limits, state-transfer evidence, and handback or escalation trigger;
- project landing surface;
- exact meanings for every materiality, risk, scale, stakes, volatility, cost, or consequence threshold used;
- owner, host home, fallback, and route for the current applicability relation;
- first audit trigger;
- seed/adoption-record channel, pending adoption operator, accountable steward, purpose and negative scope, date semantics, intake fields, retention/history treatment, first review trigger, graduation/retirement path, custody of the applicability relation, and the provisional fact-free route from the declared landing surface.

Keep the certification event and adoption date explicitly unset until the host-authorized certification of the exact reviewed state. Copy time and assessment-start time are not the adoption date.

## Install Only The Bootstrap Candidate

After the target, scope, and transaction authority are established, and only if bootstrap writes are authorized:

1. Select the narrowest host-appropriate project-store location without inventing a new hierarchy when an existing governed location is suitable.
2. Place the exact five-file candidate there with stable sibling routes.
3. Establish the pending seed/adoption-record channel and canonical current applicability relation. They may share a host artifact only when their immutable and mutable boundaries remain explicit; separate files are not universally required.
4. Label the candidate and all pre-certification control state pending and non-authoritative, except for the transaction-scoped kernel and bootstrap duties identified by the corpus.
5. Preserve the recorded source identity and the direction of any later import/update relation. Do not silently advance the candidate.

Do not treat installation as adoption. Copying creates a candidate; only the host's recorded certification event gives the exact reviewed set standing in its declared scope.

## Entry Point A — Greenfield Pass

When Entry Point A applies:

1. Initialize every catalog row and every expressly earlier/narrower clause from available evidence using the exact states required by `START.md`; do not use Entry Point B's assessment markers merely because the project is empty.
2. Establish the smallest fact-free discovery adapter from the declared landing surface to `START.md`, the current applicability relation, and the seed/record contract.
3. Do not create ordinary project documents or standing structures merely to resemble a mature project. Watch for each exact eligibility signal and record the gate decision when it fires.
4. If the first maintained host document outside the bootstrap control set is proposed, require its creation plan to satisfy the complete first-document contract and temporal-segregation override. Once created, treat it as the default topic home and establish and record the Document Content Standards and Propagation Loop eligibility results and gate decisions. If the first maintained host artifact is not a document, evaluate the Propagation Loop when that artifact is created. Keep the bootstrap route live until the exact first-owner transition is reviewed and certified.
5. Produce the installation proposal and completion-gate evidence. Leave certification pending unless the operator explicitly authorizes the exact reviewed set.

## Entry Point B — Existing-Project Pass

When Entry Point B applies:

1. Initialize every catalog row as the blocking non-catalog marker `assessment pending` and every expressly earlier/narrower clause as `unevaluated`, each with accountable role, evidence awaited, review bound, and guaranteed observable trigger.
2. Keep the provisional discovery route operator-held during assessment. Do not write or rewire the target's public entry before verified owner selection and the entry-reconciliation stage.
3. Treat existing project material as read-only testimony during assessment. The only assessed-material mutations permitted are independently necessary, scoped diagnostic perturbation under the corpus's consent and restoration rules, and immediate confirmed-hazard containment under its hazard-priority rule.
4. Run a global coverage census of governed artifacts and governing sources plus an inbound-reference and discovery-channel scan. This census is the closure denominator.
5. Deep-assess proportionally in prioritized tranches with an explicit budget and stop rule. Prove a homogeneous class before treating it as one; sample it and split every exception.
6. Normalize hybrids into independently actionable units. Classify descriptive truth, normative force, harmful-if-obeyed status, reference status, and proposed lifecycle outcome separately, using the exact Entry Point B labels.
7. Where history allows, bound decay evidence for each artifact or sampled homogeneous class: last-known-good or last-verified state, earliest known invalidating event when available, detection time, and uncertainty. Never collapse an unknown invalidation time into a point estimate.
8. Identify competing topic homes and candidate owners, but do not designate any owner, construct routing, repair, demote, retire, or consolidate during this pass. A known-wrong candidate may not receive owner status or incoming routes in any later pass until repaired and verified.
9. Resolve each applicability marker as evidence arrives. Before any certification proposal, every row must hold an exact catalog state and every earlier/narrower clause must be `condition absent` or `in force`; no assessment marker may remain.
10. Account separately for every atomic unit and every original container/path. Unknown reference status blocks destructive disposition.

## Required First-Pass Dossier

Return or record one integrated dossier containing:

- target root, declared scope, entry-point decision, and supporting evidence;
- corpus source identity and candidate destination;
- source and target preflight state, including preserved overlapping work;
- host-contract and seed-contract bindings, clearly separating approved, proposed, unresolved, and blocking fields;
- current applicability relation, including unresolved evidence and bounds;
- blocker ledger;
- exact staged implementation plan following the selected entry procedure;
- proposed verification and cold-start discovery checks;
- exact statement of what was written, what was not touched, which checks ran, and what remains unverified;
- explicit statement that no certification occurred.

For Entry Point A, additionally include:

- evidence that the transaction-start pre-existing-material set was empty;
- exact initial catalog-row and earlier/narrower-clause states;
- bootstrap-control set identity and exemption boundary;
- fact-free adapter route and any cold-start result;
- first-maintained-document status and any resulting gate decisions;
- greenfield completion-gate blockers.

Do not manufacture a census, deep-assessment plan, inherited-material classification, or candidate owner for an empty scope. Mark those Entry Point B fields not applicable.

For Entry Point B, additionally include:

- global census denominator, coverage method, exclusions, skip decisions, and proportional deep-assessment plan;
- inbound-reference and discovery-channel findings;
- atomic truth, authority, hazard, reference, lifecycle, and bounded-decay classifications;
- candidate owners and conflicts requiring authority;
- assessment-marker resolution status.

Subagent reports are testimony, not proof. The adoption operator independently checks the integrated target state and dossier evidence before presenting it for approval.

## Approval And Continuation Gate

Stop after the first-pass dossier unless the operator explicitly authorizes the exact next pass. Approval of a plan is not certification.

A later write-enabled continuation must:

1. Re-read this launcher and the current portable corpus.
2. Revalidate corpus identity, target state, dirty-work ownership, scope, and prior approval against the exact reviewed state.
3. Execute only the approved tranche and preserve the entry procedure's staged order.
4. Repair and verify viable owner candidates before or atomically with designation.
5. Establish forward resolutions before demotion or retirement and preserve governing retention requirements.
6. Establish eligibility from the owning exact signal or a recorded governing override; decide adoption through the owning gate; and complete any required activation cutover separately. Never infer any stage from inherited resemblance or predicted usefulness.
7. Reconcile and cold-start-test the surviving project entry only after owners are verified.
8. Reach the selected entry path's complete zero-blocker and exact-installation gate before proposing certification.
9. Apply the recorded review-independence requirement and resolve any required exception before certification.
10. Obtain explicit host authorization for the exact reviewed artifact and revision set. Do not infer certification from copying, saving, committing, merging, or publishing unless the host contract expressly maps that event to certification.

## Launcher Exit

After certified adoption, ordinary workers enter through the target's surviving project entry when one exists; otherwise they use the certified fact-free landing adapter until the first-owner cutover establishes that entry. From the surviving entry route, continue to `START.md`, `PRINCIPLES.md` § The Constitutional Kernel, the current applicability relation, and only the task-relevant active contracts. This launcher has no standing authority inside the adopted scope unless the host deliberately retains it under a declared role and maintenance contract.

Report final state with: target and scope; Entry A or B; source identity; installed candidate location; current adoption/certification status; applicability owner and route; files changed; verification actually run; blockers or residual drift; and the exact next authorized action.
