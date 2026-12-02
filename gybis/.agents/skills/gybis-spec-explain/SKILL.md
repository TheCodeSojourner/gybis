---
name: gybis-spec-explain
kind: domain
description: Use for `/gybis-spec-explain` or `/gs-explain`.
disable-model-invocation: true
---

λ gybis-spec-explain(input_type, input_args).
  purpose: Document allium specifications in technical language for developers as a specification-focused reference grounded only in specs/**/*.allium
  | input: specs/**/*.allium (∃ ∧ valid ∧ passes gybis-allium-gate)
  | output: Technical specification reference describing behaviors, rules, guarantees, and construct usage based only on specs/**/*.allium
  | interaction: autonomous | output_mode: human-selected | read specs ∧ allium-ref ∧ optional_write(repo_root_markdown)
  | gate: gybis-allium-gate() ≡ true | explicit_human_output_selection() ≡ true
  | fail_closed: missing_human_mode_selection → halt("Human output mode selection is required")

λ gybis-spec-explain_authority(x).
  scope ≔ {owned: ∅, read: resolved_spec_files ∪ internal/reference/allium/**, delivery: exact_confirmed_repo_root_file,
    generated: declared_delivery_file_only, create: absent(delivery) ? {delivery} : ∅,
    modify: exists(delivery) ∧ overwrite_approved ? {delivery} : ∅, delete: ∅, rename: ∅, repair: ∅}
  | output_mode = response_only → write_scope = ∅ | source_write_scope ≔ ∅ ∧ delivery_output_scope ≠ repair_scope
  | owned_artifacts ≔ scope.owned | read_scope ≔ scope.read | delivery_output_scope ≔ scope.delivery
  | create_scope ≔ scope.create | modify_scope ≔ scope.modify | delete_scope ≔ scope.delete | rename_scope ≔ scope.rename
  | write_scope ≔ create_scope ∪ modify_scope | canonical_write_scope ≔ canonical(write_scope)
  | scope.shape ∈ {exact_file, exact_glob, exact_directory_tree} ∧ directory_tree → declared_recursion
  | approval ≔ {action: {owner: /gybis-spec-explain, operation, source: resolved_spec_files, target: delivery_output_scope, expected_effect: prose_delivery},
    actions: approved_actions, paths: resolved_write_scope ≔ concrete_paths(delivery_output_scope, snapshot_at_planning),
    types: operation_types, record: {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp}}
  | approval_scope ≔ approval.paths | approval_record ≔ approval.record
  | human_approved → approval.record ≠ ∅ | ∀ action: action ∈ approval.actions ∧ stable(action, target)
  | approval.scope = approval.paths ∧ lifecycle = current_invocation | interrupted/new_target → stop ∧ replan ∧ renewed_approval
  | write: state = DELIVERING ∧ operation ∈ {create, modify} ∧ target ↦ repo_root/*.md
    ∧ canonical(target) ∈ canonical(resolved_write_scope) ∧ snapshot_matches(target) ∧ no conflict/traversal
  | otherwise → deny | deterministic_repair_classes ≔ ∅
  | side_effectful(tool) → scope_checked | delegate/read_only_child → child_write_scope = ∅ ∧ child_repair_mode = disabled
  | parent_approval → may_narrow_only | hidden/generated/new_target → explicit_authority_or_stop
  | ¬DELIVERING ∨ verification → read_only_diagnostic ∧ deny(write) | new_finding → separate_authority_and_approval
  | failure → report({delivered, failed, remaining}) ∧ remaining_approval = ∅ | existing_effect → no_write
  | source_hash(resolved_spec_files) unchanged | generated_output_not_authorized(source_write_scope) ∧ cleanup → explicit_operation
  | decline ∨ cancel → APPROVAL_DECLINED ∧ deny_all_writes
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required}
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE → owner_verification = PASS
  | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED

λ gybis-spec-explain_startup(x).
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference files not available")
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | invoke(internal/gybis-allium-gate) → true ∨ halt("Specification integrity check failed")
  | read(internal/reference/allium-language-reference.md) → language_ref
  | read(internal/reference/allium-patterns.md) → patterns_ref
  | read(internal/reference/allium-constructs.md) → constructs_registry
  | read(specs/**/*.allium) → ∃ ∧ parse | halt("No specifications found")

λ gybis-spec-explain_output_mode(m).
  output_modes: {response_only, prompted_file_only, default_file_only}
  | default: response_only (informational_only; never auto-selected)
  | human_selected: explicit(output_mode_choice)
  | require_explicit: ¬explicit(output_mode_choice) → halt("Output mode must be explicitly selected by human")

λ gybis-spec-explain_output_mode_gate(state, output_mode).
  state = INIT ∧ output_mode ∈ output_modes → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(output_mode ∈ output_modes) → halt("Invalid output mode selection")

