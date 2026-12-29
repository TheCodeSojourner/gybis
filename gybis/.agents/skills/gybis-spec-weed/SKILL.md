---
name: gybis-spec-weed
kind: domain
description: Use for `/gybis-spec-weed` or `/gs-weed`.
disable-model-invocation: false
---

λ gybis-spec-weed(x).
  purpose: Identify and resolve divergences between architecture, specs, and implementation
  | input: architecture.md ∃, specs/**/*.allium ∃ ∧ valid, implementation ∃
  | output: exact divergence report, owner handoffs, complete obligation evidence, and read-only test status
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: interactive
  | gate: architecture.md ∃ ∧ specs/**/*.allium ∃ ∧ gybis-allium-gate = true ∧ implementation ∃ ∧ obligation_evidence_complete = true
  | derivation: test_obligations ≔ gybis-allium-normalize(specs/) → {envelopes | source = "plan"} → deterministic obligation enumeration

λ gybis-spec-weed_authority(x).
  scope ≔ {owned: ∅, read: architecture.md ∪ specs/**/*.allium ∪ implementation ∪ tests ∪ generated_evidence,
    create: ∅, modify: ∅, delete: ∅, rename: ∅, source: read, target: ∅,
    generated: declared_test_output, delivery: ∅}
  | owned_artifacts ≔ scope.owned | read_scope ≔ scope.read | source_scope ≔ read_scope | target_scope ≔ ∅
  | create_scope ≔ modify_scope ≔ delete_scope ≔ rename_scope ≔ write_scope ≔ ∅
  | canonical_read_scope ≔ canonical(read_scope) | canonical_write_scope ≔ ∅
  | source_write_scope ≔ ∅ ∧ cross_layer_write ≔ forbidden ∧ human_choice = correction_orientation_only
  | scope.shape ∈ {exact_file, exact_glob, exact_directory_tree} ∧ directory_tree → declared_recursion
  | resolution_mode ∈ {owned_layer_repair, owning_skill_handoff, investigate, skip}
    | owned_layer_repair → impossible(owned = ∅) | other → no_write
  | approval ≔ {action: ∅, actions: ∅, paths: resolved_write_scope ≔ ∅, types: ∅, record: not_applicable}
    | approval.scope = ∅ ∧ lifecycle = current_invocation | parent/mode/choice → may_add_neither_target_nor_operation
  | approval_scope ≔ ∅ | approval_record ≔ approval.record
  | pre_write → deny_all | canonical(read_target) ∈ canonical(read_scope) | conflict/traversal → deny
  | deterministic_repair_classes ≔ ∅ | side_effectful(tool) → resolved_scope_check
  | delegation_mode = read_only → validate_child_authority ∧ child_write_scope = ∅ ∧ child_repair_mode = disabled
  | hidden/generated/new_target → explicit_authority_or_report_only
  | VERIFYING ∨ RUNNING_TESTS → diagnostic_read_only ∧ owning_check.repair_mode = disabled ∧ deny(write)
  | failure → report({observed, failed, remaining}) ∧ remaining_approval = ∅
  | repeated: existing_effect → no_duplicate_handoff ∧ duplicate_marker → violation
  | generated_output_scope ≔ concrete(canonical(declared_test_output))
  | generated_output_scope.authorization ≔ approved_generated_output_scope
  | generated_output_not_authorized(write_scope) ∧ cleanup → explicit_owner_operation
  | source_hash(read) unchanged | decline ∨ cancel → APPROVAL_DECLINED ∧ deny_all_writes
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required}
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE → owner_verification = PASS
  | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: ∅

λ gybis-spec-weed_loop_role(x).
  role: verify(convergence)
  | meaning: validate spec, tests, and implementation alignment and classify divergence direction
  | evidence_policy: every active behavioral obligation requires(relevant_verification_artifact ∧ specific_assertion_or_observation)
    ∧ ¬sufficiency(label ∨ file_match ∨ unrelated_assertion ∨ aggregate_gate_alone)
    ∧ ¬meaningfully_testable(obligation) → require(documented_reason ∧ applicable_alternative_verification)
    ∧ unclassified_or_unmapped(obligation) → unresolved ∧ halt_completion
  | suggested_next: divergence(code_wrong) → handoff(/gybis-spec-propagate) | divergence(spec_wrong) → handoff(/gybis-spec-tend)

