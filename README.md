# Upkeep Philosophy

Upkeep Philosophy is a five-file, agent-oriented framework for keeping project knowledge accurate, owned, discoverable, and proportionate to the failures it prevents.

This README is a human runbook, not policy and not a sixth corpus file. The authority order is explicit: the five files under [`portable/`](portable/) own the framework's substance; [ADOPTION_KICKOFF.md](ADOPTION_KICKOFF.md) owns only the distribution-side adoption procedure and remains subordinate to those files; this README is derived orientation and never governs. Follow that order if any wording appears to conflict.

## Quick Start

Keep this distribution repository separate from the project when practical. Start the agent from the target project's normal working root, give it readable access to this distribution, and point it to the canonical [Zero-Parameter Quick Start](ADOPTION_KICKOFF.md#zero-parameter-quick-start). That section contains the single copy-ready invocation and its safe defaults.

The agent will verify the source, resolve only safe defaults, determine the applicable entry from the target's transaction-start state, and return a first-pass dossier. Review the dossier before authorizing the exact next pass. Authorize certification separately only after its exact candidate state has been produced and reviewed.

If the target is not one unambiguous whole repository, use [Explicit Bindings And Overrides](ADOPTION_KICKOFF.md#explicit-bindings-and-overrides). Zero-parameter means zero required setup fields, not zero host decisions or approval gates.

If the source is on another machine, transfer at least `ADOPTION_KICKOFF.md` and the complete `portable/` directory. The full construction repository is not required. Preserve a distribution revision or exact file identities so the agent can record what it received.

## What Goes Where

| Distribution item | Purpose | Part of the adopted target corpus? |
|---|---|---|
| `ADOPTION_KICKOFF.md` | Adoption launcher | No |
| `portable/START.md` | Corpus entry and routing contract | Yes |
| `portable/PRINCIPLES.md` | Constitutional and condition-scoped conduct | Yes |
| `portable/STRUCTURES.md` | Conditional structure catalog | Yes |
| `portable/METABOLISM.md` | Rule birth, audit, retirement, and restraint | Yes |
| `portable/ADOPTION.md` | Greenfield and existing-project entry procedures | Yes |
| `README.md` | Human runbook | No |
| `_provenance/` | Construction and validation evidence | No |
| `kickoff-upkeep-philosophy.md` | Historical corpus-construction kickoff, not the adoption launcher | No |

Only the exact five portable files form the corpus candidate. The launcher, README, provenance, source history, and construction material remain distribution-side unless the target deliberately assigns one of them a separate maintained role. Host-specific scope, roles, thresholds, certification mapping, applicability state, records, and routes belong in the target's governed control boundaries—not in hand-edited portable source files. See the launcher's [Fixed Boundaries](ADOPTION_KICKOFF.md#fixed-boundaries).

If host mechanics place the launcher and source files inside the target temporarily, the agent must distinguish that source role from the adopted candidate. Portable files may remain only when the host deliberately designates their location as the candidate destination; distribution-only material remains outside the bootstrap set and is dispositioned before certification unless given a separate maintained role. Presence alone is not adoption.

## Entry A And Entry B In Plain Language

You do not need to choose an entry in the invocation. The launcher owns and records the decision under [Preflight And Entry Selection](ADOPTION_KICKOFF.md#preflight-and-entry-selection); [`portable/ADOPTION.md`](portable/ADOPTION.md#charter) owns the definitions. As orientation only:

- an empty scope with a build brief supplied only as the current external instruction normally points to Entry A;
- retained project material already in scope—including a saved specification, code, configuration, tests, or documentation—points to Entry B;
- current transaction authority and bootstrap material created by this transaction do not, by themselves, turn Entry A into Entry B.

Adding the corpus later never rewrites the transaction-start decision. Applicable external authority must be recorded and obeyed on either path.

## Common Ways To Use It

**New project plus build kickoff.** Give the same agent both sources if useful, but direct it to run the adoption launcher first. Review and authorize the exact adoption continuation before project writes race ahead of the entry decision. Once the applicable adoption gate permits ordinary work, continue with the project kickoff through the certified surviving entry route.

**Existing project.** Use the same quick start. Entry B begins with assessment of existing material and preservation of dirty or overlapping work, not a general cleanup. The dossier proposes any later repair, routing, or disposition pass for separate authorization. See [Entry Point B — Existing-Project Pass](ADOPTION_KICKOFF.md#entry-point-b--existing-project-pass).

**Already adopted or pending.** Do not start a parallel transaction. A certified same-scope adoption routes to the target's surviving entry and `START.md`; a pending adoption resumes its recorded source identity, baseline, entry, scope, approvals, and state. See [Preflight And Entry Selection](ADOPTION_KICKOFF.md#preflight-and-entry-selection).

**Ambiguous target, scope, authority, or overlapping work.** The agent may orient read-only, but it stops before dependent mutation and reports the missing binding or ownership evidence.

## Approval, Certification, And Daily Use

Copying creates a pending candidate, not adoption or certification. The quick start does not authorize source mutation, inherited-material repair, public-route changes, destructive disposition, certification, staging, commit, push, release, or publication. [Approval And Continuation Gate](ADOPTION_KICKOFF.md#approval-and-continuation-gate) owns the exact continuation rules.

After certified adoption, ordinary agents do not rerun the launcher. They use the target's surviving project entry when one exists; otherwise they use the certified fact-free landing adapter until first-owner cutover. From that entry route they follow `START.md`, the constitutional kernel, the target's current applicability relation, and only task-relevant active contracts. See [Launcher Exit](ADOPTION_KICKOFF.md#launcher-exit).

## Living Copy And Operating Cost

The distribution source normally remains read-only. The adopted five-file set is living policy: its currently certified revision stays authoritative while a complete successor candidate is reviewed and authorized through [`START.md` § Corpus Self-Maintenance](portable/START.md#corpus-self-maintenance). A later distribution revision never updates a target silently, and one portable file should not be overwritten as if that upgraded the set.

The corpus is Markdown, not a background service: it consumes no idle compute and does not independently schedule agents. Adoption front-loads a substantial reading and assessment cost, especially for existing projects. Ordinary agents should not load all five files; [`START.md` § Reading Order](portable/START.md#reading-order) routes them through the kernel and only the relevant active contracts.

Signals, audits, amendments, and certifications add work when their conditions arise. A catalog signal establishes eligibility, not automatic adoption: the accountable host role still needs a governing mandate or a favorable recorded protection-versus-full-upkeep comparison, an adopt/decline decision, and any separate activation cutover required by the chosen structure.

## Maintenance Of This Guide

This README is a living distribution guide maintained with `ADOPTION_KICKOFF.md`, but it remains non-authoritative. Recheck both whenever portable filenames, invocation defaults, entry selection, bootstrap boundaries, certification semantics, steady-state routes, or exact-set amendment behavior changes. Validate route and semantic parity before distributing a revised pair.
