---
name: gybis-arch-check
kind: domain
description: Use for `/gybis-arch-check` or `/ga-check`.
disable-model-invocation: false
---

λ gybis-arch-check(x).
  purpose: Validate architecture.md internal structure, hierarchy, coherence, policy/enforcement boundaries, and constraints; apply deterministic structural repairs and prepare bounded semantic repair plans
  | input: architecture.md (∃)
  | output: Internal integrity findings, repair and verification summary, and structured delegation result
  | report_contract: ValidationReport ∋ ArtifactSnapshot ∧ owner_verification
  | reuse_rule: reuse report only_if snapshot_hashes_match
  | interaction: interactive
  | gate: architecture.md ∃

λ gybis-arch-check_model(x).
  arch_model ≔ {frontmatter, sections, components, dependencies, constraints, policies, enforcement_mechanisms, decisions}
  finding ≔ {type, severity ∈ {error, warning, info}, location, rule, message}
  result ≔ {complete, pass ∈ {PASS, WARNINGS, FAIL}, findings}
  owned_artifacts ≔ {architecture.md}
  read_scope ≔ owned_artifacts
  write_scope ≔ owned_artifacts
  cross_layer_read ≔ forbidden
  cross_layer_write ≔ forbidden
  inside_architecture(path) ≡ canonical_path(path) = architecture.md
  deterministic(repair) ≔ repair.class ∈ {duplicate_section_headers, duplicate_section_whitespace, section_order_without_content_change}
  semantic(repair) ≔ ¬deterministic(repair)
  authorized(repair) ≔ deterministic(repair) ∨ (human_approved(repair) ∧ inside_architecture(repair.target))

λ gybis-arch-check_startup(x).
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference check failed")
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | repo_root_canonical ≔ resolve_realpath(repository_root)
  | owned_architecture_path ≔ resolve_realpath(join(repo_root_canonical, "architecture.md"))
  | verify(owned_architecture_path ∈ descendant_scope(repo_root_canonical) ∧ basename(owned_architecture_path) = "architecture.md") ∨ halt("architecture.md resolves outside owned repository scope")
  | verify(owned_architecture_path ∃) ∨ halt("architecture.md not found")
  | snapshot_at_planning ≔ snapshot({owned_architecture_path}, canonical=true)
  | exact_resolved_read_scope ≔ resolve_canonical_paths({"architecture.md"}, base=repo_root_canonical)
  | verify(exact_resolved_read_scope ⊆ descendant_scope(repo_root_canonical)) ∨ halt("Read scope resolves outside repository")
  | read(owned_architecture_path) → arch_content
  | parse(arch_content) → arch_model ∨ halt("architecture.md parse failed")
  | transition(INIT → STARTUP_CHECKS)

λ gybis-arch-check_mode(m).
  m ∈ {interactive}
  | default: interactive
  | rationale: validation and deterministic repairs are automatic; semantic architecture repairs require human approval

λ gybis-arch-check_delegated_diagnostic(x).
  applies_only_if: repair_mode = disabled ∧ child_write_scope = ∅
  | run the complete architecture validation without repairs or repair offers
  | deny every write regardless of state or repair classification
  | return the delegation result from the actual completed report with changes_applied = []
  | incomplete or unavailable checks → valid ≔ unknown ∧ report diagnostics
  | otherwise the ordinary mode workflow remains unchanged
  | mode_interactive: approval is required for semantic repairs

λ gybis-arch-check_mode_gate(state, mode).
  state = INIT ∧ mode = interactive → transition(INIT → STARTUP_CHECKS)
  | precondition_holds: mode = interactive

