# Phase 4 R4 Blind Origin-Residue And Portability Review

## Verdict

**FAIL** — 0 blockers, 4 majors, 1 minor. PASS requires zero blockers and zero majors.

## Reviewed fingerprint

| Portable file | Required SHA-256 | Pre-review | Post-review |
|---|---|---|---|
| `START.md` | `b7b26d1e976e4044dcf6c9391050dd06bd9c8bb7b5163c5e6deae2b86eae7765` | match | match |
| `PRINCIPLES.md` | `d6d816dc8f5869fa12be97457c19655a5f16ed68ef9baf1ed4deb5d5d04f23e5` | match | match |
| `STRUCTURES.md` | `83fdb1d5ce8ff799846e4171178d8a7184e4b57f1355e1414075ff9e927d30fc` | match | match |
| `METABOLISM.md` | `254e9d4a8cadfa3d77fb273650a3098f18f64d56cd914c63940ffc4c819fa730` | match | match |
| `ADOPTION.md` | `b71e69ee8a6a8ca894e5415eb8d304c3c14f615a77ea2eecba79919f6f690b7c` | match | match |

The complete fingerprint was verified before review and again after the adversarial scenario pass. No mismatch was observed.

## Scope attestation

This was a separate fresh blind review. I reread only `portable/START.md`, `portable/PRINCIPLES.md`, `portable/STRUCTURES.md`, `portable/METABOLISM.md`, and `portable/ADOPTION.md`. I did not read `.git`, `_provenance`, any prior report, or any other file. I did not inspect a software implementation or infer behavior from repository history. I changed no portable file or other project content; the only write was this new report.

## Portability scenarios exercised

1. **Solo volunteer association:** one paper binder, one bulletin-board discovery notice, no automation, no version control, self-review and dated signatures, with only occasional document changes.
2. **Small clinic with controlled paper forms:** human-executed SOPs, protected patient information, synthetic training specimens, wet signatures, and a locked master binder.
3. **Licensed physical operation:** original permits, inspection cards, and chain-of-custody forms must leave the host, receive an external authority's wet stamp or annotation, and return as the legally operative original.
4. **Distributed facilities team:** binders and posted copies at several sites, manual change logs, event-based audits, and no reliable timestamp for when an external fact first became stale.
5. **Manual workshop:** recurring procedures are fully human-executable and reproducible through controlled forms, supervision, and witnessed checks; no runnable software artifact exists or is wanted.

## Findings

### 1. Major — “The canonical artifact stays home” turns a digital exchange pattern into a mandatory invariant

**Portable citations.** `START.md § Charter → Assumed environment` says software repositories and automated harnesses “are supported implementations, not premises,” and unavailable mechanisms must yield to a host-appropriate implementation or an explicit gap. `PRINCIPLES.md § The Conduct Envelope → Artifact-Integrity Conduct` is in force whenever a canonical artifact round-trips through an external **or** lower-trust system. Its “No external copy becomes a shadow canonical source” rule then mandates: “The canonical artifact stays home; whatever travels is labeled derived,” before the later paragraph says only the listed projections/change-set mechanics are illustrative. `ADOPTION.md § Traps In Both Directions` separately warns against wholesale mechanism import.

**Concrete consequence.** In permit, inspection, notarization, laboratory chain-of-custody, and wet-signature workflows, the legally canonical original must physically travel to an external authority and return with the authoritative mark. A photocopy may be useful evidence but is not the artifact the authority will alter or recognize. Literal compliance either blocks the governing workflow, falsely labels the legal original “derived,” or causes the host to manufacture a shadow internal canon that conflicts with the external authority. Higher governing authority can override the corpus, but every such ordinary manual workflow begins with a material constitutional conflict.

**Concrete correction.** State the invariant as preservation of canonical identity, authority, custody, and a trustworthy pre-transfer reference—not physical residence. Permit authorized custody transfer of an original when the governing process requires it; require chain-of-custody, a permitted exact pre-transfer capture or other recoverable reference, validation of returned changes, and explicit acceptance before renewed reliance. Keep “canon stays home; projection out/change-set in” as one optional digital implementation.

### 2. Major — One-incident and two-incident structure thresholds bypass the corpus's own cost/consequence gate

**Portable citations.** `STRUCTURES.md § How Structures Earn Their Existence` says every structure needs evidence and consequence showing that expected protection exceeds upkeep, and warns that a structure is a standing liability. Yet `STRUCTURES.md § Maps And Inventories` makes one preventable wrong turn, one recurring migration class, or the same diagnosis twice an adoption signal; `§ Provenance And Decision Records` activates on the **first** rationale-loss pain. `ADOPTION.md § Entry Point A: Greenfield → What not to create yet` removes any further gate: once the owning threshold holds “even if it names one event—adopt.” By contrast, `METABOLISM.md § Rule Birth → B2` says one local incident normally earns an entry or trigger-scoped response rather than a blanket mandate, then expressly exempts structure signals from that safeguard.

