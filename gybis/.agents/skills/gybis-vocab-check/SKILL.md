---
name: gybis-vocab-check
kind: domain
description: Use for `/gybis-vocab-check` or `/gv-check`.
disable-model-invocation: false
---

λ gybis-vocab-check(x).
  purpose: Validate vocabulary.md internal syntax, completeness, identity, synonym, and association integrity; apply deterministic repairs and prepare bounded semantic repair plans
  | input: vocabulary.md (∃)
  | output: Internal integrity findings, repair and verification summary, and structured delegation result
  | report_contract: ValidationReport ∋ ArtifactSnapshot ∧ owner_verification
  | reuse_rule: reuse report only_if snapshot_hashes_match
  | interaction: interactive
  | gate: vocabulary.md ∃

λ gybis-vocab-check_model(x).
  vocab_model ≔ {frontmatter, terms, synonyms, related, usage, examples}
  finding ≔ {type, severity ∈ {error, warning, info}, location, rule, message}
  result ≔ {complete, pass ∈ {PASS, WARNINGS, FAIL}, findings}
  owned_artifacts ≔ {vocabulary.md}
  read_scope ≔ owned_artifacts
  write_scope ≔ owned_artifacts
  cross_layer_read ≔ forbidden
  cross_layer_write ≔ forbidden
  inside_vocabulary(path) ≡ canonical_path(path) = vocabulary.md
  deterministic(repair) ≔ repair.class ∈ {whitespace, markdown_structure, duplicate_section_whitespace, reciprocal_association_format}
  semantic(repair) ≔ ¬deterministic(repair)
  authorized(repair) ≔ deterministic(repair) ∨ (human_approved(repair) ∧ inside_vocabulary(repair.target))

λ gybis-vocab-check_related_semantics(x).
  related ≡ association(non_directional)
  | reciprocal_links_allowed = true
  | note: two_way_links_are_normal_associations_not_circular_dependency_errors

λ gybis-vocab-check_startup(x).
  read(vocabulary.md) → content
  | parse(content) → vocab_data ∨ halt("vocabulary.md is not valid markdown or YAML frontmatter")
  | transition(INIT → STARTUP_CHECKS)

λ gybis-vocab-check_mode(m).
  interaction_modes: {interactive}
  | default: interactive
  | rationale: validation and deterministic repairs are automatic; semantic term repairs require human approval

λ gybis-vocab-check_delegated_diagnostic(x).
  applies_only_if: repair_mode = disabled ∧ child_write_scope = ∅
  | run the complete vocabulary validation without repairs or repair offers
  | deny every write regardless of state or repair classification
  | return the delegation result from the actual completed report with changes_applied = []
  | incomplete or unavailable checks → valid ≔ unknown ∧ report diagnostics
  | otherwise the ordinary interactive workflow remains unchanged

λ gybis-vocab-check_mode_gate(state, mode).
  | state = INIT ∧ mode = interactive → transition(INIT → STARTUP_CHECKS)
  | precondition_holds: mode ∈ interaction_modes

λ gybis-vocab-check_tool_guard(state, tool, path).
  allow(read(path)) only_if(path ∈ read_scope)
  | state = APPLYING_DETERMINISTIC_REPAIRS ∧ path = "vocabulary.md"
    → allow(read(path)) ∧ allow(write(path)) only_if(change = deterministic)
  | state = APPLYING_APPROVED_REPAIRS ∧ human_approved = true ∧ path = "vocabulary.md"
    ∧ path ∈ resolved_write_scope ∧ path ∈ approval_scope
    ∧ approved_action(target = path)
    → allow(read(path)) ∧ allow(write(path))
  | operation ∈ {create, delete, rename} → deny(operation(path))
  | otherwise → deny(write(path))

