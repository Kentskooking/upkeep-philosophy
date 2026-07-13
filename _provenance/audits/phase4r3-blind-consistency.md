# Phase 4 R3 Blind Internal-Consistency Audit

## Scope and integrity

Blind, read-only review of exactly these five portable files. No audits, provenance material, Git data, or other project paths were read. The only write made by this review is this report.

Hashes were checked before review and again immediately before writing; both checks matched the frozen values:

| File | SHA-256 |
|---|---|
| `portable/START.md` | `bdd7822c6733f0c8d3d12367fb215ee4eff92f9521a283cb04239eddd81f864c` |
| `portable/PRINCIPLES.md` | `04cd7339579919b3e78cc6273c75a903e86490910374849c4fb09bb41e3cea99` |
| `portable/STRUCTURES.md` | `c17b6a5a7e2221ee83c6e5753769cb8bbb885e096da6791644c7cd809a9b7896` |
| `portable/METABOLISM.md` | `3c894b3d553b567e85fabad03bf401920828cb824479b3215ec8f554ca82d6fc` |
| `portable/ADOPTION.md` | `712de90a4e8a7ee9be5f1686004ce0c8c485ac5ccd4788f3019aaa592745495e` |

Method: compared authority, activation/existence/duty boundaries, adoption and installation, classification/disposition, retirement order, entry surfaces, rule birth/audit/death, completion gates, terminology, and every named section route. I then executed the interacting rules on edge cases described below.

Severity meanings:

- **BLOCKER** — the stated transaction cannot be executed on its named object without violating or inventing a contract.
- **MAJOR** — compliant readers can reach materially different authority, activation, disposition, or completion outcomes.
- **MINOR** — the likely outcome is inferable, but the literal contract or schema is inconsistent.

## Findings

### BLOCKER-1 — The only prescribed kernel-amendment transaction has no rule-level execution contract

**Locations:** `PRINCIPLES.md:9`; `START.md:75`; `METABOLISM.md:10,124-138,200`.

**Conflicting clauses:** Three clauses require an individual kernel principle to be amended by the Rule Death transaction, specifically D2. D2's existence condition is instead “a superseded document”; its trigger, forwarding rule, redirect stub, and verbatim archive mechanics all operate on a document whose instructions no longer represent authority. D1 recognizes partial supersession, but supplies only demotion and does not turn an individual rule into a D2-eligible document.

**Executed scenario:** Observed practice falsifies kernel principle 5 while the other eleven principles and `PRINCIPLES.md` remain live. Following the named route, D2 is dormant because there is no superseded document. Treating the whole file as superseded would falsely demote or retire eleven still-current principles. Removing just principle 5 requires an unprovided rule-level preservation, reference-forwarding, and amendment transaction.

**Correction:** Generalize D2's transaction unit to “rule, mechanism, section, document, or structure,” and define forwarding, dating, explanation, and preservation for a partial unit. State explicitly how a kernel amendment preserves the old text and updates inbound references without retiring `PRINCIPLES.md`.

### MAJOR-1 — START denies the authority of the maintenance contract it exclusively owns

**Locations:** `START.md:5,9,27,69-87`; `ADOPTION.md:26-27`; `METABOLISM.md:205`.

**Conflicting clauses:** The charter says START owns the corpus maintenance contract, and § Corpus Self-Maintenance states independent invariants and duties. The authority section then says START “carries no independent authority,” “routes,” and must never be cited. Siblings nevertheless cite START for freshness anchoring, discoverability, and charter-level triggers.

**Executed scenario:** A sibling section is renamed. `START.md:83` independently requires the map update, but `START.md:27` says the map has no authority and must not be cited. No sibling owns that exact corpus-route duty, so obeying line 27 leaves line 83 advisory; obeying line 83 gives START the authority line 27 denies.

**Correction:** Limit the no-authority statement to sibling-owned conduct, structure, and lifecycle law, and expressly preserve START's authority over its own routing and corpus-maintenance contract. Permit citations to § Corpus Self-Maintenance for those owned duties.

### MAJOR-2 — Greenfield installation itself fires structures that ADOPTION says remain dormant

**Locations:** `ADOPTION.md:25-28,32-38`; `STRUCTURES.md:19,42,71,236`; `START.md:71-73`; `METABOLISM.md:174-178`.

