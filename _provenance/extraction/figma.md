# Extraction: Design-contract system (spec, code map, operating guide)

- **Cluster key:** figma
- **Title:** Design-contract system — semantic spec JSON, code-map JSON+markdown pair, living agent operating guide with review gates
- **Files covered:**
  - /home/kentskooking/projects/prompthelper-local/docs/figma/README.md (read fully)
  - /home/kentskooking/projects/prompthelper-local/docs/figma/AGENT_GUIDE.md (read fully)
  - /home/kentskooking/projects/prompthelper-local/docs/figma/figma-code-map.md (read fully)
  - /home/kentskooking/projects/prompthelper-local/docs/figma/figma-code-map.json (read fully)
  - /home/kentskooking/projects/prompthelper-local/docs/figma/figma-design-spec.json (structure characterized: top-level keys, schemaConventions, validation, exportContract, figmaImport, implementationNotes, openQuestionsForFigmaImporter, sources, screens/componentLibrary/interactionBindings samples; 2457 lines total)
- **Supporting verification (read-only):** web/lib/figma-design-contract.ts, web/lib/__tests__/figma-code-map.test.ts, web/scripts/figma-*.mjs (all exist); docs/figma/exports/ dated phase reports (exist); git log dates for docs/figma/ (2026-05-06 → 2026-06-04); secondary files grepped for Figma content.

Design-spec JSON structure (for the record): top-level keys `schema`, `schemaVersion` (0.1.0), `generatedAt` (2026-05-06), `status` ("draft"), `project`, `sources` (atlas/dataflow/uiCodeAnchors provenance), `tokens`, `schemaConventions` (canonical-ID policy, nodeKinds, editPolicies), `componentLibrary` (17 components, 6 carrying `figmaMapping`), `screens` (5 screens incl. `screen.master_interface`), `apiCatalog`, `interactionBindings` (6, each with `apiRef` and locked editPolicy), `validation` (forbidEditingFields, error-on-unknown rules), `exportContract` (patchable vs protected field prefixes), `figmaImport` (plugin contract + roundTripExpectation), `implementationNotes`, `openQuestionsForFigmaImporter`.

---

### RULE figma-01: Protected semantic metadata must survive round-trip unchanged
1. **Rule as written:** "Protected semantic fields should survive round-trip unchanged, including: `id` ... `apiRef` ... API IDs and action IDs" — docs/figma/README.md § Edit Policy; enforced by `validation.forbidEditingFields` and `exportContract.protectedFieldPrefixes` in figma-design-spec.json, and by per-node `editPolicy` objects.
2. **Source class:** primary
3. **Invariant protected:** The identity/binding/routing metadata that links design nodes to real app behavior (IDs, routes, API refs, data bindings, actions, component identity) remains intact no matter what an external design tool does to the artifact.
4. **Failure prevented:** An external editor silently severing the design-to-code linkage — a returned patch renaming IDs or dropping action/API references, so subsequent imports, code-map lookups, and patch paths address nothing real.
5. **Historical origin:** Spec tracked and validation locked 2026-05-06 (commits 39ad886 "Track Figma design spec under docs", 19c9690 "Lock Figma design contract validation"). [documented]
6. **Mechanism vs principle:** mechanism: enumerated protected-field lists in three redundant places (README prose, `validation.forbidEditingFields`, `exportContract.protectedFieldPrefixes`) plus per-node `editPolicy` flags, machine-enforced by `validateFigmaPatchOperations()`; principle: when a mutable external system round-trips your artifact, enumerate the immutable semantic core explicitly and machine-reject any mutation of it; portability: high — any code/design, code/docs, or code/CMS round trip has a semantic core worth locking; alternatives: checksums/signatures over the protected subtree, splitting semantics and presentation into separate files, schema-level readOnly annotations; non-applicability: one-way exports that are never re-imported.
7. **Activation model:** always-active — constitutional to the contract; every touch of the spec is subject to it.
8. **Conflicts:** none