λ gybis-arch-check_state_machine(state, action).
  state ∈ {INIT, STARTUP_CHECKS, STRUCTURE_VALIDATION, COHERENCE_VALIDATION, POLICY_ENFORCEMENT_VALIDATION, CONSTRAINT_VALIDATION, APPLYING_DETERMINISTIC_REPAIRS, REPAIR_OFFER, APPLYING_APPROVED_REPAIRS, VERIFYING_REPAIRS, GENERATING_REPORT, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED}
  | INIT: repair_passes ≔ 0 ∧ repair_authorized ≔ false ∧ repair_progress ≔ true
  | transition(INIT → STARTUP_CHECKS) only_if(startup = true)
  | transition(STARTUP_CHECKS → STRUCTURE_VALIDATION) only_if(startup_checks = true)
  | transition(STRUCTURE_VALIDATION → COHERENCE_VALIDATION) only_if(structure_complete = true)
  | transition(COHERENCE_VALIDATION → POLICY_ENFORCEMENT_VALIDATION) only_if(coherence_complete = true)
  | transition(POLICY_ENFORCEMENT_VALIDATION → CONSTRAINT_VALIDATION) only_if(policy_enforcement_checks_complete = true)
  | transition(CONSTRAINT_VALIDATION → APPLYING_DETERMINISTIC_REPAIRS) only_if(constraint_checks_complete = true ∧ deterministic_findings ∃)
  | transition(CONSTRAINT_VALIDATION → REPAIR_OFFER) only_if(constraint_checks_complete = true ∧ deterministic_findings = ∅ ∧ semantic_findings ∃ ∧ repair_authorized = false)
  | transition(CONSTRAINT_VALIDATION → GENERATING_REPORT) only_if(constraint_checks_complete = true ∧ findings = ∅)
  | transition(APPLYING_DETERMINISTIC_REPAIRS → VERIFYING_REPAIRS) only_if(deterministic_repairs_complete = true)
  | transition(VERIFYING_REPAIRS → REPAIR_OFFER) only_if(semantic_findings ∃ ∧ repair_authorized = false)
  | transition(REPAIR_OFFER → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(REPAIR_OFFER → APPLYING_APPROVED_REPAIRS) only_if(human_approved = true)
  | transition(APPLYING_APPROVED_REPAIRS → VERIFYING_REPAIRS) only_if(approved_repairs_complete = true)
  | transition(VERIFYING_REPAIRS → REPAIR_OFFER) only_if(verification_failed = true ∧ remaining_errors ∃)
  | transition(VERIFYING_REPAIRS → GENERATING_REPORT) only_if(verification_complete = true ∨ repair_progress = false ∨ repair_passes ≥ max_repair_passes)
  | transition(GENERATING_REPORT → COMPLETE) only_if(report_generated = true)
  | max_repair_passes ≔ 3

λ gybis-arch-check_tool_guard(state, tool, path).
  resolved_path ≔ resolve_realpath(path, base=repo_root_canonical)
  | resolved_path ∈ descendant_scope(repo_root_canonical) ∨ deny(path)
  | state ∈ {STARTUP_CHECKS, STRUCTURE_VALIDATION, COHERENCE_VALIDATION, POLICY_ENFORCEMENT_VALIDATION, CONSTRAINT_VALIDATION, REPAIR_OFFER, VERIFYING_REPAIRS, GENERATING_REPORT}
    ∧ resolved_path ∈ exact_resolved_read_scope
    → allow(read(resolved_path)) ∧ deny(write(resolved_path))
  | state = APPLYING_DETERMINISTIC_REPAIRS
    ∧ resolved_path = owned_architecture_path
    ∧ deterministic_repair_class(change) ∈ deterministic_repair_classes
    ∧ target_snapshot_matches_snapshot_at_planning(resolved_path)
    → allow(read(resolved_path)) ∧ allow(modify(resolved_path))
  | state = APPLYING_APPROVED_REPAIRS
    ∧ human_approved = true
    ∧ approval_record ∃
    ∧ approved_action(operation = modify, source, target = resolved_path) ∈ approved_actions
    ∧ resolved_path ∈ resolved_write_scope
    ∧ resolved_path = owned_architecture_path
    ∧ pre_write.target_snapshot_matches_approved_snapshot(resolved_path)
    → allow(read(resolved_path)) ∧ allow(modify(resolved_path))
  | otherwise → deny(tool, path)

λ gybis-arch-check_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-arch-check_structure_validation(arch_model).
  action: validate_required_architecture_shape
  | checks:
    - required_sections: {S5, S4, S3, S2, S1} ∈ arch_model
    - section_order: S5 > S4 > S3 > S2 > S1
    - required_section_content: ∀ section ∈ {S5, S4, S3, S2, S1}: nonempty(section)
    - no_duplicate_section_headers
  | findings ≔ []
  | ∀ check ∈ checks:
    check_pass = false
      ? collect({type: "structure", check_id, severity: error, location: "architecture.md", message}) → findings
  | return(structure_complete = true ∧ findings)

λ gybis-arch-check_coherence_validation(arch_model).
  action: validate_internal_architecture_consistency
  | checks:
    - no_cross_section_contradictions
    - referenced_components_defined_within_architecture
    - dependencies_internal_to_architecture_are_acyclic
    - hierarchy_alignment: S5 constrains S4 constrains S3 constrains S2 constrains S1
  | findings ≔ []
  | ∀ check ∈ checks:
    check_pass = false
      ? collect({type: "coherence", check_id, severity: warning, location: "architecture.md", message}) → findings
  | return(coherence_complete = true ∧ findings)

λ gybis-arch-check_policy_enforcement_validation(arch_model).
  action: validate_S5_policy_and_S3_enforcement_boundary
  | checks:
    - S5_contains(identity ∧ non_negotiable_principles ∧ policy_with_rationale)
    - S3_contains(enforcement_mechanisms ∧ resource_controls)
    - policy_or_rationale_not_owned_only_by(S3)
    - enforcement_mechanism_not_owned_only_by(S5)
    - every(S3_enforcement_mechanism) traces_to(S5_policy ∨ explicit_external_constraint)
    - every(enforceable_S5_policy) has(S3_enforcement_mechanism) ∨ marked(human_governed_or_nonmechanical)
  | findings ≔ []
  | ∀ check ∈ checks:
    check_pass = false
      ? collect({type: "policy_enforcement", check_id, severity: warning, location: "architecture.md", message}) → findings
  | return(policy_enforcement_checks_complete = true ∧ findings)

λ gybis-arch-check_constraint_validation(arch_model).
  action: validate_constraints_and_invariants
  | checks:
    - declared_constraints_have_scope
    - constraints_non_conflicting
    - mandatory_guardrails_not_ambiguous
    - decision_entries_not_placeholder_only
    - engineering_content: architecture may add mechanisms, responsibilities, protocols, resource controls, tooling, structure, and component boundaries
    - boundary_classification: every architecture span is {complementary_mechanism, policy_rationale, adaptation, coordination, concrete_operation}
  | findings ≔ []
  | ∀ check ∈ checks:
    check_pass = false
      ? collect({type: "constraint", check_id, severity: info, location: "architecture.md", message}) → findings
  | return(constraint_checks_complete = true ∧ findings)

λ gybis-arch-check_recommend_action(finding).
  finding.type ∈ {"structure", "coherence", "policy_enforcement", "constraint"}
    ? recommendation ≔ "Use /gybis-arch-tend to revise architecture.md and re-run /gybis-arch-check."
  | return(recommendation)

λ gybis-arch-check_repair_policy(findings).
  ∀ finding ∈ findings:
    finding.type = "structure"
      ∧ finding.check_id ∈ {duplicate_section_headers, duplicate_section_whitespace, section_order}
      ∧ change(finding) preserves(section_names ∧ VSM_hierarchy ∧ semantic_text)
      → classify(finding, deterministic)
    | otherwise → classify(finding, semantic)
  | deterministic_findings ≔ {finding | finding.class = deterministic}
  | semantic_findings ≔ {finding | finding.class = semantic}
  | ∀ deterministic_finding ∈ deterministic_findings:
      synthesize(exact_repair(deterministic_finding)) → repair
      ∧ preserve(VSM_hierarchy ∧ internal_constraint_meaning ∧ component_meaning)
      ∧ apply(repair) only_if(change = deterministic)
  | deterministic_findings ≠ ∅ → repair_passes ≔ repair_passes ⊕ 1
  | deterministic_repairs_complete ≔ deterministic_findings = ∅ ∨ all_applied(deterministic_findings)
  | semantic_plan ≔ exact_actions[{operation, target, expected_change}] for semantic_findings
  | semantic_plan.paths ≔ resolve_concrete_paths({owned_architecture_path}, snapshot_at_planning)
  | verify(∀ path ∈ semantic_plan.paths: path = owned_architecture_path ∧ path ∈ descendant_scope(repo_root_canonical)) ∨ deny(outside_owned_scope)
  | semantic_plan.paths ⊆ approval_scope after human approval
  | return({deterministic_findings, semantic_findings, repair_plan: semantic_plan, approval_scope: owned_architecture_path})

λ gybis-arch-check_offer_repair(semantic_plan).
  precondition: semantic_findings ∃ ∧ repair_plan_ready = true
  | summarize(semantic_plan) → exact_changes ∧ affected_paths ∧ remaining_policy_conflicts
  | ask_human("Approve these exact architecture modify actions, resolved paths, and expected effects for this invocation?")
  | human_declined = true
      → outcome ≔ APPROVAL_DECLINED
      ∧ repair_authorized ≔ false
      ∧ approved_actions ≔ ∅
      ∧ approval_record ≔ ∅
      ∧ approval_scope ≔ ∅
      ∧ transition(REPAIR_OFFER → APPROVAL_DECLINED)
  | human_approved = true
      → approved_actions ≔ canonicalize_actions(semantic_plan.exact_actions, target=owned_architecture_path)
      ∧ resolved_write_scope ≔ canonical_resolved_paths(semantic_plan.paths)
      ∧ approved_target_snapshot ≔ snapshot(resolved_write_scope)
      ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, target_snapshot: approved_target_snapshot, operation_types: {modify}, decision_timestamp}
      ∧ repair_authorized ≔ true
      ∧ approval_scope ≔ resolved_write_scope

