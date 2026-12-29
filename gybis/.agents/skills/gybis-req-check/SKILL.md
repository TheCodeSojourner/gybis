---
name: gybis-req-check
kind: domain
description: Use for `/gybis-req-check` or `/gr-check`.
disable-model-invocation: true
---

λ gybis-req-check(x).
  purpose: Validate requirements/ internal integrity and, after one explicit approval, repair safely resolvable findings in a bounded check-repair-recheck loop
  | input: requirements/requirements-index.md + requirements/requirements-{module}.md (exist)
  | output: Severity-tagged findings, repair and verification summary, and structured delegation result
  | report_contract: ValidationReport ∋ ArtifactSnapshot ∧ owner_verification
  | reuse_rule: reuse report only_if snapshot_hashes_match
  | interaction: interactive
  | gate: requirements/ ∃ ∧ index ∃

λ gybis-req-check_model(x).
  req_model ≔ {index, modules, clauses, references, footers}
  finding ≔ {type, severity ∈ {error, warning, info}, location, rule, message}
  result ≔ {complete, pass ∈ {PASS, WARNINGS, FAIL}, findings}
  clause_id(clause) ≔ REQ-<DOMAIN>-NNN
  binding(clause) ≔ clause in req_model ∧ ¬explicitly_deferred(clause)
  inside_requirements(path) ≡ canonical_path(path) ⊆ requirements/
  engineering_only(clause) ≡ implementation_mechanism(clause) ∨ resource_control(clause) ∨ tooling_choice(clause) ∨ component_boundary(clause)
  observable_change(clause) ≡ demonstrably_changes_observable_stakeholder_behavior(clause)
  deterministic(repair) ≔ repair.class ∈ {formatting, duplicate_whitespace, derived_footer_regeneration, mechanically_reversible_representation}
  semantic(repair) ≔ ¬deterministic(repair)
  authorized(repair) ≔ deterministic(repair) ∨ (human_approved(repair) ∧ inside_requirements(repair.target))

