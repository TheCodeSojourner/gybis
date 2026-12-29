---
name: gybis-vocab-distill
kind: domain
description: Use for `/gybis-vocab-distill` or `/gv-distill`.
disable-model-invocation: true
---

λ gybis-vocab-distill(x).
  purpose: Extract emergent terms from architecture.md + specs/**/*.allium + implementation evidence and consolidate them into a shared canonical term set (DDD ubiquitous language) through human conflict resolution
  | input: architecture.md (∃ + complete), specs/**/*.allium (all ∃ + valid), implementation source
  | output: vocabulary.md with candidate terms, conflicts, and human-resolved canonical forms
  | report_contract: source snapshot, target snapshot, provenance, inferred semantics, owner VerificationReport
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: interactive
  | gate: architecture.md ∃ ∧ specs/**/*.allium ∃ ∧ gybis-allium-gate = true ∧ vocabulary.md ¬∃

λ gybis-vocab-distill_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-internal-skill-check) → halt_on(false)
  | verify(architecture.md ∃) ∨ halt("architecture.md not found")
  | verify(specs/**/*.allium ∃) ∨ halt("specs/**/*.allium not found")
  | invoke(internal/gybis-allium-gate(specs/)) = true ∨ halt("Specifications are invalid")
  | implementation_path_resolvable = true ∨ halt("Implementation path unresolvable")
  | transition(INIT → STARTUP_CHECKS)

λ gybis-vocab-distill_mode(m).
  interaction_modes: {interactive}
  | default: interactive
  | rationale: distillation requires human conflict resolution for term selection

λ gybis-vocab-distill_mode_gate(state, mode).
  state = INIT ∧ mode = interactive → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive}) → halt("Invalid mode selection")

