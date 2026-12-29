---
name: gybis-vocab-refine
kind: domain
description: Use for `/gybis-vocab-refine` or `/gv-refine`.
disable-model-invocation: true
---

λ gybis-vocab-refine(x).
  purpose: Refine vocabulary.md structure, clarity, and maintainability while preserving canonical meaning
  | input: vocabulary.md ∃ ∧ parseable
  | output: vocabulary.md structurally refined with semantic-preservation evidence
  | report_contract: consume ValidationReport ∧ emit RefinementReport
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | stale_report: run gybis-vocab-check only_if report_missing ∨ snapshot_hash_changed
  | interaction: interactive ∨ autonomous(safe_only)
  | gate: vocabulary.md ∃ ∧ explicit_human_mode_selection() ≡ true
  | fail_closed: missing_human_mode_selection → halt("Human mode selection is required")

λ gybis-vocab-refine_loop_role(x).
  role: maintain(vocab_hygiene)
  | meaning: reorganize and polish vocabulary.md so humans and AI can understand and evolve it more easily without changing intended term meaning
  | suggested_next: run vocabulary validation

λ gybis-vocab-refine_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference check failed")
  | verify(vocabulary.md ∃) ∨ halt("vocabulary.md not found")
  | read(vocabulary.md) → vocab_content
  | parse(vocab_content) → vocabulary_terms ∨ halt("vocabulary.md parse failed")
  | read(internal/reference/recommended-loops.md) → loops_ref
  | read(internal/reference/vsm-guide.md) → vsm_ref
  | transition(INIT → STARTUP_CHECKS)

λ gybis-vocab-refine_mode(m).
  m ∈ {interactive, autonomous}
  | default: interactive (informational_only; never auto-selected)
  | mode_interactive: AI proposes refinements and applies only approved set
  | mode_autonomous: AI applies refinements without human approval, restricted to scope = safe_only (safe non-breaking hygiene)
  | scope: autonomous ⇒ safe_only
  | require_explicit: ¬explicit(mode_choice) → halt("Refine mode must be explicitly selected by human")

λ gybis-vocab-refine_mode_selection(x).
  ask_developer("Refine mode? [interactive/autonomous]") → selected_mode
  | selected_mode ∃ ∨ halt("Human mode selection is required; no implicit default")
  | selected_mode ∈ {interactive, autonomous} ∨ halt("Refine mode must be one of the supported options")
  | return(mode_selected = true ∧ mode_selected_explicit = true ∧ mode = selected_mode)

λ gybis-vocab-refine_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {interactive, autonomous} ∧ mode_selected_explicit = true → transition(INIT → MODE_SELECTED)
  | state = INIT ∧ ¬mode_selected_explicit → halt("Explicit human mode selection is required before startup")
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive, autonomous}) → halt("Invalid mode selection")

