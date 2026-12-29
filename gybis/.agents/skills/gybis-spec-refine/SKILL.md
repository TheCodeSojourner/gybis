---
name: gybis-spec-refine
kind: domain
description: Use for `/gybis-spec-refine` or `/gs-refine`.
disable-model-invocation: true
---

λ gybis-spec-refine(x).
  purpose: Refine valid specifications for structure, clarity, and maintainability while preserving intended behavior
  | input: specs/**/*.allium ∃ ∧ valid
  | output: specs/**/*.allium structurally refined with behavior-preservation evidence
  | report_contract: consume ValidationReport ∧ emit RefinementReport
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | stale_report: run gybis-spec-check only_if report_missing ∨ snapshot_hash_changed
  | interaction: interactive ∨ autonomous(safe_only)
  | gate: specs/**/*.allium ∃ ∧ gybis-allium-gate = true ∧ explicit_human_mode_selection() ≡ true
  | fail_closed: missing_human_mode_selection → halt("Human mode selection is required")

λ gybis-spec-refine_authority(x).
  scope ≔ {owned: resolved_selected_specs, read: specs/**/*.allium ∪ requirements/ ∪ vocabulary.md ∪ architecture.md ∪ tests ∪ implementation,
    create: resolved_approved_new_specs, modify: resolved_approved_specs, delete: resolved_approved_deleted_specs,
    rename: resolved_approved_rename_pairs, generated: declared_command_output, delivery: ∅}
  | owned_artifacts ≔ scope.owned | read_scope ≔ scope.read | create_scope ≔ scope.create | modify_scope ≔ scope.modify
  | delete_scope ≔ scope.delete | rename_scope ≔ scope.rename | write_scope ≔ create_scope ∪ modify_scope ∪ delete_scope ∪ rename_scope
  | canonical_write_scope ≔ canonical(write_scope)
  | source_write_scope ≔ scope.read - scope.owned | downstream_artifacts ≔ read_only ∧ cross_layer_write ≔ forbidden
  | scope.shape ∈ {exact_file, exact_glob, exact_directory_tree} ∧ directory_tree → declared_recursion
  | approval ≔ {action: {owner: /gybis-spec-refine, operation, source, target, expected_effect},
    actions: approved_actions, paths: resolved_write_scope ≔ concrete_paths(create ∪ modify ∪ delete ∪ rename, snapshot_at_planning),
    types: operation_types, record: {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp}}
  | approval_scope ≔ approval.paths | approval_record ≔ approval.record
  | human_approved → approval.record ≠ ∅ | delete/rename → explicit_action_approval | ∀ action: action ∈ approval.actions ∧ stable(action, target, input)
  | approval.scope = approval.paths ∧ lifecycle = current_invocation | interrupted/new_target → stop ∧ replan ∧ renewed_approval
  | write: operation_declared ∧ canonical(target) ∈ canonical(resolved_write_scope) ∧ snapshots_match(target, input)
    ∧ (new target → target ↦ specs/{domain}/*.allium) | undeclared/conflict/traversal → deny
  | deterministic_repair_classes ≔ {formatting, readability_cleanup, warning_cleanup}
    | outside → approval_or_handoff
  | side_effectful(tool) → resolved_scope_check | delegate/read_only_child → child_write_scope = ∅ ∧ child_repair_mode = disabled
  | parent_approval → may_narrow_only | hidden/generated/new_target → explicit_authority_or_stop
  | VERIFYING_VALIDITY ∨ VERIFYING_OBLIGATIONS → diagnostic_read_only ∧ owning_check.repair_mode = disabled ∧ deny(write)
  | failure → report({applied, failed, remaining}) ∧ reverify(applied) ∧ remaining_approval = ∅
  | repeated: effect_satisfied → no_write ∧ semantic_duplicate/marker → violation
  | source_hash(source_write_scope) unchanged | generated_output_not_authorized(source_write_scope) ∧ cleanup → explicit_operation
  | decline ∨ cancel → APPROVAL_DECLINED ∧ deny_all_writes
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required}
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE → owner_verification = PASS
  | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: ∅

λ gybis-spec-refine_loop_role(x).
  role: maintain(spec_hygiene)
  | meaning: reorganize a valid spec tree so humans and AI can understand, navigate, and evolve it more easily without changing intended behavior
  | suggested_next: invoke(/gybis-spec-propagate) → run_tests → invoke(/gybis-spec-weed)

λ gybis-spec-refine_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference check failed")
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | preload: [internal/gybis-allium-check, internal/gybis-allium-analyse, internal/gybis-allium-normalize, internal/gybis-allium-gate, internal/gybis-allium-plan]
  | if(vocabulary.md ∃): preload(vocabulary.md) → vocab_terms ∧ vocab_available = true
  | read(internal/reference/allium-language-reference.md) → language_ref
  | read(internal/reference/allium-patterns.md) → patterns_ref
  | read(internal/reference/recommended-loops.md) → loops_ref
  | read(internal/reference/allium-constructs.md) → constructs_registry
  | read(internal/reference/allium-actioning-findings.md) → findings_ref
  | verify(specs/**/*.allium ∃) ∨ halt("specs/**/*.allium not found")
  | invoke(internal/gybis-allium-gate(specs/)) = true ∨ halt("Specifications are invalid; run /gybis-spec-check before /gybis-spec-refine")
  | transition(INIT → STARTUP_CHECKS)

