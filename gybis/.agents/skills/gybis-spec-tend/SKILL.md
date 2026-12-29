---
name: gybis-spec-tend
kind: domain
description: Use for `/gybis-spec-tend` or `/gs-tend`.
disable-model-invocation: true
---

λ gybis-spec-tend(x).
  purpose: Evolve specifications based on developer input while maintaining validity
  | input: specs/**/*.allium ∃ ∧ valid
  | output: specs/**/*.allium evolved with developer-approved changes
  | report_contract: consume ValidationReport ∧ emit owner snapshot and VerificationReport
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: interactive
  | gate: specs/**/*.allium ∃ ∧ gybis-allium-gate = true

λ gybis-spec-tend_authority(x).
  scope ≔ {owned: resolved_selected_specs, read: specs/**/*.allium,
    create: resolved_approved_new_specs, modify: resolved_approved_spec_paths, delete: ∅, rename: ∅,
    generated: declared_command_output, delivery: ∅} | source_write_scope ≔ scope.read - scope.owned
  | owned_artifacts ≔ scope.owned | read_scope ≔ scope.read | create_scope ≔ scope.create | modify_scope ≔ scope.modify
  | delete_scope ≔ rename_scope ≔ ∅ | write_scope ≔ create_scope ∪ modify_scope | canonical_write_scope ≔ canonical(write_scope)
  | downstream_artifacts ≔ read_only ∧ cross_layer_write ≔ forbidden
  | scope.shape ∈ {exact_file, exact_glob, exact_directory_tree} ∧ directory_tree → declared_recursion
  | approval ≔ {action: {owner: /gybis-spec-tend, operation, source, target, expected_effect},
    actions: approved_actions, paths: resolved_write_scope ≔ concrete_paths(create ∪ modify, snapshot_at_planning),
    types: operation_types, record: {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp}}
  | approval_scope ≔ approval.paths | approval_record ≔ approval.record
  | human_approved → approval.record ≠ ∅ | ∀ action: action ∈ approval.actions ∧ stable(action, target, input)
  | approval.scope = approval.paths ∧ lifecycle = current_invocation | interrupted/new_target → stop ∧ replan ∧ renewed_approval
  | write: operation ∈ {create, modify} ∧ canonical(target) ∈ canonical(resolved_write_scope)
    ∧ snapshots_match(target, input) ∧ (new target → target ↦ specs/{domain}/*.allium)
    | undeclared/conflict/traversal → deny
  | deterministic_repair_classes ≔ ∅ | semantic_or_ambiguous → explicit_approval
  | side_effectful(tool) → resolved_scope_check | delegate/read_only_child → child_write_scope = ∅ ∧ child_repair_mode = disabled
  | parent_approval → may_narrow_only | hidden/generated/new_target → explicit_authority_or_stop
  | VERIFY_VALIDITY → diagnostic_read_only ∧ owning_check.repair_mode = disabled ∧ deny(write)
  | failure → report({applied, failed, remaining}) ∧ reverify(applied) ∧ remaining_approval = ∅
  | repeated: effect_satisfied → no_write ∧ semantic_duplicate/marker → violation
  | source_hash(source_write_scope) unchanged | generated_output_not_authorized(source_write_scope) ∧ cleanup → explicit_operation
  | decline ∨ cancel → APPROVAL_DECLINED ∧ deny_all_writes
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required}
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE → owner_verification = PASS
  | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: ∅

λ gybis-spec-tend_loop_role(x).
  role: gather_context(reentry)
  | meaning: revise specification intent when verification reveals ambiguity or incorrect behavior contract
  | suggested_next: invoke(/gybis-spec-propagate) → run_tests → invoke(/gybis-spec-weed)

λ gybis-spec-tend_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference check failed")
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | preload: [internal/gybis-allium-analyse, internal/gybis-allium-check]
  | if(vocabulary.md ∃): preload(vocabulary.md) → vocab_terms ∧ vocab_available = true
  | read(internal/reference/allium-language-reference.md) → language_ref
  | read(internal/reference/allium-patterns.md) → patterns_ref
  | read(internal/reference/recommended-loops.md) → loops_ref
  | read(internal/reference/allium-constructs.md) → constructs_registry
  | verify(specs/**/*.allium ∃) ∨ halt("specs/**/*.allium not found")
  | invoke(internal/gybis-allium-gate(specs/)) = true ∨ halt("Specifications are invalid")
  | transition(INIT → STARTUP_CHECKS)

