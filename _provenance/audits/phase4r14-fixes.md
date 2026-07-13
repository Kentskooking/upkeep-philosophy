# Phase 4 R14 bounded repair and freeze record

- **Date:** 2026-07-13
- **Basis:** all accepted findings in `phase4r13-adjudication.md`, followed by read-only greenfield, legacy, and consistency pre-freeze simulations
- **Repair shape:** one bootstrap/applicability/activation cluster with bounded lifecycle and route corrections; no architecture expansion and no disposition change

## Repair ledger

| Cluster | File / section | Invariant restored | Correction |
|---|---|---|---|
| Empty-project bootstrap | `portable/START.md § Charter`, `§ What Applies To You Today`, `§ Corpus Self-Maintenance`; `portable/ADOPTION.md § Entry Point A: Greenfield` | A scope with no host owner can certify without fabricating a project entry. | Added landing → fact-free adapter → START/current-applicability/seed bootstrap; made project entry conditional; retained the bootstrap route until a verified, exact-set certified first-owner cutover. |
| Greenfield versus retrofit routing | `portable/START.md § Charter`, `§ What Applies To You Today`, `§ Corpus Self-Maintenance`; both ADOPTION paths | Greenfield public bootstrap wiring does not violate Entry Point B's assessment-before-construction order. | Entry A wires the bootstrap adapter; Entry B keeps the declared route operator-held until stage 6 binds the verified surviving public entry. |
| Applicability completeness | `portable/START.md § Charter`; `portable/STRUCTURES.md § How Structures Earn Their Existence`; both ADOPTION paths | Parent catalog status never hides an independently in-force clause. | Required a separate condition status, scope, owner/home, trigger, and effective event for every expressly earlier/narrower clause, including the scoped pre-guard verification duty. |
| Assessment-time truth | `portable/START.md § Charter`; `portable/STRUCTURES.md § How Structures Earn Their Existence`; `portable/ADOPTION.md § Entry Point B: Existing Project` | Retrofit initialization does not assert a signal or clause result before sufficient evidence exists. | Added blocking, non-status `assessment pending` row shells and `unevaluated` clause markers; each supports no dependent reliance, remains until census or deep-assessment evidence resolves it, and must be replaced before closure. |
| Pending decisions and steady-state watching | `portable/START.md § What Applies To You Today`; `portable/STRUCTURES.md § How Structures Earn Their Existence`; `portable/ADOPTION.md § Entry Point A: Greenfield` | Fired signals receive a terminating decision path and remain visible after entry. | Routed steady-state readers to the Watch-for synopsis without rerunning adoption; required evidence awaited, accountable role, bound, and guaranteed trigger for `eligible — decision pending`. |
| Bootstrap signal boundary | `portable/STRUCTURES.md § How Structures Earn Their Existence`, `§ Document Content Standards`, `§ The Propagation Loop`; `portable/ADOPTION.md § Entry Point A: Greenfield` | Corpus-control artifacts do not recursively activate host-project structures. | Defined the bounded bootstrap control set; exempted only required control content; made operational project-topic content fire normal signals. |
| Adoption versus activation | `portable/STRUCTURES.md § How Structures Earn Their Existence`, `§ Provenance And Decision Records`, `§ Mirrors And Derived Copies`, `§ The Propagation Loop`; both ADOPTION paths | `adopted — activation pending` never acquires standing duties or successor write-home authority. | Switched resume custody, foreign-namespace duties, content clauses, Propagation steps 3–6, and full Owner Documents constitution to verified activation; preserved explicit earlier transition duties. |
| Baseline timing | `portable/STRUCTURES.md § How Structures Earn Their Existence`; `portable/METABOLISM.md § Rule Audit`; both ADOPTION paths | Artifact structures start their clock at adoption, while cross-cutting contracts start at activation. | Repeated the asymmetric baseline and first-audit rule at every operator-facing path. |
| Governance authority | `portable/STRUCTURES.md § Mirrors And Derived Copies` | Host certification and external normative authority remain separate. | Split host-authored candidate certification from external authenticity/edition/applicability/scope/precedence verification; limited local-copy failure to that evidence; added the narrow transaction-bootstrap exception. |
| Living view versus certified history | `portable/START.md § Charter`, `§ Corpus Self-Maintenance`; `portable/ADOPTION.md § Entry Point A: Greenfield` | Current applicability can change without rewriting its certified ancestry. | Certified an exact view revision, required an explicitly mutable current boundary with declared authority, and linked later states to effective events. |
| Corpus amendment cutover | `portable/START.md § Corpus Self-Maintenance` | A later five-file candidate cannot silently displace the exact certified set. | Kept the old certified set authoritative/reachable; required exact successor review and atomic certification/route flip; preserved the old set on failed cutover. |
| Pointer custody | `portable/ADOPTION.md § Entry Point A: Greenfield` | A provisional discovery pointer has an accountable post-certification owner. | Transferred custody from adoption operator to steward/fallback or explicit delegate at certification; retained first verified project entry as removal trigger. |

