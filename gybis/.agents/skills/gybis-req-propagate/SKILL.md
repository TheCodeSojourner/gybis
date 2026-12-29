---
name: gybis-req-propagate
kind: domain
description: Use for `/gybis-req-propagate` or `/gr-propagate`.
disable-model-invocation: true
---

λ gybis-req-propagate(x).
  purpose: Propagate binding requirements to ready downstream stages, bootstrap vocabulary.md, and report evidence-based REQ dispositions without forcing artifacts where no distinct effect exists
  | input: requirements/ (valid per gybis-req-check)
  | input_from_parent: optional preapproved_repair_plan from /gybis-req-check ∨ vocabulary_bootstrap_only from /gybis-weed
  | output: vocabulary.md bootstrapped ∧ updated specs/tests with REQ traceability annotations ∧ architecture delta report
  | report_contract: source snapshot, target snapshot, owner VerificationReport, and ownership transfer
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: interactive
  | gate: requirements/ ∃ ∧ req_check_status(requirements/) ∈ {PASS, WARNINGS}

λ gybis-req-propagate_ownership_hardening(x).
  source_scope ≔ requirements/ | target_scope ≔ exact_resolved_approved_downstream_paths | read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/, test_paths, implementation_evidence}
  | write_scope ≔ target_scope | source_write_scope ≔ ∅ | approval_scope ≔ target_scope | unapproved_target ≔ unchanged
  | create_scope ≔ exact_absent_approved_targets_only | modify_scope ≔ exact_existing_approved_annotation_targets_only | delete_scope ≔ rename_scope ≔ ∅
  | operation_not_declared → deny | approved_action ≔ {owner, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, source_snapshot, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∧ source_snapshot_matches_approved_source_snapshot ∨ halt("Target or source changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_delegation: child_repair_mode = disabled ∧ child_write_scope = ∅
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ read_only_diagnostic | owning_check.repair_mode ≔ disabled | new_correction → separate_authority_and_approval
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: {owner: current_skill, target: vocabulary.md, allowed_when: vocabulary.md_absent_at_start, allowed_operation: create_only, ownership_after_creation: /gybis-vocab-tend}; existing_target → separate_append_approval_or_handoff | deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ declared_annotation_and_bootstrap_output | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation | protected_source_scope ≔ read_scope ∖ write_scope | hash(protected_source_scope) unchanged
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-req-propagate_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | preload: [internal/gybis-allium-normalize]
  | precondition: requirements/ ∃ ∧ readable = true
  | if(preapproved_repair_plan ∃): verify(preapproved_repair_plan.approved_by_human = true ∧ exact_propagation_targets ∃) ∨ halt("Invalid or broad parent propagation authorization")
  | modified_artifacts ≔ ∅
  | if(specs/**/*.allium ¬∃): report(NO_SPECS) as absence-of-work, not failure
  | transition(INIT → STARTUP_CHECKS)

λ gybis-req-propagate_weed_vocabulary_bootstrap(x).
  applies_only_if: parent = /gybis-weed ∧ vocabulary_bootstrap_only = true
  | this path replaces the normal propagation state machine for this invocation; direct invocation is unchanged
  | verify(requirements/ ∃ ∧ vocabulary.md ¬∃) ∨ halt("Vocabulary bootstrap preconditions not met")
  | read(requirements/) → reqs | vocabulary_plan ≔ derive_vocabulary_from_binding_requirements(reqs)
  | vocabulary_plan includes a valid empty vocabulary when requirements contain no canonical term candidates
  | exact_action ≔ {owner: /gybis-req-propagate, operation: create, source: requirements/, target: vocabulary.md, expected_effect: bootstrap_vocabulary}
  | snapshot(requirements/, vocabulary.md) → approved_snapshot
  | approved_snapshot records both requirement contents and vocabulary.md absence
  | ask_human("Approve creation of vocabulary.md from these requirements and this exact plan?") → decision
  | decision ≠ yes → outcome ≔ APPROVAL_DECLINED ∧ deny_all_writes ∧ return({outcome, changes_applied: [], handoffs: []})
  | human_approved ≔ true ∧ approved_actions ≔ {exact_action}
  | resolved_write_scope ≔ approval_scope ≔ {canonical_path(vocabulary.md)}
  | approval_record ≔ {invocation_id: current_invocation, approved_actions: [exact_action], resolved_paths: [vocabulary.md], operation_types: [create], source_snapshot: approved_snapshot, decision_timestamp}
  | source_snapshot_matches_approved_source_snapshot ≔ source_matches(approved_snapshot)
  | target_snapshot_matches_approved_snapshot ≔ target_matches(approved_snapshot)
  | source_snapshot_matches_approved_source_snapshot ∧ target_snapshot_matches_approved_snapshot
      ∨ halt("Requirements or target changed; renewed approval required")
  | state ≔ BOOTSTRAPPING_VOCAB | create(vocabulary.md, vocabulary_plan) | modified_artifacts ≔ {vocabulary.md}
  | invoke(/gybis-vocab-check, repair_mode = disabled, child_write_scope = ∅) → verification
  | handoffs ≔ verification.handoffs if present; otherwise unknown
  | unavailable(verification) ∨ verification.valid ≠ true → return({outcome: BLOCKED, changes_applied: [vocabulary.md], verification, handoffs})
  | return({outcome: COMPLETE, changes_applied: [vocabulary.md], verification, handoffs})
  | no annotations, test runs, or writes to architecture, specs, tests, implementation, or requirements are permitted on this path

λ gybis-req-propagate_mode(m).
  interaction_modes: {interactive}
  | default: interactive
  | rationale: exact downstream targets and effects require human approval for the current invocation

λ gybis-req-propagate_mode_gate(state, mode).
  state = INIT ∧ mode = interactive → transition(STARTUP_CHECKS)
  | precondition_holds: mode ∈ interaction_modes

λ gybis-req-propagate_state_machine(state, action).
  state ∈ {INIT, STARTUP_CHECKS, READING_REQS, ASSESSING_STAGE_READINESS, MATCHING_SPEC_CLAUSES, APPROVAL, ANNOTATING_SPECS_TESTS, ANNOTATION_TEST_RUNNING, BOOTSTRAPPING_VOCAB, DETECTING_ARCH_DELTAS, COMPUTING_STAGE_DISPOSITIONS, VERIFYING, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | transition(INIT, startup) → STARTUP_CHECKS
  | transition(STARTUP_CHECKS, verify_ok) → READING_REQS
  | transition(STARTUP_CHECKS, verify_fail) → HALTED
  | transition(READING_REQS, reqs_read) → ASSESSING_STAGE_READINESS
  | transition(ASSESSING_STAGE_READINESS, stage_checks_complete) → MATCHING_SPEC_CLAUSES
  | transition(MATCHING_SPEC_CLAUSES, propagation_plan_complete) → APPROVAL
  | state = APPROVAL → invoke(gybis-req-propagate_request_approval(req_to_targets, vocabulary_plan))
  | transition(APPROVAL, human_approved = true ∧ approval_record ≠ ∅) → ANNOTATING_SPECS_TESTS
  | transition(APPROVAL, human_declined = true) → APPROVAL_DECLINED
  | transition(ANNOTATING_SPECS_TESTS, annotations_written) → ANNOTATION_TEST_RUNNING
  | transition(ANNOTATION_TEST_RUNNING, test_suite_passes = true) → BOOTSTRAPPING_VOCAB
  | transition(ANNOTATION_TEST_RUNNING, test_suite_passes = false ∧ test_paths ∈ modified_artifacts) → BLOCKED
  | transition(ANNOTATION_TEST_RUNNING, test_suite_passes = false ∧ test_paths ∉ modified_artifacts ∧ test_stage_not_ready) → BOOTSTRAPPING_VOCAB
  | transition(BOOTSTRAPPING_VOCAB, vocabulary_seeded ∨ vocabulary_extended ∨ no_REQs ∨ no_candidates ∨ no_vocabulary_change ∨ vocabulary_stage_pending) → DETECTING_ARCH_DELTAS
  | transition(DETECTING_ARCH_DELTAS, delta_report_complete) → COMPUTING_STAGE_DISPOSITIONS
  | transition(COMPUTING_STAGE_DISPOSITIONS, dispositions_complete) → VERIFYING
  | transition(VERIFYING, verify_ok) → COMPLETE
  | transition(VERIFYING, verify_fail) → COMPLETE_WITH_HANDOFFS
  | on BLOCKED ∨ COMPLETE_WITH_HANDOFFS: remaining_approval ≔ ∅ ∧ report(applied_actions, failed_action, remaining_actions)

λ gybis-req-propagate_tool_guard(state, tool, path).
  path ∈ read_scope → allow(read(path))
  | state = ANNOTATING_SPECS_TESTS
      ∧ human_approved = true
      ∧ approval_record ≠ ∅
      ∧ operation = modify
      ∧ approved_action(owner = /gybis-req-propagate, operation = modify, target = canonical_path(path)) ∈ approved_actions
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ canonical_path(path) ∈ specs/ ∪ exact_test_paths
      ∧ target_snapshot_matches_approved_snapshot
      ∧ source_snapshot_matches_approved_source_snapshot
    → allow(write(path))
  | state = BOOTSTRAPPING_VOCAB
      ∧ human_approved = true
      ∧ approval_record ≠ ∅
      ∧ operation ∈ {create, modify}
      ∧ approved_action(owner = /gybis-req-propagate, operation = operation, target = vocabulary.md) ∈ approved_actions
      ∧ canonical_path(path) = vocabulary.md
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ target_snapshot_matches_approved_snapshot
      ∧ source_snapshot_matches_approved_source_snapshot
    → allow(write(path))
  | otherwise → deny_write
  | constraint: ¬mutate(architecture.md) ∧ ¬mutate(requirements/)
  | rationale: architecture is bootstrapped by /gybis-vocab-propagate; vocabulary.md IS bootstrapped here (greenfield) and owned by the vocab skills thereafter

λ gybis-req-propagate_pre_tool_check(state, tool, path).
  enforce(tool_guard(state, tool, path)) → permit(tool) ∨ halt("tool not permitted in this state")

λ gybis-req-propagate_match_spec_clauses(reqs, vocab_content, arch_content, spec_content, test_content, stage_checks).
  action: classify_requirement_scope_and_compute_per_stage_dispositions
  | vocabulary_precision: requirement clause bodies use exact canonical terms from vocabulary.md; lower-layer spelling changes are representation-only and preserve meaning
  | architecture_boundary: detect engineering-only content and route it to architecture or an approved requirements change without silently restating behavior
  | binding_REQs ≔ all clauses
  | downstream_stages ≔ {vocabulary, architecture, specs, tests_and_implementation}
  | ∀ stage ∈ downstream_stages: readiness(stage) ≔ stage_checks[stage].artifact_present = true ∧ stage_checks[stage].valid = true
  | ready_stages ≔ {stage | stage_checks[stage].artifact_present = true ∧ stage_checks[stage].valid = true}
  | pending_stages ≔ downstream_stages ∖ ready_stages
  | ∀ REQ ∈ binding_REQs, stage ∈ downstream_stages:
    ¬readiness(stage) → disposition(REQ, stage) ≔ pending_stage
    | evidence(REQ, stage) ∃ → disposition(REQ, stage) ≔ represented ∧ record(evidence)
    | no_distinct_effect(REQ, stage) → disposition(REQ, stage) ≔ no_change_needed ∧ record(reason)
    | otherwise → disposition(REQ, stage) ≔ uncovered ∧ collect({REQ, stage, coverage_gap})
  | ∀ uncovered REQ in ready specs/tests stages: map_existing_targets_or_report_gap; never invent behavior
  | output: {REQ → downstream_targets} ∧ {REQ, stage → disposition}
  | dispositions ∈ {represented, no_change_needed, pending_stage, uncovered}
  | no_change_needed requires a concise, layer-specific reason; do not infer from missing artifacts
  | rationale_exclusion: coverage matching operates on the lambda clause body only — rationale: lines are never coverage targets, never annotated, never counted as assertions
  | accounting_convergence: every binding REQ × downstream_stage receives a disposition; uncovered remains a visible warning, not a fabricated completion
  | all binding REQs remain propagation candidates for ready stages; pending stages receive pending_stage dispositions

λ gybis-req-propagate_request_approval(req_to_targets, vocabulary_plan).
  precondition: state = APPROVAL
  | test_run_action ≔ if(test_command_effects ∃)
      {owner: /gybis-req-propagate, operation: run_test, source: test_command_effects.source_paths, target: test_generated_scope, expected_effect: verify_tests}
    else ∅
  | test_command_effects.unresolved = true → outcome = BLOCKED ∧ deny_all_writes
  | exact_actions ≔ map(req_to_targets ∪ vocabulary_plan, {owner: /gybis-req-propagate, operation, source, target, expected_effect}) ∪ test_run_action
  | resolved_write_scope ≔ concrete_paths(map(exact_actions, target))
  | source_snapshot ≔ hash(concrete_paths(map(exact_actions, source)))
  | ask_human("Approve these exact propagation actions, operations, targets, and effects for this invocation? [yes/no]") → decision
  | decision = yes
      ? human_approved ≔ true
        ∧ approved_actions ≔ exact_actions
        ∧ approval_scope ≔ resolved_write_scope
        ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: map(exact_actions, operation), source_snapshot, decision_timestamp}
      : human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ deny_all_writes
  | return(approval_record)

λ gybis-req-propagate_assess_stage_readiness(x).
  action: assess_existing_downstream_stages
  | stage_checks ≔ {vocabulary: {artifact_present: false, valid: false, errors: unknown}, architecture: {artifact_present: false, valid: false, errors: unknown}, specs: {artifact_present: false, valid: false, errors: unknown}, tests_and_implementation: {artifact_present: false, valid: false, errors: unknown}}
  | vocabulary.md ∃ → invoke(gybis-req-propagate_capture_stage_check(vocabulary, /gybis-vocab-check)) → raw_vocab_result
    | stage_checks.vocabulary ≔ invoke(gybis-req-propagate_normalize_stage_result(vocabulary, true, raw_vocab_result))
  | architecture.md ∃ → invoke(gybis-req-propagate_capture_stage_check(architecture, /gybis-arch-check)) → raw_arch_result
    | stage_checks.architecture ≔ invoke(gybis-req-propagate_normalize_stage_result(architecture, true, raw_arch_result))
  | specs/**/*.allium ∃ → invoke(internal/gybis-allium-gate(specs/)) → raw_specs_result
    | stage_checks.specs ≔ invoke(gybis-req-propagate_normalize_stage_result(specs, true, raw_specs_result))
  | test_paths ∃ ∧ test_command ∃
      → test_command_effects ≔ invoke(gybis-req-propagate_classify_test_command(test_command))
      ∧ test_command_effects.unresolved = false
      ∧ test_generated_scope ≔ concrete_paths(test_command_effects.generated_output)
      ∧ stage_checks.tests_and_implementation ≔ {artifact_present: true, valid: unknown, errors: unknown, pending_authorized_run: true}
  | test_paths ∃ ∧ test_command ¬∃ → stage_checks.tests_and_implementation ≔ {artifact_present: true, valid: false, errors: unknown}
  | artifact(stage) ¬∃ ∨ stage_checks[stage].valid = false → readiness(stage) ≔ pending_stage
  | otherwise → readiness(stage) ≔ ready
  | test_stage_not_ready ≔ stage_checks.tests_and_implementation.valid ≠ true
  | downstream_stages ≔ {vocabulary, architecture, specs, tests_and_implementation}
  | ready_stages ≔ {stage | stage_checks[stage].artifact_present = true ∧ stage_checks[stage].valid = true}
  | pending_stages ≔ downstream_stages ∖ ready_stages
  | absent_or_invalid stage → report(pending_stage); ¬halt(other_ready_stages)
  | output: {stage_checks, ready_stages, pending_stages}
  | return(stage_checks_complete = true)

λ gybis-req-propagate_capture_stage_check(stage, validator).
  | invoke(validator, repair_mode = disabled, child_write_scope = ∅) → raw_result
  | validator_accepts_read_only_mode = true ∨ halt("Read-only owner verification unavailable")
  | if(validator_halts ∨ validator_returns_malformed_result): raw_result ≔ {valid: false, errors: 1, diagnostic: validation_failure}
  | return(raw_result)

λ gybis-req-propagate_normalize_stage_result(stage, artifact_present, owner_result).
  | errors ≔
    stage ∈ {vocabulary, architecture} ? owner_result.errors
    : stage = specs ? (owner_result = true ? 0 : 1)
    : stage = tests_and_implementation ? (owner_result = true ∨ owner_result.test_suite_passes = true ∨ owner_result.passed = true ? 0 : 1)
    : 1
  | return({artifact_present, valid: artifact_present ∧ errors = 0, errors})

λ gybis-req-propagate_refresh_modified_stage_readiness(modified_artifacts).
  action: rerun_owner_checks_for_modified_stages
  | vocabulary.md ∈ modified_artifacts → invoke(gybis-req-propagate_capture_stage_check(vocabulary, /gybis-vocab-check)) → raw_vocab_result
    | stage_checks.vocabulary ≔ invoke(gybis-req-propagate_normalize_stage_result(vocabulary, true, raw_vocab_result))
    | readiness.vocabulary ≔ stage_checks.vocabulary.valid ? ready : pending_stage
    | stage_checks.vocabulary.valid = false → vocabulary_stage_pending ≔ true
  | specs/ ∈ modified_artifacts → invoke(internal/gybis-allium-gate(specs/)) → raw_specs_result
    | stage_checks.specs ≔ invoke(gybis-req-propagate_normalize_stage_result(specs, true, raw_specs_result))
    | readiness.specs ≔ stage_checks.specs.valid ? ready : pending_stage
  | test_paths ∈ modified_artifacts → invoke(gybis-req-propagate_run_tests) → raw_test_result
    | stage_checks.tests_and_implementation ≔ invoke(gybis-req-propagate_normalize_stage_result(tests_and_implementation, true, raw_test_result))
    | readiness.tests_and_implementation ≔ stage_checks.tests_and_implementation.valid ? ready : pending_stage
    | test_stage_not_ready ≔ stage_checks.tests_and_implementation.valid ≠ true
  | downstream_stages ≔ {vocabulary, architecture, specs, tests_and_implementation}
  | ready_stages ≔ {stage | stage_checks[stage].artifact_present = true ∧ stage_checks[stage].valid = true}
  | pending_stages ≔ downstream_stages ∖ ready_stages
  | return(stage_checks, ready_stages, pending_stages)

λ gybis-req-propagate_annotate(REQ, target).
  precondition: readiness(target.stage) = ready
  action: write_traceability_annotation
  | spec annotation: REQ designator recorded in the .allium clause metadata or adjacent comment
  | test annotation: test names/assertions reference REQ designator (REQ-TEST-001 handshake)
  | constraint: annotation only; ¬alter_spec_behavior ∧ ¬alter_test_assertions
  | write(target) → modified_artifacts ≔ modified_artifacts ∪ {target}
  | output: annotated targets

λ gybis-req-propagate_run_tests(x).
  action: resolve_test_command_and_run
  | resolution: architecture S1 test fields ∨ repository conventions
  | test_command_effects ≔ invoke(gybis-req-propagate_classify_test_command(test_command))
  | test_command_effects.unresolved = true → deny_run ∧ report(unresolved_test_command_effects) ∧ BLOCKED
  | generated_scope ≔ concrete_paths(test_command_effects.generated_output)
  | generated_scope ≠ ∅ ∧ every output is canonical and within declared_command_output_scope
  | approved_action(owner = /gybis-req-propagate, operation = run_test, source = test_command_effects.source_paths, target = generated_scope, expected_effect = verify_tests) ∈ approved_actions
  | human_approved = true ∧ approval_record ≠ ∅ ∧ source_snapshot_matches_approved_source_snapshot
  | run(test_command)
  | test_suite_passes = true → proceed
  | test_suite_passes = false → report failures ∧ outcome = BLOCKED ∧ remaining_approval = ∅
  | strict rule: COMPLETE requires test_suite_passes = true (session-19 convergence pattern)

λ gybis-req-propagate_classify_test_command(test_command).
  action: classify_before_execution
  | command_effects ≔ resolve(shell_command, generators, delegated_tools, read_paths, source_paths, target_paths, generated_output)
  | every_effect_resolved ≔ command_effects ∃ ∧ all(command_effects.paths = concrete_paths) ∧ command_effects.undeclared = ∅
  | every_effect_resolved = false → {unresolved: true, denied: true}
  | every_effect_resolved = true → {unresolved: false, denied: false, generated_output: command_effects.generated_output, source_paths: command_effects.source_paths, target_paths: command_effects.target_paths}

λ gybis-req-propagate_seed_vocab_candidates(reqs, coverage_map).
  action: bootstrap_vocabulary_from_requirement_terms
  | source: terms used in all binding REQ clause bodies lacking canonical definitions — rationale: lines are excluded from term extraction
  | if(binding_REQs = ∅): return(vocabulary_seeded = false ∧ no_REQs = true) ∧ ¬write(vocabulary.md)
  | if(candidates = ∅): return(vocabulary_seeded = false ∧ no_candidates = true) ∧ ¬write(vocabulary.md)
  | if(vocabulary.md ¬∃ ∧ candidates ∃):
    synthesize_bootstrap(vocabulary.md, candidates) → seeded_vocabulary
    | frontmatter: {status: draft, seeded_from: requirements/}
    | unresolved_synonym_conflicts → recorded as open questions in vocabulary.md
    | write(vocabulary.md) → persisted ∧ modified_artifacts ≔ modified_artifacts ∪ {vocabulary.md}
    | rationale: greenfield bootstrap — /gybis-vocab-tend, /gybis-vocab-refine and /gybis-vocab-weed own vocabulary.md from here on
  | if(vocabulary.md ∃ ∧ readiness(vocabulary) = ready):
    exact_append_approval = true
      ∧ append_new_candidates_only(vocabulary.md, candidates) → persisted
    | if(new_candidates ∃): modified_artifacts ≔ modified_artifacts ∪ {vocabulary.md} ∧ vocabulary_extended ≔ true
    | if(new_candidates = ∅): no_vocabulary_change ≔ true
    | ¬overwrite(existing_canonical_terms)
    | rationale: seeded vocabulary is owned by the vocab skills; propagation only adds new terms
  | if(vocabulary.md ∃ ∧ readiness(vocabulary) = pending_stage): report(pending_stage) ∧ ¬write(vocabulary.md) ∧ vocabulary_stage_pending ≔ true
  | handoff: seeded vocabulary → /gybis-vocab-tend resolves conflicts
  | output: vocabulary.md seeded_or_extended

λ gybis-req-propagate_detect_arch_deltas(reqs, arch_content).
  action: report_architecture_gaps
  | if(stage_checks.architecture.valid ≠ true): ∀ binding REQ → disposition(architecture, pending_stage)
  | if(stage_checks.architecture.valid = true): ∀ binding REQ whose constraint is absent/unrepresented:
    collect({REQ, delta_description, severity})
  | represented constraint → disposition(architecture, represented, evidence)
  | no distinct architectural effect → disposition(architecture, no_change_needed, reason)
  | output: arch_delta_report (diagnosis only; resolution via /gybis-arch-tend)
  | rationale: check/tend boundary — propagate reports, arch-tend applies human-approved corrections

λ gybis-req-propagate_verify(x).
  action: verify_propagation_convergence
  | invoke(gybis-req-propagate_refresh_modified_stage_readiness(modified_artifacts))
  | invoke(gybis-req-propagate_match_spec_clauses(reqs, vocab_content, arch_content, spec_content, test_content, stage_checks)) → final_stage_dispositions
  | checks:
    - ∀ binding REQ ∧ ready_stage: disposition ∈ {represented, no_change_needed, uncovered} with evidence ∨ reason
    - ∀ binding REQ ∧ not_ready_stage: disposition = pending_stage
    - uncovered dispositions remain visible in coverage_gaps; do not loop or claim them resolved
    - annotations consistent (no dangling designators)
    - modified test_paths ∃ → test_suite_passes = true
    - modified specs/ ∃ → gybis-allium-gate = true
    - vocabulary_seeded = true → gybis-vocab-check.errors = 0
    - (vocabulary.md ∃ ∧ stage_checks.vocabulary.errors = 0 ∧ existing canonical terms preserved) ∨ no_REQs = true ∨ no_candidates = true ∨ vocabulary_stage_pending = true
  | verify_ok ≔ ∀ check = true
  | verification_write → forbidden
  | on issues: report_new_correction_and_replan

λ gybis-req-propagate_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-req-propagate_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | reqs_annotated ≔ card(reqs_annotated)
  | coverage_gaps ≔ card(coverage_gaps)
  | vocabulary_terms ≔ card(vocabulary_terms_seeded)
  | report("Pass " ⊕ pass_num ⊕ ": annotated=" ⊕ reqs_annotated ⊕ " gaps=" ⊕ coverage_gaps ⊕ " vocab_terms=" ⊕ vocabulary_terms ⊕ " tests_pass=" ⊕ test_suite_passes)

λ gybis-req-propagate_boundaries().
  ¬ modify(requirements/)
  | ¬ modify(architecture.md)
  | ¬ delete(specs/)
  | ¬ delete(test_paths)
  | ¬ overwrite(existing_canonical_terms in vocabulary.md)

λ gybis-req-propagate_regression_contract(x).
  | invariant: every binding REQ has a computed disposition per ready stage
  | invariant: not-ready stages remain pending; never coerce them to uncovered or explicit_NA
  | invariant: no_change_needed requires a reason and is not inferred from absence alone
  | invariant: uncovered dispositions are reported for owning follow-up and are not counted as resolved
  | invariant: annotations consistent (no dangling designators)
  | invariant: test_paths modified → test_suite_passes = true at completion
  | invariant: specs modified → gybis-allium-gate = true at completion
  | invariant: vocabulary.md seeded when ¬∃ at INIT ∧ existing terms never overwritten
  | invariant: all_modifications ⊆ {vocabulary.md, specs/, test_paths}
  | invariant: all_modifications ⊆ exact_resolved_approved_targets
  | invariant: repeated_annotation ∧ existing_effect_satisfied → no_write
  | invariant: annotations do not duplicate markers

λ gybis-req-propagate_deliver(x).
  | handoff: vocabulary conflicts → /gybis-vocab-tend | suggested_next: unresolved conflicts → invoke(/gybis-req-weed)
  | return(complete = true)