---
name: gybis-weed
kind: domain
description: Use for `/gybis-weed`.
disable-model-invocation: true
---

λ gybis-weed(x).
  purpose: Reconcile vocabulary, architecture, specifications, tests, and implementation in order against their upstream sources of truth
  | input: optional project root
  | output: stage_reports ∧ unresolved_human_decisions ∧ applied_changes
  | interaction: interactive
  | gate: project_root ∃

λ gybis-weed_ownership_hardening(x).
  owned_artifacts ≔ ∅ | read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/, tests/, implementation}
  | write_scope ≔ create_scope ≔ modify_scope ≔ delete_scope ≔ rename_scope ≔ approval_scope ≔ ∅
  | cross_layer_write ≔ forbidden | delegation_mode ≔ mutating_by_target_owner
  | umbrella_writes ≔ ∅ | target_owner_may_write_according_to_its_own_contract ≔ true
  | owning_check_may_write_according_to_its_own_contract ≔ true
  | cross_domain_umbrella_write ≔ forbidden | each_domain_invocation ≔ independent_current_invocation_approval
  | operation_not_declared → deny | approved_action ≔ {owner, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority
  | target_delegation: child_repair_mode = mode_of_target_owner ∧ child_write_scope = approved_target_scope_for_current_stage
  | child approval record and target snapshot belong to the target owner or owning check and cannot authorize umbrella writes
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ read_only_diagnostic
  | each_child_change → target_owner_state_machine.controls.apply_and_verify
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: not_applicable_orchestration_only | deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ ∅ | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation
  | protected_source_scope ≔ upstream_sources_for_active_stage | hash(protected_source_scope) unchanged_during_stage
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-weed_mode(m).
  m ∈ {interactive}
  | default: interactive
  | rationale: target owners keep their own repair and approval policies; the umbrella does not replace or share those approvals

λ gybis-weed_state_machine(state, action).
  state ∈ {INIT, REQ_VOCAB, VOCAB_ARCH, ARCH_SPECS, SPECS_TESTS_CODE, COMPLETE, BLOCKED}
  | transition(INIT → REQ_VOCAB) only_if(requirements_present ∧ requirements_usable)
  | transition(REQ_VOCAB → VOCAB_ARCH) only_if(req_vocab.converged = true ∧ req_vocab.verified = true)
  | transition(VOCAB_ARCH → ARCH_SPECS) only_if(vocab_arch.converged = true ∧ vocab_arch.verified = true)
  | transition(ARCH_SPECS → SPECS_TESTS_CODE) only_if(arch_specs.converged = true ∧ arch_specs.verified = true)
  | transition(SPECS_TESTS_CODE → COMPLETE) only_if(spec_test_code.converged = true ∧ spec_test_code.verified = true)
  | missing, unavailable, malformed, declined, failed, or unresolved stage → BLOCKED ∧ report(pending_stages)

λ gybis-weed_tool_guard(state, tool, path).
  state ∈ {REQ_VOCAB, VOCAB_ARCH, ARCH_SPECS, SPECS_TESTS_CODE} ∧ canonical_path(path) ∈ read_scope → allow(read(path))
  | otherwise → deny(write(path))

λ gybis-weed_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state")

λ gybis-weed_loop_guard(state).
  max_weed_passes ≔ 3
  pass_count ≥ max_weed_passes → preserve(unresolved_divergences) ∧ halt("Maximum stage weed passes reached")
  | modified_artifact ∃ → invoke(modified_artifact.owning_check_or_verifier)
  | verification_passes = true → continue
  | verification_passes = false
      → outcome = BLOCKED
      | remaining_approval = ∅
      | record_handoff(target_owner, exact_modified_paths, new_correction, blocking = true, approval_required = true)

λ gybis-weed_core(x).
  require_readable_usable(requirements/) ∨ halt("Requirements source unavailable or invalid")
  | stage(requirements/ → vocabulary.md):
      vocabulary.md ¬∃ → (invoke(/gybis-req-propagate, parent = /gybis-weed, vocabulary_bootstrap_only = true) → child | child_gate(child, {vocabulary.md}))
      | compare_stage({requirements/}, vocabulary.md) → comparison | require_complete(comparison)
      | comparison.divergences ∃ → (invoke(/gybis-vocab-tend, parent = /gybis-weed, proposed_changes = comparison.divergences) → child | child_gate(child, {vocabulary.md}))
      | verify_stage({requirements/}, vocabulary.md, /gybis-vocab-check) → req_vocab | stage_gate(req_vocab)
  | stage(requirements/ ∪ vocabulary.md → architecture.md):
      architecture.md ¬∃ → (invoke(/gybis-vocab-propagate, parent = /gybis-weed) → child | child_gate(child, {architecture.md}))
      | compare_stage({requirements/, vocabulary.md}, architecture.md) → comparison | require_complete(comparison)
      | comparison.divergences ∃ → (invoke(/gybis-arch-tend, parent = /gybis-weed, proposed_changes = comparison.divergences) → child | child_gate(child, {architecture.md}))
      | verify_stage({requirements/, vocabulary.md}, architecture.md, /gybis-arch-check) → vocab_arch | stage_gate(vocab_arch)
  | stage(requirements/ ∪ vocabulary.md ∪ architecture.md → specs/):
      specs/**/*.allium ¬∃ → (invoke(/gybis-arch-propagate, parent = /gybis-weed) → child | child_gate(child, {specs/**/*.allium}))
      | compare_stage({requirements/, vocabulary.md, architecture.md}, specs/) → comparison | require_complete(comparison)
      | comparison.divergences ∃ → (invoke(/gybis-spec-tend, parent = /gybis-weed, proposed_changes = comparison.divergences) → child | child_gate(child, {specs/**/*.allium}))
      | verify_stage({requirements/, vocabulary.md, architecture.md}, specs/, /gybis-spec-check) → arch_specs | stage_gate(arch_specs)
  | stage(specs/ ∪ architecture.md → tests/ ∪ implementation):
      compare_stage({specs/, architecture.md}, {tests/, implementation}) → comparison | require_complete(comparison)
      | tests_or_implementation_missing ∨ comparison.divergences ∃ → (invoke(/gybis-spec-propagate, parent = /gybis-weed) → child
          | require(actual_approval_records_for_applied_changes(child))
          | child_gate(child, exact_test_and_implementation_paths_in(child.approval_records)))
      | invoke(/gybis-spec-weed, parent = /gybis-weed) → spec_test_code | stage_gate(spec_test_code)
  | return(stage_reports: {req_vocab, vocab_arch, arch_specs, spec_test_code})

λ gybis-weed_compare_stage(sources, target).
  read(actual_sources ∧ actual_target) | compare(obligations, terminology, applicable_constraints)
  | record evidence for each match, divergence, and no_change_needed decision
  | unresolved ambiguity ∨ unavailable evidence → incomplete ∧ report(diagnostics)
  | return({complete, divergences, evidence, diagnostics})
  | a missing test or implementation target is reported as a missing target, not as evidence of convergence

λ gybis-weed_child_gate(child, allowed_paths).
  unavailable(child) ∨ child.outcome ∉ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS}
      ∨ child.changes_applied is_not_list ∨ child.handoffs is_not_list
      ∨ any_changed_path_outside(child.changes_applied, allowed_paths)
      → report(child, observed_changes, pending_stages) ∧ outcome ≔ BLOCKED ∧ halt("Target owner did not complete safely")
  | retain(child.handoffs) ∧ continue

