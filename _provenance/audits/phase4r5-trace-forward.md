# Phase 4 R5 Final-Candidate Audit — Forward Traceability

Date: 2026-07-12
Direction: authoritative inventory evidence → frozen portable corpus
Verdict: **PASS**

## Scope and constraints

This audit read only `portable/` and `_provenance/`. It did not read `.git`, the specimen/source repository, or any path outside those two trees. The only write was this report.

The authoritative evidence set was:

- `_provenance/README.md`
- `_provenance/PRINCIPLE_INVENTORY.md`
- all nine `_provenance/inventory/groups/*.md` files
- `_provenance/inventory/EXCLUDED.md`
- `_provenance/inventory/DISPOSITION.md`
- `_provenance/CHECKPOINT.md`
- `_provenance/CONTRADICTION_REGISTER.md`
- `_provenance/synthesis-spec.md`
- the five files under `portable/`

The inventory was evaluated under checkpoint amendment 2: it is a traceability catalog, not 125 standalone mandates. Accordingly, `adapted` and `merged-into-theme` rows were tested for preservation of their scoped invariant and qualifications, not for verbatim or one-statement-per-pid reproduction.

## Frozen input fingerprints

| File | SHA-256 |
|---|---|
| `portable/START.md` | `6f64f1281d02cfde043e5002f65f7e817bad580dbe5192d5b176d52a955491ec` |
| `portable/PRINCIPLES.md` | `2982a322178ac0cf694be0fae0c8707846d7c6a03f74aae22907f888a86d2202` |
| `portable/STRUCTURES.md` | `13a175097ead5c736355e3edf69bfb110bd3b58ee46c4ffc91e0ae0557290e5d` |
| `portable/METABOLISM.md` | `66282e39b5025b292a562b6728f05bccd9cd3aa888941ceeb4ff98bb0a76d335` |
| `portable/ADOPTION.md` | `0238dad1b70083b4b534ee38c79e86e185a1cc6c00c932537707c82c96bdf5f9` |

Selected authority-file fingerprints:

| File | SHA-256 |
|---|---|
| `_provenance/README.md` | `e181287267ce7c87e9af4245e5db30dede3a8a10c88dd7e944681021354d82bd` |
| `_provenance/PRINCIPLE_INVENTORY.md` | `119f4f23359dbeaa54bb642fc18e742de61a0bc5e68dc7c876a52e6064fd9284` |
| `_provenance/inventory/DISPOSITION.md` | `7724c7c8f9d0cc6f442f2968e07ab7afebd4a9e4d00da84dfbd0ee132db9594e` |
| `_provenance/inventory/EXCLUDED.md` | `fe66f6637a110733d3e28cb3d342e1962fee5e1ac9910fbc090e5cc71c9d0d8b` |
| `_provenance/CHECKPOINT.md` | `7658869dad7e27e84d104c360ba82ca1e84406c72ddaa0519164ae69bfc9d803` |
| `_provenance/CONTRADICTION_REGISTER.md` | `5cdd3b2dc9502ea5b0f69532d8d14648c36fd3e42d66699c9411a83986f8ec8e` |
| `_provenance/synthesis-spec.md` | `40e0da88a5839d7180ee17852adcc125400ee9ba10d6c68718829ecf16c68eda` |

The canonical path-plus-file-hash digest over all 21 inputs above was `577882c6158e52a72b87b8a289419ce5a6006737bda13bc6ee525de259c1603d` before the audit report was written.

## Method

1. Parsed every disposition row and reconciled its pid against the master index, nine full group files, and the exclusion roster.
2. Recomputed record, group, disposition, scope-tier, source-strength, activation, recent-only, and do-not-generalize counts rather than trusting the summary prose.
3. Parsed the portable H2 headings and mechanically resolved every nonempty `where` target to an existing top-level section.
4. Performed a row-by-row semantic comparison from each full group record through its declared disposition to the cited portable owner. The comparison included statement/invariant, declared strength (`carried`, `adapted`, or `merged-into-theme`), scope tier, existence condition and duty trigger, source-strength caveats, recent-only status, do-not-generalize instructions, retired-lesson handling, and contradiction-register qualifications.
5. Rechecked the special rosters independently: eight exclusions, seven merge stubs, two wholly recent principles, five recent-only subcomponents, five do-not-generalize records, three retired lessons, and the one deliberately not-ported row.
6. Rehashed all 21 inputs after the semantic pass and after writing this report.

## Mechanical reconciliation

### Record census

| Class | Count | Result |
|---|---:|---|
| Active inventory records | 125 | exact |
| Excluded records | 8 | exact |
| Merge stubs | 7 | exact; every canonical destination exists |
| Total | 140 | exact; 140 unique pids |

The master index tables contain the 125 active rows plus seven merge stubs; `EXCLUDED.md` supplies the eight checkpoint exclusions. `DISPOSITION.md` contains one and only one row for all 140 pids. There were no duplicate, missing, extra, or orphaned pids.

Per-group totals were exact: authority-ownership 9; verification-evidence 17; change-propagation 10; structured-maps 16; freshness-live-truth 8; provenance-records 25; agent-conduct 23; routing-doc-structure 17; interpretation-pitfalls 15.

### Disposition strength

| Disposition | Count | Forward-trace result |
|---|---:|---|
| `carried` | 78 | comparable scoped substance present |
| `adapted` | 26 | rescope, narrowing, or mechanism stripping matches the record's portability qualifications |
| `merged-into-theme` | 20 | protected invariant present in the named compound theme |
| `not-ported` | 1 | P-authority-ownership-09 has a specific recorded reason; its independent generic invariants remain owned by other traced pids |
| `excluded` | 8 | exact checkpoint roster; no portable carrier required |
| `merge stub` | 7 | all resolve to the named canonical active pid |

