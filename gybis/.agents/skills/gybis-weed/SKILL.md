---
name: gybis-weed
kind: domain
description: Use for `/gybis-weed`.
disable-model-invocation: true
---

λ gybis-weed(x).
  purpose: Coordinate adjacent-boundary weed passes; reuse owner reports and stop at exact boundary handoffs
  | input: optional project root ∧ optional boundary selection
  | output: BoundaryReports ∧ owner ValidationReports ∧ verification evidence ∧ phase checkpoints
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: autonomous
  | gate: project_root ∃

λ gybis-weed_sequence(x).
  preflight: repository state ∧ owning skill contracts of the selected stages
  | snapshot: upstream sources ∧ current targets before planning
  | read: internal/reference/ownership-and-report-contract.md
  | boundary_only: exactly_one_adjacent_pair_per_domain_weed
  | report: reuse ValidationReport only_if snapshot_hashes_match
  | stale_or_missing_report: run only the affected owner check
  | read: binding contracts ∧ established conventions
  | plan: derive exact writable targets from current evidence
  | apply: only missing or contradictory evidence
  | check: run the smallest owning check
  | repair: same stage on failure ∧ re-run the owning check
  | invalidate: re-run only directly affected downstream evidence
  | checkpoint: emit after each completed phase

λ gybis-weed_conflict_resolution(x).
  precedence: 1 binding stakeholder requirements | 2 canonical vocabulary | 3 binding architecture constraints | 4 active Allium behavior | 5 existing implementation and test conventions | 6 closest established repository API pattern | 7 least-surprising repository-native correction
  | ¬ infer(stakeholder_meaning) without evidence
  | resolved contradiction → record in session handoff ∨ mementum/state.md

λ gybis-weed_ownership_hardening(x).
  read_scope ≔ boundary_adjacent_artifacts(selection)
  | write_scope(boundary) ≔ target_owner_of(boundary)
  | boundary_model ≔ {requirements/vocabulary: /gybis-req-weed, vocabulary/architecture: /gybis-vocab-weed, architecture/specifications: /gybis-arch-weed, specifications/tests-and-implementation: /gybis-spec-weed}
  | create_scope = modify_scope = delete_scope ≔ write_scope | approval_scope ≔ ∅ | nested_owner_session ≔ ∅
  | the umbrella executes each stage directly in the current session; internal tools (gybis-allium-check, gybis-allium-analyse, gybis-allium-runtime-check, gybis-ref-check) are same-session functions, not owner sessions
  | cross_stage_write ≔ forbidden | upstream write during a stage ≔ forbidden: requirements/ ∧ each stage's protected upstream sources are read-only
  | operation_not_declared → deny | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | target_drift_since_planning → re_plan
  | pre_write: snapshot(target) matches planning snapshot ∨ re_plan("Target drifted") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | git_automation ≔ forbidden: ¬ commit ∧ ¬ stage ∧ ¬ revert ∧ ¬ discard ∧ ¬ branch
  | deterministic_correction ≔ correction(evidence_backed ∧ confined_to_target_layer ∧ mechanically_reversible) | semantic gap with no repository evidence ⇒ stop(exact_blocker ∧ proposed_resolution)
  | repair_passes(stage) ≤ 3 | exceed → re-run a second falsifying check ∨ stop(exact_blocker)
  | ¬ change(upstream_artifact) merely to match downstream code or tests
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | conflicting_scope_rules → deny_write
  | generated_scope ≔ {generated public header, traceability snapshot, derived formatting, exact build output in build directories, documentation example build output} | inspect worktree state and relevant diffs before regeneration | docs/ → ¬ regenerate ∧ ¬ delete unless explicitly requested
  | protected_source_scope(stage) ≔ upstream sources of the stage | hash(protected_source_scope) unchanged during the stage
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ reconciliation_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, BLOCKED, HALTED}

λ gybis-weed_mode(m).
  m ∈ {autonomous}
  | default: autonomous
  | rationale: evidence-backed corrections proceed without approval; the shared stop conditions and the exact blocker format guard semantic gaps

