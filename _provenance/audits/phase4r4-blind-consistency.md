# Phase 4 R4 Blind Internal-Consistency Review

## Verdict

**FAIL** — 0 blockers, 2 majors, 3 minors. PASS requires zero blockers and zero majors.

## Reviewed candidate and hash verification

| Portable file | Required SHA-256 | Before review | After report write | Result |
|---|---|---|---|---|
| `portable/START.md` | `b7b26d1e976e4044dcf6c9391050dd06bd9c8bb7b5163c5e6deae2b86eae7765` | `b7b26d1e976e4044dcf6c9391050dd06bd9c8bb7b5163c5e6deae2b86eae7765` | `b7b26d1e976e4044dcf6c9391050dd06bd9c8bb7b5163c5e6deae2b86eae7765` | MATCH |
| `portable/PRINCIPLES.md` | `d6d816dc8f5869fa12be97457c19655a5f16ed68ef9baf1ed4deb5d5d04f23e5` | `d6d816dc8f5869fa12be97457c19655a5f16ed68ef9baf1ed4deb5d5d04f23e5` | `d6d816dc8f5869fa12be97457c19655a5f16ed68ef9baf1ed4deb5d5d04f23e5` | MATCH |
| `portable/STRUCTURES.md` | `83fdb1d5ce8ff799846e4171178d8a7184e4b57f1355e1414075ff9e927d30fc` | `83fdb1d5ce8ff799846e4171178d8a7184e4b57f1355e1414075ff9e927d30fc` | `83fdb1d5ce8ff799846e4171178d8a7184e4b57f1355e1414075ff9e927d30fc` | MATCH |
| `portable/METABOLISM.md` | `254e9d4a8cadfa3d77fb273650a3098f18f64d56cd914c63940ffc4c819fa730` | `254e9d4a8cadfa3d77fb273650a3098f18f64d56cd914c63940ffc4c819fa730` | `254e9d4a8cadfa3d77fb273650a3098f18f64d56cd914c63940ffc4c819fa730` | MATCH |
| `portable/ADOPTION.md` | `b71e69ee8a6a8ca894e5415eb8d304c3c14f615a77ea2eecba79919f6f690b7c` | `b71e69ee8a6a8ca894e5415eb8d304c3c14f615a77ea2eecba79919f6f690b7c` | `b71e69ee8a6a8ca894e5415eb8d304c3c14f615a77ea2eecba79919f6f690b7c` | MATCH |

No pre-review or post-write mismatch was observed.

## Scope attestation

This was a separate fresh blind review. I read only `portable/START.md`, `portable/PRINCIPLES.md`, `portable/STRUCTURES.md`, `portable/METABOLISM.md`, and `portable/ADOPTION.md`. I did not read `.git`, `_provenance`, any prior report (including the legacy-operator report), or any other project file. I did not edit a portable file or any other file; this report is the only written artifact.

## Consistency method

I traced definitions and authority states from selection through pending adoption, certification, and steady state; expanded the existence-condition/default-trigger rules against each catalog section; checked every cross-file ownership claim and routed section; paired birth, activation, audit, and retirement rules; and exercised boundary cases involving a pending seed channel, live verification, repairable drift, unreferenced retirement, and the two non-artifact catalog sections.

## Findings

### 1. Major — The seed record's own existence condition and route presuppose states that adoption requires it to create

**Portable citations.** `METABOLISM.md:174-178` calls the seed record the sanctioned day-one channel, but gives it the existence condition “the corpus is adopted” and requires its route to come from “the project entry.” The corpus distinguishes selection/pending state from certified adoption: selection gives only the kernel transaction authority and certification gives the baseline standing force (`START.md:25`), while pending candidates remain non-authoritative (`START.md:80-82`). Greenfield must select the seed channel and write the installation record before certification (`ADOPTION.md:25`, `ADOPTION.md:28-30`). Existing-project entry is stricter: it must establish a **pending** seed-channel record before assessment and defer final certification (`ADOPTION.md:83`), while the project entry is not decided and reconciled until stage 6 (`ADOPTION.md:140`).

**Consequence.** The bootstrap channel is required before either of its stated prerequisites exists. Under the literal lifecycle, a pending adoption must either create records while the seed contract is dormant, pretend the corpus is already adopted, or invent a final project-entry route before Entry B has assessed which inherited entries survive. The latter can make the seed record unreachable or falsely authoritative after entry reconciliation.

**Correction.** Change the seed record's existence condition to begin when the corpus is selected for an authorized adoption transaction and the full provenance structure is dormant. Define its pre-certification status as pending and non-authoritative, owned by the adoption operator. Permit a provisional route from the declared landing surface during Entry B, then require stage 6 to atomically rebind and verify that route from the reconciled project entry before certification.

### 2. Major — Entry B both permits perturbing verification and declares hazard quarantine the sole non-read-only exception

**Portable citations.** Entry B expressly says potentially perturbing verification uses the Conduct Envelope's consent posture (`ADOPTION.md:85`). That posture allows scoped authorization for an observation that mutates state, spends resources, launches automation, or moves sensitive content (`PRINCIPLES.md:119-122`). Entry B's procedure branch likewise permits actual execution of inherited templates, checklists, or procedures when independently necessary and within that consent posture (`ADOPTION.md:102`). But the governing assessment paragraph says assessment is read-only and that immediate hazard quarantine is “the sole exception” (`ADOPTION.md:93`, with the quarantine mutation defined at `ADOPTION.md:131`).