**Conflicting clauses:** Greenfield installation creates five living corpus documents and a versioned seed record. STRUCTURES defines maintained project-authored documents broadly, activates Owner Documents at a second document, Document Content Standards at the first maintained document, and the Propagation Loop at the first maintained artifact. Only Entry Point selection excludes the five corpus files; no activation clause excludes them, and the seed record is not ephemeral. ADOPTION nevertheless says that after kernel and envelope “nothing else binds yet” and every structure remains dormant.

**Executed scenario:** A truly empty project copies the five living files and creates the seed record exactly as instructed. Literal catalog signals activate at least Owner Documents, Document Content Standards, and the Propagation Loop before any ordinary project document exists. Literal ADOPTION keeps all three dormant. Creation-date, charter, trigger, and completion obligations now have opposite answers.

**Correction:** Define whether “project-authored/maintained artifact” in catalog signals excludes the portable corpus and sanctioned seed record. If excluded, say so in STRUCTURES. If not, replace ADOPTION's “nothing else” claim with the exact corpus-only instances that activate and distinguish them from host-document structures.

### MAJOR-3 — One observed incident is simultaneously “watch” and “adopt promptly”

**Locations:** `ADOPTION.md:53,57-71`; `STRUCTURES.md:112,174,216,236`.

**Conflicting clauses:** ADOPTION says that when a signal “has fired only once,” record the drift and watch for recurrence instead of building. Four lines later it says to adopt promptly when a signal fires. Several owning signals deliberately fire on one event: one preventable wrong turn, the first rationale-loss pain, the existence of a machine-checkable claim, and the first maintained artifact.

**Executed scenario:** The first settled decision is relitigated. Provenance's owning signal has fired exactly once. Line 53 says keep only a seed entry and wait; lines 57 and 68 require immediate adoption of the full attached provenance constitution.

**Correction:** Replace line 53 with a rule limited to precursor incidents for signals that explicitly require recurrence: if the owning signal has **not** fired, record and watch; once it has fired, adopt. Do not use “fired once” as a generic near-signal state.

### MAJOR-4 — Existing-project triage activates Owner Documents even when its signal is false

**Locations:** `STRUCTURES.md:24,28,42`; `ADOPTION.md:107-110,128-130`.

**Conflicting clauses:** Owner Documents is dormant while a project has one document; that document owns by default. Entry B gives every current-state document an “Adopt as owner” or “Repair and adopt” disposition, then requires owner designation and a strongest verified owner even without a second document or second topic home. ADOPTION declares no explicit override to the owning signal.

**Executed scenario:** An existing project has exactly one current README, no other documentation, no duplicate topic, and no proposed second home. STRUCTURES keeps Owner Documents dormant. Triage has no terminating current-document disposition other than owner adoption and stage 4 designates it, activating the dormant constitution.

**Correction:** Add a single-document disposition that retains the document as the default home without activating Owner Documents, or declare and justify an explicit Entry B override in both the activation model and Owner Documents section.

### MAJOR-5 — Rule Birth's project-local evidence invariant excludes the imported corpus and unconditional kernel

**Locations:** `METABOLISM.md:16-28,41-45`; `PRINCIPLES.md:12-14`; `STRUCTURES.md:21-32`; `ADOPTION.md:34-38,143-144`.

**Conflicting clauses:** B1's invariant says every standing rule traces to a drift class actually observed “in this project,” and B2 says one incident does not justify a mandate. Adoption installs an imported corpus containing unconditional kernel mandates and conditional attached constitutions before this project has observed the failures behind them. Wholesale mechanism import is also forbidden. The separate structure-signal gate does not cure B1 for individual attached rules whose local drift has never occurred.

**Executed scenario:** A new project with no prior documentation or incidents adopts the corpus. Kernel principle 10 and many future attached rules are standing rules with no project-local incident ledger. Treating B1 literally rejects their birth; treating adoption literally installs them.

**Correction:** Scope B1/B2 to new non-constitutional project-local rules proposed after adoption, or state the separate evidence basis that licenses portable constitutional rules and attached constitutions. Clarify that importing the corpus is not the “wholesale mechanism import” forbidden by ADOPTION, while importing its illustrative mechanisms still is.

### MAJOR-6 — The primary triage route sends kernel friction into the audit path forbidden for kernel rules

**Locations:** `START.md:57,75`; `PRINCIPLES.md:9`; `METABOLISM.md:10,67-73,198-200`.

**Conflicting clauses:** START's task row routes “a rule here” that costs more than its benefit to Rule Audit and then Rule Death if the audit confirms. A1 also says every rule and mechanism sits on the same ledger. The kernel exception says kernel friction never enters the ordinary audit ledger and instead requires a deliberate human amendment decision.

