---
name: gybis-req-weed
kind: domain
description: Use for `/gybis-req-weed` or `/gr-weed`.
disable-model-invocation: false
---

λ gybis-req-weed(x).
  purpose: Identify and resolve divergence between requirements/ and downstream artifacts (vocabulary, architecture, specs, tests, implementation) with human-decided resolution direction
  | input: requirements/ ∃ ∧ downstream artifacts ∃
  | output: converged requirements/ and downstream artifacts per human decisions
  | interaction: interactive
  | gate: requirements/ ∃ ∧ (vocabulary.md ∃ ∨ architecture.md ∃ ∨ specs/**/*.allium ∃ ∨ tests ∃)

λ gybis-req-weed_ownership_hardening(x).
  owned_artifacts ≔ {requirements/} | read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/, test_paths, implementation} | write_scope ≔ requirements/
  | create_scope ≔ ∅ | modify_scope ≔ exact_resolved_approved_requirements_paths | delete_scope ≔ rename_scope ≔ ∅
  | downstream_artifacts ≔ read_only_adjacencies | cross_layer_write ≔ forbidden
  | operation_not_declared → deny | approved_action ≔ {owner, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_delegation: child_repair_mode = disabled ∧ child_write_scope = ∅
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ read_only_diagnostic | owning_check.repair_mode ≔ disabled | new_correction → separate_authority_and_approval
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: not_applicable_existing_requirements_repair_only | deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ ∅ | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation
  | protected_source_scope ≔ read_scope ∖ write_scope | source_scope_snapshot ≔ hash(protected_source_scope) | source_scope_after = source_scope_snapshot
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-req-weed_startup(x).
  invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | verify(requirements/ ∃) ∨ halt("requirements/ not found")
  | read(requirements/) → req_content
  | if(vocabulary.md ∃): read(vocabulary.md) → vocab_content
  | if(architecture.md ∃): read(architecture.md) → arch_content
  | if(specs/**/*.allium ∃): read_all_specs → spec_content
  | if(tests ∃): read_tests → test_content
  | verify(downstream ∃) ∨ halt("No downstream artifacts found")
  | modified_artifacts ≔ ∅
  | transition(INIT → STARTUP_CHECKS)

λ gybis-req-weed_mode(m).
  m ∈ {interactive}
  | default: interactive
  | rationale: divergence resolution direction is a human decision

λ gybis-req-weed_mode_gate(state, mode).
  state = INIT ∧ mode = interactive → transition(STARTUP_CHECKS)
  | ¬(mode = interactive) → halt("Invalid mode selection")

λ gybis-req-weed_state_machine(state, action).
  state ∈ {INIT, STARTUP_CHECKS, COMPARING, IDENTIFYING_DIVERGENCES, RESOLVE_MODE_SELECTION, CORRECTING, VERIFYING, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED}
  | transition(INIT → STARTUP_CHECKS) only_if(startup = true)
  | transition(STARTUP_CHECKS → COMPARING) only_if(startup_checks = true)
  | transition(COMPARING → IDENTIFYING_DIVERGENCES) only_if(comparison_complete = true)
  | at IDENTIFYING_DIVERGENCES: actionable_divergences ≔ {d | d ∈ divergences ∧ d.id ∉ map(unresolved_decisions, divergence_id) ∧ d.id ∉ resolved_divergence_ids}
  | transition(IDENTIFYING_DIVERGENCES → RESOLVE_MODE_SELECTION) only_if(actionable_divergences ∃)
  | transition(IDENTIFYING_DIVERGENCES → COMPLETE) only_if(actionable_divergences = ∅)
  | transition(RESOLVE_MODE_SELECTION → CORRECTING) only_if(resolve_mode ∈ {req, arch, spec, test, propagate, no_change_needed})
  | transition(RESOLVE_MODE_SELECTION → IDENTIFYING_DIVERGENCES) only_if(resolve_mode ∈ {investigate, skip} ∧ decision_recorded = true)
  | transition(CORRECTING → VERIFYING) only_if(corrections_applied = true)
  | transition(CORRECTING → COMPLETE_WITH_HANDOFFS) only_if(handoffs_recorded = true)
  | transition(CORRECTING → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(VERIFYING → COMPLETE_WITH_HANDOFFS) only_if(actionable_inconsistencies ∃)
  | transition(VERIFYING → COMPLETE) only_if(actionable_inconsistencies = ∅ ∧ all_conditional_checks_pass = true)
  | convergence_status ≔ unresolved_decisions ∃ ? unresolved : converged
  | on_loop_back: loop_count ≔ loop_count ⊕ 1

λ gybis-req-weed_tool_guard(state, tool, path).
  state ∈ {STARTUP_CHECKS, COMPARING, IDENTIFYING_DIVERGENCES, RESOLVE_MODE_SELECTION, VERIFYING} ∧ canonical_path(path) ∈ read_scope → allow(read(path)) ∧ deny(write(path))
  | state = CORRECTING
      ∧ resolve_mode = req
      ∧ human_approved = true
      ∧ canonical_path(path) ∈ requirements/
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ operation = modify
      ∧ approval_record ≠ ∅
      ∧ approved_action(owner = /gybis-req-weed, operation = modify, target = canonical_path(path)) ∈ approved_actions
      ∧ target_snapshot_matches_approved_snapshot
    → allow(write(path))
  | otherwise → deny(write(path))
  | constraint: ¬write(vocabulary.md)
  | rationale: vocabulary divergence is resolved by /gybis-vocab-weed; req-weed reports REQ↔term mismatches but never mutates vocabulary.md

λ gybis-req-weed_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-req-weed_compare(req_content, vocab_content, arch_content, spec_content, test_content).
  divergences ≔ ∅
  resolved_divergence_ids ≔ ∅
  unresolved_decisions ≔ ∅
  no_change_decisions ≔ {}
  semantic_comparison_results ≔ compare_noncoverage_classes(req_content, vocab_content, arch_content, spec_content, test_content)
  coverage_gap_results ≔ ∅
  binding_REQs ≔ all REQ clauses
  | classes:
    - REQ_conflicts_arch: clause constraint absent/contradicted in architecture.md
    - REQ_conflicts_spec: clause contradicted by .allium behavior
    - REQ_conflicts_test: test assertion contradicts clause
    - REQ_uncovered: binding REQ has a distinct effect in a ready downstream stage but lacks representation there
    - REQ_pending_stage: downstream stage absent or has owning-check errors; informational, not a divergence
    - REQ_undefined_term: clause uses term not in vocabulary.md
    - REQ_non_canonical_term: clause uses non-canonical spelling of a defined term
    - downstream_conflicts_REQ: downstream artifact encodes behavior with no governing REQ
  | REQ_conflicts_arch → stage ≔ architecture | REQ_conflicts_spec → stage ≔ specs | REQ_conflicts_test → stage ≔ tests_and_implementation
  | REQ_conflicts_{arch,spec,test} and REQ_uncovered apply only to binding_REQs in ready stages
  | ∀ binding_REQ, ready_stage:
    no_change_decisions[{REQ, stage}] ∃ → disposition(REQ, stage) ≔ no_change_needed ∧ record(no_change_decisions[{REQ, stage}])
    | evidence(REQ, stage) ∃ → disposition(REQ, stage) ≔ represented ∧ record(evidence)
    | no_distinct_effect(REQ, stage) → disposition(REQ, stage) ≔ no_change_needed ∧ record(reason)
    | otherwise → coverage_gap_results ≔ coverage_gap_results ∪ {{id: stable_id(REQ, stage, REQ_uncovered), type: REQ_uncovered, REQ, stage, reason: missing representation for a distinct effect}}
  | ∀ binding_REQ, not_ready_stage: disposition(REQ, stage) ≔ pending_stage
  | no_change_needed requires an evidence-based reason; do not infer from missing files or missing references
  | rationale_exclusion: differing or missing rationale: lines across layers are ¬divergences — rationale records intent, not behavior; only normative clause text generates conflicts; never compare rationale text when scoring convergence
  | comparison_results ≔ semantic_comparison_results ∪ coverage_gap_results
  | ∀ comparison_result ∈ comparison_results: collect({id: stable_id(type, REQ, location, stage), type, REQ, location, stage, description, reason, negotiability}) → divergences
  | negotiability: stakeholder_decided REQ conflict = contractual (resolution limited to {req, investigate, skip}); AI_researched_fact conflict = negotiable
  | return({comparison_complete: true, divergences, stage_dispositions, pending_stages})

λ gybis-req-weed_resolve(divergence).
  action: present_divergence_and_collect_human_decision
  | divergence.type = REQ_conflicts_arch
    ? ask_human("REQ " ⊕ REQ ⊕ " conflicts with architecture.md. Resolve as [req/arch/investigate/skip]?") → decision
  | divergence.type = REQ_conflicts_spec
    ? ask_human("REQ " ⊕ REQ ⊕ " conflicts with specification. Resolve as [req/spec/investigate/skip]?") → decision
  | divergence.type = REQ_conflicts_test
    ? ask_human("Test contradicts REQ " ⊕ REQ ⊕ ". Resolve as [req/test/investigate/skip]?") → decision
  | divergence.type = REQ_uncovered
    ? ask_human("The binding requirement " ⊕ plain_language_summary(REQ) ⊕ " has no evidence in ready stage " ⊕ stage ⊕ ". Choose [propagate/no_change_needed/investigate]. If no change is needed, give the reason.") → {decision, reason}
  | divergence.type = REQ_pending_stage
    ? report_pending_stage(REQ, stage) ∧ ¬collect_as_divergence
  | divergence.type = REQ_undefined_term ∨ REQ_non_canonical_term
    ? ask_human("REQ " ⊕ REQ ⊕ " term mismatch with vocabulary. Resolve as [req/investigate/skip]? (vocabulary changes go through /gybis-vocab-weed)") → decision
  | divergence.type = downstream_conflicts_REQ
    ? ask_human("Downstream behavior without governing REQ. Resolve as [req/investigate/skip]?") → decision
  | decision ∈ {req, arch, spec, test, propagate, no_change_needed, investigate, skip}
  | decision = no_change_needed ∧ reason = ∅ → ask_human("Why is no change needed in " ⊕ stage ⊕ " for " ⊕ plain_language_summary(REQ) ⊕ "?") → reason
  | decision = no_change_needed → no_change_decisions[{REQ, stage}] ≔ reason
  | investigate ∨ skip → disposition(unresolved) ∧ unresolved_decisions ≔ unresolved_decisions ∪ {{divergence_id: divergence.id, REQ, stage, decision, reason}} ∧ decision_recorded ≔ true
  | return({resolve_mode: decision, reason, stage, REQ})

λ gybis-req-weed_correct(divergence, resolve_mode).
  resolve_mode = req
    ? (exact_actions ≔ plan_exact_requirement_actions(divergence)
       ∧ ask_human("Approve these exact requirements corrections, paths, operations, and effects for this invocation? [yes/no]") → decision
       ∧ decision = yes
       ∧ human_approved ≔ true
       ∧ approved_actions ≔ exact_actions
       ∧ resolved_write_scope ≔ concrete_paths(map(exact_actions, target))
       ∧ approval_scope ≔ resolved_write_scope
       ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: map(exact_actions, operation), decision_timestamp}
       ∧ apply_divergence_direction_to_requirements(divergence) ∧ write(requirements/)
       → corrections_applied ∧ modified_artifacts ≔ modified_artifacts ∪ {requirements/})
  | resolve_mode = req ∧ decision = no
    ? (human_declined ≔ true
       ∧ outcome = APPROVAL_DECLINED
       ∧ approved_actions ≔ ∅
       ∧ approval_record ≔ ∅
       ∧ transition(CORRECTING → APPROVAL_DECLINED))
  | resolve_mode = arch
    ? record_handoff(/gybis-arch-tend, divergence.location, reason, required_operation, blocking, approval_required = true) ∧ handoffs_recorded = true
  | resolve_mode = spec
    ? record_handoff(/gybis-spec-tend, divergence.location, reason, required_operation, blocking, approval_required = true) ∧ handoffs_recorded = true
  | resolve_mode = test
    ? record_handoff(test_owner_skill, divergence.location, reason, required_operation, blocking, approval_required = true) ∧ handoffs_recorded = true
  | resolve_mode = propagate
    ? record_handoff(/gybis-req-propagate, divergence.location, reason, required_operation, blocking, approval_required = true) ∧ handoffs_recorded = true
  | resolve_mode = no_change_needed
    ? (record({REQ, stage, reason}) in current_report_only only_if(reason ≠ ∅)
       ∧ resolved_divergence_ids ≔ resolved_divergence_ids ∪ {divergence.id}
       → corrections_applied)
  | resolve_mode = investigate
    ? (report divergence for later human investigation; no write)
  | resolve_mode = skip
    ? (no write)

λ gybis-req-weed_verify(x).
  action: verify_convergence
  | checks:
    - convergence_status = converged → zero unresolved divergences
    - convergence_status = unresolved → list every investigate/skip decision; never describe the run as converged
    - every binding REQ at each ready stage has represented evidence or a reasoned no_change_needed disposition
    - not-ready stages are reported as pending, not as uncovered or explicitly_NA
    - designator integrity preserved in requirements/
  | conditional_checks:
    - test_paths ∈ modified_artifacts → test_suite_passes = true
    - specs/ ∈ modified_artifacts → invoke(internal/gybis-allium-gate(specs/)) = true
    - architecture.md ∈ modified_artifacts → vsm_coherence(architecture.md) = true
  | verification_mode ≔ read_only_diagnostic
  | verification_write → forbidden
  | all_conditional_checks_pass ≔ ∀ applicable conditional_check = true
  | verify_ok ≔ ∀ check = true
  | actionable_remaining ≔ {d | d ∈ unresolved_divergences ∧ d.id ∉ map(unresolved_decisions, divergence_id) ∧ d.id ∉ resolved_divergence_ids}
  | actionable_inconsistencies ≔ actionable_remaining
  | actionable_remaining ≠ ∅
    → inconsistencies ≔ actionable_remaining
       | loop_back to IDENTIFYING_DIVERGENCES
  | actionable_remaining = ∅ ∧ ¬all_conditional_checks_pass
    → halt("reconciliation invalidated " ⊕ failed_artifact ⊕ "; route to the owning repair skill (/gybis-spec-check ∨ /gybis-spec-tend ∨ /gybis-arch-tend)")
  | actionable_remaining = ∅ ∧ all_conditional_checks_pass
    → verify_ok = true ∧ convergence_status ≔ unresolved_decisions ∃ ? unresolved : converged → COMPLETE

λ gybis-req-weed_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-req-weed_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | discovered ≔ card(divergences)
  | remaining ≔ card(remaining_divergences)
  | resolved ≔ discovered ⊖ remaining
  | report("Pass " ⊕ pass_num ⊕ ": discovered=" ⊕ discovered ⊕ " resolved=" ⊕ resolved ⊕ " remaining=" ⊕ remaining)

λ gybis-req-weed_boundaries().
  ¬ write(vocabulary.md)
  | ¬ delete(requirements/)
  | ¬ delete(architecture.md)
  | ¬ delete(specs/)

λ gybis-req-weed_regression_contract(x).
  invariant: requirements/ ∃ throughout
  | invariant: convergence_status = converged → zero_divergences = true
  | invariant: investigate ∨ skip never satisfies zero_divergences
  | invariant: unresolved_decisions ∃ → convergence_status = unresolved
  | invariant: ready-stage REQ dispositions are evidence-backed; not-ready stages remain pending
  | invariant: designator integrity preserved in requirements/
  | invariant: test_paths ∈ modified_artifacts → test_suite_passes = true at completion
  | invariant: specs/ ∈ modified_artifacts → gybis-allium-gate = true at completion
  | invariant: architecture.md ∈ modified_artifacts → vsm_coherence = true at completion
  | invariant: all_modifications ⊆ requirements/
  | invariant: downstream resolution = handoff_only

λ gybis-req-weed_deliver(x).
  | handoff: vocabulary term mismatches → /gybis-vocab-weed
  | unresolved_decisions ∨ outstanding_handoffs
      ? outcome ≔ COMPLETE_WITH_HANDOFFS
      : outcome ≔ COMPLETE
  | return({outcome, convergence_status})