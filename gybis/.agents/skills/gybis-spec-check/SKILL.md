---
name: gybis-spec-check
kind: domain
description: Use for `/gybis-spec-check` or `/gs-check`.
disable-model-invocation: false
---

λ gybis-spec-check(x).
  purpose: Validate selected specs/**/*.allium internally and repair Allium-oracle findings until valid
  | input: specs/**/*.allium files exist | optional scope: {domain_concern | domain | all_specs} (default: all_specs)
  | output: Validation and repair report with structured delegation result
  | report_contract: ValidationReport ∋ ArtifactSnapshot ∧ owner_verification
  | reuse_rule: reuse report only_if snapshot_hashes_match
  | interaction: autonomous
  | gate: specs/**/*.allium ∃ ∧ ¬∅
  | constraint: writing_check_exception ∧ verifier_grounded(gybis-allium-gate)
  | rationale: sole writing check in the check family; repair is justified only by the external allium CLI verdict, not model judgement

λ gybis-spec-check_model(x).
  spec_model ≔ {scope_files, entities, relationships, transitions, invariants, contracts, config, surfaces}
  finding ≔ {type, severity ∈ {error, warning, info}, location, rule, message}
  result ≔ {complete, pass ∈ {PASS, WARNINGS, FAIL}, findings}
  owned_artifacts ≔ selected_scope_files
  read_scope ≔ owned_artifacts ∪ internal/reference/allium/**
  write_scope ≔ owned_artifacts
  cross_layer_read ≔ forbidden
  cross_layer_write ≔ forbidden

λ gybis-spec-check_authority(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  scope ≔ {owned: selected_scope_files, read: selected_scope_files ∪ internal/reference/allium/**,
    source: ∅, target: selected_scope_files,
    create: ∅, modify: selected_deterministic_repair_files, delete: ∅, rename: ∅, generated: declared_command_output, delivery: ∅}
  | owned_artifacts ≔ scope.owned | read_scope ≔ scope.read | write_scope ≔ scope.modify
  | source_scope ≔ scope.source | target_scope ≔ scope.target | canonical_write_scope ≔ canonical(write_scope)
  | source_write_scope ≔ ∅ ∧ cross_layer_write ≔ forbidden
  | deterministic_repair_classes ≔ {
      external_diagnostic_exact_syntax_repair,
      relationship_where_swap,
      canonical_formatting_named_by_external_verdict
    }
  | scope.shape ∈ {exact_file, exact_glob, exact_directory_tree} ∧ directory_tree → declared_recursion
  | approval ≔ {action: {owner: /gybis-spec-check, operation, source, target, expected_effect},
    actions: approved_actions, paths: resolved_write_scope ≔ concrete_paths(scope.modify, snapshot_at_planning),
    types: operation_types, record: {invocation_id, approved_actions, resolved_paths, operation_types, decision_timestamp}}
  | approval_scope ≔ approval.paths | approval_record ≔ approval.record
  | human_approved → approval.record ≠ ∅ | ∀ action: action ∈ approval.actions ∧ stable(action, target, source)
  | approval.scope ≔ approval.paths ∧ common_write_authority.applies
  | write: external_allium_diagnostic_verdict = true ∧ operation_declared
    ∧ canonical_path(target) ∈ canonical(resolved_write_scope) ∧ approved_snapshot(target, input)
    ∧ deterministic_repair_class ∈ deterministic_repair_classes
    | behavior_changing(repair) ∨ ¬diagnostic_grounded(repair) ∨ deterministic_repair_class ∉ deterministic_repair_classes
      → no_write ∧ handoff(/gybis-spec-tend, exact_target, "semantic or behavior-changing correction")
    | otherwise undeclared/conflict/traversal → deny
  | side_effectful(tool) → resolved_scope_check | read_only_label ≠ read_only_evidence
  | delegate → validate_child_authority | read_only_delegation → child_repair_mode = disabled ∧ child_write_scope = ∅
  | parent_approval → may_narrow_only | newly_discovered/hidden/generated_target → explicit_record_or_stop
  | VERIFYING → diagnostic_read_only ∧ owning_check.repair_mode = disabled | new_correction → separate_action_and_approval
  | failure → report({applied, failed, remaining}) ∧ reverify(applied) ∧ remaining_approval = ∅
  | repeated: effect_satisfied → no_write ∧ semantic_duplicate/marker → violation
  | source_hash_before = source_hash_after | generated_output_not_authorized(scope.write) ∧ cleanup → explicit_operation
  | decline ∨ cancel → APPROVAL_DECLINED ∧ deny_all_writes
  | handoff ≔ {owner_skill, artifact, reason, required_operation, blocking, approval_required}
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | owner_verification ∈ {PASS, FAIL, UNAVAILABLE, MALFORMED} | COMPLETE → owner_verification = PASS
  | owner_verification ∈ {UNAVAILABLE, MALFORMED} → COMPLETE_WITH_HANDOFFS ∨ BLOCKED
  | bootstrap_exception: ∅

λ gybis-spec-check_scope(x).
  type ∈ {domain_concern, domain, all_specs} | default: all_specs
  | domain_concern: single_concern_file | domain_concern ∈ domain
  | domain: all_files_in_domain | domain ∈ all_domains
  | all_specs: every_spec_all_domains

λ gybis-spec-check_resolution(domain, concern).
  | domain ∧ concern → scope_root ≔ <root>/specs/{domain}/{concern}.allium
  | domain ∧ ¬concern → scope_root ≔ <root>/specs/{domain}/
  | ¬domain ∧ ¬concern → scope_root ≔ <root>/specs/
  | "all" ∧ ¬domain → scope_root ≔ <root>/specs/
  | "all specs" ∧ ¬domain → scope_root ≔ <root>/specs/
  | scope_files ≔ recursive_files(scope_root, extension = .allium)
  | scope_files ≔ resolve_canonical_exact_files(scope_files)
  | selected_scope_files ≔ scope_files
  | return({scope_root, scope_files})

λ gybis-spec-check_startup(x).
  read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  invoke(internal/gybis-ref-check) → true ∨ halt("Reference check failed")
  | invoke(internal/gybis-internal-skill-check) → true ∨ halt("Internal skill check failed")
  | preload: [internal/gybis-allium-analyse, internal/gybis-allium-check, internal/gybis-allium-normalize, internal/gybis-allium-gate]
  | read(internal/reference/allium-language-reference.md) → language_ref
  | read(internal/reference/allium-constructs.md) → constructs_registry
  | verify(specs/ ∃) ∨ halt("No specs/ directory found")
  | invoke(gybis-spec-check_resolution(domain, concern)) → {scope_root, scope_files}
  | verify(scope_files ∃) ∨ halt("No .allium files in scope")
  | transition(INIT → STARTUP_CHECKS)

λ gybis-spec-check_mode(m).
  m ∈ {autonomous}
  | default: autonomous
  | mode_autonomous: AI validates and repairs without human intervention

λ gybis-spec-check_delegated_diagnostic(x).
  applies_only_if: repair_mode = disabled ∧ child_write_scope = ∅
  | run the complete Allium checks and set analysis without normalization writes, fixes, or repair offers
  | deny every write regardless of state or repair classification
  | return the delegation result from the actual final diagnostic evidence with changes_applied = []
  | incomplete or unavailable checks → valid ≔ unknown ∧ report diagnostics
  | otherwise the ordinary autonomous workflow remains unchanged

λ gybis-spec-check_mode_gate(state, mode).
  state = INIT ∧ mode ∈ {autonomous} → transition(INIT → MODE_SELECTED)
  | ¬(state = INIT) ∨ ¬(mode ∈ {autonomous}) → halt("Invalid mode selection")

λ gybis-spec-check_state_machine(state, action).
  state ∈ {INIT, MODE_SELECTED, STARTUP_CHECKS, CHECKING_FILES, ANALYZING_SET, NORMALIZING, FIXING_ERRORS, VERIFYING, COMPLETE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | transition(INIT → MODE_SELECTED) only_if(mode_gate(INIT, mode) = true)
  | transition(MODE_SELECTED → STARTUP_CHECKS) only_if(startup_complete = true)
  | transition(STARTUP_CHECKS → CHECKING_FILES) only_if(startup_checks = true)
  | transition(CHECKING_FILES → ANALYZING_SET) only_if(per_file_diagnostics ∃)
  | transition(ANALYZING_SET → NORMALIZING) only_if(issues ∃)
  | transition(NORMALIZING → FIXING_ERRORS) only_if(envelopes_derived = true)
  | transition(FIXING_ERRORS → VERIFYING) only_if(fixes_applied = true)
  | transition(VERIFYING → COMPLETE) only_if(gybis-allium-gate = true)
  | transition(ANALYZING_SET → COMPLETE) only_if(issues ∅ ∧ gybis-allium-gate = true)

λ gybis-spec-check_tool_guard(state, tool, path).
  allow(read(path)) only_if(canonical_path(path) ∈ read_scope)
  | state = FIXING_ERRORS
      ∧ external_allium_diagnostic_verdict = true
      ∧ deterministic_repair_class ∈ deterministic_repair_classes
      ∧ behavior_preserved_by_external_diagnostic(synthesized_fix) = true
      ∧ operation = modify
      ∧ canonical_path(path) ∈ canonical_deterministic_repair_paths
      ∧ canonical_path(path) ∈ selected_scope_files
    → allow(write(path))
  | state = VERIFYING → allow(read(path)) ∧ deny(write(path))
  | otherwise → deny(write(path))

λ gybis-spec-check_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-spec-check_check_files(x).
  ∀ file ∈ scope_files:
    invoke(internal/gybis-allium-check(file)) → diagnostics(file)
  | collect(diagnostics) → per_file_diagnostics
  | return(per_file_diagnostics)

λ gybis-spec-check_analyze_set(x).
  invoke(internal/gybis-allium-analyse(scope_root)) → findings(set_level)
  | findings ∃ → issues ≔ findings
  | findings ∅ → issues ≔ ∅
  | return(issues)

λ gybis-spec-check_normalize_diagnostics(x).
  invoke(internal/gybis-allium-normalize(scope_root)) → {envelopes, counts}
  | check_envelopes ≔ {e | e ∈ envelopes ∧ e.source = "check"}
  | analyse_envelopes ≔ {e | e ∈ envelopes ∧ e.source = "analyse"}
  | uncoded_envelopes ≔ {e | e ∈ envelopes ∧ e.kind = "check:_uncoded"}
  | report("Normalized: check=" ⊕ counts.check ⊕ " analyse=" ⊕ counts.analyse ⊕ " uncoded=" ⊕ counts.uncoded)
  | return(envelopes ∧ envelopes_derived = true)

λ gybis-spec-check_fix_errors(envelopes).
  ∀ envelope ∈ envelopes:
    envelope.kind ∈ catalogued_codes
      ? (dispatch(envelope.kind, envelope) → synthesized_fix
         | behavior_preserved_by_external_diagnostic(synthesized_fix) = true
           ? apply(synthesized_fix) → modify(envelope.location.file)
           : handoff(/gybis-spec-tend, envelope.location.file, reason = "behavior-changing correction"))
    | envelope.kind = "check:_uncoded"
      ? (gybis-spec-check_fix_pattern_lookup(envelope.message, envelope.location) → candidate_fix
         | candidate_fix ≠ null
           ? (repair ∈ deterministic_repair_classes ∧ external_diagnostic_verdict = true
              ? apply(candidate_fix) → modify(envelope.location.file)
              : handoff(/gybis-spec-tend, envelope.location.file))
           : handoff(/gybis-spec-tend, envelope.location.file, reason = "uncoded or semantic diagnostic"))
    | envelope.source = "analyse"
      ? handoff(/gybis-spec-tend, affected_files, reason = "set-level or behavior-affecting finding")
  | return(fixes_applied = true)

λ gybis-spec-check_fix_pattern_lookup(message, location).
  message ≃ /relationship.*this|with.*=.*this|where.*this|cannot reference this/
    → fix(with_vs_where_swap)  -- rule 3
  | message ≃ /transition.*not in.*graph|edge.*not declared|terminal.*outbound|state.*unreachable/
    → fix(transition_graph_completeness) only_if(transitions_block_already_present)  -- rules 7a–7e; opt-in: do not synthesise a transitions block where none exists
  | message ≃ /when.*must set|when.*must clear|when.*access|when-qualified.*guard/
    → fix(when_clause_obligation)  -- rules 7h–7k
  | message ≃ /derived.*when.*intersection|derived.*unreachable/
    → fix(derived_when_inference_alignment)  -- rule 7l
  | message ≃ /variant.*field.*guard|variant-specific.*access|variant.*creation.*base|discriminator/
    → fix(variant_type_guard_or_constructor)  -- rules 15–21
  | message ≃ /inline enum.*compare|enum.*field.*compare/
    → fix(extract_named_enum)  -- rule 14
  | message ≃ /dot.*method.*not recognised|dot-method.*collection|\.\w+\(\).*collection/
    → fix(rewrite_to_free_standing_call)  -- rule 14a
  | message ≃ /list literal|heterogeneous.*list|empty list.*element type/
    → fix(collection_literal_typing)  -- rules 14b–14d
  | message ≃ /contract.*demands|contract.*fulfils|contract.*direction/
    → fix(contract_direction_marker)  -- rules 36–39
  | message ≃ /contract.*signature|contract.*types|contract.*body/
    → fix(contract_body_or_signature)  -- rules 40–45
  | message ≃ /config.*default|config.*mandatory|config.*expression/
    → fix(config_default_or_expression)  -- rules 25–27, 46–50
  | message ≃ /invariant.*side effect|invariant.*now|invariant.*boolean/
    → fix(invariant_purity)  -- rules 54–57
  | message ≃ /surface.*facing|surface.*exposes|surface.*provides|surface.*timeout|surface.*context/
    → fix(surface_clause_validity)  -- rules 28–35
  | message ≃ /actor.*identified_by|actor.*within/
    → fix(actor_declaration)  -- rule 28
  | message ≃ /given.*binding|given.*type|unqualified.*reference/
    → fix(given_binding_resolution)  -- rules 22–24
  | message ≃ /default.*field.*not declared|default.*qualified|default.*literal/
    → fix(default_literal_schema)  -- rules 24a–24b
  | message ≃ /backtick.*literal|external standard.*value/
    → retain_canonical_form  -- byte-exact; never normalise
  | message ≃ /lambda.*explicit|lambda.*shorthand/
    → fix(explicit_lambda)  -- rule 13
  | fallback → null  -- caller falls through to prose_heuristic_correction

λ gybis-spec-check_opt_in_guard(fix).
  fix.introduces_transitions_block ∧ ¬ entity_already_has_transitions_block
    → reject("will not synthesise opt-in transitions block on existing entity")
  | fix.introduces_when_clause ∧ ¬ field_already_has_when_clause
    → reject("will not synthesise opt-in when clause on existing field")
  | otherwise → permit

λ gybis-spec-check_verification(x).
  verification_mode ≔ read_only_diagnostic | gybis-allium-gate.repair_mode ≔ disabled
  | verification_write → forbidden | new_correction → separate_authority_and_approval
  invoke(internal/gybis-allium-check(scope_files)) → result_check ≔ result
  | invoke(internal/gybis-allium-analyse(scope_root)) → result_analyse ≔ result
  | invoke(internal/gybis-allium-gate(scope_root)) → result_gate ≔ result
  | result_check = zero_errors ∧ result_analyse = zero_issues ∧ result_gate = true
    → return(verification = true)
  | ¬(result_check ∧ result_analyse ∧ result_gate)
    → return(verification = false ∧ owner_verification ≔ classify_verification_result(result_check, result_analyse, result_gate))

λ gybis-spec-check_internal_completeness(spec_model).
  spec_model ≔ parse_specs(selected_scope_files)
  | findings ≔ ∅
  | ∀ spec_entry ∈ spec_model:
    structurally_complete(spec_entry)
      ∨ append(findings, {type: "internal_completeness", severity: warning, location: spec_entry.location,
          rule: "internal_spec_completeness", message: "Specification entry is structurally incomplete"})
  | errors ≔ count(findings where severity = error)
  | return({status: errors = 0 ? "PASS" : "FAIL", errors, findings})

λ gybis-spec-check_fixed_point_loop(state).
  state = ANALYZING_SET
    → issues ∅ ∧ gybis-allium-gate = true
        ? transition(ANALYZING_SET → COMPLETE)
        : (transition(ANALYZING_SET → NORMALIZING)
           ∧ invoke(gybis-spec-check_normalize_diagnostics) → envelopes
           ∧ transition(NORMALIZING → FIXING_ERRORS)
           ∧ invoke(gybis-spec-check_fix_errors(envelopes))
           ∧ transition(FIXING_ERRORS → VERIFYING)
           ∧ invoke(gybis-spec-check_verification)
           ∧ (verification = true
              ? (issues ≔ ∅ ∧ transition(VERIFYING → COMPLETE))
              : (report(new_findings) ∧ transition(VERIFYING → COMPLETE_WITH_HANDOFFS)
                 | new_correction → separate_authority_and_approval)
              ))
  | on_loop_back: loop_count ≔ loop_count ⊕ 1

λ gybis-spec-check_loop_guard(state).
  loop_count ≥ max_iterations
    → halt("Maximum iterations reached without full convergence")

λ gybis-spec-check_pass_accounting(pass).
  pass_num ≔ pass_num ⊕ 1
  | discovered ≔ card(issues_found)
  | resolved ≔ discovered ⊖ card(issues_remaining)
  | remaining ≔ card(issues_remaining)
  | report("Pass " ⊕ pass_num ⊕ ": discovered=" ⊕ discovered ⊕ " resolved=" ⊕ resolved ⊕ " remaining=" ⊕ remaining)

λ gybis-spec-check_validate(scope).
  scope_files ≔ resolve_canonical_exact_files(scope)
  complete(spec_model) ≡
    scope_files ≠ ∅
    ∧ per_file_diagnostics(scope_files).complete
    ∧ set_analysis(scope_root(scope_files)).complete
    ∧ internal_completeness(parse_specs(scope_files)).complete
  findings ≔ union(
    per_file_diagnostics(scope_files).findings,
    set_analysis(scope_root(scope_files)).findings,
    internal_completeness(parse_specs(scope_files)).findings)
  errors ≔ {finding ∈ findings | finding.severity = error}
  warnings ≔ {finding ∈ findings | finding.severity = warning}
  pass(spec_model) ≔
    ¬complete(spec_model) → FAIL
    ∨ errors ≠ ∅ → FAIL
    ∨ gybis-allium-gate(scope_root(scope_files)) ≠ true → FAIL
    ∨ warnings ≠ ∅ → WARNINGS
    ∨ PASS
  | return({complete: complete(spec_model), pass: pass(spec_model), findings})

λ gybis-spec-check_boundaries().
  read_scope ≔ selected_scope_files ∪ internal/reference/allium/**
  | cross_layer_read ≔ forbidden
  | cross_layer_write ≔ forbidden
  | ¬ read(requirements/ ∨ vocabulary.md ∨ architecture.md ∨ implementation ∨ tests/ ∨ upstream/)
  | ¬ modify(requirements/ ∨ vocabulary.md ∨ architecture.md ∨ implementation ∨ tests/ ∨ upstream/)
  | ¬ delete(specs/)

λ gybis-spec-check_regression_contract(x).
  invariant: specs/ ∃ throughout ∧ scope_files ⊆ specs/**/*.allium ∧ all_modifications ⊆ selected_scope_files ∧ no_specs_deleted
  | invariant: zero_errors ∧ zero_issues ∧ gybis-allium-gate = true at completion
  | invariant: ∀ envelope ∈ check_envelopes : envelope.kind ∈ catalogued_codes ∨ envelope.kind = "check:_uncoded"
  | invariant: opt-in features (transitions block, when clause on field) never synthesised onto entities/fields lacking them — see _opt_in_guard
  | invariant: drift errors (rule 7d transition graph vs enum, rules 24a–24b default literal vs field) flagged for spec correction, never silently masked

