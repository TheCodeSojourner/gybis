---
name: gybis-arch-weed
kind: domain
description: Use for `/gybis-arch-weed` or `/ga-weed`.
disable-model-invocation: false
---

λ gybis-arch-weed(x).
  purpose: Diagnose architecture/specification divergences at the adjacent architecture-specifications boundary and repair only architecture-owned findings
  | input: architecture.md ∃, specs/**/*.allium ∃ ∧ valid
  | output: architecture-owned resolutions, read-only specification findings, and owner handoffs
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: interactive
  | gate: architecture.md ∃ ∧ specs/**/*.allium ∃ ∧ gybis-allium-gate = true

λ gybis-arch-weed_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference check failed")
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | verify(architecture.md ∃) ∨ halt("architecture.md not found")
  | verify(specs/**/*.allium ∃) ∨ halt("specs/**/*.allium not found")
  | invoke(internal/gybis-allium-gate(specs/)) = true ∨ halt("Specifications are invalid")
  | if(vocabulary.md ∃): preload(vocabulary.md) → vocab_terms ∧ vocab_check_enabled = true
  | read(internal/reference/vsm-guide.md) → vsm_reference
  | transition(INIT → STARTUP_CHECKS)

λ gybis-arch-weed_mode(m).
  m ∈ {interactive}
  | default: interactive
  | mode_interactive: AI and developer resolve divergences with decision points

λ gybis-arch-weed_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {interactive} → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {interactive}) → halt("Invalid mode selection")

