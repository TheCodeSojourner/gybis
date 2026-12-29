---
name: gybis-req-distill
kind: domain
description: Use for `/gybis-req-distill` or `/gr-distill`.
disable-model-invocation: true
---

λ gybis-req-distill(x).
  purpose: Distill initial requirements from existing vocabulary, architecture, specs, and implementation (brownfield entry point), producing requirement clauses plus new vocabulary term candidates
  | input: all present artifacts among {vocabulary.md, architecture.md, specs/**/*.allium, implementation}; read each if present
  | output: requirements/requirements-index.md + requirements/requirements-{module}.md ∧ vocabulary term candidates list (not written to vocabulary.md)
  | report_contract: source snapshot, target snapshot, provenance, inferred semantics, owner VerificationReport
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: interactive
  | gate: (vocabulary.md ∃ ∨ architecture.md ∃ ∨ specs/**/*.allium ∃ ∨ implementation ∃) ∧ requirements/ ¬∃

λ gybis-req-distill_ownership_hardening(x).
  input_scope ≔ exact_resolved_brownfield_read_scope | output_scope ≔ exact_new_requirements_artifacts | owned_artifacts ≔ output_scope
  | read_scope ≔ input_scope | write_scope ≔ output_scope | source_write_scope ≔ ∅ | human_resolution_scope ≔ output_artifact_only
  | create_scope ≔ output_scope | modify_scope ≔ delete_scope ≔ rename_scope ≔ ∅
  | operation_not_declared → deny | approved_action ≔ {owner, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, source_snapshot, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∧ source_snapshot_matches_approved_source_snapshot ∨ halt("Target or source changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_delegation: child_repair_mode = disabled ∧ child_write_scope = ∅
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ read_only_diagnostic | owning_check.repair_mode ≔ disabled | new_correction → separate_authority_and_approval
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: {owner: current_skill, target: exact_new_requirements_artifacts, allowed_when: target_absent_at_start, allowed_operation: create_only, ownership_after_creation: /gybis-req-refine} | deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ declared_command_output | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation | protected_source_scope ≔ read_scope ∖ write_scope | hash(protected_source_scope) unchanged
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-req-distill_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | preload: [internal/gybis-allium-analyse]
  | precondition: downstream artifacts ∃ ∧ requirements/ ¬∃ ∧ artifacts_readable = true
  | gate: artifacts_readable = true → proceed ∨ halt("downstream artifacts unreadable")

λ gybis-req-distill_mode(m).
  interaction_modes: {interactive}
  | default: interactive
  | rationale: exact generated requirements paths require approval for this invocation

λ gybis-req-distill_mode_gate(state, mode).
  state = INIT ∧ mode = interactive → transition(STARTUP_CHECKS)
  | precondition_holds: mode ∈ interaction_modes

λ gybis-req-distill_state_machine(state, action).
  state ∈ {INIT, STARTUP_CHECKS, READING_ARTIFACTS, ANALYSING, EXTRACTING_CONSTRAINTS, CLUSTERING_MODULES, TRANSCRIBING, EXTRACTING_TERM_CANDIDATES, APPROVAL, WRITING_REQS, VERIFYING, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | transition(INIT, startup) → STARTUP_CHECKS
  | transition(STARTUP_CHECKS, verify_ok) → READING_ARTIFACTS
  | transition(STARTUP_CHECKS, verify_fail) → HALTED
  | transition(READING_ARTIFACTS, artifacts_read) → ANALYSING
  | transition(ANALYSING, analysis_complete) → EXTRACTING_CONSTRAINTS
  | transition(EXTRACTING_CONSTRAINTS, constraints_extracted) → CLUSTERING_MODULES
  | transition(CLUSTERING_MODULES, modules_clustered) → TRANSCRIBING
  | transition(TRANSCRIBING, clauses_transcribed) → EXTRACTING_TERM_CANDIDATES
  | transition(EXTRACTING_TERM_CANDIDATES, candidates_extracted) → APPROVAL
  | state = APPROVAL → invoke(gybis-req-distill_request_create_approval(modules, clauses))
  | transition(APPROVAL, human_approved = true ∧ approval_record ≠ ∅) → WRITING_REQS
  | transition(APPROVAL, human_declined = true) → APPROVAL_DECLINED
  | transition(WRITING_REQS, req_files_written) → VERIFYING
  | transition(VERIFYING, verify_ok) → COMPLETE
  | transition(VERIFYING, verify_fail) → COMPLETE_WITH_HANDOFFS
  | COMPLETE_WITH_HANDOFFS: report(applied_create_actions, new_correction_handoff, approval_required = true)

λ gybis-req-distill_tool_guard(state, tool, path).
  read_allowed: ∀state ∧ canonical_path(path) ∈ read_scope
  | write_allowed: state = WRITING_REQS
      ∧ human_approved = true
      ∧ approval_record ≠ ∅
      ∧ approved_action(owner = /gybis-req-distill, operation = create, target = canonical_path(path)) ∈ approved_actions
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ target_absent
      ∧ target_snapshot_matches_approved_snapshot
      ∧ source_snapshot_matches_approved_source_snapshot
  | otherwise → deny_write
  | constraint: ¬mutate(vocabulary.md) ∨ ¬mutate(architecture.md) ∨ ¬mutate(specs/) ∨ ¬mutate(implementation)
  | rationale: vocabulary.md is only written by vocab skills, except the greenfield bootstrap in /gybis-req-propagate (developer-responsibility boundary)

λ gybis-req-distill_pre_tool_check(state, tool, path).
  enforce(tool_guard(state, tool, path)) → permit(tool) ∨ halt("tool not permitted in this state")

λ gybis-req-distill_read_artifacts(x).
  action: read_all_downstream_artifacts
  | if(vocabulary.md ∃): read(vocabulary.md) → vocab_content
  | if(architecture.md ∃): read(architecture.md) → arch_content
  | if(specs/**/*.allium ∃): read_all_specs → spec_content
  | if(implementation ∃): read_sampled(implementation) → impl_content
  | output: {vocab_content, arch_content, spec_content, impl_content}
  | constraint: read-only access

λ gybis-req-distill_extract_constraints(vocab_content, arch_content, spec_content, impl_content).
  action: extract_requirement_grade_constraints
  | sources:
    - vocab: canonical term definitions and relationships that imply contractual obligations
    - arch: non-negotiable principles, declared constraints, policy boundaries
    - specs: behavioral obligations, capacity/bounds rules, failure contracts
    - impl: platform constraints, dependency rules, resource invariants (no-alloc, no-throw, threading)
  | filter: keep only stakeholder-visible or contract-grade obligations; ¬implementation detail
  | output: constraints[] with {origin_artifact, origin_span, severity}
  | rationale: library-contract style constraints (e.g., no heap, persistence semantics) are genuine requirements for contract-grade projects

λ gybis-req-distill_cluster_modules(constraints).
  action: cluster_constraints_into_dependency_ordered_modules
  | clustering: by domain prefix candidate (REQ-PLAT, REQ-VAL, REQ-FN, REQ-<DOMAIN>...)
  | ordering: foundation constraints first; domain conveniences last
  | output: modules[] each with {purpose, scope, governed_REQs, downstream_artifacts}
  | constraint: module N references only modules < N

λ gybis-req-distill_transcribe(constraints, modules).
  action: transcribe_constraints_into_lambda_clauses
  | clause_shape: λ REQ-<DOMAIN>-NNN(x). <normative expression>
  | attribution: ∀ clause: {source: AI_researched_fact, origin_artifact, origin_span}
  | rationale_field: optional `rationale:` line per clause; when present MUST be evidence-derived — either quoted/summarized from {origin_artifact, origin_span} with {rationale_source: origin_artifact} or omitted entirely; ¬fabricate inferred rationale without explicit {rationale_source: AI_inferred} marking
  | rationale: distilled requirements are evidence-derived, not stakeholder-decided; human confirmation happens via review of output
  | output: REQ clauses grouped by module

λ gybis-req-distill_extract_term_candidates(vocab_content, arch_content, spec_content, impl_content).
  action: extract_vocabulary_term_candidates
  | filter: report only terms ∉ vocabulary.md canonical set (existing terms are used as-is, not re-proposed)
  | output: term_candidates[] each with {term, definition, usage_sites, source_artifacts}
  | ¬write(vocabulary.md)
  | handoff: candidates list → /gybis-vocab-tend ingests and human approves
  | rationale: vocabulary.md is read for canonical wording; after bootstrap it is only mutated by vocabulary skills

λ gybis-req-distill_request_create_approval(modules, clauses).
  precondition: state = APPROVAL
  | exact_paths ≔ {requirements/requirements-index.md} ∪ map(modules, requirements/requirements-{module}.md)
  | exact_actions ≔ map(exact_paths, {owner: /gybis-req-distill, operation: create, source: input_scope, target: path, expected_effect: create_distilled_requirements})
  | source_snapshot ≔ hash(concrete_paths(map(exact_actions, source)))
  | ask_human("Approve these exact requirements create actions, paths, and effects for this invocation? [yes/no]") → decision
  | decision = yes
      ? human_approved ≔ true
        ∧ approved_actions ≔ exact_actions
        ∧ resolved_write_scope ≔ concrete_paths(exact_paths)
        ∧ approval_scope ≔ resolved_write_scope
        ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: {create}, source_snapshot, decision_timestamp}
      : human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ deny_all_writes
  | return(approval_record)

λ gybis-req-distill_verify(req_files, term_candidates).
  action: self_check_written_artifacts
  | checks:
    - designators unique ∧ format valid
    - dependency order holds
    - index links resolve
    - term candidates each have definition ∧ usage sites
  | verify_ok ≔ ∀ check = true
  | verification_mode ≔ read_only_diagnostic
  | verification_write → forbidden
  | on issues: report_new_correction_and_replan

λ gybis-req-distill_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-req-distill_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | modules_created ≔ card(modules_created)
  | reqs_transcribed ≔ card(reqs_transcribed)
  | remaining_issues ≔ card(remaining_issues)
  | report("Pass " ⊕ pass_num ⊕ ": modules=" ⊕ modules_created ⊕ " reqs=" ⊕ reqs_transcribed ⊕ " remaining=" ⊕ remaining_issues)

λ gybis-req-distill_boundaries().
  ¬ modify(vocabulary.md)
  | ¬ modify(architecture.md)
  | ¬ modify(specs/)
  | ¬ modify(implementation)
  | ¬ delete(requirements/)

λ gybis-req-distill_regression_contract(x).
  invariant: requirements/ ∃ at completion
  | invariant: zero self_check issues at completion
  | invariant: designators unique ∧ dependency order holds
  | invariant: all_modifications ⊆ requirements/
  | invariant: no source artifact is modified

λ gybis-req-distill_deliver(x).
  handoff: run /gybis-req-check to validate
  | handoff: deliver term_candidates to /gybis-vocab-tend
  | report: {modules_created, REQ_count, term_candidates_count, source_artifacts}
  | return(complete = true)