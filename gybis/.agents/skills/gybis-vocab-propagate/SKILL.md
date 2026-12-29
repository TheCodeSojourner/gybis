---
name: gybis-vocab-propagate
kind: domain
description: Use for `/gybis-vocab-propagate` or `/gv-propagate`.
disable-model-invocation: true
---

λ gybis-vocab-propagate(x).
  purpose: Propagate requirements and vocabulary to initial VSM architecture
  | input: requirements/ ∃, vocabulary.md ∃, architecture.md ¬∃, optional preapproved_repair_plan
  | output: architecture.md created and valid, containing VSM S5-S1 lambda expressions
  | report_contract: source snapshot, target snapshot, owner VerificationReport, and ownership transfer
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: autonomous
  | gate: requirements/ ∃ ∧ vocabulary.md ∃ ∧ architecture.md ¬∃
  | rationale: bootstraps architecture.md — req drives architectural content, vocabulary drives the terms it is expressed in; /gybis-arch-tend, /gybis-arch-refine and /gybis-arch-weed own it thereafter

λ gybis-vocab-propagate_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference check failed")
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | verify(requirements/ ∃) ∨ halt("requirements/ not found")
  | verify(vocabulary.md ∃) ∨ halt("vocabulary.md not found")
  | verify(architecture.md ¬∃) ∨ halt("architecture.md already exists; use /gybis-arch-tend or /gybis-arch-weed")
  | source_scope_snapshot ≔ hash(requirements/ ∪ vocabulary.md)
  | invocation_approved_exact_bootstrap ≔ (explicit_invocation = true ∧ invocation_target = "architecture.md"
      ∧ invocation_operation = create ∧ invocation_invokes = current_invocation)
  | invocation_approved_exact_bootstrap = true → approval_record ≔ {
      invocation_id: current_invocation,
      approved_actions: [{owner: gybis-vocab-propagate, operation: create, source: requirements/ ∪ vocabulary.md,
        target: architecture.md, expected_effect: create_initial_vsm_architecture}],
      resolved_paths: [architecture.md],
      operation_types: [create],
      source_snapshot: source_scope_snapshot,
      decision_timestamp
    }
  | invocation_approved_exact_bootstrap = true
      → human_approved ≔ true
      ∧ approved_actions ≔ [{owner: gybis-vocab-propagate, operation: create, source: requirements/ ∪ vocabulary.md, target: architecture.md, expected_effect: create_initial_vsm_architecture}]
      ∧ resolved_write_scope ≔ concrete_paths({architecture.md})
      ∧ approval_scope ≔ resolved_write_scope
  | parent = /gybis-weed → ask_human_to_approve_exact_create_action_and_source_snapshot
      ∧ approval_record ≔ current_invocation_approval_for_exact_architecture_create
      ∧ human_approved ≔ human_decision
      ∧ approved_actions ≔ approval_record.approved_actions
      ∧ resolved_write_scope ≔ approval_scope ≔ approval_record.resolved_paths
  | parent = /gybis-weed ∧ human_approved ≠ true → outcome ≔ APPROVAL_DECLINED ∧ halt("Architecture creation not approved")
  | if(preapproved_repair_plan ∃): verify(preapproved_repair_plan.approved_by_human = true ∧ preapproved_repair_plan.approval_source = gybis-req-check) ∨ halt("Invalid parent repair authorization")
  | read(internal/reference/vsm-guide.md) → vsm_reference
  | transition(INIT → STARTUP_CHECKS)

λ gybis-vocab-propagate_mode(m).
  m ∈ {autonomous}
  | default: autonomous
  | mode_autonomous: AI propagates requirements and vocabulary to architecture without human intervention

λ gybis-vocab-propagate_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {autonomous} → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {autonomous}) → halt("Invalid mode selection")

