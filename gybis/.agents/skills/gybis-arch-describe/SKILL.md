---
name: gybis-arch-describe
kind: domain
description: Use for `/gybis-arch-describe` or `/ga-describe`.
disable-model-invocation: true
---

λ gybis-arch-describe(x).
  purpose: Document VSM architecture layers in plain English for product managers as an architecture-focused reference grounded only in architecture.md
  | input: architecture.md (∃ ∧ complete)
  | output: Plain English architecture reference describing VSM S5-S1 layers and their relationships based only on architecture.md
  | interaction: autonomous | output_mode: human-selected | read architecture.md ∧ vsm-guide.md ∧ optional_write(repo_root_markdown)
  | gate: architecture.md ≡ ∃ ∧ complete | explicit_human_output_selection() ≡ true
  | fail_closed: missing_human_mode_selection → halt("Human output mode selection is required")

λ gybis-arch-describe_startup(x).
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference files not available")
  | read(architecture.md) → content ∧ parse(content.{S5, S4, S3, S2, S1}) → vsm_layers
  | parse(content.S1.paradigm_preference) → orientation_or_unknown
  | read(internal/reference/vsm-guide.md) → ∃ | halt("VSM reference unavailable")

λ gybis-arch-describe_output_mode(m).
  output_modes: {response_only, prompted_file_only, default_file_only}
  | default: response_only (informational_only; never auto-selected)
  | human_selected: explicit(output_mode_choice)
  | require_explicit: ¬explicit(output_mode_choice) → halt("Output mode must be explicitly selected by human")

λ gybis-arch-describe_output_mode_gate(state, output_mode).
  state = INIT ∧ output_mode ∈ output_modes → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(output_mode ∈ output_modes) → halt("Invalid output mode selection")

