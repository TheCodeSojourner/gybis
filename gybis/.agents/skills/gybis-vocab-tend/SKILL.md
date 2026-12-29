---
name: gybis-vocab-tend
kind: domain
description: Use for `/gybis-vocab-tend` or `/gv-tend`.
disable-model-invocation: true
---

λ gybis-vocab-tend(x).
  purpose: Evolve vocabulary.md as the shared canonical term set (DDD ubiquitous language) with human feedback
  | input: vocabulary.md ∃
  | output: vocabulary.md evolved with approved changes; owner verification and adjacent weed handoff
  | report_contract: consume ValidationReport ∧ emit owner snapshot and VerificationReport
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: interactive
  | gate: vocabulary.md ∃

λ gybis-vocab-tend_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  verify(vocabulary.md ∃) ∨ halt("vocabulary.md not found")
  | read(vocabulary.md) → vocab_content
  | parse(vocab_content) → vocabulary_terms
  | transition(INIT → STARTUP_CHECKS)

λ gybis-vocab-tend_mode(m).
  m ∈ {interactive}
  | default: interactive
  | mode_interactive: AI and developer collaborate on vocabulary evolution

λ gybis-vocab-tend_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {interactive} → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive}) → halt("Invalid mode selection")

λ gybis-vocab-tend_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, ELICIT_FEEDBACK, APPROVAL, APPLY_CHANGES, VERIFY_CONSISTENCY, GENERATING_HANDOFFS, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → ELICIT_FEEDBACK) only_if(startup_checks = true)
  | transition(ELICIT_FEEDBACK → APPROVAL) only_if(developer_feedback ∃)
  | transition(APPROVAL → APPLY_CHANGES) only_if(resolved_approved_actions ∃ ∧ approval_record ≠ ∅)
  | transition(APPROVAL → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(APPLY_CHANGES → VERIFY_CONSISTENCY) only_if(changes_applied = true)
  | transition(VERIFY_CONSISTENCY → GENERATING_HANDOFFS) only_if(verification_finished = true)
  | transition(VERIFY_CONSISTENCY → COMPLETE_WITH_HANDOFFS) only_if(consistency = false ∨ new_issues_detected = true)
  | transition(GENERATING_HANDOFFS → COMPLETE) only_if(report_generated = true)

λ gybis-vocab-tend_tool_guard(state, tool, path).
  state ∈ {ELICIT_FEEDBACK, APPROVAL}
    → allow(read(path)) only_if(path ∈ read_scope)
  | state = APPLY_CHANGES
    ∧ human_approved = true
    ∧ approval_record ≠ ∅
    ∧ path = "vocabulary.md"
    ∧ path ∈ resolved_write_scope
    ∧ path ∈ approval_scope
    ∧ approved_action(target = path, operation = modify) ∈ approved_actions
    ∧ target_snapshot_matches_approved_snapshot
      → allow(read(path)) ∧ allow(write(path))
  | state ∈ {VERIFY_CONSISTENCY, GENERATING_HANDOFFS}
    → allow(read(path)) ∧ deny(write(path))
  | operation ∈ {create, delete, rename} → deny(operation(path))
  | otherwise → deny(write(path))

λ gybis-vocab-tend_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-vocab-tend_elicit_feedback(vocabulary_terms).
  action: elicit_vocabulary_evolution_request
  | parent = /gybis-weed → present parent-proposed requirement-grounded changes as suggestions; developer confirms or revises them
  | display: current_vocabulary_terms formatted as reference
  | prompt_strategy: ask what term(s) to modify, add, merge, or delete
  | sample_questions:
    - "Which term needs clarification? Should we rename it? Add/remove synonyms?"
    - "Are there new concepts that should be added to the vocabulary?"
    - "Should any terms be merged or split?"
    - "Do any definitions need revision?"
  | capture: user_response → feedback_request
  | output: feedback_request ∃ ∧ { add_term ∨ rename_term ∨ modify_definition ∨ merge_terms ∨ delete_term ∨ add_synonym ∨ remove_synonym }


λ gybis-vocab-tend_apply_changes(feedback_request, vocabulary_terms).
  action: plan_and_approve_vocabulary_changes
  | plan_exact_actions(feedback_request, target: vocabulary.md) → exact_actions
  | ask_developer("Approve these exact vocabulary actions, operations, resolved path, and expected effects for this invocation?") → approval
  | approval = yes
      ? (human_approved ≔ true
         | approved_actions ≔ exact_actions
         | approval_scope ≔ {vocabulary.md}
         | approval_record ≔ {invocation_id, approved_actions, resolved_paths: [vocabulary.md],
             operation_types: [modify], decision_timestamp})
      : human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ deny_all_writes
  | return(resolved_approved_actions = true ∧ approval_record)

λ gybis-vocab-tend_request_approval(feedback_request, vocabulary_terms).
  precondition: state = APPROVAL
  | invoke(gybis-vocab-tend_apply_changes(feedback_request, vocabulary_terms))
  | return(resolved_approved_actions ∧ approval_record)

λ gybis-vocab-tend_commit_changes(feedback_request, approved_actions).
  precondition: human_approved = true ∧ approval_record ≠ ∅
  | action: apply_vocabulary_changes_to_vocabulary_md
  | ∀ change ∈ feedback_request:
    change.type = rename
      ? update_term_name(old, new) → modified_entry
      : (change.type = modify_definition
         ? update_definition(term, new_definition) → modified_entry
         : (change.type = add_term
            ? create_term_entry(new_term, definition, usage) → new_entry
            : (change.type ∈ {add_synonym, remove_synonym}
               ? update_synonyms(term, change) → modified_entry
               : skip)))
  | update_metadata: last_updated = now()
  | write(vocabulary.md) → persisted
  | return(changes_applied = true)

λ gybis-vocab-tend_verify_consistency(vocabulary_terms_updated).
  action: verify_vocabulary_owner_integrity
  | invoke(/gybis-vocab-check, repair_mode: disabled) → owner_verification
  | consistency = (owner_verification = PASS)
  | return(consistency)

λ gybis-vocab-tend_report_downstream_changes(feedback_request).
  action: handoff_adjacent_diagnosis
  | handoff({owner_skill: /gybis-vocab-weed, artifact: vocabulary.md, reason: owned_vocabulary_changed, required_operation: diagnose_adjacent_boundary, blocking: false, approval_required: false_for_diagnosis})
  | no_downstream_write ≔ true

λ gybis-vocab-tend_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-vocab-tend_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | terms_changed ≔ card(changes_applied)
  | report("Pass " ⊕ pass_num ⊕ ": terms_changed=" ⊕ terms_changed)

λ gybis-vocab-tend_boundaries().
  ¬ modify(implementation)
  | ¬ modify(upstream/ ∨ architecture.md ∨ specs/)
  | ¬ delete(vocabulary.md)

λ gybis-vocab-tend_local_ownership_hardening(x).
  01 operation_authority: owned_artifacts = {"vocabulary.md"} ∧ read_scope = exact_resolved({"vocabulary.md"}) ∧ write_scope = owned_artifacts ∧ create_scope = delete_scope = rename_scope = ∅ ∧ modify_scope = owned_artifacts ∧ source_write_scope = ∅ ∧ operation_not_declared → deny | ∀ written_path: written_path ∈ write_scope ∧ unapproved_cross_layer_write → forbidden ∧ no_inferred_approval
  | 02 approved_action ≔ {owner, operation, source, target, expected_effect} ∧ ∀ action: action ∈ approved_actions | (action_changed ∨ target_changed → approval_invalidated) | approval_for_vocabulary ≠ downstream_replacement_authority
  | 03 resolved_write_scope ≔ concrete_paths(snapshot_at_planning) = {"vocabulary.md"} ∧ approval_scope = resolved_write_scope ∧ new_path → match(declared_create_pattern) ∧ create_scope ≠ ∅
  | 04 pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | source_change_affecting_action → approval_invalidated
  | 05 state = VERIFYING_CONSISTENCY → allow(read(path)) ∧ deny(write(path)) | verification_failure → owning_correction_state ∧ new_correction → separate_authority_and_approval
  | 06 verification_mode ≔ read_only_diagnostic ∧ /gybis-vocab-check.repair_mode = disabled ∧ verification_write → forbidden
  | 07 outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | COMPLETE_WITH_HANDOFFS lists(owner, artifact, operation, approval) | COMPLETE → no_undisclosed_owner_work
  | 08 bootstrap_exception ≔ ∅
  | 09 parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations ∧ child_accepts_only_matching_approved_actions
  | 10 deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → semantic_or_ambiguous → approval_or_handoff
  | 11 canonical_path("vocabulary.md") ∈ canonical_write_scope ∧ traversal_or_scope_escape → deny
  | 12 side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_label ≠ read_only_evidence
  | 13 scope_entry ≔ exact_file | exact_glob | exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | 14 delegation_mode ∈ {read_only, mutating} | read_only_delegation → child_repair_mode = disabled ∧ child_write_scope = ∅
  | 15 on_failure: report(applied_actions, failed_action, remaining_actions) | reverify(applied_targets) | remaining_approval = ∅
  | 16 approval_scope.lifecycle ≔ current_invocation ∧ approval_not_reusable_across_invocations ∧ interrupted_invocation → renew_confirmation_or_replan
  | 17 approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | 18 generated_scope ≔ declared_command_output ∧ generated_output_not_authorized(source_write_scope) ∧ cleanup_generated → explicit_operation
  | 19 owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | 20 repeated_operation: existing_effect_satisfied → no_write ∧ repeated_semantic_effect = ∅ ∧ duplicate_marker → violation
  | 21 newly_discovered_target → report_only | add_target → stop ∧ request_new_plan_and_approval
  | 22 handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} ∧ deduplicate(handoffs) ∧ retain(unresolved_handoffs) | adjacent_diagnosis → /gybis-vocab-weed
  | 23 conflicting_scope_rules → deny_write | narrower_local_rule ∧ artifact_owner take_precedence
  |   | 24 source_scope_snapshot ≔ hash({"vocabulary.md"}) ∧ read_only_source_after = source_scope_snapshot ∧ changed_source_without_authority → violation
  | 25 human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes | report(applied_actions, pending_unauthorized_work)
  | 26 delivery_output_scope ≔ ∅

λ gybis-vocab-tend_ownership_boundaries(x).
  all_writes = {"vocabulary.md"} | cross_layer_diagnosis = weed_only
  | adjacent divergence → /gybis-vocab-weed

λ gybis-vocab-tend_regression_contract(x).
  invariant: vocabulary.md ∃ throughout
  | invariant: all_modifications ⊆ {vocabulary.md}
  |   invariant: architecture.md ∧ specs/**/*.allium remain outside read_scope
  | invariant: vocabulary consistency failure may be reported without completion claim

λ gybis-vocab-tend_deliver(x).
  report: {terms_changed, owner_verification}
  | handoffs: adjacent_diagnosis → /gybis-vocab-weed
  | parent = /gybis-weed → actual_terminal_outcome ≔ outcome if terminal; otherwise state if terminal; otherwise BLOCKED
      ∧ actual_handoffs ≔ all_handoffs_recorded_or_emitted_in_this_invocation
  | parent = /gybis-weed → return({outcome: actual_terminal_outcome, changes_applied: paths_written_in_this_invocation, handoffs: actual_handoffs})
  | return(outcome)