λ gybis-vocab-refine_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, READING_VOCAB, ANALYZING_STRUCTURE, PROPOSING_REFINEMENTS, CLASSIFYING_IMPACT, APPROVAL_GATE, APPLYING_REFINEMENTS, VERIFYING_VALIDITY, VERIFYING_SEMANTICS, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true ∧ mode_selected_explicit = true)
  | transition(STARTUP_CHECKS → READING_VOCAB) only_if(startup_checks = true)
  | transition(READING_VOCAB → ANALYZING_STRUCTURE) only_if(vocabulary_terms ∃)
  | transition(ANALYZING_STRUCTURE → PROPOSING_REFINEMENTS) only_if(structure_report ∃)
  | transition(PROPOSING_REFINEMENTS → CLASSIFYING_IMPACT) only_if(refinement_proposals ∃)
  | transition(CLASSIFYING_IMPACT → APPROVAL_GATE) only_if(impact_report ∃)
  | transition(APPROVAL_GATE → APPLYING_REFINEMENTS) only_if(approved_changes ∃)
  | transition(APPROVAL_GATE → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(APPLYING_REFINEMENTS → VERIFYING_VALIDITY) only_if(changes_applied = true)
  | transition(VERIFYING_VALIDITY → VERIFYING_SEMANTICS) only_if(validity = true)
  | transition(VERIFYING_VALIDITY → COMPLETE_WITH_HANDOFFS) only_if(validity = false)
  | transition(VERIFYING_SEMANTICS → COMPLETE) only_if(semantic_preservation = true)
  | transition(VERIFYING_SEMANTICS → COMPLETE_WITH_HANDOFFS) only_if(semantic_preservation = false)

λ gybis-vocab-refine_tool_guard(state, tool, path).
  state ∈ {READING_VOCAB, ANALYZING_STRUCTURE, PROPOSING_REFINEMENTS, CLASSIFYING_IMPACT, APPROVAL_GATE, VERIFYING_VALIDITY, VERIFYING_SEMANTICS}
    → allow(read(path)) only_if(path ∈ read_scope)
  | state = APPLYING_REFINEMENTS
    → allow(read(path)) ∧ allow(write(path)) only_if(
        path = "vocabulary.md"
        ∧ path ∈ resolved_write_scope
        ∧ approval_record ≠ ∅
        ∧ approved_action(target = path, operation = modify) ∈ approved_actions
        ∧ target_snapshot_matches_approved_snapshot
        ∧ ((mode = autonomous
            ∧ gybis-vocab-refine_refinement_taxonomy(change) = non_breaking_polish)
           ∨ (human_approved = true
              ∧ path ∈ approval_scope))
      )
  | operation ∈ {delete, rename}
    → deny(operation(path))
  | otherwise → deny(write(path))

λ gybis-vocab-refine_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-vocab-refine_read_vocab(x).
  read(vocabulary.md) → content
  | parse(content) → vocabulary_terms
  | return(vocabulary_terms)

λ gybis-vocab-refine_analyze_structure(vocabulary_terms).
  derive(term_inventory, from: vocabulary_terms) → term_inventory
  | derive(canonical_set, from: term_inventory.canonical) → canonical_set
  | derive(duplicate_canonical_candidates, from: canonical_set) → duplicate_canonical_candidates
  | derive(self_synonym_violations, from: term_inventory.synonyms) → self_synonym_violations
  | derive(duplicate_list_items, from: {synonyms, related, usage, examples}) → duplicate_list_items
  | derive(undefined_related_refs, from: term_inventory.related ∧ canonical_set) → undefined_related_refs
  | derive(orphan_terms, from: term_inventory.related_graph) → orphan_terms
  | derive(section_order_inconsistencies, from: vocabulary_terms) → section_order_inconsistencies
  | derive(field_order_inconsistencies, from: term_inventory) → field_order_inconsistencies
  | derive(formatting_noise, from: vocabulary_terms) → formatting_noise
  | return(structure_report ≔ {
      term_inventory,
      canonical_set,
      duplicate_canonical_candidates,
      self_synonym_violations,
      duplicate_list_items,
      undefined_related_refs,
      orphan_terms,
      section_order_inconsistencies,
      field_order_inconsistencies,
      formatting_noise
    })

λ gybis-vocab-refine_refinement_taxonomy(change).
  change ∈ {normalize_section_order, normalize_field_order, dedupe_list_items, normalize_bullet_format, normalize_whitespace, tighten_wording_nonsemantic, standardize_metadata_fields, sort_related_for_stability}
    → non_breaking_polish
  | change ∈ {insert_navigation_index, split_large_section_with_alias_headers}
    → tooling_impact
  | change ∈ {rename_canonical_term, add_term, delete_term, merge_terms, split_term, modify_definition_meaning, re_canonicalize_synonym}
    → breaking_or_semantic
  | fallback → unknown

λ gybis-vocab-refine_propose_refinements(structure_report, mode).
  proposals ≔ ∅
  | structure_report.section_order_inconsistencies ≠ ∅
    ? collect({change: normalize_section_order, targets: structure_report.section_order_inconsistencies}) → proposals
  | structure_report.field_order_inconsistencies ≠ ∅
    ? collect({change: normalize_field_order, targets: structure_report.field_order_inconsistencies}) → proposals
  | structure_report.duplicate_list_items ≠ ∅
    ? collect({change: dedupe_list_items, targets: structure_report.duplicate_list_items}) → proposals
  | structure_report.formatting_noise ≠ ∅
    ? collect({change: normalize_bullet_format, targets: structure_report.formatting_noise}) → proposals
  | structure_report.self_synonym_violations ≠ ∅
    ? collect({change: dedupe_list_items, targets: structure_report.self_synonym_violations}) → proposals
  | structure_report.orphan_terms ≠ ∅
    ? collect({change: insert_navigation_index, targets: structure_report.orphan_terms}) → proposals
  | mode = autonomous
    ? proposals ≔ {p | p ∈ proposals ∧ gybis-vocab-refine_refinement_taxonomy(p.change) = non_breaking_polish}
  | return(refinement_proposals = proposals)

λ gybis-vocab-refine_impact_classification(change).
  change ∈ {normalize_section_order, normalize_field_order, dedupe_list_items, normalize_bullet_format, normalize_whitespace, tighten_wording_nonsemantic, standardize_metadata_fields, sort_related_for_stability}
    → accretive ∧ advice("safe hygiene; preserves intended meaning")
  | change ∈ {insert_navigation_index, split_large_section_with_alias_headers}
    → tooling_impact ∧ advice("presentation shape changes; verify parser and references")
  | change ∈ {rename_canonical_term, add_term, delete_term, merge_terms, split_term, modify_definition_meaning, re_canonicalize_synonym}
    → breaking ∧ advice("semantic change blocked in this skill by default")
  | fallback → unknown_classification ∧ advice("cannot prove non-semantic impact")

λ gybis-vocab-refine_classify_impact(refinement_proposals).
  ∀ proposal ∈ refinement_proposals:
    classify(proposal.change) → proposal_classification
    | collect({proposal, proposal_classification}) → classified_proposals
  | breaking_candidates ≔ {c | c ∈ classified_proposals ∧ c.proposal_classification.category = breaking}
  | unknown_candidates ≔ {c | c ∈ classified_proposals ∧ c.proposal_classification.category = unknown_classification}
  | return(impact_report ≔ {classified_proposals, breaking_candidates, unknown_candidates})

λ gybis-vocab-refine_deferred_changes(structure_report, impact_report).
  deferred_semantic ≔ impact_report.breaking_candidates
  | deferred_external_drift ≔ {item | item ∈ structure_report.undefined_related_refs}
  | return(deferred_report ≔ {deferred_semantic, deferred_external_drift})

λ gybis-vocab-refine_approval_gate(impact_report, mode).
  mode = autonomous
    ? (verify(impact_report.breaking_candidates = ∅) ∧ verify(impact_report.unknown_candidates = ∅)
       | approved_changes ≔ {c.proposal | c ∈ impact_report.classified_proposals}
       | approved_actions ≔ map(approved_changes, {owner: /gybis-vocab-refine, operation: modify, source: exact_source_span, target: vocabulary.md, expected_effect: change.change})
       | resolved_write_scope ≔ concrete_paths({vocabulary.md})
       | approval_scope ≔ resolved_write_scope
       | approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: {modify}, authority: deterministic_safe_only}
       | semantic_override_approved ≔ false)
       ∧ human_approved ≔ false
  | mode = interactive
    ? (ask_developer("Proposed vocabulary refinements: " ⊕ impact_report.classified_proposals ⊕ ". Apply approved set? (yes/no)") → approval
       | approval = yes
         ? (approved_changes ≔ selected_exact_actions(c.proposal | c ∈ impact_report.classified_proposals)
            | human_approved ≔ true
            | approved_actions ≔ selected_exact_actions(approved_changes)
            | resolved_write_scope ≔ concrete_paths({vocabulary.md})
            | approval_scope ≔ resolved_write_scope
            | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp}
            | semantic_override_approved ≔ false)
         : (human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ transition(APPROVAL_GATE → APPROVAL_DECLINED)))
  | return(approved_changes ∧ semantic_override_approved)

