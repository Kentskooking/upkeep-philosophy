# Phase 4 R4 traceability review — backward direction

Reviewer: backward-trace reviewer. Date: 2026-07-12.

## Result

**FAIL — 0 blockers, 1 major, 1 minor.** PASS requires zero blockers and zero majors.

## Scope and immutable-input verification

Read scope was limited to `portable/` and `_provenance/`. I did not read `.git`, the source repository, or any sibling repository. The only write was this report; no portable or other provenance file was edited.

The complete portable fingerprint matched before review and was rechecked after this report was written:

| Portable file | Before review | After report write |
|---|---|---|
| `portable/START.md` | `b7b26d1e976e4044dcf6c9391050dd06bd9c8bb7b5163c5e6deae2b86eae7765` | `b7b26d1e976e4044dcf6c9391050dd06bd9c8bb7b5163c5e6deae2b86eae7765` |
| `portable/PRINCIPLES.md` | `d6d816dc8f5869fa12be97457c19655a5f16ed68ef9baf1ed4deb5d5d04f23e5` | `d6d816dc8f5869fa12be97457c19655a5f16ed68ef9baf1ed4deb5d5d04f23e5` |
| `portable/STRUCTURES.md` | `83fdb1d5ce8ff799846e4171178d8a7184e4b57f1355e1414075ff9e927d30fc` | `83fdb1d5ce8ff799846e4171178d8a7184e4b57f1355e1414075ff9e927d30fc` |
| `portable/METABOLISM.md` | `254e9d4a8cadfa3d77fb273650a3098f18f64d56cd914c63940ffc4c819fa730` | `254e9d4a8cadfa3d77fb273650a3098f18f64d56cd914c63940ffc4c819fa730` |
| `portable/ADOPTION.md` | `b71e69ee8a6a8ca894e5415eb8d304c3c14f615a77ea2eecba79919f6f690b7c` | `b71e69ee8a6a8ca894e5415eb8d304c3c14f615a77ea2eecba79919f6f690b7c` |

## Method and counting model

I traversed all five portable files in reading order and treated each named rule, attached-constitution bullet, lifecycle rule, procedure step, gate, and section-wide imperative as a claim unit. Closely coupled units were reported in 24 coverage families below; explanatory rationale and explicitly optional examples were checked for accidental normativity but were not counted as separate prescriptions.

For every family I required at least one legitimate ancestor of the same scope and force:

1. an active inventory record and its current disposition;
2. a synthesis-assigned contradiction resolution; or
3. the user-approved checkpoint/five-file architecture, including the enacted Phase 4 K1–K9 repair contracts where they made that architecture operational.

I checked the full roster as a catalog, not as 125 required standalone portable rules: **125/125 active PIDs** (96 CORE and 29 SUPPORTING) had their current disposition considered; **8/8 exclusions**, **7/7 merge stubs**, and the sole explicit active `not-ported` row (`P-authority-ownership-09`) were checked for leakage. I also checked all 18 synthesis-assigned open contradiction entries, resolved CR-19's activation taxonomy, all three checkpoint amendments, and all nine enacted R3 repair clusters. Current R4 blind reports were used only as adversarial prompts; an unadjudicated blind finding was not treated as ancestry.

Severity is traceability severity. **Blocker** means a load-bearing transaction has no defensible ancestor. **Major** means binding portable doctrine materially exceeds or erases an ancestor's scope, qualification, or mechanism/principle boundary. **Minor** means the protected invariant has ancestry but a localized clause or disposition overstates the supported adaptation.

## Coverage ledger

