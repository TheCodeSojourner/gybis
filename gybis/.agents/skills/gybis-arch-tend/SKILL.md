---
name: gybis-arch-tend
kind: domain
description: Use for `/gybis-arch-tend` or `/ga-tend`.
disable-model-invocation: true
---

λ gybis-arch-tend(x).
  purpose: Evolve architecture based on developer input while maintaining VSM integrity
  | input: architecture.md ∃
  | output: architecture.md evolved with developer-approved changes
  | report_contract: consume ValidationReport ∧ emit owner snapshot and VerificationReport
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: interactive
  | gate: architecture.md ∃

λ gybis-arch-tend_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference check failed")
  | verify(architecture.md ∃) ∨ halt("architecture.md not found")
  | if(vocabulary.md ∃): preload(vocabulary.md) → vocab_terms ∧ vocab_available = true
  | read(internal/reference/vsm-guide.md) → vsm_reference
  | transition(INIT → STARTUP_CHECKS)

λ gybis-arch-tend_mode(m).
  m ∈ {interactive}
  | default: interactive
  | mode_interactive: AI and developer collaborate on architectural refinements

λ gybis-arch-tend_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {interactive} → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive}) → halt("Invalid mode selection")

λ gybis-arch-tend_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, ELICIT_FEEDBACK, ANALYZE_IMPACT, APPLY_CHANGES, VERIFY_COHERENCE, COMPLETE, APPROVAL_DECLINED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → ELICIT_FEEDBACK) only_if(startup_checks = true)
  | transition(ELICIT_FEEDBACK → ANALYZE_IMPACT) only_if(developer_feedback ∃)
  | transition(ANALYZE_IMPACT → APPLY_CHANGES) only_if(impact_analysis ∃)
  | transition(APPLY_CHANGES → VERIFY_COHERENCE) only_if(changes_applied = true)
  | transition(VERIFY_COHERENCE → ELICIT_FEEDBACK) only_if(coherence = false)
  | transition(VERIFY_COHERENCE → COMPLETE) only_if(coherence = true ∧ developer_satisfied = true)

λ gybis-arch-tend_tool_guard(state, tool, path).
  state ∈ {ELICIT_FEEDBACK, ANALYZE_IMPACT, VERIFY_COHERENCE}
    → allow(read(path)) only_if(canonical_path(path) ∈ read_scope) ∧ deny(write(path))
  | state = APPLY_CHANGES
    ∧ human_approved = true
    ∧ approval_record ≠ ∅
    ∧ path = "architecture.md"
    ∧ canonical_path(path) ∈ resolved_write_scope
    ∧ canonical_path(path) ∈ approval_scope
    ∧ approved_action(operation = modify, target = path) ∈ approved_actions
    ∧ target_snapshot_matches_approved_snapshot
    → allow(read(path)) ∧ allow(modify(path))
  | otherwise → deny(write(path))

λ gybis-arch-tend_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-arch-tend_elicit_feedback(x, vocab_available, vocab_terms).
  read(architecture.md) → current_arch
  | parse(current_arch.{S5, S4, S3, S2, S1}) → vsm_layers
  | vocab_context ≔ if(vocab_available): "Please use canonical vocabulary terms from vocabulary.md: [" ⊕ vocab_term_list(vocab_terms) ⊕ "]" : ""
  | ask_developer("Which VSM layers need refinement? (S5 identity/policy, S4, S3 enforcement/resource control, S2, S1, or specific principles) " ⊕ vocab_context) → feedback
  | ask_developer("Orientation for this architecture update? [FP-oriented/OOP-oriented/keep-current]") → orientation_choice
  | parse(feedback) → target_layers ∧ proposed_changes
  | invoke(gybis-arch-tend_classify_policy_enforcement(proposed_changes)) → policy_enforcement_classification
  | flag_non_vocabulary_terms: if(vocab_available ∧ proposed_changes contains term ∉ vocab_terms):
    ∀ non_vocab_term ∈ proposed_changes:
      suggest_canonical_alternative(non_vocab_term, vocab_terms) ∨ ask_if_new_term_should_be_added
  | return(developer_feedback = {target_layers, proposed_changes, orientation_choice, policy_enforcement_classification, vocabulary_aligned})

λ gybis-arch-tend_classify_policy_enforcement(proposed_changes).
  change(policy ∨ rationale ∨ non_negotiable_ground_rule) → target(S5)
  | change(enforcement_mechanism ∨ resource_control ∨ quality_gate ∨ recovery_control) → target(S3)
  | paired(change(S5_policy), change(S3_enforcement_mechanism)) → trace(S5_policy → S3_enforcement_mechanism)
  | mislayered(change) → surface("S5 declares policy and rationale; S3 enforces it through mechanisms")
  | return(classification)

