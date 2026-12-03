---
type: Design
title: Skill Contract System
description: >
  How gybis skills declare their contract (kind, interaction, loop role, blocks)
  and how internal/gybis-skill-contract-check mechanically enforces it.
status: open
related: mementum/memories/skill-contract-checker-rationale.md, mementum/memories/contract-taxonomy-restraint.md, mementum/memories/interaction-mode-taxonomy.md, mementum/memories/mode-naming-conventions.md, mementum/memories/check-boundary-verifier-exception.md
---

# Skill Contract System

## Principle

Build the enforcement mechanism before the taxonomy it polices. A field with no
checker is unenforceable debt — drift is silent until a manual audit finds it.
Promote a value to a field and add its check in the same change.

Declare only what is enforced:

- `kind` earns a field — the only dimension invisible from the body.
- `mutates`, `verifier`, and read/write authority are *derived* from
  `tool_guard` / `_verify` / `_boundaries`; declaring them would create a second
  source of truth that can disagree with the first.
- `layer` is not a field — the skill name already encodes it.

## Declaration vocabulary

| Axis          | Values                                                                      | Where            |
| ------------- | --------------------------------------------------------------------------- | ---------------- |
| `kind`        | `domain` \| `memory` \| `help`                                              | frontmatter      |
| `interaction` | `autonomous` \| `interactive`                                               | purpose block    |
| `output_mode` | `response_only` \| `prompted_file_only` \| `default_file_only`              | describe/explain |
| `_loop_role`  | `loop_entry` \| `gather_context` \| `take_action` \| `verify` \| `maintain` | looping skills   |

Retired interaction tokens: `ai`, `auto`, `mixed`, `auto_polish`, `supervised`.

## The checker

`internal/gybis-skill-contract-check` verifies, per skill:

- declared `kind` against the name-derived class
- required header fields per kind (`purpose`, `input`, `output`, `interaction`,
  `gate` for domain)
- `interaction` ∈ canonical set, and any mode gate admits no forbidden mode
- nested public children allow model invocation; other public skills require
  explicit invocation, and internal skills remain model-invocable
- `_loop_role` ∈ canonical roles, with the loops reference read
- every weeder verifies each artifact it writes
- create-only skills carry an absence guard (`¬∃` or `∅`)
- a reference preflight implies an actual reference read
- boundary blocks present — `_boundary` for describe/explain, otherwise
  `_boundaries` + `_regression_contract`
- absence spelling is `¬∃`/`∅`, never verbal `exists`

The checker maintains an explicit list of model-invocable public children.
Update it when a real nested invocation is added or removed; a suggested
handoff alone is not an invocation. The checker is itself a skill contract,
not independent runtime enforcement.

## Check vs act

`check` normally diagnoses; `refine`/`tend`/`weed` act. `spec-check` may repair
autonomously only because a deterministic external oracle (`gybis-allium-gate`)
must pass before COMPLETE. For every check skill, apply deterministic repairs
automatically, prepare bounded semantic repairs for approval, re-run the owning
check, and do not inspect nearby domains. `req-check` keeps semantic repairs
within one approved repair plan and one explicit approval. It may also apply
deterministic repairs automatically. `arch-check` and `vocab-check` apply
deterministic repairs within their own artifact and require approval for
semantic repairs.