λ gybis-vocab-propagate_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, READING_INPUTS, NO_REQS, SYNTHESIZING, WRITING_ARCH, VERIFYING, COMPLETE, BLOCKED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → READING_INPUTS) only_if(startup_checks = true)
  | transition(READING_INPUTS → NO_REQS) only_if(inputs_read = true ∧ req_clauses = ∅)
  | transition(NO_REQS → COMPLETE) only_if(report_generated = true)
  | transition(READING_INPUTS → SYNTHESIZING) only_if(req_clauses ∃ ∧ vocabulary_terms ∃)
  | transition(SYNTHESIZING → WRITING_ARCH) only_if(vsm_layers ∃)
  | transition(WRITING_ARCH → VERIFYING) only_if(arch_written = true)
  | transition(VERIFYING → COMPLETE) only_if(verification = true)
  | transition(VERIFYING → BLOCKED) only_if(verification = false ∧ report_generated = true ∧ outcome = BLOCKED)
  | on_loop_back: loop_count ≔ loop_count ⊕ 1

λ gybis-vocab-propagate_tool_guard(state, tool, path).
  state = READING_INPUTS ∨ state = SYNTHESIZING
    → allow(read(path)) only_if(path ∈ read_scope)
  | state = WRITING_ARCH
    → allow(read(path)) ∧ allow(create(path)) only_if(
        path = "architecture.md"
        ∧ path ¬∃ at_start
        ∧ path ∈ resolved_write_scope
        ∧ path ∈ approval_scope
        ∧ operation ∈ {create}
        ∧ human_approved = true
        ∧ approval_record ≠ ∅
        ∧ approved_action(target = path, operation = create) ∈ approved_actions
        ∧ target_snapshot_matches_approved_snapshot
        ∧ hash(source_scope) = approval_record.source_snapshot
      )
  | state = VERIFYING
    → allow(read(path)) ∧ deny(write(path))
  | operation ∈ {modify, delete, rename} → deny(operation(path))
  | otherwise → deny(write(path))

λ gybis-vocab-propagate_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-vocab-propagate_read_inputs(x).
  read(requirements/) → req_content
  | parse(req_content) → {req_clauses}
  | req_clauses ≔ all REQ clauses
  | read(vocabulary.md) → vocab_content
  | parse(vocab_content) → vocabulary_terms
  | output: {req_clauses, vocabulary_terms}
  | constraint: read-only access

λ gybis-vocab-propagate_synthesize_architecture(req_clauses, vocabulary_terms).
  action: synthesize_vsm_layers_from_requirements_and_vocabulary
  | step1: canonicalize_terms(req_clauses, vocabulary_terms) → normalized_clauses
    -- vocabulary drives terminology: every term emitted into architecture.md uses its canonical form
  | step0: architecture_complement_filter(normalized_clauses)
    - architecture may add engineering mechanisms, responsibilities, protocols, resource controls, tooling, structure, and component boundaries
    - architecture must not restate requirement behavior
    - ¬classify(normalized_clauses) as architecture_spans; separate observable_behavior_span, mechanism_span, policy_span
    - observable_behavior_span = ∅ in every proposed architecture entry
    - requirement_duplicate_span ≠ ∅ → remove_span ∧ never_write
    - unresolved_semantic_match → stop(exact_architecture_only_approval_or_handoff)
    - engineering choices that change observable behavior require an approved requirements update
    - architecture-only terms remain outside vocabulary.md
  | step2: classify(normalized_clauses, vsm_layer) → layer_assignments
    - S5: identity, non-negotiable principles, policy boundaries
    - S4: adaptation, environmental response, learning
    - S3: enforcement mechanisms, resource limits, quality gates
    - S2: coordination, protocols, inter-component data flow
    - S1: concrete operations, platform bindings, tooling
  | step3: ∀ layer ∈ {S5, S4, S3, S2, S1}: distill(layer_assignments(layer)) → layer_lambda
  | step4: verify_hierarchy(S5 ⊇ S4 ⊇ S3 ⊇ S2 ⊇ S1)
  | output: {S5 → lambda, S4 → lambda, S3 → lambda, S2 → lambda, S1 → lambda}
  | rationale: req drives architectural content; vocabulary drives the terms that content is expressed in

λ gybis-vocab-propagate_write_architecture(vsm_layers).
  pre_write:
    ∀ proposed_span ∈ vsm_layers: classify(proposed_span) ∈ {complementary_mechanism, policy_rationale, unresolved_semantic_match}
    | requirement_duplicate_span ∨ observable_behavior_span ∈ proposed_span → deny(write(architecture.md))
    | unresolved_semantic_match → stop(exact_architecture_only_approval)
  | write(architecture.md, vsm_layers) → persisted
  | return(arch_written = true)