**Consequence.** The same phase gives mutually exclusive answers for a necessary live verification: one branch authorizes it under consent, while the phase invariant says every non-hazard mutation is forbidden. An operator cannot tell whether an authorized, reversible diagnostic execution is valid Entry B assessment evidence or a prohibited second exception. Choosing the former violates the stated sole exception; choosing the latter can make verification required for a `current` verdict impossible even where a safe authorized path exists.

**Correction.** Define the boundary explicitly. Either (a) make the assessment subject structurally read-only while listing two controlled exceptions—authorized diagnostic perturbation under `PRINCIPLES.md:121` and hazard quarantine under `ADOPTION.md:131`—or (b) prohibit live perturbation during assessment and restrict `ADOPTION.md:102` to read-only/sandboxed execution or sanctioned substitute evidence. State which mutations count as assessment, containment, and later construction.

### 3. Minor — Corpus supersession has incompatible direct-retirement and mandatory-demotion paths

**Portable citations.** The corpus-owned self-maintenance contract permits the steward to “demote the corpus file in place … or retire it” when host policy supersedes it (`START.md:86`). The general structure and death rules agree that demotion occurs only while a unit remains used or referenced; otherwise direct retirement is permitted (`STRUCTURES.md:41`, `METABOLISM.md:128-138`). But Self-Application says the same host-policy supersession requires the file to be demoted and **then** retired, without the use/reference condition (`METABOLISM.md:205`).

**Consequence.** An unreferenced superseded corpus file has two incompatible prescribed transactions. One requires an unnecessary intermediate stub/state; the other forbids creating it. The discrepancy is bounded because both routes eventually remove authority, but it makes exact lifecycle compliance and audit evidence inconsistent.

**Correction.** Make `METABOLISM.md:205` conditional: demote first only while the file is used or must absorb inbound references; otherwise proceed directly to D2. Use the same conditional wording in START, STRUCTURES, and Self-Application.

### 4. Minor — START routes repairable stale/falsified documents to conditional structures whose existence conditions may not hold

**Portable citations.** START's authority section sends a prose/evidence mismatch to Rule Audit (`START.md:23`), but its task table sends a stale document first to Freshness Machinery and a falsified document first to Rule Death (`START.md:69-70`). Freshness Machinery activates only for facts changing on an uncontrolled schedule or a stale fact found by a reader (`STRUCTURES.md:153-157`); ordinary missed co-update drift found by an audit need satisfy neither condition. D2 activates only when a governed unit is superseded, prohibited, dissolved, or no longer earns its cost (`METABOLISM.md:134-138`); a repairable current owner that contains a false claim need satisfy none of those retirement conditions. Dedicated realignment and the propagation completion gate own repair of leaked owner drift (`METABOLISM.md:81-85`, `STRUCTURES.md:243-252`).

**Consequence.** Two explicit START rows can terminate at dormant or inapplicable destinations for common repairable drift, while START's own authority paragraph points elsewhere. A reader can either abandon the route or incorrectly infer that staleness always earns freshness machinery and falsification always earns retirement.

**Correction.** Route repairable stale/falsified current-state content first to verification plus the Propagation Loop/dedicated realignment. Branch from there to Freshness Machinery only when its adoption signal holds, and to Rule Death only when a D2 existence condition/retirement signal holds. Keep Entry B as a secondary route only during pending adoption.

### 5. Minor — “Structure” is defined as an artifact class but the one-for-one structure table includes a non-artifact constitution and a procedure

**Portable citations.** STRUCTURES defines a structure as an “artifact class with a maintenance contract” and enumerates owner documents, routing layers, maps, freshness machinery, provenance records, mirrors, and guards (`STRUCTURES.md:5`, `STRUCTURES.md:17`). It then says Document Content Standards is a shared constitution “not a separate artifact” (`STRUCTURES.md:72-76`) and calls the Propagation Loop a standing procedure (`STRUCTURES.md:237-241`). ADOPTION nevertheless requires its watch table to track STRUCTURES sections one-for-one (`ADOPTION.md:11`), labels both entries as structures (`ADOPTION.md:61-71`), and applies the generic instruction to record “each structure's” creation date and attached constitution (`ADOPTION.md:57`). General activation rules also speak of every activated structure's members, accountability, creation date, and audit clock (`STRUCTURES.md:31`, `STRUCTURES.md:35-39`).

**Consequence.** It is unclear whether Document Content Standards and the Propagation Loop are structures subject to every generic activation/retrofit duty, or cross-cutting rules merely indexed beside structures. This produces bounded but real differences in activation records: an operator may omit their owner/audit clock because they are not artifact classes, or create artificial standalone structure records despite the instruction that Content Standards is not an artifact.

**Correction.** Either broaden the defined term to include governed artifact-class constitutions and standing procedures, enumerate all nine sections, and state the member set/activation record for the two cross-cutting entries; or reserve “structure” for artifact classes and relabel the watch table/general duties so the standards and loop receive only their explicitly stated activation obligations.

## Counts

| Severity | Count |
|---|---:|
| Blocker | 0 |
| Major | 2 |
| Minor | 3 |
| Total actionable findings | 5 |

## Final result

**FAIL.** The candidate has two major internal contradictions, so it does not meet the stated PASS rule.
