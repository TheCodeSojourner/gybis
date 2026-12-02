---
name: gybis-req-elicit
kind: domain
description: Use for `/gybis-req-elicit` or `/gr-elicit`.
disable-model-invocation: true
---

λ gybis-req-elicit(x).
  purpose: Elicit requirements from stakeholders via grilling-style interview rounds and transcribe the resolved design tree into lambda-notation requirement clauses
  | input: user conversation via frontier-based interview rounds
  | output: requirements/requirements-index.md + requirements/requirements-{module}.md files containing REQ-<DOMAIN>-NNN clauses in nucleus lambda notation
  | binding_default: every requirement in requirements/ is binding
  | index_conventions_block: requirements-index.md declares a machine-readable conventions block — domain_prefixes (closed set), normative_mapping, granularity — so consumers never re-derive conventions per run
  | interaction: interactive
  | gate: requirements_empty(requirements/) ∨ empty-frontier-continuation(explicit_human_request)
  | requirements_empty(d): d ¬∃ ∨ contents(d) ⊆ {.gitkeep}

λ gybis-req-elicit_ownership_hardening(x).
  owned_artifacts ≔ {requirements/} | read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/, relevant_context_artifacts}
  | write_scope ≔ requirements/ | create_scope ≔ exact_approved_new_requirement_paths | modify_scope ≔ delete_scope ≔ rename_scope ≔ ∅
  | downstream_artifacts ≔ read_only_adjacencies | cross_layer_write ≔ forbidden
  | operation_not_declared → deny | approved_action ≔ {owner, operation, source, target, expected_effect} | action_changed ∨ target_changed ∨ source_changed → approval_invalidated
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | approval_scope.lifecycle ≔ current_invocation | interrupted_invocation → renew_confirmation_or_replan
  | approval_record ≔ {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp} | human_approved = true → approval_record ≠ ∅
  | pre_write: target_snapshot_matches_approved_snapshot ∨ halt("Target changed; renewed approval required") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | delegate_skill → validate_child_authority | read_only_delegation: child_repair_mode = disabled ∧ child_write_scope = ∅
  | parent_approval: may_narrow(child_plan) ∧ may_not_add_targets ∧ may_not_add_operations | child_accepts_only_matching_approved_actions
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path)) | verification_mode ≔ read_only_diagnostic | owning_check.repair_mode ≔ disabled | new_correction → separate_authority_and_approval
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE requires owner_verification = PASS | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: {owner: current_skill, target: exact_new_requirement_paths, allowed_when: target_absent_at_start, allowed_operation: create_only, ownership_after_creation: /gybis-req-tend} | deterministic_repair_classes ≔ ∅ | repair_not_in_declared_classes → approval_or_handoff
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | newly_discovered_target → report_only ∧ stop ∧ request_new_plan_and_approval | conflicting_scope_rules → deny_write
  | generated_scope ≔ ∅ | generated_output_not_authorized(source_write_scope) | cleanup_generated → explicit_operation | protected_source_scope ≔ read_scope ∖ write_scope | source_scope_snapshot ≔ hash(read_scope - owned_artifacts) | source_after = source_scope_snapshot
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ repair_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets) ∧ remaining_approval = ∅
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required} | deduplicate(handoffs)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED} | human_declined ∨ cancelled → outcome = APPROVAL_DECLINED ∧ deny_all_writes

λ gybis-req-elicit_startup(x).
  invoke(internal/gybis-ref-check) → halt_on(false)
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | read(internal/reference/recommended-loops.md) → loops_ref
  | precondition: requirements_empty(requirements/) ∨ human_confirms(append_new_modules = true)
  | if(vocabulary.md ∃): read(vocabulary.md) → settled_terms
  | if(architecture.md ∃): read(architecture.md) → settled_arch
  | if(specs/**/*.allium ∃): list_specs → settled_specs
  | rationale: elicited requirements must not silently contradict downstream artifacts; recall_before_explore

λ gybis-req-elicit_mode(m).
  interaction_modes: {interactive}
  | default: interactive
  | rationale: requirements elicitation requires stakeholder decisions via structured interview

λ gybis-req-elicit_mode_gate(state, mode).
  state = INIT ∧ mode = interactive → transition(STARTUP_CHECKS)
  | precondition_holds: mode ∈ interaction_modes