λ gybis-vocab-check_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-vocab-check_state_machine(state, action).
  state ∈ {INIT, STARTUP_CHECKS, SYNTAX_VALIDATION, COMPLETENESS_CHECK, SEMANTIC_ANALYSIS, APPLYING_DETERMINISTIC_REPAIRS, REPAIR_OFFER, APPLYING_APPROVED_REPAIRS, VERIFYING_REPAIRS, GENERATING_REPORT, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED}
  | INIT: repair_passes ≔ 0 ∧ repair_authorized ≔ false ∧ repair_progress ≔ true
  | transition(INIT → STARTUP_CHECKS) only_if(startup = true)
  | transition(STARTUP_CHECKS → SYNTAX_VALIDATION) only_if(startup_checks = true)
  | transition(SYNTAX_VALIDATION → COMPLETENESS_CHECK) only_if(syntax_ok = true)
  | transition(SYNTAX_VALIDATION → APPLYING_DETERMINISTIC_REPAIRS) only_if(syntax_fail = true ∧ deterministic_findings ∃)
  | transition(SYNTAX_VALIDATION → REPAIR_OFFER) only_if(syntax_fail = true ∧ deterministic_findings = ∅ ∧ semantic_findings ∃)
  | transition(SYNTAX_VALIDATION → GENERATING_REPORT) only_if(syntax_fail = true ∧ findings = ∅)
  | transition(COMPLETENESS_CHECK → SEMANTIC_ANALYSIS) only_if(completeness_ok = true)
  | transition(COMPLETENESS_CHECK → APPLYING_DETERMINISTIC_REPAIRS) only_if(completeness_fail = true ∧ deterministic_findings ∃)
  | transition(COMPLETENESS_CHECK → REPAIR_OFFER) only_if(completeness_fail = true ∧ deterministic_findings = ∅ ∧ semantic_findings ∃)
  | transition(COMPLETENESS_CHECK → GENERATING_REPORT) only_if(completeness_fail = true ∧ findings = ∅)
  | transition(SEMANTIC_ANALYSIS → APPLYING_DETERMINISTIC_REPAIRS) only_if(deterministic_findings ∃)
  | transition(SEMANTIC_ANALYSIS → REPAIR_OFFER) only_if(semantic_findings ∃ ∧ deterministic_findings = ∅ ∧ repair_authorized = false)
  | transition(SEMANTIC_ANALYSIS → GENERATING_REPORT) only_if(analysis_complete = true ∧ findings = ∅)
  | transition(APPLYING_DETERMINISTIC_REPAIRS → VERIFYING_REPAIRS) only_if(deterministic_repairs_complete = true)
  | transition(VERIFYING_REPAIRS → REPAIR_OFFER) only_if(semantic_findings ∃ ∧ repair_authorized = false)
  | transition(REPAIR_OFFER → APPLYING_APPROVED_REPAIRS) only_if(human_approved = true)
  | transition(REPAIR_OFFER → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(APPLYING_APPROVED_REPAIRS → VERIFYING_REPAIRS) only_if(approved_repairs_complete = true)
  | transition(VERIFYING_REPAIRS → GENERATING_REPORT) only_if(verification_complete = true)
  | transition(VERIFYING_REPAIRS → COMPLETE_WITH_HANDOFFS)
      only_if(owner_verification = FAIL ∧ remaining_errors ∃ ∧ approval_state_cleared = true
        ∧ complete_handoffs_disclosed = true)
      ∧ outcome ≔ COMPLETE_WITH_HANDOFFS
  | transition(VERIFYING_REPAIRS → BLOCKED)
      only_if(owner_verification ∈ {UNAVAILABLE, MALFORMED} ∧ approval_state_cleared = true)
      ∧ outcome ≔ BLOCKED
  | transition(GENERATING_REPORT → COMPLETE) only_if(report_generated = true)

λ gybis-vocab-check_syntax_validation(vocab_data).
  action: validate_vocabulary_md_yaml_and_structure
  | checks:
    - frontmatter ∃ ∧ valid(YAML)
    - required_fields: created ∃, last_updated ∃, status ∃
    - status ∈ {draft, active, stable}
    - markdown_structure: sections are valid markdown
    - ∀ term: markdown_parsing_ok
  | issues ≔ []
  | ∀ check ∈ checks:
    check_pass = false
      ? collect({check_id, severity: error, message}) → issues
  | return(syntax_ok = (count(issues) = 0), issues)

λ gybis-vocab-check_completeness_check(vocab_data).
  action: validate_completeness_of_term_definitions
  | ∀ term ∈ vocabulary_terms:
    - definition ∃ ∧ nonempty → ok ∨ collect({term, "missing_definition", severity: error})
    - (deprecated_synonyms ∃ ∨ deprecated_synonyms = ∅) → ok ∨ collect({term, "invalid_synonyms_field", severity: error})
    - (related ∃ ∨ related = ∅) → ok ∨ collect({term, "invalid_related_field", severity: error})
    - (usage ∃ ∨ usage = ∅) → ok ∨ collect({term, "missing_usage_information", severity: warning})
    - (examples ∃ ∨ examples = ∅) → ok ∨ collect({term, "missing_examples", severity: info})
  | issues ≔ collected_completeness_issues
  | return(completeness_ok = (count(issues where severity = error) = 0), issues)

λ gybis-vocab-check_semantic_analysis(vocab_data, vocabulary_terms).
  action: analyze_internal_term_consistency_and_relationships
  | semantic_checks:
    - related_association_model: Related is non-directional association
      | reciprocal_links_detected > 0
        ? allow(reciprocal_links)
    - ∀ term ∈ vocabulary_terms: relate_count ≔ count(related)
      | relate_count = 0
        ? collect({term, "orphaned_term_no_relationships", severity: info})
      | ¬(∀ related_term ∈ term.related: related_term ∈ vocabulary_terms)
        ? collect({term, "references_undefined_related_term", severity: warning})
      | term ∈ term.related
        ? collect({term, "self_reference_in_related", severity: warning})
    - ∀ pair(term_i, term_j) ∈ vocabulary_terms:
      i < j ∧ term_i.canonical = term_j.canonical
      → collect({term_i, term_j, "duplicate_canonical_name", severity: error})
    - deprecated_synonym_conflicts: ∀ term: (term.canonical ∉ term.deprecated_synonyms)
      | canonical_not_in_deprecated = true ∨ collect({term, "canonical_appears_in_deprecated", severity: error})
  | issues ≔ collected_semantic_issues
  | return(semantic_ok = ¬(∃ issue ∈ issues | issue.severity = error), issues)

λ gybis-vocab-check_generate_report(syntax_issues, completeness_issues, semantic_issues).
  action: generate_comprehensive_validation_report
  | findings ≔ syntax_issues ∪ completeness_issues ∪ semantic_issues
  | errors ≔ count({issue | issue ∈ findings ∧ issue.severity = error})
  | warnings ≔ count({issue | issue ∈ findings ∧ issue.severity = warning})
  | infos ≔ count({issue | issue ∈ findings ∧ issue.severity = info})
  | status ≔ errors > 0 ? "FAIL" : (warnings > 0 ? "WARNINGS" : "PASS")
  | rendered_report ≔
    ```
    # Vocabulary.md Validation Report

    **Overall Status:** [status]
    **Timestamp:** [ISO datetime]
    **File:** vocabulary.md

    ## Syntax Issues [count]
    - [issue] → [suggested fix]
    - ...

    ## Completeness Issues [count]
    - [term]: [issue] → [suggested fix]
    - ...

    ## Semantic Issues [count]
    - [term]: [issue] → [context and suggestion]
    - Association Notes: reciprocal related links are valid and not reported as dependency cycles
    - Orphaned Terms: [list]
    - ...

    ## Summary
    - Errors: [count] (must fix)
    - Warnings: [count] (should fix)
    - Info: [count] (nice to know)

    ## Recommendations
    - [prioritized list of fixes]
    ```
  | return({status, errors, warnings, info: infos, findings, rendered_report})

λ gybis-vocab-check_repair_policy(findings).
  deterministic_repair_classes ≔ {whitespace, markdown_structure, duplicate_section_whitespace, reciprocal_association_format}
  | deterministic_findings ≔ findings where issue ∈ deterministic_repair_classes
    ∧ repair only changes representation and not canonical term identity or meaning
  semantic_findings ≔ findings ∖ deterministic_findings
  | repair_not_in_declared_classes → semantic_or_ambiguous
  | semantic_or_ambiguous → approval_or_handoff
  | apply(deterministic_findings) → deterministic_repairs_complete
  | deterministic_findings ≠ ∅ → repair_passes ≔ repair_passes ⊕ 1
  | exact_actions ≔ ∀ finding ∈ semantic_findings:
      {owner: gybis-vocab-check, operation: modify, source: finding,
        target: "vocabulary.md", expected_effect: finding.suggested_fix}
  | resolved_paths ≔ concrete_paths(map(exact_actions, target)) = {"vocabulary.md"}
  | resolved_write_scope ≔ resolved_paths
  | repair_plan_ready ≔ exact_actions ≠ ∅
  | require(human approval) for canonical-term or definition changes
  | return({deterministic_findings, semantic_findings, exact_actions, resolved_paths,
      resolved_write_scope, approval_scope: resolved_write_scope, repair_plan_ready})

λ gybis-vocab-check_offer_repair(semantic_plan).
  precondition: semantic_findings ∃ ∧ repair_plan_ready = true
  | summarize(semantic_plan) → exact_changes ∧ affected_paths ∧ remaining_policy_conflicts
  | ask_human("Approve these exact vocabulary actions, operations, resolved paths, and expected effects for this invocation?")
  | human_declined = true → repair_authorized ≔ false ∧ outcome = APPROVAL_DECLINED
  | human_approved = true → repair_authorized ≔ true
      ∧ approved_actions ≔ semantic_plan.exact_actions
      ∧ resolved_paths ≔ concrete_paths(semantic_plan.resolved_paths)
      ∧ resolved_write_scope ≔ semantic_plan.resolved_write_scope
      ∧ approval_scope ≔ resolved_write_scope
      ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp}