λ gybis-arch-weed_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, COMPARING, IDENTIFYING_DIVERGENCES, RESOLVE_MODE_SELECTION, CORRECTING, VERIFYING, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → COMPARING) only_if(startup_checks = true)
  | transition(COMPARING → IDENTIFYING_DIVERGENCES) only_if(comparison_complete = true)
  | transition(IDENTIFYING_DIVERGENCES → RESOLVE_MODE_SELECTION) only_if(divergences ∃)
  | transition(RESOLVE_MODE_SELECTION → CORRECTING) only_if(resolve_mode ∃)
  | transition(CORRECTING → VERIFYING) only_if(corrections_applied = true ∨ resolution_recorded ∃)
  | transition(CORRECTING → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(VERIFYING → COMPLETE_WITH_HANDOFFS) only_if(inconsistencies ∃)
  | transition(VERIFYING → COMPLETE) only_if(consistency = true ∧ zero_divergences = true)
  | transition(VERIFYING → COMPLETE) only_if(resolution_recorded ∃ ∧ all_owned_arch_divergences_resolved = true)

λ gybis-arch-weed_tool_guard(state, tool, path).
  state = COMPARING ∨ state = IDENTIFYING_DIVERGENCES ∨ state = RESOLVE_MODE_SELECTION
    → allow(read(path)) only_if(canonical_path(path) ∈ read_scope)
  | state = VERIFYING
    → allow(read(path)) only_if(canonical_path(path) ∈ read_scope) ∧ deny(write(path))
  | state = CORRECTING
    ∧ human_approved = true
    ∧ approval_record ≠ ∅
    ∧ resolve_mode = "arch"
    ∧ path = "architecture.md"
    ∧ canonical_path(path) ∈ resolved_write_scope
    ∧ canonical_path(path) ∈ approval_scope
    ∧ approved_action(operation = modify, target = path) ∈ approved_actions
    ∧ target_snapshot_matches_approved_snapshot
    → allow(read(path)) ∧ allow(modify(path))
  | otherwise → deny(write(path))

λ gybis-arch-weed_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-arch-weed_compare_artifacts(x).
  read(architecture.md) → arch_content
  | ∀ spec_file ∈ specs/**/*.allium:
    read(spec_file) → spec_content
  | parse(arch_content.{S5, S4, S3, S2, S1}) → vsm_layers
  | parse(spec_content) → spec_directives ≔ spec_content
  | return(comparison_complete = true)

λ gybis-arch-weed_identify_divergences(vsm_layers, spec_directives, vocab_check_enabled, vocab_terms).
  ∀ layer ∈ vsm_layers:
    extract(principles(layer), arch_content) → arch_principles(layer)
    | ∀ principle ∈ arch_principles(layer):
      search(principle, spec_directives) → found_in_specs
      | found_in_specs ∅
        ? divergence_type ≔ "architectural_principle_missing_in_specs"
        : (verify(principle_consistency(principle, spec_directives)) → consistent
           | consistent = false
             ? divergence_type ≔ "architectural_principle_contradicts_specs"
             : divergence_type ≔ none)
      | if(vocab_check_enabled ∧ divergence_type = none):
        ∀ term ∈ principle.terms:
          canonical ≔ find_canonical_form(term, vocab_terms) ∨ term
          | canonical ≠ term
            ? collect({principle, "non_canonical_term", term, canonical, layer}) → divergences
      | divergence_type ≠ none
        ? collect({principle, divergence_type, layer}) → divergences
  | ∀ directive ∈ spec_directives:
    search(directive, arch_content) → found_in_arch
    | found_in_arch ∅
      ? collect({directive, "spec_not_reflected_in_architecture", "unknown"}) → divergences
    | if(vocab_check_enabled):
      ∀ term ∈ directive.terms:
        canonical ≔ find_canonical_form(term, vocab_terms) ∨ term
        | canonical ≠ term
          ? collect({directive, "non_canonical_term", term, canonical, "unknown"}) → divergences
  | return(divergences)

λ gybis-arch-weed_resolve_mode_selection(divergence, vocab_check_enabled, vocab_terms).
  divergence.type = non_canonical_term
    ? (ask_developer("Non-canonical term found: '" ⊕ divergence.term ⊕ "'. Canonical form: '" ⊕ divergence.canonical ⊕ "'. Use canonical? (yes/no/investigate)?") → decision)
    : (ask_developer("For divergence: " ⊕ divergence.description ⊕ " Correct: [arch/spec/investigate]?") → decision)
  | ask_developer("Orientation for this correction? [FP-oriented/OOP-oriented/keep-current]") → orientation_choice
  | orientation_guidance:
    - OOP-oriented: C++ (classes/RAII), C# (classes/interfaces/DI), Clojure (protocols/records + Java interop boundary)
    - FP-oriented: C++ (immutable values + composition), C# (records + pure functions/LINQ), Clojure (immutable maps + pure functions/transducers)
  | orthogonality: error_model_style is a separate axis from FP/OOP orientation
  | decision ∈ {arch, spec, investigate, skip}
  | return(resolve_mode = decision ∧ orientation_choice = orientation_choice)

λ gybis-arch-weed_correct_divergence(divergence, resolve_mode).
  | pre_write:
      classify(divergence.proposed_architecture_span) ∈ {complementary_mechanism, policy_rationale, adaptation, coordination, concrete_operation}
      ∧ ¬matches_requirement_observable_behavior(divergence.proposed_architecture_span)
      ∧ ¬duplicates_spec_obligation(divergence.proposed_architecture_span)
      ∨ deny(write(architecture.md)) ∧ handoff(/gybis-arch-tend, architecture.md, duplicate_or_behavioral_span, modify, blocking=true, approval_required=true)
  divergence.type = non_canonical_term ∧ resolve_mode = yes
    ? halt("Resolution mode must explicitly select architecture repair or an owning-skill handoff")
  | resolve_mode = arch
    ? (action ≔ {owner: /gybis-arch-weed, operation: modify, source: divergence, target: architecture.md, expected_effect: architecture_matches_decision}
       | ask_developer("Approve this exact architecture modify action for this invocation? " ⊕ action ⊕ " (yes/no)") → approval
       | approval = yes
         ? (human_approved ≔ true
            | approved_actions ≔ {action}
            | resolved_write_scope ≔ concrete_paths({architecture.md})
            | approval_scope ≔ resolved_write_scope
            | approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: {modify}, decision_timestamp}
            | pre_write.target_snapshot_matches_approved_snapshot
            | update(architecture.md, divergence) → upsert(architecture.md)
            | return(corrections_applied = true))
         : (human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ return(corrections_applied = false)))
         ∧ transition(CORRECTING → APPROVAL_DECLINED) ∧ return(corrections_applied = false)))
  | resolve_mode = spec
    ? (handoff ≔ {owner_skill: /gybis-spec-tend, artifact: exact_spec_path, reason: divergence, required_operation: modify, blocking: false, approval_required: true}
       | return(corrections_applied = false ∧ resolution_recorded = handoff))
  | resolve_mode = investigate
    ? (ask_developer("Explanation: " ⊕ divergence ⊕ " Shall we correct [arch/spec]?") → final_decision
       | final_decision ∈ {arch, spec}
         ? (invoke(gybis-arch-weed_correct_divergence(divergence, final_decision)) → result
            | return(corrections_applied = result))
         : (return(corrections_applied = false)))
  | resolve_mode = skip
    ? return(corrections_applied = false ∧ resolution_recorded = skipped_without_write)
  | return(corrections_applied = true)

λ gybis-arch-weed_verify_consistency(x).
  invoke(internal/gybis-allium-gate(specs/)) → result_gate ≔ result
  | verify(vsm_coherence(architecture.md)) → vsm_coherence ≔ result
  | invoke(gybis-arch-weed_identify_divergences(vsm_layers, spec_directives, vocab_check_enabled, vocab_terms)) → remaining_divergences
  | owner_verification ≔ result_gate = true ∧ vsm_coherence = true ∧ remaining_divergences ∅ ? PASS : (result_gate = malformed ∨ vsm_coherence = unavailable ? UNAVAILABLE : FAIL)
  | result_gate = true ∧ vsm_coherence = true ∧ remaining_divergences ∅
    → return(consistency = true ∧ zero_divergences = true)
  | ¬(result_gate ∧ vsm_coherence ∧ remaining_divergences ∅)
    → (inconsistencies ≔ {result_gate = false ∨ vsm_coherence = false ∨ remaining_divergences ≠ ∅}
       | return(consistency = false ∧ inconsistencies ∃))

