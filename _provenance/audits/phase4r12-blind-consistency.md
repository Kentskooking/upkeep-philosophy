# Phase 4 R12 Blind Internal-Consistency Audit

Audit time: 2026-07-13T12:48:34-05:00
Mode: fresh blind audit of the five current portable Markdown files only

## Scope and method

Inputs, in dependency order:

1. `portable/START.md`
2. `portable/PRINCIPLES.md`
3. `portable/STRUCTURES.md`
4. `portable/METABOLISM.md`
5. `portable/ADOPTION.md`

No history, prior audit, `_provenance` content, or other project content was read. The pass covered all 898 lines and checked definitions, internal authority, eligibility/adoption/activation, governing overrides, fallback and cutover, demotion and retirement, local-owner versus topology status, descriptive truth versus normative force, lifecycle gates, hazards, affected-only blocking, circularity, and impossible intersecting duties. It also checked all 189 explicit `FILE.md § Section` references against current headings.

Severity meanings:

- **Critical:** the corpus cannot be followed safely or cannot complete an adoption transaction.
- **Major:** two live clauses can produce materially different authority, safety, or gate outcomes.
- **Minor:** a bounded ambiguity, taxonomy defect, or self-description mismatch that does not by itself invalidate the corpus.

## Fingerprints

The combined digest is SHA-256 over lexicographically path-sorted records of the exact byte form `<path>\t<sha>\n`.

| File | Pre-audit SHA-256 | Post-audit SHA-256 |
|---|---|---|
| `portable/START.md` | `83f7ac5ee6f3708a4cf80d0510d0597afcf2f237bd7dcf96bfe274b1872c020c` | `83f7ac5ee6f3708a4cf80d0510d0597afcf2f237bd7dcf96bfe274b1872c020c` |
| `portable/PRINCIPLES.md` | `afb9612c1f4b4e527050a55642844c4e51719a530149878c56ffb2db8a176c3f` | `afb9612c1f4b4e527050a55642844c4e51719a530149878c56ffb2db8a176c3f` |
| `portable/STRUCTURES.md` | `eca078119669edbeff59e3b6d7c0335a82cea6f4e95601c5a9d4c1da2981f55f` | `eca078119669edbeff59e3b6d7c0335a82cea6f4e95601c5a9d4c1da2981f55f` |
| `portable/METABOLISM.md` | `180ffb06b58338cd4ac1f73d061e9a703e482e022a682de6900db6d8592e2b08` | `180ffb06b58338cd4ac1f73d061e9a703e482e022a682de6900db6d8592e2b08` |
| `portable/ADOPTION.md` | `649e64f11f20d70108f6cf0adca7fb0e8123a309000decadbab077c74e904297` | `649e64f11f20d70108f6cf0adca7fb0e8123a309000decadbab077c74e904297` |
| **Combined** | `7695c4619e271143b9779000b522392bbc34aa1675049509084ce3f6ddc74449` | `7695c4619e271143b9779000b522392bbc34aa1675049509084ce3f6ddc74449` |

Result: the supplied fingerprints matched at entry, and all five portable inputs plus the combined digest were unchanged after the audit.

## Finding counts

| Severity | Count |
|---|---:|
| Critical | 0 |
| Major | 2 |
| Minor | 6 |
| **Total** | **8** |

All minor findings are enumerated below; none are suppressed or rolled into a generic observation.

## Major findings

### M1 — The Propagation Loop gives opposite blocking outcomes for the same lower-authority coupled lag

`STRUCTURES.md:251` requires a controlled coupled set to move as one change or have an **explicitly blocking** exception. The completion gate at `STRUCTURES.md:253` then permits lower-authority lag to be **nonblocking** when the host gate allows it and the deferral fields are present. `STRUCTURES.md:254` confirms that lower-authority work may enter bounded lag under that rule.

A mirror, discovery adapter, derived summary, or other lower-authority artifact can also be a declared member of a coupled set. For that intersecting case, step 3 says the exception blocks completion while steps 5–6 say it may not. This is not resolved by the general “more specific rule” rule because all three clauses are peer steps in the same contract and neither declares precedence over the other.

Impact: two conforming readers can make opposite completion/certification decisions for an identical deferred artifact.