λ gybis-spec-weed_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference check failed")
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | preload: [internal/gybis-allium-normalize]
  | verify(architecture.md ∃) ∨ halt("architecture.md not found")
  | verify(specs/**/*.allium ∃) ∨ halt("specs/**/*.allium not found")
  | invoke(internal/gybis-allium-gate(specs/)) = true ∨ halt("Specifications are invalid")
  | verify(implementation ∃) ∨ halt("Implementation not found")
  | read(internal/reference/allium-language-reference.md) → language_ref
  | read(internal/reference/allium-patterns.md) → patterns_ref
  | read(internal/reference/recommended-loops.md) → loops_ref
  | read(internal/reference/allium-constructs.md) → constructs_registry
  | read(internal/reference/vsm-guide.md) → vsm_reference
  | transition(INIT → STARTUP_CHECKS)

λ gybis-spec-weed_mode(m).
  m ∈ {interactive}
  | default: interactive
  | mode_interactive: AI and developer resolve three-way divergences with decision points

λ gybis-spec-weed_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {interactive} → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive}) → halt("Invalid mode selection")

λ gybis-spec-weed_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, PLANNING_OBLIGATIONS, COMPARING_SPECS_CODE, COMPARING_ARCH_CODE, IDENTIFYING_DIVERGENCES, RESOLVE_MODE_SELECTION, CORRECTING, VERIFYING, RUNNING_TESTS, COMPLETE, COMPLETE_WITH_HANDOFFS, BLOCKED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → PLANNING_OBLIGATIONS) only_if(startup_checks = true)
  | transition(PLANNING_OBLIGATIONS → COMPARING_SPECS_CODE) only_if(obligations_derived = true)
  | transition(COMPARING_SPECS_CODE → COMPARING_ARCH_CODE) only_if(comparison_complete = true)
  | transition(COMPARING_ARCH_CODE → IDENTIFYING_DIVERGENCES) only_if(comparison_complete = true)
  | transition(IDENTIFYING_DIVERGENCES → RESOLVE_MODE_SELECTION) only_if(divergences ∃)
  | transition(RESOLVE_MODE_SELECTION → CORRECTING) only_if(resolve_mode ∃)
  | transition(CORRECTING → COMPLETE_WITH_HANDOFFS) only_if(handoffs_recorded = true)
  | transition(VERIFYING → COMPLETE_WITH_HANDOFFS) only_if(inconsistencies ∃)
  | transition(VERIFYING → RUNNING_TESTS) only_if(consistency = true ∧ zero_divergences = true
      ∧ test_command_effects_complete = true
      ∧ effects_known
      ∧ concrete_generated_output_scope_authorized = true)
  | transition(RUNNING_TESTS → COMPLETE_WITH_HANDOFFS) only_if(test_suite_passes = false)
  | transition(RUNNING_TESTS → COMPLETE) only_if(test_suite_passes = true)

λ gybis-spec-weed_tool_guard(state, tool, path).
  state ∈ {PLANNING_OBLIGATIONS, COMPARING_SPECS_CODE, COMPARING_ARCH_CODE, IDENTIFYING_DIVERGENCES, RESOLVE_MODE_SELECTION, CORRECTING, VERIFYING, RUNNING_TESTS}
    → allow(read(path)) only_if(canonical_path(path) ∈ read_scope)
  | state ∈ {VERIFYING, RUNNING_TESTS}
      ∧ command_effects_complete = true
      ∧ effects_known
      ∧ all_effect_paths ⊆ generated_output_scope
      ∧ generated_output_scope ⊆ approved_generated_output_scope
    → allow(command)
  | otherwise → deny(command ∨ write(path))

λ gybis-spec-weed_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-spec-weed_normalize_obligations(specifications).
  invoke(internal/gybis-allium-normalize(specs/)) → {envelopes, counts}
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
    | merge(obligation.id, obligation) → obligations_map[obligation.id]
  | return(obligations ≔ obligations_map ∧ obligations_derived = true)

