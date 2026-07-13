# Phase 4 R11 Blind Origin-Residue and Portability Review

Date: 2026-07-13

## Verdict

**PASS**

- Blockers: **0**
- Majors: **0**
- Minors: **5**

PASS is warranted because no origin-identifying residue, mandatory origin tool/path, hidden auto-loading dependency, unavailable agent-runtime primitive, or architecture-specific prerequisite blocks use in repositories maintained or operated by agents. The five minor findings are localized scope or empirical-overclaim defects; none prevents adoption or correct operation in the primary target.

## Blind scope and method

The review read only these five current files:

- `portable/START.md`
- `portable/PRINCIPLES.md`
- `portable/STRUCTURES.md`
- `portable/METABOLISM.md`
- `portable/ADOPTION.md`

No provenance material, repository history, or prior report was read. The review checked corpus-local and external names, locations, tools, numeric thresholds, runtime/operator assumptions, auto-loading and plan/gate assumptions, agent-repository usability, example/mechanism generality, actor/readership/rate claims, architecture leakage, and internal routing.

The primary gate was usability in repositories maintained or operated by agents. Manual, physical, external-artifact, and no-version-control compatibility was treated only as a secondary benefit.

## Manifest verification

The opening and closing checks both matched the supplied manifest exactly.

| Path | Opening SHA-256 | Closing SHA-256 |
|---|---|---|
| `portable/ADOPTION.md` | `649e64f11f20d70108f6cf0adca7fb0e8123a309000decadbab077c74e904297` | `649e64f11f20d70108f6cf0adca7fb0e8123a309000decadbab077c74e904297` |
| `portable/METABOLISM.md` | `ffa2884ab4d9cfa71ef06ebb2d5dc508101e516df2093da8dd13c35a56e2fd20` | `ffa2884ab4d9cfa71ef06ebb2d5dc508101e516df2093da8dd13c35a56e2fd20` |
| `portable/PRINCIPLES.md` | `d1382faaa21bb9737306e67d6344e7557bd35e596d568ddcd2c5854555a87fa2` | `d1382faaa21bb9737306e67d6344e7557bd35e596d568ddcd2c5854555a87fa2` |
| `portable/START.md` | `83f7ac5ee6f3708a4cf80d0510d0597afcf2f237bd7dcf96bfe274b1872c020c` | `83f7ac5ee6f3708a4cf80d0510d0597afcf2f237bd7dcf96bfe274b1872c020c` |
| `portable/STRUCTURES.md` | `894a04a373adfd42e5226a43db1027fc7710e670b7895a7eecce38078bde8618` | `894a04a373adfd42e5226a43db1027fc7710e670b7895a7eecce38078bde8618` |

Combined-manifest construction was bytewise path order with UTF-8 `<relative-path>\t<lowercase-sha256>\n`. Opening and closing combined SHA-256: `0d103b2abcd5f9587bebb4cb7662b6444ac21589d5064807fe47b14e3e3cb259`.

## Minor findings

### M1 — Formal gate ceremony is not thresholded for ordinary delegated iteration

Locations: `PRINCIPLES.md` lines 110, 115, and 117.

The delegated-work envelope applies to any delegated upkeep. It requires every rejection to become a durable record before any repair and every cross-actor handoff to carry the full certification/baseline/status contract. Unlike the delegated-output provenance rule at line 118, these duties have no materiality, reliance, dispute, or certification threshold.

In an agent-operated repository, small subagent drafts and routine corrective turns are common. Treating every rejected draft as a durable gate event can generate exactly the orchestration residue and standing reading cost that the corpus otherwise tells adopters to avoid. This is not a blocker because the durable channel may be an existing host ledger or thread and an agent harness can carry the fields, but the rule's force presently outruns the risk of many ordinary delegated turns.

Suggested correction: retain a minimal scope/write/verification handoff for every delegation, but gate durable negative-verdict records, fresh-pass choreography, and the full status schema on a declared materiality, reliance, certification, or dispute condition.