Required clarification: either (a) make every coupled-set deferral blocking and remove the lower-authority exception for coupled members, or (b) have step 3 require an explicit exception **with the step-5 blocking status**, reserving mandatory blocking for owner/canonical lag.

### M2 — Immediate hazard quarantine can conflict with the constitutional prohibition on touching unexplained overlapping work

`PRINCIPLES.md:67` says to never revert, reformat, or absorb a change the actor did not make and to stop and ask—or hard-block unattended—when unexplained changes overlap the task. Entry B is read-only except for two stated mutations (`ADOPTION.md:93`), and its hazard rule requires the actor to **immediately** quarantine, mark, or sometimes unwire a confirmed harmful unit likely to execute before tranche close (`ADOPTION.md:133`).

If the hazardous unit itself contains unexplained overlapping work, the constitutional rule requires no mutation while the hazard rule requires immediate mutation. The hazard clause gives no non-overlapping containment branch and does not say whether it is an authorized exception to principle 8. Conversely, principle 8 gives no emergency containment exception. General affected-only blocking avoids an unauthorized write but leaves the “immediately quarantine” duty unsatisfied while the executable hazard remains exposed.

Impact: the corpus has no determinate safe action in a narrow but high-consequence state.

Required clarification: state the precedence and fallback explicitly—for example, prefer a non-overlapping route/control-layer quarantine; if none exists, require named emergency authority before touching overlapping work, and otherwise hard-block execution/reliance while preserving the contested unit.

## Minor findings

### m1 — The activation model calls overlapping dimensions “one of five kinds”

`STRUCTURES.md:21-27` says every rule is “one of five kinds,” but artifact-conditional, event-triggered, phase/epoch-dependent, and risk/scale-conditional are not exclusive kinds. The same rule commonly has an artifact-class existence condition, an event duty trigger, and a narrower phase or risk predicate. `STRUCTURES.md:29` itself describes exactly that composition.

The later litmus/default-trigger paragraph makes operation recoverable, so this is bounded taxonomy drift rather than a broken gate. Replace “one of five kinds” with an orthogonal model such as constitutional versus nonconstitutional object, plus trigger and narrowing dimensions.

### m2 — Transaction-time force outside the kernel is operative but not expressly grounded

`START.md:25` expressly grants the kernel transaction-time authority on selection and gives the portable baseline standing normative force on certification. Yet conditional envelope duties are said to need no adoption step and can fire on day one (`ADOPTION.md:36`; `PRINCIPLES.md:102`), the seed contract fires at selection (`METABOLISM.md:179`), and three corpus self-maintenance duties begin during adoption work (`START.md:82`).

These clauses clearly intend transaction-time operation, but the authority paragraph names only the kernel as receiving force from selection. An authorized adoption transaction can plausibly supply valid delegation, so no immediate contradiction follows; the non-kernel transaction force is nevertheless implicit. State whether selection gives these specifically enumerated bootstrap/conditional duties transaction-scoped force, or whether they are validity conditions of the voluntary entry procedure rather than standing normative rules.

### m3 — Provenance adoption, activation, and verified cutover do not identify one unambiguous write-home transition

The general model says recorded adoption activates an artifact-class constitution (`STRUCTURES.md:24,29`). The provenance override says the host-native record system becomes the governed home “after activation” (`STRUCTURES.md:185`). In contrast, greenfield keeps recording decisions in the **active seed channel** until provenance is adopted **and verified cutover completes** (`ADOPTION.md:57`), and Entry B keeps a healthy record under the seed/current-owner path until “full provenance adoption and verified cutover,” then uses the activated path (`ADOPTION.md:123`). `METABOLISM.md:180` also permits migration or designation followed by route/reference verification before a parallel seed route retires.

The clauses can be reconciled if activation is defined as the successful cutover event, but the corpus elsewhere treats adoption as activation and does not say that here. Define the sequence and the write home during any interval among decision, adoption, migration, verification, activation, and seed-route retirement.

### m4 — Entry B’s exact `current` truth class is phrased only for an authority-bearing unit