λ gybis-arch-weed_fixed_point_loop(state).
  state = VERIFYING
    → consistency = true ∧ zero_divergences = true
        ? transition(VERIFYING → COMPLETE)
        : transition(VERIFYING → COMPLETE_WITH_HANDOFFS)

λ gybis-arch-weed_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-arch-weed_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | discovered ≔ card(divergences)
  | resolved ≔ discovered ⊖ card(remaining_divergences)
  | remaining ≔ card(remaining_divergences)
  | report("Pass " ⊕ pass_num ⊕ ": discovered=" ⊕ discovered ⊕ " resolved=" ⊕ resolved ⊕ " remaining=" ⊕ remaining)

λ gybis-arch-weed_local_ownership_hardening(x).
  [01,08,10] authority={read=exact_resolved_read_scope,create=∅,modify={architecture.md},delete=∅,rename=∅}∧undeclared_operation→deny
  | bootstrap_exception=∅∧deterministic_repair_classes=∅∧semantic_or_ambiguous_or_meaning_change→approval_or_handoff
  | [02–04,09,16–17,21] exact_action={owner,operation,source,target,expected_effect}∧approval_scope=resolved_scope=concrete_paths(snapshot_at_planning)∧new_path→match(create_pattern)
  | ∧record={invocation_id,approved_actions,resolved_paths,operation_types,decision_timestamp}∧human_approved⇒record≠∅∧lifecycle=current_invocation∧create_target_absent∧pre_write_snapshot_matches
  | ∧changed(action,target,snapshot)∨interrupted∨discovered_target⇒invalidate∧stop∧replan; parent may_only_narrow; child accepts matching_actions_only
  | [05–06,14,19] VERIFYING⇒read_only_diagnostic∧deny(write)∧repair_mode=disabled∧read_only_delegate.write_scope=∅∧verification_write→forbidden
  | ∧failure→owner_correction∧new_correction→separate_authority_and_approval∧COMPLETE⇐PASS; {UNAVAILABLE,MALFORMED}→COMPLETE_WITH_HANDOFFS∨BLOCKED
  | [07,22,25] terminal∈{COMPLETE,COMPLETE_NO_WRITE,COMPLETE_WITH_HANDOFFS,APPROVAL_DECLINED,BLOCKED,HALTED}∧deduplicated_handoff={owner_skill,artifact,reason,required_operation,blocking,approval_required}
  | ∧COMPLETE_WITH_HANDOFFS lists_handoff∧COMPLETE⇒no_undisclosed_owner_work∧declined∨cancelled⇒APPROVAL_DECLINED∧deny_all_writes∧report(applied,pending_unauthorized)
  | [11–13,23] canonical_path(architecture.md)∈canonical_write_scope∧¬escape∧entry∈{exact_file,exact_glob,exact_directory_tree}∧tree⇒recursion_policy∧hidden_or_generated⇒explicit_authority
  | ∧conflict→deny_write∧narrower_rule∧artifact_owner win; [12] side_effectful_tool⇒scope_checked∧shell_effects_resolved∧delegate_authority_valid∧read_only_label≠evidence
  | [15,20] failure⇒report(applied,failed,remaining)∧reverify(applied_targets)∧remaining_approval=∅∧effect_satisfied→no_write∧no_repeated_semantic_effect∧duplicate_marker→violation
  | [18,24,26] generated_scope=declared_command_output∧not_authorized_by_source∧cleanup⇒explicit_operation∧hash(read_only_source_scope) unchanged∨violation∧delivery_output_scope=∅≠repair_scope

λ gybis-arch-weed_boundaries().
  resolution_mode ∈ {owned_layer_repair, owning_skill_handoff, investigate, skip}
  | owned_layer_repair → exact architecture.md modify approval
  | owning_skill_handoff → no write by current skill
  | investigate → no write
  | skip → no write
  | owned_artifacts ≔ {"architecture.md"}
  | read_scope ≔ {architecture.md, vocabulary.md, specs/**/*.allium}
  | read_only_source_scope ≔ {vocabulary.md, specs/**/*.allium}
  | write_scope ≔ owned_artifacts
  | ¬ modify(specs/**/*.allium)
  | ¬ modify(implementation)
  | ¬ modify(upstream/)
  | ¬ delete(architecture.md)
  | ¬ delete(specs/)

λ gybis-arch-weed_regression_contract(x).
  invariant: architecture.md ∃ ∧ specs/ ∃ throughout
  | invariant: zero_divergences = true at COMPLETE, or COMPLETE_WITH_HANDOFFS records unresolved spec-owned work
  | invariant: gybis-allium-gate = true at completion
  | invariant: vsm_coherence = true at completion
  | invariant: all_modifications ⊆ {architecture.md}

λ gybis-arch-weed_deliver(x).
  report: {divergences_found, resolutions_applied, deferred}
  | handoff: each(resolve_mode = spec) → {
      owner_skill: /gybis-spec-tend, artifact: exact_spec_path, reason: divergence,
      required_operation: modify, blocking: unresolved, approval_required: true
    }
  | return(outcome = handoffs ∃ ? COMPLETE_WITH_HANDOFFS : COMPLETE_NO_WRITE)