### RULE figma-02: Canonical IDs are contract-owned; foreign tool IDs annotate, never replace
1. **Rule as written:** "Figma importers may create or store their own `figmaNodeId` values, but they must not replace the canonical `id` fields." — docs/figma/README.md § Purpose; also `schemaConventions.canonicalIdPolicy` ("must never replace or rewrite id") in figma-design-spec.json.
2. **Source class:** primary
3. **Invariant protected:** Every design node stays addressable by a repo-owned stable identifier that survives recreation of the external file; the external tool's ID namespace is recorded alongside, in its own field.
4. **Failure prevented:** External-tool IDs displacing stable anchors, so every cross-reference (code-map stableIds, patch specPaths, plugin data) breaks whenever the Figma file is regenerated or re-imported.
5. **Historical origin:** Spec first tracked 2026-05-06 (39ad886); dual-field policy present in current `schemaConventions` and README; exact introduction commit not traced. [corroborated]
6. **Mechanism vs principle:** mechanism: dual-field scheme (`id` contract-owned, `figmaNodeId` importer-populated) with a directional write policy stated in both JSON and prose; principle: your namespace is authoritative; foreign keys are annotations that may be added but never substitute; portability: high — applies to any integration where two systems each mint identifiers; alternatives: an external lookup table mapping foreign↔canonical IDs, content-hash anchors; non-applicability: when the external system is legitimately the system of record.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE figma-03: The repo spec, not the design canvas, is the source of app semantics
1. **Rule as written:** "The Figma frame is not the source of app semantics. PromptHelper semantics live in docs/figma/figma-design-spec.json and must be preserved." — docs/figma/AGENT_GUIDE.md § Current Workflow; echoed by `mappingPolicy.sourceOfTruth` in figma-code-map.json.
2. **Source class:** primary
3. **Invariant protected:** A single authoritative locus for what the interface means; the canvas is a disposable projection of the contract, never an input to it except through the gated patch channel.
4. **Failure prevented:** Agents reading semantics off a drifted or freely-edited canvas, or canvas edits being treated as redefinitions of app behavior.
5. **Historical origin:** AGENT_GUIDE created by commit aa6dbfb "Document Figma agent workflow" (between dated neighbors 2026-05-07 and 2026-06-04); mappingPolicy dated 2026-06-04. [documented]
6. **Mechanism vs principle:** mechanism: explicit source-of-truth declarations in both the guide and the map JSON; principle: when an artifact is mirrored into a tool that permits free editing, declare which copy is canonical, in the places agents will actually read; portability: high; alternatives: making the external copy read-only, generating it freshly per session; non-applicability: design-first workflows where the canvas genuinely leads and code follows.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE figma-04: Spec-versus-code-map ownership split — the map locates, it never authorizes
1. **Rule as written:** "These are source/model boundaries, not permission for Figma to alter protected runtime data, prompt metadata, queue APIs, or action semantics." — docs/figma/figma-code-map.md § Active Mappings; formalized as `mappingPolicy.useFor` / `mappingPolicy.doNotUseFor` in figma-code-map.json.
2. **Source class:** primary
3. **Invariant protected:** Each artifact answers exactly one question — the spec says what a node means; the code map says where its implementation lives — and neither grants authority the other withholds. The map JSON carries an explicit negative scope ("doNotUseFor": prompt IDs, provider routing, queue API behavior, action IDs, runtime data bindings...).
4. **Failure prevented:** Authority creep: an agent reading a code-map entry as license to modify runtime semantics at that path; or code-location facts leaking into the spec where they would stale independently.
5. **Historical origin:** Phase 7C pivot document, dated 2026-06-04 (docs/figma/exports/phase7c_local_code_mapping_pivot_2026_06_04.md), defines the map's limited role at creation. [documented]
6. **Mechanism vs principle:** mechanism: `mappingPolicy` block with explicit useFor/doNotUseFor lists embedded in the machine artifact itself; principle: give every bridging artifact an explicit charter including non-goals, so possession of a pointer is never mistaken for permission to change the target; portability: high; alternatives: access-control enforcement, review checklists; non-applicability: single-owner artifacts where one document intentionally owns both meaning and location.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE figma-05: Capability is not permission — tool availability never overrides contract rules
1. **Rule as written:** "Do not let tool availability override the PromptHelper contract rules." — docs/figma/AGENT_GUIDE.md § Useful Figma Tool Families.
2. **Source class:** primary
3. **Invariant protected:** The authority hierarchy (contract > tools) holds even as the external tool surface grows new write capabilities.
4. **Failure prevented:** An agent discovering a powerful new tool operation (e.g., `use_figma` canvas writes, `create_new_file`) and treating "the tool can do it" as "the workflow permits it."
5. **Historical origin:** Present in AGENT_GUIDE's tool-family section; likely added alongside documentation of newly-explored MCP write tools; not separately dated. [inferred]
6. **Mechanism vs principle:** mechanism: a one-line subordination clause placed directly inside the tool catalogue where temptation arises; principle: enumerate capabilities and constrain them in the same breath — permission derives from the contract, never from the tool's feature set; portability: high — applies to any agent given a broad tool belt; alternatives: capability-scoped credentials, tool allowlists; non-applicability: exploratory sandboxes with no contract to protect.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE figma-06: Bind cross-system mappings to normalized model roles, never to volatile leaf labels
1. **Rule as written:** "Figma mappings should target `InputBuilderDesignModel` roles and variants rather than prompt-specific labels, prompt paths, provider paths, or input-builder debug metadata." — docs/figma/AGENT_GUIDE.md § Current Code Bridge Foundations; same rule in README.md § Master Interface Contract and in code-map rationales ("Keep it role/variant based, not workflow-label based").
2. **Source class:** primary
3. **Invariant protected:** The design contract remains valid as prompts, providers, and sample jobs churn, because it binds only to deliberately stable abstraction layers (`InputBuilderDesignModel`, `ResultDisplayModel`).
4. **Failure prevented:** Contract breakage or noisy churn every time a prompt label, provider path, or debug field changes; debug metadata leaking into design artifacts.
5. **Historical origin:** Commits ca0128f "Add input builder design model" and 91f8abc "Define Figma component mappings" (2026-06-03) built the normalized layer and pointed the contract at it. [documented]
6. **Mechanism vs principle:** mechanism: dedicated serializable design-model layers (verified to exist: web/lib/input-form/input-builder-design-model.ts, web/lib/result-display/types.ts) that the contract targets, with the volatile fields named as forbidden anchors; principle: route external contracts through a purpose-built stable interface layer; never let them grip volatile internals; portability: high — the anti-corruption-layer idea; alternatives: versioned public APIs, published schemas; non-applicability: throwaway prototypes where churn cost is nil.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE figma-07: Exchange narrow, purpose-built payloads — never the full canonical artifact
1. **Rule as written:** "Plugin-side code should prefer the narrow import-plan payload over raw spec access." and "Do not export full canonical specs or protected semantic metadata snapshots as part of patch output." — docs/figma/README.md § Importer Payload and § Exporter Payload.
2. **Source class:** primary
3. **Invariant protected:** External systems see only the projection they need (`buildFigmaImportPlanPayload` intentionally excludes `apiCatalog`, `exportContract`, `tokens`, `validation`, `interactionBindings`); the canonical artifact never travels whole in either direction; return traffic is `patch_operations_v1` only.
4. **Failure prevented:** External copies of the full contract becoming shadow sources of truth; protected metadata resting in mutable external stores; a returned full-spec blob overwriting the canonical file wholesale.
5. **Historical origin:** Commits 2310baa "Define Figma import plan payload" and fdc7b22 "Define Figma patch export payload" (2026-05-06). [documented]
6. **Mechanism vs principle:** mechanism: dedicated builder functions (`buildFigmaImportPlanPayload`, `buildFigmaPatchExport` — verified in web/lib/figma-design-contract.ts) plus CLI wrappers producing deterministic file-safe payloads; principle: least-privilege data exchange across a system boundary — export projections, import patches; portability: high; alternatives: GraphQL-style field selection, redaction filters; non-applicability: trusted same-repo consumers reading the artifact directly ("Use the raw canonical spec only when expanding the importer contract intentionally").
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE figma-08: Imported contract frames are immutable baselines — explore on duplicates
1. **Rule as written:** "Treat imported contract frames as the semantic baseline and leave them unchanged." ... "Duplicate the relevant contract frame into a new design exploration section." — docs/figma/AGENT_GUIDE.md § Current Workflow (steps 2, 5–6).
2. **Source class:** primary
3. **Invariant protected:** A pristine canvas rendering of the canonical contract survives every design session, available for diffing, re-anchoring, and patch-path validation.
4. **Failure prevented:** Losing the ground-truth reference rendering; patches computed against a mutated baseline whose spec paths no longer correspond.
5. **Historical origin:** Documented as workflow steps at AGENT_GUIDE creation (aa6dbfb, between 2026-05-07 and 2026-06-04); the required-output checklist (figma-09) independently demands confirmation of compliance. [documented]
6. **Mechanism vs principle:** mechanism: duplicate-then-redesign workflow plus a required end-of-pass attestation that originals were untouched; principle: never mutate the reference copy; creative work happens on clones, and non-mutation is attested, not assumed; portability: high — branch-and-PR is the same idea; alternatives: file locking, automated diffing of baseline frames; non-applicability: tools with real version control where the baseline is recoverable at zero cost.
7. **Activation model:** trigger-activated — trigger/condition: starting a Figma design pass.
8. **Conflicts:** none

