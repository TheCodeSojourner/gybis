---
name: gybis-vocab-weed
kind: domain
description: Use for `/gybis-vocab-weed` or `/gv-weed`.
disable-model-invocation: false
---

λ gybis-vocab-weed(x).
  purpose: Identify vocabulary drift, repair vocabulary.md, and hand off downstream-owned corrections
  | input: vocabulary.md ∃ ∧ (architecture.md ∃ ∨ specs/**/*.allium ∃ ∨ implementation ∃)
  | output: vocabulary-only repairs plus exact downstream owner handoffs and read-only recheck evidence
  | interaction: interactive
  | gate: vocabulary.md ∃

λ gybis-vocab-weed_startup(x).
  invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | verify(vocabulary.md ∃) ∨ halt("vocabulary.md not found")
  | read(vocabulary.md) → vocab_content
  | parse(vocab_content) → vocabulary_terms
  | if(architecture.md ∃): read(architecture.md) → arch_content
  | if(specs/**/*.allium ∃): read_all_specs → spec_content
  | if(implementation ∃): recursively_read(implementation) → impl_content
  | verify(architecture.md ∃ ∨ specs/**/*.allium ∃ ∨ implementation ∃) ∨ halt("No downstream artifacts found (need architecture.md, specs/**/*.allium, or implementation)")
  | modified_artifacts ≔ ∅
  | transition(INIT → STARTUP_CHECKS)

λ gybis-vocab-weed_mode(m).
  m ∈ {interactive}
  | default: interactive
  | mode_interactive: AI and developer resolve vocabulary drift with explicit decisions

λ gybis-vocab-weed_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {interactive} → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive}) → halt("Invalid mode selection")

