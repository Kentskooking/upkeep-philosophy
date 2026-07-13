# Phase 4 R3 Blind Portability / Origin-Residue Audit

## Scope and integrity gate

Blind external review of exactly these five files and no other repository content:

| File | SHA-256 | Frozen prefix | Result |
|---|---|---|---|
| `portable/START.md` | `bdd7822c6733f0c8d3d12367fb215ee4eff92f9521a283cb04239eddd81f864c` | `bdd7822c6733` | match |
| `portable/PRINCIPLES.md` | `04cd7339579919b3e78cc6273c75a903e86490910374849c4fb09bb41e3cea99` | `04cd73395799` | match |
| `portable/STRUCTURES.md` | `c17b6a5a7e2221ee83c6e5753769cb8bbb885e096da6791644c7cd809a9b7896` | `c17b6a5a7e22` | match |
| `portable/METABOLISM.md` | `3c894b3d553b567e85fabad03bf401920828cb824479b3215ec8f554ca82d6fc` | `3c894b3d553b` | match |
| `portable/ADOPTION.md` | `712de90a4e8a7ee9be5f1686004ce0c8c485ac5ccd4788f3019aaa592745495e` | `712de90a4e8a` | match |

Review posture: the corpus is evaluated as portable to brand-new and legacy projects, including non-software, non-agentic, regulated, physical, and manually administered projects. Severity means: **BLOCKER** = unsafe or self-defeating across legitimate target projects; **MAJOR** = materially narrows portability or makes a rule non-executable; **MINOR** = localized residue or overstatement that does not alone defeat adoption.

## Findings

### BLOCKER-01 — Descriptive truth is incorrectly made the apex of normative authority

- **Location:** `portable/START.md:17-29`; `portable/PRINCIPLES.md:16-21`, especially line 18; `portable/PRINCIPLES.md:93-98`; `portable/ADOPTION.md:148`.
- **Rationale:** “Observed reality outranks every written statement” is valid for a descriptive claim about current state, but not for laws, contracts, safety rules, signed approvals, ethical constraints, or an operator's delegated authority. Current practice can be verifiably real and still prohibited. Likewise, a live operator instruction must not automatically outrank a stored governing instrument. The corpus conflates evidence priority with permission and policy priority, despite later saying authority derives from a governing contract.
- **Correction:** Split the model into at least (a) epistemic authority for claims about what currently exists and (b) normative authority for what may or must be done. Keep observed evidence at the apex only of the first. Require the second to be derived from applicable law, contract, charter, ownership, and delegated authority; explicitly state that neither observed practice nor a live instruction can waive a higher governing constraint.

### BLOCKER-02 — Local-incident-only birth forbids preventive, legal, and externally learned safeguards

- **Location:** `portable/METABOLISM.md:14-28`; `portable/STRUCTURES.md:30-34`, `112`, `152`, `174`; `portable/ADOPTION.md:40-53`, `66-68`, `141-144`.
- **Rationale:** “No observed drift, no rule,” “never map before the first wrong turn,” and “not before” local rationale-loss require a host project to pay for a local incident before installing controls. Legitimate sources of preventive structure include law, contract, accreditation, hazard analysis, established domain evidence, predecessor-project incidents, insurer requirements, accessibility needs, and an irreversible-loss scenario. This is especially unsafe in clinical, industrial, financial, public-record, or physical operations where the first incident may be unacceptable.
- **Correction:** Admit a rule or structure on any declared evidence basis: observed local recurrence, credible external evidence applicable to the same risk, governing requirement, pre-mortem/hazard analysis with consequence above a declared threshold, or a reversible low-cost control justified by expected loss. Record the evidence class and re-audit it; do not require local harm.

### BLOCKER-03 — Immediate corpus adoption violates its own anti-import rule