### RULE figma-09: A design pass must return a fixed six-part output package
1. **Rule as written:** [paraphrase] every design pass returns: visual-direction summary; PNG of the redesigned duplicate; `patch_operations_v1` payload anchored to original spec paths; separate list of contract-unrepresentable requests; confirmation baseline frames are untouched; tool-limit issues encountered — docs/figma/AGENT_GUIDE.md § Required Agent Output (items 1–6).
2. **Source class:** primary
3. **Invariant protected:** Every design pass yields human-reviewable (PNG), machine-appliable (patch), gap-explicit (unrepresented list), and operationally-informative (limits) artifacts; nothing arrives as free-form output.
4. **Failure prevented:** Unreviewable design output; silent baseline mutation; contract gaps and tool constraints discovered by one agent but lost to the next.
5. **Historical origin:** Documented at AGENT_GUIDE creation (aa6dbfb, bracketed 2026-05-07–2026-06-04); output shape matches the surviving phase-6 artifacts (PNG + patch JSON + report per pass in docs/figma/exports/). [documented]
6. **Mechanism vs principle:** mechanism: numbered checklist in the operating guide, mirrored by the dated per-pass reports in exports/; principle: specialist work products are contractually shaped — define the deliverable bundle so review, application, gap-tracking, and ops feedback each have a guaranteed input; portability: high; alternatives: PR templates, structured output schemas; non-applicability: interactive pairing sessions where the human sees every step live.
7. **Activation model:** trigger-activated — trigger/condition: completing a Figma design pass.
8. **Conflicts:** none

### RULE figma-10: Review gate — external design output is never applied directly
1. **Rule as written:** "Do not apply Figma output directly to PromptHelper." followed by a five-step gate: validate patch → reject protected-semantics changes → human visual approval from PNG → preview via apply-to-`--out` → manual React/Tailwind sync "unless a deterministic mapper exists" — docs/figma/AGENT_GUIDE.md § Review Gate.
2. **Source class:** primary
3. **Invariant protected:** Only validated, human-approved, previewed patches ever change the canonical spec; spec-to-implementation sync remains an intentional act. The apply helpers are structurally pure ("They do not write figma-design-spec.json, call Figma, or update React/Tailwind implementation files" — README § Patch Apply), so the gate cannot be bypassed by tooling.
4. **Failure prevented:** Automated propagation of semantically corrupt or visually unapproved external edits into the canonical contract and then into code.
5. **Historical origin:** The gated pathway was exercised in commit 42b5c0d "Sync Figma design spec from approved patch" (2026-05-07), after validation was locked 2026-05-06 (19c9690). [documented]
6. **Mechanism vs principle:** mechanism: pure validate/apply helpers plus CLI wrappers (`figma-validate-patch-export.mjs`, `figma-apply-patch-export.mjs --out`, both verified to exist) that write to stdout/`--out`, never in place; principle: inbound changes from a lower-trust system pass a machine validity check, a human judgment check, and a preview stage before touching canon — and the tools are built so the safe path is the only path; portability: high; alternatives: CI-gated PRs, staging environments; non-applicability: when the external editor is inside the same trust boundary as the repo.
7. **Activation model:** trigger-activated — trigger/condition: a Figma patch export arrives for review.
8. **Conflicts:** none