λ gybis-vocab-weed_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, COMPARING, IDENTIFYING_DIVERGENCES, RESOLVE_MODE_SELECTION, CORRECTING, VERIFYING, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → COMPARING) only_if(startup_checks = true)
  | transition(COMPARING → IDENTIFYING_DIVERGENCES) only_if(comparison_complete = true)
  | transition(IDENTIFYING_DIVERGENCES → COMPLETE) only_if(divergences = ∅)
  | transition(IDENTIFYING_DIVERGENCES → RESOLVE_MODE_SELECTION) only_if(divergences ∃)
  | transition(RESOLVE_MODE_SELECTION → CORRECTING) only_if(resolve_mode ∃)
  | transition(CORRECTING → VERIFYING) only_if(corrections_applied = true)
  | transition(CORRECTING → COMPLETE) only_if(corrections_applied = false ∧ complete_handoffs_disclosed = true)
  | transition(CORRECTING → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(VERIFYING → COMPLETE_WITH_HANDOFFS) only_if(inconsistencies ∃)
  | transition(VERIFYING → COMPLETE) only_if(consistency = true ∧ zero_divergences = true ∧ all_conditional_checks_pass = true)

λ gybis-vocab-weed_tool_guard(state, tool, path).
  state = COMPARING ∨ state = IDENTIFYING_DIVERGENCES ∨ state = RESOLVE_MODE_SELECTION
    → allow(read(path)) only_if(path ∈ read_scope)
  | state = CORRECTING
    ∧ resolve_mode = vocab
    ∧ human_approved = true
    ∧ approval_record ≠ ∅
    ∧ path = "vocabulary.md"
    ∧ path ∈ resolved_write_scope
    ∧ path ∈ approval_scope
    ∧ approved_action(target = path, operation = modify) ∈ approved_actions
    ∧ target_snapshot_matches_approved_snapshot
    → allow(read(path)) ∧ allow(write(path))
  | state = VERIFYING
    → allow(read(path)) ∧ deny(write(path))
  | operation ∈ {create, delete, rename} → deny(operation(path))
  | otherwise → deny(write(path))

λ gybis-vocab-weed_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-vocab-weed_compare_artifacts(vocabulary_terms, arch_content, spec_content, impl_content).
  divergences ≔ ∅
  | comparison_complete ≔ false
  | canonical_terms ≔ map(term_name, vocabulary_terms)
  | alias_map ≔ map(alias, canonical_term, vocabulary_terms)
  | if(architecture.md ∃):
    ∀ term ∈ extract_terms(arch_content):
      canonical ≔ find_canonical_form(term, vocabulary_terms) ∨ null
      | canonical ≠ null ∧ canonical ≠ term
        ? collect({type: "non_canonical_term_in_arch", term, canonical}) → divergences
      | canonical = null ∧ looks_like_domain_term(term)
        ? collect({type: "undefined_term_in_arch", term}) → divergences
  | if(specs/**/*.allium ∃):
    ∀ term ∈ extract_terms(spec_content):
      canonical ≔ find_canonical_form(term, vocabulary_terms) ∨ null
      | canonical ≠ null ∧ canonical ≠ term
        ? collect({type: "non_canonical_term_in_specs", term, canonical}) → divergences
      | canonical = null ∧ looks_like_domain_term(term)
        ? collect({type: "undefined_term_in_specs", term}) → divergences
  | if(implementation ∃):
    ∀ term ∈ extract_terms(impl_content):
      canonical ≔ find_canonical_form(term, vocabulary_terms) ∨ null
      | canonical ≠ null ∧ canonical ≠ term
        ? collect({type: "non_canonical_term_in_code", term, canonical}) → divergences
      | canonical = null ∧ looks_like_domain_term(term)
        ? collect({type: "undefined_term_in_code", term}) → divergences
  | ∀ canonical ∈ canonical_terms:
    used_in_arch ≔ architecture.md ∃ ∧ search(canonical, arch_content)
    | used_in_specs ≔ specs/**/*.allium ∃ ∧ search(canonical, spec_content)
    | used_in_code ≔ implementation ∃ ∧ search(canonical, impl_content)
    | used_in_arch = false ∧ used_in_specs = false ∧ used_in_code = false
      ? collect({type: "unused_canonical_term", canonical}) → divergences
  | comparison_complete ≔ true
  | return(comparison_complete = comparison_complete ∧ divergences = divergences)

λ gybis-vocab-weed_identify_divergences(comparison_result).
  return(divergences = comparison_result.divergences)

λ gybis-vocab-weed_resolve_mode_selection(divergence).
  divergence.type = "non_canonical_term_in_arch"
    ? (ask_developer("Architecture uses non-canonical term '" ⊕ divergence.term ⊕ "'. Canonical is '" ⊕ divergence.canonical ⊕ "'. Resolve as [arch/vocab/investigate/skip]?") → decision)
  | divergence.type = "non_canonical_term_in_specs"
    ? (ask_developer("Specifications use non-canonical term '" ⊕ divergence.term ⊕ "'. Canonical is '" ⊕ divergence.canonical ⊕ "'. Resolve as [spec/vocab/investigate/skip]?") → decision)
  | divergence.type = "non_canonical_term_in_code"
    ? (ask_developer("Implementation uses non-canonical term '" ⊕ divergence.term ⊕ "'. Canonical is '" ⊕ divergence.canonical ⊕ "'. Resolve as [code/vocab/investigate/skip]?") → decision)
  | divergence.type = "undefined_term_in_arch"
    ? (ask_developer("Architecture uses term '" ⊕ divergence.term ⊕ "' that is undefined in vocabulary.md. Resolve as [arch/vocab/investigate/skip]?") → decision)
  | divergence.type = "undefined_term_in_specs"
    ? (ask_developer("Specifications use term '" ⊕ divergence.term ⊕ "' that is undefined in vocabulary.md. Resolve as [spec/vocab/investigate/skip]?") → decision)
  | divergence.type = "undefined_term_in_code"
    ? (ask_developer("Implementation uses term '" ⊕ divergence.term ⊕ "' that is undefined in vocabulary.md. Resolve as [code/vocab/investigate/skip]?") → decision)
  | divergence.type = "unused_canonical_term"
    ? (ask_developer("Canonical term '" ⊕ divergence.canonical ⊕ "' appears unused across architecture/spec/code. Resolve as [keep/delete/investigate/skip]?") → decision)
  | decision ∈ {arch, spec, code, vocab, keep, delete, investigate, skip}
  | return(resolve_mode = decision)

λ gybis-vocab-weed_correct_divergence(divergence, resolve_mode).
  resolve_mode = arch
    ? handoff({owner_skill: /gybis-arch-tend, artifact: architecture.md, reason: divergence, required_operation: modify, blocking: false, approval_required: separate}
       | return(corrections_applied = false))
  | resolve_mode = spec
    ? handoff({owner_skill: /gybis-spec-tend, artifact: concrete_affected_allium_paths, reason: divergence, required_operation: modify, blocking: false, approval_required: separate}
       | return(corrections_applied = false))
  | resolve_mode = code
    ? handoff({owner_skill: implementation_owner, artifact: concrete_implementation_paths, reason: divergence, required_operation: modify, blocking: false, approval_required: separate}
       | return(corrections_applied = false))
  | resolve_mode = vocab
    ? (ask_developer("Update vocabulary.md to include or re-canonicalize this term? (yes/no)") → approval
       | approval = yes
         ? (human_approved ≔ true
            | approved_actions ≔ [{owner: gybis-vocab-weed, operation: modify, source: divergence,
                target: vocabulary.md, expected_effect: apply_vocab_change(divergence)}]
            | resolved_write_scope ≔ concrete_paths({vocabulary.md})
            | approval_scope ≔ resolved_write_scope
            | approval_record ≔ {invocation_id, approved_actions, resolved_paths: [vocabulary.md],
                operation_types: [modify], decision_timestamp}
            | upsert(vocabulary.md, apply_vocab_change(divergence)) → result
            | return(corrections_applied = true))
         : (human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ return(corrections_applied = false)))
  | resolve_mode = delete ∧ divergence.type = "unused_canonical_term"
    ? halt("Deletion requires a separately declared delete action and exact approval; route to /gybis-vocab-tend")
  | resolve_mode = keep ∧ divergence.type = "unused_canonical_term"
    ? return(corrections_applied = false)
  | resolve_mode = investigate
    ? (ask_developer("Analysis: " ⊕ divergence ⊕ " Choose [arch/spec/code/vocab/keep/delete/skip]") → final_decision
       | final_decision ∈ {arch, spec, code, vocab, keep, delete, skip}
         ? invoke(gybis-vocab-weed_correct_divergence(divergence, final_decision)) → result
         : return(corrections_applied = false))
  | resolve_mode = skip
    ? return(corrections_applied = false)
  | return(corrections_applied = true)

λ gybis-vocab-weed_verify_consistency(x).
  precondition: state = VERIFYING ∧ repair_mode = disabled
  read(vocabulary.md) → vocab_content
  | parse(vocab_content) → vocabulary_terms
  | if(architecture.md ∃): read(architecture.md) → arch_content
  | if(specs/**/*.allium ∃): read_all_specs → spec_content
  | if(implementation ∃): recursively_read(implementation) → impl_content
  | invoke(gybis-vocab-weed_compare_artifacts(vocabulary_terms, arch_content, spec_content, impl_content)) → comparison
  | invoke(gybis-vocab-weed_identify_divergences(comparison)) → remaining_divergences
  | conditional_checks:
    - vocabulary.md ∈ modified_artifacts → invoke(/gybis-vocab-check, repair_mode: disabled) → owner_verification
  | all_conditional_checks_pass ≔ ∀ applicable conditional_check = true
  | remaining_divergences ≠ ∅
    → return(consistency = false ∧ inconsistencies = remaining_divergences)
  | remaining_divergences ∅ ∧ ¬all_conditional_checks_pass
    → halt("term replacement invalidated " ⊕ failed_artifact ⊕ "; route to the owning repair skill (/gybis-spec-check ∨ /gybis-spec-tend ∨ /gybis-arch-tend)")
  | remaining_divergences ∅ ∧ all_conditional_checks_pass
    → return(consistency = true ∧ zero_divergences = true ∧ all_conditional_checks_pass = true)

λ gybis-vocab-weed_fixed_point_loop(state).
  state = VERIFYING
    → consistency = true ∧ zero_divergences = true ∧ all_conditional_checks_pass = true
        ? transition(VERIFYING → COMPLETE)
        : (outstanding_handoffs ∃
           ? transition(VERIFYING → COMPLETE_WITH_HANDOFFS)
        : transition(VERIFYING → COMPLETE_WITH_HANDOFFS))

λ gybis-vocab-weed_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-vocab-weed_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | discovered ≔ card(divergences)
  | resolved ≔ discovered ⊖ card(remaining_divergences)
  | remaining ≔ card(remaining_divergences)
  | report("Pass " ⊕ pass_num ⊕ ": discovered=" ⊕ discovered ⊕ " resolved=" ⊕ resolved ⊕ " remaining=" ⊕ remaining)

λ gybis-vocab-weed_boundaries().
  ¬ modify(upstream/)
  | ¬ modify(architecture.md ∨ specs/**/*.allium ∨ implementation)
  | ¬ delete(vocabulary.md)

λ gybis-vocab-weed_local_ownership_hardening(x).
  01 operation_authority: owned_artifacts = {"vocabulary.md"} ∧ read_scope = exact_resolved({"vocabulary.md", architecture.md, specs/**/*.allium, implementation}) ∧ write_scope = owned_artifacts ∧ create_scope = delete_scope = rename_scope = ∅ ∧ modify_scope = owned_artifacts ∧ source_write_scope = ∅ ∧ operation_not_declared → deny | ∀ written_path: written_path ∈ write_scope ∧ unapproved_cross_layer_write → forbidden ∧ no_inferred_approval
  | 02 approved_action ≔ {owner, operation, source, target, expected_effect} ∧ ∀ action: action ∈ approved_actions | (action_changed ∨ target_changed → approval_invalidated) | one_resolution ≠ authority_for_multiple_artifacts
  | 03 resolved_write_scope ≔ concrete_paths(snapshot_at_planning) = {"vocabulary.md"} ∧ approval_scope = resolved_write_scope ∧ new_path → match(declared_create_pattern) ∧ create_scope ≠ ∅
  | 04 pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | changed_source_affecting_action → approval_invalidated
  | 05 state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_failure → owning_vocabulary_correction_requires_separate_authority_and_approval
  | 06 verification_mode ≔ read_only_diagnostic ∧ owning_check.repair_mode = disabled ∧ verification_write → forbidden
  | 07 outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | COMPLETE_WITH_HANDOFFS lists(owner, artifact, operation, approval) | COMPLETE → no_undisclosed_owner_work
  | 08 bootstrap_exception ≔ ∅
  | 09 parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations ∧ child_accepts_only_matching_approved_actions
  | 10 deterministic_repair_classes ≔ {canonical_term_match, duplicate_vocabulary_entry_format} | repair_not_in_declared_classes → semantic_or_ambiguous → approval_or_handoff
  | 11 canonical_path("vocabulary.md") ∈ canonical_write_scope ∧ traversal_or_scope_escape → deny
  | 12 side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_label ≠ read_only_evidence
  | 13 scope_entry ≔ exact_file | exact_glob | exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | 14 delegation_mode ∈ {read_only, mutating} | read_only_delegation → child_repair_mode = disabled ∧ child_write_scope = ∅
  | 15 on_failure: report(applied_actions, failed_action, remaining_actions) | reverify(applied_targets) | remaining_approval = ∅
  | 16 approval_scope.lifecycle ≔ current_invocation ∧ approval_not_reusable_across_invocations ∧ interrupted_invocation → renew_confirmation_or_replan
  | 17 approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | 18 generated_scope ≔ ∅ ∧ generated_output_not_authorized(source_write_scope) ∧ cleanup_generated → explicit_operation
  | 19 owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS ∧ all_handoffs_disclosed | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | 20 repeated_operation: existing_effect_satisfied → no_write ∧ repeated_semantic_effect = ∅ ∧ duplicate_marker → violation
  | 21 newly_discovered_target → report_only | add_target → stop ∧ request_new_plan_and_approval
  | 22 handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} ∧ deduplicate(handoffs) ∧ retain(unresolved_handoffs) | downstream_handoff: status = requires_separate_approval ∧ write_authorization = none | arch → /gybis-arch-tend | spec → /gybis-spec-tend | code → implementation_owner
  | 23 conflicting_scope_rules → deny_write | narrower_local_rule ∧ artifact_owner take_precedence
  | 24 source_scope_snapshot ≔ hash(read_scope) ∧ read_only_source_after = source_scope_snapshot outside write_scope ∧ changed_source_without_authority → violation
  | 25 human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes | report(applied_actions, pending_unauthorized_work)
  | 26 delivery_output_scope ≔ ∅

