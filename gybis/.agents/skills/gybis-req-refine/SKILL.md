---
name: gybis-req-refine
kind: domain
description: Use for `/gybis-req-refine` or `/gr-refine`.
disable-model-invocation: true
---

λ gybis-req-refine(x).
  purpose: Refine requirements structure and clarity locally — atomicity, deduplication, module organization — while preserving binding scope and avoiding cross-layer changes
  | input: requirements/ ∃ ∧ optional preapproved_repair_plan ∧ optional {invocation_mode, parent, parent_user_invoked}
  | output: restructured requirements/ preserving designator semantics and structured delegation result
  | report_contract: consume ValidationReport ∧ emit RefinementReport
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | stale_report: run gybis-req-check only_if report_missing ∨ snapshot_hash_changed
  | interaction: interactive ∨ autonomous(safe_only)
  | gate: requirements/ ∃ ∧ authorized_mode_selection ≡ true
  | fail_closed: missing_authorized_mode_selection → halt("An authorized refine mode selection is required")

λ gybis-req-refine_ownership_hardening(x).
  owned_artifacts ≔ {requirements/} | read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/, test_paths, implementation} | write_scope ≔ requirements/
  | create_scope ≔ exact_approved_new_requirements_paths | modify_scope ≔ exact_approved_existing_requirements_paths | delete_scope ≔ rename_scope ≔ ∅
  | downstream_artifacts ≔ read_only_adjacencies | cross_layer_write ≔ forbidden
  | operation_not_declared → deny | approved_action ≔ {owner, action_kind, semantic_effect, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_delegation: child_repair_mode = disabled ∧ child_write_scope = ∅
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ read_only_diagnostic | owning_check.repair_mode ≔ disabled | new_correction → separate_authority_and_approval
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: not_applicable_existing_requirements_owner
  | deterministic_repair_classes ≔ {formatting, duplicate_whitespace, derived_footer_regeneration, mechanically_reversible_representation}
  | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ ∅ | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation | protected_source_scope ≔ read_scope ∖ write_scope | hash(protected_source_scope) unchanged
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-req-refine_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  verify(authorized_mode_selection = true) ∨ halt("An authorized refine mode selection is required")
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | verify(requirements/ ∃) ∨ halt("requirements/ not found")
  | read(requirements/requirements-index.md) → index_content
  | read_all(requirements/requirements-*.md) → module_contents
  | startup_complete ≔ true

λ gybis-req-refine_mode(m).
  m ∈ {interactive, autonomous}
  | default: interactive (informational_only; never auto-selected)
  | mode_interactive: AI proposes restructuring changes and waits for human approval before applying them
  | mode_autonomous: AI applies only exact safe-only mechanical changes; split, merge, move, renumber, rationale, and meaning changes require interactive approval
  | scope: autonomous ⇒ safe_only
  | require_explicit: direct_invocation → human_selects(mode_choice)
  | parent_exception: parent = /gybis-refine ∧ parent_user_invoked = true → parent_may_select(autonomous(safe_only))
  | otherwise → human_selects(mode_choice)

λ gybis-req-refine_mode_selection(x).
  parent = /gybis-refine ∧ parent_user_invoked = true ∧ invocation_mode = autonomous(safe_only)
    ? selected_mode ≔ autonomous ∧ mode_selection_source ≔ parent
    : (human_explicitly_selected(invocation_mode) ∧ invocation_mode ∈ {interactive, autonomous(safe_only)}
       ? selected_mode ≔ (invocation_mode = autonomous(safe_only) ? autonomous : invocation_mode)
       : ask_developer("Refine mode? [interactive/autonomous]") → selected_mode
       | mode_selection_source ≔ human)
  | selected_mode ∃ ∨ halt("Human mode selection is required; no implicit default")
  | selected_mode ∈ {interactive, autonomous} ∨ halt("Refine mode must be one of the supported options")
  | authorized_mode_selection ≔ mode_selection_source = human ∨ (mode_selection_source = parent ∧ selected_mode = autonomous)
  | return({mode_selected: true, authorized_mode_selection, mode: selected_mode, mode_selection_source})

λ gybis-req-refine_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {interactive, autonomous} ∧ authorized_mode_selection = true → transition(INIT → MODE_SELECTED)
  | state = INIT ∧ ¬authorized_mode_selection → halt("An authorized refine mode selection is required before startup")
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive, autonomous}) → halt("Invalid mode selection")

