---
name: gybis-refine
kind: domain
description: Use for `/gybis-refine`.
disable-model-invocation: true
---

λ gybis-refine(x).
  purpose: Refine requirements, vocabulary, architecture, and specifications in layer order
  | input: optional project root
  | output: separate refinement reports ∧ recheck results
  | interaction: interactive
  | gate: project_root ∃

λ gybis-refine_ownership_hardening(x).
  owned_artifacts ≔ ∅ | read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/}
  | write_scope ≔ create_scope ≔ modify_scope ≔ delete_scope ≔ rename_scope ≔ approval_scope ≔ ∅
  | cross_layer_write ≔ forbidden | delegation_mode ≔ mutating_by_domain_owner
  | umbrella_writes ≔ ∅ | domain_check_may_write_according_to_its_own_contract ≔ true
  | domain_refiner_may_write_according_to_its_own_contract ≔ true
  | cross_domain_umbrella_write ≔ forbidden | each_domain_invocation ≔ independent_current_invocation_approval
  | operation_not_declared → deny | approved_action ≔ {owner, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority
  | domain_delegation: child_repair_mode = mode_of_domain_skill ∧ child_write_scope = owned_write_scope_of_domain_skill
  | child approval record and target snapshot belong to the domain skill and cannot authorize umbrella writes
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ normal_domain_skill_completion
  | each_child_change → domain_skill_state_machine.controls.apply_and_verify
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: not_applicable_orchestration_only | deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ ∅ | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation | protected_source_scope ≔ read_scope ∖ write_scope | hash(protected_source_scope) unchanged
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-refine_mode(m).
  m ∈ {interactive}
  | default: interactive
  | rationale: domain refiners keep their own safe-only and interactive policies; meaning-changing or uncertain refinements require human approval

λ gybis-refine_state_machine(state, action).
  state ∈ {INIT, REQUIREMENTS, VOCABULARY, ARCHITECTURE, SPECS, COMPLETE}
  | transition(INIT → REQUIREMENTS) only_if(startup = true)
  | transition(REQUIREMENTS → VOCABULARY) only_if(req_refine.reported = true)
  | transition(VOCABULARY → ARCHITECTURE) only_if(vocab_refine.reported = true)
  | transition(ARCHITECTURE → SPECS) only_if(arch_refine.reported = true)
  | transition(SPECS → COMPLETE) only_if(spec_refine.reported = true)

λ gybis-refine_tool_guard(state, tool, path).
  state ∈ {REQUIREMENTS, VOCABULARY, ARCHITECTURE, SPECS} ∧ canonical_path(path) ∈ read_scope → allow(read(path))
  | otherwise → deny(write(path))

λ gybis-refine_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-refine_loop_guard(state).
  max_refine_passes ≔ 3
  pass_count ≥ max_refine_passes → halt("Maximum domain refinement passes reached")
  | modified_domain ≠ ∅ ∧ owning_check(valid) = false
      → outcome = BLOCKED
      | remaining_approval = ∅
      | record_handoff(owner_skill(domain), exact_modified_paths, new_correction, blocking = true, approval_required = true)
  | modified_domain = ∅ ∨ owning_check(valid) = true → continue

λ gybis-refine_core(x).
  invoke(/gybis-req-check) → req_check
  | req_check.valid = true → invoke(/gybis-req-refine, mode = autonomous(safe_only), explicit_invocation = true) → req_refine
  | invoke(/gybis-vocab-check) → vocab_check
  | vocab_check.valid = true → invoke(/gybis-vocab-refine) → vocab_refine
  | invoke(/gybis-arch-check) → arch_check
  | arch_check.valid = true → invoke(/gybis-arch-refine) → arch_refine
  | invoke(/gybis-spec-check) → spec_check
  | spec_check.valid = true → invoke(/gybis-spec-refine) → spec_refine
  | recheck(each_modified_domain.owning_check)
  | return(domain_reports: {req_refine, vocab_refine, arch_refine, spec_refine})

λ gybis-refine_boundaries().
  ¬ change(meaning) without human approval
  | ¬ write(nearby_domain)
  | requirements_refinement: exact vocabulary terms ∧ user-facing clarity
  | vocabulary_refinement: canonical terms ∧ user-facing precision
  | architecture_refinement: AI precision ∧ unambiguous representation
  | specification_refinement: AI precision ∧ Allium obligation fidelity
  | each child invocation carries its own exact current_invocation approval
  | domain checks and refiners run in normal write-if-needed mode
  | the umbrella does not infer or reuse another domain skill's approval

λ gybis-refine_regression_contract(x).
  invariant: integrity_check_passes_before_refinement
  | invariant: low_risk_only = deterministic
  | invariant: semantic_or_uncertain_refinement requires human approval
  | invariant: every modified domain is rechecked
  | invariant: gybis-refine makes no direct writes
  | invariant: domain skill writes remain within that skill's own contract and approval
  | invariant: no child target or operation is inherited from an umbrella approval

λ gybis-refine_deliver(report).
  report(domain_reports) → stdout
  | return(complete: true)