| # | Portable claim family tested | Legitimate basis and result |
|---:|---|---|
| 1 | START charter, host-neutral premises, vocabulary, history/certification distinction | Approved five-file architecture plus R3 K1/K3/K5; mechanism examples remain conditional. Clean. |
| 2 | START descriptive-versus-normative authority and conflict handling | Adapted `P-authority-ownership-01`, `P-agent-conduct-15`, and R3 K1. The prohibited universal operator-over-prose rung remains absent. Clean. |
| 3 | START internal authority, reading order, task routes, and one logical entry relation | `P-authority-ownership-05`, `P-routing-doc-structure-01/-02/-03`, checkpoint architecture, and R3 K8. Clean. |
| 4 | START corpus adoption, self-maintenance, supersession, discoverability, and stamps | Five-file checkpoint architecture; routing, propagation, freshness, and death records; R3 K4/K5/K6/K8. Clean. |
| 5 | PRINCIPLES kernel 1–12 | The 12 constitutional inventory records, approved activation taxonomy, and K1/K3 adaptations. Evidence-strength and retention qualifications remain visible. Clean. |
| 6 | Delegated-work auditing | SUPPORTING verification/agent-conduct records and their merged dispositions. Reports remain testimony; approval, rejection, handoff, and ledger duties stay conditional. Clean. |
| 7 | Verification and record-maintenance safety | `P-agent-conduct-13/-20`, `P-verification-evidence-11`, and K3. Read-only, consent, retention, and blocked-fallback branches preserve scope. Clean. |
| 8 | Artifact-integrity conduct | `P-agent-conduct-14/-16/-17/-18` and K3's outcome-over-mechanism repair. One scope loss remains: Finding 1. |
| 9 | Procedure homes, invocation, boundary pre-gates, and diagnostic capture | `P-authority-ownership-07`, `P-agent-conduct-08/-21`, supporting ownership/provenance records, and K4. The limited-evidence invocation rule is still labeled early-audit. One localized procedure-home adaptation remains: Finding 2. |
| 10 | Structure activation taxonomy, exact signals, default triggers, retrofit, roles, thresholds, and audit clock | Approved CR-19 taxonomy and checkpoint activation model; R3 K2/K4/K5. Phase/epoch activation and recent-only early-audit qualifiers are restored. Clean. |
| 11 | Owner documents and document-content standards | Authority-ownership, routing-doc-structure, and interpretation-pitfall records; CR-02/03/14 where applicable. Clean. |
| 12 | Entry/routing layers and controlled manifestations | Routing records, `P-authority-ownership-05`, and R3 K8's logical-entry/fact-free-shim contract. Clean. |
| 13 | Maps, inventories, identifiers, anchors, registries, and risk topology | Active structured-map and interpretation-pitfall records; CR-06/07; recent-only placeholder-ban qualification. Clean. |
| 14 | Freshness classifications, stamps, dimensions, and snapshots | Active freshness records; CR-08/09/16; checkpoint amendment 1. Specimen numbers remain absent and the approved time-to-first-stale measurement instruction is traceable to the checkpoint. Clean. |
| 15 | Provenance/decision records, corrections, recency, and governed retention | Active provenance records; CR-11/13; K3/K6. Host-native outcomes replace file/tool mechanisms and retention can require restriction, redaction, or destruction. Clean. |
| 16 | Mirrors, derivatives, and executable guards | Authority/mirror and verification records; CR-01/06/07/10/16; K2/K3. Recent-only derivative and automation rules retain early-audit status. Clean apart from Finding 1's cross-boundary residence clause. |
| 17 | Propagation loop and tri-state completion | All active change-propagation records, CR-05/15, and K9. Owner/canonical lag is blocking; bounded lower-authority lag requires owner, bound, observable trigger, and blocking status. Clean. |
| 18 | Rule Birth B1–B7 | Provenance, authority, verification, and routing records plus K1/K2/K4. The portable baseline is separated from evidence-gated host-born rules. Clean. |
| 19 | Rule Audit A1–A8 | Change-propagation/provenance records, CR-12, and checkpoint amendment 1. Kernel friction remains outside the ordinary ledger. Clean. |
| 20 | Rule Death D1–D4 | `P-provenance-records-10/-19/-20/-21/-22` and K6. Demotion is reference-conditioned; retirement is object-general and governing retention/security controls history. Clean. |
| 21 | Anti-process N1–N6, provisional automation/gap rules, and seed channel | CR-14, authority/provenance records, checkpoint architecture, and K2/K4/K5/K6. N2/N3 retain provisional early-audit labels; the seed's mandatory host-approved outcome and optional format/cardinality are traceable. Clean. |
| 22 | Metabolism self-application | Five-file checkpoint architecture plus lifecycle records and K6. Kernel amendment remains deliberate rather than ordinary-audit retirement. Clean. |
| 23 | Greenfield installation, pending state, certification, discovery, first-task binding, and watch table | Approved ADOPTION architecture and R3 K4/K5/K8. The exact-set transaction, roles, thresholds, landing route, seed, and first audit are enacted repair terms, not invented sixth-file doctrine. Clean. |
| 24 | Legacy census, atomic classification, triage, staged retirement/entry reconciliation, and final accounting | Original legacy-entry architecture plus R3 K1/K2/K6/K7/K8/K9. Global census, homogeneous-class proof, non-authoritative unverified residue, terminal container outcomes, governed derivatives, and completion accounting are enacted repair terms. Clean. |

## Numbered findings and corrections

### 1. MAJOR — A repository-owned least-privilege exchange rule became a universal physical-residence rule for any canonical artifact