**Concrete consequence.** In the solo paper-binder scenario, one person asking where a page is—or briefly revisiting a trivial choice—mandates a standing map or provenance structure with ownership, retrofit, audit-clock, validation, decay measurement, and retirement obligations even when a one-line label would fully prevent recurrence and the structure costs more than the incident. Because ADOPTION forbids a second proportionality test, the host cannot apply the corpus's general cost/benefit premise without disobeying the more specific signal.

**Concrete correction.** Make these incident counts candidate signals, not sufficient adoption signals. Require either a governing mandate, a declared consequence threshold, or a recorded scope-specific comparison showing expected protection exceeds full upkeep. Preserve fast response by routing a first low-consequence incident to the smallest local marker or seed-record entry; promote to the full structure only when recurrence, consequence, or demonstrated navigation/rationale cost earns it.

### 3. Major — Detection latency is labeled and consumed as measured decay

**Portable citations.** `STRUCTURES.md § How Structures Earn Their Existence → Measure your own decay` requires every audit to record “the time from creation—or from the last verified state—to the first stale fact found” and to calibrate cadence to “the decay you measure.” `METABOLISM.md § Rule Audit → A2` says “The first audit supplies decay data” and then requires cadence derived from measured decay. `ADOPTION.md § Entry Point B → Drift assessment`, step 6, can estimate time-to-first-stale-fact from subject change history only “where history allows.”

**Concrete consequence.** A manual binder verified twelve months ago may describe a rule that changed yesterday. Discovering it stale today produces an elapsed interval of twelve months under the mandated measure even though the actual decay time was one day; a fact that changed the day after verification produces the same observation. An audit that finds no stale fact supplies only a lower bound, not an observed decay event. A non-version-controlled host often lacks the subject change history needed to resolve the interval, so consuming detection time as decay can lengthen the next audit exactly where the evidence is weakest.

**Concrete correction.** Distinguish time-to-change, time-to-detection, and interval-censored bounds. Record the last-known-good time, earliest known invalidating event when available, detection time, and uncertainty. Treat a clean audit as a censored lower bound and an unknown change time as an interval, not a point measurement. Keep the conservative initial cadence until enough comparable events or governing risk evidence supports recalibration; permit event-triggered/manual assurance when no reliable decay estimate exists.

### 4. Major — The constitutional example rule has no safe synthetic-specimen branch

**Portable citations.** `PRINCIPLES.md § The Constitutional Kernel → 6. Observed beats authored; never fabricate evidence` requires example artifacts to be derived from observed reality, states that “tracked examples are genuine outputs, never hand-written approximations,” and says “Prefer honest absence over synthetic presence.” The same section later acknowledges that when no observed signal exists, authored content may be all there is and must be labeled authored. `PRINCIPLES.md § The Constitutional Kernel → 11` and the safety envelope make retention, privacy, security, and sensitive-content constraints governing, but do not define a privacy-safe authored example path.

**Concrete consequence.** A clinic or safeguarding organization that needs a filled training form cannot safely publish a genuine patient/client output, while omission makes the procedure harder to teach and verify. A clearly labeled fictional specimen is neither evidence nor a claim about an observed run, but the unconditional wording classifies it as forbidden synthetic presence or a hand-written approximation. The operator must choose between sensitive-data exposure, useful-example omission, or immediate constitutional amendment/override for an ordinary documentation need.

**Concrete correction.** Separate evidentiary examples from illustrative specimens. Keep the absolute ban on presenting authored content as observed evidence, but expressly allow purpose-built synthetic, anonymized, or composite specimens when authorized, conspicuously labeled, non-evidentiary, checked against the owning contract, and accompanied by their limitations. Require genuine captured outputs only where the artifact is represented as evidence of an actual pass and retention/privacy rules permit it.

### 5. Minor — A controlled manual SOP is forced into an “explicit reproducibility limitation” branch

**Portable citations.** `PRINCIPLES.md § The Conduct Envelope → Procedure Homes And Boundary Pre-Gates → One maintained home per recurring procedure` requires the owner to choose “one canonical runnable home where feasible, otherwise one maintained manual procedure with an explicit reproducibility limitation.” The grammar contrasts “runnable” with “manual,” although `START.md § Charter` says automated execution is not a premise and constitutional principle 2 recognizes supervision, signed authorization, physical controls, and manual certification as valid assurance.

**Concrete consequence.** A witnessed laboratory SOP, maintenance checklist, or controlled paper procedure can be fully runnable by its intended human actor and reproducible to its declared tolerance. The rule nevertheless directs a manual-only host either to claim a limitation that may not exist or to privilege an executable/automated representation it does not need.

**Concrete correction.** Define “runnable” as executable by the intended actor, human or machine. Require disclosure of actual reproducibility limits for either form, rather than making a limitation mandatory merely because the maintained procedure is manual.

## Counts

- Blocker: 0
- Major: 4
- Minor: 1

**Final result: FAIL.**