λ gybis-arch-describe_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, RESOLVING_OUTPUT, GENERATING, DELIVERING, COMPLETE, APPROVAL_DECLINED}
  | transition(INIT → MODE_SELECTED) only_if(output_mode_gate(INIT, output_mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(mode_selected = true ∧ mode_selected_explicit = true)
  | transition(STARTUP_CHECKS → RESOLVING_OUTPUT) only_if(startup_checks = true)
  | transition(RESOLVING_OUTPUT → GENERATING) only_if(output_target_resolved = true)
  | transition(GENERATING → DELIVERING) only_if(final_prose ∃ ∧ architecture_scope_verified = true)
  | transition(DELIVERING → COMPLETE) only_if(delivery_complete = true ∧ protocol_evidence_emitted = true)
  | transition(RESOLVING_OUTPUT → APPROVAL_DECLINED) only_if(human_declined = true)
  | transition(DELIVERING → APPROVAL_DECLINED) only_if(human_declined = true)

λ gybis-arch-describe_output_selection(x).
  ask_developer("Output mode? [response_only/prompted_file_only/default_file_only]") → selected_mode
  | selected_mode ∃ ∨ halt("Human output mode selection is required; no implicit default")
  | selected_mode ∈ output_modes ∨ halt("Output mode must be one of the supported options")
  | selected_mode ∈ {prompted_file_only}
    ? (ask_developer("Repo-root markdown filename? (example: notes.md; subpaths not allowed)") → requested_file
       | requested_file ∃ ∨ halt("Requested output mode requires a repo-root markdown filename")
       | invoke(gybis-arch-describe_output_path_guard(requested_file)) → true
       | return(mode_selected = true ∧ mode_selected_explicit = true ∧ output_path = requested_file))
    : return(mode_selected = true ∧ mode_selected_explicit = true)

λ gybis-arch-describe_output_target(output_mode).
  output_mode = response_only → return(output_target_resolved = true ∧ output_path = none)
  | output_mode = prompted_file_only → return(output_target_resolved = true ∧ output_path = requested_file)
  | output_mode = default_file_only
      → (ask_developer("Confirm exact repo-root delivery file arch-describe.md? (yes/no)") → confirmation
         | confirmation = no → human_declined ≔ true ∧ outcome ≔ APPROVAL_DECLINED ∧ deny_all_writes
         | confirmation = yes → return(output_target_resolved = true ∧ output_path = "arch-describe.md"))
  | ¬mode_selected_explicit → halt("Cannot resolve output target without explicit human mode selection")

λ gybis-arch-describe_output_path_guard(path).
  path_matches(path, *.md) ∧ ¬contains(path, "/") ∧ ¬contains(path, "\\") ∧ ¬contains(path, "..")
    → true
  | ¬path_matches(path, *.md) ∨ contains(path, "/") ∨ contains(path, "\\") ∨ contains(path, "..")
    → halt("Output path must be a repo-root markdown filename")

λ gybis-arch-describe_overwrite_guard(path).
  verify(path ∃)
    ? (operation ≔ modify
       | ask_developer("Approve exact modify action for delivery file " ⊕ path ⊕ " in this invocation? [yes/no]") → overwrite_choice
       | overwrite_choice = no → human_declined ≔ true ∧ outcome ≔ APPROVAL_DECLINED ∧ deny_all_writes)
    : (operation ≔ create ∧ approval_record_pending = {target: path, operation: create})

λ gybis-arch-describe_tool_guard(state, tool, path).
  state ∈ {STARTUP_CHECKS, RESOLVING_OUTPUT, GENERATING} → allow(read(path)) only_if(canonical_path(path) ∈ read_scope)
  | state = DELIVERING
    → allow(read(path)) ∧ allow(delivery_write(path)) only_if(
        path = output_path
        ∧ path_matches(path, *.md)
        ∧ canonical_path(path) = repo_root(path)
        ∧ approved_action(operation ∈ {create, modify}, target = path) ∈ approved_actions
        ∧ target_snapshot_matches_approved_snapshot
      )
  | otherwise → deny(write(path))

λ gybis-arch-describe_output_dispatch(prose, output_mode, output_path).
  require(mode_selected_explicit = true) ∨ halt("Output dispatch blocked: explicit human mode selection missing")
  output_mode = response_only → output(AI_response, prose)
  | output_mode ∈ {prompted_file_only, default_file_only}
    ? (invoke(gybis-arch-describe_overwrite_guard(output_path)) → true
       | human_declined = true → outcome = APPROVAL_DECLINED ∧ transition(DELIVERING → APPROVAL_DECLINED)
       | human_declined ≠ true → ask_developer("Approve exact " ⊕ operation ⊕ " of confirmed delivery output " ⊕ output_path ⊕ " for this invocation? (yes/no)") → delivery_approval
       | delivery_approval = no
           → human_declined ≔ true
           ∧ outcome ≔ APPROVAL_DECLINED
           ∧ approval_record ≔ ∅
           ∧ transition(DELIVERING → APPROVAL_DECLINED)
           ∧ deny_all_writes
       | delivery_approval = yes → approved_action ≔ {owner: /gybis-arch-describe, operation, source: stdout_projection, target: output_path, expected_effect: architecture_description}
       | delivery_approval = yes → approval_record ≔ {invocation_id, approved_actions: {approved_action}, resolved_paths: {output_path}, operation_types: {operation}, decision_timestamp}
       | delivery_approval = yes → write(output_path, prose)
       | delivery_approval = yes → output("Saved markdown to " ⊕ output_path))

λ gybis-arch-describe_protocol_evidence(x).
  output_manifest ≡ {
    mode_selected_by_human: selected_mode,
    mode_selected_explicit: true,
    filename_prompted: selected_mode = prompted_file_only,
    output_path: output_path,
    sources_read: [architecture.md],
    architecture_scope_verified: true,
    startup_checks_passed: true
  }
  | emit(output_manifest) → protocol_evidence_emitted = true

λ gybis-arch-describe_orientation_output(x).
  report_orientation: selected_orientation ∈ {FP, OOP} ∨ unknown("missing S1.paradigm_preference")
  | orientation_summary: describe_only_if_present_in_architecture
  | gaps: missing(programming_language_version ∨ paradigm_preference) → explicit_gap_report
  | orthogonality: error_model_style is a separate axis from FP/OOP orientation

λ gybis-arch-describe_prerequisites(x).
  gate(architecture.md) → ∃ ∧ complete
  | ¬∃ → halt("No architecture.md found. Use /gybis-arch-distill first.")
  | ¬complete → flag("architecture.md appears incomplete. Gaps will be noted in output.")

λ gybis-arch-describe_five_layer(x).
  vertical_slice(S5 ∨ S4 ∨ S3 ∨ S2 ∨ S1)
  | each_layer: document(lambda_expr ∧ plain_english_translation)

λ gybis-arch-describe_S5_identity(x).
  label: "System Identity, Values & Policy"
  | content: non_negotiable_principles ∧ moral_compass ∧ structural_compass ∧ policy_with_rationale
  | business_translation: vision ∧ core_values ∧ non_negotiables ∧ ground_rules
  | constraint: ∀decision ∈ architecture → align(S5_principles ∧ S5_policy) ∨ incompatible

λ gybis-arch-describe_S4_intelligence(x).
  label: "Adaptability & Growth"
  | content: anticipated_change ∧ pattern_of_change ∧ extension_point ∧ learning_mechanism
  | business_translation: innovation_opportunities ∧ growth_pathways ∧ evolution_readiness
  | status: open ∧ extensible | ¬frozen

λ gybis-arch-describe_S3_control(x).
  label: "Enforcement & Resource Control"
  | content: enforcement_mechanisms ∧ resource_limits ∧ quality_gate ∧ recovery_controls
  | business_translation: how_S5_ground_rules_become_guardrails ∧ accountability
  | trigger: condition → action

λ gybis-arch-describe_S2_coordination(x).
  label: "Team Collaboration & Handoffs"
  | content: cross_subsystem_interaction ∧ component_identification ∧ protocol_definition ∧ data_flow
  | business_translation: how_parts_work_together ∧ communication_patterns ∧ integration_points
  | consistency: shared_state → well_defined_protocol

λ gybis-arch-describe_S1_operations(x).
  label: "Day-to-Day Work & Tools"
  | content: practical_running ∧ deployment_reality ∧ documented_technology ∧ operation_recipe
  | business_translation: what_we_use ∧ how_we_build ∧ how_we_deploy ∧ how_we_maintain
  | foundation: build ∧ test ∧ deploy

λ gybis-arch-describe_cross_layer(x).
  concern → ∀layer ∈ {S1..S5}
  | critical_path: sequential_dependency(multi_layer) | affects_delivery_timeline
  | seam: split_point ∧ replace_point ∧ extend_point | risk_of_tight_coupling
  | invariant: property(hold ∀layer) | cannot_be_violated
  | drift_risk: S1↧S5 erosion(time) | require_active_maintenance ∧ governance
  | business_translation: what_affects_everything ∧ where_can_we_flex ∧ what_cannot_break

λ gybis-arch-describe_verify_output_scope(prose).
  required_signals:
    - includes_S5_S4_S3_S2_S1_plain_english = true
    - architecture_relationship_focused = true
    - architecture_only_grounding = true
  | forbidden_signals:
    - mentions(specs/**/*.allium)
    - mentions(src/**)
    - mentions(tests/**)
    - contains_code_fence
    - contains_implementation_examples
    - contains_test_examples
    - introduces_claim_without_architecture_evidence
  | all(required_signals) ∧ none(forbidden_signals) → return(architecture_scope_verified = true)
  | otherwise → halt("Generated architecture description drifted beyond architecture.md-only scope")

λ gybis-arch-describe_output_constraints(x).
  ¬lambda_notation ∧ ¬syntax_output
  | plain_english(product_manager) | business_vocabulary ∧ concrete_examples
  | ¬invent(¬∃(architecture.md)) | only describe what architecture.md contains
  | flag(gap ∨ empty ∨ underdeveloped) ∧ ¬speculate | highlight unknowns without guessing
  | include(orientation_output: selected_orientation_or_unknown ∧ explicit_gaps)
  | ¬reference(specs/**/*.allium ∨ src/** ∨ tests/**) in generated_content
  | ¬emit(code_fences ∨ implementation_examples ∨ test_examples)
  | ¬modify(architecture.md ∨ specs/**/*.allium ∨ internal/reference/**)
  | write_only(repo_root_markdown_filename = output_path) | ¬write(subpaths ∨ non_markdown)
  | explicit_human_output_selection_required: true | ¬implicit_default_progression
  | protocol_evidence_required_before_complete: true
  | output_mode = response_only → output → AI_response ∧ ¬file
  | output_mode ∈ {prompted_file_only, default_file_only} → output → markdown_file ∧ status_response

λ gybis-arch-describe_audience(x).
  understand(business_context) ∧ ¬know(system_specific)
  | expert(vision ∧ goals ∧ business ∧ constraints)
  | zero_prior_knowledge(technical_architecture ∧ vsm)
  | needs: what_system_is ∧ why_it_matters ∧ what_drives_decisions

λ gybis-arch-describe_local_ownership_hardening(x).
  [01,08,10] authority={read=exact_resolved_read_scope,create=delivery_output_scope,modify=delivery_output_scope,delete=∅,rename=∅}∧undeclared_operation→deny
  | bootstrap=/gybis-arch-describe create_only∧target_absent∧target=exact_confirmed_repo_root_file∧after_owner=delivery_owner; existing→separate_modify_approval∧repair_authority=∅∧repairs=∅∧other_or_meaning_change→approval_or_handoff
  | [02–04,09,16–17,21] exact_action={owner,operation,source,target,expected_effect}∧approval_scope=resolved_scope=concrete_paths(snapshot_at_planning)∧new_path→match(create_pattern)∧create_target_absent_at_start
  | ∧record={invocation_id,approved_actions,resolved_paths,operation_types,decision_timestamp}∧human_approved⇒record≠∅∧lifecycle=current_invocation∧pre_write_snapshot_matches
  | ∧changed(action,target,snapshot)∨interrupted∨discovered_target⇒invalidate∧stop∧replan; parent may_only_narrow; child accepts matching_actions_only
  | [05–06,14,19] VERIFYING⇒read_only_diagnostic∧deny(write)∧repair_mode=disabled∧read_only_delegate.write_scope=∅∧verification_write→forbidden
  | ∧failure→owner_correction∧new_correction→separate_authority_and_approval∧COMPLETE⇐PASS; {UNAVAILABLE,MALFORMED}→COMPLETE_WITH_HANDOFFS∨BLOCKED
  | [07,22,25] terminal∈{COMPLETE,COMPLETE_NO_WRITE,COMPLETE_WITH_HANDOFFS,APPROVAL_DECLINED,BLOCKED,HALTED}∧deduplicated_handoff={owner_skill,artifact,reason,required_operation,blocking,approval_required}
  | ∧COMPLETE_WITH_HANDOFFS lists_handoff∧COMPLETE⇒no_undisclosed_owner_work∧declined∨cancelled⇒outcome=APPROVAL_DECLINED∧state=APPROVAL_DECLINED∧deny_all_writes∧report(applied,pending_unauthorized)
  | [11–13,23] canonical_path(delivery_output_scope)∈canonical_write_scope∧¬escape∧entry∈{exact_file,exact_glob,exact_directory_tree}∧tree⇒recursion_policy∧hidden_or_generated⇒explicit_authority
  | ∧conflict→deny_write∧narrower_rule∧artifact_owner win; [12] side_effectful_tool⇒scope_checked∧shell_effects_resolved∧delegate_authority_valid∧read_only_label≠evidence
  | [15,20] failure⇒report(applied,failed,remaining)∧reverify(applied_targets)∧remaining_approval=∅∧effect_satisfied→no_write∧no_repeated_semantic_effect∧duplicate_marker→violation
  | [18,24,26] generated_scope=declared_command_output∧not_authorized_by_source∧cleanup⇒explicit_operation∧hash(read_only_source_scope) unchanged∨violation
  | ∧delivery_output_scope=delivery_output_scope≠repair_scope

λ gybis-arch-describe_boundary().
  ¬create_specs ∧ ¬modify(architecture.md) ∧ ¬modify_allium_ref
  | read_scope ≔ {architecture.md, internal/reference/vsm-guide.md}
  | read_only_source_scope ≔ read_scope
  | write_scope ≔ ∅
  | delivery_output_scope ≔ exact_confirmed_repo_root_file
  | delivery_output_scope ≠ repair_scope
  | writes_limited_to(delivery_output_scope)

λ gybis-arch-describe_deliver(prose, output_mode).
  report: {output_mode, delivered_prose: prose}
  | handoff: none
  | return(complete = true)