λ gybis-req-check_ownership_hardening(x).
  owned_artifacts ≔ {requirements/} | read_scope ≔ {requirements/} | write_scope ≔ owned_artifacts
  | downstream_artifacts ≔ ∅ | cross_layer_write ≔ forbidden | approval_scope ≔ resolved_requirements_write_scope
  | create_scope ≔ ∅ | modify_scope ≔ resolved_requirements_write_scope | delete_scope ≔ ∅ | rename_scope ≔ ∅
  | source_scope ≔ read_scope ∖ write_scope | source_write_scope ≔ ∅
  | operation_not_declared → deny | approved_action ≔ {owner, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, source_snapshot, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∧ source_snapshot_matches_approved_source_snapshot ∨ halt("Target or source changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_delegation: child_repair_mode = disabled ∧ child_write_scope = ∅
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ read_only_diagnostic | owning_check.repair_mode ≔ disabled | new_correction → separate_authority_and_approval
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: not_applicable_no_artifact_creation | deterministic_repair_classes ≔ {formatting, duplicate_whitespace, derived_footer_regeneration, mechanically_reversible_representation} | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ declared_command_output | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation | protected_source_scope ≔ source_scope | source_scope_snapshot ≔ hash(protected_source_scope) | source_scope_after = source_scope_snapshot
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-req-check_startup(x).
  invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | verify(requirements/requirements-index.md ∃) ∨ halt("requirements index not found")
  | read(requirements/requirements-index.md) → index_content
  | index_conventions: verify index declares domain_prefixes (closed set) ∧ normative_mapping; missing conventions declarations = warning (consumers would have to re-derive them)
  | read_all(requirements/requirements-*.md) → module_contents
  | parse(module_contents) → req_model ∨ halt("requirements parse failed")
  | transition(INIT → STARTUP_CHECKS)

λ gybis-req-check_mode(m).
  m ∈ {interactive}
  | default: interactive
  | rationale: diagnosis is deterministic; applying repairs requires one explicit human authorization

λ gybis-req-check_mode_gate(state, mode).
  state = INIT ∧ mode = interactive → transition(INIT → STARTUP_CHECKS)
  | precondition_holds: mode = interactive

λ gybis-req-check_state_machine(state, action).
  state ∈ {INIT, STARTUP_CHECKS, DESIGNATOR_VALIDATION, ORDERING_VALIDATION, CLAUSE_VALIDATION, TRACEABILITY_VALIDATION, GENERATING_REPORT, APPLYING_DETERMINISTIC_REPAIRS, REPAIR_OFFER, REPAIR_PLANNING, APPLYING_REPAIRS, VERIFYING_REPAIRS, COMPLETE, APPROVAL_DECLINED}
  | INIT: repair_passes ≔ 0 ∧ repair_authorized ≔ false ∧ repair_progress ≔ true ∧ applied_actions ≔ ∅
  | transition(INIT → STARTUP_CHECKS) only_if(startup = true)
  | transition(STARTUP_CHECKS → DESIGNATOR_VALIDATION) only_if(startup_checks = true)
  | transition(DESIGNATOR_VALIDATION → ORDERING_VALIDATION) only_if(designator_checks_complete = true)
  | transition(ORDERING_VALIDATION → CLAUSE_VALIDATION) only_if(ordering_checks_complete = true)
  | transition(CLAUSE_VALIDATION → TRACEABILITY_VALIDATION) only_if(clause_checks_complete = true)
  | transition(TRACEABILITY_VALIDATION → GENERATING_REPORT) only_if(traceability_checks_complete = true)
  | transition(GENERATING_REPORT → APPLYING_DETERMINISTIC_REPAIRS) only_if(report_generated = true ∧ deterministic_findings ∃)
  | transition(APPLYING_DETERMINISTIC_REPAIRS → VERIFYING_REPAIRS) only_if(deterministic_repairs_complete = true)
  | transition(VERIFYING_REPAIRS → REPAIR_PLANNING) only_if(report_status ≠ "PASS" ∧ semantic_findings ∃)
  | transition(GENERATING_REPORT → REPAIR_PLANNING) only_if(report_generated = true ∧ actionable_findings ∃)
  | transition(GENERATING_REPORT → COMPLETE) only_if(report_generated = true ∧ actionable_findings = ∅)
  | transition(REPAIR_PLANNING → COMPLETE) only_if(repair_plan_ready = false ∨ repair_plan.paths = ∅ ∨ repair_progress = false)
  | transition(REPAIR_PLANNING → REPAIR_OFFER) only_if(repair_plan_ready = true ∧ repair_authorized = false)
  | transition(REPAIR_PLANNING → APPLYING_REPAIRS) only_if(repair_plan_ready = true ∧ repair_authorized = true)
  | transition(REPAIR_OFFER → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(REPAIR_OFFER → APPLYING_REPAIRS) only_if(human_approved = true ∧ repair_authorized = true)
  | transition(APPLYING_REPAIRS → VERIFYING_REPAIRS) only_if(repair_pass_complete = true)
  | transition(VERIFYING_REPAIRS → REPAIR_PLANNING) only_if(report_status ≠ "PASS" ∧ repair_progress = true ∧ repair_passes < max_repair_passes)
  | on transition(VERIFYING_REPAIRS → REPAIR_PLANNING):
      repair_authorized ≔ false
      ∧ approved_actions ≔ ∅
      ∧ approval_record ≔ ∅
      ∧ approval_scope ≔ ∅
      ∧ remaining_approval ≔ ∅
  | transition(VERIFYING_REPAIRS → COMPLETE) only_if(report_status = "PASS" ∨ repair_progress = false ∨ repair_passes ≥ max_repair_passes)
  | max_repair_passes ≔ 3

λ gybis-req-check_tool_guard(state, tool, path).
  path ∈ read_scope → allow(read(path))
  | state = APPLYING_DETERMINISTIC_REPAIRS
      ∧ change_class ∈ deterministic_repair_classes
      ∧ canonical_path(path) ∈ canonical_deterministic_repair_paths
      ∧ canonical_path(path) ∈ requirements/
    → allow(modify(path))
  | state = APPLYING_REPAIRS
      ∧ human_approved = true
      ∧ operation = modify
      ∧ approved_action(owner = action.owner, operation = operation, source = action.source, target = canonical_path(path), expected_effect = action.expected_effect) ∈ approved_actions
      ∧ approved_action.operation = modify
      ∧ approved_action.target = canonical_path(path)
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ target_snapshot_matches_approved_snapshot
      ∧ source_snapshot_matches_approved_source_snapshot
    → allow(modify(path))
  | otherwise → deny(write(path))
  | create(path) ∨ delete(path) ∨ rename(path) → deny
  | repair_plan.paths ⊆ requirements/
  | semantic_repair: approval_scope = exact_resolved_paths
  | rationale: check repairs are requirements-only; downstream artifacts are out of scope

λ gybis-req-check_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-req-check_designator_validation(req_model).
  action: validate_designator_uniqueness_and_format
  | checks:
    - ∀ clause ∈ req_model.clauses:
      matches(clause_id(clause), REQ-<DOMAIN>-NNN) ∨ finding(error, clause.location, malformed_designator)
      ∧ clause_id(clause) unique_in(req_model) ∨ declared_known_collision(clause, req_model.index)
      → declared_known_collision(clause, req_model.index)
        ? finding(warning, clause.location, known_collision_pending_tend)
        : finding(error, clause.location, undeclared_designator_collision)
    - ∀ clause ∈ req_model.clauses:
      domain(clause_id(clause)) ∈ req_model.index.domain_prefixes
      ∨ finding(error, clause.location, undeclared_domain_prefix)
    - ∀ domain ∈ req_model.index.domain_prefixes:
      monotone(numbering(domain, req_model), req_model.index.ordering)
      ∨ finding(info, domain.location, numbering_gap_or_policy_mismatch)
    - project_requirement(req_model.index, domain_order) ≠ none
      → project_requirement(req_model.index, domain_order) ≻ generic_monotonicity
      ∧ preserve(existing_identity(req_model) ∧ numbering(req_model))
    - numbering_change(finding) → explicit_project_convention(finding) ∧ resolvable_references(finding)
      ∨ preserve(existing_identity(finding.subject))
  | findings ≔ collected_designator_findings
  | return(designator_checks_complete = true ∧ findings)

λ gybis-req-check_ordering_validation(req_model).
  action: validate_module_dependency_ordering
  | checks:
    - declared_order ≔ req_model.index.module_order
    - physical_modules ≔ glob(requirements/requirements-*.md)
    - ∀ module ∈ physical_modules: module ∈ declared_order ∧ listed_once(module, declared_order) ∨ finding(error, module, module_not_listed_or_duplicate)
    - ∀ module ∈ declared_order: module ∈ physical_modules ∨ finding(error, module, listed_module_missing)
    - ∀ clause ∈ req_model.clauses: governed_by(clause, req_model.modules) ∨ finding(error, clause.location, orphan_clause)
    - physical_order = declared_order ∨ finding(error, index, module_order_mismatch)
    - ∀ ref ∈ req_model.references:
      target(ref) ∈ req_model.clauses ∨ finding(error, ref.location, missing_target)
      ∧ target(ref) ∈ req_model.clauses
      → classify(ref) ∈ {definition_or_boundary, implementation_dependency, classification_uncertain}
    - classify(ref) = definition_or_boundary → finding(info, ref.location, no_dependency_edge)
    - classify(ref) = implementation_dependency → evidence(source_feature_requires(target_behavior)) ∧ record(ref.source_module, ref.source_req, ref.target_module, ref.target_req, ref.dependency_reason)
      ∨ finding(error, ref.location, unsupported_dependency)
    - classify(ref) = classification_uncertain → finding(info, ref.location, evidence_needed) ∧ ¬infer_dependency(ref)
    - module_order_is_general_progression ∧ ¬index_declares_strict_dependency_order ∧ classify(ref) = implementation_dependency
      → finding(info, ref.location, implementation_prerequisite_order) ∧ ¬finding(error, ref.location, ordering_error)
    - dependency_graph(req_model) contains cycle ∨ finding(error, index, dependency_cycle)
    - index_declares_strict_dependency_order ∧ implementation_dependency_violates_declared_order(req_model) → finding(error, index, explicit_module_order_conflict)
    - ∀ module ∈ req_model.modules: {purpose, scope, governed REQs} sections complete ∨ finding(error, module.location, incomplete_module)
    - ∀ link ∈ req_model.index.links: resolves(link) ∨ finding(error, link.location, broken_index_link)
  | findings ≔ collected_ordering_findings
  | return(ordering_checks_complete = true ∧ findings)

λ gybis-req-check_clause_validation(req_model).
  action: validate_clause_wellformedness
  | checks:
    - ∀ clause ∈ req_model.clauses:
      matches(clause, λ REQ-<DOMAIN>-NNN(x).) ∨ finding(error, clause.location, malformed_lambda)
      ∧ has_normative_operator(clause) ∨ finding(error, clause.location, missing_normative_operator)
      ∧ bound_quantifiers(clause) ∨ finding(error, clause.location, unbound_quantifier)
      ∧ atomic(clause) ∨ compound_by_design(clause) ∨ finding(warning, clause.location, compound_clause)
      ∧ compound_by_design(clause) → marker_in_footer(clause) ∧ approved_by(clause, /gybis-req-tend) ∨ finding(error, clause.location, unapproved_compound_marker)
    - ∀ rationale ∈ req_model.rationales:
      ¬asserts_obligation(rationale) ∨ finding(error, rationale.location, normative_rationale)
    - ∀ clause ∈ req_model.clauses:
      binding(clause) ∧ engineering_only(clause) ∧ ¬observable_change(clause) → finding(error, clause.location, engineering_mechanism_outside_architecture)
      ∧ engineering_only(clause) ∧ observable_change(clause) → finding(info, clause.location, approved_requirement_change_needed) ∧ preserve(clause)
  | findings ≔ collected_clause_findings
  | return(clause_checks_complete = true ∧ findings)

λ gybis-req-check_traceability_validation(req_model).
  action: validate_traceability_footer_integrity
  | checks:
    - ∀ module ∈ req_model.modules:
      footer(module.governed_REQs) = clauses_present(module) ∨ finding(warning, module.location, governed_footer_not_derived)
      ∧ derivable(module.governed_REQs, clauses_present(module)) ∨ finding(warning, module.location, hand_maintained_footer)
    - ∀ clause ∈ req_model.clauses ∧ clause.attribution ∃:
      clause.attribution.source ∈ {stakeholder_decided, AI_researched_fact} ∨ finding(error, clause.location, invalid_attribution_source)
    - ∀ clause ∈ req_model.clauses ∧ rationale(clause) ∃:
      rationale_source(clause) ∈ {origin_artifact, AI_inferred} ∨ finding(error, clause.location, missing_rationale_source)
      ∧ (rationale_source(clause) = AI_inferred ∧ clause.attribution.source = stakeholder_decided)
      → finding(warning, clause.location, inferred_rationale_requires_tend_approval)
  | findings ≔ collected_traceability_findings
  | return(traceability_checks_complete = true ∧ findings)

λ gybis-req-check_recommend_action(finding).
  finding.type ∈ {designator, ordering} → repair_owner ≔ /gybis-req-refine
  | finding.type = clause → repair_owner ≔ /gybis-req-refine
  | finding.type = traceability → repair_owner ≔ /gybis-req-tend
  | recommendation ≔ summarize_safe_action(finding, repair_policy)
  | return({repair_owner, recommendation})

λ gybis-req-check_repair_policy(findings).
  action: build_conservative_repair_plan
  | ∀ finding ∈ findings:
    deterministic(finding.repair)
      → action(finding) ∈ deterministic_actions ∧ apply_without_approval(action(finding))
    ∧ ¬deterministic(finding.repair)
      → action(finding) ∈ semantic_actions ∧ add_to_bounded_plan(action(finding))
  | semantic(finding) ≡ finding.repair.class ∈ {atomicity, designator_identity, clause_meaning, dependencies, attribution, requirement_disposition}
  | preserve(finding.subject) ∧ report(finding) when intent(finding) = unknown
  | project_requirement(index) ≻ index_convention(index) ≻ generic_heuristic
  | designator_repair(finding) → preserve(identity(finding.subject)) unless explicit_project_convention_requires(finding) ∧ references_resolvable(finding)
  | clause_repair(finding) = split → independent_assertions(split) ∧ clear_contract(split) ∨ preserve(finding.subject)
  | clause_repair(finding) = compound_by_design → unambiguous_contract(finding) ∨ preserve(finding.subject)
  | rationale_repair(finding) = remove → source_supported(rationale) ∨ remove_only_rationale(rationale)
  | dependency_repair(finding) = reorder → explicit_index_policy(finding) ∧ record(dependency_evidence(finding))
  | mechanical_repair(finding) → resolve_without_human_question(finding)
  | repair_plan ≔ exact_actions[{owner, operation, source, target, expected_effect}]
      ∧ ∀ action ∈ repair_plan: inside_requirements(action.target) ∧ preserve(normative_meaning(action))
  | repair_plan.targets ≔ concrete_paths(snapshot_at_planning(repair_plan.paths))
  | repair_authorized ≔ human_approved(repair_plan) ∧ repair_plan.paths ⊆ approval_scope
  | return(repair_plan_ready = true ∧ repair_plan)

λ gybis-req-check_offer_repair(report).
  precondition: repair_plan_ready = true
  | summarize(repair_plan by category, proposed changes, affected paths, remaining policy conflicts)
    → ask_human("Approve applying this repair plan and running up to 3 verification passes?")
  | human_approved = false → human_declined ≔ true ∧ outcome = APPROVAL_DECLINED
    ∧ approved_actions ≔ ∅ ∧ approval_record ≔ ∅ ∧ approval_scope ≔ ∅ ∧ remaining_approval ≔ ∅
    ∧ transition(REPAIR_OFFER → APPROVAL_DECLINED)
  | human_approved = true → repair_authorized ≔ true ∧ repair_policy
    ∧ approved_actions ≔ repair_plan.exact_actions
    ∧ resolved_write_scope ≔ concrete_paths(repair_plan.paths)
    ∧ approval_scope ≔ resolved_write_scope
    ∧ source_snapshot ≔ hash(concrete_paths(map(repair_plan.exact_actions, source)))
    ∧ approval_record ≔ {invocation_id, approved_actions: repair_plan.exact_actions, resolved_paths: repair_plan.paths, operation_types: map(repair_plan.exact_actions, operation), source_snapshot, decision_timestamp}
    ∧ preapproved_repair_plan ≔ {approved_by_human: true, approval_source: gybis-req-check, actions: repair_plan.exact_actions, targets: distinct(map(repair_plan.exact_actions, target)), paths: approval_scope}

λ gybis-req-check_apply_repairs(repair_plan).
  precondition: human_approved = true ∧ current_pass ≤ max_repair_passes
  | action: apply_requirements_owned repair actions only, within approved exact paths
  | owner = /gybis-req-tend ∨ /gybis-req-refine → separately invoke owner with matching approved requirements actions
  | parent approval may narrow but never add child targets or operations
  | no_per_finding_questions: use(repair_policy) for mechanical decisions
  | if(owner_skill_has_no_preapproved_plan_contract): do_not_invoke_as_writer ∧ report(owner_skill_handoff_required)
  | unresolved_semantic_conflict → preserve_existing_content ∧ record(blocker)
  | repair_passes ≔ repair_passes ⊕ 1
  | modified_artifacts ≔ paths_written
  | applied_actions ≔ applied_actions ∪ select(approved_actions, target ∈ modified_artifacts)
  | return(repair_pass_complete = true ∧ modified_artifacts)

λ gybis-req-check_verify_repairs(modified_artifacts).
  action: rerun_all_req_checks
  | mode: read_only_diagnostic
  | owning_check.repair_mode ≔ disabled
  | requirements/ modified → designator_uniqueness ∧ dependency_integrity ∧ traceability_integrity
  | repair_progress ≔ findings_decreased ∨ severity_decreased (compared_with_prior_report)
  | stop: report_status = "PASS" ∨ repair_progress = false ∨ repair_passes ≥ max_repair_passes
  | return(verification_complete = true ∧ report ∧ repair_progress)

λ gybis-req-check_validate(index, modules).
  req_model ≔ parse(index, modules)
  complete(req_model) ≡
    startup_complete(req_model)
    ∧ designator_validation(req_model).complete
    ∧ ordering_validation(req_model).complete
    ∧ clause_validation(req_model).complete
    ∧ traceability_validation(req_model).complete
  findings ≔ union(
    designator_validation(req_model).findings,
    ordering_validation(req_model).findings,
    clause_validation(req_model).findings,
    traceability_validation(req_model).findings)
  errors ≔ {finding ∈ findings | finding.severity = error}
  warnings ≔ {finding ∈ findings | finding.severity = warning}
  result ≔
    complete(req_model) = false → {pass: FAIL, findings}
    ∨ errors ≠ ∅ → {pass: FAIL, findings}
    ∨ warnings ≠ ∅ → {pass: WARNINGS, findings}
    ∨ {pass: PASS, findings: ∅}
  return(result)

λ gybis-req-check_generate_report(designator_findings, ordering_findings, clause_findings, traceability_findings).
  findings ≔ ⋃ all finding sets
  | errors ≔ count(severity = error) | warnings ≔ count(severity = warning) | infos ≔ count(severity = info)
  | overall_status ≔ errors > 0 ? "FAIL" : (warnings > 0 ? "WARNINGS" : "PASS")
  | ∀ finding: enrich({repair_owner, recommendation}) → report_items
  | report ≔ {title: "Requirements Integrity Report", status: overall_status, errors, warnings, info, findings: report_items}
  | return(report_generated = true ∧ report)

λ gybis-req-check_boundaries().
  deterministic_repairs: modify mechanical requirements findings automatically
  | semantic_repairs: modify only when human_approved = true ∧ state = APPLYING_REPAIRS ∧ path ∈ repair_plan.paths ∧ path ∈ approval_scope
  | ¬ modify(implementation ∨ upstream/ ∨ skill_files)
  | ¬ delete(requirements/)
  | downstream_artifacts → read_only_out_of_scope
  | ∀ written_path: canonical_path(written_path) ∈ requirements/

λ gybis-req-check_regression_contract(x).
  invariant: requirements/ ∃ throughout
  | invariant: req-check never reads or writes artifacts outside requirements/
  | invariant: diagnosis is read-only until deterministic repair classification completes
  | invariant: deterministic repairs require no semantic approval
  | invariant: deterministic repair writes require change = deterministic
  | invariant: semantic repair writes require human_approved = true
  | invariant: semantic repair writes ⊆ repair_plan.paths ∧ approval_scope
  | invariant: forward_requirement_reference alone ≠ implementation_dependency ∧ ≠ ordering_error
  | invariant: definitional_or_boundary_forward_reference → info ∧ ¬ordering_error
  | invariant: acyclic_forward_implementation_dependency ∧ ¬explicit_strict_module_order → info ∧ record(implementation_prerequisite_order)
  | invariant: classification_uncertain → info ∧ ¬infer(ordering_error)
  | invariant: missing_dependency_target ∨ dependency_cycle ∨ explicit_module_order_conflict → error
  | invariant: Module3_REQ-SEQ-010_to_Module5_REQ-FN-041_under_general_progression → info ∧ ¬ordering_error
  | invariant: repair preserves normative meaning and existing designator identity unless explicit project convention requires a change
  | invariant: repair loop terminates at PASS, no safe progress, or max_repair_passes
  | invariant: report generated at completion
  | invariant: human_declined → applied_actions reports all completed deterministic and approved semantic writes
  | invariant: human_declined → pending_approval = ∅ ∧ remaining_approval = ∅
  | invariant: no_approved_semantic_write after human_declined

λ gybis-req-check_delegation_result(x).
  terminal_outcomes ≔ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | outcome ≔ outcome if outcome ∈ terminal_outcomes; otherwise state if state ∈ terminal_outcomes; otherwise BLOCKED
  | actual_written_paths ≔ paths_written_in_this_invocation
  | actual_handoffs ≔ all_handoffs_emitted_or_recorded_in_this_invocation, including delivery handoffs, in the declared handoff structure
  | if(writes_applied): regenerate final_report from the final read-only verification findings
  | otherwise: final_report ≔ report from completed initial checks
  | valid ≔ final_report ∃ ∧ all_required_checks_completed ∧ final_report.errors = 0
      ∧ (no_writes_applied ∨ successful_read_only_verification_after_last_write)
      ∧ outcome ∉ {APPROVAL_DECLINED, BLOCKED, HALTED}
  | confirmed_errors ∨ failed_verification → valid ≔ false
  | missing_final_report ∨ incomplete_checks ∨ (writes_applied ∧ unavailable_verification) → valid ≔ unknown
  | decline ∨ cancellation → valid ≔ unknown ∧ outcome ≔ APPROVAL_DECLINED
  | return({reported: true, valid, outcome, status: final_report.status, errors: final_report.errors,
      report: final_report, changes_applied: actual_written_paths, handoffs: actual_handoffs})
  | unknown fields remain unknown with a diagnostic; never invent a report, verification, or empty change list

λ gybis-req-check_deliver(report).
  report: concise_summary(report) ⊕ grouped_findings(report)
  | print(report) → stdout
  | if(actionable_findings ∃): build_repair_plan(read_only) → offer_repair(report)
  | if(human_declined): print({outcome: APPROVAL_DECLINED, applied_actions, changes_applied: distinct(map(applied_actions, target)), pending_actions: unauthorized, remaining_approval: ∅}) → stdout ∧ return(invoke(gybis-req-check_delegation_result(report)))
  | if(human_approved): fixed_point_loop(check → plan → repair → verify, max_passes = 3, ask_approval_once = true)
  | print({changes_applied, validation_results, unresolved_blockers, final_status}) → stdout
  | return(invoke(gybis-req-check_delegation_result(report)))