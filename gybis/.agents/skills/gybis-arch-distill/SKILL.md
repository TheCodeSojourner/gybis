---
name: gybis-arch-distill
kind: domain
description: Use for `/gybis-arch-distill` or `/ga-distill`.
disable-model-invocation: true
---

λ gybis-arch-distill(x).
  purpose: distill VSM architecture from Allium specifications + current implementation evidence
  | input: specs/**/*.allium files that are valid per gybis-allium-gate
  | input: implementation_root (read-only) for concrete S1 operational bindings
  | output: architecture.md containing VSM S5-S1 lambda expressions
  | report_contract: source snapshot, target snapshot, provenance, inferred semantics, owner VerificationReport
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: autonomous_after_exact_create_approval
  | gate: specs ∃ ∧ architecture.md ¬∃ ∧ gybis-allium-gate(specs/) = true ∧ implementation_path_resolvable = true

λ gybis-arch-distill_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | invoke(internal/gybis-allium-gate(specs/)) = true ∨ halt("specs invalid")
  | preload: [internal/gybis-allium-analyse]
  | precondition: specs/ ∃ ∧ architecture.md ¬∃ ∧ implementation_path_resolvable = true ∧ implementation_readable = true
  | gate: implementation_readable = true → proceed ∨ halt("implementation unreadable")

λ gybis-arch-distill_mode(m).
  interaction_modes: {autonomous}
  | default: autonomous
  | rationale: distillation is deterministic synthesis from specs, not interactive

λ gybis-arch-distill_mode_gate(state, mode).
  state = INIT ∧ mode = autonomous → transition(STARTUP_CHECKS)
  | precondition_holds: mode ∈ interaction_modes

λ gybis-arch-distill_state_machine(state, action).
  state ∈ {INIT, STARTUP_CHECKS, READING_SPECS, DISCOVERING_IMPLEMENTATION, ANALYSING_IMPLEMENTATION, ANALYSING, SYNTHESIZING, MERGING_S1, WRITING_ARCH, VERIFYING, COMPLETE, APPROVAL_DECLINED, HALTED}
  | transition(INIT, startup) → STARTUP_CHECKS
  | transition(STARTUP_CHECKS, verify_ok) → READING_SPECS
  | transition(STARTUP_CHECKS, verify_fail) → HALTED
  | transition(READING_SPECS, specs_read) → DISCOVERING_IMPLEMENTATION
  | transition(DISCOVERING_IMPLEMENTATION, implementation_discovered) → ANALYSING_IMPLEMENTATION
  | transition(ANALYSING_IMPLEMENTATION, implementation_analysis_complete) → ANALYSING
  | transition(ANALYSING, analysis_complete) → SYNTHESIZING
  | transition(SYNTHESIZING, synthesis_complete) → MERGING_S1
  | transition(MERGING_S1, s1_merged) → WRITING_ARCH
  | transition(WRITING_ARCH, arch_written) → VERIFYING
  | transition(WRITING_ARCH, approval_declined) → APPROVAL_DECLINED
  | transition(VERIFYING, verify_ok) → COMPLETE
  | transition(VERIFYING, verify_fail) → HALTED

λ gybis-arch-distill_tool_guard(state, tool, path).
  read_allowed: ∀state ∈ {READING_SPECS, DISCOVERING_IMPLEMENTATION, ANALYSING_IMPLEMENTATION, ANALYSING, SYNTHESIZING, MERGING_S1, VERIFYING}
  | write_allowed: state = WRITING_ARCH
      ∧ human_approved = true
      ∧ approval_record ≠ ∅
      ∧ path = "architecture.md"
      ∧ canonical_path(path) ∈ resolved_create_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ target_absent_at_approved_snapshot
      ∧ target_snapshot_matches_approved_snapshot
      ∧ source_scope_snapshot_matches_approved_snapshot
      ∧ approval_record.source_snapshot = source_snapshot_at_planning
      ∧ approval_record.source_snapshot = hash(read_only_source_scope)
      ∧ approved_action(operation = create, target = path) ∈ approved_actions
  | deny_write: otherwise
  | constraint: ¬mutate(specs/) ∨ ¬mutate(implementation_root/) ∨ ¬mutate(existing_files)