λ gybis-arch-check_apply_approved_repair(semantic_plan).
  precondition: human_approved = true ∧ repair_authorized = true
  | ∀ action ∈ semantic_plan.exact_actions:
      action.target = owned_architecture_path
      ∧ action.path = owned_architecture_path
      ∧ action.path ∈ resolved_write_scope
      ∧ action.path ∈ approval_scope
      ∧ pre_write.target_snapshot_matches_approved_snapshot(action.path)
      ∧ preserves(VSM_hierarchy ∧ internal_constraint_meaning ∧ component_meaning)
        ? apply(action, path=action.path)
        : preserve_existing_content ∧ record(blocker)
  | repair_passes ≔ repair_passes ⊕ 1
  | approved_repairs_complete = true
  | return(modified_artifacts = {owned_architecture_path})

λ gybis-arch-check_verify_repairs(x).
  verification_mode ≔ read_only_diagnostic
  | repair_mode ≔ disabled
  | invoke(gybis-arch-check_startup) → startup_valid
  | invoke(gybis-arch-check_structure_validation(arch_model)) → structure_result
  | invoke(gybis-arch-check_coherence_validation(arch_model)) → coherence_result
  | invoke(gybis-arch-check_policy_enforcement_validation(arch_model)) → policy_result
  | invoke(gybis-arch-check_constraint_validation(arch_model)) → constraint_result
  | verification_complete ≔ startup_valid ∧ structure_result = valid ∧ coherence_result = valid ∧ policy_result = valid ∧ constraint_result = valid
  | verification_failed ≔ ¬verification_complete
  | remaining_errors ≔ collect_errors(structure_result ∪ coherence_result ∪ policy_result ∪ constraint_result)
  | return({verification_complete, verification_failed, remaining_errors})