**Executed scenario:** A maintainer believes kernel principle 4 costs more than it prevents and follows the only matching START row. The row and A1 require an ordinary ledger audit; the kernel contract forbids that exact path.

**Correction:** Split the START row into kernel and non-kernel routes, and qualify A1's “every rule” with the kernel exemption at the point of use, not only in charter and self-application text.

### MAJOR-7 — Legitimate dormancy is treated as a retirement signal

**Locations:** `START.md:24,75`; `METABOLISM.md:87-99,200-205`; `STRUCTURES.md:24,28`.

**Conflicting clauses:** The activation model says a conditional rule is correctly dormant when its existence condition is absent. START audits dormancy only when there is “no prospect of activation.” METABOLISM A4 and Self-Application instead say a duty trigger that “never fires” means the trigger is wrong/no object and requires rescope or retirement, without testing the existence condition or future prospect.

**Executed scenario:** A project has no mirrors and no external round-trips for two years. Mirror duties never fire because their artifact class does not exist. START/STRUCTURES call that valid dormancy; `METABOLISM.md:204` orders the portable rules rescoped or retired.

**Correction:** Define the warning as “the existence condition holds, relevant trigger opportunities occurred, and the duty trigger still never fires,” or retain START's measured “no prospect of activation” test. Explicitly exclude correctly dormant conditional rules.

### MAJOR-8 — Several catalog rules cannot satisfy the promised existence-condition/duty-trigger form

**Locations:** `START.md:24`; `STRUCTURES.md:21-30,53-54,123,132,141-142,163`.

**Conflicting clauses:** START says every STRUCTURES rule states an existence condition and duty trigger; the activation model repeats that every non-constitutional rule separates them and that triggers are stated per rule. Several rules give only a narrower risk/scale existence condition or a standing desired state: Volatility partitioning, Maintained default, Portable locations, Hotspot lists, Risk topology, Freeze lists, and high-volatility reproducible machinery. None says whether the duty fires on activation, next touch, creation, edit, use, or audit.

**Executed scenario:** Parallel surfaces become unequally maintained without either surface being edited. “Maintained default” is in force, but no event is identified that requires a declaration. One reader retrofits immediately on activation; another waits for the next edit; both can claim literal compliance.

**Correction:** Add a corpus-wide default duty trigger for standing-state attached rules (“on activation, retrofit under line 30; thereafter on creation and next relevant touch”), then override it where needed, or add explicit triggers to every listed rule. Until then, remove the categorical claims in START and the activation model.

### MAJOR-9 — Truth classes declared mutually exclusive overlap on ordinary artifacts

**Locations:** `ADOPTION.md:92-102,107,114-115`.

**Conflicting clauses:** Every current/functional claim-set must receive exactly one of current, stale, falsified, or vestigial. “Stale” is accurate about a named earlier era; “vestigial” describes artifacts or processes that no longer exist; “falsified” is wrong about the era it claims. A document about a removed process is commonly both accurate about its old era and vestigial now; a present-tense claim that the removed process exists is both falsified and vestigial. The downstream dispositions differ: stale-and-referenced demotes, while vestigial retires.

**Executed scenario:** A referenced guide accurately documents service V1, which was removed when V2 launched, but still claims in present tense that V1 exists. Depending on whether era evidence or referent existence is tested first, it becomes stale, falsified, or vestigial and receives a different terminating action.

**Correction:** Make referent-existence and historical-truth orthogonal axes, as hazard already is, or state a strict precedence and redefine each class so the sets do not overlap. Map every resulting tuple to one disposition.

### MAJOR-10 — A spot check can confer “current” owner authority on unverified claims

**Locations:** `PRINCIPLES.md:18-21,30-35`; `ADOPTION.md:85,97-102,109-110,128`.

**Conflicting clauses:** Kernel principle 3 requires verification before writing, asserting, or acting on a present-tense claim. Authority derives from designation plus freshness. Entry B defines “current” when spot-checked claims match reality and permits that document to become the authoritative owner; no clause prevents unsampled claims in the same topic-claim-set from borrowing the sampled claims' current status.

**Executed scenario:** A 100-claim operations guide has ten sampled claims verified and ninety untested. It is classified current and adopted as owner. A later agent acts on an untested false claim as owner truth, even though the classification that conferred authority never verified it.

**Correction:** Either require material-claim coverage before a `current` authoritative disposition, split claim-sets until each classified unit is actually verified, or create a non-authoritative `sampled-current/unverified remainder` state whose residual claims cannot gain owner authority.

