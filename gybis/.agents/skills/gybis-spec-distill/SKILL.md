---
name: gybis-spec-distill
kind: domain
description: Use for `/gybis-spec-distill` or `/gs-distill`.
disable-model-invocation: true
---

λ gybis-spec-distill(x).
  purpose: distill Allium specifications from existing implementation, organized by domain
  | input: implementation source code (any language, including test files)
  | output: specs/{domain}/*.allium files valid per invoke(internal/gybis-allium-gate, specs/)
  | report_contract: source snapshot, target snapshot, provenance, inferred semantics, owner VerificationReport
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: interactive
  | gate: implementation ∃ ∧ specs/{domain}/*.allium ¬∃

λ gybis-spec-distill_authority(x).
  scope ≔ {input: resolved_implementation_files ∪ resolved_test_files, read: input ∪ vocabulary.md,
    owned: resolved_new_specs/{domain}/*.allium, output: resolved_new_specs/{domain}/*.allium,
    create: resolved_new_specs/{domain}/*.allium, modify: ∅, delete: ∅, rename: ∅,
    generated: generated_specs_only, delivery: ∅} | source_write_scope ≔ ∅ ∧ cross_layer_write ≔ forbidden
  | input_scope ≔ scope.input | output_scope ≔ scope.output | owned_artifacts ≔ output_scope | read_scope ≔ scope.read
  | source_scope ≔ input_scope ∪ (vocabulary_available ? {vocabulary.md} : ∅)
  | create_scope ≔ scope.create | modify_scope ≔ delete_scope ≔ rename_scope ≔ ∅
  | write_scope ≔ create_scope | canonical_write_scope ≔ canonical(write_scope)
  | approval ≔ {action: {owner: /gybis-spec-distill, operation: create, source: input_scope, target, expected_effect},
    actions: approved_actions, paths: resolved_write_scope ≔ concrete_paths(output_scope, snapshot_at_planning),
    types: operation_types, source_snapshot: source_snapshot_at_planning,
    record: {invocation_id, approved_actions, resolved_paths, operation_types, source_snapshot: source_snapshot_at_planning, decision_timestamp}}
  | approval_scope ≔ approval.paths | approval_record ≔ approval.record
  | human_approved → approval.record ≠ ∅ | ∀ action: action ∈ approval.actions ∧ stable(action, target, input)
  | scope.shape ∈ {exact_file, exact_glob, exact_directory_tree} ∧ directory_tree → declared_recursion
  | approval.scope = approval.paths ∧ lifecycle = current_invocation | interrupted/new_target → stop ∧ replan ∧ renewed_approval
  | write: operation = create ∧ target ↦ specs/{domain}/*.allium ∧ target_absent
    ∧ canonical(target) ∈ canonical(resolved_write_scope)
    ∧ target_snapshot_matches_approved_snapshot ∧ source_snapshot_matches_approved_snapshot
    | otherwise → deny_or_handoff(/gybis-spec-tend)
  | bootstrap ≔ {owner: /gybis-spec-distill, target: exact_new_spec, when: target_absent_at_start,
    operation: create_only, ownership_after: /gybis-spec-tend} | existing_target/append → halt_or_handoff
  | deterministic_repair_classes ≔ ∅ | post_validation_change → separate_authority_and_approval
  | side_effectful(tool) → resolved_scope_check | delegate/read_only_child → child_write_scope = ∅ ∧ child_repair_mode = disabled
  | parent_approval → may_narrow_only | hidden/generated/new_target → explicit_authority_or_stop
  | VALIDATING → diagnostic_read_only ∧ owning_check.repair_mode = disabled ∧ deny(write)
  | failure → report({applied, failed, remaining}) ∧ reverify(applied) ∧ remaining_approval = ∅
  | repeated: effect_satisfied ∨ target_exists → halt_or_handoff ∧ semantic_duplicate/marker → violation
  | source_hash(input) unchanged | cleanup_generated → explicit_operation
  | decline ∨ cancel → APPROVAL_DECLINED ∧ deny_all_writes
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required}
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE → owner_verification = PASS
  | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED

λ gybis-spec-distill_loop_role(x).
  role: loop_entry(code_first)
  | meaning: distill captures observed behavior into durable specification context
  | suggested_next: review(intended_vs_accidental_behavior) → invoke(/gybis-spec-propagate) → run_tests_against_existing_code → invoke(/gybis-spec-weed)

λ gybis-spec-distill_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-ref-check) → halt_on(false)
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | preload: [internal/gybis-allium-check, internal/gybis-allium-gate]
  | if(vocabulary.md ∃): preload(vocabulary.md) → vocab_terms ∧ vocab_available = true
  | read(internal/reference/allium-language-reference.md) → language_ref
  | read(internal/reference/allium-patterns.md) → patterns_ref
  | read(internal/reference/recommended-loops.md) → loops_ref
  | read(internal/reference/allium-constructs.md) → constructs_registry
  | precondition: implementation ∃ ∧ (specs/ ¬∃ ∨ ¬∃file ∈ specs/** matching(*.allium))
  | scan(codebase) → files_found ∨ halt("no implementation found")

λ gybis-spec-distill_mode(m).
  interaction_modes: {interactive}
  | default: interactive
  | rationale: the exact generated specification targets require current-invocation approval
  | implication: optional_refinement_decisions_are_resolved_by_analysis, mandatory_tightening_pass_before_complete, mandatory_quality_pass_before_complete, optional_strict_cleanliness_refinement_available

λ gybis-spec-distill_cleanliness_policy(c).
  strict_cleanliness: {off, on}
  | default: on
  | on_implies: execute_optional_unreachable_trigger_info_refinement_once
  | off_implies: skip_optional_unreachable_trigger_info_refinement

λ gybis-spec-distill_mode_gate(state, mode).
  state = INIT ∧ mode = interactive → transition(STARTUP_CHECKS)
  | precondition_holds: mode ∈ interaction_modes

λ gybis-spec-distill_state_machine(state, action).
  state ∈ {INIT, STARTUP_CHECKS, READING_CODE, ANALYSING, SYNTHESIZING_SPECS, TIGHTENING, QUALITY, CLEANLINESS_REFINEMENT, VALIDATING, APPROVAL, COMMITTING, PERSISTED_VERIFYING, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | transition(INIT, startup) → STARTUP_CHECKS
  | transition(STARTUP_CHECKS, verify_ok) → READING_CODE
  | transition(STARTUP_CHECKS, verify_fail) → HALTED
  | transition(READING_CODE, code_read) → ANALYSING
  | transition(ANALYSING, analysis_complete) → SYNTHESIZING_SPECS
  | transition(SYNTHESIZING_SPECS, draft_specs_ready ∧ no_persisted_specs) → TIGHTENING
  | transition(TIGHTENING, tightening_complete) → QUALITY
  | transition(QUALITY, quality_complete) → CLEANLINESS_REFINEMENT
  | transition(QUALITY, quality_complete ∧ ¬strict_cleanliness_requested) → VALIDATING
  | transition(CLEANLINESS_REFINEMENT, cleanliness_refinement_complete) → VALIDATING
  | transition(VALIDATING, draft_specs_valid) → APPROVAL
  | transition(VALIDATING, errors_found) → COMPLETE_WITH_HANDOFFS
  | transition(APPROVAL, human_approved = true ∧ approval_record ≠ ∅) → COMMITTING
  | transition(APPROVAL, human_declined = true) → APPROVAL_DECLINED
  | transition(COMMITTING, specs_created = true) → PERSISTED_VERIFYING
  | transition(PERSISTED_VERIFYING, persisted_specs_valid = true) → COMPLETE
  | transition(PERSISTED_VERIFYING, persisted_specs_valid = false) → COMPLETE_WITH_HANDOFFS

λ gybis-spec-distill_tighten_specs(spec_content).
  action: mandatory_warning_reduction_pass
  | step1: analyze(spec_content) → warning_surface_map
  | step2: reduce(warning_surface_map) → tightened_spec_content
  | step3: preserve(semantic_equivalence) ∧ minimize(unreachable_trigger_diagnostics)
  | output: tightened_spec_content
  | constraint: executed exactly once before completion

λ gybis-spec-distill_quality_pass(spec_content).
  action: mandatory_focused_quality_pass
  | step1: analyze(spec_content) → info_diagnostic_map
  | step2: target(info_diagnostic_map, info_level_unused_field_diagnostics)
  | step3: apply(minimal_local_surfaces ∧ internal_event_chaining) → quality_adjusted_spec_content
  | step4: preserve(domain_layout) ∧ preserve(semantic_equivalence)
  | output: quality_adjusted_spec_content
  | constraint: executed exactly once before completion

λ gybis-spec-distill_cleanliness_refinement(spec_content).
  action: optional_strict_cleanliness_refinement
  | step1: analyze(spec_content) → info_diagnostic_map
  | step2: target(info_diagnostic_map, unreachable_trigger_info_diagnostics_only)
  | step3: reduce(targeted_diagnostics) → cleanliness_adjusted_spec_content
  | step4: preserve(domain_layout) ∧ preserve(semantic_equivalence)
  | output: cleanliness_adjusted_spec_content
  | constraint: executed_at_most_once ∧ only_when(strict_cleanliness_requested)

λ gybis-spec-distill_tool_guard(state, tool, path).
  read_allowed: ∀state ∈ {READING_CODE, ANALYSING, VALIDATING} ∧ canonical_path(path) ∈ read_scope
  | state ∈ {SYNTHESIZING_SPECS, TIGHTENING, QUALITY, CLEANLINESS_REFINEMENT, VALIDATING, APPROVAL, PERSISTED_VERIFYING} → allow(read(path)) only_if(canonical_path(path) ∈ read_scope) ∧ deny(write(path))
  | write_allowed: state = COMMITTING ∧ operation = create ∧ action ∈ approved_actions
      ∧ canonical_path(path) ∈ resolved_write_scope ∧ path_absent = true ∧ exact_action_approved = true
      ∧ source_snapshot_matches_approved_snapshot ∧ target_snapshot_matches_approved_snapshot
  | deny_write: otherwise
  | constraint: ¬mutate(implementation) ∨ ¬mutate(existing_files_outside_specs)

λ gybis-spec-distill_pre_tool_check(state, tool, path).
  enforce(tool_guard(state, tool, path)) → permit(tool) ∨ halt("tool not permitted in this state")

λ gybis-spec-distill_read_code(x).
  action: read_all_implementation_files_including_tests
  | step1: recursively_list(codebase) → files
  | step1.1: classify(files, production_or_test) → categorized_files
  | step2: ∀file ∈ files: read(file) → code_content
  | step3: classify(file_type) → language_specific_handling
  | output: {file_path → source_code, file_path → file_role(production_or_test)}
  | constraint: read-only access
  | precondition: implementation ∃

λ gybis-spec-distill_analyse_code(code_content).
  action: extract_patterns_and_contracts
  | step1: parse(code) → abstract_syntax_tree
  | step2: extract(types, functions, classes, modules) → entities
  | step3: identify(contracts, invariants, preconditions, postconditions) → behavioral_specs
  | step4: recognize(patterns, protocols, relationships) → architectural_patterns
  | step5: analyze(test_files_as_implementation_inputs) → behavioral_examples ∧ edge_case_evidence
  | step6: infer(test_cases, edge_cases, error_handling) → test_obligations
  | step7: classify(source_patterns) → allium_construct_map  -- see distill_construct_recognition
  | step8: classify_domains(entities, patterns) → domain_map  -- see distill_domain_classification
  | output: {entities → contracts, patterns → implications, test_artifacts → behavioral_examples, obligations → test_cases, source_pattern → allium_construct, entity_or_pattern → domain}
  | constraint: read-only operation

λ gybis-spec-distill_domain_classification(entities, patterns).
  action: identify_and_classify_domain_for_each_specification
  | step1: ∀entity ∈ entities: infer(context, module_hierarchy, package_name) → entity.domain
  | step2: ∀pattern ∈ patterns: infer(context, architectural_scope) → pattern.domain
  | step3: domain_inference_rules:
      package_structure_hierarchy ∨ module_namespace ∨ feature_boundaries ∨ service_partition
      → canonical_domain_name
  | step4: normalization_rule: domain ≔ lowercase(domain).replace(/[\-\s]+/, "_")
  | step5: fallback_rule: ¬recognized_domain → domain ≔ "core"
  | step6: consistency_rule: entity_X_always_maps_to_domain_Y (memoized per analysis_session)
  | output: {entity → domain, pattern → domain}
  | constraint: deterministic; same input → same domain mapping

λ gybis-spec-distill_domain_granularity(analysis, spec_set).
  action: determine_whether_domain_refinement_must_continue_automatically
  | step1: detect(single_domain_output) ∧ detect(only_core_output) → coarse_output_candidate
  | step2: infer(distinguishable_subdomains, from module_hierarchy ∨ package_name ∨ feature_boundaries ∨ service_partition ∨ test_evidence) → candidate_domains
  | step3: coarse_output_candidate ∧ count(candidate_domains) > 1 → granularity_insufficient
  | step4: granularity_insufficient → required_refinement_domains ≔ candidate_domains
  | step5: ¬granularity_insufficient → granularity_sufficient
  | output: {granularity_state, required_refinement_domains}
  | constraint: refinement_decision_is_automatic ∧ ¬prompt_user_for_optional_second_pass

λ gybis-spec-distill_construct_recognition(source_pattern).
  source_pattern matches Cues entry → construct ≔ constructs_registry[entry]
  | classification_rules:
      relationship_must_reference_this_via_with
      ∧ filter_must_use_where_without_this
      ∧ dot_methods_restricted_to({count, any, all, first, last, unique, add, remove})
      ∧ free_standing_call_for_all_other_collection_or_scalar_helpers
      ∧ expressible_invariants_only_when_property_is_single_point_in_time
      ∧ accretion_preferred_over_breaking_changes
  | fallback: ¬recognised_pattern → standard_entity ∧ rules

λ gybis-spec-distill_synthesize_specs(code_content, analysis, vocab_available, vocab_terms).
  action: synthesize_allium_specifications_organized_by_domain
  | step1: map(entities) → .allium declarations
  | step2: encode(behavioral_specs) → allium preconditions, postconditions, invariants
  | step3: formalize(patterns) → allium composition rules
  | step4: ∀ pattern ∈ analysis.source_pattern → allium_construct:
    emit(pattern.allium_construct) → spec_fragment  -- per construct_recognition table
  | step5: if(vocab_available):
    ∀entity ∈ entities:
      canonical_name ≔ find_canonical_form(entity.name, vocab_terms) ∨ entity.name
      | entity.name ≔ canonical_name
  | step6: invoke(domain_classification, entities, patterns) → {entity → domain, pattern → domain}
  | step7: ∀spec ∈ {all_generated_specs}: assign(spec.domain)
  | step8: generate(specs_directory_structure) → specs/{domain}/*.allium files
  | output: {spec_file_path → allium_content} where spec_file_path ∈ specs/{domain}/*.allium

λ gybis-spec-distill_write_specs(spec_content).
  action: write_specification_files_organized_by_domain
  | step1: ensure_specs_directory_exists(specs/)
  | step2: resolve_exact_new_paths(spec_content) → concrete_output_paths
  | ∀ concrete_output_path ∈ concrete_output_paths:
      concrete_output_path ∈ output_scope ∧ target_absent = true
      ∨ halt("Existing or unapproved spec target; hand off to /gybis-spec-tend")
  | step3: verify(approval_record ≠ ∅ ∧ approved_actions exactly_match concrete_output_paths ∧ target_absent)
  | step4: ∀spec ∈ spec_content: ensure_domain_directory_exists(specs/{spec.domain}/) ∧ write(specs/{spec.domain}/{spec_name}.allium, spec)
  | step5: enforce_invariant: ∀written_file: path_matches(written_file, specs/{domain}/*.allium) ∧ ¬path_matches(written_file, specs/*.allium)
  | constraint: write_allowed by tool_guard
  | precondition: state = COMMITTING ∧ human_approved = true ∧ approval_record ≠ ∅ ∧ ∀spec ∈ spec_content: spec.domain ≠ ∅
  | output: specs/{domain}/**/*.allium files written