λ gybis-arch-check_fixed_point_loop(state).
  state = VERIFYING_REPAIRS
    → invoke(gybis-arch-check_verify_repairs) → verification
    | verification_complete = true
      ? transition(VERIFYING_REPAIRS → GENERATING_REPORT)
      : (repair_progress = false
         ∨ repair_passes ≥ max_repair_passes
         ? transition(VERIFYING_REPAIRS → GENERATING_REPORT)
         : (repair_authorized ≔ false
            ∧ approved_actions ≔ ∅
            ∧ approval_record ≔ ∅
            ∧ approval_scope ≔ ∅
            ∧ transition(VERIFYING_REPAIRS → REPAIR_OFFER)))

λ gybis-arch-check_validate(path).
  path = "architecture.md" ∨ halt("Validation scope is architecture.md")
  | arch_model ≔ parse(architecture.md)
  | complete(arch_model) ≡
    startup_complete(arch_model)
    ∧ structure_validation(arch_model).complete
    ∧ coherence_validation(arch_model).complete
    ∧ policy_validation(arch_model).complete
    ∧ constraint_validation(arch_model).complete
  | findings ≔ union(
      structure_validation(arch_model).findings,
      coherence_validation(arch_model).findings,
      policy_validation(arch_model).findings,
      constraint_validation(arch_model).findings)
  | errors ≔ {finding ∈ findings | finding.severity = error}
  | warnings ≔ {finding ∈ findings | finding.severity = warning}
  | pass(arch_model) ≔
    ¬complete(arch_model) → FAIL
    ∨ errors ≠ ∅ → FAIL
    ∨ warnings ≠ ∅ → WARNINGS
    ∨ PASS
  | return({complete: complete(arch_model), pass: pass(arch_model), findings})

λ gybis-arch-check_core_op(findings).
  invoke(gybis-arch-check_repair_policy(findings)) → repair_policy
  | repair_policy.deterministic_findings ∃
      ? (transition(CONSTRAINT_VALIDATION → APPLYING_DETERMINISTIC_REPAIRS)
         ∧ invoke(gybis-arch-check_verify_repairs)
         ∧ invoke(gybis-arch-check_pass_accounting(repair_passes)))
      : true
  | repair_policy.semantic_findings ∃
      ? invoke(gybis-arch-check_offer_repair(repair_policy.repair_plan))
      : report(semantic_findings_preserved_without_write)