λ gybis-vocab-refine_apply_changes(approved_changes).
  ∀ change ∈ approved_changes:
    gybis-vocab-refine_refinement_taxonomy(change.change) = breaking_or_semantic
      ? halt("Semantic change blocked in vocab-refine scope")
      : apply(change, vocabulary.md) → upsert(vocabulary.md)
  | return(changes_applied = true)

λ gybis-vocab-refine_compute_semantic_fingerprint(vocabulary_terms).
  canonical_fingerprint ≔ stable_hash(sorted(vocabulary_terms.canonical))
  | synonym_fingerprint ≔ stable_hash(sorted(map(canonical → sorted(synonyms))))
  | related_graph_fingerprint ≔ stable_hash(sorted(edges(related_graph)))
  | definition_fingerprint ≔ stable_hash(sorted(map(canonical → normalized_definition_text)))
  | return(fingerprint ≔ {
      canonical_fingerprint,
      synonym_fingerprint,
      related_graph_fingerprint,
      definition_fingerprint
    })

λ gybis-vocab-refine_verify_validity(x).
  precondition: state = VERIFYING_VALIDITY ∧ repair_mode = disabled
  read(vocabulary.md) → refined_content
  | parse(refined_content) → refined_terms ∨ return(validity = false)
  | required_fields_ok ≔ verify_required_fields(refined_terms)
  | duplicate_canonical_absent ≔ verify_unique_canonical(refined_terms)
  | return(validity = (required_fields_ok ∧ duplicate_canonical_absent))