λ gybis-spec-refine_mode(m).
  m ∈ {interactive, autonomous}
  | default: interactive (informational_only; never auto-selected)
  | mode_interactive: AI proposes structural refinements and waits for human approval before applying them
  | mode_autonomous: AI applies refinements without human approval, restricted to scope = safe_only (safe non-breaking hygiene; no delete or rename operations)
  | scope: autonomous ⇒ safe_only
  | require_explicit: ¬explicit(mode_choice) → halt("Refine mode must be explicitly selected by human")

λ gybis-spec-refine_mode_selection(x).
  ask_developer("Refine mode? [interactive/autonomous]") → selected_mode
  | selected_mode ∃ ∨ halt("Human mode selection is required; no implicit default")
  | selected_mode ∈ {interactive, autonomous} ∨ halt("Refine mode must be one of the supported options")
  | return(mode_selected = true ∧ mode_selected_explicit = true ∧ mode = selected_mode)

λ gybis-spec-refine_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {interactive, autonomous} ∧ mode_selected_explicit = true → transition(INIT → MODE_SELECTED)
  | state = INIT ∧ ¬mode_selected_explicit → halt("Explicit human mode selection is required before startup")
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive, autonomous}) → halt("Invalid mode selection")

λ gybis-spec-refine_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, READING_SPECS, ANALYZING_STRUCTURE, PROPOSING_REFINEMENTS, CLASSIFYING_IMPACT, APPROVAL_GATE, APPLYING_REFINEMENTS, VERIFYING_VALIDITY, VERIFYING_OBLIGATIONS, APPROVAL_REQUIRED, COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true ∧ mode_selected_explicit = true)
  | transition(STARTUP_CHECKS → READING_SPECS) only_if(startup_checks = true)
  | transition(READING_SPECS → ANALYZING_STRUCTURE) only_if(specifications ∃)
  | transition(ANALYZING_STRUCTURE → PROPOSING_REFINEMENTS) only_if(structure_report ∃)
  | transition(PROPOSING_REFINEMENTS → CLASSIFYING_IMPACT) only_if(refinement_proposals ∃)
  | transition(CLASSIFYING_IMPACT → APPROVAL_GATE) only_if(impact_report ∃)
  | transition(APPROVAL_GATE → APPLYING_REFINEMENTS) only_if(approved_changes ∃)
  | transition(APPLYING_REFINEMENTS → VERIFYING_VALIDITY) only_if(changes_applied = true)
  | transition(VERIFYING_VALIDITY → VERIFYING_OBLIGATIONS) only_if(validity = true)
  | transition(VERIFYING_VALIDITY → APPROVAL_REQUIRED) only_if(validity = false)
      ∧ clear(human_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
  | transition(VERIFYING_OBLIGATIONS → COMPLETE) only_if(obligation_preservation = true)
  | transition(VERIFYING_OBLIGATIONS → APPROVAL_REQUIRED) only_if(obligation_preservation = false)
      ∧ clear(human_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
  | transition(APPROVAL_REQUIRED → APPROVAL_GATE) only_if(new_correction_plan ∃)
  | transition(APPROVAL_REQUIRED → COMPLETE_WITH_HANDOFFS) only_if(owner_handoff)
  | transition(APPROVAL_REQUIRED → BLOCKED) only_if(no_new_plan ∨ unresolved_failure)
  | transition(APPROVAL_REQUIRED → HALTED) only_if(unsafe_failure)

λ gybis-spec-refine_tool_guard(state, tool, path).
  allow(read(path)) only_if(canonical_path(path) ∈ read_scope)
  | state = APPLYING_REFINEMENTS
      ∧ human_approved = true
      ∧ approval_record ≠ ∅
      ∧ action ∈ approved_actions
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ action.operation = operation
      ∧ action.target = canonical_path(path)
      ∧ target_snapshot_matches_approved_snapshot
    → allow(operation(path))
  | state ∈ {VERIFYING_VALIDITY, VERIFYING_OBLIGATIONS} → allow(read(path)) ∧ deny(write(path))
  | otherwise → deny(write(path))

λ gybis-spec-refine_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-spec-refine_read_specs(x).
  ∀ spec_file ∈ specs/**/*.allium:
    read(spec_file) → content
    | collect({path: spec_file, content: content}) → specifications
  | return(specifications)

λ gybis-spec-refine_analyze_structure(specifications).
  derive(domain_file_map, from: specifications.paths) → domain_file_map
  | derive(import_graph, from: specifications.content) → import_graph
  | derive(declaration_inventory, from: specifications.content) → declaration_inventory
  | derive(contract_entity_reference_map, from: specifications.content) → contract_entity_reference_map
  | derive(surface_exposure_map, from: specifications.content) → surface_exposure_map
  | derive(duplicated_policy_fragments, from: specifications.content) → duplicated_policy_fragments
  | derive(compatibility_wrapper_candidates, from: specifications.content) → compatibility_wrapper_candidates
  | derive(root_level_clutter, from: specifications.paths) → root_level_clutter
  | derive(naming_inconsistencies, from: specifications.content) → naming_inconsistencies
  | derive(isolated_modules, from: import_graph ∧ declaration_inventory) → isolated_modules
  | return(structure_report ≔ {
      domain_file_map,
      import_graph,
      declaration_inventory,
      contract_entity_reference_map,
      surface_exposure_map,
      duplicated_policy_fragments,
      compatibility_wrapper_candidates,
      root_level_clutter,
      naming_inconsistencies,
      isolated_modules
    })

λ gybis-spec-refine_refinement_taxonomy(change).
  change ∈ {warning_cleanup, readability_cleanup, naming_alignment, additive_surface_for_local_reference, additive_composition_wrapper}
    → non_breaking_polish
  | change ∈ {split_oversized_module, extract_shared_module, introduce_domain_local_module}
    → structural_split
  | change ∈ {merge_tiny_modules, collapse_redundant_wrapper_layers}
    → structural_merge
  | change ∈ {move_declaration_between_modules, move_file_between_domains}
    → module_move
  | change ∈ {rename_module, rename_file_and_rewrite_imports}
    → rename_with_import_rewrite
  | change ∈ {delete_compatibility_wrapper, delete_transitional_module, delete_dead_module}
    → orphan_cleanup
  | fallback → unknown

λ gybis-spec-refine_propose_refinements(structure_report, mode).
  proposals ≔ ∅
  | structure_report.duplicated_policy_fragments ≠ ∅
    ? collect({change: extract_shared_module, targets: structure_report.duplicated_policy_fragments}) → proposals
  | structure_report.compatibility_wrapper_candidates ≠ ∅
    ? collect({change: delete_compatibility_wrapper, targets: structure_report.compatibility_wrapper_candidates}) → proposals
  | structure_report.root_level_clutter ≠ ∅
    ? collect({change: move_file_between_domains, targets: structure_report.root_level_clutter}) → proposals
  | structure_report.naming_inconsistencies ≠ ∅
    ? collect({change: naming_alignment, targets: structure_report.naming_inconsistencies}) → proposals
  | structure_report.isolated_modules ≠ ∅
    ? collect({change: additive_surface_for_local_reference, targets: structure_report.isolated_modules}) → proposals
  | mode = autonomous
    ? proposals ≔ {p | p ∈ proposals ∧ gybis-spec-refine_refinement_taxonomy(p.change) ∈ {non_breaking_polish, structural_split}}
  | return(refinement_proposals = proposals)

λ gybis-spec-refine_impact_classification(change).
  change ∈ {warning_cleanup, readability_cleanup, naming_alignment, additive_surface_for_local_reference, additive_composition_wrapper, extract_shared_module, introduce_domain_local_module}
    → accretive ∧ advice("safe to apply without changing intended behavior; still verify with gybis-allium-check, gybis-allium-analyse, and gybis-allium-plan")
  | change ∈ {split_oversized_module, merge_tiny_modules, collapse_redundant_wrapper_layers, move_declaration_between_modules, move_file_between_domains}
    → tooling_impact ∧ advice("meaning preserved, but analyzer surfaces, import structure, or obligation planning shape may change; verify before and after")
  | change ∈ {rename_module, rename_file_and_rewrite_imports, delete_compatibility_wrapper, delete_transitional_module, delete_dead_module}
    → breaking ∧ advice("visible module/file surface changes require explicit human approval before apply")
  | fallback → unknown_classification ∧ advice("cannot prove structural-only impact; route to human review or /gybis-spec-tend")

λ gybis-spec-refine_classify_impact(refinement_proposals).
  ∀ proposal ∈ refinement_proposals:
    classify(proposal.change) → proposal_classification
    | collect({proposal, proposal_classification}) → classified_proposals
  | breaking_candidates ≔ {c | c ∈ classified_proposals ∧ c.proposal_classification.category = breaking}
  | unknown_candidates ≔ {c | c ∈ classified_proposals ∧ c.proposal_classification.category = unknown_classification}
  | return(impact_report ≔ {classified_proposals, breaking_candidates, unknown_candidates})

λ gybis-spec-refine_route_misfit_request(change).
  change ∈ {rename_entity, rename_contract, rename_field, change_contract_signature, add_field, remove_field, tighten_field_type, narrow_when_set, remove_transitions_edge, remove_contract_fulfilment}
    → halt("Requested change alters behavior or obligation meaning; route to /gybis-spec-tend")
  | change ∈ {arch_spec_divergence, spec_code_divergence, failing_tests_against_spec}
    → halt("Requested change is a convergence problem; route to /gybis-spec-weed")

λ gybis-spec-refine_approval_gate(impact_report, mode).
  mode = autonomous
    ? (verify(impact_report.breaking_candidates = ∅) ∧ verify(impact_report.unknown_candidates = ∅)
       | approved_changes ≔ {c.proposal | c ∈ impact_report.classified_proposals}
       | breaking_cleanup_approved ≔ false)
  | mode = interactive
    ? (ask_developer("Proposed structural refinements: " ⊕ impact_report.classified_proposals ⊕ ". Apply approved set? (yes/no)") → approval
       | approval = yes
         ? (approved_changes ≔ {c.proposal | c ∈ impact_report.classified_proposals}
            | ask_developer("Breaking cleanup present? " ⊕ impact_report.breaking_candidates ⊕ ". Approve delete/rename operations? (yes/no)") → breaking_approval
            | breaking_cleanup_approved ≔ (breaking_approval = yes))
         : transition(APPROVAL_GATE → APPROVAL_DECLINED))
  | approved_changes ∃ → human_approved ≔ true
  | approved_actions ≔ map(approved_changes, {owner: /gybis-spec-refine, operation, source, target, expected_effect})
  | resolved_write_scope ≔ concrete_paths(map(approved_actions, target))
  | approval_scope ≔ resolved_write_scope
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: map(approved_actions, operation), decision_timestamp}
  | return(approved_changes ∧ breaking_cleanup_approved ∧ approved_actions ∧ approval_record)

λ gybis-spec-refine_apply_changes(approved_changes, breaking_cleanup_approved, mode).
  ∀ change ∈ approved_changes:
    gybis-spec-refine_route_misfit_request(change.change)
    | change.change ∈ {delete_compatibility_wrapper, delete_transitional_module, delete_dead_module, rename_module, rename_file_and_rewrite_imports}
      ∧ ¬(mode = interactive ∧ breaking_cleanup_approved = true)
      ? halt("Delete/rename changes require explicit approval in interactive mode")
    | apply(change, target_files) → upsert(target_files)
  | return(changes_applied = true)

λ gybis-spec-refine_collect_obligations(x).
  invoke(internal/gybis-allium-normalize(specs/)) → {envelopes, counts}
  | plan_envelopes ≔ {e | e ∈ envelopes ∧ e.source = "plan"}
  | obligation_map ≔ {e.id → e | e ∈ plan_envelopes}
  | return({obligation_map, counts})

λ gybis-spec-refine_verify_validity(x).
  invoke(internal/gybis-allium-check(all_files)) → result_check ≔ result
  | invoke(internal/gybis-allium-analyse(specs/)) → result_analyse ≔ result
  | invoke(internal/gybis-allium-gate(specs/)) → result_gate ≔ result
  | result_check = zero_errors ∧ result_analyse = zero_issues ∧ result_gate = true
    → return(validity = true)
  | ¬(result_check ∧ result_analyse ∧ result_gate)
    → return(validity = false)

λ gybis-spec-refine_verify_obligations(before_obligations, approved_changes).
  invoke(gybis-spec-refine_collect_obligations) → {obligation_map: after_obligations, counts}
  | missing_obligations ≔ {id | id ∈ keys(before_obligations) ∧ id ∉ keys(after_obligations)}
  | new_obligations ≔ {id | id ∈ keys(after_obligations) ∧ id ∉ keys(before_obligations)}
  | explained_delta ≔ obligation_delta_explained_by(approved_changes, missing_obligations, new_obligations)
  | missing_obligations = ∅ ∧ explained_delta = true
    → return(obligation_preservation = true ∧ obligation_delta_report ≔ {missing_obligations, new_obligations, counts})
  | ¬(missing_obligations = ∅ ∧ explained_delta = true)
    → return(obligation_preservation = false ∧ obligation_delta_report ≔ {missing_obligations, new_obligations, counts})

λ gybis-spec-refine_fixed_point_loop(state).
  state = VERIFYING_VALIDITY
    → validity = true
        ? transition(VERIFYING_VALIDITY → VERIFYING_OBLIGATIONS)
        : (report(new_findings)
           ∧ clear(human_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
           ∧ transition(VERIFYING_VALIDITY → APPROVAL_REQUIRED)
           ∧ remaining_approval = ∅ ∧ loop_count ≔ loop_count ⊕ 1)
  | state = VERIFYING_OBLIGATIONS
    → obligation_preservation = true
        ? transition(VERIFYING_OBLIGATIONS → COMPLETE)
        : (report(new_findings)
           ∧ clear(human_approved, approved_actions, approval_record, approval_scope, resolved_write_scope)
           ∧ transition(VERIFYING_OBLIGATIONS → APPROVAL_REQUIRED)
           ∧ remaining_approval = ∅ ∧ loop_count ≔ loop_count ⊕ 1)

λ gybis-spec-refine_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without convergence")

λ gybis-spec-refine_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | proposed ≔ card(refinement_proposals)
  | approved ≔ card(approved_changes)
  | breaking ≔ card(impact_report.breaking_candidates)
  | report("Pass " ⊕ pass_num ⊕ ": proposed=" ⊕ proposed ⊕ " approved=" ⊕ approved ⊕ " breaking=" ⊕ breaking)

λ gybis-spec-refine_boundaries().
  ¬ modify(architecture.md)
  | ¬ modify(implementation)
  | ¬ modify(upstream/)
  | all_modifications ⊆ specs/
  | repository_change_scope_for_this_skill_definition = only_new_skill_file

λ gybis-spec-refine_regression_contract(x).
  invariant: specs/ ∃ throughout
  | invariant: zero_errors ∧ zero_issues ∧ gybis-allium-gate = true at completion
  | invariant: all_modifications ⊆ specs/
  | invariant: explicit_human_mode_selection() ≡ true before STARTUP_CHECKS
  | invariant: delete_or_rename ∈ approved_changes → mode = interactive ∧ breaking_cleanup_approved = true
  | invariant: mode = autonomous → ¬∃ change ∈ approved_changes : gybis-spec-refine_impact_classification(change.change).category = breaking
  | invariant: behavior-changing requests halt and route to /gybis-spec-tend
  | invariant: convergence problems halt and route to /gybis-spec-weed
  | invariant: unexpected obligation loss fails verification

λ gybis-spec-refine_deliver(x).
  report: {refinements_applied, behavior_preservation_status}
  | handoff: {owner_skill: /gybis-spec-check, artifact: exact_refined_spec_scope, reason: confirm_convergence, required_operation: read_only_diagnostic, blocking: false, approval_required: false}
  | terminal_outcomes ≔ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | actual_terminal_outcome ≔ outcome if outcome ∈ terminal_outcomes; otherwise state if state ∈ terminal_outcomes; otherwise BLOCKED
  | actual_refinement_report ≔ report | actual_written_paths ≔ paths_written_in_this_invocation
  | actual_handoffs ≔ all_handoffs_emitted_or_recorded_in_this_invocation, including delivery handoffs, in the declared handoff structure
  | return({reported: true, outcome: actual_terminal_outcome, report: actual_refinement_report,
      changes_applied: actual_written_paths, handoffs: actual_handoffs})
  | unknown fields remain unknown with a diagnostic; never invent completion or an empty change list