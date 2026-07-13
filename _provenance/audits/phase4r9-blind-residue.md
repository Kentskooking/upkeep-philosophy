# Phase 4 R9 Blind Origin-Residue / Portability Audit

**Audit date:** 2026-07-13
**Primary gate:** repositories maintained or operated by agents
**Verdict:** **FAIL** — one major finding remains; this gate requires zero blockers and zero majors.
**Counts:** **0 blockers, 1 major, 2 minors**

## Blind boundary

This was a fresh blind review of only these source artifacts:

- `portable/START.md`
- `portable/PRINCIPLES.md`
- `portable/STRUCTURES.md`
- `portable/METABOLISM.md`
- `portable/ADOPTION.md`

I did not inspect `_provenance`, prior audit reports, or other repository content. The only context outside the five portable files was the supplied audit contract and expected hash values. Manual, physical, external-artifact, and no-version-control compatibility was treated as an optional benefit, not a pass condition.

## Method

1. Verified each source hash and the specified combined serialization before substantive reading.
2. Read the complete five-file corpus in dependency order: START, PRINCIPLES, STRUCTURES, METABOLISM, ADOPTION.
3. Searched the source set for project or vendor identities, personal names, branded tools, concrete locators, URLs, commands, runtime and loading vocabulary, actor-role assumptions, version-control vocabulary, numeric values, and comparative decay claims.
4. Traced every candidate in context to distinguish an intentional corpus identity or explicitly illustrative mechanism from an unqualified host assumption.
5. Performed transplant tests against the required target, including an agent-maintained repository with automated instruction discovery, an agent-operated repository whose charter delegates governance to an authorized process, a minimal greenfield repository, and an inherited repository with bounded agent permissions.
6. Re-verified every source hash and the combined serialization after writing this audit record.

## Findings

### R9-OR-01 — Major — Kernel amendment is reserved to a human rather than the host's constitutional authority

**Evidence:**

- `portable/PRINCIPLES.md:9` says kernel principles are amendable by “deliberate human decision.”
- `portable/METABOLISM.md:10` repeats that human-only requirement.
- `portable/METABOLISM.md:201` repeats it again in the self-application contract.
- In contrast, `portable/START.md:15` defines the operator as a person **or authorized process**, `portable/START.md:23` derives normative authority from host governance and valid delegation, and `portable/METABOLISM.md:138` already gives the portable formulation: “the host's deliberate constitutional authority.”

**Why this is residue:** The three human-only clauses introduce an actor identity that the surrounding authority model deliberately avoids. In an agent-operated repository whose governing charter validly assigns constitutional decisions to an agent council, policy process, or other authorized non-human role, the host's legitimate authority cannot use the corpus's stated amendment path.

**Impact in the required target:** Kernel friction can be identified but has no compliant terminating path unless a human is introduced outside the host's declared authority topology. That makes self-application and constitutional maintenance non-actionable for a real class of agent-operated repositories, and it lets the portable corpus override host delegation on precisely the axis it says the host governs.

**Required correction:** Replace all three instances of “deliberate human decision” with one actor-neutral formulation such as “deliberate decision by the host's constitutional authority,” while preserving the prohibition on ordinary audit-ledger retirement. A host may still require a human; the portable baseline must not require one universally.

### R9-OR-02 — Minor — A structured artifact's definition is hard-coded to human readers

**Evidence:** `portable/STRUCTURES.md:125` requires every maintained structured artifact to have a named, maintained definition “for human readers.”

**Why this is residue:** The corpus's primary audience includes agents, and nearby procedure language correctly derives executability from the intended actor. A structured registry consumed only by agents or machines may have a complete schema or contract but no human-reader surface in its declared topology.

**Impact in the required target:** The clause is still implementable, but it imposes an unnecessary readership and maintenance obligation on agent-only artifacts and makes compliance depend on a consumer that may not exist.

**Required correction:** Require a definition usable by the declared consumers or intended readers; require a human-readable view only when humans are in that consumption topology or governing accessibility rules demand one.

### R9-OR-03 — Minor — One project-specific decay comparison is stated as a universal rate ordering

**Evidence:** `portable/STRUCTURES.md:167` says hand-maintained copies of enumerable sets “rot faster than any other content class,” while `portable/STRUCTURES.md:39` correctly says decay rates are project-specific and must not be imported from another project.