- **Location:** `portable/START.md:23-25`; `portable/PRINCIPLES.md:12-14`, `100-102`; `portable/METABOLISM.md:18-28`; `portable/ADOPTION.md:32-38`, `143-144`.
- **Rationale:** The corpus imports twelve unconditional rules and multiple conditional rule families at adoption, while B1 says every standing rule must trace to drift “actually observed in this project,” B2 says one incident does not justify a mandate, and ADOPTION warns not to import another project's mechanisms wholesale. No host-local derivation is supplied for the constitutional kernel. Labeling imported rules “constitutional” does not resolve the self-application failure.
- **Correction:** Make the initial kernel a clearly labeled candidate baseline whose clauses are justified by portable first principles or by an explicit governing-risk rationale independent of local incidents. Alternatively, require a host ratification pass that accepts, modifies, or leaves each clause dormant. Reconcile B1/B2 so they do not claim host-local incident provenance for imported corpus rules.

### BLOCKER-04 — Retirement requires verbatim preservation even when preservation is prohibited or harmful

- **Location:** `portable/METABOLISM.md:134-144`; propagated at `portable/STRUCTURES.md:65`, `187-192`; `portable/ADOPTION.md:94`, `113-115`, `127-128`.
- **Rationale:** The invariant that history is “preserved verbatim” has no exception for secrets, personal data, harmful instructions, classified material, licensed content, court-ordered deletion, retention schedules, records holds, or a subject's erasure rights. The existing “hazardous archive” language still assumes retention is allowed. This can make the prescribed retirement transaction illegal or unsafe.
- **Correction:** Make preservation subordinate to the governing retention, privacy, security, intellectual-property, and legal-hold regime. Permit redaction, cryptographic destruction, tombstone metadata, restricted evidence escrow, or preservation of a non-sensitive rationale instead of the original. Record what was removed and under which authority when even that record is permissible.

### BLOCKER-05 — Audit metadata is declared universally safe to add

- **Location:** `portable/METABOLISM.md:112-116`; duplicated at `portable/STRUCTURES.md:225`.
- **Rationale:** “Always safe and may be done freely” is false for signed documents, fixed or externally owned schemas, checksummed packages, legal records, calibrated artifacts, paper forms, regulated submissions, immutable logs, and consumers that reject unknown fields. Additive bytes or fields can change signatures, identity, rendering, validation, serialization, or legal status. The duty also conflicts with the corpus's own permission rule.
- **Correction:** Replace the universal conclusion with a precondition: add metadata only through an authorized extension point proven not to change identity, computation, consumption, signature, or retention class. Otherwise keep a separately linked audit record. Require a compatibility check and governing authority before mutation.

### MAJOR-01 — Version-control vocabulary remains a hard host model, not a translation layer

- **Location:** `portable/START.md:13`, `23`, `53`, `87`; `portable/PRINCIPLES.md:67-70`, `79-91`, `108-113`; `portable/ADOPTION.md:19`, `25-28`, `32-34`, `79`.
- **Rationale:** START permits an “equivalent history mechanism,” but the constitutional rules still equate committing with certification, require file-set commit scoping, classify scratch by version-control membership, and reason in branches, parents, diffs, and working trees. Many records systems auto-journal drafts; many certified systems distinguish saving, versioning, approval, issue, and release. Translating all of these to one “commit” destroys their distinct semantics.
- **Correction:** Define abstract events—capture, revision, review, approval/certification, publication/release, and supersession—and map host mechanisms to them during adoption. Make VCS terms software examples only. Do not assume a history write is an approval.

### MAJOR-02 — Mechanical enforcement is required where no mechanical layer may exist

- **Location:** `portable/PRINCIPLES.md:23-28`, especially line 25; echoed at `portable/STRUCTURES.md:50`, `220-226`.
- **Rationale:** Pairing every safety-relevant textual boundary with a mechanical control is impossible for many human, contractual, physical, or advisory processes. “Permissions, machine validation, and guards enforce it” excludes supervision, physical controls, segregation of duties, signed authorization, training, and legal remedies. A project with no automatable control is left permanently noncompliant.
- **Correction:** Require an effective enforcement or assurance layer proportionate to the risk, with mechanical enforcement preferred only where feasible and authorized. Name valid non-mechanical control classes and require honest residual-risk disclosure when no control can guarantee the boundary.