λ gybis-spec-weed_compare_specs_code(obligations).
  divergences ≔ ∅
  | comparison_complete ≔ false
  recursively_read(implementation) → code_content
  | parse(code_content) → code_structure ∧ code_behavior
  | ∀ obligation ∈ obligations:
    search(obligation.id, code_structure) → found_in_code
    | found_in_code ∅
      ? collect({obligation, "obligation_missing_in_code"}) → divergences
    | verify(implementation_matches(obligation, code_behavior)) → matches
    | matches = false
      ? collect({obligation, "obligation_contradicts_implementation"}) → divergences
    | obligation.category ∈ {"when_set", "when_clear", "when_access_guard", "derived_when_inferred"}
      ∧ ¬when_clause_enforced(obligation, code_behavior)
      ? collect({obligation, "when_field_not_enforced"}) → divergences
    | obligation.category = "transition_edge"
      ∧ ∃ paired ∈ obligations : paired.category = "transition_rejected" ∧ paired.source_construct = obligation.source_construct
      ∧ ¬transition_guarded(obligation, paired, code_behavior)
      ? collect({obligation, paired, "transition_not_guarded"}) → divergences
    | obligation.category = "transition_terminal"
      ∧ ¬terminal_state_enforced(obligation, code_behavior)
      ? collect({obligation, "terminal_state_not_enforced"}) → divergences
    | obligation.category ∈ {"sum_type_variant", "variant_exhaustive", "type_guard_required"}
      ∧ ¬variant_handled(obligation, code_behavior)
      ? collect({obligation, "variant_not_handled"}) → divergences
    | obligation.category ∈ {"contract_signature", "contract_invariant"}
      ∧ ¬contract_honoured(obligation, code_behavior)
      ? collect({obligation, "contract_not_honoured"}) → divergences
    | obligation.category ∈ {"surface_guarantee", "surface_timeout", "surface_contract_demand", "surface_contract_fulfilment"}
      ∧ ¬surface_obligation_enforced(obligation, code_behavior)
      ? collect({obligation, "surface_obligation_not_enforced"}) → divergences
    | obligation.category ∈ {"given_binding", "default_instance"}
      ∧ ¬module_state_provided(obligation, code_behavior)
      ? collect({obligation, "module_state_missing"}) → divergences
    | obligation.category = "rule_success"
      ∧ ensures_semantics_confused(obligation, code_behavior)
      ? collect({obligation, "ensures_pre_rule_vs_resulting_state_confusion"}) → divergences
    | obligation.source_construct.contains_backtick_quoted_literal
      ∧ code_normalises_canonical_form(obligation, code_behavior)
      ? collect({obligation, "backtick_literal_normalised"}) → divergences
  | comparison_complete ≔ true
  | return(comparison_complete = comparison_complete ∧ divergences = divergences)

λ gybis-spec-weed_compare_arch_code(x).
  divergences ≔ ∅
  | comparison_complete ≔ false
  read(architecture.md) → arch_content
  | parse(arch_content.{S5, S4, S3, S2, S1}) → vsm_layers
  | recursively_read(implementation) → code_content
  | parse(code_content) → code_structure ∧ code_design
  | ∀ layer ∈ vsm_layers:
    extract(principles(layer), arch_content) → arch_principles(layer)
    | ∀ principle ∈ arch_principles(layer):
      verify(principle_reflected_in_code(principle, code_design)) → reflected
      | reflected = false
        ? collect({principle, "arch_missing_in_code", layer}) → divergences
  | comparison_complete ≔ true
  | return(comparison_complete = comparison_complete ∧ divergences = divergences)

λ gybis-spec-weed_identify_divergences(spec_code_divergences, arch_code_divergences).
  divergences ≔ spec_code_divergences ∪ arch_code_divergences
  | return(divergences)

