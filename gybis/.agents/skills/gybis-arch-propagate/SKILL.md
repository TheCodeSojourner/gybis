---
name: gybis-arch-propagate
kind: domain
description: Use for `/gybis-arch-propagate` or `/ga-propagate`.
disable-model-invocation: true
---

λ gybis-arch-propagate(x).
  purpose: Bootstrap explicitly approved new Allium specifications from VSM architecture
  | input: architecture.md ∃, specs/**/*.allium ¬∃
  | output: exactly approved new specs/**/*.allium files created and valid
  | report_contract: source snapshot, target snapshot, owner VerificationReport, and ownership transfer
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: autonomous_after_exact_plan_approval
  | gate: architecture.md ∃ ∧ specs/**/*.allium ¬∃

λ gybis-arch-propagate_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | preload: [internal/gybis-allium-analyse, internal/gybis-allium-check, internal/gybis-allium-gate]
  | verify(architecture.md ∃) ∨ halt("architecture.md not found")
  | verify(specs/**/*.allium ¬∃) ∨ halt("specs/**/*.allium already exist")
  | if(vocabulary.md ∃): preload(vocabulary.md) → vocab_terms ∧ vocab_loaded = true
  | if(requirements/ ∃): preload(requirements/) → req_content ∧ req_loaded = true
  | req_loaded = true ∧ binding_requirements_present(req_content) = true
      ? verify(vocabulary_mapping(req_content, vocab_terms)) → req_vocab_mapping_valid
      : req_vocab_mapping_valid ≔ true
  | transition(INIT → STARTUP_CHECKS)

λ gybis-arch-propagate_mode(m).
  m ∈ {autonomous}
  | default: autonomous
  | mode_autonomous: after one exact target/action approval, AI executes without further intervention

λ gybis-arch-propagate_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {autonomous} → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {autonomous}) → halt("Invalid mode selection")

λ gybis-arch-propagate_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, READING_ARCH, TRANSLATING, WRITING_SPECS, VERIFYING, COMPLETE, APPROVAL_DECLINED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → READING_ARCH) only_if(startup_checks = true)
  | transition(READING_ARCH → TRANSLATING) only_if(architecture ∃)
  | transition(TRANSLATING → WRITING_SPECS) only_if(spec_directives ∃)
  | transition(WRITING_SPECS → VERIFYING) only_if(specs_written = true)
  | transition(WRITING_SPECS → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(VERIFYING → COMPLETE) only_if(gybis-allium-gate = true)

λ gybis-arch-propagate_tool_guard(state, tool, path).
  state = READING_ARCH ∨ state = TRANSLATING
    → allow(read(path)) only_if(canonical_path(path) ∈ read_scope)
  | state = VERIFYING
    → allow(read(path)) only_if(canonical_path(path) ∈ read_scope) ∧ deny(write(path))
  | state = WRITING_SPECS
    ∧ human_approved = true
    ∧ approval_record ≠ ∅
    ∧ canonical_path(path) ∈ resolved_create_scope
    ∧ canonical_path(path) ∈ approval_scope
    ∧ path_matches(path, specs/**/*.allium)
    ∧ approved_action(operation = create, target = path) ∈ approved_actions
    ∧ target_absent_at_approved_snapshot
    ∧ target_snapshot_matches_approved_snapshot
    ∧ source_scope_snapshot_matches_approved_snapshot
    ∧ approval_record.source_snapshot = source_snapshot_at_planning
    ∧ approval_record.source_snapshot = hash(read_only_source_scope)
    → allow(read(path)) ∧ allow(create(path))
  | otherwise → deny(write(path))

λ gybis-arch-propagate_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-arch-propagate_read_architecture(x).
  read(architecture.md) → content ≔ content
  | parse(content.{S5, S4, S3, S2, S1}) → vsm_layers
  | parse(content.S1.paradigm_preference) → orientation_or_unknown
  | ∀ layer ∈ vsm_layers: extract(layer, content) → principles(layer)
  | return(architecture = {vsm_layers, principles, orientation_or_unknown})

λ gybis-arch-propagate_orientation_output(architecture).
  report_orientation: architecture.orientation_or_unknown ∈ {FP, OOP} ∨ unknown("missing S1.paradigm_preference")
  | language_guidance:
    - OOP: C++ (classes/RAII), C# (classes/interfaces/DI), Clojure (protocols/records + Java interop boundary)
    - FP: C++ (immutable values + composition), C# (records + pure functions/LINQ), Clojure (immutable maps + pure functions/transducers)
  | gaps: missing(programming_language_version ∨ paradigm_preference) → explicit_gap_report
  | orthogonality: error_model_style is a separate axis from FP/OOP orientation

λ gybis-arch-propagate_translate_to_specs(architecture, vocab_loaded, vocab_terms, req_loaded, req_content).
  | input_evidence: req_loaded = true → read(requirements/) → requirements_model
  | input_evidence: vocabulary_model ≔ vocab_terms if vocab_loaded = true else ∅
  | source_check: read(requirements/) if present
  | source_check: retain only architecture constraints that affect interfaces, structure, implementation, or enforceable engineering constraints
  | source_check: discard requirement restatement as duplicate behavior
  | source_check: every retained directive has one canonical vocabulary mapping or an explicit architecture-only term mapping
  ∀ layer ∈ architecture.vsm_layers:
    ∀ principle ∈ architecture.principles(layer):
      normalized_principle ≔ principle
      | if(vocab_loaded = true):
        ∀ term ∈ principle.terms:
          canonical ≔ find_canonical_form(term, vocab_terms) ∨ term
          | replace_in_principle(term, canonical) → normalized_principle
      | synthesize(spec_directive(normalized_principle, layer)) → directive
      | annotate_with_vocabulary_mapping(directive, vocab_terms) if(vocab_loaded = true)
      | collect(directive) → spec_directives
  | return(spec_directives)

λ gybis-arch-propagate_write_specs(spec_directives).
  organize(spec_directives) → grouped_by_aspect
  | proposed_targets ≔ {specs/ ⊕ aspect ⊕ .allium | aspect ∈ grouped_by_aspect}
  | resolved_create_scope ≔ concrete_paths(proposed_targets, snapshot_at_planning)
  | source_snapshot_at_planning ≔ hash(read_only_source_scope)
  | proposed_actions ≔ {{owner: /gybis-arch-propagate, operation: create, source: architecture.md, target: path, expected_effect: valid_allium_bootstrap} | path ∈ resolved_create_scope}
  | ask_human("Approve only these new specification create actions for this invocation? " ⊕ proposed_actions ⊕ " (yes/no)") → approval
  | approval = no
      → human_declined ≔ true
      ∧ outcome ≔ APPROVAL_DECLINED
      ∧ approved_actions ≔ ∅
      ∧ approval_record ≔ ∅
      ∧ transition(WRITING_SPECS → APPROVAL_DECLINED)
      ∧ deny_all_writes
  | approval = yes → human_approved ≔ true
  | approval = yes → approved_actions ≔ proposed_actions
  | approval = yes → approval_scope ≔ resolved_create_scope
  | approval = yes → approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_create_scope, operation_types: {create}, source_snapshot: source_snapshot_at_planning, decision_timestamp}
  | ∀ aspect ∈ grouped_by_aspect:
    synthesize(allium_file(aspect)) → spec_file
    | target ≔ specs/ ⊕ aspect ⊕ .allium
    | approval = yes → verify(target ∈ resolved_create_scope ∧ target ¬∃) ∨ halt("Target changed or is outside approved create scope")
    | approval = yes → write(target, spec_file) → create
  | return(specs_written = true)