The three read-only pre-freeze simulations found eight additional bounded issues: premature Entry A cutover (minor), premature Entry B public cutover (major), absence of a truthful assessment-time row representation (minor), premature forced resolution of that marker after the shallow census (major), incomplete temporary-marker fields (minor), a stale shallow-census synopsis (minor), and two consistency minors concerning audit-clock timing and pre-guard verification visibility. All were accepted and repaired before freeze; they are not waived final-review findings.

`_provenance/inventory/DISPOSITION.md` did not change in R14: no principle moved, changed normative strength, or received a new non-port disposition.

## Frozen R14 candidate

The combined fingerprint is SHA-256 over a UTF-8 manifest in bytewise lexicographic path order, one line per file in the exact form `<relative-path>\t<file-sha256>\n`.

| Input | SHA-256 |
|---|---|
| `portable/START.md` | `45012fceb5dc686b041f81a5ce56f778b121938c87b499a451e368a66f84b282` |
| `portable/PRINCIPLES.md` | `ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df` |
| `portable/STRUCTURES.md` | `ebd32e3e9ed2f9605c7cb0ae06fa0715f39ca9ff200ce682cd40e697e4f03734` |
| `portable/METABOLISM.md` | `0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4` |
| `portable/ADOPTION.md` | `dcc57e5a6c605c7f6bc0079a42c5a06ba1772abdf01b4d182281cee6fda79006` |
| **Combined portable manifest** | `f1e35b71dbfe6084addbebda401bafe4b1889108b0c1b82add9b839d2f00fc5c` |
| `_provenance/inventory/DISPOSITION.md` | `6abc7d13c86176c78ac8b065eb763d1383395a15c247967300f172d3c919f836` |
| `_provenance/PHASE4_APPROVAL_ADDENDUM.md` | `887ae4c4dbe1376145efb8a971e669674ebc619aae704722a677ecbf32d8d379` |

Disposition counts remain **73 carried / 32 adapted / 19 merged-into-theme / 1 not-ported / 8 excluded / 7 merge stubs**.

## Pre-review checks

- `git diff --check`: pass, no output.
- Architecture/charters: 5 files, 29 fixed H2s, 30/30 charter fields.
- Portable section references: 198 checked, 0 malformed, 0 unresolved.
- Length ceilings: START 106/140; PRINCIPLES 169/250; STRUCTURES 266/500; METABOLISM 208/300; ADOPTION 161/250.
- Banned residue/date/hash/value sweep: 0 matches.
- Required terminology complete; `scope tier`: 0.
- Exact nontrivial cross-file duplicate lines: 0.
- Disposition: 140 unique rows, 125 active, 8 exact exclusions, 7 valid stubs, 124 resolved targets, 1 reasoned not-port.
- Separate tracked-and-untracked Markdown trailing-whitespace scan: 0 matches at freeze.

All seven R14 tracks must use the fingerprints above. Any portable edit invalidates all seven; any disposition edit invalidates both trace reports.