Thus 124 active rows resolve to portable substance and one active row is deliberately, explicitly, and adequately dispositioned as not ported. No active row is silently absent.

### Owning targets

There are 124 nonempty active targets across 15 distinct top-level sections. Every target resolves exactly.

| Portable owner | Active rows |
|---|---:|
| `PRINCIPLES.md` | 32 |
| `STRUCTURES.md` | 78 |
| `METABOLISM.md` | 14 |
| no target, deliberately not ported | 1 |

Section counts: Constitutional Kernel 14; Conduct Envelope 18; Owner Documents 15; Document Content Standards 9; Entry And Routing Layer 4; Maps And Inventories 21; Freshness Machinery 7; Provenance And Decision Records 11; Mirrors And Derived Copies 2; Executable Guards 2; Propagation Loop 7; Rule Birth 3; Rule Audit 3; Rule Death 6; When Not To Add Process 2.

`START.md` and `ADOPTION.md` are routing and adoption views rather than inventory-row owners, consistent with the synthesis architecture. Their supporting routes do not create competing disposition ownership.

## Qualification and substance checks

### Scope, evidence strength, and activation

The active roster recomputes to:

- scope: 96 CORE and 29 SUPPORTING; the separate exclusion roster contains 8;
- source strength: 84 primary-only, 39 primary-plus-secondary, 2 secondary-only;
- activation: 12 constitutional, 24 artifact-conditional, 76 event-triggered, 10 risk/scale-conditional, and 3 phase-dependent.

The portable carriers preserve these distinctions at the level needed for use: constitutional rules remain unconditional; structure rules state eligibility/adoption conditions; event duties state observable triggers; risk/scale rules name their threshold conditions; and the three phase-dependent lessons remain epoch-bound. P-agent-conduct-12's split activation is preserved as a constitutional epistemic rule plus an artifact-triggered assurance duty.

### Recent-only content

The exact two wholly recent principles and five recent-only subcomponents remain identifiable and are not laundered as mature evidence:

- P-authority-ownership-08 is retained with “newer and less field-tested” and early-audit language.
- P-provenance-records-16 is retained through provisional N2/N3 defaults with explicit early-audit treatment.
- P-authority-ownership-01's specimen-specific eight-rung total order is not ported; descriptive and normative authority are separated instead.
- P-change-propagation-04's Figma-specific four-artifact set is not ported; the supported coupled-set invariant is generalized.
- P-change-propagation-08's exact nine-condition conjunction is not ported; the supported explicit completion/report-or-justify gate is retained.
- P-structured-maps-06's explicit placeholder-ban subclause is retained with its newer/less-field-tested and early-audit warning.
- P-routing-doc-structure-09's explicit frozen-to-maintained subordination is retained with its newer/less-field-tested and early-audit warning.

### Do-not-generalize content

All five flags are honored:

- P-structured-maps-09 ports locally derived hotspot-list discipline, never the specimen's hotspot list.
- P-provenance-records-18 ports visible correction and bounded newest-date semantics, never silent in-place revision.
- P-provenance-records-23 ports dated, owned, indexed consultation records, never the undated root-scratch mechanism.
- P-agent-conduct-22 ports the epoch-scoped retirement lesson, never the retired bootstrap protocol as current doctrine.
- P-interpretation-pitfalls-12 ports controlled recipe fidelity and recorded negative results, never an environment-specific recipe.

The three retired records preserved as lessons — P-provenance-records-21, P-provenance-records-22, and P-agent-conduct-22 — remain analytic decay/retirement lessons rather than reactivated mandates.

### Contradictions and synthesis qualifications

The contradiction register's 18 synthesis-deferred entries and resolved CR-19 were checked against their portable resolutions. The corpus preserves the required composites and boundaries: per-pack mirror direction; pointer-versus-fact duplication; atomic propagation with bounded, disclosed lower-authority lag; claim-granular validation; contested exact claims remaining unresolved; stamps with semantics and bump triggers; freshness-anchor selection by coupling; only procedures that actually run; visible record corrections; re-evaluation of transitional values; dated/pruned recency layers; a non-self-authorizing new-owner criterion; real triggers for maintained documents; governed duplicated defaults; both-sided or canonical shared-boundary documentation; deliberate selection for limited-evidence heavyweight procedures; and the adopted activation taxonomy. No contradiction qualification was dropped or converted into an unsupported universal.

### Actual substance

All 124 active carrier rows were found at their declared owner with the invariant and failure boundary warranted by their disposition. Adaptations consistently remove local mechanisms, unsupported universals, or host-specific assumptions without losing the scoped upkeep outcome. Theme merges retain the distinguishable contribution needed for forward traceability. The one not-ported row is explicit and does not hide an otherwise unowned generic invariant.

## Findings and counts

| Severity | Count |
|---|---:|
| Blocker | 0 |
| Major | 0 |
| Minor | 0 |

No concrete forward-trace mismatch was found.

## Input-integrity closeout

After the complete mechanical and semantic pass and after this report was written, all five portable SHA-256 values remained exactly as listed above. The 21-input canonical evidence-set digest remained `577882c6158e52a72b87b8a289419ce5a6006737bda13bc6ee525de259c1603d`. No audited input changed.

## Verdict

**PASS.** The final-candidate R5 portable corpus has complete forward traceability for all 140 inventory records under the approved catalog/disposition model: zero blockers, zero majors, and zero minors.