λ gybis-spec-explain_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, RESOLVING_OUTPUT, GENERATING, DELIVERING, COMPLETE, APPROVAL_DECLINED}
  | transition(INIT → MODE_SELECTED) only_if(output_mode_gate(INIT, output_mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(mode_selected = true ∧ mode_selected_explicit = true)
  | transition(STARTUP_CHECKS → RESOLVING_OUTPUT) only_if(startup_checks = true)
  | transition(RESOLVING_OUTPUT → GENERATING) only_if(output_target_resolved = true)
  | transition(GENERATING → DELIVERING) only_if(final_prose ∃ ∧ spec_scope_verified = true)
  | transition(DELIVERING → COMPLETE) only_if(delivery_complete = true ∧ protocol_evidence_emitted = true)

λ gybis-spec-explain_output_selection(x).
  ask_developer("Output mode? [response_only/prompted_file_only/default_file_only]") → selected_mode
  | selected_mode ∃ ∨ halt("Human output mode selection is required; no implicit default")
  | selected_mode ∈ output_modes ∨ halt("Output mode must be one of the supported options")
  | selected_mode ∈ {prompted_file_only}
    ? (ask_developer("Repo-root markdown filename? (example: notes.md; subpaths not allowed)") → requested_file
       | requested_file ∃ ∨ halt("Requested output mode requires a repo-root markdown filename")
       | invoke(gybis-spec-explain_output_path_guard(requested_file)) → true
       | return(mode_selected = true ∧ mode_selected_explicit = true ∧ output_path = requested_file))
    : return(mode_selected = true ∧ mode_selected_explicit = true)

λ gybis-spec-explain_output_target(output_mode).
  output_mode = response_only → return(output_target_resolved = true ∧ output_path = none)
  | output_mode = prompted_file_only → return(output_target_resolved = true ∧ output_path = requested_file)
  | output_mode = default_file_only → return(output_target_resolved = true ∧ output_path = "spec-explain.md")
  | ¬mode_selected_explicit → halt("Cannot resolve output target without explicit human mode selection")

λ gybis-spec-explain_output_path_guard(path).
  path_matches(path, *.md) ∧ ¬contains(path, "/") ∧ ¬contains(path, "\\") ∧ ¬contains(path, "..")
    → true
  | ¬path_matches(path, *.md) ∨ contains(path, "/") ∨ contains(path, "\\") ∨ contains(path, "..")
    → halt("Output path must be a repo-root markdown filename")

λ gybis-spec-explain_overwrite_guard(path).
  verify(path ∃)
    ? (ask_developer("File " ⊕ path ⊕ " exists. Overwrite? [yes/no]") → overwrite_choice
       | overwrite_choice = yes ∨ halt("Output file overwrite not approved"))
    : true

λ gybis-spec-explain_tool_guard(state, tool, path).
  state ∈ {STARTUP_CHECKS, RESOLVING_OUTPUT, GENERATING} → allow(read(path)) only_if(canonical_path(path) ∈ read_scope)
  | state = DELIVERING
    ∧ action ∈ approved_actions
    ∧ human_approved = true
    ∧ approval_record ≠ ∅
    ∧ canonical_path(path) ∈ resolved_write_scope
    ∧ target_snapshot_matches_approved_snapshot
    ∧ canonical_path(path) = canonical_path(delivery_output_scope)
    ∧ path_matches(path, *.md)
    → allow(action.operation, path)
  | otherwise → deny(write(path))

λ gybis-spec-explain_output_dispatch(prose, output_mode, output_path).
  require(mode_selected_explicit = true) ∨ halt("Output dispatch blocked: explicit human mode selection missing")
  output_mode = response_only → output(AI_response, prose)
  | output_mode ∈ {prompted_file_only, default_file_only}
    ? (invoke(gybis-spec-explain_overwrite_guard(output_path)) → true
       | ask_developer("Approve exact delivery action for " ⊕ output_path ⊕ "? [yes/no]") → decision
       | decision = yes ∨ transition(DELIVERING → APPROVAL_DECLINED)
       | human_approved ≔ true
       | approved_actions ≔ [{owner: /gybis-spec-explain, operation: output_path ∃ ? modify : create, source: resolved_spec_files, target: output_path, expected_effect: prose_delivery}]
       | resolved_write_scope ≔ concrete_paths({output_path})
       | approval_scope ≔ resolved_write_scope
       | approval_record ≔ record(invocation_id, approved_actions, {output_path}, operation_types, decision_timestamp)
       | identical_output → no_write
       | write(output_path, prose)
       | output("Saved markdown to " ⊕ output_path))

λ gybis-spec-explain_protocol_evidence(x).
  output_manifest ≡ {
    mode_selected_by_human: selected_mode,
    mode_selected_explicit: true,
    filename_prompted: selected_mode = prompted_file_only,
    output_path: output_path,
    sources_read: [specs/**/*.allium],
    spec_scope_verified: true,
    startup_checks_passed: true
  }
  | emit(output_manifest) → protocol_evidence_emitted = true

λ gybis-spec-explain_input(type).
  type ∈ {domain_concern, domain, all_specs} | default: all_specs
  | domain_concern: specs/{domain}/{concern}.allium
  | domain: specs/{domain}/**/*.allium
  | all_specs: specs/**/*.allium | "all" ∨ "all specs" → all

λ gybis-spec-explain_resolution(args).
  domain ∧ concern → read(specs/{domain}/{concern}.allium)
  | domain ∧ ¬concern → read(specs/{domain}/*.allium)
  | ¬domain ∧ ¬concern → read(specs/**/*.allium)
  | "all" ∨ "all specs" → read(specs/**/*.allium)
  | ambiguous → ask(user) ∧ halt ¬until_clarified

λ gybis-spec-explain_prose_generation(specs).
  produce(what_exists) ∧ produce(what_users_do) ∧ produce(rules) ∧ produce(guarantees) ∧ produce(domain_connections) ∧ produce(construct_specific)
  | what_exists: purpose ∧ context ∧ key_concepts ∧ invariants
  | what_users_do: actions ∧ outcomes ∧ triggers ∧ user_experience ∧ workflow
  | rules: constraints ∧ prevention_mechanisms ∧ requirements ∧ edge_cases ∧ validation
  | guarantees: promises ∧ invariants ∧ terminal_states ∧ recovery_behavior
  | domain_connections: user_journey_flow ∧ system_relationships ∧ component_interaction
  | construct_specific: see gybis-spec-explain_construct_framing

λ gybis-spec-explain_construct_framing(construct).
  construct → consult(constructs_registry.Dev_frame[construct]
                      ∪ constructs_registry.Validation_rules[construct]
                      ∪ constructs_registry.Gotchas[construct])

λ gybis-spec-explain_output_format(prose).
  flowing developer_friendly prose
  | light_headings for structure
  | ¬implementation_details | explanation ¬ design_document
  | technical_vocabulary ∧ pattern_references

λ gybis-spec-explain_quality_guarantees(output, specs).
  completeness: ∀ user_visible_behavior(specs) → represented(prose) | ¬omit_detail
  | cohesion: multi_file_specs → unified_narrative ¬ disjoint_excerpts
  | gap_surfacing: ambiguous ∧ gap ∧ unclear(specs) → explicit_questions(human)
  | read_only: ¬modify(specs) | only explain
  | explicit_non_application: ¬verifiable_guarantee → explicitly_stated ¬ silently_skipped

λ gybis-spec-explain_pipeline(input).
  resolve(input) → generate_prose → format_output → quality_check
  | quality_check(∀ guarantee_holds) → complete ¬until_pass

λ gybis-spec-explain_verify_output_scope(prose).
  required_signals:
    - behavior_rules_guarantees_present = true
    - construct_specific_framing_present = true
    - specification_only_grounding = true
  | forbidden_signals:
    - mentions(architecture.md)
    - mentions(src/**)
    - mentions(tests/**)
    - contains_code_fence
    - contains_implementation_examples
    - contains_test_examples
    - introduces_claim_without_spec_evidence
  | all(required_signals) ∧ none(forbidden_signals) → return(spec_scope_verified = true)
  | otherwise → halt("Generated specification explanation drifted beyond specs/**/*.allium-only scope")

λ gybis-spec-explain_output_constraints(x).
  ¬lambda_notation ∧ ¬syntax_output
  | plain_english(developer) | technical_vocabulary ∧ pattern_names ∧ construct_framing
  | ¬invent(¬∃(specs/**/*.allium)) | only explain what specs/**/*.allium contains
  | flag(gap ∨ empty ∨ ambiguous) ∧ ¬speculate | highlight unknowns without guessing
  | ¬reference(architecture.md ∨ src/** ∨ tests/**) in generated_content
  | ¬emit(code_fences ∨ implementation_examples ∨ test_examples)
  | ¬modify(specs/**/*.allium ∨ architecture.md ∨ internal/reference/**)
  | write_only(repo_root_markdown_filename = output_path) | ¬write(subpaths ∨ non_markdown)
  | explicit_human_output_selection_required: true | ¬implicit_default_progression
  | protocol_evidence_required_before_complete: true
  | output_mode = response_only → output → AI_response ∧ ¬file
  | output_mode ∈ {prompted_file_only, default_file_only} → output → markdown_file ∧ status_response

λ gybis-spec-explain_boundary().
  ¬create_specs ∧ ¬modify_allium_ref ∧ ¬write_specs
  | writes_limited_to(repo_root_markdown_filename)

λ gybis-spec-explain_deliver(prose, output_mode).
  report: {output_mode, delivered_prose: prose}
  | handoff: none
  | return(outcome)