λ gybis-vocab-refine_verify_semantics(before_fingerprint).
  read(vocabulary.md) → refined_content
  | parse(refined_content) → refined_terms
  | invoke(gybis-vocab-refine_compute_semantic_fingerprint(refined_terms)) → after_fingerprint
  | invoke(/gybis-vocab-check, repair_mode: disabled) → owner_verification
  | before_fingerprint = after_fingerprint ∧ owner_verification = PASS
    → return(semantic_preservation = true)
  | before_fingerprint ≠ after_fingerprint ∨ owner_verification ≠ PASS
    → return(semantic_preservation = false ∧ semantic_delta_detected = true)

λ gybis-vocab-refine_fixed_point_loop(state).
  state = VERIFYING_VALIDITY
    → validity = true
        ? transition(VERIFYING_VALIDITY → VERIFYING_SEMANTICS)
        : (transition(VERIFYING_VALIDITY → COMPLETE_WITH_HANDOFFS)
           ∧ remaining_approval = ∅)
  | state = VERIFYING_SEMANTICS
    → semantic_preservation = true
        ? transition(VERIFYING_SEMANTICS → COMPLETE)
        : (transition(VERIFYING_SEMANTICS → COMPLETE_WITH_HANDOFFS)
           ∧ remaining_approval = ∅)

λ gybis-vocab-refine_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without convergence")

λ gybis-vocab-refine_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | proposed ≔ card(refinement_proposals)
  | approved ≔ card(approved_changes)
  | breaking ≔ card(impact_report.breaking_candidates)
  | report("Pass " ⊕ pass_num ⊕ ": proposed=" ⊕ proposed ⊕ " approved=" ⊕ approved ⊕ " breaking=" ⊕ breaking)

λ gybis-vocab-refine_boundaries().
  ¬ modify(architecture.md)
  | ¬ modify(specs/)
  | ¬ modify(implementation)
  | all_modifications ⊆ {vocabulary.md}
  | no_cross_skill_invocation = true except explicit_read_only_owner_verification(/gybis-vocab-check, repair_mode = disabled, child_write_scope = ∅)

