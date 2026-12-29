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

## Common write authority

Unless a skill declares a stricter exception, every mutating skill applies:

```text
write_authority {
  operation_not_declared → deny
  resolved_write_scope ≔ concrete_paths(snapshot_at_planning)
  approval_scope.lifecycle ≔ current_invocation
  interrupted_invocation → renew_approval_or_replan
  target_changed_since_planning → replan
  traversal_or_scope_escape → deny
  approved_action ≔ {owner, operation, source, target, expected_effect}
  pre_write: target_snapshot_matches_approved_snapshot
  side_effectful_tool → resolve_effect_scope
  repeated_operation_effect_satisfied → no_write
  newly_discovered_target → report_only_and_stop
  state = VERIFYING → read_only
  on_failure → report(applied, failed, remaining)
  outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS,
             APPROVAL_DECLINED, BLOCKED, HALTED}
}
```

Human approval records are invocation-local. Delegated repair or verification
is write-forbidden unless the parent explicitly declares a matching write scope.