λ gybis-vocab-check_apply_approved_repair(semantic_plan).
  precondition: human_approved = true ∧ repair_authorized = true
  | ∀ action ∈ semantic_plan.exact_actions:
      action.target = "vocabulary.md"
      ∧ action.target ∈ approval_scope
      ∧ action.target ∈ resolved_write_scope
      ∧ action ∈ approved_actions
      ∧ realized_effect(action) = action.expected_effect
      ∧ all_side_effects(action) ⊆ {vocabulary.md}
        ? apply(action)
        : preserve_existing_content ∧ record(blocker)
  | repair_passes ≔ repair_passes ⊕ 1
  | approved_repairs_complete = true
  | return(modified_artifacts = {vocabulary.md})

λ gybis-vocab-check_verify_repairs(x).
  precondition: state = VERIFYING_REPAIRS ∧ repair_mode = disabled
  invoke(gybis-vocab-check_startup) → startup_valid
  | invoke(gybis-vocab-check_syntax_validation(vocab_data)) → syntax_result
  | invoke(gybis-vocab-check_completeness_check(vocab_data)) → completeness_result
  | invoke(gybis-vocab-check_semantic_analysis(vocab_data, vocabulary_terms)) → semantic_result
  | owner_verification ≔ evidence_result(startup_valid ∧ syntax_result.syntax_ok ∧ completeness_result.completeness_ok ∧ semantic_result.semantic_ok)
  | verification_complete ≔ owner_verification = PASS
  | remaining_errors ≔ collect_errors(syntax_result.issues ∪ completeness_result.issues ∪ semantic_result.issues)
  | owner_verification ≠ PASS
      → repair_authorized ≔ false
      ∧ human_approved ≔ false
      ∧ approved_actions ≔ ∅
      ∧ resolved_write_scope ≔ ∅
      ∧ approval_scope ≔ ∅
      ∧ approval_record ≔ ∅
      ∧ remaining_approval ≔ ∅
      ∧ approval_state_cleared ≔ true
  | owner_verification = FAIL
      → handoff({owner_skill: /gybis-vocab-tend, artifact: vocabulary.md,
          reason: post_write_verification_failure, required_operation: modify,
          blocking: true, approval_required: separate})
      ∧ complete_handoffs_disclosed ≔ true
  | return({verification_complete, remaining_errors})