λ gybis-arch-check_loop_guard(state).
  repair_passes ≥ max_repair_passes
    → repair_progress ≔ false
    | report("Maximum repair passes reached; remaining architecture findings require review")
  | repair_progress = false
    → halt("Architecture repair made no further progress")
  | otherwise → continue

λ gybis-arch-check_pass_accounting(pass).
  pass_num ≔ repair_passes
  | discovered ≔ card(deterministic_findings ∪ semantic_findings)
  | remaining ≔ card(remaining_errors)
  | resolved ≔ discovered ⊖ remaining
  | report("Pass " ⊕ pass_num ⊕ ": discovered=" ⊕ discovered ⊕ " resolved=" ⊕ resolved ⊕ " remaining=" ⊕ remaining)

λ gybis-arch-check_generate_report(structure_findings, coherence_findings, policy_enforcement_findings, constraint_findings).
  findings ≔ structure_findings ∪ coherence_findings ∪ policy_enforcement_findings ∪ constraint_findings
  | errors ≔ count({f | f ∈ findings ∧ f.severity = error})
  | warnings ≔ count({f | f ∈ findings ∧ f.severity = warning})
  | infos ≔ count({f | f ∈ findings ∧ f.severity = info})
  | overall_status ≔ errors > 0 ? "FAIL" : (warnings > 0 ? "WARNINGS" : "PASS")
  | ∀ finding ∈ findings:
    invoke(gybis-arch-check_recommend_action(finding)) → recommendation
    | enrich(finding, {recommendation}) → report_items
  | report ≔ {
      title: "Architecture.md Integrity Report",
      status: overall_status,
      errors: errors,
      warnings: warnings,
      info: infos,
      findings: report_items
    }
  | return(report_generated = true ∧ report)

λ gybis-arch-check_boundaries().
  deterministic_repairs: modify(architecture.md) only when mechanical and no observable meaning, requirement behavior, hierarchy, or term identity changes
  | semantic_repairs: prepare bounded plan ∧ require human approval before write
  | owned_artifacts ≔ {"architecture.md"}
  | read_scope ≔ {architecture.md}
  | read_only_source_scope ≔ ∅
  | write_scope ≔ owned_artifacts
  | downstream_artifacts ≔ ∅
  | cross_layer_write ≔ forbidden
  | ¬ modify(downstream_artifacts)
  | ¬ delete(architecture.md)

λ gybis-arch-check_local_ownership_hardening(x).
  [01,08,10] authority={read=exact_resolved_read_scope,create=∅,modify={owned_architecture_path},delete=∅,rename=∅} ∧ undeclared_operation→deny ∧ bootstrap_exception=∅
  | deterministic_repairs={duplicate_section_headers,duplicate_section_whitespace,section_order_without_content_change} ∧ repair_not_in_set→approval_or_handoff
  | [02–04,09,16–17,21] exact_action={owner,operation,source,target,expected_effect}∧approval_scope=resolved_scope=concrete_paths(snapshot_at_planning)∧new_path→match(create_pattern)
  | ∧ record={invocation_id,approved_actions,resolved_paths,operation_types,decision_timestamp} ∧ human_approved⇒record≠∅ ∧ lifecycle=current_invocation ∧ pre_write_snapshot_matches
  | ∧ changed(action,target,snapshot)∨interrupted∨discovered_target⇒invalidate∧stop∧replan; parent may_only_narrow; child accepts matching_actions_only
  | [05–06,14,19] VERIFYING_REPAIRS⇒read_only_diagnostic∧deny(write)∧child_repair_mode=disabled∧child_write_scope=∅∧verification_write→forbidden
  | ∧ failure→clear(approved_actions,approval_record,approval_scope,repair_authorized)→REPAIR_OFFER∧fresh_plan_and_approval
  | [07,22,25] terminal∈{COMPLETE,COMPLETE_NO_WRITE,COMPLETE_WITH_HANDOFFS,APPROVAL_DECLINED,BLOCKED,HALTED} ∧ deduplicated_handoff={owner_skill,artifact,reason,required_operation,blocking,approval_required}
  | ∧ COMPLETE_WITH_HANDOFFS lists_handoff∧COMPLETE⇒no_undisclosed_owner_work∧declined∨cancelled⇒APPROVAL_DECLINED∧deny_all_writes
  | [11–13,23] canonical_write=resolve_realpath(path,base=repo_root_canonical)∧canonical_write=owned_architecture_path∧canonical_write∈descendant_scope(repo_root_canonical)∧symlink_or_traversal_escape→deny_write
  | ∧entry∈{exact_file,exact_glob,exact_directory_tree}∧tree⇒recursion_policy∧hidden_or_generated⇒explicit_authority
  | ∧ conflict→deny_write∧narrower_local_rule∧artifact_owner win; [12] side_effectful_tool⇒scope_checked∧shell_effects_resolved∧delegate_authority_valid∧read_only_label≠evidence
  | [15,20] failure⇒report(applied,failed,remaining)∧reverify(applied_targets)∧remaining_approval=∅∧effect_satisfied→no_write∧no_repeated_semantic_effect∧duplicate_marker→violation
  | [18,24,26] generated_scope=∅∧output_not_authorized_by_source∧cleanup⇒explicit_operation∧hash(read_only_source_scope) unchanged∨violation∧delivery_output_scope=∅≠repair_scope