### MAJOR-11 — Retirement has incompatible mandatory ordering for unreferenced artifacts

**Locations:** `STRUCTURES.md:36,65`; `METABOLISM.md:128-138`; `ADOPTION.md:114-115,127-129`; `START.md:77`.

**Conflicting clauses:** STRUCTURES says structures die by “demotion in place first” and repeats that owners must demote before retirement. D1 applies demotion to still-in-use or partially superseded artifacts, while D2 explicitly lets a superseded document with no inbound references proceed directly to dated/explained/preserved retirement. ADOPTION requires early full retirement of unreferenced falsified, vestigial, and hazardous artifacts; START presents demotion or retirement as alternatives on supersession.

**Executed scenario:** An unreferenced, falsified map has no successor and no inbound links. ADOPTION and D2 retire it directly. STRUCTURES requires an in-place demotion phase whose only purpose—steering current readers—has no reader or target.

**Correction:** State one order everywhere: demote/neutralize first only while an artifact remains in use or must absorb inbound references; otherwise execute D2 directly. Reserve “demotion precedes retirement” for that qualified case.

### MAJOR-12 — START sends already-adopted inherited projects back through the one-time adoption ritual

**Locations:** `START.md:49-67` (especially line 54); `ADOPTION.md:9,15,73-75,133`.

**Conflicting clauses:** ADOPTION runs once per project; after it closes, later agents must use START and “never” re-enter ADOPTION. START's inherited-project row is keyed only to the enduring fact that pre-existing documentation exists, so it remains true forever and routes every later inheriting agent to Entry Point B again.

**Executed scenario:** Entry B completed last month. A new agent inherits the same repository today. The project still has documentation predating corpus adoption, so START line 54 routes to Entry B, whose charter says this must never happen after adoption.

**Correction:** Add adoption state to the row: “project has pre-existing documentation **and has not completed corpus adoption**.” Add a steady-state row for an already-adopted inherited project, routed by the current task rather than by historical origin.

### MAJOR-13 — Stage 6 creates or retains the routing layer that stage 7 conditionally forbids

**Locations:** `STRUCTURES.md:88-100`; `ADOPTION.md:117,123-131`; `START.md:81,85`.

**Conflicting clauses:** An inherited entry/routing artifact must pass its present adoption signal: owners plus demonstrated wrong turns, or a second entry proposal. Stage 6 says the automatically surfaced inherited file normally survives and is reduced to routes to START and owner documents—the definition of an entry/routing layer. Stage 7 then says the routing layer exists only if its signal fired. START's discoverability duty may require a wrapper, but it is not declared as an override to the catalog signal.

**Executed scenario:** An existing project has one accurate automatically surfaced instruction file, no wrong turns, and no competing project entry. Stage 6 retains it as a route wrapper so START is discoverable. Stage 7 and the structure-shaped-artifact test require no routing layer because the signal is false.

**Correction:** Merge stages 6 and 7. If discoverability is an explicit earlier override, state that override in STRUCTURES and constrain the wrapper to a redirect-only shim. Otherwise surface START/one owner directly and retire the inherited wrapper when the routing signal is false.

### MAJOR-14 — Frozen provenance records are told to assert current guidance and can outrank owners by date

**Locations:** `PRINCIPLES.md:18-21`; `STRUCTURES.md:172-187` (especially 178, 180, 184, 187); `METABOLISM.md:106-110`; `ADOPTION.md:94,113`.

**Conflicting clauses:** Temporal segregation says current-state documents alone assert what is true now; dated records explain history, may never define current truth, and every history read must terminate at the owner. ADOPTION retains healthy records frozen. Yet every record entry must close with “present-tense guidance” about what to do now, and the newest dated statement “wins on status questions.” Those clauses give a frozen historical layer current operational content and a date-based authority rule inconsistent with observed reality and owner documents.

**Executed scenario:** A 2025 record closes with “use endpoint V2 now.” The owner moves to V3 in 2026 and the record stays correctly frozen. A skimming reader sees mandated present-tense guidance; the “newest dated statement wins” wording can also beat an undated but verified owner. The record becomes the shadow current-state document line 180 forbids.

**Correction:** Require record takeaways to be historical or route-only (“as of date X; verify current action at owner Y”). Qualify newest-date precedence to competing corrections within the same record series and only for reconstructing what that series said; current status always resolves through observed reality and the current owner.

### MAJOR-15 — The completion gate both forbids and permits an affected deferred artifact