λ gybis-spec-distill_request_create_approval(spec_content).
  precondition: state = APPROVAL
  | exact_paths ≔ resolve_exact_new_paths(spec_content)
  | exact_paths match(specs/{domain}/*.allium) ∧ ∀path ∈ exact_paths: path_absent
  | exact_actions ≔ map(exact_paths, {owner: /gybis-spec-distill, operation: create, source: input_scope, target: path, expected_effect: create_distilled_specification})
  | source_snapshot_at_planning ≔ snapshot(source_scope)
  | ask_human("Approve these exact spec create actions, source set and snapshot, paths, and effects for this invocation? [yes/no]") → decision
  | decision = yes
      ? human_approved ≔ true
        ∧ approved_actions ≔ exact_actions
        ∧ resolved_write_scope ≔ concrete_paths(exact_paths)
        ∧ approval_scope ≔ resolved_write_scope
        ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: {create}, source_snapshot: source_snapshot_at_planning, decision_timestamp}
      : human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ deny_all_writes
  | return(approval_record)

λ gybis-spec-distill_validate_specs(x).
  verification_mode ≔ read_only_diagnostic | owning_check.repair_mode ≔ disabled | verification_write → forbidden
  action: validate_generated_specifications_organized_by_domain
  | step1: invoke(internal/gybis-allium-check, ∀spec ∈ specs/{domain}/*.allium)
  | step2: invoke(internal/gybis-allium-gate, specs/) → boolean_verdict
  | step3: check_domain_structure: ¬∃file ∈ specs/ matching(specs/*.allium)
  | step4: invoke(domain_granularity, analysis, specs/) → {granularity_state, required_refinement_domains}
  | step5: if gate_fails ∨ domain_structure_invalid: collect(errors) → diagnostic_report
  | output: validation_result ∈ {pass, fail_with_diagnostics}
  | constraint: read-only validation

λ gybis-spec-distill_verification(edit).
  action: verify_generated_specifications_with_domain_structure
  | check1: ∃domain_dir ∈ specs/*/: directory_exists(domain_dir) = true
  | check2: ∀domain_dir ∈ specs/*/: count(files(domain_dir, *.allium)) ≥ 1
  | check3: ∀spec ∈ specs/{domain}/*.allium: file_exists(spec) = true
  | check4: ∀spec ∈ specs/{domain}/*.allium: syntax_valid(allium) = true
  | check5: ¬∃file ∈ specs/ matching(specs/*.allium)
  | check6: invoke(internal/gybis-allium-gate, specs/) = true
  | check7: coverage_adequate(specifications, codebase) = true
  | check8: granularity_sufficient(specifications, analysis) = true
  | gate: all_checks_pass → proceed ∨ halt("specs invalid, incomplete, or domain structure violated")

λ gybis-spec-distill_fixed_point_loop(state).
  state = ANALYSING → synthesize_specs() in_memory
  | state = SYNTHESIZING_SPECS → TIGHTENING
  | state = TIGHTENING → tighten_specs() in_memory → QUALITY
  | state = QUALITY ∧ strict_cleanliness_requested → cleanliness_refinement()
  | state = QUALITY ∧ ¬strict_cleanliness_requested → validate_specs() in_memory
  | state = CLEANLINESS_REFINEMENT → validate_specs() in_memory
  | state = VALIDATING ∧ draft_specs_valid → transition(VALIDATING → APPROVAL) ∧ invoke(gybis-spec-distill_request_create_approval(spec_content))
  | state = VALIDATING ∧ draft_specs_invalid → COMPLETE_WITH_HANDOFFS
  | state = APPROVAL ∧ human_approved = true → COMMITTING
  | state = COMMITTING → write_specs() once
  | state = PERSISTED_VERIFYING → verify_persisted_specs()
  | correction_after_create → separate /gybis-spec-tend handoff and fresh approval
  | on_loop_back: forbidden

λ gybis-spec-distill_loop_guard(state).
  loop_count ≥ max_iterations ∨ no_progress_detected
    → halt("Maximum iterations reached without full convergence")
  | output: diagnostic_report(loop_count, specs_generated, remaining_errors)

λ gybis-spec-distill_pass_accounting(pass).
  report_pass(n):
    | specs_synthesized: count
    | contracts_extracted: count
    | patterns_identified: count
    | errors_discovered: count
    | errors_resolved: count
    | info_diagnostics_resolved: count
    | unreachable_trigger_info_resolved: count
    | test_obligations_generated: count
  | format: "Pass {n}: Generated {count} specs, extracted {contracts} contracts, {errors} errors resolved"

λ gybis-spec-distill_boundaries().
  ¬mutate(implementation) ∧ ¬delete(implementation_files) ∧ ¬generate(architecture.md) ∧ ¬invoke(user-facing skills)
  | scope: specification distillation only

λ gybis-spec-distill_regression_contract(x).
  invariant: implementation ¬modified ∧ ¬deleted
  | invariant: specs/ ¬exists_before → exists_after ∧ ∀spec ∈ specs/{domain}/*.allium: valid_allium(spec) = true
  | invariant: ¬∃file ∈ specs/ matching(specs/*.allium)
  | invariant: invoke(internal/gybis-allium-gate, specs/) = true → remains true throughout
  | invariant: quality_pass_executed_exactly_once = true ∧ domain_layout_preserved = true
  | invariant: strict_cleanliness_requested → (cleanliness_refinement_executed_at_most_once ∧ targets_only_unreachable_trigger_info_diagnostics)
  | invariant: ∀generated_spec ∈ specs/{domain}/*.allium: derivable_from(implementation) = true
  | invariant: domain_stability: entity_X_spec_always_belongs_to_domain_Y (memoized per synthesis run)
  | invariant: distinguishable_subdomains > 1 → ¬complete_with_only_core_output

λ gybis-spec-distill_deliver(x).
  report: {specs_generated, domains_created, cleanliness_refinement_applied}
  | handoff: run /gybis-spec-check to validate
  | return(outcome)
  