λ gybis-arch-distill_pre_tool_check(state, tool, path).
  enforce(tool_guard(state, tool, path)) → permit(tool) ∨ halt("tool not permitted in this state")

λ gybis-arch-distill_read_specs(x).
  action: read_all_specs
  | step1: list(specs/**/*.allium) → files
  | step2: ∀file ∈ files: read(file) → specs_content
  | output: {file_path → spec_content}
  | constraint: read-only access
  | precondition: specs/ ∃

λ gybis-arch-distill_read_implementation(x).
  action: discover_implementation_signals
  | step1: resolve(implementation_root, default=".") → impl_root
  | step2: list(config_candidates, impl_root) → config_files
  | step3: list(source_candidates, impl_root) → source_files
  | step4: read(config_files ∪ sampled(source_files)) → implementation_content
  | extraction_priority:
    - programming_language_version
    - test_framework
    - paradigm_preference
    - build_system
    - package_manager
    - deployment_method
    - ci_cd
    - linter_formatter
    - interface_types
    - architectural_pattern
  | output: {impl_root, config_files, source_files, implementation_content}
  | constraint: read-only access
  | precondition: implementation_readable = true

λ gybis-arch-distill_analyse_specs(specs_content).
  action: invoke_allium_analyse
  | step1: invoke(internal/gybis-allium-analyse, specs/)
  | step2: parse(analysis_output) → findings
  | findings ≡ {patterns, dependencies, inter-spec-relationships}
  | output: findings
  | constraint: read-only operation

λ gybis-arch-distill_analyse_implementation(implementation_content).
  action: extract_operational_bindings
  | step1: classify(implementation_content) → impl_signals
  | step2: normalize(impl_signals) → impl_findings
  | schema: {field, value, confidence, source_path, source_span}
  | unknown_policy: missing(field) → unknown(field, reason="no_evidence")
  | compatibility_checks:
    - compatible(test_framework, programming_language_version)
    - coherent(build_system, package_manager, ci_cd, deployment_method)
  | output: impl_findings
  | constraint: read-only operation

λ gybis-arch-distill_synthesize_vsm(specs_content, findings).
  action: synthesize_vsm_layers
  | step1: classify(specs_content, findings) → S1_base
  | step2: extract(spec_structure) → S2_coordination
  | step3: distill(identity, non_negotiable_principles, policy_with_rationale) → S5_identity_and_policy
  | step4: identify(enforcement_mechanisms, resource_controls, quality_gates) → S3_control
  | step5: recognize(adaptation_patterns) → S4_intelligence
  | boundary_filter:
      classify_every_span(specs_content ∪ findings) → {requirement_duplication, observable_behavior, complementary_architecture, unresolved_semantic_match}
      | observable_behavior ∨ requirement_duplication → remove_from_architecture
      | complementary_architecture → retain_in_architecture
      | unresolved_semantic_match → stop(approval_required=exact_architecture_only)
  | output: {S5 → lambda, S4 → lambda, S3 → lambda, S2 → lambda, S1_base → lambda}
  | rationale: each VSM layer captures a different level of architectural abstraction

λ gybis-arch-distill_detect_divergence(S1_base, impl_findings).
  action: detect_spec_impl_mismatch
  | step1: compare(S1_base, impl_findings) → mismatches
  | step2: classify(mismatches) → {critical, high, medium, low}
  | step3: annotate(mismatches, include={field, spec_value, impl_value, severity, reason}) → divergence_notes
  | output: divergence_notes