Entry B requires every descriptive claim or implicit promise to receive exactly one truth class (`ADOPTION.md:104-110`). Its `current` definition is “every material operational claim in the authority-bearing unit is verified.” Yet a valid mirror or generated output is intentionally non-authoritative and may be retained as a governed derivative (`ADOPTION.md:124`). A parity-verified derivative can be current as a description while remaining non-authoritative, but the exact `current` label does not plainly cover it.

Authority is already a separate axis. Define `current` against the assessed unit’s asserted era and verified claims, then carry canonical/derived/authority status separately.

### m5 — Four watch-for cells are not literal quotations despite the table’s exact-quotation claim

`ADOPTION.md:59` says the signal column quotes each owning eligibility signal, trimmed only for length. Four of the nine rows alter or splice wording:

- Freshness drops “host” (`ADOPTION.md:67` versus `STRUCTURES.md:159`).
- Provenance changes the interrupted definition to “pain occurs” (`ADOPTION.md:68` versus `STRUCTURES.md:181`).
- Executable Guards rewrites the cost comparison and shortens “actual routine execution path” (`ADOPTION.md:70` versus `STRUCTURES.md:223`).
- The Propagation Loop joins text around the omitted imported-corpus/seed exception (`ADOPTION.md:71` versus `STRUCTURES.md:243`).

The owning references are correct and the practical meanings mostly survive, so this is a self-description/exactness defect. Either copy exact contiguous text (using ellipses for omissions) or label the column “meaning-preserving synopsis.”

### m6 — Executable Guard coverage is simultaneously total and allowed to omit unspecified material

`STRUCTURES.md:229` says the guard covers **every claim class the artifact asserts** at gate granularity. The next clause requires the owner to record what the guard omits and favors automation only when it does not displace a manual duty it does not cover (`STRUCTURES.md:230`). These can describe a partial automated guard plus a complementary manual assurance path, but the first clause grammatically requires the guard itself to be complete.

Clarify whether (a) each executable guard must cover all artifact claim classes, making omissions only out-of-scope/non-claim properties, or (b) the combined assurance plan must cover all gate claims while an individual guard may declare partial coverage and its manual/independent complement.

## Checks that passed

- **Exact references:** 189 explicit section references checked; 189 resolved; 0 unresolved.
- **Authority axes:** descriptive truth and normative force remain separate across `START.md:23`, `PRINCIPLES.md:18-21`, and `ADOPTION.md:104-110`.
- **Governing override:** local eligibility does not manufacture higher authority; the explicit-override path in `STRUCTURES.md:35` is carried consistently into `ADOPTION.md:44,53` and does not erase the obligation/mechanism distinction in `METABOLISM.md:73`.
- **Eligibility versus adoption:** signals establish eligibility, the recorded gate decides adoption, and resemblance/current use alone does neither (`STRUCTURES.md:24,35`; `ADOPTION.md:129`).
- **Local owner versus full topology:** Entry B explicitly permits a verified local owner/canonical resolution without silently adopting the full multi-owner contract, and separately requires the Owner Documents gate when its signal holds (`ADOPTION.md:119,129,139`; `STRUCTURES.md:49`).
- **Fallbacks:** unavailable optional capabilities require a declared fallback/degradation report; unavailable hazardous verification can remain blocked; pre-provenance records have the seed/current-owner channel.
- **Retirement:** demotion while references remain, structured retirement, forward resolution, and retention constraints are consistently separated (`METABOLISM.md:129-145`; `ADOPTION.md:126-127,139-141`).
- **Affected-only blocking:** unresolved evidence or normative force generally blocks only dependent/affected action; Entry B’s zero-blocker close and authorized scope reduction are consistent. The sole conflicting completion case found is M1.
- **Closed-loop bootstrap:** no fatal circularity was found. The seed channel breaks the provenance-before-provenance loop; the single-document contract breaks owner-before-topology; fact-free shims and the staged entry reconciliation break route-before-routing-layer.
- **Lifecycle:** kernel amendment bypasses the ordinary ledger but still uses D2 under constitutional authority; non-kernel rules and mechanisms remain auditable and retireable.

## Conclusion

The corpus is broadly internally coherent, its references resolve, and its pre/post bytes are identical. It is not finding-free: one completion-gate conflict and one safety-edge conflict are major because they permit opposite required actions in intersecting states. Six additional minor defects should be corrected for terminology and exactness. No portable file was edited, staged, or committed by this audit.
