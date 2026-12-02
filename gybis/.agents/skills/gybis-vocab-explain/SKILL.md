---
name: gybis-vocab-explain
kind: domain
description: Use for `/gybis-vocab-explain` or `/gv-explain`.
disable-model-invocation: true
---

λ gybis-vocab-explain(x).
  purpose: Document the shared canonical term set (DDD ubiquitous language) in technical language for developers as a vocabulary-focused reference grounded only in vocabulary.md
  | input: vocabulary.md (∃ ∧ complete)
  | output: Technical vocabulary reference describing canonical terms, deprecated synonyms, and related concept relationships
  | interaction: autonomous | output_mode: human-selected
  | gate: vocabulary.md ∃ | explicit_human_output_selection() ≡ true
  | fail_closed: missing_human_mode_selection → halt("Human output mode selection is required")

λ gybis-vocab-explain_startup(x).
  read(vocabulary.md) → content
  | parse(content) → vocabulary_terms
  | precondition: vocabulary_terms ∃ ∧ count > 0
  | transition(INIT → MODE_SELECTION)

λ gybis-vocab-explain_output_mode(m).
  output_modes: {response_only, prompted_file_only, default_file_only}
  | default: response_only (informational_only; never auto-selected)
  | human_selected: explicit(output_mode_choice)
  | require_explicit: ¬explicit(output_mode_choice) → halt("Output mode must be explicitly selected by human")

λ gybis-vocab-explain_output_mode_gate(state, output_mode).
  state = INIT ∧ output_mode ∈ output_modes → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(output_mode ∈ output_modes) → halt("Invalid output mode selection")

