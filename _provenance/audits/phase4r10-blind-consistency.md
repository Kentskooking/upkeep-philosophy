# Phase 4 R10 Blind Internal-Consistency Review

Date: 2026-07-13

## Review boundary

This was a fresh blind review of only the five files under `portable/`. No provenance material or earlier review report was read. The review examined definition and owner alignment, cross-file routing, activation and adoption semantics, descriptive-truth versus normative-authority separation, exception and hazard granularity, lifecycle ordering, affected-scope blocking, circular or impossible duties, and section-reference resolution. No portable file was edited.

## Frozen candidate

The following SHA-256 values matched before review and again after review:

| File | SHA-256 |
|---|---|
| `portable/START.md` | `3f9584055526babcff2da5ae4f3f35d62ba1cb6442e656f2ae220195cf0e2076` |
| `portable/PRINCIPLES.md` | `5923a99115810639c52234ce0730c2c2dfe659ef73c62d4618ea3677530d1081` |
| `portable/STRUCTURES.md` | `5d78ca5995b755dc8d7ce11fc93d36fd1c38bccddcb48344bab734304e4661af` |
| `portable/METABOLISM.md` | `e514cc2b00ab01ff0e2b4cab21e71bc2e70398c59677971830225cda6fc34d0d` |
| `portable/ADOPTION.md` | `42edb86ac0a15f6850cf12676cf702f36423016fedf0b2889fd22465d7b74598` |

Deterministic combined portable fingerprint: `c1453e9ae20c5aa45a2851b2713bdbe4d3a5d347ae077d2592187ae0a234edfc`.

The combined fingerprint is SHA-256 over UTF-8 rows of `<relative-path>\t<file-sha256>\n`, sorted bytewise by relative path.

## Verdict

**FAIL**

- Blockers: **0**
- Major findings: **1**
- Minor findings: **0**

## Major finding

### R10-CONS-M01 — Three signal-only routes bypass the recorded adoption gate

The corpus's controlling model says that a catalog signal establishes eligibility only and that the attached structure or cross-cutting contract activates only after either an applicable same-outcome mandate or a recorded protection/risk/full-upkeep comparison supports adoption. Three task paths instead make a fired signal operational by itself:

1. `START.md § What Applies To You Today` routes a drifted current-state document through `STRUCTURES.md § The Propagation Loop` without checking whether that cross-cutting contract was adopted, then says to use `STRUCTURES.md § Freshness Machinery` “only when its adoption signal holds.” The same table correctly distinguishes adopted versus unadopted propagation in its general close-out row, so this drift row supplies a conflicting shortcut.
2. `ADOPTION.md § Entry Point B: Existing Project`, in the dated-record assessment branch, says that if the provenance signal independently holds, retained records are incorporated under `STRUCTURES.md § Provenance And Decision Records`. Eligibility alone does not authorize that incorporation; the catalog gate may decline the standing structure and retain the seed or smallest local response.
3. `METABOLISM.md § When Not To Add Process`, in the seed-record contract, says that when the provenance signal fires, the seed channel is migrated or designated into the full record system and any parallel seed route retires. This likewise skips the required recorded adoption decision and can retire the bootstrap channel while the full structure is merely eligible.

**Why major:** These are executable, task-routed instructions, not descriptive imprecision. An operator following them can activate a standing contract, incur its upkeep, or retire the only sanctioned bootstrap record channel on eligibility alone. That contradicts the corpus-wide two-stage model at exactly the transition it is meant to govern.

**Required correction:** At each route, make the signal trigger a recorded gate decision, not activation. Apply the full structure or contract only after adoption. If eligible but not adopted, preserve the seed or smallest sufficient local response and its recorded rationale. In the START row, use the full propagation loop and freshness machinery only when each has been adopted; otherwise retain the constitutional narrow-edit/honest-close-out duties and the recorded local response.

## Other consistency results

- The descriptive-truth and normative-authority axes remain separately defined through authority resolution, legacy classification, owner designation, and certification; neither axis is used to infer the other.
- The existing-project path selects and repairs a viable false owner candidate before or atomically with designation, and retirement is limited to non-viable outcomes; the staged order does not retire the selected repairable owner.
- Hazard quarantine operates on the same atomic units produced by assessment and expands to a whole artifact only when isolation is not possible.
- Retirement preserves forward resolution and reference-absorber duties before destructive completion.
- Authority conflicts and material uncertainty block the affected mutation, reliance, or certification rather than imposing a general project freeze; adoption certification remains correctly blocked when the unresolved matter is inside its declared scope.
- Owner tie-breaking terminates with an authorized recorded choice when evidence-based criteria remain tied.
- All **185** section-reference marks use the exact `FILE.md § Section Name` form and resolve to one of **29** actual H2 headings in the five-file corpus.

Because one major finding remains, this frozen candidate does not pass the R10 internal-consistency track.