### RULE figma-11: Requests that exceed the contract are mocked visually and listed as unrepresented — never silently forced in
1. **Rule as written:** "When a design request does not fit the current contract, the agent should still mock it visually, but list it separately as an unrepresented design request." — docs/figma/AGENT_GUIDE.md § Known Contract Gaps; the guide then maintains enumerated gap lists (JSON Blend v4 gaps, master-interface gaps).
2. **Source class:** primary
3. **Invariant protected:** Contract expansion is always an intentional, reviewed act; the boundary of what the contract can express is explicitly documented as a maintained gap list rather than discovered by breakage.
4. **Failure prevented:** Agents inventing ad hoc spec fields to force-fit a request; design intent silently dropped because it could not be encoded.
5. **Historical origin:** Gap list attributed in-text to "early JSON Blend v4 run-detail testing"; corroborated by tracked jsonblend_v4_run_detail_*.png exports and commit 7008889 "Add Figma run detail design exports". [corroborated]
6. **Mechanism vs principle:** mechanism: a "Known Contract Gaps" section in the living guide, fed by the required-output unrepresented-requests list (figma-09 item 4); principle: when reality exceeds the schema, capture the excess as explicit debt beside the schema instead of stretching the schema ad hoc; portability: high; alternatives: issue trackers, TODO annotations in the schema; non-applicability: schemaless or free-form artifacts.
7. **Activation model:** trigger-activated — trigger/condition: a design request that the current contract cannot represent.
8. **Conflicts:** none

### RULE figma-12: Map entries carry a status lifecycle; promotion to active requires an audited, reviewed commit
1. **Rule as written:** "Deferred entries in the map are orientation only until promoted by a reviewed commit." — docs/figma/README.md § Local Code Map; "do not map it as a stable component until it is intentionally exported or componentized" — figma-code-map.json (`master.run_thumbnail` rationale); "not part of the Phase 7 active JSON code-map set because that map was audited against the master-interface frame before the top-chrome rename" — figma-code-map.md § Active Mappings.
2. **Source class:** primary
3. **Invariant protected:** Every `status: active` mapping points at a deliberately exported, audited source boundary; candidates that map to local helpers stay `deferred` with the blocking condition recorded. Even a known-correct entry (`master.top_chrome`) stays out of the active set because it postdates the audit.
4. **Failure prevented:** Agents building design-to-code scope on unstable internal helpers whose refactor would silently break the map; unaudited entries acquiring the authority of audited ones.
5. **Historical origin:** Phase 7A/7B audits, 7D readback, 7E expansion — all dated 2026-06-04 in docs/figma/exports/, referenced from the map's `source` block; enforced by web/lib/__tests__/figma-code-map.test.ts, which hardcodes the expected active set and asserts each active sourcePath appears in the Phase 7A audit text (verified). [documented]
6. **Mechanism vs principle:** mechanism: per-entry `status`/`priority` fields, rationale strings naming the blocking condition, and tests that pin the active set; principle: inventories distinguish proven entries from candidates, and promotion is an audited event, not an edit; portability: high; alternatives: separate candidate files, review labels; non-applicability: low-stakes maps where a wrong entry costs a minute.
7. **Activation model:** trigger-activated — trigger/condition: a deferred candidate's source becomes an exported component boundary and a reviewed commit (with test update) promotes it.
8. **Conflicts:** none

### RULE figma-13: Excluded anchors are recorded with reasons; figma-only labels generate no code scope
1. **Rule as written:** "Do not create design-to-code scope from `figma-only-label` nodes such as `Single Jobs`, `Batch Jobs`, or `Utility`." — docs/figma/README.md § Local Code Map; figma-code-map.json `excludedStableIds` records each exclusion with a `reason`.
2. **Source class:** primary
3. **Invariant protected:** The map distinguishes semantic anchors from decorative canvas labels, and negative decisions are as durable and discoverable as positive ones.
4. **Failure prevented:** Future agents re-litigating exclusions or inventing implementation targets for pure-presentation nodes; wasted audit passes over already-rejected candidates.
5. **Historical origin:** Phase 7C pivot output explicitly lists "explicitly excluded `figma-only-label` nodes" (dated 2026-06-04). [documented]
6. **Mechanism vs principle:** mechanism: an `excludedStableIds` array with per-entry reasons inside the machine artifact; principle: record decisions-not-to-do with the same durability as decisions-to-do, at the point of lookup; portability: high; alternatives: ADRs, tombstone comments; non-applicability: when exclusions are obvious from structure alone.
7. **Activation model:** trigger-activated — trigger/condition: an agent considering a new mapping for a canvas node.
8. **Conflicts:** none

### RULE figma-14: Keep the critical bridge repo-local; plan-gated external features are optional, with reconciliation on adoption
1. **Rule as written:** "Native Figma Code Connect is optional... agents should not depend on it for normal PromptHelper Figma work." — docs/figma/README.md § Local Code Map; "If native Code Connect becomes available, use this local JSON as the input checklist... Then read the native mappings back from Figma and compare them to this file." — figma-code-map.md § Native Code Connect Later; JSON `nativeCodeConnect.status: "deferred-plan-gated"`.
2. **Source class:** primary
3. **Invariant protected:** The design-to-code bridge works under the entitlements the project actually has; if the native feature is ever adopted, the local record stays authoritative and the native copy is verified against it (readback-and-compare).
4. **Failure prevented:** Workflow blocked on a paid feature the account lacks; and, later, silent divergence between native mappings and the repo's audited map.
5. **Historical origin:** Phase 7C access check, dated 2026-06-04: readback attempt returned that Code Connect requires a Developer seat on an Organization/Enterprise plan; the pivot doc records the decision (docs/figma/exports/phase7c_local_code_mapping_pivot_2026_06_04.md). [documented]
6. **Mechanism vs principle:** mechanism: repo-owned "Code Connect-lite" JSON with a `nativeCodeConnect` block recording the entitlement finding and non-dependency; principle: own critical integration state locally when the vendor mechanism is entitlement-gated; treat vendor adoption as sync-from-local plus verification, never as replacement; portability: high; alternatives: paying for the entitlement, vendor-neutral standards; non-applicability: when the vendor feature is free, universally available, and authoritative by design.
7. **Activation model:** risk-scale-dependent — condition: a needed capability sits behind an external plan/entitlement the project lacks or cannot rely on; the readback-compare clause triggers if the entitlement is ever obtained.
8. **Conflicts:** none