λ gybis-spec-tend_mode(m).
  m ∈ {interactive}
  | default: interactive
  | mode_interactive: AI and developer collaborate on specification refinements

λ gybis-spec-tend_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {interactive} → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive}) → halt("Invalid mode selection")

λ gybis-spec-tend_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, ELICIT_FEEDBACK, ANALYZE_IMPACT, APPLY_CHANGES, VERIFY_VALIDITY, APPROVAL_REQUIRED, COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → ELICIT_FEEDBACK) only_if(startup_checks = true)
  | transition(ELICIT_FEEDBACK → ANALYZE_IMPACT) only_if(developer_feedback ∃)
  | transition(ANALYZE_IMPACT → APPLY_CHANGES) only_if(impact_analysis ∃)
  | transition(APPLY_CHANGES → VERIFY_VALIDITY) only_if(changes_applied = true)
  | transition(VERIFY_VALIDITY → APPROVAL_REQUIRED) only_if(validity = false)
      ∧ clear(human_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
  | on new correction: clear(human_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
  | transition(APPROVAL_REQUIRED → ANALYZE_IMPACT) only_if(new_correction_request ∃)
  | transition(APPROVAL_REQUIRED → COMPLETE_WITH_HANDOFFS) only_if(owner_handoff)
  | transition(APPROVAL_REQUIRED → BLOCKED) only_if(no_new_plan ∨ unresolved_failure)
  | transition(APPROVAL_REQUIRED → HALTED) only_if(unsafe_failure)
  | transition(VERIFY_VALIDITY → COMPLETE) only_if(validity = true ∧ developer_satisfied = true)

λ gybis-spec-tend_tool_guard(state, tool, path).
  state = ELICIT_FEEDBACK ∨ state = ANALYZE_IMPACT
    → allow(read(path)) only_if(canonical_path(path) ∈ read_scope)
  | state = APPLY_CHANGES
      ∧ human_approved = true
      ∧ approval_record ≠ ∅
      ∧ action ∈ approved_actions
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ action.target = canonical_path(path)
      ∧ target_snapshot_matches_approved_snapshot
    → allow(action.operation, path)
  | state = VERIFY_VALIDITY → allow(read(path)) only_if(canonical_path(path) ∈ read_scope) ∧ deny(write(path))
  | otherwise → deny(write(path))

λ gybis-spec-tend_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-spec-tend_elicit_feedback(x, vocab_available, vocab_terms).
  ∀ spec_file ∈ specs/**/*.allium:
    read(spec_file) → content
  | summarize(all_specs) → spec_summary
  | vocab_context ≔ if(vocab_available): "Please use canonical vocabulary terms from vocabulary.md: [" ⊕ vocab_term_list(vocab_terms) ⊕ "]" : ""
  | ask_developer("Which specifications need refinement? Describe the changes. " ⊕ vocab_context) → feedback
  | parse(feedback) → target_specs ∧ proposed_changes
  | flag_non_vocabulary_terms: if(vocab_available ∧ proposed_changes contains term ∉ vocab_terms):
    ∀ non_vocab_term ∈ proposed_changes:
      suggest_canonical_alternative(non_vocab_term, vocab_terms) ∨ ask_if_new_term_should_be_added
  | return(developer_feedback = {target_specs, proposed_changes, vocabulary_aligned})

λ gybis-spec-tend_analyze_impact(developer_feedback).
  ∀ target ∈ developer_feedback.target_specs:
    analyze(change_impact(target, developer_feedback.proposed_changes)) → impact(target)
    | check(cross_file_consistency(target, all_specs)) → consistency(target)
    | classify(developer_feedback.proposed_changes) → classification(target)  -- see _impact_classification
  | consolidate(impact, consistency, classification) → impact_report
  | return(impact_analysis = impact_report)

λ gybis-spec-tend_impact_classification(change).
  -- Classify each proposed change against the breaking/accretive/tooling-impact
  -- taxonomy. Refer to constructs_registry.accretion_vs_breaking_change and the
  -- language_ref §Modular specifications "Breaking changes" subsection. Surface
  -- the classification to the developer before applying changes.
  | change ∈ {
      remove_enum_value,
      remove_variant,
      narrow_when_set,
      remove_contract_demand,
      remove_contract_fulfilment,
      rename_field,
      rename_entity,
      rename_contract,
      change_contract_signature,
      remove_field,
      tighten_field_type,
      reduce_optional_to_required,
      remove_transitions_edge,
      remove_terminal_state,
      remove_actor_type,
      remove_surface_provides_operation
    }
    → breaking ∧ advice("prefer publishing under a new module name rather than mutating the existing module; consumers update at their own pace")
  | change ∈ {
      add_transitions_block_to_existing_entity,
      add_when_clause_to_existing_field,
      add_terminal_clause_to_existing_state,
      add_contract_demand,
      add_invariant_top_level,
      add_invariant_entity_level,
      promote_prose_invariant_to_expression_form,
      tighten_existing_requires_guard,
      narrow_existing_transition_graph
    }
    → tooling_impact ∧ advice("grammar preserved but downstream rules may stop checking; review every rule touching the affected entity or field; run gybis-allium-check after applying")
  | change ∈ {
      add_field,
      add_optional_field,
      add_variant,
      add_enum_value_to_inline_or_named_enum,
      add_entity,
      add_value_type,
      add_external_entity,
      add_relationship,
      add_projection,
      add_derived_value,
      add_trigger_external_stimulus,
      add_temporal_trigger,
      add_becomes_trigger,
      add_transitions_to_trigger,
      add_chained_trigger,
      add_trigger_emission,
      add_surface,
      add_surface_provides_operation_with_when_guard,
      add_surface_guarantee_prose,
      add_default_instance,
      add_config_parameter_with_default,
      add_expression_form_config_default,
      add_use_import,
      add_open_question,
      add_deferred_specification
    }
    → accretive ∧ advice("preserves existing consumers; safe to apply without coordination")
  | change ∈ {
      add_config_parameter_without_default,
      add_demanded_contract_signature_method
    }
    → breaking_for_direct_consumers ∧ advice("existing consumers must supply a value or implement the new signature; coordinate before applying or publish under new module name")
  | fallback: ¬ recognised(change) → unknown_classification ∧ advice("escalate to developer; do not apply without explicit approval")
  | return(classification = {category, advice})

λ gybis-spec-tend_invariant_promotion_path(invariant_candidate).
  -- Offer to promote prose @invariant (or comment) to expression-form
  -- invariant Name { expr } when the property is expressible as a single-
  -- point-in-time state predicate per constructs_registry.expressibility.
  | invariant_candidate.kind = prose_at_invariant_in_contract
    ∧ invariant_candidate.property ∈ {uniqueness, same_entity_field_relationship, value_bounds, structural_collection_relationship, subset_or_partition}
    → propose(promote_to_expression_form) with(suggested_brace_body)
      ∧ mark(classification = tooling_impact)
  | invariant_candidate.property ∈ {cross_instance_agreement, temporal_ordering, evaluation_function_contract, monotonicity, counterfactual}
    → retain_as_prose ∧ note("property is not expressible as state predicate; keep as @invariant in contract or as prose comment")
  | uncertain → ask_developer("Is this property checkable from current entity state alone, with no reference to history or other instances' behaviour?")

λ gybis-spec-tend_ambiguous_intent_fallback(developer_feedback).
  -- When developer intent is ambiguous, prefer inserting an open_question over
  -- guessing. open_question is a first-class construct surfaced by the checker
  -- as a warning, not a comment.
  | clarity_score(developer_feedback) < threshold
    → propose(insert(open question "<paraphrased_intent_or_decision_point>"))
      ∧ ask_developer("Intent unclear. Insert as open question for later resolution, or clarify now?")
  | clarity_score(developer_feedback) ≥ threshold
    → proceed_with_change

λ gybis-spec-tend_apply_changes(developer_feedback, impact_analysis).
  concrete_actions ≔ resolve_exact_actions(developer_feedback.proposed_changes)
  | ask_developer("Exact actions, concrete paths, operations, and expected effects: " ⊕ concrete_actions ⊕ ". Approve this invocation's actions? (yes/no)") → approval
  | approval = yes
    ? (approval_record ≔ record(invocation_id, concrete_actions, resolved_paths, operation_types, decision_timestamp)
       | approved_actions ≔ concrete_actions
       | human_approved ≔ true
       | resolved_write_scope ≔ concrete_paths(map(concrete_actions, target))
       | approval_scope ≔ resolved_write_scope
       | ∀ change ∈ approved_actions:
         apply(change, target_file) → upsert(target_file))
    : (return(changes_applied = false ∧ outcome = APPROVAL_DECLINED)
       ∧ deny_all_writes
       ∧ transition(APPLY_CHANGES → APPROVAL_DECLINED))
  | return(changes_applied = true)

λ gybis-spec-tend_verify_validity(x).
  verification_mode ≔ read_only_diagnostic | gybis-allium-gate.repair_mode ≔ disabled
  invoke(internal/gybis-allium-check(all_files)) → result_check ≔ result
  | invoke(internal/gybis-allium-analyse(specs/)) → result_analyse ≔ result
  | invoke(internal/gybis-allium-gate(specs/)) → result_gate ≔ result
  | result_check = zero_errors ∧ result_analyse = zero_issues ∧ result_gate = true
    → return(validity = true)
  | ¬(result_check ∧ result_analyse ∧ result_gate)
    → (return(validity = false ∧ owner_verification ≔ classify_verification_result(...))
       | new_correction → separate_authority_and_approval)

λ gybis-spec-tend_fixed_point_loop(state).
  state = VERIFY_VALIDITY
    → validity = true ∧ developer_satisfied = true
        ? transition(VERIFY_VALIDITY → COMPLETE)
        : (report(new_findings)
           ∧ clear(human_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
           ∧ transition(VERIFY_VALIDITY → APPROVAL_REQUIRED)
           ∧ loop_count ≔ loop_count ⊕ 1)

λ gybis-spec-tend_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without convergence")

λ gybis-spec-tend_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | changes_proposed ≔ card(developer_feedback.proposed_changes)
  | changes_applied ≔ changes_proposed
  | report("Pass " ⊕ pass_num ⊕ ": proposed=" ⊕ changes_proposed ⊕ " applied=" ⊕ changes_applied)

λ gybis-spec-tend_boundaries().
  ¬ modify(architecture.md)
  | ¬ modify(implementation)
  | ¬ modify(upstream/)
  | ¬ delete(specs/)

λ gybis-spec-tend_regression_contract(x).
  invariant: specs/ ∃ throughout
  | invariant: zero_errors ∧ zero_issues ∧ gybis-allium-gate = true at completion
  | invariant: all_modifications ⊆ specs/
  | invariant: no_specs_deleted (additions and mutations only)
  | invariant: ∀ change ∈ proposed_changes : classification ∈ {accretive, tooling_impact, breaking, breaking_for_direct_consumers, unknown_classification}
  | invariant: breaking_changes surface advice to publish under a new module name before application
  | invariant: ambiguous_intent → prefer open_question insertion over guessing

λ gybis-spec-tend_deliver(x).
  report: {changes_applied, owner_verification}
  | handoff: adjacent divergence → {owner_skill: /gybis-spec-weed, artifact: exact_changed_specs, reason: owned_specifications_changed, required_operation: diagnose_adjacent_boundary, blocking: false, approval_required: false_for_diagnosis}
  | parent = /gybis-weed → actual_terminal_outcome ≔ outcome if terminal; otherwise state if terminal; otherwise BLOCKED
      ∧ actual_handoffs ≔ all_handoffs_recorded_or_emitted_in_this_invocation
  | parent = /gybis-weed → return({outcome: actual_terminal_outcome, changes_applied: paths_written_in_this_invocation, handoffs: actual_handoffs})
  | return(outcome)