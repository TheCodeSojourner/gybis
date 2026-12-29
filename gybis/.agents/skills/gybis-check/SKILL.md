---
name: gybis-check
kind: domain
description: Use for `/gybis-check`.
disable-model-invocation: true
---

λ gybis-check(x).
  purpose: Check requirements, vocabulary, architecture, and specifications directly in layer order and apply deterministic evidence-backed repairs to each owned artifact, without nested Gybis owner sessions or approval stalls
  | input: optional project root
  | output: layer check reports ∧ repair log ∧ downstream_pending_report ∧ phase checkpoints
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: autonomous
  | gate: project_root ∃

λ gybis-check_sequence(x).
  preflight: repository state ∧ owning skill contracts of the four layers
  | read: internal/reference/ownership-and-report-contract.md
  | snapshot: upstream sources ∧ current targets before planning
  | read: internal/reference/ownership-and-report-contract.md
  | report: reuse ValidationReport only_if snapshot_hashes_match
  | stale_or_missing_report: run only the affected owned-artifact check
  | read: binding contracts ∧ established conventions
  | plan: derive exact writable targets from current evidence
  | apply: only missing or contradictory evidence
  | architecture_repair_gate:
      any architecture repair that restates requirements/spec behavior → handoff(/gybis-arch-migrate, architecture.md, boundary_violation, report_or_approved_cleanup)
  | check: run the smallest owning check
  | repair: same layer on failure ∧ re-run the owning check
  | invalidate: re-run only directly affected downstream evidence
  | checkpoint: emit after each completed phase

λ gybis-check_conflict_resolution(x).
  precedence: 1 binding stakeholder requirements | 2 canonical vocabulary | 3 binding architecture constraints | 4 active Allium behavior | 5 existing implementation and test conventions | 6 closest established repository API pattern | 7 least-surprising repository-native correction
  | ¬ infer(stakeholder_meaning) without evidence
  | resolved contradiction → record in session handoff ∨ mementum/state.md

λ gybis-check_ownership_hardening(x).
  read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/}
  | write_scope(state) ≔ owned_artifacts(state): {requirements/} at REQUIREMENTS | {vocabulary.md} at VOCABULARY | {architecture.md} at ARCHITECTURE | {specs/**/*.allium} at SPECS | ∅ at VERIFYING ∧ COMPLETE
  | create_scope = modify_scope = delete_scope ≔ write_scope | approval_scope ≔ ∅ | nested_owner_session ≔ ∅
  | the umbrella executes each layer check directly in the current session; internal tools (gybis-allium-check, gybis-allium-analyse, gybis-ref-check) are same-session functions, not owner sessions
  | cross_layer_write ≔ forbidden | operation_not_declared → deny
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | target_drift_since_planning → re_plan
  | pre_write: snapshot(target) matches planning snapshot ∨ re_plan("Target drifted") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | git_automation ≔ forbidden: ¬ commit ∧ ¬ stage ∧ ¬ revert ∧ ¬ discard ∧ ¬ branch
  | deterministic_repair ≔ repair(mechanically_backed_by_check_finding ∧ confined_to_owned_artifact) | semantic_repair ⇒ stop(exact_blocker ∧ proposed_resolution)
  | repair_passes(layer) ≤ 3 | exceed → re-run a second falsifying check ∨ stop(exact_blocker)
  | ¬ repair(upstream_artifact) merely to make downstream evidence pass
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | conflicting_scope_rules → deny_write
  | generated_scope ≔ {generated public header, traceability snapshot} | inspect worktree state and relevant diffs before regeneration | docs/ → ¬ regenerate ∧ ¬ delete unless explicitly requested
  | protected_source_scope ≔ read_scope ∖ write_scope(state) | hash(protected_source_scope) unchanged during the active layer
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, BLOCKED, HALTED}

λ gybis-check_mode(m).
  m ∈ {autonomous}
  | default: autonomous
  | rationale: layer checks and deterministic repairs proceed without per-layer approval; only the shared stop conditions halt the run