- **Portable claim:** `portable/PRINCIPLES.md:126-133` activates Artifact-Integrity Conduct whenever any canonical artifact round-trips through an external or lower-trust system and states, as a governing invariant rather than an illustration, “The canonical artifact stays home; whatever travels is labeled derived.” The corpus expressly supports non-software and physical hosts (`portable/START.md:13`).
- **Trace evidence:** `P-agent-conduct-16` does support projection-out/patch-in for a canonical repository-owned artifact crossing a lower-trust tool boundary (`_provenance/inventory/groups/agent-conduct.md:270-284`), and its disposition says the canonical whole never travels (`_provenance/inventory/DISPOSITION.md:149`). But its activation record is specifically a trust-boundary exchange of a **canonical repo-owned artifact** (`agent-conduct.md:282`); its mechanisms, alternatives, and non-applicability are digital exchange cases (`agent-conduct.md:274-284`). The synthesis contract requires mechanism/non-applicability boundaries to survive (`_provenance/synthesis-spec.md:11-14`), and enacted K3 requires host-mapped outcomes with mechanisms optional (`_provenance/audits/phase4r3-adjudication.md:16`).
- **Trace defect:** The portable existence condition drops the repo-owned/exchange-model qualification while retaining physical residence (“stays home”) as universal doctrine. No inventory record, contradiction resolution, or checkpoint repair establishes that an externally governed wet-signed original, permit, chain-of-custody record, or other canonical physical artifact must remain at the host and that the traveling original becomes “derived.” This is a real scope expansion, not merely a new example.
- **Correction:** Make the portable invariant preservation of canonical identity, authority, custody, and a trustworthy pre-transfer reference. Permit an authorized canonical original to travel when governing authority or the host contract requires it, with declared custody, permitted recovery/reference evidence, validation of returned changes, and explicit acceptance before renewed reliance. Keep “canon stays home; projections out, changes in” as the conditional repository/lower-trust implementation supported by `P-agent-conduct-16`.

### 2. MINOR — The procedure-home adaptation records dormancy that the portable rule does not state and invents a mandatory limitation for manual procedures

- **Portable claim:** `portable/PRINCIPLES.md:143-146` says the owner must choose one canonical runnable home where feasible, “otherwise one maintained manual procedure with an explicit reproducibility limitation.”
- **Trace evidence:** `P-authority-ownership-07` supports one canonical executable home for recurring lookups/diagnostics and routing prose to it, but says the investment in a tool is mechanism rather than principle and names environments without an executable-procedure substrate as non-applicable (`_provenance/inventory/groups/authority-ownership.md:134-149`). Its current disposition claims that the executable-substrate existence condition and dormancy are stated in portable (`_provenance/inventory/DISPOSITION.md:25`). K3 permits manual/administrative controls as valid host mechanisms, but does not say every manual procedure necessarily has a reproducibility defect (`_provenance/audits/phase4r3-adjudication.md:16`).
- **Trace defect:** The portable text contains no executable-substrate dormancy and instead creates a mandatory manual branch. Generalizing the single-maintained-home outcome to a human-executed procedure is defensible under K3; requiring that procedure to declare a “reproducibility limitation” even when it is reproducible to its contract is not supported. The disposition also describes a qualification that is absent.
- **Correction:** Preserve one maintained authoritative home, executable by its intended actor—human or machine—and require disclosure of actual reproducibility limits only when they exist. Alternatively restore the inventory's executable-substrate condition and make the no-substrate case dormant. Update the disposition to describe whichever adaptation is actually portable.

## Explicit non-port and qualification checks

- The eight excluded records remain absent as operative doctrine; only independently owned residue survives.
- `P-authority-ownership-09` remains non-ported; no entitlement/vendor-specific local-populate/readback sequence reappears.
- The two secondary-only principles (`P-authority-ownership-08`, `P-provenance-records-16`), the recent-only placeholder-ban subcomponent, and the limited-evidence invocation pattern retain visible early-audit or provisional status.
- The prohibited fixed authority ladder, origin-specific co-update set, local hotspot contents, prescribed scratch-file mechanism, mandatory verbatim archive/path-stub mechanics, and retired stateless-executor protocol do not return as universal rules.
- The 125-record inventory is used as a traceability catalog. No finding assumes that every PID must become a separate portable prescription.

## Counts and verdict

| Severity | Count | Finding IDs |
|---|---:|---|
| BLOCKER | 0 | — |
| MAJOR | 1 | 1 |
| MINOR | 1 | 2 |
| **Total** | **2** | — |

**Verdict: FAIL.** Backward ancestry is otherwise complete across all 24 coverage families, including the newly generalized authority, activation, installation, census/classification, retirement, seed, assurance, and completion language. The candidate fails because one binding external-artifact rule materially exceeds its inventory activation scope. The procedure-home issue is localized but should be corrected in the same trace-honesty pass.