### MAJOR-03 — The scratch-artifact rule can violate recordkeeping duties

- **Location:** `portable/PRINCIPLES.md:86-91`.
- **Rationale:** The unconditional default that plans, working notes, and orchestration state stay outside history and are forbidden by machine configuration is not portable to research notebooks, public records, quality systems, investigations, design-control files, litigation holds, or regulated decision trails. An operator-only exception is too narrow; the governing retention regime, not individual direction, decides.
- **Correction:** Classify ephemeral versus record material under the host's retention and evidence policy. Default to excluded only when the artifact is lawfully disposable and not required for reproducibility, accountability, safety, or audit. Treat automation as optional enforcement.

### MAJOR-04 — Routed reading reaches terms and gates before they are defined

- **Location:** reading route `portable/START.md:31-38`; first uses at `portable/PRINCIPLES.md:18-21` (“owner document”), `39-46` (“completion gate,” “high-stakes surfaces”), `60-63` (“narrowest owner”), `110` (“high-stakes”), `114` (“verification tier”), `115` (“nontrivial”); additional undefined gates at `portable/STRUCTURES.md:53-54`, `61`, `141-142`, `157`, `163` (“risk/scale,” “substantial,” “high-volatility”).
- **Rationale:** START explicitly tells readers not to load all files and to enter siblings at named sections. The mandatory kernel therefore uses structure terms before STRUCTURES defines them, while “verification tier” is not defined anywhere in the five-file corpus. Subjective qualifiers control whether mandatory duties fire but have no host declaration point or decision test.
- **Correction:** Put a minimal glossary and gate-declaration contract in START, inline-define every kernel term needed before routed jumps, and either define verification tiers or remove the term. Require each host to declare thresholds/owners for high-stakes, high-volatility, substantial, expensive, nontrivial, and risk/scale conditions before those labels can activate duties.

### MAJOR-05 — Core rules retain a software/runtime ontology

- **Location:** `portable/PRINCIPLES.md:109-115`, `126-145`; `portable/STRUCTURES.md:54`, `56-57`, `82`, `118-121`, `129`, `137-142`, `157-159`, `181`, `186`, `196`, `206`, `212-226`, `242-245`; `portable/METABOLISM.md:63`, `150`; `portable/ADOPTION.md:90-96`, `109`, `117`, `130`.
- **Rationale:** “Seam is a module boundary,” codebase, runtime introspection query, current branch, schemas, syntax passes, patches, baselines, checkpoint tags, rollback commands, production/debug, invocation/registration surfaces, generators, and wrappers are not merely examples: several are the nouns used to state mandatory rules and tie-breaks. A non-software project cannot reliably derive “stable module boundary” or “run the guard” from these clauses.
- **Correction:** State all mandatory rules in domain-neutral terms such as responsibility boundary, controlled artifact, observation method, revision identity, recovery procedure, operating context, and transformation. Put software vocabulary in explicitly labeled examples alongside at least one non-software example.

### MAJOR-06 — Exactly-one owner and entry mechanisms are over-universalized

- **Location:** `portable/START.md:79-83`; `portable/STRUCTURES.md:46-49`, `91-100`; `portable/ADOPTION.md:109`, `130-131`.
- **Rationale:** Exactly one authoritative location and exactly one entry file are mechanisms, not portable invariants. Multilingual, accessibility, offline/online, jurisdictional, security-tiered, multi-site, or jointly governed projects may require several controlled authoritative manifestations or entrances. Redirect stubs are not always possible across media or organizations.
- **Correction:** Preserve a single declared authority relation or conflict-resolution rule, not necessarily one physical file. Allow multiple controlled entries/representations when their audience, medium, access, or jurisdiction differs; require explicit equivalence, precedence, synchronization, and divergence handling.

### MAJOR-07 — Claimed “illustrative” mechanisms are repeatedly mandatory