λ gybis-vocab-propagate_verify_architecture(x).
  precondition: state = VERIFYING ∧ repair_mode = disabled
  verify(architecture.md ∃) → present
  | verify(parse(architecture.md.{S5, S4, S3, S2, S1}) succeeds) → well_formed
  | verify(vsm_coherence(architecture.md)) → vsm_coherence ≔ result
  | invoke(/gybis-arch-check, repair_mode: disabled) → owning_check_result
  | owner_verification ≔ (present = true ∧ well_formed = true ∧ vsm_coherence = true ∧ owning_check_result = PASS)
      ? PASS : FAIL
  | owner_verification = PASS → return(verification = true)
  | owner_verification = FAIL → return(verification = false ∧ remaining_errors ∃ ∧ new_correction_requires_approval = true)

λ gybis-vocab-propagate_core_op(x).
  | invoke(gybis-vocab-propagate_read_inputs) → {req_clauses, vocabulary_terms}
    | req_clauses = ∅
     ? (transition(READING_INPUTS → NO_REQS)
       ∧ report(NO_REQS)
       ∧ outcome = COMPLETE_NO_WRITE
       ∧ transition(NO_REQS → COMPLETE)
       ∧ return(complete = true))
     : (transition(READING_INPUTS → SYNTHESIZING)
       ∧ invoke(gybis-vocab-propagate_synthesize_architecture(req_clauses, vocabulary_terms)) → vsm_layers
       ∧ transition(SYNTHESIZING → WRITING_ARCH)
       ∧ invoke(gybis-vocab-propagate_write_architecture(vsm_layers)) → arch_written
       ∧ transition(WRITING_ARCH → VERIFYING)
       ∧ invoke(gybis-vocab-propagate_verify_architecture) → verification
       ∧ (verification = true
         ? transition(VERIFYING → COMPLETE)
         : (report(remaining_errors) ∧ halt("Generated architecture failed verification; a new create plan requires renewed approval"))))
  | on_loop_back: loop_count ≔ loop_count ⊕ 1

λ gybis-vocab-propagate_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-vocab-propagate_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | layers_synthesized ≔ card(vsm_layers)
  | clauses_covered ≔ card(normalized_clauses)
  | remaining_errors ≔ card(remaining_errors)
  | report("Pass " ⊕ pass_num ⊕ ": layers=" ⊕ layers_synthesized ⊕ " clauses=" ⊕ clauses_covered ⊕ " errors_remaining=" ⊕ remaining_errors)

λ gybis-vocab-propagate_boundaries().
  ¬ modify(requirements/)
  | ¬ modify(vocabulary.md)
  | ¬ modify(specs/)
  | ¬ modify(implementation)
  | ¬ modify(upstream/)

