Execution board: https://github.com/dlworrell/repo_templates/issues/13

Project log: https://github.com/dlworrell/repo_templates/discussions/14

# repo_templates: purpose, local work and delivery phases

**Current work gate: Phase 2 of 5 — Engineering foundation.**
Current phase is the first gate still requiring evidence. Implemented capabilities beyond that gate remain recorded in the source; this is not a percentage-of-code estimate or a new AES certification.

## Purpose and authority

Provides repeatable repository scaffolds, thin governance wiring and verified publication helpers.

Owner repository: [dlworrell/repo_templates](https://github.com/dlworrell/repo_templates). Catylist inventory class: **control-plane**. Repository code/specifications/ADRs remain authoritative; Wiki and Discussions are coordination views.
Purpose source: [README at the inspected revision](https://github.com/dlworrell/repo_templates/blob/3f26587d7f3f84df0c2a510cd2d1cae4c2d25af7/README.md), Git blob `e79ea9b5f92770fdc30088a57a652ac8a406deac`.

## Phase graph

```mermaid
flowchart LR
  P1["1. Purpose and scope"]
  P2["2. Engineering foundation"]
  P3["3. Bounded implementation"]
  P4["4. Verification and recovery"]
  P5["5. Release and operation"]
  P1 --> P2 --> P3 --> P4 --> P5
  classDef done fill:#d7f5dd,stroke:#257d3e
  class P1 done
  classDef active fill:#fff1b8,stroke:#9d6b00
  class P2 active
```

## Phase exit evidence

| Phase | Evidence needed to clear the gate | Current disposition |
|---|---|---|
| 1. Purpose and scope | Source-backed purpose, ownership, bounded scope and unresolved mission decisions recorded | Observed in the linked source |
| 2. Engineering foundation | Repository identity/manifest, adopted applicability, verified publication, useful CI and traceable local work | Open: reconcile the repository-specific gaps below |
| 3. Bounded implementation | One supported vertical slice and reproducible build/use contract | Retain existing implementations; reconcile the selected slice's evidence |
| 4. Verification and recovery | Functional/negative/security evidence, provenance and restore/rollback exercise | Open until exact-subject evidence is linked |
| 5. Release and operation | Owning release decision, supported limits and durable operating documentation | Not inferred from a passing build or this planning record |

## Next bounded work

- [ ] **1. Prepare one canonical root-manifest scaffold against the currently adopted fields; mark unresolved AES-003 fields explicitly.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **2. Regenerate one small C or documentation fixture and compare its files against the template deterministically.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

- [ ] **3. Document the signed-publisher version pin and exercise one signature/expected-head failure fixture.**

Planning slice: **30–60 minutes**. Acceptance: a reviewer can follow the resulting source change or retained evidence from its exact commit, reproduce the stated fixture/report, and see every remaining unknown. Split the slice if its implementation exceeds that allowance.

## Existing repository work

- [#5: Distribute AES-BLD-001 dual native-build templates](https://github.com/dlworrell/repo_templates/issues/5) — retain this issue and its acceptance criteria.
- [#1: P0 scaffold](https://github.com/dlworrell/repo_templates/issues/1) — retain this issue and its acceptance criteria.

## Coordination and updates

Use Issues for executable tasks and defects; use Discussions for purpose clarification, decisions under review and progress explanations; use the Wiki as the maintained navigation and evidence index. Link existing specifications and ADRs instead of copying competing normative text.
Update this record after a verified source change, not merely after a chat claim. Record the exact PR/merge, test or artifact, current phase and next work gate. Preserve human-owned priorities and historical source links.
Donovan reviews/approves from iOS. Agents produce verified commits and complete authorized merges. No desktop, Working Copy or second signing pass is a dependency for agent-created work.

PM method: the requested Dropbox Senior Project Manager prompt, applied to the repository's actual stack and source. Its website-specific framework examples are not imposed on these projects.