- **Location:** portability disclaimers at `portable/PRINCIPLES.md:7`, `102`, `133`; `portable/METABOLISM.md:12`; `portable/ADOPTION.md:144`; mandates at `portable/PRINCIPLES.md:114-115`, `130-137`, `143-146`; `portable/STRUCTURES.md:96`, `118`, `129`, `140`, `162-164`, `179-186`, `202-206`, `223-225`, `242-249`; `portable/METABOLISM.md:174-178`.
- **Rationale:** The text says mechanisms are examples, then mandates a verification tier, predictable dated location, protected-core representation, patch exchange, exact recipe reuse, one entry file, per-session shards, machine-resolvable identifiers, fixed guard cadence, co-update manifests, default owners, and one seed file. A porter cannot tell which nouns are substitutable and which are conformance requirements.
- **Correction:** For every rule, separate “required outcome/invariant” from “possible mechanisms.” Use MUST only for the outcome and mark each mechanism MAY/for example. Where a mechanism truly is mandatory, state the portability premise that makes it so and remove the global illustrative claim.

### MAJOR-08 — The incident evidence bar contradicts full activation on a single signal

- **Location:** `portable/METABOLISM.md:24-28`; `portable/STRUCTURES.md:28-30`, `42-61`, `112`, `152`, `174`, `216`; `portable/ADOPTION.md:53`, `57`, `63-71`.
- **Rationale:** B2 says one incident justifies an entry, not a mandate. Yet several single events—a second document, one wrong turn, one reader-found stale fact, first rationale-loss pain, or first maintained artifact—activate an entire section and retrofit all members to its attached constitution. ADOPTION line 53 says to watch for recurrence when a signal fired only once, while line 57 says to adopt promptly when it fires. The adopter cannot determine the compliant action.
- **Correction:** Give every adoption signal an evidence strength and consequence. A first event may create a candidate/record; recurrence or declared consequence may activate a minimal structure; additional mechanisms should each clear their own evidence bar. Remove conflicting “promptly adopt” versus “watch” instructions.

### MAJOR-09 — Freshness is forced into two idioms and exactly one anchor

- **Location:** `portable/STRUCTURES.md:162`.
- **Rationale:** “Two anchor idioms exist” and “exactly one” are underived numeric prescriptions. Legitimate anchors include validity windows, edition/release, jurisdiction, approval status, observation time, source version, event sequence, calibration period, and combinations of them. A claim may need both source revision and effective period; forcing one loses material context.
- **Correction:** Define required freshness dimensions and let the host choose one or more anchors sufficient to disambiguate them. Present review stamps and change-event anchors as examples, not an exhaustive binary.

### MAJOR-10 — External facts are forbidden from controlled internal use

- **Location:** `portable/STRUCTURES.md:158`.
- **Rationale:** “Never answer from internal copies” and reverify at use time fail when the primary source is unavailable, mutable, paywalled, later corrected, legally non-retroactive, or when the authoritative object is the captured edition effective for a transaction. Auditable work often must rely on a retained, authenticated snapshot rather than today's external page.
- **Correction:** Distinguish current external state from point-in-time governing evidence. Prefer live primary verification for current claims when available, but permit authenticated retained copies with capture time, edition, provenance, and declared validity. Specify fallback and uncertainty behavior.

### MAJOR-11 — Independent approval is mandated for all delegated or high-stakes work

- **Location:** `portable/PRINCIPLES.md:104-112`, especially line 110.
- **Rationale:** A separate implementer and approver may be impossible for sole practitioners, emergency response, small community projects, or a single legally accountable professional. “High-stakes” is undefined, so the duty can silently activate everywhere. Independence is a risk control, not a universally available topology.
- **Correction:** Require a risk-based independence decision. When separation is required but unavailable, name compensating controls such as delayed self-review, external spot review, dual evidence, narrower scope, reversible staging, or an explicit exception authorized by the governing body.

### MAJOR-12 — A zero-context reader's every gap is declared a defect