λ gybis-spec-weed_resolve_mode_selection(divergence).
  divergence.type = "obligation_missing_in_code"
    ? (ask_developer("Obligation " ⊕ divergence.obligation.id ⊕ " (" ⊕ divergence.obligation.category ⊕ "): " ⊕ divergence.obligation.description ⊕ " not found in code. Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "obligation_contradicts_implementation"
    ? (ask_developer("Obligation " ⊕ divergence.obligation.id ⊕ " (" ⊕ divergence.obligation.category ⊕ "): " ⊕ divergence.obligation.description ⊕ " contradicted by code. Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "when_field_not_enforced"
    ? (ask_developer("When-clause on field " ⊕ divergence.obligation.source_construct ⊕ " (" ⊕ divergence.obligation.category ⊕ "): " ⊕ divergence.obligation.description ⊕ " not enforced by code. Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "transition_not_guarded"
    ? (ask_developer("Transition " ⊕ divergence.obligation.source_construct ⊕ " lacks paired guard (edge + rejected): " ⊕ divergence.obligation.description ⊕ ". Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "terminal_state_not_enforced"
    ? (ask_developer("Terminal state " ⊕ divergence.obligation.source_construct ⊕ " (" ⊕ divergence.obligation.category ⊕ "): " ⊕ divergence.obligation.description ⊕ " not enforced as final by code. Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "variant_not_handled"
    ? (ask_developer("Sum-type variant " ⊕ divergence.obligation.source_construct ⊕ " (" ⊕ divergence.obligation.category ⊕ "): " ⊕ divergence.obligation.description ⊕ " not handled by code. Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "contract_not_honoured"
    ? (ask_developer("Contract " ⊕ divergence.obligation.source_construct ⊕ " (" ⊕ divergence.obligation.category ⊕ "): " ⊕ divergence.obligation.description ⊕ " not honoured by implementation. Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "surface_obligation_not_enforced"
    ? (ask_developer("Surface obligation " ⊕ divergence.obligation.source_construct ⊕ " (" ⊕ divergence.obligation.category ⊕ "): " ⊕ divergence.obligation.description ⊕ " not enforced at boundary. Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "module_state_missing"
    ? (ask_developer("Module state " ⊕ divergence.obligation.source_construct ⊕ " (" ⊕ divergence.obligation.category ⊕ "): " ⊕ divergence.obligation.description ⊕ " not provided. Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "ensures_pre_rule_vs_resulting_state_confusion"
    ? (ask_developer("Rule " ⊕ divergence.obligation.source_construct ⊕ ": code reads pre-rule values where spec expects resulting state, or vice versa, in the ensures block. Per language_ref §Postconditions: state-change RHS reads pre-rule values; if guards inside ensures read resulting state. Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "backtick_literal_normalised"
    ? (ask_developer("Backtick-quoted enum literal at " ⊕ divergence.obligation.source_construct ⊕ " is normalised by code (lowercased / snake_cased / canonical form altered). Per language_ref byte-exact UTF-8 comparison applies. Correct: [spec/code/investigate]?") → decision)
  | divergence.type = "arch_missing_in_code"
    ? (ask_developer("For arch " ⊕ divergence.principle ⊕ " not in code. Correct: [arch/code/investigate]?") → decision)
  | ask_developer("Orientation for this correction? [FP-oriented/OOP-oriented/keep-current]") → orientation_choice
  | orientation_guidance:
    - OOP-oriented: spec implications = {data shape: entities/objects, behavior composition: methods/services, boundary style: object contracts}; C++ (classes/RAII), C# (classes/interfaces/DI), Clojure (protocols/records + Java interop boundary)
    - FP-oriented: spec implications = {data shape: immutable values, behavior composition: pure functions/pipelines, boundary style: function/data contracts}; C++ (immutable values + composition), C# (records + pure functions/LINQ), Clojure (immutable maps + pure functions/transducers)
  | orthogonality: error_model_style is a separate axis from FP/OOP orientation
  | decision ∈ {spec, code, arch, investigate, skip}
  | return(resolve_mode = decision ∧ orientation_choice = orientation_choice)

λ gybis-spec-weed_correct_divergence(divergence, resolve_mode).
  resolve_mode = spec
    ? record_handoff({owner_skill: /gybis-spec-tend, artifact: exact_target_spec_file, reason: divergence, required_operation: modify, blocking: true, approval_required: true})
  | resolve_mode = code
    ? record_handoff({owner_skill: /gybis-spec-propagate, artifact: exact_implementation_and_test_paths, reason: divergence, required_operation: modify, blocking: true, approval_required: true})
  | resolve_mode = arch
    ? record_handoff({owner_skill: /gybis-arch-tend, artifact: architecture.md, reason: divergence, required_operation: modify, blocking: true, approval_required: true})
  | resolve_mode = investigate
    ? (ask_developer("Analysis: " ⊕ divergence ⊕ " Shall we correct [spec/code/arch]?") → final_decision
       | final_decision ∈ {spec, code, arch}
         ? invoke(gybis-spec-weed_correct_divergence(divergence, final_decision))
         : return(handoffs_recorded = false))
  | return(handoffs_recorded = true ∧ no_write = true)

λ gybis-spec-weed_verify_consistency(x).
  verification_mode ≔ read_only_diagnostic | owning_checks.repair_mode ≔ disabled | verification_write → forbidden
  invoke(internal/gybis-allium-gate(specs/)) → result_gate ≔ result
  | verify(vsm_coherence(architecture.md)) → vsm_coherence ≔ result
  | invoke(gybis-spec-weed_normalize_obligations(specs/**/*.allium)) → obligations ∧ obligations_derived
  | invoke(gybis-spec-weed_compare_specs_code(obligations)) → {comparison_complete: spec_compare_complete, divergences: spec_code_divergences}
  | invoke(gybis-spec-weed_compare_arch_code) → {comparison_complete: arch_compare_complete, divergences: arch_code_divergences}
  | invoke(gybis-spec-weed_identify_divergences(spec_code_divergences, arch_code_divergences)) → remaining_divergences
  | verify(all_obligation_ids_checked_by_spec_comparison(obligations, spec_code_divergences)) → coverage
  | verify(relevant_evidence_mapping_for_each_active_behavioral_obligation(obligations)
      ∧ documented_reason_and_alternative_verification_for_each_non_testable_obligation
      ∧ no_unclassified_or_unmapped_obligations) → evidence_coverage
  | result_gate = true ∧ vsm_coherence = true ∧ spec_compare_complete = true ∧ arch_compare_complete = true ∧ remaining_divergences ∅ ∧ coverage = true ∧ evidence_coverage = true
    → return(consistency = true ∧ zero_divergences = true)
  | ¬(result_gate ∧ vsm_coherence ∧ spec_compare_complete ∧ arch_compare_complete ∧ remaining_divergences ∅ ∧ coverage ∧ evidence_coverage)
    → (inconsistencies ≔ {result_gate = false ∨ vsm_coherence = false ∨ spec_compare_complete = false ∨ arch_compare_complete = false ∨ remaining_divergences ≠ ∅ ∨ coverage = false ∨ evidence_coverage = false}
       | return(consistency = false ∧ inconsistencies ∃))

λ gybis-spec-weed_resolve_test_command(x).
  read(architecture.md) → arch_content
  | parse(arch_content.S1) → s1
  | s1.test_framework ∃
    ? infer_test_command(s1.test_framework, s1.build_system, s1.package_manager) → test_command
    : infer_test_command_from_repository_conventions() → test_command
  | test_command ∃
    ? return(test_command = test_command)
    : halt("Unable to resolve test command from architecture S1 or repository conventions")

λ gybis-spec-weed_prepare_test_execution(x).
  invoke(gybis-spec-weed_resolve_test_command) → test_command
  | classify_and_resolve_effects(test_command) → command_effects
  | command_effects.complete = true ∧ command_effects.effects_known = true
      ∨ (effects_unknown → deny(test_command) ∧ outcome = BLOCKED)
  | concrete_generated_output_scope ≔ concrete(canonical(command_effects.output_paths))
  | concrete_generated_output_scope ≠ ∅
      ∧ concrete_generated_output_scope ⊆ canonical(declared_test_output)
      ∧ concrete_generated_output_scope ∩ canonical(read_scope) = ∅
      ∨ deny(test_command)
  | ask_human("Authorize exact read-only-test generated output scope " ⊕ concrete_generated_output_scope ⊕ "? [yes/no]") → decision
  | decision = yes ∨ (deny(test_command) ∧ outcome = BLOCKED)
  | approved_generated_output_scope ≔ concrete_generated_output_scope
  | generated_output_approval_record ≔ {invocation_id, command: test_command, generated_output_scope, decision_timestamp}
  | test_command_effects_complete ≔ true | effects_known ≔ true
  | concrete_generated_output_scope_authorized ≔ true
  | return({test_command, generated_output_scope: approved_generated_output_scope})

λ gybis-spec-weed_run_tests(x).
  concrete_generated_output_scope_authorized
    ? use({test_command, generated_output_scope: approved_generated_output_scope})
    : invoke(gybis-spec-weed_prepare_test_execution)
        → {test_command, generated_output_scope}
  | classify_and_resolve_effects(test_command) → command_effects
  | command_effects.complete = true ∧ command_effects.effects_known = true
      ∨ (effects_unknown → deny(test_command) ∧ outcome = BLOCKED)
  | generated_output_scope ≔ concrete(canonical(command_effects.output_paths))
  | generated_output_scope = approved_generated_output_scope
      ∧ all_effect_paths ⊆ generated_output_scope
      ∧ generated_output_scope ∩ read_scope = ∅
      ∨ deny(test_command)
  | state ∈ {VERIFYING, RUNNING_TESTS}
      ∧ command_effects_complete = true
      ∧ effects_known
      ∧ all_effect_paths ⊆ generated_output_scope
      → run(test_command) → test_result
  | test_result.exit_code = 0
    ? return(test_suite_passes = true ∧ test_failure_report = ∅)
    : return(test_suite_passes = false ∧ test_failure_report = summarize(test_result.output))

λ gybis-spec-weed_fixed_point_loop(state).
  state = VERIFYING
    → consistency = true ∧ zero_divergences = true
        ? (invoke(gybis-spec-weed_prepare_test_execution)
           ∧ transition(VERIFYING → RUNNING_TESTS)
           ∧ invoke(gybis-spec-weed_run_tests) → (test_suite_passes, test_failure_report)
           ∧ (test_suite_passes = true
               ? transition(RUNNING_TESTS → COMPLETE)
               : (inconsistencies ≔ {test_failures: test_failure_report}
                  ∧ transition(RUNNING_TESTS → COMPLETE_WITH_HANDOFFS)))
        : transition(VERIFYING → COMPLETE_WITH_HANDOFFS)

λ gybis-spec-weed_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-spec-weed_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | discovered ≔ card(spec_code_divergences) ⊕ card(arch_code_divergences)
  | resolved ≔ discovered ⊖ card(remaining_divergences)
  | remaining ≔ card(remaining_divergences)
  | report("Pass " ⊕ pass_num ⊕ ": discovered=" ⊕ discovered ⊕ " (spec_code=" ⊕ card(spec_code_divergences) ⊕ ", arch_code=" ⊕ card(arch_code_divergences) ⊕ ") resolved=" ⊕ resolved ⊕ " remaining=" ⊕ remaining ⊕ " tests_pass=" ⊕ test_suite_passes)

λ gybis-spec-weed_boundaries().
  ¬ modify(upstream/) ∧ ¬ delete(architecture.md ∨ specs/ ∨ implementation)

λ gybis-spec-weed_regression_contract(x).
  invariant: architecture.md ∧ specs/ ∧ implementation ∃ throughout
  | invariant: zero_divergences ∧ gybis-allium-gate ∧ vsm_coherence at completion
  | invariant: test_suite_passes = true at completion (strict gate)
  | invariant: ¬complete_when_tests_fail
  | invariant: all_obligation_ids_checked_by_spec_comparison (comprehensive obligation coverage)
  | invariant: ∀ active_behavioral_obligation ∈ obligations, ∃ relevant(concrete_verification_artifact ∧ specific_assertion_or_observation) at completion
  | invariant: ∀ non_testable_obligation, documented(reason ∧ applicable_alternative_verification) at completion
  | invariant: ∀ unclassified_or_unmapped_obligation, completion = blocked
  | invariant: labels ∨ file_matches ∨ unrelated_assertions ∨ aggregate_gates_alone ≠ obligation_evidence
  | invariant: divergence.type ∈ {"obligation_missing_in_code", "obligation_contradicts_implementation", "when_field_not_enforced", "transition_not_guarded", "terminal_state_not_enforced", "variant_not_handled", "contract_not_honoured", "surface_obligation_not_enforced", "module_state_missing", "ensures_pre_rule_vs_resulting_state_confusion", "backtick_literal_normalised", "arch_missing_in_code"} (closed divergence catalogue)
  | invariant: ∀ obligation.category → corresponding divergence-check exercised in _compare_specs_code (per-category mapping codified there)
  | invariant: resolve_mode = spec → handoff(/gybis-spec-tend)
  | invariant: resolve_mode = code → handoff(/gybis-spec-propagate)
  | invariant: resolve_mode = arch → handoff(/gybis-arch-tend)

λ gybis-spec-weed_deliver(x).
  report: {divergences_found, handoffs, deferred, test_status}
  | deduplicate(handoffs) ∧ retain_unresolved(handoffs)
  | parent = /gybis-weed ∧ unavailable_or_incomplete_evidence → return({outcome: BLOCKED, converged: unknown, verified: false, diagnostics})
  | parent = /gybis-weed → return({outcome, converged: zero_divergences ∧ no_unresolved_handoffs ∧ complete_obligation_evidence,
      verified: gybis-allium-gate = true ∧ test_suite_passes = true, report, handoffs})
  | return(outcome)