λ gybis-arch-distill_merge_s1(S1_base, impl_findings, divergence_notes).
  action: merge_s1_with_precedence
  | precedence: implementation_wins_for_concrete_bindings
  | step1: merge(programming_language_version, from=impl_findings, fallback=S1_base)
  | step2: merge(test_framework, from=impl_findings, fallback=S1_base)
  | step3: merge(build_system, from=impl_findings, fallback=S1_base)
  | step4: merge(paradigm_preference, from=impl_findings, fallback=S1_base)
  | step5: merge(package_manager, from=impl_findings, fallback=S1_base)
  | step6: merge(deployment_method, from=impl_findings, fallback=S1_base)
  | step7: merge(ci_cd, from=impl_findings, fallback=S1_base)
  | step8: merge(linter_formatter, from=impl_findings, fallback=S1_base)
  | step9: merge(interface_types, from=impl_findings, fallback=S1_base)
  | step10: merge(architectural_pattern, from=impl_findings, fallback=S1_base)
  | provenance: ∀field ∈ S1: source(field) ∈ {spec, impl, merged, unknown}
  | attach(divergence_notes) → S1_enriched
  | output: S1_enriched

λ gybis-arch-distill_synthesize_architecture(vsm_base, S1_enriched).
  action: assemble_final_vsm
  | step1: bind(vsm_base.S5, vsm_base.S4, vsm_base.S3, vsm_base.S2, S1_enriched) → vsm_layers
  | output: {S5 → lambda, S4 → lambda, S3 → lambda, S2 → lambda, S1 → lambda}

λ gybis-arch-distill_orientation_output(S1_enriched).
  report_orientation: S1_enriched.paradigm_preference ∈ {FP, OOP} ∨ unknown("missing paradigm_preference")
  | language_guidance:
    - OOP: C++ (classes/RAII), C# (classes/interfaces/DI), Clojure (protocols/records + Java interop boundary)
    - FP: C++ (immutable values + composition), C# (records + pure functions/LINQ), Clojure (immutable maps + pure functions/transducers)
  | gaps: missing(programming_language_version ∨ paradigm_preference) → explicit_gap_report
  | orthogonality: error_model_style is a separate axis from FP/OOP orientation

λ gybis-arch-distill_write_architecture(vsm_layers).
  action: write_architecture_file
  | precondition: ∀span ∈ vsm_layers: classify(span) ∈ {complementary_architecture, policy_rationale} ∧ ¬∃ observable_behavior_span ∧ ¬∃ requirement_duplicate_span
  | otherwise deny(write(architecture.md)) ∧ handoff(/gybis-arch-tend, architecture.md, duplicate_or_behavioral_span, modify, blocking=true, approval_required=true)
  | step1: assemble(vsm_layers) → architecture_content
  | step2: resolved_create_scope ≔ concrete_paths({architecture.md}, snapshot_at_planning)
  | source_snapshot_at_planning ≔ hash(read_only_source_scope)
  | step3: proposed_action ≔ {owner: /gybis-arch-distill, operation: create, source: {specs/**/*.allium, implementation_root}, target: architecture.md, expected_effect: VSM_S5_S1_bootstrap}
  | step4: ask_human("Approve this exact architecture.md create action for this invocation? (yes/no)") → approval
  | approval = no
      → human_declined ≔ true
      ∧ outcome ≔ APPROVAL_DECLINED
      ∧ approved_actions ≔ ∅
      ∧ approval_record ≔ ∅
      ∧ transition(WRITING_ARCH → APPROVAL_DECLINED)
      ∧ deny_all_writes
  | approval = yes → human_approved ≔ true
  | approval = yes → approved_actions ≔ {proposed_action}
  | approval = yes → approval_scope ≔ resolved_create_scope
  | approval = yes → approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_create_scope, operation_types: {create}, source_snapshot: source_snapshot_at_planning, decision_timestamp}
  | approval = yes → verify(architecture.md ¬∃) ∨ halt("Architecture target appeared; renewed ownership handoff required")
  | step5: approval = yes → write(architecture.md, architecture_content)
  | constraint: write_allowed by tool_guard
  | precondition: state = WRITING_ARCH
  | output: architecture.md written

