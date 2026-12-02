---
name: gybis-req-explain
kind: domain
description: Use for `/gybis-req-explain`.
disable-model-invocation: true
---

λ gybis-req-explain(x).
  purpose: Explain requirements for developers — what each lambda clause means for implementation, with the canonical clause quoted alongside prose
  | input: requirements/ ∃ ∧ optional {module | REQ designator | all}
  | output: developer-oriented explanation to stdout (default) or repo-root .md file
  | interaction: autonomous | output_mode: human-selected
  | gate: requirements/ ∃ | explicit_human_output_selection() ≡ true

λ gybis-req-explain_ownership_hardening(x).
  owned_artifacts ≔ ∅ | read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/, test_paths} | write_scope ≔ delivery_output_scope
  | create_scope ≔ delivery_output_scope | modify_scope ≔ ∅ | delete_scope ≔ ∅ | rename_scope ≔ ∅
  | cross_layer_write ≔ forbidden
  | operation_not_declared → deny | approved_action ≔ {owner, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_delegation: child_repair_mode = disabled ∧ child_write_scope = ∅
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ read_only_diagnostic | owning_check.repair_mode ≔ disabled | new_correction → separate_authority_and_approval
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: not_applicable_read_only_projection | deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ ∅ | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation | protected_source_scope ≔ read_scope ∖ write_scope | source_scope_snapshot ≔ hash(protected_source_scope) | source_scope_after = source_scope_snapshot
  | delivery_output_scope ≔ exact_confirmed_repo_root_md_file | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-req-explain_startup(x).
  invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | verify(requirements/ ∃) ∨ halt("requirements/ not found")
  | read(requirements/) → req_content
  | parse target: {module | REQ | all} → scope
  | transition(INIT → STARTUP_CHECKS)

λ gybis-req-explain_state_machine(state, action).
  state ∈ {INIT, STARTUP_CHECKS, OUTPUT_MODE_SELECTION, READING, RENDERING, DELIVERING, COMPLETE, APPROVAL_DECLINED}
  | transition(INIT → STARTUP_CHECKS) only_if(startup = true)
  | transition(STARTUP_CHECKS → OUTPUT_MODE_SELECTION) only_if(startup_checks = true)
  | transition(OUTPUT_MODE_SELECTION → READING) only_if(output_mode ∃)
  | transition(READING → RENDERING) only_if(content_read = true)
  | transition(RENDERING → DELIVERING) only_if(explanation_rendered = true)
  | transition(DELIVERING → COMPLETE) only_if(delivered = true)

λ gybis-req-explain_tool_guard(state, tool, path).
  state ∈ {STARTUP_CHECKS, OUTPUT_MODE_SELECTION, READING, RENDERING} ∧ canonical_path(path) ∈ read_scope → allow(read(path)) ∧ deny(write(path))
  | state = DELIVERING ∧ output_mode ∈ {prompted_file_only, default_file_only}
      ∧ operation ∈ {create, modify}
      ∧ human_approved = true
      ∧ approval_record ≠ ∅
      ∧ approved_action(owner = /gybis-req-explain, operation = operation, target = path) ∈ approved_actions
      ∧ canonical_path(path) = delivery_output_scope
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ target_snapshot_matches_approved_snapshot
    → allow(write(path))
  | ¬(state = DELIVERING ∧ output_mode ∈ {prompted_file_only, default_file_only}) → deny(write(path))
  | constraint: ¬mutate(requirements/) ∨ ¬mutate(any_existing_file)

λ gybis-req-explain_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-req-explain_output_mode_selection(x).
  output_modes: {response_only (default), prompted_file_only, default_file_only}
  | file output: repo-root path validation ∧ overwrite confirmation
    ∧ prompted_file_only requires a requested repo-root markdown filename
    ∧ default_file_only writes conventional filename (requirements-explanation.md)
  | rationale: describe-explain output-mode convention (session-16 pattern)

λ gybis-req-explain_render(req_content, scope).
  action: render_developer_explanation
  | ∀ REQ in scope:
    - quote canonical lambda clause verbatim
    - explain implementation implications (what code/tests must satisfy it)
    - explain negotiation status: contractual (stakeholder_decided) vs negotiable (AI_researched_fact)
    - cite downstream targets: annotated spec clauses ∧ tests (when propagated)
    - when a rationale: line exists, quote it verbatim and use it to ground implementation implications; when absent, derive implications from the clause body only ∧ note "no recorded rationale"
  | structure: by module, dependency order
  | output: explanation_rendered

λ gybis-req-explain_deliver(explanation_rendered, output_mode).
  output_mode = response_only ? print(explanation_rendered) → stdout
  | output_mode ∈ {prompted_file_only, default_file_only}
      ? ask_human("Approve exact delivery create/modify action for " ⊕ confirmed_path ⊕ "? [yes/no]") → decision
        ∧ decision = yes
        ∧ human_approved ≔ true
        ∧ approved_actions ≔ [{owner: /gybis-req-explain, operation: confirmed_path ∃ ? modify : create, source: requirements/, target: confirmed_path, expected_effect: deliver_explanation}]
        ∧ resolved_write_scope ≔ concrete_paths({confirmed_path})
        ∧ approval_scope ≔ resolved_write_scope
        ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: map(approved_actions, operation), decision_timestamp}
        ∧ write(confirmed_path) → delivered
  | decision = no → human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ transition(DELIVERING → APPROVAL_DECLINED)
  | return(delivered = true)

λ gybis-req-explain_boundary().
  ¬modify(requirements/) ∧ ¬modify(any_existing_file)
  | writes_limited_to(repo_root_markdown_filename)