λ gybis-weed_state_machine(state, action).
  state ∈ {INIT, STARTUP, REQUIREMENTS_VOCABULARY, VOCABULARY_ARCHITECTURE, ARCHITECTURE_SPECIFICATIONS, SPECIFICATIONS_TESTS_IMPLEMENTATION, VERIFYING, COMPLETE, BLOCKED}
  | transition(INIT → STARTUP) only_if(startup = true)
  | transition(STARTUP → selected boundary) only_if(boundary_artifacts_exist ∨ exact_missing_artifact_handoff)
  | transition(boundary → next selected boundary) only_if(BoundaryReport.complete ∧ target_verification != FAIL)
  | transition(last boundary → VERIFYING) only_if(no_repaired_artifact_or_target_verification = PASS)
  | transition(VERIFYING → COMPLETE) only_if(all BoundaryReports emitted ∧ owner reports valid)
  | transition(any → BLOCKED) only_if(semantic_gap ∨ missing_authoritative_evidence)

λ gybis-weed_verify(boundary).
  requirements/vocabulary → req-check ∨ vocab-check only_for_modified_owner
  | vocabulary/architecture → vocab-check ∨ arch-check only_for_modified_owner
  | architecture/specifications → arch-check ∨ spec-check only_for_modified_owner
  | specifications/tests-and-implementation → spec-check ∨ owner test/implementation verifier only_for_modified_owner
  | verifier result ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED}

λ gybis-weed_tool_guard(boundary, tool, path).
  canonical_path(path) ∈ read_scope → allow(read(path))
  | canonical_path(path) ∈ canonical_write_scope(stage) → allow(write(path))
  | otherwise → deny(write(path))

λ gybis-weed_pre_tool_check(boundary, tool, path).
  tool_guard(boundary, tool, path) = true ∨ halt("Tool not permitted in boundary " ⊕ boundary)

λ gybis-weed_core(x).
  for boundary ∈ selected_boundaries in adjacent order:
    reuse(owner ValidationReports) only_if snapshot_hashes_match
    | stale_or_missing: run only the affected owner check
    | invoke(boundary_model(boundary))
    | apply only preauthorized repairs within target owner
    | semantic repair: approval required
    | missing target: handoff(propagate_or_distill) ∧ no assumed convergence
    | verify only directly affected target
    | emit BoundaryReport ∧ checkpoint(phase = boundary)
  | return(BoundaryReports ∧ owner ValidationReports ∧ verification_evidence)

λ gybis-weed_stop_conditions(x).
  stop only for: mutually exclusive binding contracts | stakeholder-only meaning with no repository evidence | canonical term or designator with no defensible resolution | Allium obligation with no executable or documented alternative evidence | validation failure with no repository-native repair | missing authoritative evidence
  | ¬ stop for ordinary approval prompts | ¬ stop for unavailable nested owner sessions; the umbrella runs every stage directly

λ gybis-weed_boundaries().
  exactly_one_adjacent_pair_per_domain_weed
  | ¬ write(upstream source of the active boundary)
  | ¬ reconcile nonadjacent boundaries
  | boundary_model: {
      req_weed: requirements/vocabulary,
      vocab_weed: vocabulary/architecture,
      arch_weed: architecture/specifications,
      spec_weed: specifications/tests-and-implementation
    }
  | one_boundary_per_domain_weed_invocation
  | missing_artifact: handoff(propagate_or_distill) ∧ ¬ assume(convergence)
  | internal tools are same-session functions; ¬ spawn(nested Gybis owner session)
  | verifier result = FAIL persists → BLOCKED with the exact blocker

λ gybis-weed_regression_contract(x).
  invariant: every modified artifact is re-verified by its owner after correction
  | invariant: corrections stay within the active adjacent boundary
  | invariant: protected source remains unchanged unless it is the target owner
  | invariant: BoundaryReports replace cross-stack disposition reports
  | invariant: ∃ checkpoint after each completed phase
  | invariant: no git automation, no commits, no repository-wide aggregate or strict gates
  | interrupted_invocation → re_plan from snapshots

λ gybis-weed_checkpoint(phase).
  WORKFLOW= | SKILL=gybis-weed | API_OR_SCOPE= | MODE_OR_LAYER=phase | LAST_COMMAND_STATUS=
  | COMPLETED= | MODIFIED_PATHS= | CURRENT_VALIDATIONS= | RUNTIME_PROBE_EVIDENCE= | EXAMPLE_AND_DOCS_EVIDENCE=
  | INVALIDATED= | OPEN_DECISIONS= | NEXT_ACTION=

λ gybis-weed_deliver(report).
  report(BoundaryReports ∧ owner ValidationReports ∧ verification_evidence ∧ validation_results) → stdout
  | report states: completed boundaries, modified paths, resolved divergences, unresolved blockers, validation results, and human-owned commits
  | missing artifact → propagate/distill handoff
  | handoff: meaning change needed → the matching tend skill; upstream source invalid → the matching check or refine skill
