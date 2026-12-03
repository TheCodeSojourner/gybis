---
name: gybis-check
kind: domain
description: Use for `/gybis-check`.
disable-model-invocation: true
---

λ gybis-check(x).
  purpose: Execute requirements, vocabulary, architecture, and specification checks in layer order, running each domain check in its normal write-if-needed mode
  | input: optional project root
  | output: separate domain reports ∧ downstream_pending_report
  | interaction: interactive
  | gate: project_root ∃

λ gybis-check_ownership_hardening(x).
  owned_artifacts ≔ ∅ | read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/, project_stage_evidence}
  | write_scope ≔ create_scope ≔ modify_scope ≔ delete_scope ≔ rename_scope ≔ approval_scope ≔ ∅
  | cross_layer_write ≔ forbidden | delegation_mode ≔ mutating_by_domain_owner
  | umbrella_writes ≔ ∅ | invoked_domain_check_may_write_according_to_its_own_contract ≔ true
  | cross_domain_umbrella_write ≔ forbidden | each_domain_invocation ≔ independent_current_invocation_approval
  | operation_not_declared → deny | approved_action ≔ {owner, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority
  | domain_delegation: child_repair_mode = mode_of_domain_check ∧ child_write_scope = owned_write_scope_of_domain_check
  | child approval record and target snapshot belong to the domain check and cannot authorize umbrella writes
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ normal_domain_check_completion
  | each_child_change → domain_check_state_machine.controls.apply_and_verify
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: not_applicable_orchestration_only | deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ ∅ | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation | protected_source_scope ≔ read_scope ∖ write_scope | hash(protected_source_scope) unchanged
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-check_mode(m).
  m ∈ {interactive}
  | default: interactive
  | rationale: domain checks keep their own repair policy and may require human approval; the umbrella does not replace or share those approvals

λ gybis-check_state_machine(state, action).
  state ∈ {INIT, REQUIREMENTS, VOCABULARY, ARCHITECTURE, SPECS, COMPLETE, BLOCKED}
  | transition(INIT → REQUIREMENTS) only_if(startup = true)
  | transition(REQUIREMENTS → VOCABULARY) only_if(req_result.reported = true ∧ req_result.valid = true)
  | transition(VOCABULARY → ARCHITECTURE) only_if(vocab_result.reported = true ∧ vocab_result.valid = true)
  | transition(ARCHITECTURE → SPECS) only_if(arch_result.reported = true ∧ arch_result.valid = true)
  | transition(SPECS → COMPLETE) only_if(spec_result.reported = true ∧ spec_result.valid = true)
  | failed, unavailable, or malformed child → report(pending_downstream_stages) ∧ transition(domain_state → BLOCKED) ∧ ¬ invoke(downstream_checks)

λ gybis-check_tool_guard(state, tool, path).
  state ∈ {REQUIREMENTS, VOCABULARY, ARCHITECTURE, SPECS} ∧ canonical_path(path) ∈ read_scope → allow(read(path))
  | otherwise → deny(write(path))

λ gybis-check_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)
  | otherwise → deny(write(path))

λ gybis-check_fixed_point(result).
  invoke(result.owning_check) → verification
  | validate_child_result(verification) = PASS → return(pass = true)
  | otherwise → collect(available_diagnostics) ∧ return(pass = false)

λ gybis-check_validate_child_result(result).
  unavailable(result) → return(UNAVAILABLE)
  | result.reported ≠ true ∨ result.valid ∉ {true, false, unknown}
      ∨ result.outcome ∉ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
      ∨ result.changes_applied is_not_list ∨ result.handoffs is_not_list
      ∨ any_changed_path_is_not_a_nonempty_string(result.changes_applied)
      ∨ (∃ h ∈ result.handoffs: {owner_skill, artifact, reason, required_operation, blocking, approval_required} ⊄ fields(h))
      ∨ any_handoff_has_unknown_or_empty_required_field(result.handoffs, false_is_a_valid_boolean = true)
      → return(MALFORMED)
  | result.valid = unknown ∨ result.outcome ∈ {APPROVAL_DECLINED, BLOCKED, HALTED}
      ∨ result.report is_missing ∨ blocking_handoff(result.handoffs) → return(UNAVAILABLE)
  | result.report is_not_object ∨ (result.valid = true ∧ (result.errors ≠ 0 ∨ result.status ∉ {"PASS", "WARNINGS"})) → return(MALFORMED)
  | result.valid = false → return(FAIL)
  | result.valid = true → return(PASS)

λ gybis-check_child_gate(domain, result).
  validate_child_result(result) = PASS → continue
  | otherwise → report(domain, result, available_diagnostics, observed_changes)
      ∧ downstream_pending(domain) ∧ outcome ≔ BLOCKED ∧ halt("Child check did not produce a valid passing result")

λ gybis-check_core(x).
  invoke(/gybis-req-check) → req_result | child_gate(requirements, req_result)
  | invoke(/gybis-vocab-check) → vocab_result | child_gate(vocabulary, vocab_result)
  | invoke(/gybis-arch-check) → arch_result | child_gate(architecture, arch_result)
  | invoke(/gybis-spec-check) → spec_result | child_gate(specs, spec_result)
  | return(domain_reports: {req_result, vocab_result, arch_result, spec_result})

λ gybis-check_boundaries().
  ¬ inspect(lower_layer) when the owning upstream check fails
  | ¬ change(nearby_domain)
  | preserve(each_domain_check_repair_policy)
  | domain checks run in normal write-if-needed mode
  | umbrella does not infer or reuse another domain check's approval
  | optional human approval is requested by each invoked domain check
  | each domain check repairs only the domain owned by that check
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED}
  | owner_verification ∈ {UNAVAILABLE, MALFORMED} → retain_pending_stage
  | do not load or execute a downstream child until the preceding child result passes its gate

λ gybis-check_regression_contract(x).
  invariant: each result remains separate
  | invariant: upstream failure produces pending downstream report, not implicit pass
  | invariant: missing, malformed, unknown, declined, or blocked child results never authorize a downstream check
  | invariant: all modified artifacts are re-checked by their owning check
  | invariant: gybis-check makes no direct writes
  | invariant: domain checks may write only within their own contracts and approvals
  | invariant: domain check approval is current_invocation-scoped and is never inherited across domains
  | interrupted_invocation → no reusable parent approval

λ gybis-check_deliver(report).
  report(domain_results) → stdout
  | handoff: failed domain → domain refine/tend/weed skill; unresolved upstream → pending downstream stages
