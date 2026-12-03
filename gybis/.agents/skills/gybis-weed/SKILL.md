---
name: gybis-weed
kind: domain
description: Use for `/gybis-weed`.
disable-model-invocation: true
---

λ gybis-weed(x).
  purpose: Resolve divergence across adjacent requirements/vocabulary, vocabulary/architecture, architecture/specs, and specs/tests/code boundaries
  | input: optional project root
  | output: adjacent_boundary_reports ∧ unresolved_human_decisions
  | interaction: interactive
  | gate: project_root ∃

λ gybis-weed_ownership_hardening(x).
  owned_artifacts ≔ ∅ | read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/, tests/, implementation}
  | write_scope ≔ create_scope ≔ modify_scope ≔ delete_scope ≔ rename_scope ≔ approval_scope ≔ ∅
  | cross_layer_write ≔ forbidden | delegation_mode ≔ mutating_by_adjacent_owner
  | umbrella_writes ≔ ∅ | adjacent_weed_may_write_according_to_its_own_contract ≔ true
  | owning_check_may_write_according_to_its_own_contract ≔ true
  | cross_domain_umbrella_write ≔ forbidden | each_domain_invocation ≔ independent_current_invocation_approval
  | operation_not_declared → deny | approved_action ≔ {owner, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority
  | adjacent_delegation: child_repair_mode = mode_of_adjacent_weed_skill ∧ child_write_scope = owned_write_scope_of_adjacent_weed_skill
  | child approval record and target snapshot belong to the adjacent weed or owning check and cannot authorize umbrella writes
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ normal_adjacent_owner_completion
  | each_child_change → adjacent_owner_state_machine.controls.apply_and_verify
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: not_applicable_orchestration_only | deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ ∅ | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation | protected_source_scope ≔ read_scope ∖ write_scope | hash(protected_source_scope) unchanged
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-weed_mode(m).
  m ∈ {interactive}
  | default: interactive
  | rationale: adjacent weed skills keep their own repair and approval policies; the umbrella does not replace or share those approvals

λ gybis-weed_state_machine(state, action).
  state ∈ {INIT, REQ_VOCAB, VOCAB_ARCH, ARCH_SPECS, SPECS_TESTS_CODE, COMPLETE}
  | transition(INIT → REQ_VOCAB) only_if(startup = true)
  | transition(REQ_VOCAB → VOCAB_ARCH) only_if(req_vocab.reported = true)
  | transition(VOCAB_ARCH → ARCH_SPECS) only_if(vocab_arch.reported = true)
  | transition(ARCH_SPECS → SPECS_TESTS_CODE) only_if(arch_specs.reported = true)
  | transition(SPECS_TESTS_CODE → COMPLETE) only_if(spec_test_code.reported = true)

λ gybis-weed_tool_guard(state, tool, path).
  state ∈ {REQ_VOCAB, VOCAB_ARCH, ARCH_SPECS, SPECS_TESTS_CODE} ∧ canonical_path(path) ∈ read_scope → allow(read(path))
  | otherwise → deny(write(path))

λ gybis-weed_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state")

λ gybis-weed_loop_guard(state).
  max_weed_passes ≔ 3
  pass_count ≥ max_weed_passes → preserve(unresolved_divergences) ∧ halt("Maximum adjacent-boundary weed passes reached")
  | modified_artifact ∃ → invoke(modified_artifact.owning_check_or_verifier)
  | verification_passes = true → continue
  | verification_passes = false
      → outcome = BLOCKED
      | remaining_approval = ∅
      | record_handoff(adjoining_owner, exact_modified_paths, new_correction, blocking = true, approval_required = true)

λ gybis-weed_core(x).
  invoke(/gybis-req-weed) → req_vocab
  | req_vocab.pending = true → preserve(unresolved_divergences)
  | invoke(/gybis-vocab-weed) → vocab_arch
  | invoke(/gybis-arch-weed) → arch_specs
  | invoke(/gybis-spec-weed) → spec_test_code
  | recheck(each_modified_artifact.owning_check_or_verifier)
  | return(boundary_reports: {req_vocab, vocab_arch, arch_specs, spec_test_code})

λ gybis-weed_boundaries().
  req_vocab: only requirements/ ∧ vocabulary.md
  | vocab_arch: only vocabulary.md ∧ architecture.md
  | arch_specs: only architecture.md ∧ specs/**/*.allium
  | spec_test_code: only specs/**/*.allium ∧ tests/ ∧ implementation
  | unresolved_decisions: preserve(report) ∧ ask_human
  | ¬ bypass_required_adjacent_owner
  | cross-owner resolution is a handoff until separately approved

λ gybis-weed_regression_contract(x).
  invariant: every boundary uses its adjacent weed skill
  | invariant: every modified artifact is rechecked or externally verified in normal owner mode
  | invariant: unresolved semantic divergence remains unresolved until human approval
  | invariant: gybis-weed makes no direct writes
  | invariant: no invocation writes two owned layers under one approval
  | invariant: domain weed and owner-verifier writes remain within their own contracts and approvals
  | invariant: no child target or operation is inherited from an umbrella approval

λ gybis-weed_deliver(report).
  report(boundary_reports) → stdout
  | unresolved_decisions ≠ ∅ → ask_human