### RULE figma-15: Machine-verify the map after every change — files must exist, active set must match audits
1. **Rule as written:** "Run the focused tests after changing this map" — docs/figma/figma-code-map.md § Validation; web/lib/__tests__/figma-code-map.test.ts (verified) asserts every mapping `sourcePath`/`modelSources` and every referenced audit doc exists on disk, active mappings equal a pinned ID list, and each active sourcePath appears in the Phase 7A audit text.
2. **Source class:** both — primary (code-map md + test implementation); the change-trigger row "Figma semantic contract or React/Figma boundary → ... focused validation tests" also appears in UPKEEP_ATLAS.md (secondary, 2026-07-12 synthesis).
3. **Invariant protected:** The map cannot drift from the filesystem (dangling paths after refactors) or from its audit provenance (stealth promotions) without a failing test.
4. **Failure prevented:** A refactor moving `MasterWorkSurface.tsx` leaving the map pointing at nothing; an agent flipping a status to `active` without the audited-promotion ceremony.
5. **Historical origin:** Map and tests landed together (eb9adc4 "Add local Figma code map", 34dc5dc "Expand local Figma code map", both 2026-06-04). [documented]
6. **Mechanism vs principle:** mechanism: existence checks plus pinned expected-state assertions in the ordinary test suite; principle: documentation that makes checkable claims about code gets tests, so doc drift fails CI like code drift does; portability: high — any path-bearing inventory can be existence-tested; alternatives: link checkers, generated-from-source maps; non-applicability: prose docs making no machine-checkable claims.
7. **Activation model:** trigger-activated — trigger/condition: editing figma-code-map.json (and continuously whenever the test suite runs).
8. **Conflicts:** none

### RULE figma-16: Machine-readable artifacts travel with a named human guide (JSON+markdown pairing)
1. **Rule as written:** [paraphrase] the directory pairs each machine artifact with its escort: "`figma-code-map.json`: repo-local mapping...; `figma-code-map.md`: human guide for the local code map" and the spec JSON with README + AGENT_GUIDE — docs/figma/README.md § Files.
2. **Source class:** primary
3. **Invariant protected:** Humans and agents can learn an artifact's intent, authority limits, and maintenance procedure without reverse-engineering the JSON; the JSON stays clean for parsers. Notably belt-and-suspenders: the key doctrine is also duplicated *into* the JSON (`purpose`, `mappingPolicy`, `nativeCodeConnect.note`) so policy travels with the data even when the markdown is not loaded.
4. **Failure prevented:** Machine files accumulating prose that breaks tooling, or agents consuming machine data with no usage doctrine and misapplying it.
5. **Historical origin:** Both pairs created in dated commits (spec+README from 2026-05-06; map JSON+md together in eb9adc4, 2026-06-04). [corroborated]
6. **Mechanism vs principle:** mechanism: sibling .md per .json, plus embedded policy fields inside the JSON; principle: every machine-readable contract ships with a human-readable operating manual, and the most safety-critical doctrine is embedded in the artifact itself; portability: high; alternatives: JSON `$comment`/description fields alone, schema documentation generators; non-applicability: self-describing trivial artifacts.
7. **Activation model:** always-active
8. **Conflicts:** none

### RULE figma-17: Artifacts embed their own provenance — freshness stamp, source anchors, dated audit references
1. **Rule as written:** [paraphrase] figma-code-map.json carries `updatedAt: "2026-06-04"`, the canonical spec path, live Figma file/page/frame IDs, and paths to four dated phase-audit reports — figma-code-map.json § source; the spec carries `generatedAt` and a `sources` block naming the atlas, dataflow index, and nine UI code anchors with roles.
2. **Source class:** primary
3. **Invariant protected:** Any reader can date the artifact and trace each claim to the audit or source file that justified it; the audit dating even resolves apparent inconsistencies (the top_chrome omission is explainable precisely because the map records what frame state it was audited against).
4. **Failure prevented:** Unverifiable mappings; inability to tell whether a map predates a rename or refactor; provenance debates settled by memory instead of records.
5. **Historical origin:** `updatedAt` matches the map's last commit date (2026-06-04, verified via git log); audit-report paths verified to exist in docs/figma/exports/. [documented]
6. **Mechanism vs principle:** mechanism: `updatedAt`/`generatedAt` stamps, `source`/`sources` blocks with roles, dated immutable report files under exports/; principle: maintained artifacts declare when they were true and what evidence made them true; portability: high; alternatives: relying on VCS metadata alone (weaker: invisible to consumers of the file content); non-applicability: generated artifacts rebuilt on every use.
7. **Activation model:** always-active
8. **Conflicts:** partial — the spec's own `generatedAt` (2026-05-06) was NOT updated across five later spec-modifying commits through 2026-06-04, so the practice is enforced on the map but lapsed on the spec (see figma-25).

### RULE figma-18: The operating guide is living — update it as external reality clarifies
1. **Rule as written:** "This is a living operating guide for agents... Update it as the workflow, Figma MCP limits, and tool capabilities become clearer." — docs/figma/AGENT_GUIDE.md (header).
2. **Source class:** primary
3. **Invariant protected:** The guide tracks actually-observed tool behavior, quotas, and workflow shape rather than fossilizing first impressions; each agent session can improve the next one's starting knowledge.
4. **Failure prevented:** Agents operating on stale limits and tool lists; the same constraints rediscovered at full cost every session.
5. **Historical origin:** Self-declaration present from the guide's framing; the guide demonstrably absorbed later learning (Phase 7C plan-gating result, React bridge foundations, compact-appearance split — all reflected in current text, matching dated commits f708b4b, 5ad0d4e). [corroborated]
6. **Mechanism vs principle:** mechanism: a self-labeling "living document" clause plus a required-output item (figma-09 item 6) that harvests tool-limit observations each pass; principle: operational guides for volatile environments declare themselves living and build an intake channel for new observations; portability: high; alternatives: changelogs, per-session postmortems feeding a wiki; non-applicability: stable environments where the described system does not move.
7. **Activation model:** trigger-activated — trigger/condition: a session yields new knowledge about workflow, MCP limits, or tool capabilities.
8. **Conflicts:** none