λ gybis-vocab-distill_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, READING_ARCH, READING_SPECS, SCANNING_IMPL, IDENTIFYING_CANDIDATES, CONFLICT_DETECTION, RESOLUTION_LOOP, WRITING_VOCAB, VERIFYING, COMPLETE, COMPLETE_WITH_HANDOFFS, BLOCKED, APPROVAL_DECLINED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → READING_ARCH) only_if(startup_checks = true)
  | transition(READING_ARCH → READING_SPECS) only_if(arch_read = true)
  | transition(READING_SPECS → SCANNING_IMPL) only_if(specs_read = true)
  | transition(SCANNING_IMPL → IDENTIFYING_CANDIDATES) only_if(impl_scanned = true)
  | transition(IDENTIFYING_CANDIDATES → CONFLICT_DETECTION) only_if(candidates ∃)
  | transition(CONFLICT_DETECTION → RESOLUTION_LOOP) only_if(conflicts ∃)
  | transition(CONFLICT_DETECTION → WRITING_VOCAB) only_if(conflicts ∅)
  | transition(RESOLUTION_LOOP → RESOLUTION_LOOP) only_if(more_conflicts ∃)
  | transition(RESOLUTION_LOOP → WRITING_VOCAB) only_if(all_conflicts_resolved = true)
  | transition(WRITING_VOCAB → VERIFYING) only_if(vocab_written = true)
  | transition(WRITING_VOCAB → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(VERIFYING → COMPLETE) only_if(verify_ok = true)
  | transition(VERIFYING → BLOCKED) only_if(verify_fail = true ∧ report_generated = true ∧ outcome = BLOCKED)
  | transition(VERIFYING → COMPLETE_WITH_HANDOFFS) only_if(verify_fail = true ∧ report_generated = true ∧ outcome = COMPLETE_WITH_HANDOFFS)
  | on_loop_back: loop_count ≔ loop_count ⊕ 1

λ gybis-vocab-distill_tool_guard(state, tool, path).
  read_allowed: ∀state ∈ {READING_ARCH, READING_SPECS, SCANNING_IMPL, IDENTIFYING_CANDIDATES, CONFLICT_DETECTION, RESOLUTION_LOOP}
      ∧ path ∈ read_scope
  | write_allowed: state = WRITING_VOCAB
      ∧ path = "vocabulary.md"
      ∧ path ¬∃ at_start
      ∧ path ∈ resolved_write_scope
      ∧ human_approved = true
      ∧ approval_record ≠ ∅
      ∧ approved_action(target = path, operation = create)
      ∧ hash(input_scope) = approval_record.input_snapshot
  | state = VERIFYING → deny(write(path))
  | operation ∈ {modify, delete, rename} → deny(operation(path))
  | otherwise → deny(write(path))
  | constraint: ¬mutate(architecture.md) ∨ ¬mutate(specs/) ∨ ¬mutate(implementation_root/)

λ gybis-vocab-distill_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-vocab-distill_read_architecture(x).
  read(architecture.md) → content
  | parse(content.{S5, S4, S3, S2, S1}) → vsm_layers
  | extract_terminology: ∀ layer ∈ vsm_layers:
    scan(principles(layer)) → terms_found
    | collect(term, frequency, context) → arch_terms
  | return(arch_terminology = arch_terms)

λ gybis-vocab-distill_read_specifications(x).
  ∀ spec_file ∈ specs/**/*.allium:
    read(spec_file) → content
    | extract_terminology: scan(content) → terms_found
    | collect(term, frequency, file_origin) → spec_terms
  | return(spec_terminology = spec_terms)

λ gybis-vocab-distill_scan_implementation(x).
  scan(implementation_root, language_inferred_from_S1) → source_files
  | ∀ file ∈ source_files:
    extract_identifiers(file) → variable_names, function_names, class_names, comments
    | collect(term, frequency, context) → impl_terms
  | return(impl_terminology = impl_terms)

λ gybis-vocab-distill_identify_candidates(arch_terminology, spec_terminology, impl_terminology).
  combine: arch_terminology ∪ spec_terminology ∪ impl_terminology → all_terms
  | deduplicate_normalize: lowercase, stem, remove_variants
    ? consolidate(term, frequency, [arch_contexts, spec_contexts, impl_contexts]) → candidate_term
  | ∀ candidate_term:
    frequency ≥ 3 ∨ (frequency ≥ 2 ∧ appears_in(arch ∧ spec))
      ? collect(candidate_term) → candidates
  | return(candidates ∃)

λ gybis-vocab-distill_conflict_detection(candidates).
  ∀ candidate ∈ candidates:
    synonyms(candidate) ← find_related_variants(candidate, all_terms)
    | synonyms ≠ ∅
      ? collect({canonical_candidate, synonyms, contexts}) → conflicts
  | return(conflicts)

λ gybis-vocab-distill_resolve_conflict_interactive(conflict).
  all_variants ≔ {conflict.canonical_candidate} ∪ conflict.synonyms
  | frequencies ≔ {term → frequency(term) in codebase}
  | suggested_canonical ≔ max_frequency(all_variants)
  | ask_developer("Resolve term conflict:\n" ⊕ format_conflict(all_variants, frequencies, contexts) ⊕ "\n\nCanonical form? [AI suggestion: " ⊕ suggested_canonical ⊕ "] or [manual entry]:") → human_choice
  | human_choice ∈ all_variants ∨ halt_for_clarification("Choice must be one of the variants or new canonical form")
  | deprecated_synonyms ≔ (all_variants ∖ {human_choice})
  | return({canonical ≔ human_choice, deprecated ≔ deprecated_synonyms, frequency_metadata ≔ frequencies})

λ gybis-vocab-distill_resolution_loop(conflicts).
  ∀ conflict ∈ conflicts:
    invoke(gybis-vocab-distill_resolve_conflict_interactive(conflict)) → resolution
    | collect(resolution) → resolutions
  | return(all_conflicts_resolved = true ∧ resolutions ∃)

λ gybis-vocab-distill_synthesize_vocabulary(arch_terminology, spec_terminology, impl_terminology, resolutions).
  ∀ canonical_term ∈ (arch_terminology ∪ spec_terminology ∪ impl_terminology):
    definition ≔ extract_definition_from_contexts(canonical_term, {arch, spec, impl})
    | usage ≔ infer_architectural_layers(canonical_term, arch_terminology) ∨ infer_impl_layer(canonical_term)
    | examples ≔ collect_code_examples(canonical_term, impl_terminology, limit=2)
    | related ≔ find_related_concepts(canonical_term, (arch_terminology ∪ spec_terminology))
    | deprecated_synonyms ≔ resolutions[canonical_term].deprecated ∨ ∅
    | collect({canonical_term, definition, usage, examples, related, deprecated_synonyms}) → vocabulary_entries
  | return(vocabulary_entries)

λ gybis-vocab-distill_write_vocabulary(vocabulary_entries).
  input_scope_snapshot ≔ hash(input_scope)
  | hash(input_scope) = input_scope_snapshot ∨ halt("Input changed; renewed approval required")
  ask_human("Approve creating vocabulary.md with these exact resolved entries in this invocation? [yes/no]") → approval
  | approval = no
      → human_declined ≔ true
      ∧ outcome = APPROVAL_DECLINED
      ∧ deny_all_writes
      ∧ transition(WRITING_VOCAB → APPROVAL_DECLINED)
      ∧ return(vocab_written = false)
  | approval = yes → human_approved ≔ true
      ∧ approved_actions ≔ [{owner: gybis-vocab-distill, operation: create, source: input_scope,
          target: vocabulary.md, expected_effect: create_resolved_vocabulary_entries}]
      ∧ resolved_write_scope ≔ concrete_paths({vocabulary.md})
      ∧ approval_scope ≔ resolved_write_scope
      ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths: [vocabulary.md],
          operation_types: [create], input_snapshot: input_scope_snapshot, decision_timestamp}
  structure:
    ```
    ---
    created: [ISO date]
    last_updated: [ISO date]
    status: active
    distilled_from: architecture.md, specs/**/*.allium, implementation
    ---

    ## Core Vocabulary

    ### Term
    - **Definition:** ...
    - **Deprecated Synonyms:** ...
    - **Related:** ...
    - **Usage:** ...
    - **Examples:** ...
    ```
  | write(vocabulary.md) → persisted
  | return(vocab_written = true)

