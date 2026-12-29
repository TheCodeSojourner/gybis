---
name: gybis-spec-propagate
kind: domain
description: Use for `/gybis-spec-propagate` or `/gs-propagate`.
disable-model-invocation: true
---

λ gybis-spec-propagate(x).
  purpose: Propagate architecture and specifications to implementation and test suite
  | input: architecture.md ∃, specs/**/*.allium ∃ ∧ valid | optional scope: {domain_concern | domain | all_specs} (default: all_specs)
  | output: Implementation code and test suite generated, consistent, passing, and supported by complete obligation evidence
  | report_contract: source snapshot, target snapshot, owner verification, and generated-evidence handoff
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: interactive
  | gate: architecture.md ∃ ∧ specs/**/*.allium ∃ ∧ gybis-allium-gate = true ∧ obligation_evidence_complete = true
  | parent = /gybis-weed: obligation_evidence_complete is a completion gate, not a precondition for creating missing tests or implementation

λ gybis-spec-propagate_authority(x).
  scope ≔ {source: architecture.md ∪ concrete(scope_files), target: approved_s1_implementation_paths ∪ approved_s1_test_paths,
    owned: target, create: resolved_approved_absent_targets, modify: resolved_approved_existing_targets,
    delete: ∅, rename: ∅, generated: declared_build_and_test_output, delivery: ∅}
  | source_scope ≔ scope.source | input_scope ≔ source_scope | target_scope ≔ scope.target | owned_artifacts ≔ target_scope
  | read_scope ≔ source_scope ∪ canonical(resolve_existing(target_scope)) | create_scope ≔ scope.create | modify_scope ≔ scope.modify
  | delete_scope ≔ rename_scope ≔ ∅ | write_scope ≔ create_scope ∪ modify_scope | canonical_write_scope ≔ canonical(write_scope)
  | source_write_scope ≔ ∅ ∧ unapproved_target ≔ unchanged ∧ cross_layer_write ≔ forbidden
  | scope.shape ∈ {exact_file, exact_glob, exact_directory_tree} ∧ directory_tree → declared_recursion
  | approval ≔ {action: {owner: /gybis-spec-propagate, operation, source, target, expected_effect},
    actions: approved_actions, paths: resolved_write_scope ≔ concrete_paths(target, scope_files, tests, implementation, snapshot_at_planning),
    types: operation_types, source_snapshot: source_snapshot_at_planning,
    record: {invocation_id, approved_actions, resolved_paths, operation_types, source_snapshot: source_snapshot_at_planning, decision_timestamp}}
  | approval_scope ≔ approval.paths | approval_record ≔ approval.record
  | human_approved → approval.record ≠ ∅ | ∀ action: action ∈ approval.actions ∧ stable(action, target, source)
  | approval.scope = approval.paths ∧ lifecycle = current_invocation | interrupted/new_target → stop ∧ replan ∧ renewed_approval
  | write: operation ∈ {create, modify} ∧ target ↦ declared_implementation_or_test_pattern
    ∧ (operation = create → target_absent)
    ∧ (operation = modify → target_was_read(current_invocation) ∧ target_snapshot_matches_approved_snapshot
       ∧ exact_approved_effect_application(target) ∧ ¬opaque_overwrite)
    ∧ canonical(target) ∈ canonical(resolved_write_scope)
    ∧ source_snapshot_matches_approved_snapshot ∧ target_snapshot_matches_approved_snapshot
    | undeclared/conflict/traversal/unapproved_effect → deny
  | deterministic_repair_classes ≔ ∅ | side_effectful(tool) → resolved_scope_check | read_only_label ≠ read_only_evidence
  | delegate/read_only_child → validate_child_authority ∧ child_write_scope = ∅ ∧ child_repair_mode = disabled
  | parent_approval → may_narrow_only | hidden/generated/new_target → explicit_authority_or_stop
  | VERIFYING ∨ RUNNING_TESTS → diagnostic_read_only ∧ owning_check.repair_mode = disabled ∧ deny(write)
  | failure → report({applied, failed, remaining}) ∧ reverify(applied) ∧ remaining_approval = ∅
  | repeated: effect_satisfied → no_write ∧ semantic_duplicate/marker → violation
  | generated_output_scope ≔ concrete(canonical(declared_build_and_test_output))
  | generated_output_scope.authorization ≔ approved_generated_output_scope
  | generated_output_not_authorized(source_write_scope) ∧ cleanup → explicit_operation
  | source_hash(source) unchanged | decline ∨ cancel → APPROVAL_DECLINED ∧ deny_all_writes
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required}
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE → owner_verification = PASS
  | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap ≔ {owner: /gybis-spec-propagate, target: exact_absent_target, operation: create_only, ownership_after: target_owner}