### RULE figma-19: Facts owned by external parties are re-verified at use time, not trusted from the repo docs
1. **Rule as written:** "Tool names and quotas are external to PromptHelper, so verify them in the active Figma MCP/tool docs before a large session." — docs/figma/AGENT_GUIDE.md § Useful Figma Tool Families; also "Known working limits can vary by Figma plan and may change." (§ Figma MCP Call Budget).
2. **Source class:** primary
3. **Invariant protected:** The repo's documentation marks which of its claims it does NOT own; agents treat externally-owned facts (tool names, quotas, plan features) as hints to re-verify, never as authority.
4. **Failure prevented:** Burning a session on tools or quotas that changed upstream; the repo docs acquiring false authority over facts they cannot keep fresh.
5. **Historical origin:** Hedging language present throughout the tool/budget sections; likely a lesson from plan-tier volatility (free-tier failure, plan-gated Code Connect), but no dated incident ties to this exact clause. [inferred]
6. **Mechanism vs principle:** mechanism: inline disclaimers scoping the document's authority plus a verify-before-large-session instruction; principle: documentation declares the ownership boundary of its facts — externally-owned facts get "verify at source" pointers instead of assertions; portability: high; alternatives: expiring freshness stamps on external-fact sections, automated upstream checks; non-applicability: facts the repo itself owns and tests.
7. **Activation model:** trigger-activated — trigger/condition: before a large Figma session or before relying on a specific external tool capability.
8. **Conflicts:** none