λ gybis-arch-propagate_verify_specs(x).
  verification_mode ≔ read_only_diagnostic
  | repair_mode ≔ disabled
  invoke(/gybis-spec-check, verification_mode = read_only_diagnostic, repair_mode = disabled) → owner_verification
  | invoke(internal/gybis-allium-check(all_specs)) → result_check ≔ result
  | invoke(internal/gybis-allium-analyse(specs/)) → result_analyse ≔ result
  | invoke(internal/gybis-allium-gate(specs/)) → result_gate ≔ result
  | result_check = zero_errors ∧ result_analyse = zero_issues ∧ result_gate = true ∧ owner_verification = PASS
    → return(verification = true)
  | ¬(result_check = zero_errors ∧ result_analyse = zero_issues ∧ result_gate = true ∧ owner_verification = PASS)
    → return(verification = false)

λ gybis-arch-propagate_core_op(x).
  transition(READING_ARCH → TRANSLATING)
  | invoke(gybis-arch-propagate_read_architecture) → architecture
  | invoke(gybis-arch-propagate_translate_to_specs(architecture, vocab_loaded, vocab_terms, req_loaded, req_content)) → spec_directives
  | transition(TRANSLATING → WRITING_SPECS)
  | invoke(gybis-arch-propagate_write_specs(spec_directives)) → specs_written
  | transition(WRITING_SPECS → VERIFYING)
  | invoke(gybis-arch-propagate_verify_specs) → verification
  | include(orientation_output from architecture)
  | verification = true
    ? transition(VERIFYING → COMPLETE)
    : (outcome ≔ BLOCKED
       ∧ report(applied_actions, failed_action = verification, remaining_actions = ∅)
       ∧ handoff({owner_skill: /gybis-spec-tend, artifact: exact_created_specs, reason: bootstrap_verification_failed, required_operation: modify, blocking: true, approval_required: true})
       ∧ halt("Bootstrap verification failed; existing generated specs require separate owner approval"))
  | on_loop_back: loop_count ≔ loop_count ⊕ 1

λ gybis-arch-propagate_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-arch-propagate_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | specs_written ≔ card(specs_written)
  | errors_remaining ≔ card(remaining_errors)
  | report("Pass " ⊕ pass_num ⊕ ": specs_written=" ⊕ specs_written ⊕ " errors_remaining=" ⊕ errors_remaining)