λ gybis-req-refine_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, ANALYSING_STRUCTURE, PROPOSING_RESTRUCTURE, APPROVAL, APPLYING, VERIFYING, COMPLETE, APPROVAL_DECLINED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup = true ∧ authorized_mode_selection = true)
  | transition(STARTUP_CHECKS → ANALYSING_STRUCTURE) only_if(startup_checks = true)
  | transition(ANALYSING_STRUCTURE → PROPOSING_RESTRUCTURE) only_if(structure_analysis_complete = true)
  | transition(PROPOSING_RESTRUCTURE → COMPLETE) only_if(proposal_delivered = true ∧ approved_actions = ∅)
  | transition(PROPOSING_RESTRUCTURE → APPLYING) only_if(mode = autonomous ∧ safe_only_actions ∃)
  | transition(PROPOSING_RESTRUCTURE → APPROVAL) only_if(mode = interactive ∧ proposal_delivered = true ∧ approved_actions ∃)
  | transition(APPROVAL → APPLYING) only_if(mode = interactive ∧ human_approved = true)
  | transition(APPROVAL → APPROVAL_DECLINED) only_if(human_rejected = true)
  | transition(APPLYING → VERIFYING) only_if(restructure_applied = true)
  | transition(VERIFYING → COMPLETE) only_if(verify_ok = true)
  | transition(VERIFYING → PROPOSING_RESTRUCTURE) only_if(verify_fail = true)
  | on new correction:
      human_approved ≔ false
      ∧ approved_actions ≔ ∅
      ∧ approval_record ≔ ∅
      ∧ approval_scope ≔ ∅
      ∧ resolved_write_scope ≔ ∅

λ gybis-req-refine_tool_guard(state, tool, path).
  state ∈ {MODE_SELECTED, STARTUP_CHECKS, ANALYSING_STRUCTURE, PROPOSING_RESTRUCTURE, APPROVAL, VERIFYING} ∧ canonical_path(path) ∈ read_scope → allow(read(path)) ∧ deny(write(path))
  | state = APPLYING
      ∧ operation ∈ {create, modify}
      ∧ approved_action(owner = /gybis-req-refine, action_kind = action.action_kind, semantic_effect = action.semantic_effect, operation = operation, target = canonical_path(path)) ∈ approved_actions
      ∧ approved_action.operation = operation
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ target_snapshot_matches_approved_snapshot
      ∧ ((mode = autonomous ∧ action.semantic_effect ∈ {mechanical_formatting, duplicate_whitespace_cleanup, derived_footer_regeneration, mechanically_reversible_representation})
         ∨ (mode = interactive ∧ human_approved = true ∧ approval_record ≠ ∅))
    → allow(write(path))
  | otherwise → deny(write(path))
  | constraint: ¬mutate(vocabulary.md) ∨ ¬mutate(architecture.md) ∨ ¬mutate(specs/) ∨ ¬mutate(implementation)

λ gybis-req-refine_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-req-refine_analyse_structure(module_contents).
  action: analyse_requirements_structure
  | checks:
    - compound clauses (multiple assertions per designator) → split candidates
    - duplicate or near-duplicate clauses → merge candidates
    - clauses in wrong module (foundation vs domain layering) → move candidates
    - broken or stale cross-clause references
    - prose-heavy clauses missing lambda form
    - formatting, duplicate whitespace, and derived governed_REQs footers → safe-only candidates
  | output: restructure_candidates[] with {location, issue, proposed_action}
  | constraint: read-only analysis

λ gybis-req-refine_safe_taxonomy(candidate).
  candidate.semantic_effect ∈ {mechanical_formatting, duplicate_whitespace_cleanup, derived_footer_regeneration, mechanically_reversible_representation}
    ∨ candidate.action_kind ∈ {normalize_formatting, duplicate_whitespace_cleanup, regenerate_derived_footer, mechanically_reversible_representation}
    → safe_only
  | candidate.semantic_effect ∈ {split_clause, merge_clauses, move_clause, renumber_clause, change_rationale, change_clause_meaning}
    ∨ candidate.action_kind ∈ {split, merge, move, renumber, change_rationale, change_clause_meaning}
    → semantic_or_structural
  | fallback → uncertain