- **Location:** `portable/STRUCTURES.md:61`.
- **Rationale:** A reader without authoring context can expose gaps, but can also be outside the audience, misunderstand the charter, or request intentionally excluded detail. Treating every surfaced gap as a mandatory defect bypasses ownership, scope, cost, and evidence tests.
- **Correction:** Treat zero-context findings as review evidence to triage against audience, charter, risk, and owner judgment. Require resolution—fix, clarify, reject with rationale, or defer—not automatic acceptance.

### MAJOR-13 — Existing-project truth classification is non-exhaustive and overclaims from spot checks

- **Location:** `portable/ADOPTION.md:85-103`, especially lines 89 and 97-102; dispositions at `107-115`.
- **Rationale:** “Current / stale / falsified / vestigial” omits unknown, mixed, normative, future-effective, jurisdiction-dependent, disputed, superseded-but-binding, and unverifiable. Calling an artifact “current” because spot-checked claims match promotes untested claims. Conversely, saying a skipped document “keeps its unexamined authority” grants authority by omission rather than designation.
- **Correction:** Add explicit unknown/unverified, mixed, normative, future-effective, and context-dependent states as needed; classify at claim granularity; label the verified coverage and never infer whole-artifact currency from a sample. A skipped artifact remains unassessed and non-promoted unless pre-existing governing authority says otherwise.

### MAJOR-14 — The seed record hard-codes one versioned file before local need is established

- **Location:** `portable/METABOLISM.md:174-178`; invoked at `portable/ADOPTION.md:28`, `53`, `57`, `79`, `94`.
- **Rationale:** A “single dated, versioned records file” is an underived storage mechanism and an explicit exemption from the corpus's anti-aspiration/new-file rules. Physical logbooks, case systems, ticket queues, controlled forms, databases, and projects with access-separated records cannot or should not collapse mandated records into one file.
- **Correction:** Define a seed record as the smallest host-approved durable record channel, not a file. Permit an existing register, case record, controlled notebook, database, or other history mechanism; require routing and retention semantics rather than cardinality or format.

### MAJOR-15 — The two entry points omit inherited external authority and partial/mixed adoption

- **Location:** `portable/ADOPTION.md:9`, `15`, `19`, `73-79`.
- **Rationale:** The A/B test keys only on project-authored documentation predating adoption and says adoption runs once. A new organization can inherit contracts, regulations, customer manuals, site procedures, acquired assets, or an external quality system without project-authored prose; a legacy project can also adopt by division, site, jurisdiction, or document class. Those states are neither greenfield nor the specified existing-project condition.
- **Correction:** Key assessment to any inherited artifact or governing source that may affect current authority, regardless of authorship. Permit scoped and repeated adoption with an explicit boundary, prior adoption state, and reconciliation rule.

### MAJOR-16 — Discoverability is reduced to tooling/session auto-loading

- **Location:** `portable/START.md:13`, `81`, `85`; `portable/STRUCTURES.md:91-100`, especially line 100; `portable/METABOLISM.md:47-51`; `portable/ADOPTION.md:27`, `79`, `90`, `121`, `130`.
- **Rationale:** START says auto-surfacing rules are dormant where automation does not exist, but adoption still requires fresh sessions to “encounter” START and STRUCTURES says documentation has “zero value” if tooling never loads it. Human readers may discover controlled documentation through training, signage, a binder index, onboarding, a records system, or a supervisor. The repeated “surface/wire/wrapper/fresh session” vocabulary reveals a harness-specific origin.
- **Correction:** Define discoverability outcome-first: intended readers can locate the governing entry at the point of need. List automated loading as one optional channel alongside human and physical channels. Make auto-surfacing duties explicitly conditional everywhere, not only in START.

### MAJOR-17 — Executable guards have a fixed universal run cadence

- **Location:** `portable/STRUCTURES.md:212-225`, especially line 223; related `portable/STRUCTURES.md:129`, `163`; `portable/METABOLISM.md:162-166`.
- **Rationale:** “After each edit” plus periodic global execution can be impossible or wasteful for costly simulations, laboratory verification, physical inspections, vendor certification, or manual controlled checks. The adoption signal says machine-checkable, but the cadence still needs consequence, cost, and availability derivation.
- **Correction:** Require a declared coverage and cadence justified by risk, change type, cost, and maximum tolerated stale interval. Permit per-change, sampled, scheduled, release-gate, or independent-certification strategies; disclose what each does not cover.