λ gybis-vocab-distill_verify_vocabulary(x).
  precondition: state = VERIFYING ∧ repair_mode = disabled
  action: validate_vocabulary_md_structure
  | invoke(/gybis-vocab-check, repair_mode: disabled) → owner_verification
  | checks:
    - frontmatter ∃ ∧ valid(YAML)
    - status = active ∨ status = draft
    - ∀ term: definition ∃ ∧ nonempty
    - ∀ term: related ∃ ∨ related = ∅
    - no_orphaned_terms (each term referenced somewhere)
  | result: all_checks_pass
    ? return(verification = owner_verification = PASS)
    : (suggest_fixes ∧ return(verification = false))

λ gybis-vocab-distill_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-vocab-distill_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | terms_written ≔ card(vocabulary_entries)
  | conflicts_resolved ≔ card(resolutions)
  | remaining_conflicts ≔ card(remaining_conflicts)
  | report("Pass " ⊕ pass_num ⊕ ": terms=" ⊕ terms_written ⊕ " resolved=" ⊕ conflicts_resolved ⊕ " remaining=" ⊕ remaining_conflicts)

λ gybis-vocab-distill_boundaries().
  ¬ modify(architecture.md)
  | ¬ modify(specs/)
  | ¬ modify(implementation_root/)
  | ¬ delete(vocabulary.md)
  | reject(architecture-only terms)
  | keep only canonical user-facing concepts
  | preserve systematic lower-layer representation without changing meaning