### M2 — “Prior verified artifacts” receive an unsupported freshness preference

Location: `STRUCTURES.md` line 106.

The task-routed reading rule calls prior verified artifacts “often freshest.” Verification proves a state at a particular time or revision; it does not make the artifact fresher than current primary evidence after drift. The phrase is an unmeasured frequency claim and can bias an arriving agent toward a stale prior audit or report, despite the corpus's state-fingerprint and re-verification rules.

Suggested correction: call prior verified artifacts useful first-class inputs only after their state identity and freshness still match the task, and remove “often freshest.”

### M3 — The rationale assumes every task reaches an actor-controlled close-out

Location: `PRINCIPLES.md` line 42.

“Every task closes, so honest close-out fires on every task” assumes a normal lifecycle. Agent tasks can be cancelled, killed, disconnected, or lose their execution context before the actor can perform close-out. The operative rule at line 39 is already correctly phrased “At close-out,” so the defect is localized to the universal rationale rather than the duty itself.

Suggested correction: say the duty fires whenever a task reaches a controllable close-out, while interruption recovery relies on the applicable durable-state and resume contracts.

### M4 — Clean-tree preservation is described as literally costless

Location: `PRINCIPLES.md` line 70.

The claim that the protective inventory posture “costs nothing when the tree is clean” is too absolute. Inventorying shared state consumes tool calls, time, and context, especially in large or partially observable repositories. The cost is usually small and justified, but it is not zero; the corpus elsewhere insists that reading and operating cost be counted.

Suggested correction: describe the clean-state cost as normally low or proportionate, not nonexistent.

### M5 — Propagation leakage is stated as an inevitable project-independent rate fact

Locations: `METABOLISM.md` lines 82–85 and `STRUCTURES.md` line 254.

The corpus says per-change propagation “always leaks” and “leaks even under discipline.” That universal empirical claim sits uneasily beside the instruction to measure project-specific decay and never import another project's rates. A backstop can be justified by the possibility and consequence of leakage without asserting that every project actually leaks.

This remains minor because the cadence is evidence-calibrated and mechanisms can be audited or retired under A1/A2. The overclaim is in the stated rationale, not an unavailable implementation dependency.

Suggested correction: use “can leak” or “cannot by itself prove zero leakage,” then derive the backstop and cadence from consequence, tolerated uncertainty, and observed project evidence.

## Residue and portability results

- No origin project, organization, product, service, person, URL, host-local absolute path, command, proprietary format, or origin-specific filename appears in the portable set.
- The fixed file names, five-file cardinality, section names, and numbered internal taxonomies are corpus-owned structure rather than leaked origin facts.
- Version-control terms are explicitly examples, not mandatory mechanisms. Repository-native terms such as revision, diff, tree, file, and commit are acceptable for the primary target, and certification/history are defined by host outcomes rather than Git semantics.
- “Harness” and “operator” are defined portably. A harness is optional, and the operator may be a person or authorized process. No named runtime, agent vendor, planner, plugin, connector, CI system, or shell is required.
- Automated loading is repeatedly presented as one possible discovery channel and explicitly not assumed. Cold-start reachability and an absent-capability branch prevent a hidden auto-load dependency.
- Planning artifacts are governed by retention and authority rules, but no particular plan tool or plan file is assumed.
- Software-shaped examples—modules, endpoints, schemas, structured change sets, generators, validators—are labeled examples or placed behind observable existence/adoption conditions. They do not become mandatory architecture.
- Agent-repository operation is directly supported by task-routed loading, dirty/shared-state protection, exact-state approval, delegated-report skepticism, bounded write scope, optional automation, and explicit dormant branches.
- Manual, physical, external-artifact, and no-version-control cases add breadth without weakening the primary agent-repository path; no PASS decision depends on those secondary environments.

## Final accounting

Blockers: **0**. Majors: **0**. Minors: **5** (M1–M5 above). Final verdict: **PASS**.