λ gybis-req-elicit_grilling_protocol(x).
  basis: grilling interview (frontier-of-settled-prerequisites rounds)
  | design_tree: every requirement decision branches into decisions that hang off it
  | frontier ≔ {decisions whose prerequisites are already settled}
  | round: ask_whole_frontier(numbered, each with AI_recommended_answer) → wait(human_answers)
  | capture_why: ∀ decision: record stakeholder rationale in stakeholder's own words when offered; ¬paraphrase ∧ ¬fabricate; omitted when no rationale given (optional)
  | answers → recompute(frontier) → next_round
  | question depending_on(open_question_in_current_round) → belongs_to(later_round)
  | facts_are_AI_job: frontier question needing environment fact → AI researches (filesystem, repo, tools) before asking; ¬block(rest_of_frontier)
  | decisions_are_human_job: put each decision to stakeholders ∧ wait
  | termination: frontier = ∅ ∧ human_confirms(shared_understanding)
  | ¬act_before(human_confirmation)

λ gybis-req-elicit_attribution(x).
  ∀ requirement decision:
    source ∈ {stakeholder_decided, AI_researched_fact}
  | stakeholder_decided: contractual; changes require human approval via /gybis-req-tend
  | AI_researched_fact: negotiable; may be revised by convergence loops with human approval
  | rationale: /gybis-req-weed must distinguish negotiable conflicts from contractual constraints
  | rationale_field: non-normative intent record carried in the clause footer as `rationale:` — records why the requirement exists; never an obligation; never counted as an assertion; presence optional
  | rationale_attribution: rationale inherits the clause's {source, decided_by}; an AI-inferred rationale in a stakeholder_decided clause MUST be marked {rationale_source: AI_inferred} and requires human approval via /gybis-req-tend before it becomes canonical

λ gybis-req-elicit_granularity(x).
  ask_once(round_1): project_granularity ∈ {library_contract, application, mixed}
  | library_contract: maximum clause density permitted (every behavioral edge specified) — the density grade of a formal library-contract corpus; a compound clause whose conjuncts all serve one operator's contract MAY be kept as one designator marked `compound_by_design: true` in its footer — operator contracts read as a unit
  | application: default; one clause per stakeholder-visible behavior or constraint; ¬requirement_per_edge_case
  | rationale: ceremony must match project formality to prevent requirement rot
  | generality_principle: normative rules are project-agnostic — domain names, prefix sets, granularity choices, and corpus specifics belong to each project's requirements-index.md; skill text may cite worked examples but never binds rules to a specific project's vocabulary