λ gybis-spec-propagate_loop_role(x).
  role: take_action(spec_to_tests)
  | meaning: project behavior from spec into executable test contract
  | evidence_policy: ∀ active_behavioral_obligation → map(concrete_verification_artifact ∧ specific_assertion_or_observation)
    ∧ verification_evidence_relevant_to(obligation) ∧ ¬sufficiency(label ∨ file_match ∨ unrelated_assertion ∨ aggregate_gate_alone)
    ∧ ¬meaningfully_testable(obligation) → document(reason ∧ applicable_alternative_verification)
    ∧ unclassified_or_unmapped(obligation) → unresolved ∧ halt_completion
  | suggested_next: review_generated_artifacts → invoke(/gybis-spec-weed)

λ gybis-spec-propagate_scope(x).
  type ∈ {domain_concern, domain, all_specs} | default: all_specs
  | domain_concern: single_concern_file | domain_concern ∈ domain
  | domain: all_files_in_domain | domain ∈ all_domains
  | all_specs: every_spec_all_domains

λ gybis-spec-propagate_resolution(domain, concern).
  | domain ∧ concern → scope_root ≔ <root>/specs/{domain}/{concern}.allium
  | domain ∧ ¬concern → scope_root ≔ <root>/specs/{domain}/
  | ¬domain ∧ ¬concern → scope_root ≔ <root>/specs/
  | "all" ∧ ¬domain → scope_root ≔ <root>/specs/
  | "all specs" ∧ ¬domain → scope_root ≔ <root>/specs/
  | scope_files ≔ recursive_files(scope_root, extension = .allium)
  | return({scope_root, scope_files})

λ gybis-spec-propagate_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference check failed")
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | preload: [internal/gybis-allium-normalize]
  | if(vocabulary.md ∃): preload(vocabulary.md) → vocab_terms ∧ vocab_available = true
  | read(internal/reference/allium-language-reference.md) → language_ref
  | read(internal/reference/allium-patterns.md) → patterns_ref
  | read(internal/reference/recommended-loops.md) → loops_ref
  | read(internal/reference/allium-constructs.md) → constructs_registry
  | verify(architecture.md ∃) ∨ halt("architecture.md not found")
  | invoke(gybis-spec-propagate_resolution(domain, concern)) → {scope_root, scope_files}
  | verify(scope_files ∃) ∨ halt("No .allium files in scope")
  | invoke(internal/gybis-allium-gate(scope_root)) = true ∨ halt("Specifications are invalid")
  | transition(INIT → STARTUP_CHECKS)

λ gybis-spec-propagate_mode(m).
  m ∈ {interactive}
  | default: interactive
  | mode_interactive: exact implementation and test target plans require human approval

λ gybis-spec-propagate_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {interactive} → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive}) → halt("Invalid mode selection")