λ gybis-arch-distill_verification(edit).
  action: verify_generated_architecture
  | check1: file_exists(architecture.md) = true
  | check2: ∀layer ∈ {S5, S4, S3, S2, S1}: layer_defined(architecture.md) = true
  | check3: syntax_valid(lambda_notation) = true
  | check4: internal_consistency(vsm_layers) = true
  | check5: S1.programming_language_version ≠ unknown(reason)
  | check6: S1.test_framework ≠ unknown(reason)
  | check7: S1.build_system ≠ unknown(reason)
  | check8: S1.paradigm_preference ∈ {OOP, FP}
  | check9: ∀field ∈ {package_manager, deployment_method, ci_cd, linter_formatter, interface_types, architectural_pattern}: defined(field) ∨ unknown(field, reason)
  | check10: compatibility(test_framework, programming_language_version) = true
  | check11: coherence(build_system, package_manager, ci_cd, deployment_method) = true
  | check12: contradiction_free(S1) = true
  | check13: confidence(S1) ≥ min_confidence_threshold
  | check14: invoke(/gybis-arch-check, verification_mode = read_only_diagnostic, repair_mode = disabled) → owner_verification
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED}
  | gate: all_checks_pass ∧ owner_verification = PASS → proceed
      : (handoff({owner_skill: /gybis-arch-tend, artifact: architecture.md, reason: bootstrap_verification_failed, required_operation: modify, blocking: true, approval_required: true})
         ∧ halt("architecture invalid or S1 incomplete; existing output requires separate owner approval"))

λ gybis-arch-distill_fixed_point_loop(state).
  loop: ∀iteration:
    | state = ANALYSING_IMPLEMENTATION → analyse_implementation()
    | state = ANALYSING → synthesize_vsm()
    | state = SYNTHESIZING → detect_divergence() → merge_s1() → synthesize_architecture()
    | state = MERGING_S1 → write_architecture()
    | state = VERIFYING:
      - if verification_pass → transition(COMPLETE)
      - if verification_fail → report_gap() → handoff_owner_correction() → halt()
  | on_loop_back: loop_count ≔ loop_count ⊕ 1
  | rationale: iteratively refine VSM layers until architecture accurately reflects specs

λ gybis-arch-distill_loop_guard(state).
  loop_count ≥ max_iterations ∨ no_progress_detected
    → halt("Maximum iterations reached without full convergence")
  | output: diagnostic_report(loop_count, refined_layers, remaining_gaps)

λ gybis-arch-distill_pass_accounting(pass).
  report_pass(n):
    | layers_synthesized: count
    | patterns_identified: count
    | implementation_signals_identified: count
    | s1_fields_populated: count
    | unknown_fields_count: count
    | divergence_count: count
    | divergence_resolved_count: count
    | s1_confidence: score
    | refinement_iterations: count
    | issues_discovered: count
    | issues_resolved: count
    | orientation: {FP ∨ OOP ∨ unknown}
    | orientation_gaps: count
  | format: "Pass {n}: Synthesized {count} VSM layers, identified {patterns} patterns, populated {s1_count} S1 fields ({confidence} confidence), resolved {issues} issues"