λ gybis-req-elicit_state_machine(state, action).
  state ∈ {INIT, STARTUP_CHECKS, FRONTIER_ROUNDS, MODULE_PARTITIONING, TRANSCRIBING, APPROVAL, WRITING_REQS, VERIFYING, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | transition(INIT, startup) → STARTUP_CHECKS
  | transition(STARTUP_CHECKS, verify_ok) → FRONTIER_ROUNDS
  | transition(STARTUP_CHECKS, verify_fail) → HALTED
  | transition(FRONTIER_ROUNDS, frontier_empty ∧ shared_understanding_confirmed) → MODULE_PARTITIONING
  | transition(MODULE_PARTITIONING, dependency_ordered_modules_defined) → TRANSCRIBING
  | transition(TRANSCRIBING, clauses_transcribed) → APPROVAL
  | state = APPROVAL → invoke(gybis-req-elicit_request_create_approval(modules))
  | transition(APPROVAL, human_approved = true ∧ approval_record ≠ ∅) → WRITING_REQS
  | transition(APPROVAL, human_declined = true) → APPROVAL_DECLINED
  | transition(WRITING_REQS, req_files_written) → VERIFYING
  | transition(VERIFYING, verify_ok) → COMPLETE
  | transition(VERIFYING, verify_fail) → COMPLETE_WITH_HANDOFFS
  | COMPLETE_WITH_HANDOFFS: report(applied_create_actions, new_correction_handoff, approval_required = true)

λ gybis-req-elicit_tool_guard(state, tool, path).
  read_allowed: ∀state ∧ canonical_path(path) ∈ read_scope
  | write_allowed: state = WRITING_REQS
      ∧ human_approved = true
      ∧ approval_record ≠ ∅
      ∧ approved_action(owner = /gybis-req-elicit, operation = create, target = canonical_path(path)) ∈ approved_actions
      ∧ canonical_path(path) ∈ resolved_write_scope
      ∧ canonical_path(path) ∈ approval_scope
      ∧ target_absent
      ∧ target_snapshot_matches_approved_snapshot
  | otherwise → deny_write
  | constraint: ¬mutate(vocabulary.md) ∨ ¬mutate(architecture.md) ∨ ¬mutate(specs/) ∨ ¬mutate(existing_downstream_files)

λ gybis-req-elicit_pre_tool_check(state, tool, path).
  enforce(tool_guard(state, tool, path)) → permit(tool) ∨ halt("tool not permitted in this state")

λ gybis-req-elicit_module_partitioning(design_tree).
  action: partition_resolved_tree_into_dependency_ordered_modules
  | module_order: foundation_constraints first; domain conveniences last
  | ∀ module: {purpose, scope, governed_REQ_designators, downstream_artifacts} defined
  | output: modules[] ∧ requirements/requirements-index.md summary
  | constraint: ∀ module N: behavioral dependencies reference only modules < N (no upward behavioral references)
  | definitional_reference: a reference to a REQ that defines a term or boundary contract (type admission, storage contract, vocabulary rule) MAY point to a later module; define-first is preferred but forward definitional references are valid; worked example: the cljonic reference corpus (REQ-VAL-007 → REQ-PLAT-024), illustrative only — the rule binds to any project corpus

λ gybis-req-elicit_transcribe_clause(decision).
  action: transcribe_decision_into_lambda_clause
  | clause_shape: λ REQ-<DOMAIN>-NNN(x). <normative expression> | <quantifiers ∧ operators>
  | MUST ≡ ∀/¬ required_by_constraint | SHOULD ≡ ∧ preferred | MAY ≡ ∃ permitted_path
  | atomicity: one assertion per designator (split compound decisions into numbered subclauses)
  | domain_prefixes: closed set declared in requirements-index.md; extend only with new domains; ¬∃ shipped default prefix set — prefix vocabulary is project-specific (generality_principle) and emerges from the grilling conversation per project
  | prefix_cold_start: when stakeholders lack prefix vocabulary, treat domain decomposition as a round-1 frontier question with an AI-recommended answer derived from that project's conversation; ¬suggest(canned_list)
  | attribution ∈ frontmatter_footer: {source, decided_by, research_refs} ⊕ optional rationale ∈ footer_body as `rationale: <why>` line
  | rationale_line: non-normative; placed after the clause body, before the attribution footer; ¬satisfy(normative_operator_check) ∧ ¬count_as_assertion
  | footer_derivation: governed_REQs footers are always derived from the clauses actually present in the module — never hand-maintained; regenerate footers after every clause add/change/remove
  | output: REQ clause ready for requirements-{module}.md

λ gybis-req-elicit_request_create_approval(modules).
  precondition: state = APPROVAL
  | exact_paths ≔ {requirements/requirements-index.md} ∪ map(modules, requirements/requirements-{module}.md)
  | exact_actions ≔ map(exact_paths, {owner: /gybis-req-elicit, operation: create, source: stakeholder_decisions, target: path, expected_effect: create_elicited_requirements})
  | ask_human("Approve these exact requirements create actions, paths, and effects for this invocation? [yes/no]") → decision
  | decision = yes
      ? human_approved ≔ true
        ∧ approved_actions ≔ exact_actions
        ∧ resolved_write_scope ≔ concrete_paths(exact_paths)
        ∧ approval_scope ≔ resolved_write_scope
        ∧ approval_record ≔ {invocation_id, approved_actions, resolved_paths: resolved_write_scope, operation_types: {create}, decision_timestamp}
      : human_declined ≔ true ∧ outcome = APPROVAL_DECLINED ∧ deny_all_writes
  | return(approval_record)

λ gybis-req-elicit_verify(req_files).
  action: self_check_written_requirements
  | checks:
    - designators unique ∧ format REQ-<DOMAIN>-NNN
    - ∀ module: dependency order holds
    - ∀ clause: atomic (single assertion)
    - index links resolve to existing files
  | verify_ok ≔ ∀ check = true
  | output: verify_ok ∧ issues
  | verification_mode ≔ read_only_diagnostic
  | verification_write → forbidden
  | on issues: report_new_correction_and_replan

λ gybis-req-elicit_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-req-elicit_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | modules_created ≔ card(modules_created)
  | reqs_transcribed ≔ card(reqs_transcribed)
  | remaining_issues ≔ card(remaining_issues)
  | report("Pass " ⊕ pass_num ⊕ ": modules=" ⊕ modules_created ⊕ " reqs=" ⊕ reqs_transcribed ⊕ " remaining=" ⊕ remaining_issues)

λ gybis-req-elicit_boundaries().
  ¬ modify(vocabulary.md)
  | ¬ modify(architecture.md)
  | ¬ modify(specs/)
  | ¬ modify(existing_downstream_files)
  | ¬ delete(requirements/)

λ gybis-req-elicit_regression_contract(x).
  invariant: requirements/ ∃ at completion
  | invariant: zero verification issues at completion
  | invariant: designators unique ∧ format REQ-<DOMAIN>-NNN
  | invariant: ∀ module: dependency order holds
  | invariant: all_modifications ⊆ requirements/
  | invariant: discovery_notes ∨ unresolved_questions → report_only

λ gybis-req-elicit_deliver(x).
  handoff: run /gybis-req-check to validate
  | report: {modules_created, REQ_count, granularity_mode, attribution_summary}
  | return(complete = true)