λ gybis-arch-propagate_local_ownership_hardening(x).
  [01,08,10] authority={read=exact_resolved_read_scope,create={approved_new_specs/**/*.allium},modify=∅,delete=∅,rename=∅}∧undeclared_operation→deny
  | bootstrap=/gybis-arch-propagate create_only∧target_absent∧target=each_exact_approved_new_spec∧after_owner=/gybis-spec-tend∨/gybis-spec-check; existing→halt_or_handoff∧append≠bootstrap∧repairs=∅∧other_or_meaning_change→approval_or_handoff
  | [02–04,09,16–17,21] exact_action={owner,operation,source,target,expected_effect}∧approval_scope=resolved_scope=concrete_paths(snapshot_at_planning)∧new_path→match(create_pattern)∧create_target_absent_at_start
  | ∧record={invocation_id,approved_actions,resolved_paths,operation_types,source_snapshot,decision_timestamp}∧human_approved⇒record≠∅
  | ∧lifecycle=current_invocation∧pre_write_snapshot_matches∧source_scope_snapshot_matches_approved_snapshot∧record.source_snapshot=source_snapshot_at_planning=hash(read_only_source_scope)
  | ∧changed(action,target,snapshot)∨interrupted∨discovered_target⇒invalidate∧stop∧replan; parent may_only_narrow; child accepts matching_actions_only
  | [05–06,14,19] VERIFYING⇒read_only_diagnostic∧deny(write)∧repair_mode=disabled∧read_only_delegate.write_scope=∅∧verification_write→forbidden
  | ∧failure→owner_correction∧new_correction→separate_authority_and_approval∧COMPLETE⇐PASS; {UNAVAILABLE,MALFORMED}→COMPLETE_WITH_HANDOFFS∨BLOCKED
  | [07,22,25] terminal∈{COMPLETE,COMPLETE_NO_WRITE,COMPLETE_WITH_HANDOFFS,APPROVAL_DECLINED,BLOCKED,HALTED}∧deduplicated_handoff={owner_skill,artifact,reason,required_operation,blocking,approval_required}
  | ∧COMPLETE_WITH_HANDOFFS lists_handoff∧COMPLETE⇒no_undisclosed_owner_work∧declined∨cancelled⇒APPROVAL_DECLINED∧deny_all_writes∧report(applied,pending_unauthorized)
  | [11–13,23] canonical_path(approved_new_specs/**/*.allium)∈canonical_write_scope∧¬escape∧entry∈{exact_file,exact_glob,exact_directory_tree}∧tree⇒recursion_policy∧hidden_or_generated⇒explicit_authority
  | ∧conflict→deny_write∧narrower_rule∧artifact_owner win; [12] side_effectful_tool⇒scope_checked∧shell_effects_resolved∧delegate_authority_valid∧read_only_label≠evidence
  | [15,20] failure⇒report(applied,failed,remaining)∧reverify(applied_targets)∧remaining_approval=∅∧effect_satisfied→no_write∧no_repeated_semantic_effect∧duplicate_marker→violation
  | [18,24,26] generated_scope=declared_command_output∧not_authorized_by_source∧cleanup⇒explicit_operation∧hash(read_only_source_scope) unchanged∨violation∧delivery_output_scope=∅≠repair_scope

λ gybis-arch-propagate_boundaries().
  source_scope ≔ {"architecture.md"}
  | input_scope ≔ {architecture.md, requirements/, vocabulary.md}
  | read_only_source_scope ≔ input_scope
  | target_scope ≔ approved_new_specs_resolved
  | approval_scope ≔ target_scope
  | source_write_scope ≔ ∅
  | unapproved_target ≔ unchanged
  | owned_artifacts ≔ target_scope
  | ¬ modify(architecture.md)
  | ¬ modify(existing_specs)
  | ¬ modify(vocabulary.md ∨ requirements/)
  | ¬ modify(implementation)
  | ¬ modify(upstream/)
  | ¬ delete(specs/)

λ gybis-arch-propagate_regression_contract(x).
  invariant: architecture.md ∃ ∧ ¬modify throughout
  | invariant: source_scope_after = source_scope_snapshot
  | invariant: every created path ∈ approved_new_specs_resolved
  | invariant: no existing spec path is rewritten
  | invariant: specs/**/*.allium ∃ ∧ valid at completion
  | invariant: zero_errors ∧ zero_issues ∧ gybis-allium-gate = true at completion

λ gybis-arch-propagate_deliver(x).
  report: {specs_created, allium_gate_status}
  | handoff: {owner_skill: /gybis-spec-check, artifact: exact_created_specs, reason: verify_bootstrap, required_operation: read_only_diagnostic, blocking: true_until_PASS, approval_required: false}
  | parent = /gybis-weed → actual_terminal_outcome ≔ outcome if terminal; otherwise state if terminal; otherwise BLOCKED
      ∧ actual_handoffs ≔ all_handoffs_recorded_or_emitted_in_this_invocation
  | parent = /gybis-weed → return({outcome: actual_terminal_outcome, changes_applied: paths_written_in_this_invocation, handoffs: actual_handoffs})
  | return(outcome = owner_verification = PASS ? COMPLETE : COMPLETE_WITH_HANDOFFS)