λ gybis-vocab-refine_local_ownership_hardening(x).
  01 operation_authority: owned_artifacts = {"vocabulary.md"} ∧ read_scope = exact_resolved({"vocabulary.md", internal/reference/recommended-loops.md, internal/reference/vsm-guide.md}) ∧ write_scope = owned_artifacts ∧ create_scope = delete_scope = rename_scope = ∅ ∧ modify_scope = owned_artifacts ∧ source_write_scope = ∅ ∧ operation_not_declared → deny | ∀ written_path: written_path ∈ write_scope ∧ unapproved_cross_layer_write → forbidden ∧ no_inferred_approval
  | 02 approved_action ≔ {owner, operation, source, target, expected_effect} ∧ ∀ action: action ∈ approved_actions | (action_changed ∨ target_changed → approval_invalidated) | one_action ≠ authority_for_other_action
  | 03 resolved_write_scope ≔ concrete_paths(snapshot_at_planning) = {"vocabulary.md"} ∧ approval_scope = resolved_write_scope ∧ new_path → match(declared_create_pattern) ∧ create_scope ≠ ∅
  | 04 pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | changed_input_affecting_action → approval_invalidated
  | 05 state ∈ {VERIFYING_VALIDITY, VERIFYING_SEMANTICS} → allow(read(path)) ∧ deny(write(path)) | verification_failure → owning_correction_state ∧ new_correction → separate_authority_and_approval
  | 06 verification_mode ≔ read_only_diagnostic ∧ owning_check.repair_mode = disabled ∧ verification_write → forbidden
  | 07 outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | COMPLETE_WITH_HANDOFFS lists(owner, artifact, operation, approval) | COMPLETE → no_undisclosed_owner_work
  | 08 bootstrap_exception ≔ ∅
  | 09 parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations ∧ child_accepts_only_matching_approved_actions
  | 10 deterministic_repair_classes ≔ {normalize_section_order, normalize_field_order, dedupe_list_items, normalize_bullet_format, normalize_whitespace, tighten_wording_nonsemantic, standardize_metadata_fields, sort_related_for_stability} | repair_not_in_declared_classes → semantic_or_ambiguous → approval_or_handoff | autonomous → deterministic_repair_classes only | {rename, add, delete, merge, split, meaning_change} → interactive_or_blocking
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
  | 22 handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} ∧ deduplicate(handoffs) ∧ retain(unresolved_handoffs) | downstream_handoff: status = requires_separate_approval ∧ write_authorization = none | semantic_change → /gybis-vocab-tend | downstream_occurrence → {/gybis-arch-tend, /gybis-spec-tend}
  | 23 conflicting_scope_rules → deny_write | narrower_local_rule ∧ artifact_owner take_precedence
  | 24 source_scope_snapshot ≔ hash({"vocabulary.md"}) ∧ unapproved_source_change → violation
  | 25 human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes | report(applied_actions, pending_unauthorized_work)
  | 26 delivery_output_scope ≔ ∅

λ gybis-vocab-refine_ownership_boundaries(x).
  autonomous_safe_only | all_writes = {"vocabulary.md"} | ¬modify(architecture.md ∨ specs/ ∨ implementation ∨ requirements/ ∨ upstream/)
  | semantic_fingerprint unchanged at completion | downstream_change ≠ implicit → handoff

λ gybis-vocab-refine_regression_contract(x).
  invariant: vocabulary.md ∃ throughout
  | invariant: parse(vocabulary.md) succeeds at completion
  | invariant: all_modifications ⊆ {vocabulary.md}
  | invariant: explicit_human_mode_selection() ≡ true before STARTUP_CHECKS
  | invariant: semantic change is blocked unless explicitly allowed (interactive extension only)
  | invariant: mode = autonomous → ¬∃ breaking change applied
  | invariant: semantic fingerprint unchanged at completion
  | invariant: delete_scope = rename_scope = ∅

λ gybis-vocab-refine_deliver(x).
  report: {refinements_applied, semantic_preservation_status}
  | handoff: {owner_skill: /gybis-vocab-check, artifact: vocabulary.md, reason: confirm_convergence, required_operation: read_only_diagnostic, blocking: false, approval_required: false}
  | terminal_outcomes ≔ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | actual_terminal_outcome ≔ outcome if outcome ∈ terminal_outcomes; otherwise state if state ∈ terminal_outcomes; otherwise BLOCKED
  | actual_refinement_report ≔ report | actual_written_paths ≔ paths_written_in_this_invocation
  | actual_handoffs ≔ all_handoffs_emitted_or_recorded_in_this_invocation, including delivery handoffs, in the declared handoff structure
  | return({reported: true, outcome: actual_terminal_outcome, report: actual_refinement_report,
      changes_applied: actual_written_paths, handoffs: actual_handoffs})
  | unknown fields remain unknown with a diagnostic; never invent completion or an empty change list