λ gybis-vocab-weed_ownership_boundaries(x).
  resolution_mode ∈ {owned_layer_repair, owning_skill_handoff, investigate, skip} | owned_layer_repair → resolve_mode = vocab ∧ {"vocabulary.md"} only | owning_skill_handoff ∨ investigate ∨ skip → no write
  | resolve_mode ∈ {arch, spec, code} → handoff_only ∧ exact_owner | may_recheck_after_owner_work without_write | delete(vocabulary.md) → separate_approved_action routed_to /gybis-vocab-tend
  | ¬modify(architecture.md ∨ specs/**/*.allium ∨ implementation ∨ upstream/)

λ gybis-vocab-weed_regression_contract(x).
  invariant: vocabulary.md ∃ throughout
  | invariant: COMPLETE may have downstream handoffs and does not imply downstream correction
  | invariant: all_modifications ⊆ {vocabulary.md}
  | invariant: divergence.type ∈ {"non_canonical_term_in_arch", "non_canonical_term_in_specs", "non_canonical_term_in_code", "undefined_term_in_arch", "undefined_term_in_specs", "undefined_term_in_code", "unused_canonical_term"}

λ gybis-vocab-weed_deliver(x).
  report: {divergences_found, resolutions_applied, deferred}
  | report: complete_handoffs
  | return(outcome)