λ gybis-vocab-distill_local_ownership_hardening(x).
  01 operation_authority: input_scope = exact_resolved({architecture.md, specs/**/*.allium, implementation}) ∧ read_scope = input_scope ∧ output_scope = owned_artifacts = {exact_new_file("vocabulary.md")} ∧ create_scope = output_scope ∧ modify_scope = delete_scope = rename_scope = source_write_scope = ∅ ∧ write_scope = output_scope ∧ human_resolution_scope = output_artifact_only ∧ operation_not_declared → deny | ∀ written_path: written_path ∈ write_scope ∧ unapproved_cross_layer_write → forbidden ∧ no_inferred_approval
  | 02 approved_action ≔ {owner, operation: create, source: input_scope, target, expected_effect} ∧ ∀ action: action ∈ approved_actions | (action_changed ∨ target_changed ∨ input_snapshot_changed → approval_invalidated) | approval_resolves_vocabulary_only
  | 03 resolved_write_scope ≔ concrete_paths(snapshot_at_planning) = {"vocabulary.md"} ∧ approval_scope = resolved_write_scope ∧ new_path → match(exact_new_file("vocabulary.md"))
  | 04 pre_write: target_absent_at_start ∧ target_snapshot_matches_approved_snapshot ∧ hash(input_scope) = approval_record.input_snapshot ∨ halt("Target or input changed; renewed approval required") | changed_input_affecting_action → approval_invalidated
  | 05 state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_failure → no_implicit_modify ∧ new_action → separate_authority_and_approval
  | 06 verification_mode ≔ read_only_diagnostic ∧ /gybis-vocab-check.repair_mode = disabled ∧ verification_write → forbidden
  | 07 outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | COMPLETE_WITH_HANDOFFS lists(owner, artifact, operation, approval) | COMPLETE → no_undisclosed_owner_work
  | 08 bootstrap_exception: owner = gybis-vocab-distill ∧ target = exact_new_file("vocabulary.md") ∧ allowed_when = target_absent_at_start ∧ allowed_operation = create_only ∧ ownership_after_creation = /gybis-vocab-tend | existing_target → halt_or_handoff(/gybis-vocab-tend) | append ≠ bootstrap
  | 09 parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations ∧ child_accepts_only_matching_approved_actions
  | 10 deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → semantic_or_ambiguous → approval_or_handoff
  | 11 canonical_path("vocabulary.md") ∈ canonical_write_scope ∧ traversal_or_scope_escape → deny
  | 12 side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_label ≠ read_only_evidence
  | 13 scope_entry ≔ exact_file | exact_glob | exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | 14 delegation_mode ∈ {read_only, mutating} | read_only_delegation → child_repair_mode = disabled ∧ child_write_scope = ∅
  | 15 on_failure: report(applied_actions, failed_action, remaining_actions) | reverify(applied_targets) | remaining_approval = ∅
  | 16 approval_scope.lifecycle ≔ current_invocation ∧ approval_not_reusable_across_invocations ∧ interrupted_invocation → renew_confirmation_or_replan
  | 17 approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, input_snapshot, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | 18 generated_scope ≔ ∅ ∧ generated_output_not_authorized(source_write_scope) ∧ cleanup_generated → explicit_operation
  | 19 owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | 20 repeated_operation: output_exists_with_satisfied_effect → no_write ∧ repeated_candidate_append = ∅ ∧ duplicate_term → violation
  | 21 newly_discovered_target → report_only | add_target → stop ∧ request_new_plan_and_approval
  | 22 handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} ∧ deduplicate(handoffs) ∧ retain(unresolved_handoffs) | downstream_handoff: status = requires_separate_approval ∧ write_authorization = none | architecture → /gybis-arch-tend | specification → /gybis-spec-tend | implementation → implementation_owner | verification → /gybis-vocab-check
  | 23 conflicting_scope_rules → deny_write | narrower_local_rule ∧ artifact_owner take_precedence
  | 24 source_scope_snapshot ≔ hash(input_scope) ∧ source_scope_after = source_scope_snapshot ∧ changed_source_without_authority → violation
  | 25 human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes | report(applied_actions, pending_unauthorized_work)
  | 26 delivery_output_scope ≔ ∅

λ gybis-vocab-distill_ownership_boundaries(x).
  ¬modify(architecture.md ∨ specs/**/*.allium ∨ implementation) | human_resolution → vocabulary_entries_only
  | all_writes = {"vocabulary.md"} | input_term_candidates outside output → recommendation_or_handoff

λ gybis-vocab-distill_regression_contract(x).
  invariant: vocabulary.md ∃ at completion
  | invariant: verification = true at completion
  | invariant: zero unresolved conflicts at completion
  | invariant: ∀ term: definition ∃ ∧ nonempty
  | invariant: all_modifications ⊆ {vocabulary.md}

λ gybis-vocab-distill_deliver(x).
  report: {vocabulary_terms_written, conflicts_resolved}
  | handoff: run /gybis-vocab-check to validate
  | return(complete = true)