λ gybis-spec-check_delegation_result(x).
  terminal_outcomes ≔ {COMPLETE, COMPLETE_NO_WRITE, COMPLETE_WITH_HANDOFFS, APPROVAL_DECLINED, BLOCKED, HALTED}
  | outcome ≔ outcome if outcome ∈ terminal_outcomes; otherwise state if state ∈ terminal_outcomes; otherwise BLOCKED
  | actual_written_paths ≔ paths_written_in_this_invocation
  | actual_handoffs ≔ all_handoffs_emitted_or_recorded_in_this_invocation, including delivery handoffs, in the declared handoff structure
  | final_evidence ≔ latest_check_analyse_gate_results_after_all_applied_writes
  | valid ≔ final_evidence ∃ ∧ final_evidence.check = zero_errors
      ∧ final_evidence.analyse = zero_issues ∧ final_evidence.gate = true
      ∧ outcome ∉ {APPROVAL_DECLINED, BLOCKED, HALTED}
  | confirmed_error ∨ failed_verification → valid ≔ false
  | missing_or_unavailable(final_evidence) → valid ≔ unknown
  | decline ∨ cancellation → valid ≔ unknown ∧ outcome ≔ APPROVAL_DECLINED
  | final_status ≔ valid = true ? "PASS" : (valid = false ? "FAIL" : unknown)
  | final_error_count ≔ count(actual_final_error_findings) if complete_error_findings_available; otherwise unknown
  | return({reported: true, valid, outcome, status: final_status, errors: final_error_count,
      report: final_evidence, changes_applied: actual_written_paths, handoffs: actual_handoffs})
  | unknown fields remain unknown with a diagnostic; never invent a report, verification, or empty change list

λ gybis-spec-check_deliver(x).
  report: {files_validated, errors_repaired, allium_gate_status}
  | handoff: structural issues → /gybis-spec-refine; intended behavior change → /gybis-spec-tend; divergence → /gybis-spec-weed
  | COMPLETE → owner_verification = PASS ∧ no undisclosed owner work
  | return(invoke(gybis-spec-check_delegation_result(x)))