λ gybis-check_state_machine(state, action).
  state ∈ {INIT, REQUIREMENTS, VOCABULARY, ARCHITECTURE, SPECS, VERIFYING, COMPLETE, BLOCKED}
  | transition(INIT → REQUIREMENTS) only_if(startup = true)
  | transition(REQUIREMENTS → VOCABULARY) only_if(requirements valid ∧ repair log closed)
  | transition(VOCABULARY → ARCHITECTURE) only_if(vocabulary valid)
  | transition(ARCHITECTURE → SPECS) only_if(architecture valid)
  | transition(SPECS → VERIFYING) only_if(specs valid)
  | transition(VERIFYING → COMPLETE) only_if(all layer reports emitted ∧ downstream_pending_report emitted)
  | layer check fails after repair passes → report(downstream stages as pending) ∧ outcome ≔ BLOCKED ∧ ¬ execute(downstream layers)

λ gybis-check_tool_guard(state, tool, path).
  canonical_path(path) ∈ read_scope → allow(read(path))
  | state ∈ {REQUIREMENTS, VOCABULARY, ARCHITECTURE, SPECS} ∧ canonical_path(path) ∈ canonical_write_scope(state) → allow(write(path))
  | otherwise → deny(write(path))

λ gybis-check_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-check_core(x).
  for layer ∈ {requirements, vocabulary, architecture, specs} in layer order:
    | run the smallest owning check directly:
        requirements → structure and clause checks
        | vocabulary → structure and semantic checks
        | architecture → shape, hierarchy, coherence, and constraint checks
        | specs → run gybis-allium-check ∧ gybis-allium-analyse over specs/**/*.allium
    | check fails → repair the same layer ∧ re-run the owning check | ≤ 3 repair passes
    | semantic gap ∨ persistent failure → stop(exact_blocker ∧ proposed_resolution) ∧ remaining layers report pending
    | emit checkpoint(phase = layer)
  | return(layer_reports ∧ repair_log ∧ downstream_pending_report)

λ gybis-check_stop_conditions(x).
  stop only for: mutually exclusive binding contracts | undefined stakeholder semantics | missing authoritative evidence | validation failure with no repository-native correction
  | ¬ stop for ordinary approval prompts | ¬ stop for unavailable nested owner sessions; the umbrella runs every check directly

λ gybis-check_boundaries().
  ¬ write(artifact of another layer)
  | ¬ broaden(repair) into a weed reconciliation
  | ¬ read(adjacent artifact) for an owned check PASS/FAIL decision
  | adjacent context is evidence only for refine, weed, propagate, or distill
  | downstream stages report pending, never an inferred pass
  | an upstream failure stops downstream progression
  | internal tools are same-session functions; ¬ spawn(nested Gybis owner session)
  | owner_verification ∈ {PASS, FAIL} | persistent FAIL → BLOCKED with the exact blocker

λ gybis-check_regression_contract(x).
  invariant: every modified artifact is re-checked by its owning check after repair
  | invariant: an upstream failure produces a pending downstream report, never an implicit pass
  | invariant: repairs stay within the currently owned layer artifact
  | invariant: protected upstream sources remain unchanged within each layer
  | invariant: ∃ checkpoint after each completed phase
  | invariant: no git automation, no commits, no repository-wide aggregate or strict gates
  | interrupted_invocation → re_plan from snapshots

λ gybis-check_checkpoint(phase).
  WORKFLOW= | SKILL=gybis-check | API_OR_SCOPE= | MODE_OR_LAYER=phase | LAST_COMMAND_STATUS=
  | COMPLETED= | MODIFIED_PATHS= | CURRENT_VALIDATIONS= | RUNTIME_PROBE_EVIDENCE= | EXAMPLE_AND_DOCS_EVIDENCE=
  | INVALIDATED= | OPEN_DECISIONS= | NEXT_ACTION=

λ gybis-check_deliver(report).
  report(layer_reports ∧ repair_log ∧ downstream_pending_report ∧ validation_results) → stdout
  | report states: completed phases, modified paths, resolved divergences, unresolved blockers, validation results, and that commits and git automation remain human-owned
  | downstream_pending: failed or blocked layer → all lower layers reported pending
  | handoff: unresolved layer → the matching refine ∨ weed skill