### MAJOR-18 — Provenance mandates session shards and machine-resolvable recovery coordinates

- **Location:** `portable/STRUCTURES.md:170-188`, especially lines 179, 181, 184, 186; `portable/METABOLISM.md:53-63`.
- **Rationale:** Dated per-session shards, an index, machine-resolvable IDs, run records, checkpoint tags, and copy-paste rollback commands are a software execution pattern. Paper decisions, oral approvals later minuted, physical configurations, externally numbered records, and irreversible actions may have none. These are written in the attached constitution, not clearly as optional examples.
- **Correction:** Require sufficient provenance to identify the decision, evidence, authority, time/era, and available recovery or mitigation. Allow host-native identifiers and explicitly record irreversibility when no undo handle exists. Present shards, indexes, tags, and commands as optional implementations.

### MINOR-01 — The duplicate-copy arithmetic states inevitable staleness as a fact

- **Location:** `portable/STRUCTURES.md:46`.
- **Rationale:** “N independent copies ... means N−1 copies silently going stale” is rhetorically neat but not logically true; controlled synchronized copies can remain current, and any of the N copies could become stale. It weakens a sound drift-risk argument with a false numeric claim.
- **Correction:** Say that N independently maintained copies create N update obligations and ambiguous divergence risk unless synchronization and precedence are controlled.

### MINOR-02 — Existing-project completion is mislabeled “greenfield steady state”

- **Location:** `portable/ADOPTION.md:133`.
- **Rationale:** Realignment does not erase inherited history, constraints, or legacy artifacts. Calling the result greenfield can encourage readers to forget continuing legacy duties.
- **Correction:** Rename it “post-adoption steady state” or “aligned steady state.”

### MINOR-03 — Historical records are required to carry present-tense operational guidance

- **Location:** `portable/STRUCTURES.md:184`.
- **Rationale:** Requiring every record entry and every detail-dense section to end with current guidance makes a frozen history item contain a freshness-sensitive operational statement, undermining temporal segregation and creating another update surface.
- **Correction:** Route to the current owner for operational guidance. Allow a dated “implication at the time” in the record, but do not require present-tense instructions inside frozen history.

## Clean-scan results

- **Frozen hash gate:** clean; all five files match the supplied frozen prefixes.
- **Named vendor/product residue:** clean; no vendor, hosted platform, model, IDE, or proprietary product name was found.
- **Host-specific absolute paths:** clean; no absolute filesystem path, home directory, drive letter, or named host was found. The generic path/location assumptions are covered in findings above.
- **Pinned software dependency/runtime assumptions:** clean for named languages, package managers, runtime versions, and dependency versions. Abstract runtime and software-workflow assumptions remain and are reported above.
- **Origin-identifying names or incident IDs:** clean; no project codename, organization, person, ticket, job ID, or dated origin incident was found. Incident-shaped rules and examples remain and are reported above.
- **Sibling filenames and section routes:** no visibly broken sibling filename or named section route was found during the five-file read.

## Count and verdict

| Severity | Count |
|---|---:|
| BLOCKER | 5 |
| MAJOR | 18 |
| MINOR | 3 |
| **Total** | **26** |

**Verdict: FAIL — not portable as claimed.** The corpus has no named vendor/path residue, but its constitutional authority model, local-incident admission rule, preservation rule, and “always safe” instrumentation claim are unsafe across legitimate target projects. Beyond those blockers, mandatory VCS, software-runtime, session/harness, single-file, single-entry, fixed-cadence, and machine-resolvable mechanisms remain embedded in rules presented as universal or merely “illustrative.” The corpus needs an outcome-first abstraction pass and explicit regulated/non-software counterexamples before it can be called portable.