λ gybis-spec-propagate_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, READING_ARCH, READING_SPECS, PLANNING_OBLIGATIONS, SYNTHESIZING_CODE, VERIFYING, RUNNING_TESTS, APPROVAL_REQUIRED, COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → READING_ARCH) only_if(startup_checks = true)
  | transition(READING_ARCH → READING_SPECS) only_if(architecture ∃)
  | transition(READING_SPECS → PLANNING_OBLIGATIONS) only_if(specifications ∃)
  | transition(PLANNING_OBLIGATIONS → SYNTHESIZING_CODE) only_if(obligations ∃)
  | transition(SYNTHESIZING_CODE → VERIFYING) only_if(code_generated = true)
  | transition(VERIFYING → RUNNING_TESTS) only_if(verification = true
      ∧ test_command_effects_complete = true
      ∧ effects_known
      ∧ concrete_generated_output_scope_authorized = true)
  | transition(VERIFYING → APPROVAL_REQUIRED) only_if(verification = false)
      ∧ clear(human_approved, target_plan_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
  | transition(RUNNING_TESTS → COMPLETE) only_if(test_suite_passes = true)
  | transition(RUNNING_TESTS → APPROVAL_REQUIRED) only_if(test_suite_passes = false)
      ∧ clear(human_approved, target_plan_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
  | transition(APPROVAL_REQUIRED → PLANNING_OBLIGATIONS) only_if(fresh_correction_plan ∃)
  | transition(APPROVAL_REQUIRED → COMPLETE_WITH_HANDOFFS) only_if(owner_handoff)
  | transition(APPROVAL_REQUIRED → BLOCKED) only_if(no_new_plan ∨ unresolved_failure)
  | transition(APPROVAL_REQUIRED → HALTED) only_if(unsafe_failure)

λ gybis-spec-propagate_tool_guard(state, tool, path).
  state = READING_ARCH ∨ state = READING_SPECS ∨ state = PLANNING_OBLIGATIONS
    → allow(read(path)) only_if(canonical_path(path) ∈ read_scope)
  | state = SYNTHESIZING_CODE
      ∧ human_approved = true
      ∧ approval_record ≠ ∅
      ∧ target_plan_approved = true
      ∧ action ∈ approved_actions
      ∧ action.operation ∈ {create, modify}
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ canonical_path(path) ∈ target_scope
      ∧ action.target = canonical_path(path)
      ∧ source_snapshot_matches_approved_snapshot
      ∧ target_snapshot_matches_approved_snapshot
    → allow(action.operation, path)
  | state ∈ {VERIFYING, RUNNING_TESTS}
      → allow(read(path)) only_if(canonical_path(path) ∈ read_scope)
      | allow(command) only_if(command_effects_complete = true
          ∧ effects_known
          ∧ all_effect_paths ⊆ generated_output_scope
          ∧ generated_output_scope ⊆ approved_generated_output_scope)
      | otherwise → deny(command ∨ write(path))
  | otherwise → deny(write(path))

λ gybis-spec-propagate_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-spec-propagate_read_architecture(x).
   read(architecture.md) → content ≔ content
   | parse(content.S1) → raw_context ≔ {
    programming_language_version,
    test_framework,
    build_system,
    paradigm_preference,
    package_manager,
    deployment_method,
    ci_cd,
    linter_formatter,
    interface_types,
    architectural_pattern,
    conventions,
       value_oriented_techniques,
       data_oriented_techniques,
       disallowed_patterns
     }
   | invoke(gybis-spec-propagate_interpret_architecture_context(raw_context)) → context
  | verify(context.programming_language_version ∃ ∧ context.test_framework ∃ ∧ context.build_system ∃)
       ∨ halt("architecture S1 is underspecified for propagation")
  | verify(compatible(context.test_framework, context.programming_language_version))
    ∨ halt("architecture S1 has incompatible test framework and language version")
  | verify(coherent(context.build_system, context.package_manager, context.ci_cd, context.deployment_method))
    ∨ halt("architecture S1 has incoherent build/package/deployment/tooling signals")
   | invoke(gybis-spec-propagate_orientation_guidance(context)) → orientation_guidance
   | return(architecture_context = context ∧ orientation_guidance = orientation_guidance)

λ gybis-spec-propagate_orientation_guidance(context).
  context.paradigm_preference ∈ {OOP, FP}
    ? selected_orientation ≔ context.paradigm_preference
    : selected_orientation ≔ unknown("missing paradigm_preference")
  | spec_implications:
    - OOP: data-shape emphasis on entities/objects, behavior composition via methods/services, boundary style via object contracts
    - FP: data-shape emphasis on immutable values, behavior composition via pure functions/pipelines, boundary style via function/data contracts
    - unknown: neutral_guidance ∧ unresolved_orientation_marker
  | language_guidance:
    - OOP: C++ (classes/RAII), C# (classes/interfaces/DI), Clojure (protocols/records + Java interop boundary)
    - FP: C++ (immutable values + composition), C# (records + pure functions/LINQ), Clojure (immutable maps + pure functions/transducers)
    - unknown: C++/C#/Clojure neutral defaults + unresolved marker
  | gaps: missing(paradigm_preference) → explicit_gap_report
  | orthogonality: error_model_style is a separate axis from FP/OOP orientation
  | return({selected_orientation, spec_implications, language_guidance, gaps})

λ gybis-spec-propagate_interpret_architecture_context(raw_context).
  raw_context.paradigm_preference ≔ paradigm_preference
  | raw_context.programming_language_version ≔ programming_language_version
  | raw_context.test_framework ≔ test_framework
  | raw_context.build_system ≔ build_system
  | raw_context.package_manager ≔ package_manager
  | raw_context.deployment_method ≔ deployment_method
  | raw_context.ci_cd ≔ ci_cd
  | raw_context.linter_formatter ≔ linter_formatter
  | raw_context.interface_types ≔ interface_types
  | raw_context.architectural_pattern ≔ architectural_pattern
  | raw_context.value_oriented_techniques ≔ value_oriented_techniques
  | raw_context.data_oriented_techniques ≔ data_oriented_techniques
  | raw_context.conventions ≔ conventions
  | raw_context.disallowed_patterns ≔ disallowed_patterns
  | interpretation(paradigm_preference) ≔ constrains(decomposition, state_ownership, dispatch_style, mutation_boundaries)
  | interpretation(build_system) ≔ constrains(module_organization, import_resolution, test_discovery)
  | interpretation(package_manager) ≔ constrains(dependency_resolution, version_locking, transitive_closure)
  | interpretation(deployment_method) ≔ constrains(runtime_environment, data_persistence, process_lifecycle)
  | interpretation(ci_cd) ≔ constrains(build_triggers, artifact_staging, rollback_semantics)
  | interpretation(linter_formatter) ≔ constrains(style_enforcement, type_checking, static_analysis_gates)
  | interpretation(interface_types) ≔ constrains(api_surface, serialization_format, versioning_strategy)
  | interpretation(architectural_pattern) ≔ constrains(layering, delegation_chains, module_boundaries)
  | interpretation(value_oriented_techniques) ≔ constrains(immutability, value_semantics, explicit_transformations, pure_helpers)
  | interpretation(data_oriented_techniques) ≔ constrains(data_layout, iteration_shape, batch_processing, data_flow_first_organization)
  | interpretation(conventions) ≔ compatibility_bucket_for(project_specific_rules_not_captured_elsewhere)
  | interpretation(disallowed_patterns) ≔ blacklist(hidden_mutation, inheritance_bias, stateful_service_objects, object_lifecycle_centric_design)
  | return(architecture_context ≔ {
    programming_language_version: programming_language_version,
    test_framework: test_framework,
    build_system: build_system,
    paradigm_preference: paradigm_preference,
    package_manager: package_manager,
    deployment_method: deployment_method,
    ci_cd: ci_cd,
    linter_formatter: linter_formatter,
    interface_types: interface_types,
    architectural_pattern: architectural_pattern,
      conventions: conventions,
      value_oriented_techniques: value_oriented_techniques,
      data_oriented_techniques: data_oriented_techniques,
      disallowed_patterns: disallowed_patterns
    })

λ gybis-spec-propagate_read_specifications(x).
  ∀ spec_file ∈ scope_files:
    read(spec_file) → content ≔ content
    | parse(content) → spec_item
    | collect(spec_item) → specifications
  | return(specifications)

λ gybis-spec-propagate_normalize_obligations(specifications).
  invoke(internal/gybis-allium-normalize(scope_root)) → {envelopes, counts}
  | plan_envelopes ≔ {e | e ∈ envelopes ∧ e.source = "plan"}
  | report("Normalized: plan=" ⊕ counts.plan ⊕ " check=" ⊕ counts.check ⊕ " uncoded=" ⊕ counts.uncoded)
  | ∀ envelope ∈ plan_envelopes:
    obligation ≔ {
      id: envelope.id,
      category: strip_prefix(envelope.kind, "plan:"),
      description: envelope.message,
      source_construct: envelope.source_construct,
      source_span: envelope.span,
      detail: envelope.detail,
      dependencies: envelope.dependencies
    }
    | index(obligation, by: id) → obligations_map[obligation.id]
  | coverage_matrix ≔ build_coverage_matrix(obligations_map, specifications)
  | verify(∀ obligation ∈ obligations_map: coverage_matrix[obligation.id] ≠ ∅)
    ∨ halt("Strict spec coverage failed: at least one obligation has no generated test target")
  | return(obligations ≔ obligations_map ∧ coverage_matrix ≔ coverage_matrix)

λ gybis-spec-propagate_construct_synthesis(spec_construct, architecture_context).
  spec_construct matches registry entry → emit(constructs_registry.Synthesis[entry])
  | constraint: language_ref ∈ context
  | constraint: synthesis_respects(
  architecture_context.paradigm_preference,
      architecture_context.value_oriented_techniques,
      architecture_context.data_oriented_techniques,
      architecture_context.conventions,
      architecture_context.disallowed_patterns
    )

λ gybis-spec-propagate_obligation_synthesis(obligation, architecture_context).
  obligation.category ∈ {entity_fields, entity_optional}
    → emit(shape_test) verifying(field_presence, type, optionality)
  | obligation.category = when_set
    → emit(transition_test) asserting(field_set_on_entry_to_when_set)
  | obligation.category = when_clear
    → emit(transition_test) asserting(field_cleared_on_exit_from_when_set)
  | obligation.category = when_access_guard
    → emit(access_test) asserting(field_unreachable_outside_qualifying_state)
  | obligation.category = derived_when_inferred
    → emit(derived_value_test) asserting(presence_matches_inferred_intersection)
  | obligation.category = transition_edge
    → if ∃ paired ∈ obligations : paired.category = transition_rejected ∧ paired.source_construct = obligation.source_construct
        then emit(combined_guard_test) asserting(declared_edge_reachable_via_some_rule ∧ rules_cannot_produce_off_graph_transitions)
              with(evidence_mappings = {obligation → relevant_assertions, paired → relevant_assertions})
        else emit(rule_exercise_test) asserting(declared_edge_reachable_via_some_rule)
  | obligation.category = transition_rejected
    → if ∃ paired ∈ obligations : paired.category = transition_edge ∧ paired.source_construct = obligation.source_construct
        then skip  -- already emitted by paired transition_edge above
        else emit(negative_test) asserting(rules_cannot_produce_off_graph_transitions)
  | obligation.category = transition_terminal
    → emit(terminal_test) asserting(no_outbound_transition_from_terminal_state)
  | obligation.category = sum_type_variant
    → emit(variant_creation_and_handling_test) asserting(creation_via_variant_name ∧ dispatch_in_handlers)
  | obligation.category = variant_exhaustive
    → emit(exhaustiveness_test) asserting(base_entity_triggers_handle_all_variants)
  | obligation.category = type_guard_required
    → emit(guard_test) asserting(variant_specific_fields_unreachable_outside_guard)
  | obligation.category = surface_actor
    → emit(access_control_test) asserting(only_specified_actor_can_invoke)
  | obligation.category = surface_provides
    → emit(visibility_test) asserting(operation_appears_iff_when_condition_holds)
  | obligation.category = surface_guarantee
    → emit(contract_test) asserting(named_boundary_property_holds_across_operations)
  | obligation.category = surface_timeout
    → emit(scheduled_handler_test) asserting(temporal_rule_fires_per_surface_context_instance)
  | obligation.category ∈ {surface_contract_demand, surface_contract_fulfilment}
    → emit(integration_test) asserting(contract_signature_and_invariants_honoured_at_boundary)
  | obligation.category = contract_signature
    → emit(signature_conformance_test) asserting(implementation_matches_declared_types)
  | obligation.category = contract_invariant
    → emit(invariant_test) asserting(prose_property_holds_across_signatures)
  | obligation.category = config_default
    → emit(configuration_test) asserting(parameter_has_declared_default_when_unset)
  | obligation.category = given_binding
    → emit(resolution_test) asserting(given_instance_available_to_every_rule_in_module)
  | obligation.category = default_instance
    → emit(seed_test) asserting(default_entity_available_unconditionally)
  | obligation.category = rule_success
    → emit(rule_test) asserting(rule_succeeds_when_all_preconditions_met)
  | obligation.category = invariant
    → emit(invariant_test) asserting(property_holds_after_every_state_changing_rule)
  | constraint: emitted_tests_respect(
      architecture_context.paradigm_preference,
      architecture_context.value_oriented_techniques,
      architecture_context.data_oriented_techniques,
      architecture_context.conventions,
      architecture_context.disallowed_patterns
    )
  | each_emitted_test: map(obligation → test_case ∧ relevant_assertion_or_observation)
  | fallback: ¬recognised_category → record(unresolved_obligation ∧ evidence_needed)
    ∧ ¬emit(generic_coverage_test_as_sufficient_evidence)
  | strict_rule: complete_only_if(each_active_behavioral_obligation_has_relevant_evidence ∨ documented_nonapplicability_with_alternative_verification)
    ∧ otherwise(halt("Spec obligation evidence is incomplete"))

λ gybis-spec-propagate_synthesize_code(architecture_context, specifications, obligations).
  ∀ spec ∈ specifications:
    ∀ construct ∈ spec.constructs:
      invoke(gybis-spec-propagate_construct_synthesis(construct, architecture_context)) → code_fragment
    | constrain(code_fragment,
        architecture_context.paradigm_preference,
        architecture_context.value_oriented_techniques,
        architecture_context.data_oriented_techniques,
        architecture_context.conventions,
        architecture_context.disallowed_patterns
      ) → styled_code
    | organize(styled_code, architecture_context.build_system) → organized_code
    | collect(organized_code) → implementation_code
  | structure(implementation_code, architecture_context) → structured_implementation
  | propagate(orientation_guidance, into={implementation_code, test_suite})
  | ∀ obligation ∈ obligations:
    invoke(gybis-spec-propagate_obligation_synthesis(obligation, architecture_context)) → test_fragment
    | associate(test_fragment ∧ specific_assertions_or_observations, obligation) → evidence_mapping
    | constrain(test_fragment,
        architecture_context.paradigm_preference,
        architecture_context.value_oriented_techniques,
        architecture_context.data_oriented_techniques,
        architecture_context.conventions,
        architecture_context.disallowed_patterns
      ) → styled_test
    | organize(styled_test, architecture_context.test_framework) → organized_test
    | collect(organized_test) → test_suite
    | collect(evidence_mapping) → evidence_registry
  | return(implementation_code = structured_implementation, test_suite = test_suite, evidence_registry = evidence_registry)

λ gybis-spec-propagate_write_implementation(implementation_code, test_suite).
  invoke(resolve_s1_declared_paths(architecture_context, implementation_code, test_suite)) → exact_target_plan
  | exact_target_plan ⊆ target_scope ∧ exact_target_plan = resolve_canonical_exact_files(exact_target_plan)
  | ∀ action ∈ exact_target_plan.actions:
      action.operation = modify
        ? (read(action.target) → existing_target_content
           | action.approved_existing_snapshot ≔ snapshot(existing_target_content)
           | action.expected_effect ≔ exact_nonopaque_patch(existing_target_content, action.payload))
        : true
  | source_snapshot_at_planning ≔ snapshot(source_scope)
  | ask_developer("Approve exact implementation/test targets, operations, and effects for this invocation? " ⊕ exact_target_plan) → approval
  | approval = yes ∨ transition(SYNTHESIZING_CODE → APPROVAL_DECLINED)
  | human_approved ≔ true
  | approved_actions ≔ exact_target_plan.actions
  | resolved_write_scope ≔ concrete_paths(exact_target_plan.paths)
  | approval_scope ≔ resolved_write_scope
  | target_plan_approved ≔ true
  | approval_record ≔ record(invocation_id, approved_actions, resolved_write_scope, exact_target_plan.operation_types, source_snapshot_at_planning, decision_timestamp)
  organize(implementation_code) → grouped_by_module
  | ∀ module ∈ grouped_by_module:
    resolve_preapproved_path(module, exact_target_plan) → target_path
    | action ≔ exact_action(target_path)
    | source_snapshot_matches_approved_snapshot ∧ target_snapshot_matches_approved_snapshot
    | action.operation = create
        ? create(target_path, module)
        : apply_exact_patch(target_path, action.expected_effect)
  | organize(test_suite) → grouped_tests_by_module
  | ∀ test_module ∈ grouped_tests_by_module:
    resolve_preapproved_path(test_module, exact_target_plan) → test_path
    | action ≔ exact_action(test_path)
    | source_snapshot_matches_approved_snapshot ∧ target_snapshot_matches_approved_snapshot
    | action.operation = create
        ? create(test_path, test_module)
        : apply_exact_patch(test_path, action.expected_effect)
  | return(code_generated = true)

λ gybis-spec-propagate_verify_implementation(architecture_context, specifications, obligations, test_suite, evidence_registry).
  verification_mode ≔ read_only_diagnostic | verification_write → forbidden
  verify(code_conforms_to(specifications)) → conformance_check ≔ result
  | verify(code_respects_architecture(architecture_context)) → architecture_check ≔ result
  | verify(code_respects_paradigm_preference(architecture_context.paradigm_preference)) → paradigm_check ≔ result
  | verify(code_respects_value_techniques(architecture_context.value_oriented_techniques)) → value_check ≔ result
  | verify(code_respects_data_techniques(architecture_context.data_oriented_techniques)) → data_check ≔ result
  | verify(code_avoids(architecture_context.disallowed_patterns)) → anti_pattern_check ≔ result
  | ∀ obligation ∈ obligations:
    verify(∃ evidence_mapping ∈ evidence_registry, relevant_to(evidence_mapping, obligation)
      ∧ concrete_artifact(evidence_mapping) ∧ specific_assertion_or_observation(evidence_mapping))
      ∨ verify(∃ alternative_verification ∈ evidence_registry,
        documented_nonapplicability(alternative_verification, obligation)
          ∧ applicable_alternative_verification(alternative_verification))
      → obligation_has_evidence
    | collect(obligation_has_evidence) → evidence_coverage
  | obligation_evidence_complete ≔ ∀ evidence_coverage, evidence_coverage = true
    ∧ test_suite.contains_no_unmapped_generated_tests = true
    ∧ no_unclassified_or_unmapped_obligations
  | conformance_check = true ∧ architecture_check = true ∧ paradigm_check = true ∧ value_check = true ∧ data_check = true ∧ anti_pattern_check = true ∧ obligation_evidence_complete = true
    → return(verification = true)
  | ¬(conformance_check ∧ architecture_check ∧ paradigm_check ∧ value_check ∧ data_check ∧ anti_pattern_check ∧ obligation_evidence_complete)
    → return(verification = false)

λ gybis-spec-propagate_resolve_test_command(architecture_context).
  architecture_context.test_framework ∃
    ? infer_test_command(architecture_context.test_framework, architecture_context.build_system, architecture_context.package_manager) → test_command
    : infer_test_command_from_repository_conventions() → test_command
  | test_command ∃
    ? return(test_command = test_command)
    : halt("Unable to resolve test command from architecture S1 or repository conventions")

λ gybis-spec-propagate_prepare_test_execution(architecture_context).
  invoke(gybis-spec-propagate_resolve_test_command(architecture_context)) → test_command
  | classify_and_resolve_effects(test_command) → command_effects
  | command_effects.complete = true ∧ command_effects.effects_known = true
      ∨ (effects_unknown → deny(test_command) ∧ transition(VERIFYING → APPROVAL_REQUIRED))
  | concrete_generated_output_scope ≔ concrete(canonical(command_effects.output_paths))
  | concrete_generated_output_scope ≠ ∅
      ∧ concrete_generated_output_scope ⊆ canonical(declared_build_and_test_output)
      ∧ concrete_generated_output_scope ∩ (canonical(source_scope) ∪ canonical(target_scope)) = ∅
      ∨ deny(test_command)
  | ask_human("Authorize exact read-only-test generated output scope " ⊕ concrete_generated_output_scope ⊕ "? [yes/no]") → decision
  | decision = yes ∨ (deny(test_command) ∧ transition(VERIFYING → APPROVAL_REQUIRED))
  | approved_generated_output_scope ≔ concrete_generated_output_scope
  | generated_output_approval_record ≔ {invocation_id, command: test_command, generated_output_scope, decision_timestamp}
  | test_command_effects_complete ≔ true | effects_known ≔ true
  | concrete_generated_output_scope_authorized ≔ true
  | return({test_command, generated_output_scope: approved_generated_output_scope})

λ gybis-spec-propagate_run_tests(architecture_context).
  concrete_generated_output_scope_authorized
    ? use({test_command, generated_output_scope: approved_generated_output_scope})
    : invoke(gybis-spec-propagate_prepare_test_execution(architecture_context))
        → {test_command, generated_output_scope}
  | classify_and_resolve_effects(test_command) → command_effects
  | command_effects.complete = true ∧ command_effects.effects_known = true
      ∨ (effects_unknown → deny(test_command) ∧ transition(RUNNING_TESTS → APPROVAL_REQUIRED)
          ∧ clear(human_approved, target_plan_approved, approved_actions, approval_record, approval_scope, resolved_write_scope))
  | generated_output_scope ≔ concrete(canonical(command_effects.output_paths))
  | generated_output_scope = approved_generated_output_scope
      ∧ all_effect_paths ⊆ generated_output_scope
      ∧ generated_output_scope ∩ (source_scope ∪ target_scope) = ∅
      ∨ deny(test_command)
  | state ∈ {VERIFYING, RUNNING_TESTS}
      ∧ command_effects_complete = true
      ∧ effects_known
      ∧ all_effect_paths ⊆ generated_output_scope
      → run(test_command) → test_result
  | test_result.exit_code = 0
    ? return(test_suite_passes = true ∧ test_failure_report = ∅)
    : return(test_suite_passes = false ∧ test_failure_report = summarize(test_result.output))

λ gybis-spec-propagate_core_op(x).
  transition(READING_ARCH → READING_SPECS)
  | invoke(gybis-spec-propagate_read_architecture) → architecture_context
  | invoke(gybis-spec-propagate_read_specifications) → specifications
  | transition(READING_SPECS → PLANNING_OBLIGATIONS)
  | invoke(gybis-spec-propagate_normalize_obligations(specifications)) → obligations
  | transition(PLANNING_OBLIGATIONS → SYNTHESIZING_CODE)
  | invoke(gybis-spec-propagate_synthesize_code(architecture_context, specifications, obligations)) → (implementation_code, test_suite, evidence_registry)
  | invoke(gybis-spec-propagate_write_implementation(implementation_code, test_suite)) → code_generated
  | transition(SYNTHESIZING_CODE → VERIFYING)
  | invoke(gybis-spec-propagate_verify_implementation(architecture_context, specifications, obligations, test_suite, evidence_registry)) → verification
  | include(orientation_output: architecture_context.orientation_guidance)
  | verification = true
    ? (invoke(gybis-spec-propagate_prepare_test_execution(architecture_context))
       | transition(VERIFYING → RUNNING_TESTS)
       | invoke(gybis-spec-propagate_run_tests(architecture_context)) → (test_suite_passes, test_failure_report)
       | test_suite_passes = true
         ? transition(RUNNING_TESTS → COMPLETE)
         : (report("Tests failed during propagation: " ⊕ test_failure_report)
            ∧ clear(human_approved, target_plan_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
            ∧ transition(RUNNING_TESTS → APPROVAL_REQUIRED)
            ∧ report(applied_targets, failed_action, remaining_actions)
            ∧ remaining_approval = ∅))
    : (report(new_findings)
       ∧ clear(human_approved, target_plan_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
       ∧ transition(VERIFYING → APPROVAL_REQUIRED)
       ∧ new_correction → separate_authority_and_approval)
  | on_loop_back: loop_count ≔ loop_count ⊕ 1

λ gybis-spec-propagate_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-spec-propagate_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | obligations ≔ card(obligations)
  | tests_generated ≔ card(test_suite)
  | report("Pass " ⊕ pass_num ⊕ ": obligations=" ⊕ obligations ⊕ " tests_generated=" ⊕ tests_generated ⊕ " test_suite_passes=" ⊕ test_suite_passes)

λ gybis-spec-propagate_boundaries().
  ¬ modify(architecture.md ∨ specs/**/*.allium ∨ upstream/)

λ gybis-spec-propagate_limitations(x).
  architecture.md remains read_only_input
  | S1_source_of_truth ≔ {lambda-arch-distill.md}
  | this_skill_expects(S1.programming_language_version, S1.test_framework, S1.build_system, S1.paradigm_preference)
  | this_skill_now_expects(
      S1.value_oriented_techniques,
      S1.data_oriented_techniques,
      S1.disallowed_patterns
    ) as additional_style_guidance when architectural_style matters
  | absent_style_guidance → proceed_with_defaults
  | note: updating_this_skill_does_not_create_or_backfill_that_schema_in_architecture.md

λ gybis-spec-propagate_regression_contract(x).
  invariant: architecture.md ∃ ∧ scope_files ∃ ∧ scope_files ⊆ specs/**/*.allium ∧ ¬modify(architecture.md ∨ specs/**/*.allium) throughout
  | invariant: absent approved target at INIT → created target at completion
  | invariant: existing approved target at INIT → exact snapshot → approved modify only → consistent_with(specs, arch) at completion
  | invariant: ∀ active_behavioral_obligation ∈ obligations, ∃ relevant(concrete_verification_artifact ∧ specific_assertion_or_observation) at completion
  | invariant: ∀ documented_nonapplicability, reason ∧ applicable_alternative_verification ∃ at completion
  | invariant: ∀ unclassified_or_unmapped_obligation, completion = blocked

λ gybis-spec-propagate_deliver(x).
  report: {obligations_total, evidence_mappings, documented_nonapplicability, unresolved_obligations, implementation_status}
  | handoff: run /gybis-spec-weed to verify spec-code alignment
  | parent = /gybis-weed → actual_terminal_outcome ≔ outcome if terminal; otherwise state if terminal; otherwise BLOCKED
      ∧ actual_handoffs ≔ all_handoffs_recorded_or_emitted_in_this_invocation
  | parent = /gybis-weed → return({outcome: actual_terminal_outcome, changes_applied: paths_written_in_this_invocation,
      approval_records: actual_records_for_applied_actions, handoffs: actual_handoffs})
  | return(outcome)
  | invariant: ∀ active_behavioral_obligation ∈ obligations, evidence_mapping ∨ documented_nonapplicability_with_alternative_verification at completion
  | invariant: ∀ evidence_mapping, artifact_and_specific_assertion_or_observation_relevant_to(obligation) at completion
  | invariant: unresolved_obligations = ∅ at completion
  | invariant: test_suite_passes = true at completion (strict gate)
  | invariant: ¬complete_when_tests_fail