λ gybis-arch-tend_orientation_language_guidance(orientation_choice).
  orientation_choice = OOP-oriented
    ? guidance = {C++: classes/RAII, C#: classes/interfaces/DI, Clojure: protocols/records + Java interop boundary}
  | orientation_choice = FP-oriented
    ? guidance = {C++: immutable values + composition, C#: records + pure functions/LINQ, Clojure: immutable maps + pure functions/transducers}
  | orientation_choice = keep-current
    ? guidance = use(existing_architecture_orientation)
  | orthogonality: error_model_style is a separate axis from FP/OOP orientation

λ gybis-arch-tend_analyze_impact(developer_feedback).
  ∀ layer ∈ developer_feedback.target_layers:
    analyze(change_impact(layer, developer_feedback.proposed_changes)) → impact_analysis(layer)
    | check(hierarchical_consistency(layer, vsm_layers)) → consistency(layer)
  | invoke(gybis-arch-tend_orientation_language_guidance(developer_feedback.orientation_choice)) → orientation_guidance
  | consolidate(impact_analysis, consistency, developer_feedback.policy_enforcement_classification) → impact_report
  | return(impact_analysis = impact_report)

λ gybis-arch-tend_apply_changes(developer_feedback, impact_analysis).
  proposed_actions ≔ {{owner: /gybis-arch-tend, operation: modify, source: change.source, target: architecture.md, expected_effect: change.expected_effect} | change ∈ developer_feedback.proposed_changes}
  | pre_plan: classify_every_span(developer_feedback.proposed_changes) → span_classes
  | for each proposed span:
      | matches_requirement_clause(span) ∨ duplicates_spec_obligation(span) → prohibit_architecture_write ∧ handoff(/gybis-arch-migrate, architecture.md, boundary_violation, report_or_approved_cleanup)
      | mechanism_span ∨ policy_span ∨ adaptation_span ∨ protocol_span ∨ concrete_operation_span → allowed_architecture_content
  | span_classes contains {requirement_duplication, observable_behavior, specification_obligation}
      → remove_span_or_handoff(/gybis-arch-migrate, architecture.md, legacy_boundary_violation, report_only_or_approved_cleanup)
  | resolved_write_scope ≔ resolve_concrete_paths({architecture.md}, snapshot_at_planning)
  | ask_developer("Approve these exact architecture modify actions, resolved path, and effects for this invocation? " ⊕ proposed_actions ⊕ " (yes/no)") → approval
  | approval = yes
    ? (human_approved ≔ true
       ∧ approved_actions ≔ proposed_actions
       ∧ approval_scope ≔ resolved_write_scope
       ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: {modify}, decision_timestamp}
       ∧ ∀ change ∈ developer_feedback.proposed_changes:
           pre_write.target_snapshot_matches_approved_snapshot
             ? apply(change, architecture.md) → upsert(architecture.md)
             : halt("Target changed; renewed approval required"))
    : (human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ return(changes_applied = false) ∧ transition(APPLY_CHANGES → APPROVAL_DECLINED))
  | return(changes_applied = true)

λ gybis-arch-tend_verify_coherence(x).
  verification_mode ≔ read_only_diagnostic
  | repair_mode ≔ disabled
  | read(architecture.md) → updated_arch
  | parse(updated_arch.{S5, S4, S3, S2, S1}) → vsm_layers
  | verify(all_layers ∃) → layers_present ≔ result
  | verify(S5_S1_hierarchy_preserved) → hierarchy_preserved ≔ result
  | verify(internal_consistency(layers)) → internal_consistency ≔ result
  | owner_verification ≔ layers_present ∧ hierarchy_preserved ∧ internal_consistency ? PASS : FAIL
  | layers_present = true ∧ hierarchy_preserved = true ∧ internal_consistency = true
    → return(coherence = true)
  | ¬(layers_present ∧ hierarchy_preserved ∧ internal_consistency)
    → return(coherence = false)

λ gybis-arch-tend_fixed_point_loop(state).
  state = VERIFY_COHERENCE
    → coherence = true ∧ developer_satisfied = true
        ? transition(VERIFY_COHERENCE → COMPLETE)
        : (transition(VERIFY_COHERENCE → ELICIT_FEEDBACK)
           ∧ approved_actions ≔ ∅
           ∧ approval_record ≔ ∅
           ∧ loop_count ≔ loop_count ⊕ 1)

λ gybis-arch-tend_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without convergence")
λ gybis-arch-tend_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | layers_changed ≔ card(layers_changed)
  | remaining_issues ≔ card(remaining_issues)
  | report("Pass " ⊕ pass_num ⊕ ": layers_changed=" ⊕ layers_changed ⊕ " remaining=" ⊕ remaining_issues)
λ gybis-arch-tend_local_ownership_hardening(x).
  [01,08,10] authority={read=exact_resolved_read_scope,create=∅,modify={architecture.md},delete=∅,rename=∅}∧undeclared_operation→deny
  | bootstrap_exception=∅∧deterministic_repair_classes=∅∧semantic_or_ambiguous_or_meaning_change→approval_or_handoff
  | [02–04,09,16–17,21] exact_action={owner,operation,source,target,expected_effect}∧approval_scope=resolved_scope=concrete_paths(snapshot_at_planning)∧new_path→match(create_pattern)
  | ∧record={invocation_id,approved_actions,resolved_paths,operation_types,decision_timestamp}∧human_approved⇒record≠∅∧lifecycle=current_invocation∧create_target_absent∧pre_write_snapshot_matches
  | ∧changed(action,target,snapshot)∨interrupted∨discovered_target⇒invalidate∧stop∧replan; parent may_only_narrow; child accepts matching_actions_only
  | [05–06,14,19] VERIFYING⇒read_only_diagnostic∧deny(write)∧repair_mode=disabled∧read_only_delegate.write_scope=∅∧verification_write→forbidden
  | ∧failure→owner_correction∧new_correction→separate_authority_and_approval∧COMPLETE⇐PASS; {UNAVAILABLE,MALFORMED}→COMPLETE_WITH_HANDOFFS∨BLOCKED
  | [07,22,25] terminal∈{COMPLETE,COMPLETE_NO_WRITE,COMPLETE_WITH_HANDOFFS,APPROVAL_DECLINED,BLOCKED,HALTED}∧deduplicated_handoff={owner_skill,artifact,reason,required_operation,blocking,approval_required}
  | ∧COMPLETE_WITH_HANDOFFS lists_handoff∧COMPLETE⇒no_undisclosed_owner_work∧declined∨cancelled⇒APPROVAL_DECLINED∧deny_all_writes∧report(applied,pending_unauthorized)
  | [11–13,23] canonical_path(architecture.md)∈canonical_write_scope∧¬escape∧entry∈{exact_file,exact_glob,exact_directory_tree}∧tree⇒recursion_policy∧hidden_or_generated⇒explicit_authority
  | ∧conflict→deny_write∧narrower_rule∧artifact_owner win; [12] side_effectful_tool⇒scope_checked∧shell_effects_resolved∧delegate_authority_valid∧read_only_label≠evidence
  | [15,20] failure⇒report(applied,failed,remaining)∧reverify(applied_targets)∧remaining_approval=∅∧effect_satisfied→no_write∧no_repeated_semantic_effect∧duplicate_marker→violation
  | [18,24,26] generated_scope=declared_command_output∧not_authorized_by_source∧cleanup⇒explicit_operation∧hash(read_only_source_scope) unchanged∨violation∧delivery_output_scope=∅≠repair_scope

λ gybis-arch-tend_boundaries().
  owned_artifacts ≔ {"architecture.md"}
  | read_scope ≔ {architecture.md}
  | read_only_source_scope ≔ read_scope \ owned_artifacts
  | write_scope ≔ owned_artifacts
  | adjacent_diagnosis ≔ /gybis-arch-weed
  | handoff(adjacent_diagnosis, exact_owner)
  | ¬ modify(specs/**/*.allium)
  | ¬ modify(implementation)
  | ¬ modify(upstream/)
  | ¬ delete(architecture.md)

λ gybis-arch-tend_regression_contract(x).
  invariant: architecture.md ∃ throughout
  | invariant: S5, S4, S3, S2, S1 ∃ at completion
  | invariant: S5 ⊇ S4 ⊇ S3 ⊇ S2 ⊇ S1 (hierarchy preserved)
  | invariant: internal_consistency = true at completion
  | invariant: all_modifications ⊆ architecture.md
  | invariant: every handoff names owner, artifact, operation, and approval

λ gybis-arch-tend_deliver(x).
  report: {layers_changed, internal_consistency_status}
  | handoff: {owner_skill: /gybis-arch-weed, artifact: architecture.md, reason: owned_architecture_changed, required_operation: diagnose_adjacent_boundary, blocking: false, approval_required: false_for_diagnosis}
  | handoff: {owner_skill: /gybis-arch-check, artifact: architecture.md, reason: verify_owned_change, required_operation: read_only_diagnostic, blocking: true_until_PASS, approval_required: false}
  | parent = /gybis-weed → actual_terminal_outcome ≔ outcome if terminal; otherwise state if terminal; otherwise BLOCKED
      ∧ actual_handoffs ≔ all_handoffs_recorded_or_emitted_in_this_invocation
  | parent = /gybis-weed → return({outcome: actual_terminal_outcome, changes_applied: paths_written_in_this_invocation, handoffs: actual_handoffs})
  | return(outcome = owner_verification = PASS ? COMPLETE : COMPLETE_WITH_HANDOFFS)