λ gybis-weed_stage_gate(stage_result).
  stage_result ∃ ∧ stage_result.converged = true ∧ stage_result.verified = true
      ∧ no_unresolved_blocking_handoffs ∧ no_declined_or_failed_actions → continue
  | otherwise → report(available_evidence, applied_changes, unresolved_decisions, pending_stages)
      ∧ outcome ≔ BLOCKED ∧ halt("Stage did not converge or could not be verified")

λ gybis-weed_verify_stage(sources, target, owner_check).
  require(actual_target_exists(target)) | compare_stage(sources, target) → comparison
  | require_complete(comparison)
  | invoke(owner_check, repair_mode = disabled, child_write_scope = ∅) → verification
  | unsupported_read_only_mode ∨ unavailable(verification) ∨ malformed(verification) → return({converged: unknown, verified: false, diagnostics})
  | verified ≔ verification.reported = true ∧ verification.valid = true ∧ verification.errors = 0
      ∧ verification.outcome ∉ {APPROVAL_DECLINED, BLOCKED, HALTED}
  | converged ≔ verified ∧ comparison.divergences = ∅
  | return({converged, verified, verification, actual_changes, handoffs})

λ gybis-weed_boundaries().
  req_vocab: requirements/ is read-only source; vocabulary.md is target
  | vocab_arch: requirements/ ∧ vocabulary.md are read-only sources; architecture.md is target
  | arch_specs: requirements/ ∧ vocabulary.md ∧ architecture.md are read-only sources; specs/ is target
  | spec_test_code: specs/ ∧ architecture.md are read-only sources; tests/ ∧ implementation are targets
  | missing downstream target → create through the applicable owner after its approval
  | never change a source to resolve a target divergence; report source defects for a separate human-directed correction
  | plan and approve only the current stage's exact targets and effects; no earlier or later stage writes
  | unresolved_decisions: preserve(report) ∧ ask_human
  | ¬ bypass_required_target_owner
  | cross-owner resolution is a handoff until separately approved

λ gybis-weed_regression_contract(x).
  invariant: every target is reconciled against all specified upstream sources
  | invariant: missing downstream targets are created only by their owner and with applicable approval
  | invariant: a stage advances only after actual convergence and successful verification
  | invariant: every modified artifact is rechecked or externally verified without additional unapproved writes
  | invariant: unresolved semantic divergence remains unresolved until human approval
  | invariant: gybis-weed makes no direct writes
  | invariant: no invocation writes two owned layers under one approval
  | invariant: target owner and owner-verifier writes remain within their own contracts and approvals
  | invariant: no child target or operation is inherited from an umbrella approval

λ gybis-weed_deliver(report).
  report(stage_reports, applied_changes, pending_stages) → stdout
  | unresolved_decisions ≠ ∅ → ask_human