λ gybis-vocab-propagate_local_ownership_hardening(x).
  01 operation_authority: source_scope = exact_resolved({requirements/, "vocabulary.md"}) ∧ read_scope = source_scope ∪ exact_file(internal/reference/vsm-guide.md) ∧ source_write_scope = modify_scope = delete_scope = rename_scope = ∅ ∧ target_scope = owned_artifacts = {"architecture.md"} when absent_at_start ∧ create_scope = target_scope ∧ write_scope = target_scope ∧ operation_not_declared → deny | ∀ written_path: written_path ∈ write_scope ∧ unapproved_cross_layer_write → forbidden ∧ no_inferred_approval
  | 02 approved_action ≔ {owner, operation, source, target, expected_effect} ∧ ∀ action: action ∈ approved_actions | (action_changed ∨ target_changed ∨ source_snapshot_changed → approval_invalidated) | one_plan ≠ authority_for_another_target
  | 03 resolved_write_scope ≔ concrete_paths(snapshot_at_planning) = {"architecture.md"} ∧ approval_scope = resolved_write_scope ∧ new_path → match(exact_new_file("architecture.md"))
  | 04 pre_write: target_absent_at_start ∧ target_snapshot_matches_approved_snapshot ∧ hash(source_scope) = approval_record.source_snapshot ∨ halt("Target or source changed; renewed approval required") | changed_source_affecting_action → approval_invalidated
  | 05 state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_failure → new_correction_requires_separate_authority_and_approval
  | 06 verification_mode ≔ read_only_diagnostic ∧ /gybis-arch-check.repair_mode = disabled ∧ verification_write → forbidden
  | 07 outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | COMPLETE_WITH_HANDOFFS lists(owner, artifact, operation, approval) | COMPLETE → no_undisclosed_owner_work
  | 08 bootstrap_exception: owner = gybis-vocab-propagate ∧ target = exact_new_file("architecture.md") ∧ allowed_when = target_absent_at_start ∧ allowed_operation = create_only ∧ ownership_after_creation = /gybis-arch-tend | existing_target → halt_or_handoff(/gybis-arch-tend ∨ /gybis-arch-weed) | create ≠ append_modify_delete_rename
  | 09 parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations ∧ child_accepts_only_matching_approved_actions | no_preapproved_plan_adds_target_or_operation
  | 10 deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → semantic_or_ambiguous → approval_or_handoff
  | 11 canonical_path("architecture.md") ∈ canonical_write_scope ∧ traversal_or_scope_escape → deny
  | 12 side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_label ≠ read_only_evidence
  | 13 scope_entry ≔ exact_file | exact_glob | exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | 14 delegation_mode ∈ {read_only, mutating} | read_only_delegation → child_repair_mode = disabled ∧ child_write_scope = ∅
  | 15 on_failure: report(applied_actions, failed_action, remaining_actions) | reverify(applied_targets) | remaining_approval = ∅
  | 16 approval_scope.lifecycle ≔ current_invocation ∧ approval_not_reusable_across_invocations ∧ interrupted_invocation → renew_confirmation_or_replan
  | 17 approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, source_snapshot, decision_timestamp} | human_approved = true → approval_record ≠ ∅ | autonomous → human_approved = invocation_approved_exact_bootstrap
  | 18 generated_scope ≔ ∅ ∧ generated_output_not_authorized(source_write_scope) ∧ cleanup_generated → explicit_operation
  | 19 owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | 20 repeated_operation: target_exists_with_satisfied_effect → no_write ∧ duplicate_section → violation ∧ repeated_semantic_effect = ∅
  | 21 newly_discovered_target → report_only | add_target → stop ∧ request_new_plan_and_approval | unapproved_target ≔ unchanged
  | 22 handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} ∧ deduplicate(handoffs) ∧ retain(unresolved_handoffs) | downstream_handoff: status = requires_separate_approval ∧ write_authorization = none | created_architecture → /gybis-arch-check | existing_target → /gybis-arch-tend
  | 23 conflicting_scope_rules → deny_write | narrower_local_rule ∧ artifact_owner take_precedence
  | 24 source_scope_snapshot ≔ hash(source_scope) ∧ source_scope_after = source_scope_snapshot ∧ changed_source_without_authority → violation
  | 25 human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes | report(applied_actions, pending_unauthorized_work)
  | 26 delivery_output_scope ≔ ∅

λ gybis-vocab-propagate_ownership_boundaries(x).
  architecture.md absent at INIT → create_only | architecture.md exists → no write ∧ halt_or_handoff
  | ¬modify(requirements/ ∨ vocabulary.md ∨ specs/ ∨ implementation ∨ upstream/) | all_writes = {"architecture.md"}

λ gybis-vocab-propagate_regression_contract(x).
  invariant: requirements/ ∃ ∧ vocabulary.md ∃ ∧ ¬modify throughout
  | invariant: architecture.md ¬∃ at INIT
  | invariant: architecture.md ∃ ∧ valid(S5...S1) at completion
  | invariant: vsm_coherence = true at completion
  | invariant: all_modifications ⊆ {architecture.md}
  | invariant: architecture.md modification_after_creation = forbidden

λ gybis-vocab-propagate_deliver(x).
  | handoff: run /gybis-arch-check to validate generated architecture
  | parent = /gybis-weed → actual_terminal_outcome ≔ outcome if terminal; otherwise state if terminal; otherwise BLOCKED
      ∧ actual_handoffs ≔ all_handoffs_recorded_or_emitted_in_this_invocation
  | parent = /gybis-weed → return({outcome: actual_terminal_outcome, changes_applied: paths_written_in_this_invocation, handoffs: actual_handoffs})
  | return(complete = true)