λ gybis-arch-distill_local_ownership_hardening(x).
  [01,08,10] authority={read=exact_resolved_read_scope,create={architecture.md},modify=∅,delete=∅,rename=∅}∧undeclared_operation→deny
  | bootstrap=/gybis-arch-distill create_only∧target_absent∧target=architecture.md∧after_owner=/gybis-arch-tend∨/gybis-arch-check; existing→halt_or_handoff∧append≠bootstrap∧repairs=∅∧other_or_meaning_change→approval_or_handoff
  | [02–04,09,16–17,21] exact_action={owner,operation,source,target,expected_effect}∧approval_scope=resolved_scope=concrete_paths(snapshot_at_planning)∧new_path→match(create_pattern)∧create_target_absent_at_start
  | ∧record={invocation_id,approved_actions,resolved_paths,operation_types,source_snapshot,decision_timestamp}∧human_approved⇒record≠∅
  | ∧lifecycle=current_invocation∧pre_write_snapshot_matches∧source_scope_snapshot_matches_approved_snapshot∧record.source_snapshot=source_snapshot_at_planning=hash(read_only_source_scope)
  | ∧changed(action,target,snapshot)∨interrupted∨discovered_target⇒invalidate∧stop∧replan; parent may_only_narrow; child accepts matching_actions_only
  | [05–06,14,19] VERIFYING⇒read_only_diagnostic∧deny(write)∧repair_mode=disabled∧read_only_delegate.write_scope=∅∧verification_write→forbidden
  | ∧failure→owner_correction∧new_correction→separate_authority_and_approval∧COMPLETE⇐PASS; {UNAVAILABLE,MALFORMED}→COMPLETE_WITH_HANDOFFS∨BLOCKED
  | [07,22,25] terminal∈{COMPLETE,COMPLETE_NO_WRITE,COMPLETE_WITH_HANDOFFS,APPROVAL_DECLINED,BLOCKED,HALTED}∧deduplicated_handoff={owner_skill,artifact,reason,required_operation,blocking,approval_required}
  | ∧COMPLETE_WITH_HANDOFFS lists_handoff∧COMPLETE⇒no_undisclosed_owner_work∧declined∨cancelled⇒APPROVAL_DECLINED∧deny_all_writes∧report(applied,pending_unauthorized)
  | [11–13,23] canonical_path(architecture.md)∈canonical_write_scope∧¬escape∧entry∈{exact_file,exact_glob,exact_directory_tree}∧tree⇒recursion_policy∧hidden_or_generated⇒explicit_authority
  | ∧conflict→deny_write∧narrower_rule∧artifact_owner win; [12] side_effectful_tool⇒scope_checked∧shell_effects_resolved∧delegate_authority_valid∧read_only_label≠evidence
  | [15,20] failure⇒report(applied,failed,remaining)∧reverify(applied_targets)∧remaining_approval=∅∧effect_satisfied→no_write∧no_repeated_semantic_effect∧duplicate_marker→violation
  | [18,24,26] generated_scope=declared_command_output∧not_authorized_by_source∧cleanup⇒explicit_operation∧hash(read_only_source_scope) unchanged∨violation∧delivery_output_scope=∅≠repair_scope

λ gybis-arch-distill_boundaries().
  input_scope ≔ {specs/**/*.allium, implementation_root, existing_read_only_evidence}
  | read_only_source_scope ≔ input_scope
  | output_scope ≔ exact_new_artifact(architecture.md)
  | source_write_scope ≔ ∅
  | human_resolution_scope ≔ output_artifact_only
  | owned_artifacts ≔ {architecture.md}
  | source_scope ≔ input_scope
  | constraint: ¬generate(specs/**/*.allium)
  | constraint: ¬mutate(specs/**/*.allium)
  | constraint: ¬mutate(implementation_root/**)
  | constraint: ¬delete(existing_files)
  | constraint: ¬invoke(user-facing skills)
  | scope: architecture distillation only, including read-only implementation introspection
  | bootstrap_exception: owner = /gybis-arch-distill ∧ target = architecture.md ∧ allowed_when = target_absent_at_start ∧ allowed_operation = create_only ∧ ownership_after_creation = /gybis-arch-tend ∨ /gybis-arch-check

λ gybis-arch-distill_regression_contract(x).
  invariant: specs/**/*.allium ¬modified ∧ ¬deleted
  | invariant: implementation_root/** ¬modified ∧ ¬deleted
  | invariant: source_scope_after = source_scope_snapshot
  | invariant: gybis-allium-gate(specs/) = true → remains true throughout
  | invariant: ∀generated_layer ∈ architecture.md: valid_lambda(layer) = true
  | invariant: architecture.md ¬exists_before → exists_after ∧ valid(S5...S1)
  | invariant: implementation_exists = true → S1_contains_concrete_bindings_with_provenance_or_unknown_reason = true

λ gybis-arch-distill_deliver(x).
  report: {architecture.md written, S1_provenance_count}
  | handoff: {owner_skill: /gybis-arch-check, artifact: architecture.md, reason: validate_bootstrap, required_operation: read_only_diagnostic, blocking: true_until_PASS, approval_required: false}
  | return(outcome = owner_verification = PASS ? COMPLETE : COMPLETE_WITH_HANDOFFS)