### RULE figma-20: Metered external calls are spent frugally and rate-limit hits are surfaced, not absorbed
1. **Rule as written:** "Use calls sparingly: Do not inspect the whole file repeatedly... Reuse known node IDs from prior reports. Batch reads when possible. Stop and report if rate limits appear." — docs/figma/AGENT_GUIDE.md § Figma MCP Call Budget (bullets collapsed; also lists the operations that commonly consume budget).
2. **Source class:** primary
3. **Invariant protected:** Scarce external API budget is preserved for the targeted task; prior sessions' outputs (known node IDs in reports) are reused as cache; quota exhaustion becomes a report, not silent degradation.
4. **Failure prevented:** Exhausting per-day/per-minute quotas on exploration, leaving no budget for the actual design pass; agents thrashing against rate limits invisibly.
5. **Historical origin:** The guide narrates the experience directly ("The free tier was too restrictive for this loop, with only a handful of MCP operations available per day"; "The upgraded working target is 15 read calls per minute"), but the narrative is undated and no phase report repeats it (grep across exports/*.md found no rate-limit text). [inferred]
6. **Mechanism vs principle:** mechanism: a call-budget section naming expensive operations, frugality tactics, and a stop-and-report rule; principle: when an agent's tooling is metered, the operating guide encodes a spending policy, a cache-reuse habit, and an escalation path for exhaustion; portability: high — any rate-limited API agent workflow; alternatives: client-side rate limiters, budget counters in harness; non-applicability: unmetered local tooling.
7. **Activation model:** trigger-activated — trigger/condition: any session using the metered Figma MCP tools; the stop-and-report clause fires when rate limits appear.
8. **Conflicts:** none

### RULE figma-21: Forward-anchor discipline — superseded screens are frozen baselines, not growth surfaces
1. **Rule as written:** "The legacy `screen.workflow_builder`, `screen.runs_index`, and `screen.run_detail` entries remain useful semantic baselines. Do not expand them into large variant families unless the master interface contract needs a specific baseline anchor." — docs/figma/README.md § Master Interface Contract; mirrored in AGENT_GUIDE workflow step 4 and spec `implementationNotes` (final bullet).
2. **Source class:** primary
3. **Invariant protected:** New design effort concentrates on the current product shape (`screen.master_interface`); superseded anchors stay small, stable, and available as reference points rather than accreting variants.
4. **Failure prevented:** Contract complexity and design effort accumulating around obsolete screens; ambiguity about which screen represents the product's forward direction.
5. **Historical origin:** Commit 00667df "Add Figma master interface contract" (2026-05-09) promoted the master interface "without replacing the existing... reference screens" (README); spec implementationNotes preserve the succession narrative (first pass targeted workflow_builder/run_detail; forward work targets master_interface). [documented]
6. **Mechanism vs principle:** mechanism: explicit demotion language ("baseline references rather than variant families to expand by default") in all three prose surfaces plus retained legacy entries in the spec; principle: when a successor artifact exists, demote predecessors explicitly to read-only baselines instead of deleting them or letting them keep growing; portability: high; alternatives: archiving legacy entries, versioned spec branches; non-applicability: before any successor exists.
7. **Activation model:** phase-dependent — condition: a successor contract anchor exists (post-2026-05-09 for this repo); before that, the rule has no object.
8. **Conflicts:** none

### RULE figma-22: Deliberate freezes are marked in-text — design passes do not make product decisions
1. **Rule as written:** "The mode taxonomy is intentionally left as Single Jobs / Batch Jobs / Utility until product work explicitly changes it." — docs/figma/AGENT_GUIDE.md § Known Contract Gaps (master-interface gaps); README § Master Interface Contract: "preserves the current... taxonomy for now."
2. **Source class:** primary
3. **Invariant protected:** Elements that look improvable but are frozen pending a product decision are labeled as such, so agents neither "fix" them unilaterally nor mistake the freeze for oversight.
4. **Failure prevented:** A design pass renaming or restructuring the mode taxonomy as a styling improvement, thereby making an unowned product decision through the design channel.
5. **Historical origin:** unknown — the intent marker exists in both files, but no dated record explains when or why the taxonomy question was deferred. [unknown]
6. **Mechanism vs principle:** mechanism: "intentionally left... until product work explicitly changes it" clauses at the point of temptation; principle: mark deliberate non-changes with their release condition, so absence of change reads as decision, not neglect — and route the change to its owning discipline; portability: high; alternatives: linked product-decision tickets, DECISIONS.md entries; non-applicability: artifacts wholly owned by the discipline doing the editing.
7. **Activation model:** trigger-activated — trigger/condition: the freeze releases only when explicit product work changes the taxonomy; until then agents leave it unchanged.
8. **Conflicts:** none

### RULE figma-23: Track real example payloads once the pipeline produces one worth preserving
1. **Rule as written:** "No example export files are tracked yet. Add examples once the Figma importer/exporter has produced a real patch payload worth preserving." — docs/figma/README.md § Examples.
2. **Source class:** primary
3. **Invariant protected:** Example artifacts in the repo are real pipeline outputs, never hand-written approximations; the docs admit the absence rather than fabricating.
4. **Failure prevented:** Synthetic examples drifting from what the tooling actually emits; consumers coding against invented payload shapes.
5. **Historical origin:** unknown — stub present in README; not traced to a specific commit. [unknown]
6. **Mechanism vs principle:** mechanism: an explicit empty-state stub naming its own fill trigger; principle: placeholder sections state the condition under which they get content, and examples must be genuine artifacts; portability: high; alternatives: golden-file tests that double as examples; non-applicability: none significant.
7. **Activation model:** trigger-activated — trigger/condition: the importer/exporter produces its first real patch payload worth preserving.
8. **Conflicts:** apparent conflict with reality: docs/figma/exports/phase6_refined_current_contract_patch_2026_06_04.json IS a tracked, real patch payload (from the phase-6 refined pass, applied via the review gate), yet README § Examples still says none are tracked. Either "examples" means a curated location distinct from dated phase exports, or the section is stale. README is the fresher authority on intent; the exports dir is fresher evidence of fact.

**Git flag:** Did the phase-6 refined-contract patch export (commit 7f2bf8d, 2026-06-04) satisfy the README § Examples trigger, and was README deliberately left saying "No example export files are tracked yet" (e.g., because dated phase exports are considered provenance, not examples), or is the section stale?

### RULE figma-24: Figma contract or React/Figma boundary changes trigger coordinated review of spec, code map, guide, and tests
1. **Rule as written:** "Figma semantic contract or React/Figma boundary → Figma spec, code map, agent guide, and focused validation tests" — UPKEEP_ATLAS.md § Change Trigger Matrix; also "Maps must be updated as a coordinated set when their relationships change." (§ Maintained maps and inventories).
2. **Source class:** secondary — the four-artifact coordinated trigger appears only in UPKEEP_ATLAS.md (untracked, created 2026-07-12; recent-synthesis-only). Narrower primary correlates exist: figma-code-map.md orders tests after map changes (figma-15) and AGENT_GUIDE self-updates (figma-18), but no primary source states the full coordinated set.
3. **Invariant protected:** The four coupled artifacts (spec, map, guide, tests) move together when the semantic contract or the React boundary moves; "review" means recording why each was or was not updated.
4. **Failure prevented:** A boundary refactor updating the code and tests but leaving the map or guide describing the old boundary — partial-update drift across the artifact set.
5. **Historical origin:** Stated 2026-07-12 in the untracked synthesis layer; the atlas itself admits "repository-wide triggers have not consistently covered... Figma contract/code-map upkeep" (§ Ownership coverage), i.e., this rule codifies a previously implicit or missing practice. [documented as of 2026-07-12; prior practice explicitly described as inconsistent]
6. **Mechanism vs principle:** mechanism: a change-trigger matrix row routing change types to artifact sets, with "review" defined as decide-and-record; principle: coupled artifacts get an explicit co-update trigger keyed to change type, and non-updates are recorded decisions; portability: high; alternatives: CI checks that flag map/spec divergence, CODEOWNERS-style routing; non-applicability: single-artifact systems.
7. **Activation model:** trigger-activated — trigger/condition: a change to the Figma semantic contract or a React/Figma boundary.
8. **Conflicts:** none — but must remain flaggable as recent-synthesis-only per charter.

### RULE figma-25: Spec-embedded lifecycle metadata (status, generatedAt, open questions) — present but unmaintained
1. **Rule as written:** [paraphrase] the spec carries `status: "draft"`, `generatedAt: "2026-05-06T00:00:00-05:00"`, and an `openQuestionsForFigmaImporter` array of three questions — figma-design-spec.json (top level).
2. **Source class:** primary
3. **Invariant protected:** (as designed) readers can judge the spec's maturity, generation date, and unresolved design questions from the artifact itself.
4. **Failure prevented:** (if maintained) consumers misjudging spec maturity or freshness; open design questions being forgotten.
5. **Historical origin:** Fields present since the spec was tracked (39ad886, 2026-05-06); `generatedAt` unchanged across five later spec-modifying commits through 2026-06-04 (verified via git log); open question 3 ("What export shape should edited Figma nodes use... full JSON tree, patch operations, or node-level annotations?") was answered by the `exportContract` (`patch_operations_v1`, added fdc7b22, 2026-05-06) yet remains listed; `status` stays "draft" while README calls the spec "canonical." [documented staleness; original intent unknown]
6. **Mechanism vs principle:** mechanism: top-level lifecycle fields in the JSON; principle: embedded lifecycle metadata is only worth carrying if some trigger maintains it — unmaintained stamps are worse than none because they assert false freshness; portability: medium — the fields are portable, but the observed lesson is the maintenance requirement; alternatives: derive dates from VCS, move open questions to a maintained gap list (the guide's Known Contract Gaps section, figma-11, is the same idea done well); non-applicability: regenerated artifacts where stamps are rewritten by tooling.
7. **Activation model:** possibly-unnecessary — two of three fields show no maintenance since creation while the artifact changed materially; either the practice is vestigial here or the stamps now actively mislead. (Contrast: the sibling code map's `updatedAt` IS accurate.)
8. **Conflicts:** conflicts with the freshness practice the same directory otherwise exemplifies (figma-17: code map `updatedAt` accurate, audits dated) and with README's designation of the spec as canonical while `status` says draft.

**Git flag:** Was `generatedAt`/`status: "draft"`/`openQuestionsForFigmaImporter` deliberately frozen as a record of the original generation event (with exportContract answering Q3 left in place as history), or is this drift — i.e., did any commit between fdc7b22 (2026-05-06) and f708b4b (2026-06-04) discuss pruning the answered open question or promoting the spec out of draft?

---

## Cluster observations

**Structural patterns.** The cluster is a three-layer contract stack with unusually explicit authority engineering: (1) a canonical machine spec whose protection rules are embedded in itself (`validation`, `exportContract`, per-node `editPolicy`) AND restated in prose AND enforced in code (`validateFigmaPatchOperations`) AND tested; (2) a locator map (code map) with an explicit charter including negative scope (`doNotUseFor`, `excludedStableIds`) so location never implies permission; (3) a living operating guide that owns the volatile stuff (tool limits, workflow steps, gaps). The triple redundancy of the protected-fields list (JSON validation block, exportContract prefixes, README prose) is deliberate belt-and-suspenders: policy travels with the data, the exchange format, and the human reader independently.

**JSON+markdown pairing.** Both machine artifacts have named human escorts, but the pairing is asymmetric by volatility: the code map's md explains provenance and promotion ceremony; the spec's escorts (README + AGENT_GUIDE) split by audience — README for contract consumers, AGENT_GUIDE for design-pass operators. Doctrine considered safety-critical is duplicated into the JSON itself (`purpose`, `mappingPolicy`, `nativeCodeConnect.note`), so an agent that loads only the machine file still receives the policy.

**Freshness practices.** Mixed. The code map is the exemplar: accurate `updatedAt` (matches last commit, verified), `source` block citing four dated audit reports, tests that pin the active set to the audits. The exports/ directory is a dated immutable provenance archive (phase reports 6–7F, all date-suffixed, 2026-06-04). The spec is the counterexample: `generatedAt` frozen at 2026-05-06 across five later modifying commits, `status: "draft"` despite canonical use, and an answered open question still listed (see figma-25). One cluster, both the best and the weakest freshness behavior in the same directory — useful evidence that stamps without an update trigger decay even in a disciplined system.

**Verify-against-reality mechanisms.** Strongest in the repo-typical sense: the code-map test performs filesystem existence checks on every mapped path and cross-checks active mappings against the audit documents' text. The guide also points outward: externally-owned facts (tool names, quotas) carry verify-at-source disclaimers rather than assertions.

**Historical shape (from dated commits).** The system was built contract-first in one burst (2026-05-06: track spec, lock validation, define import plan, define patch export, add apply helpers), exercised through the gate the next day (2026-05-07 "Sync Figma design spec from approved patch"), extended with the master-interface contract (2026-05-09), then hardened in the Phase 6–7 campaign (2026-06-03/04: pilot passes, audits, plan-gate discovery, local-map pivot, expansion, readback validation, final state). The Phase 7C entitlement discovery producing a same-day local-first pivot with dated rationale is a model instance of "document the constraint, pivot, and record why."

**Anomalies.**
- README § Examples claims no example exports are tracked while exports/ contains a real applied patch payload (figma-23 flag).
- Spec lifecycle metadata unmaintained (figma-25 flag).
- `master.top_chrome` is documented as canonical in README/AGENT_GUIDE and mapped in prose (Header.tsx) but deliberately absent from the JSON active set because it postdates the Phase 7 audit — an apparent inconsistency that the md preemptively explains. This is discipline, not drift, and is itself evidence for the audited-promotion rule (figma-12).
- `componentMapping` (import-plan field name) is fed from spec field `figmaMapping` (6 componentLibrary entries) — a naming translation across the boundary; the mechanism is real (verified in figma-design-contract.ts), not aspirational, but grep for "componentMapping" in the spec finds nothing, which could mislead a future maintainer.
- Secondary-layer coverage of this cluster is thin and recent: one AGENTS.md routing row, a few UPKEEP_ATLAS entries, and a file table in the upkeep report — and the atlas itself admits Figma upkeep "has historically relied on... local procedures." The cluster's discipline is overwhelmingly primary-source, which strengthens its evidentiary value.

**Candidate do-not-generalize items.**
- The specific protected-field list (`apiRef`, `actionId`, `dataBindings`, ...) and patchable-prefix syntax are domain-specific; only the enumerate-and-enforce pattern generalizes.
- The MCP numeric budget ("15 read calls per minute", free-tier anecdote) is vendor- and plan-specific ephemera; the guide itself says so. Generalize the frugality/verify-at-source pattern, never the numbers.
- The four-column master-interface layout, mode taxonomy, and screen inventory are product shape, not upkeep philosophy.
- `patch_operations_v1` as a format is local; the projection-out/patch-in exchange principle is what carries.
- The Phase 6/7 naming convention (phase7a...) is a campaign artifact; the generalizable part is dated immutable audit reports referenced from the artifacts they justify.