λ gybis-vocab-check_loop_guard(state).
  max_repair_passes ≔ 3
  | repair_passes ≥ max_repair_passes → repair_progress ≔ false ∧ report("Maximum vocabulary repair passes reached")
  | verification_complete = true → continue
  | repair_progress = false → halt("Vocabulary repair made no further progress")

λ gybis-vocab-check_validate(path).
  path = "vocabulary.md" ∨ halt("Validation scope is vocabulary.md")
  | vocab_model ≔ parse(vocabulary.md)
  | complete(vocab_model) ≡
    startup_complete(vocab_model)
    ∧ syntax_validation(vocab_model).complete
    ∧ completeness_validation(vocab_model).complete
    ∧ semantic_analysis(vocab_model).complete
  | findings ≔ union(
      syntax_validation(vocab_model).findings,
      completeness_validation(vocab_model).findings,
      semantic_analysis(vocab_model).findings)
  | errors ≔ {finding ∈ findings | finding.severity = error}
  | warnings ≔ {finding ∈ findings | finding.severity = warning}
  | pass(vocab_model) ≔
    ¬complete(vocab_model) → FAIL
    ∨ errors ≠ ∅ → FAIL
    ∨ warnings ≠ ∅ → WARNINGS
    ∨ PASS
  | return({complete: complete(vocab_model), pass: pass(vocab_model), findings})