**Why this is residue:** “Faster than any other content class” is an unbounded comparative decay claim with no host observation, scope, or measurement. Its useful mechanism-level point—that a copied enumeration creates an independent synchronization obligation—does not require a universal ranking.

**Impact in the required target:** The operational direction remains understandable, but the rationale claims cross-host evidence the portable source does not possess. In a repository with a stable enumerated set and rapidly changing external facts, the comparison can simply be false.

**Required correction:** State the qualitative failure directly: hand-maintained enumerations create an independent refresh obligation and can drift from the enumerator. Leave relative rates to the host's bounded decay evidence.

## Areas tested with no finding

- **Origin identities:** No source-project, organization, person, model, service, vendor, or branded-tool identity appears. The five filenames and corpus vocabulary are intentional identities of the portable artifact itself.
- **Tool and integration assumptions:** Version-control terms are explicitly examples; automated controls and external capabilities are availability-gated; absent-capability behavior and disclosed degradation are defined.
- **Paths and locations:** No origin absolute path, URL, command, branch name, repository layout, or host-specific locator is prescribed. Stable sibling filenames and section routes are the corpus's own interface, not leaked host state.
- **Specimen values:** No imported dates, ports, timeouts, audit intervals, model settings, environment values, or origin measurements appear. Internal file counts, principle numbering, procedure ordering, and recurrence predicates are doctrinal structure rather than specimen data. R9-OR-03 is the sole unsupported decay-rate comparison.
- **Runtime and loading:** The corpus does not assume one agent harness or automatic loader. It requires the host to identify and cold-test its actual discovery channel, and it provides explicit blocking behavior when required evidence, authority, or capability is absent.
- **Host-neutral actionability:** Apart from R9-OR-01, actor roles bind to host roles, thresholds bind to observable host criteria, mechanisms are generally labeled illustrative, and adoption supplies a concrete route from scope declaration through discovery, certification, audit, and retirement.

## Hash gate

Serialization rule: UTF-8 `<relative-path>\t<file-sha256>\n`, bytewise path order `ADOPTION`, `METABOLISM`, `PRINCIPLES`, `START`, `STRUCTURES`.

| Source | Expected | Before | After | Match |
|---|---|---|---|---|
| `portable/START.md` | `3f9584055526babcff2da5ae4f3f35d62ba1cb6442e656f2ae220195cf0e2076` | `3f9584055526babcff2da5ae4f3f35d62ba1cb6442e656f2ae220195cf0e2076` | `3f9584055526babcff2da5ae4f3f35d62ba1cb6442e656f2ae220195cf0e2076` | yes |
| `portable/PRINCIPLES.md` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` | `e545fcb95fef4a7dda79df7bd66b0b91253937ecc437f83223e7634c15b505b4` | yes |
| `portable/STRUCTURES.md` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | `1ebe477d4b5e4bbfd92b990acf3713aea29af354f21ca3ae671ed7d2beb0cb5b` | yes |
| `portable/METABOLISM.md` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` | `1a3f67a644151756e8a364e14c456ae326d897b4a0de425a69276de560d4069f` | yes |
| `portable/ADOPTION.md` | `42edb86ac0a15f6850cf12676cf702f36423016fedf0b2889fd22465d7b74598` | `42edb86ac0a15f6850cf12676cf702f36423016fedf0b2889fd22465d7b74598` | `42edb86ac0a15f6850cf12676cf702f36423016fedf0b2889fd22465d7b74598` | yes |
| **Combined serialization** | `02500ce9b4cf3dd47c6dc93affb8f7cde4883c8982fb7396e538fb2a0375c2d8` | `02500ce9b4cf3dd47c6dc93affb8f7cde4883c8982fb7396e538fb2a0375c2d8` | `02500ce9b4cf3dd47c6dc93affb8f7cde4883c8982fb7396e538fb2a0375c2d8` | yes |

## Mutation and repository actions

- `portable/*.md` mutation: **none**.
- Other repository mutation by this review: **only this required audit record**.
- Staging: **none performed**.
- Commit: **none performed**.
- Unrelated repository content: **not inspected or altered**.

## Final gate decision

**FAIL.** The R9 portability gate requires zero blockers and zero majors. R9-OR-01 is a major defect in the constitutional authority path for the required agent-operated-repository target. The two minor findings do not independently fail the gate, but all three remain findings until corrected and re-audited.