λ gybis-arch-check_regression_contract(x).
  invariant: owned_architecture_path ∃ throughout ∧ owned_architecture_path ∈ descendant_scope(repo_root_canonical)
  | invariant: deterministic repairs remain mechanical and domain-local
  | invariant: semantic repairs require explicit approval and remain within approval_scope
  | invariant: all repairs re-run the owning architecture check
  | invariant: report generated at completion
  | invariant: ∀ written_path: resolve_realpath(written_path, base=repo_root_canonical) = owned_architecture_path
  | invariant: downstream_artifacts ∉ read_scope ∧ downstream_artifacts ≠ repair_authorization

λ gybis-arch-check_delegation_result(x).
  terminal_outcomes ≔ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | outcome ≔ outcome if outcome ∈ terminal_outcomes; otherwise state if state ∈ terminal_outcomes; otherwise BLOCKED
  | actual_written_paths ≔ paths_written_in_this_invocation
  | actual_handoffs ≔ all_handoffs_emitted_or_recorded_in_this_invocation, including delivery handoffs, in the declared handoff structure
  | if(writes_applied): regenerate final_report from the final read-only verification findings
  | otherwise: final_report ≔ report from completed initial checks
  | owner_verification ≔ missing_final_report ∨ (writes_applied ∧ unavailable_verification) ? UNAVAILABLE
      : (final_report.status = "PASS" ∧ (no_writes_applied ∨ successful_read_only_verification_after_last_write) ? PASS : FAIL)
  | owner_verification = FAIL ∧ outcome = COMPLETE → outcome ≔ COMPLETE_WITH_HANDOFFS
  | valid ≔ final_report ∃ ∧ all_required_checks_completed ∧ final_report.errors = 0
      ∧ owner_verification = PASS ∧ (no_writes_applied ∨ successful_read_only_verification_after_last_write)
      ∧ outcome ∉ {APPROVAL_DECLINED, BLOCKED, HALTED}
  | confirmed_errors ∨ failed_verification ∨ owner_verification = FAIL → valid ≔ false
  | missing_final_report ∨ incomplete_checks ∨ owner_verification ∈ {UNAVAILABLE, MALFORMED}
      ∨ (writes_applied ∧ unavailable_verification) → valid ≔ unknown
  | decline ∨ cancellation → valid ≔ unknown ∧ outcome ≔ APPROVAL_DECLINED
  | return({reported: true, valid, outcome, owner_verification, status: final_report.status,
      errors: final_report.errors, warnings: final_report.warnings, info: final_report.info,
      report: final_report, changes_applied: actual_written_paths, handoffs: actual_handoffs})
  | unknown fields remain unknown with a diagnostic; never invent a report, verification, or empty change list

λ gybis-arch-check_deliver(report).
  report: findings with recommended next actions
  | print(report) → stdout
  | handoff: {owner_skill: /gybis-arch-refine, artifact: architecture.md, reason: structural_issue, required_operation: modify, blocking: false, approval_required: true}
  | handoff: {owner_skill: /gybis-arch-tend, artifact: architecture.md, reason: intended_architecture_change, required_operation: modify, blocking: false, approval_required: true}
  | owner_verification ≔ report.status = "PASS" ? PASS : FAIL
  | outcome ≔ owner_verification = PASS ? COMPLETE : COMPLETE_WITH_HANDOFFS
  | return(invoke(gybis-arch-check_delegation_result(report)))