λ gybis-vocab-check_core_op(findings).
  invoke(gybis-vocab-check_repair_policy(findings)) → repair_policy
  | repair_policy.deterministic_findings ∃
      ? (invoke(gybis-vocab-check_verify_repairs)
         ∧ invoke(gybis-vocab-check_loop_guard(VERIFYING_REPAIRS)))
      : true
  | repair_policy.semantic_findings ∃
      ? invoke(gybis-vocab-check_offer_repair(repair_policy))
      : report(no_semantic_repairs)

λ gybis-vocab-check_boundaries().
  deterministic_repairs: modify(vocabulary.md) only when mechanical and no canonical term, definition, or user-facing meaning changes
  | semantic_repairs: prepare bounded plan ∧ require human approval before canonical term or meaning changes
  | ¬ read(requirements/ ∨ architecture.md ∨ specs/ ∨ tests/ ∨ implementation/)
  | ¬ modify(requirements/ ∨ architecture.md ∨ specs/ ∨ tests/ ∨ implementation/ ∨ upstream/)
  | ¬ delete(vocabulary.md)

λ gybis-vocab-check_local_ownership_hardening(x).
  01 operation_authority: owned_artifacts = {"vocabulary.md"} ∧ read_scope = exact_resolved({"vocabulary.md"}) ∧ write_scope = owned_artifacts ∧ create_scope = delete_scope = rename_scope = ∅ ∧ modify_scope = owned_artifacts ∧ source_write_scope = ∅ ∧ operation_not_declared → deny | ∀ written_path: written_path ∈ write_scope ∧ unapproved_cross_layer_write → forbidden ∧ no_inferred_approval
  | 02 approved_action ≔ {owner, operation, source, target, expected_effect} ∧ ∀ action: action ∈ approved_actions ∧ one_action_plan ≠ authority_for_multiple_artifacts | (action_changed ∨ target_changed → approval_invalidated)
  | 03 resolved_write_scope ≔ concrete_paths(snapshot_at_planning) = {"vocabulary.md"} ∧ approval_scope = resolved_write_scope ∧ new_path → match(declared_create_pattern) ∧ create_scope ≠ ∅
  | 04 pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | changed_input_affecting_action → approval_invalidated
  | 05 state = VERIFYING_REPAIRS → allow(read(path)) ∧ deny(write(path)) | verification_failure → clear(prior_approval_state) ∧ record fresh_approval_required_handoff ∧ transition(FAIL → COMPLETE_WITH_HANDOFFS; UNAVAILABLE ∨ MALFORMED → BLOCKED) ∧ new_correction → separate_authority_and_approval
  | 06 verification_mode ≔ read_only_diagnostic ∧ owning_check.repair_mode = disabled ∧ verification_write → forbidden
  | 07 outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | COMPLETE_WITH_HANDOFFS lists(owner, artifact, operation, approval) | COMPLETE → owner_verification = PASS ∧ no_undisclosed_owner_work
  | 08 bootstrap_exception ≔ ∅
  | 09 parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations ∧ child_accepts_only_matching_approved_actions
  | 10 deterministic_repair_classes ≔ {whitespace, markdown_structure, duplicate_section_whitespace, reciprocal_association_format} | repair_not_in_declared_classes → semantic_or_ambiguous → approval_or_handoff | meaning_change ≠ deterministic
  | 11 canonical_path("vocabulary.md") ∈ canonical_write_scope ∧ traversal_or_scope_escape → deny
  | 12 side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_label ≠ read_only_evidence
  | 13 scope_entry ≔ exact_file | exact_glob | exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | 14 delegation_mode ∈ {read_only, mutating} | read_only_delegation → child_repair_mode = disabled ∧ child_write_scope = ∅
  | 15 on_failure: report(applied_actions, failed_action, remaining_actions) | reverify(applied_targets) | remaining_approval = ∅
  | 16 approval_scope.lifecycle ≔ current_invocation ∧ approval_not_reusable_across_invocations ∧ interrupted_invocation → renew_confirmation_or_replan
  | 17 approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | 18 generated_scope ≔ declared_command_output ∧ generated_output_not_authorized(source_write_scope) ∧ cleanup_generated → explicit_operation
  | 19 owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | 20 repeated_operation: existing_effect_satisfied → no_write ∧ repeated_semantic_effect = ∅ ∧ duplicate_marker → violation
  | 21 newly_discovered_target → report_only | add_target → stop ∧ request_new_plan_and_approval
  | 22 handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} ∧ deduplicate(handoffs) ∧ retain(unresolved_handoffs)
  | 23 conflicting_scope_rules → deny_write | narrower_local_rule ∧ artifact_owner take_precedence
  | 24 source_scope_snapshot ≔ hash(read_scope \ owned_artifacts) ∧ source_scope_after = source_scope_snapshot ∧ changed_source_without_authority → violation
  | 25 human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes | report(applied_actions, pending_unauthorized_work)
  | 26 delivery_output_scope ≔ ∅

