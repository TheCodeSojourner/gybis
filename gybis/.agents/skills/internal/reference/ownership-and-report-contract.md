---
type: Reference
title: Ownership and Report Contract
status: active
related: gybis/.agents/skills/gybis-check/SKILL.md, gybis/.agents/skills/gybis-refine/SKILL.md, gybis/.agents/skills/gybis-weed/SKILL.md
---

# Ownership and Report Contract

## Artifact snapshot

Every owner report starts with `ArtifactSnapshot`:

```text
ArtifactSnapshot {owner_skill, artifact_paths, snapshot_hashes}
```

A report is reusable only while every snapshot hash matches the current artifact.
If an artifact changes, invalidate its report and rerun only the affected owner.

## Validation report

`ValidationReport` is the only result a check skill emits for reuse:

```text
ValidationReport {
  snapshot,
  verifier_status ∈ {PASS, WARNINGS, FAIL, UNAVAILABLE, MALFORMED},
  findings,
  repairs_applied,
  remaining_handoffs,
  outcome
}
```

A check may inspect only its owned artifact. Adjacent artifacts are not check inputs
and must not decide internal PASS or FAIL.

## Refinement report

`RefinementReport` contains the before/after snapshots, structural changes,
preservation evidence, and owner verification result. Refine may read adjacent
context read-only for preservation evidence, but may write only its owned artifact.
Cross-layer drift is a weed handoff.

## Boundary report

`BoundaryReport` belongs to exactly one adjacent weed pair:

- requirements/vocabulary
- vocabulary/architecture
- architecture/specifications
- specifications/tests-and-implementation

The boundary report contains the source snapshot, target snapshot, divergence,
applied repair, remaining approval, and exact owner handoff.

## Handoff

```text
Handoff {
  owner_skill,
  artifact,
  reason,
  required_operation,
  blocking,
  approval_required
}
```

Handoffs are deduplicated. Missing reports are created on demand. Missing artifacts
route to propagate or distill rather than being assumed converged.