**Locations:** `PRINCIPLES.md:37-49`; `STRUCTURES.md:238,240-247`; `ADOPTION.md:147`.

**Conflicting clauses:** Propagation's invariant says a change is complete only when owning documentation reflects it. Gate step 5 allows only two positive states for every maintained artifact in scope: updated, or unaffected with a reason. Step 6 nevertheless permits bounded-lag reconciliation where atomicity is not cheap and says the gate names the lag as residual drift. An affected deferred artifact fits neither step-5 state; if it is an owner, closing with lag also violates the invariant.

**Executed scenario:** A behavior change lands, its owner document is affected, and updating it atomically is deemed expensive. Step 6 allows disclosed lag; step 5 cannot truthfully mark it updated or unaffected; line 238 says the change is incomplete. There is no deterministic pass/fail result.

**Correction:** State that owner-document lag is always blocking. For lower-authority artifacts, either add an explicit `affected/deferred` gate state with owner, bound, and blocking status, or say residual drift is reportable but the gate does not pass until every affected in-scope artifact is updated.

### MINOR-1 — “Split” is listed as a terminating disposition but does not terminate

**Locations:** `ADOPTION.md:92,107-115,135-137`.

**Conflicting clauses:** Every document or classified part must have exactly one terminating disposition, but Split recursively creates parts that each need another disposition. The container therefore has Split while its parts have additional terminal outcomes, and Split alone cannot satisfy the close gate.

**Executed scenario:** A hybrid document is marked Split, but one child part remains undecided. Counting the parent says the inventory is dispositioned; counting terminal child outcomes says it is not.

**Correction:** Define Split as a normalization step before terminal disposition, and close the parent only when every resulting part has exactly one terminal disposition; or explicitly define the parent's terminal semantics and child accounting.

### MINOR-2 — The constitutional activation boundary alternates between first task and first commit

**Locations:** `PRINCIPLES.md:5,14`; `START.md:23`; `ADOPTION.md:19,32-36`.

**Conflicting clauses:** PRINCIPLES binds from the first task and before documentation exists. START says the kernel binds every task “from the first commit”; Entry A's duty trigger is also the first commit, although installation and authoring necessarily occur before it. ADOPTION line 34 partly repairs this by saying to read the kernel before the first document.

**Executed scenario:** An agent performs pre-commit installation and authors the first document. Under PRINCIPLES the kernel already binds; literal “from the first commit” wording permits treating that work as pre-constitutional.

**Correction:** Use one boundary everywhere: “from the first task, including all work leading to the first commit.” Make first commit the Greenfield installation milestone, not the kernel's activation point.

### MINOR-3 — Greenfield installation's repository wording contradicts the declared equivalent-history portability

**Locations:** `START.md:13,87`; `ADOPTION.md:23-30`.

**Conflicting clauses:** START explicitly supports documentation outside version control when an equivalent history mechanism is named and says version-control vocabulary translates. Greenfield installation categorically requires copying into “the repository,” says a corpus outside it has no freshness anchor, and requires version control. Entry B correctly says “history mechanism.”

**Executed scenario:** A supported host keeps project artifacts in a governed document store with complete revision history. START accepts it; Greenfield action 1 says the corpus outside a repository has no anchor and cannot complete installation.

**Correction:** Phrase Greenfield actions as “the repository or named equivalent project store” and “version control or the named equivalent history mechanism,” matching START and Entry B.

## Contract checks with no finding

- All named top-level section routes resolve to an existing heading in the target portable file.
- The ADOPTION watch-for table has a one-for-one row for all nine catalog structure sections and preserves their owning adoption signals materially.
- The core authority apex—observed, verifiable reality—and the subordination of project-external generic guidance are consistent outside the exceptions reported above.
- Mirror direction, default derived-copy non-authority, and lower-trust round-trip conduct compose without a contradictory write direction.
- Hazard is correctly modeled as orthogonal to truth class; the defect is limited to overlap among the four purportedly exclusive truth classes.

## Counts and verdict

| Severity | Count |
|---|---:|
| BLOCKER | 1 |
| MAJOR | 15 |
| MINOR | 3 |
| **Total** | **19** |

**Verdict: FAIL / NOT INTERNALLY EXECUTABLE AS FROZEN.** The blocker leaves kernel amendment without a transaction applicable to its object. The major findings additionally allow divergent activation, authority, classification, retirement, entry, provenance, and completion outcomes. Resolve the blocker and majors, then repeat the cross-file edge-case execution before certification.