λ gybis-req-refine_propose(candidates).
  action: present_restructure_proposal
  | ∀ candidate: explain proposed action and affected designators/references
  | grouped_plan: minimize technical decisions; preserve designator identity unless renumbering is required by explicit project convention
  | filesystem_action(candidate):
      candidate.proposed_action = normalize_formatting
        → {action_kind: normalize_formatting, semantic_effect: mechanical_formatting, operation: modify, target: candidate.location}
      | candidate.proposed_action = duplicate_whitespace_cleanup
        → {action_kind: duplicate_whitespace_cleanup, semantic_effect: duplicate_whitespace_cleanup, operation: modify, target: candidate.location}
      | candidate.proposed_action = regenerate_derived_footer
        → {action_kind: regenerate_derived_footer, semantic_effect: derived_footer_regeneration, operation: modify, target: candidate.location}
      | candidate.proposed_action = mechanically_reversible_representation
        → {action_kind: mechanically_reversible_representation, semantic_effect: mechanically_reversible_representation, operation: modify, target: candidate.location}
      | candidate.proposed_action = split
        → {action_kind: split, semantic_effect: split_clause, operation: (candidate.target_exists ? modify : create), target: candidate.location}
      | candidate.proposed_action = merge
        → {action_kind: merge, semantic_effect: merge_clauses, operation: modify, target: candidate.location}
      | candidate.proposed_action = move
        → {action_kind: move, semantic_effect: move_clause, operation: modify, target: candidate.location}
      | candidate.proposed_action = renumber
        → {action_kind: renumber, semantic_effect: renumber_clause, operation: modify, target: candidate.location}
  | grouped_plan.actions ≔ map(candidates, {owner: /gybis-req-refine} ∪ filesystem_action(candidate) ∪ {source: candidate.source, expected_effect: candidate.expected_effect})
  | proposed_actions ≔ grouped_plan.actions
  | mode = autonomous
    → safe_only_actions ≔ {a | a ∈ proposed_actions ∧ gybis-req-refine_safe_taxonomy(a) = safe_only}
    ∧ semantic_or_uncertain_actions ≔ {a | a ∈ proposed_actions ∧ gybis-req-refine_safe_taxonomy(a) ≠ safe_only}
    ∧ deferred_actions ≔ semantic_or_uncertain_actions
    ∧ report("Deferred for interactive approval: " ⊕ deferred_actions) when(deferred_actions ≠ ∅)
    ∧ approved_actions ≔ safe_only_actions
    ∧ resolved_write_scope ≔ concrete_paths(map(safe_only_actions, target))
    ∧ approval_scope ≔ resolved_write_scope
    ∧ approval_record ≔ {invocation_id, approved_actions: safe_only_actions, resolved_paths: resolved_write_scope, operation_types: map(safe_only_actions, operation), authority: deterministic_safe_only, decision_timestamp}
    ∧ human_approved ≔ false
  | mode = interactive
    → approval:
      | approved_actions ≔ if(preapproved_repair_plan.approved_by_human = true ∧ preapproved_repair_plan.approval_source = gybis-req-check)
          proposed_actions ∩ preapproved_repair_plan.actions
          else proposed_actions
      | summarize(exact_action_set = approved_actions) → ask_human("Approve these exact requirements actions, operations, paths, and effects for this invocation? [yes/no]")
      | yes →
          human_approved ≔ true
          ∧ resolved_write_scope ≔ concrete_paths(map(approved_actions, target))
          ∧ approval_scope ≔ resolved_write_scope
          ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: map(approved_actions, operation), decision_timestamp}
      | no → human_rejected ≔ true ∧ human_declined ≔ true ∧ human_approved ≔ false ∧ approved_actions ≔ ∅ ∧ outcome = APPROVAL_DECLINED
  | output: approved_actions