λ gybis-vocab-check_ownership_boundaries(x).
  downstream_artifacts ≠ validation_input ∧ downstream_artifacts ≠ repair_authorization
  | all_writes = {"vocabulary.md"} | semantic_term_repair → exact_approved_vocabulary_action | downstream_change ≠ implicit

λ gybis-vocab-check_regression_contract(x).
  invariant: vocabulary.md ∃ throughout
  | invariant: deterministic repairs remain mechanical and domain-local
  | invariant: semantic repairs require explicit approval and remain within approval_scope
  | invariant: all repairs re-run the owning vocabulary check
  | invariant: ∀ written_path: written_path = vocabulary.md
  | invariant: downstream_artifacts ∉ read_scope ∧ downstream_artifacts ≠ repair_authorization
  | invariant: report generated at completion

λ gybis-vocab-check_delegation_result(x).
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
  | return({reported: true, valid, outcome, complete: outcome ∈ {COMPLETE, COMPLETE_NO_WRITE}, status: final_report.status, errors: final_report.errors,
      warnings: final_report.warnings, info: final_report.info, report: final_report,
      changes_applied: actual_written_paths, handoffs: actual_handoffs})
  | unknown fields remain unknown with a diagnostic; never invent a report, verification, or empty change list

λ gybis-vocab-check_deliver(report).
  report: report
  | action: output_report_to_user
  | print(report.rendered_report) → stdout
  | handoff: structural issues → /gybis-vocab-refine; term changes → /gybis-vocab-tend
  | return(invoke(gybis-vocab-check_delegation_result(report)))