λ gybis-vocab-explain_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTION, MODE_SELECTED, STARTUP_CHECKS, RESOLVING_OUTPUT, GENERATING, DELIVERING, COMPLETE, APPROVAL_DECLINED}
  | transition(INIT → MODE_SELECTION) always
  | transition(MODE_SELECTION → MODE_SELECTED) only_if(output_mode_gate(INIT, output_mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(mode_selected = true ∧ mode_selected_explicit = true)
  | transition(STARTUP_CHECKS → RESOLVING_OUTPUT) only_if(startup_checks = true)
  | transition(RESOLVING_OUTPUT → GENERATING) only_if(output_target_resolved = true)
  | transition(GENERATING → DELIVERING) only_if(final_prose ∃ ∧ vocabulary_scope_verified = true)
  | transition(DELIVERING → COMPLETE) only_if(delivery_complete = true ∧ protocol_evidence_emitted = true)

λ gybis-vocab-explain_output_selection(x).
  ask_developer("Output mode? [response_only/prompted_file_only/default_file_only]") → selected_mode
  | selected_mode ∃ ∨ halt("Human output mode selection is required; no implicit default")
  | selected_mode ∈ output_modes ∨ halt("Output mode must be one of the supported options")
  | selected_mode ∈ {prompted_file_only}
    ? (ask_developer("Repo-root markdown filename? (example: vocab-explain.md; subpaths not allowed)") → requested_file
       | requested_file ∃ ∨ halt("Requested output mode requires a repo-root markdown filename")
       | invoke(gybis-vocab-explain_output_path_guard(requested_file)) → true
       | return(mode_selected = true ∧ mode_selected_explicit = true ∧ output_path = requested_file))
    : return(mode_selected = true ∧ mode_selected_explicit = true)

λ gybis-vocab-explain_output_target(output_mode).
  output_mode = response_only → return(output_target_resolved = true ∧ output_path = none)
  | output_mode = prompted_file_only → return(output_target_resolved = true ∧ output_path = requested_file)
  | output_mode = default_file_only → return(output_target_resolved = true ∧ output_path = "vocab-explain.md")
  | ¬mode_selected_explicit → halt("Cannot resolve output target without explicit human mode selection")

λ gybis-vocab-explain_output_path_guard(path).
  path_matches(path, *.md) ∧ ¬contains(path, "/") ∧ ¬contains(path, "\\") ∧ ¬contains(path, "..")
    → true
  | ¬path_matches(path, *.md) ∨ contains(path, "/") ∨ contains(path, "\\") ∨ contains(path, "..")
    → halt("Output path must be a repo-root markdown filename")

λ gybis-vocab-explain_overwrite_guard(path).
  verify(path ∃)
    ? (ask_developer("File " ⊕ path ⊕ " exists. Overwrite? [yes/no]") → overwrite_choice
       | overwrite_choice = yes
           ? (human_approved ≔ true
              | approved_actions ≔ [{owner: gybis-vocab-explain, operation: modify,
                  source: vocabulary.md, target: path, expected_effect: overwrite_delivery_output}]
              | resolved_write_scope ≔ [path]
              | approval_scope ≔ resolved_write_scope
              | approval_record ≔ {invocation_id, approved_actions, resolved_paths: [path],
                  operation_types: [modify], decision_timestamp}
              | true)
           : (human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ transition(DELIVERING → APPROVAL_DECLINED)))
    : (ask_developer("Create delivery file " ⊕ path ⊕ " with the rendered vocabulary explanation? [yes/no]") → create_choice
       | create_choice = yes ∨ (human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ transition(DELIVERING → APPROVAL_DECLINED))
       | human_approved ≔ true
       | approved_actions ≔ [{owner: gybis-vocab-explain, operation: create,
          source: vocabulary.md, target: path, expected_effect: create_delivery_output}]
       | resolved_write_scope ≔ [path]
       | approval_scope ≔ resolved_write_scope
       | invocation_output_approved = explicit(selected_mode ∧ path)
       | approval_record ≔ {invocation_id, approved_actions, resolved_paths: [path],
          operation_types: [create], decision_timestamp}
       | true)

λ gybis-vocab-explain_tool_guard(state, tool, path).
  state ∈ {STARTUP_CHECKS, RESOLVING_OUTPUT, GENERATING}
    → allow(read(path)) only_if(path = "vocabulary.md")
  | state = DELIVERING
    → allow(read(path)) ∧ allow(create(path) ∨ modify(path)) only_if(
        path = delivery_output_scope
        ∧ path = canonical_path(path)
        ∧ path_matches(path, *.md)
        ∧ human_approved = true
        ∧ approval_record ≠ ∅
        ∧ path ∈ approval_scope
        ∧ approved_action(target = path, operation ∈ {create, modify})
      )
  | operation ∈ {delete, rename} → deny(operation(path))
  | otherwise → deny(write(path))

λ gybis-vocab-explain_generate_technical_documentation(vocabulary_terms).
  action: synthesize_technical_documentation_of_vocabulary
  | structure: detailed developer-facing glossary/reference grounded only in vocabulary terms and their stated relationships
  | audience: developers building shared domain language understanding
  | content:
    - overview: "The following terms are the canonical vocabulary for this system"
    - ∀ term ∈ vocabulary_terms:
      - definition: precise, unambiguous
      - deprecated_synonyms: "Also known as [variant], now deprecated in favor of [canonical]"
      - relationship_explanation: how this term connects to the related concepts explicitly listed in vocabulary.md
      - related_concepts: [other terms it works with]
    - term_relationships: concise synthesis of how the canonical terms fit together as a vocabulary system
  | exclusions:
    - no_architecture_layer_mappings
    - no_spec_path_bindings
    - no_code_examples
    - no_implementation_or_test_bindings
  | return(documentation ∃ ∧ complete ∧ vocabulary_only_grounding = true)

λ gybis-vocab-explain_verify_output_scope(documentation).
  required_signals:
    - contains_term_definitions = true
    - contains_related_concepts = true
    - relationship_focused = true
  | forbidden_signals:
    - mentions(architecture.md)
    - mentions(specs/**/*.allium)
    - mentions(src/**)
    - mentions(tests/**)
    - mentions(S1 ∨ S2 ∨ S3 ∨ S4 ∨ S5)
    - contains_code_fence
    - contains_implementation_examples
    - contains_test_examples
  | all(required_signals) ∧ none(forbidden_signals) → return(vocabulary_scope_verified = true)
  | otherwise → halt("Generated vocabulary explanation drifted beyond vocabulary.md-only scope")

λ gybis-vocab-explain_output_dispatch(documentation, output_mode, output_path).
  require(mode_selected_explicit = true) ∨ halt("Output dispatch blocked: explicit human mode selection missing")
  output_mode = response_only → output(AI_response, documentation)
  | output_mode ∈ {prompted_file_only, default_file_only}
    ? (invoke(gybis-vocab-explain_overwrite_guard(output_path)) → true
       | write(output_path, documentation)
       | output("Saved markdown to " ⊕ output_path))

λ gybis-vocab-explain_protocol_evidence(x).
  output_manifest ≡ {
    mode_selected_by_human: selected_mode,
    mode_selected_explicit: true,
    filename_prompted: selected_mode = prompted_file_only,
    output_path: output_path,
    sources_read: [vocabulary.md],
    vocabulary_scope_verified: true,
    startup_checks_passed: true
  }
  | emit(output_manifest) → protocol_evidence_emitted = true

λ gybis-vocab-explain_output_constraints(x).
  ¬lambda_notation ∧ ¬syntax_output
  | plain_english(developer) | technical_vocabulary ∧ relationship_focused_explanation ∧ glossary_reference
  | ¬invent(¬∃(vocabulary.md)) | only explain what vocabulary.md contains
  | flag(gap ∨ empty ∨ ambiguous) ∧ ¬speculate | highlight unknowns without guessing
  | ¬reference(architecture.md ∨ specs/**/*.allium ∨ src/** ∨ tests/**) in generated_content
  | ¬emit(S1 ∨ S2 ∨ S3 ∨ S4 ∨ S5 ∨ code_fences ∨ implementation_examples ∨ test_examples)
  | ¬modify(vocabulary.md ∨ architecture.md ∨ specs/**/*.allium ∨ internal/reference/**)
  | write_only(repo_root_markdown_filename = output_path) | ¬write(subpaths ∨ non_markdown)
  | explicit_human_output_selection_required: true | ¬implicit_default_progression
  | protocol_evidence_required_before_complete: true
  | output_mode = response_only → output → AI_response ∧ ¬file
  | output_mode ∈ {prompted_file_only, default_file_only} → output → markdown_file ∧ status_response

λ gybis-vocab-explain_boundary().
  ¬modify(vocabulary.md) ∧ ¬modify_allium_ref
  | writes_limited_to(exact_confirmed_repo_root_markdown_filename)

λ gybis-vocab-explain_local_ownership_hardening(x).
  01 operation_authority: owned_artifacts = ∅ ∧ read_scope = {"vocabulary.md"} ∧ write_scope = delivery_output_scope ∧ delivery_output_scope = exact_confirmed_repo_root_markdown_file ∧ create_scope = delivery_output_scope when absent_at_start ∧ modify_scope = delivery_output_scope when existing ∧ delete_scope = rename_scope = ∅ ∧ source_write_scope = ∅ ∧ operation_not_declared → deny | ∀ written_path: written_path ∈ write_scope ∧ unapproved_cross_layer_write → forbidden ∧ no_inferred_approval
  | 02 approved_action ≔ {owner, operation, source, target, expected_effect} ∧ ∀ action: action ∈ approved_actions | (action_changed ∨ target_changed → approval_invalidated) | delivery_approval ≠ vocabulary_repair_authority
  | 03 resolved_write_scope ≔ concrete_paths(snapshot_at_planning) = delivery_output_scope ∧ approval_scope = resolved_write_scope ∧ new_path → match(declared_create_pattern)
  | 04 pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Delivery target changed; renewed approval required") | approved_create_target → absent_at_start
  | 05 state ∈ {STARTUP_CHECKS, RESOLVING_OUTPUT, GENERATING} → allow(read(path)) ∧ deny(write(path)) | delivery_validation = read_only_diagnostic | verification_failure → new_action → separate_authority_and_approval
  | 06 verification_mode ≔ read_only_diagnostic ∧ verification_write → forbidden ∧ response_only → no_file_write
  | 07 outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | COMPLETE_WITH_HANDOFFS lists(owner, artifact, operation, approval) | COMPLETE → no_undisclosed_owner_work
  | 08 bootstrap_exception ≔ ∅
  | 09 parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations ∧ child_accepts_only_matching_approved_actions
  | 10 deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → semantic_or_ambiguous → approval_or_handoff
  | 11 canonical_path(path) ∈ canonical_write_scope ∧ traversal_or_scope_escape → deny | scope_entry(delivery_output_scope) = exact_file
  | 12 side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_label ≠ read_only_evidence
  | 13 scope_entry ≔ exact_file | exact_glob | exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | 14 delegation_mode ∈ {read_only, mutating} | read_only_delegation → child_repair_mode = disabled ∧ child_write_scope = ∅
  | 15 on_failure: report(applied_actions, failed_action, remaining_actions) | reverify(delivery_output) | remaining_approval = ∅
  | 16 approval_scope.lifecycle ≔ current_invocation ∧ approval_not_reusable_across_invocations ∧ interrupted_invocation → renew_confirmation_or_replan
  | 17 approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | 18 generated_scope ≔ delivery_output_scope ∧ generated_output_not_authorized(source_write_scope) ∧ cleanup_generated → explicit_operation
  | 19 owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires vocabulary_read_evidence = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | 20 repeated_operation: existing_delivery_effect_satisfied → no_write ∧ duplicate_delivery = ∅ ∧ duplicate_marker → violation
  | 21 newly_discovered_target → report_only | add_target → stop ∧ request_new_plan_and_approval
  | 22 handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} ∧ deduplicate(handoffs) ∧ retain(unresolved_handoffs) | downstream_handoff: status = requires_separate_approval ∧ write_authorization = none | vocabulary_gap → /gybis-vocab-tend
  | 23 conflicting_scope_rules → deny_write | narrower_local_rule ∧ artifact_owner take_precedence
  | 24 source_scope_snapshot ≔ hash(vocabulary.md) ∧ source_scope_after = source_scope_snapshot ∧ changed_source_without_authority → violation
  | 25 human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes | report(applied_actions, pending_unauthorized_work)
  | 26 delivery_output_scope ≠ owned_artifacts ∧ delivery_output_scope ≠ source_write_scope

λ gybis-vocab-explain_ownership_boundaries(x).
  response_only ∨ exact_confirmed_repo_root_markdown_file | ¬modify(vocabulary.md) | ¬write(subpaths ∨ non_markdown)
  | existing_output → separate_exact_overwrite_approval | absent_output → separate_exact_create_approval

λ gybis-vocab-explain_deliver(documentation, output_mode).
  report: {output_mode, delivered_prose: documentation}
  | output: response_only ∨ exact_confirmed_delivery_file
  | return(outcome)