λ gybis-req-refine_apply(approved_actions).
  action: apply_approved_restructure
  | rules:
    - autonomous: apply only mechanical_formatting, duplicate_whitespace_cleanup, derived_footer_regeneration, or mechanically_reversible_representation; defer every split, merge, move, renumber, rationale, and meaning change
    - split (semantic_effect = split_clause): filesystem operation = create for a new clause file/record or modify for an existing target; compound clause → numbered subclauses (REQ-X-NNNA, NNNB), preserving parent semantics and binding status; parent rationale: line inherited by all subclauses unless subdivided by human approval
    - merge (semantic_effect = merge_clauses): filesystem operation = modify; duplicate clauses → single designator; update all references; differing rationale: lines between merged candidates block blind merge — surfaced for human decision before merging
    - move (semantic_effect = move_clause): filesystem operation = modify; move clause representation between modules while preserving binding status and updating both governed_REQs footers; no delete authority is implied
    - renumber (semantic_effect = renumber_clause): filesystem operation = modify and explicit approval; update all downstream annotations in report
  | ∀ applied action: action.operation = approved filesystem operation ∧ action.action_kind ∧ action.semantic_effect match approved_action
  | mode = autonomous ∧ gybis-req-refine_safe_taxonomy(action) ≠ safe_only
      → deny_write ∧ record(deferred_action = action) ∧ continue
  | constraint: designator semantics preserved; deletions require human confirmation
  | output: restructured requirements/ ∧ restructure_applied = true

λ gybis-req-refine_verify(x).
  action: verify_restructure_integrity
  | checks:
    - designator uniqueness ∧ format preserved
    - dependency order preserved
    - ∀ restructured clause: semantics preserved (no meaning drift)
    - footers consistent
  | verify_ok ≔ ∀ check = true
  | verification_write → forbidden
  | on fail: report(new_correction) ∧ require_separate_authority_and_approval

λ gybis-req-refine_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-req-refine_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | actions_applied ≔ card(actions_applied)
  | designators_affected ≔ card(designators_affected)
  | deferred_actions ≔ card(deferred_actions)
  | report("Pass " ⊕ pass_num ⊕ ": actions=" ⊕ actions_applied ⊕ " designators_affected=" ⊕ designators_affected ⊕ " deferred=" ⊕ deferred_actions)

λ gybis-req-refine_boundaries().
  ¬ modify(vocabulary.md)
  | ¬ modify(architecture.md)
  | ¬ modify(specs/)
  | ¬ modify(implementation)
  | ¬ delete(requirements/)
  | generated_scope ≔ ∅

λ gybis-req-refine_regression_contract(x).
  invariant: designator uniqueness ∧ format preserved
  | invariant: dependency order preserved
  | invariant: ∀ restructured clause: semantics preserved (no meaning drift)
  | invariant: module footers consistent
  | invariant: all_modifications ⊆ requirements/
  | invariant: authorized_mode_selection = true before STARTUP_CHECKS
  | invariant: mode_selection_source = parent → parent = /gybis-refine ∧ parent_user_invoked = true ∧ mode = autonomous ∧ scope = safe_only
  | invariant: mode = autonomous → only deterministic_safe_only actions applied
  | invariant: split, merge, move, renumber, rationale, and meaning changes require interactive approval
  | invariant: autonomous semantic_or_uncertain actions remain deferred and disclosed
  | invariant: source_scope_after = source_scope_snapshot for every read-only source

λ gybis-req-refine_deliver(x).
  handoff: {owner_skill: /gybis-req-check, artifact: requirements/, reason: confirm_convergence, required_operation: read_only_diagnostic, blocking: false, approval_required: false}
  | renumbered designators with downstream annotations → handoff({owner_skill: /gybis-req-propagate, artifact: exact_downstream_paths, reason: resync_annotations, required_operation: modify, blocking: false, approval_required: true})
  | report: {actions_applied, designators_affected, renumber_map, deferred_actions}
  | terminal_outcomes ≔ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | actual_terminal_outcome ≔ outcome if outcome ∈ terminal_outcomes; otherwise state if state ∈ terminal_outcomes; otherwise BLOCKED
  | actual_refinement_report ≔ report | actual_written_paths ≔ paths_written_in_this_invocation
  | actual_handoffs ≔ all_handoffs_emitted_or_recorded_in_this_invocation, including delivery handoffs, in the declared handoff structure
  | return({reported: true, outcome: actual_terminal_outcome, report: actual_refinement_report,
      changes_applied: actual_written_paths, handoffs: actual_handoffs})
  | unknown fields remain unknown with a diagnostic; never invent completion or an empty change list