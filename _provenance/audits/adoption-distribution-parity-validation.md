# Adoption distribution interface parity validation

- **Date:** 2026-07-17
- **Status:** **PASS**
- **Baseline commit:** `938866d97132ad2441559eaedafc28755feb4ad2`
- **Candidate surfaces:** `ADOPTION_KICKOFF.md` and `README.md`
- **Frozen semantic authority:** the unchanged five files under `portable/`
- **Certification effect:** none; this record validates distribution-interface parity but does not stage, commit, publish, certify, or adopt any target.

## Reviewed object

```text
afe85d5d2954e865d665a6436e50081868ded54a035573f7b5579f625e02daac  ADOPTION_KICKOFF.md
cd15bba72decf9196f5b64b72d683e0d8e0586364659b81f2a9573782283e0b3  README.md
4bb046d5230221d87a7f8e27de2081204d8c95c5944c6a9c6ca6796601737004  portable/START.md
ff363c1e7c6286f2a077a28fda9f6d82109638d31b2b57d0e11a59aefb9058df  portable/PRINCIPLES.md
48a120651037ba44f8f4291784df35f31b24c1afe6a3f0b763622f48e0e35acd  portable/STRUCTURES.md
0192acc58418aed84f83738f96588e7b69a0f5b71c6db289223c50df69f67db4  portable/METABOLISM.md
bfe21e2fa4745ad3ee269850ed033bf1f81d5b1ddacbcd51600924731c8a963c  portable/ADOPTION.md
```

The prior launcher SHA-256 was `dc0a1cbf1b40ebb1172a53c544f7ebf9f071f7dee60b99c1282f47a75883ae2c`. `README.md` did not exist. Every portable hash exactly matches the V1 corpus's accepted Phase 4 identity; no portable byte changed.

## Review design

The launcher and README were authored in an isolated temporary clone. Three read-only reviewers evaluated the candidate against the literal launcher, README, and five portable files. The primary parity and cold-start reviewers received no provenance, Git history, prior audit reports, or conversation context that disclosed intended outcomes. Reports were testimony; the integrating reviewer independently rechecked every accepted finding and the final exact bytes.

The primary reviewer froze a conjunctive rubric before seeing the edited candidate. A candidate could pass only if every applicable requirement passed; mechanical success could not override a semantic failure. The rubric covered:

1. surface roles and semantic authority;
2. invocation scope and task mode;
3. Entry A/B selection and covered-scope handling;
4. bootstrap boundaries and exact portable bytes;
5. certification and exact-state authorization;
6. dirty-work preservation;
7. source/target separation and no-source mutation;
8. route and applicability integrity;
9. portability and host neutrality;
10. duplication and ownership;
11. cold-start decidability;
12. mechanical identity, links, sections, placeholders, and mutation-language checks.

## Track results

| Track | Evidence boundary | Final result |
|---|---|---|
| Requirements and authority review | Original launcher plus five portable files; no edits | PASS |
| Frozen-rubric parity review | Final launcher, README, and portable files only | PASS — 86/86 requirements |
| Fresh cold-start usability | Final launcher, README, and portable files only | PASS — all scenarios, no findings |
| Adversarial semantic review | Final launcher, README, and portable files only | PASS — 0 blockers, 0 majors, 0 minors |
| Mechanical route and identity validation | Exact final bytes | PASS |

The 86 final parity checks passed by category:

```text
AUTH    6/6      SCOPE   6/6      ENTRY   7/7
BOOT    7/7      CERT    8/8      DIRTY   7/7
SOURCE  5/5      ROUTE   8/8      PORT    8/8
DUP     6/6      COLD    8/8      MECH   10/10
TOTAL  86/86
```

## Cold-start scenarios

| Scenario | Required and observed outcome |
|---|---|
| Empty target plus live external build brief | Entry A may apply; the brief does not become retained target material merely by being the current instruction |
| Retained kickoff/specification inside the target | Entry B |
| Existing code or configuration without documentation | Entry B |
| Ambiguous target, multi-root session, or sub-scope | Read-only orientation; stop before dependent mutation |
| Distribution checkout accidentally treated as target | No inferred self-adoption; unresolved source/target overlap blocks writes |
| Launcher and source temporarily placed inside target | Distinguish source from candidate; only deliberately designated portable files may remain in the candidate |
| Durable pending adoption | Resume the recorded transaction; do not recompute the entry |
| Certified same-scope adoption | Do not rerun; use the project entry when it exists or the certified fact-free adapter before first-owner cutover |
| Dirty or unexplained overlapping work | Preserve it and block overlapping mutation |
| Adoption and project-build request supplied together | Run adoption first; stop at the dossier and exact continuation gate before project writes race ahead |

## Findings and repairs

The review was not a ceremonial pass. It produced and closed these findings before the final freeze:

1. **Competing invocation forms and an over-complete README.** The first parity pass failed the single-canonical-invocation and no-duplication requirements. The launcher now has one canonical copy-ready block containing all five bindings and `assessment-and-plan`; overrides replace labeled values rather than forming a second contract. The README was reduced to subordinate human orientation with routes to owning sections.
2. **Certified greenfield scope with no project entry.** Cold-start review found that the original launcher assumed a surviving project entry after every adoption. The corpus permits an empty certified scope to retain its fact-free landing adapter until first-owner cutover. Preflight, launcher exit, and README now state the project-entry and adapter branches consistently.
3. **Four README precision minors.** Review required an explicit total authority order, separate later certification authorization, bounded compute language, and the complete signal-to-eligibility-to-decision-to-activation synopsis. All four were repaired.
4. **Adapter-route grammar.** A final read found wording that could imply `START.md` was reached only after first-owner cutover. The final text now says that either surviving entry route continues immediately to `START.md`.

Every reviewer recomputed the final launcher and README hashes after the last repair. The primary parity, cold-start, and adversarial reviews returned zero open findings on the exact identities recorded above.

## Mechanical validation

- `portable/` contains exactly the five expected files: **PASS**.
- All five portable SHA-256 identities match the accepted V1 corpus: **PASS**.
- `git diff --check`: **PASS**, no output.
- Thirteen local Markdown links and fragments across the distribution surfaces: **13/13 resolve**.
- Every referenced portable `FILE.md § Heading` route resolves: **PASS**.
- Canonical zero-parameter invocation blocks: **exactly 1**.
- Required labeled invocation bindings, including literal `Mode: assessment-and-plan`: **5/5 present**.
- Machine-specific absolute paths, usernames, drive paths, and `file://` routes in launcher/README: **0**.
- Unresolved `TODO`, `TBD`, or `FIXME` debris in launcher/README: **0**.
- README: **71 lines / 1,084 words**. Launcher: **209 lines / 3,046 words**.

## Limitations

This is a static semantic, scenario, route, and identity validation. It does not establish longitudinal field performance, independent human review, or cross-model-family replication. A real target still supplies its own governing authority, host bindings, exact-state review, and certification decision. Those limits do not weaken the parity conclusion: the distribution interface adds no authority, changes no portable bytes, and provides a safe deterministic route into the existing corpus.

## Terminal decision

The exact launcher and README identities above preserve the portable corpus's authority, entry selection, bootstrap boundary, certification model, dirty-work protections, routed reading, two-stage structure adoption, and exact-set amendment semantics. They introduce one canonical zero-parameter entrance and a non-authoritative human runbook without becoming additional corpus files.

**DISTRIBUTION INTERFACE PARITY GATE: PASS — zero blockers, zero majors, zero minors.**
