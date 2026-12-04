# Practical Development Loop

This project develops incrementally through a specification-led version of test-driven development. The working sequence is:

**Requirements -> Vocabulary -> Architecture -> Specifications -> Tests -> Code**

Each layer constrains the layer below it. Code is the replaceable implementation detail; requirements, vocabulary, architecture, and behavioral specifications preserve the durable intent.

## 1. Observe the Need

Start with one concrete capability, defect, or unanswered design question. Keep the first slice small enough to describe with a few observable behaviors.

Before exploring broadly, recall the existing requirements, vocabulary, architecture, specifications, tests, and mementum records that may already govern the area.

## 2. Honor Requirements

Requirements are the top layer of the durability order (`req > vocab > arch > spec > tests > code`). If the repository has no `requirements/` directory yet, run `/gybis-req-distill` first to extract the initial requirement set from existing vocabulary, architecture, specifications, code, and tests. Otherwise, locate the requirement designators governing the capability (e.g., REQ-FN-002G), confirm their behavior is intended, and amend them with `/gybis-req-tend` before touching anything downstream. New durable behavior starts as a requirement change; implementation changes must remain subordinate to the approved requirements.

Do not let existing code or tests silently redefine behavioral truth. Use `/gybis-req-check` when the requirements inventory has drifted, and `/gybis-req-weed` when requirements and the layers below them no longer describe the same truth.

Every requirement recorded in `requirements/` is binding. A stage is not a lifecycle status for the requirement. It is a downstream artifact layer:

- vocabulary
- architecture
- specifications
- tests and implementation
- documentation

`/gybis-req-check` reports every requirement as `represented`, `no_change_needed`, `pending_stage`, or `uncovered` at each applicable ready stage. A missing or invalid stage is `pending_stage`; it does not defer or exclude the requirement. `uncovered` means a ready stage lacks a distinct effect that the requirement should have in that layer.

Vocabulary and requirements track together. `/gybis-req-propagate` may seed missing canonical terms, and `/gybis-vocab-tend` resolves terminology decisions. `/gybis-req-check` and `/gybis-req-weed` remain the follow-up tools for missing or conflicting downstream evidence.

## 3. Curate Vocabulary

Check whether the capability needs a durable cross-layer term in [vocabulary.md](vocabulary.md).

Add a term (i.e., `/gybis-vocab-tend`) only when it is normative, reused across project layers, or ambiguous enough that future artifacts need one canonical name. Prefer canonical PascalCase terms so they can be reused consistently.

Do not add incidental implementation details, tool names, one-off examples, or configuration knobs to the vocabulary. If the vocabulary is drifting or ambiguous, validate and repair it with `/gybis-vocab-check` and `/gybis-vocab-weed` before moving on.

When requirements introduce canonical stakeholder-facing terms, the vocabulary stage should represent them. A missing or unresolved vocabulary stage is `pending_stage` or an actionable vocabulary gap, not evidence that the requirement is deferred.

## 4. Refine Architecture

Confirm that the capability fits the existing architectural boundaries and authority order. Architecture should clarify:

- Which durable layer or capability is changing.
- What is in scope for this increment.
- Which existing contracts must remain stable.
- Which lifecycle, ownership, capacity, result, or API constraints apply.

Change architecture (i.e., `/gybis-arch-tend`) only when the capability changes a durable system boundary. Do not recreate architecture as behavioral specifications. Use `/gybis-arch-check` and `/gybis-arch-weed` when the architecture has drifted or no longer matches the spec.

## 5. Write the Smallest Specification

Describe the behavior before implementing it. Define the smallest meaningful slice, including:

- Valid inputs and states.
- Observable results.
- Invariants that must always hold.
- Rejection behavior where applicable.
- Relationships to the canonical vocabulary.

The specification is the behavioral truth for the slice. It should preserve existing behavior unless a change is explicitly intended. When the project is already carrying behavior, use `/gybis-arch-propagate`, `/gybis-spec-check`, and `/gybis-spec-tend` to keep the spec aligned to the actual system intent.

Specifications derive executable obligations from requirements and architecture. Architecture supplies mechanisms and constraints; requirements remain the authority for observable behavior. Keep exact traceability between those layers rather than copying requirement prose into architecture.

## 6. Add Specification Tests

Turn each specified behavior into focused executable evidence. Use both kinds of tests when appropriate:

- Compile-time tests for concepts, accepted and rejected types, and structural contracts.
- Runtime tests for observable values, state transitions, boundaries, and rejection behavior.

Cover the smallest useful cases first, then add empty, populated, boundary, and invalid cases required by the specification. Keep traceability identifiers aligned with specification obligations. A new or amended requirement designator that propagates into specifications normally requires corresponding test evidence. Use `/gybis-spec-propagate` to generate or update the initial test and code scaffolding for the current slice.

A requirement can remain pending at tests, code, or documentation while earlier stages are complete. Report that status explicitly; do not describe missing downstream artifacts as deferral.

## 7. Implement the Minimum Code

Write only enough implementation to satisfy the current tests and specification. Do not add speculative APIs, abstractions, or generalized concepts.

Use standard C++ concepts and traits when they already express the requirement. Add a project-specific concept only when it expresses a meaningful domain capability, checks a project protocol, adds policy, or materially improves diagnostics.

Generalize after a second real use demonstrates a stable common contract. If a stronger guarantee is needed for one operation, prefer a narrower concept rather than silently tightening an existing public contract. If the implementation diverges from the written behavior, resolve it with `/gybis-spec-weed` rather than patching around the mismatch.

## 8. Run the Tight Feedback Loop

Within the current slice, use the familiar TDD cycle:

1. Write the smallest failing test for specified behavior.
2. Implement only enough code to satisfy it.
3. Run the narrow test.
4. Correct the local defect and rerun the same check.
5. Add the next behavior only after the current behavior is stable.

After the focused check passes, run the relevant broader quality gates for the repository, such as formatting, compilation, sanitizers, coverage, traceability, documentation checks, and documentation-example compilation.

## 9. Use Umbrella Operations Carefully

Use `/gybis-check`, `/gybis-refine`, and `/gybis-weed` when a complete ordered pass is useful:

- `/gybis-check` runs requirements, vocabulary, architecture, and specifications in layer order.
- `/gybis-refine` runs the same domains in refinement order.
- `/gybis-weed` reconciles requirements into vocabulary; requirements and vocabulary into architecture; requirements, vocabulary, and architecture into specifications; then specifications and architecture into tests and code.

These umbrella commands are autonomous direct owners. Each umbrella executes
its pass itself in the current session, without nested Gybis owner sessions or
per-layer approval stalls. Each umbrella owns one layer artifact or one stage's
downstream targets at a time, applies only deterministic evidence-backed
changes, and stops with an exact blocker when a change requires semantics the
repository evidence does not define. `/gybis-weed` creates missing downstream
artifacts and applies corrections directly in the target layer; its top-down
direction does not change the behavior of direct domain weed commands.

The umbrella commands no longer delegate to domain children. Direct domain
check, refine, weed, propagate, and tend commands keep their own contracts,
write scopes, and mode rules. `disable-model-invocation` now defaults to true
for the public skills the umbrellas no longer invoke; hosts select only the
umbrellas and the skills that retain actual nested invokers.

Check results report validity and actual changes. Each umbrella stops on an
upstream failure, reports lower layers or stages as pending rather than an
inferred pass, and re-runs the owning check of every artifact it modified.

Commits and git automation remain human-owned. Recheck or verify every
modified artifact through the owning skill, and run the relevant broader
quality gates for the repository after the focused checks pass.

## 10. Record Durable Knowledge

When the increment reveals a decision, mistake, reusable pattern, or unresolved question, record it in the repository's `mementum/` system. Update working state after significant changes so the next session can resume without reconstructing the reasoning.

A useful increment should leave the project more understandable, not merely more capable. Start or resume a working session with `/gybis-init`, use `/gybis-memory-store` and `/gybis-memory-synthesize` to preserve the work, and end with `/gybis-fini` when the task is complete.

## Compact Checklist

- [ ] One concrete, narrow capability selected.
- [ ] Existing mementum and nearby artifacts recalled.
- [ ] Governing requirement designators confirmed or amended.
- [ ] Each ready downstream stage has a disposition: represented, no_change_needed, pending_stage, or uncovered.
- [ ] Required vocabulary curated.
- [ ] Architectural fit and scope confirmed.
- [ ] Smallest behavioral specification written.
- [ ] Compile-time and/or runtime tests added.
- [ ] Traceability obligations covered.
- [ ] Minimum implementation added.
- [ ] Focused checks pass.
- [ ] Relevant quality gates pass.
- [ ] Decisions and lessons recorded in `mementum/`.
