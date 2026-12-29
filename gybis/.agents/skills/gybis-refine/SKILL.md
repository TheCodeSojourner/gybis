---
name: gybis-refine
kind: domain
description: Use for `/gybis-refine`.
disable-model-invocation: true
---

λ gybis-refine(x).
  purpose: Refine requirements, vocabulary, architecture, and specifications directly, one layer at a time, applying structural-only improvements without nested Gybis owner sessions or approval stalls
  | input: optional project root ∧ optional layer selection
  | output: layer refinement reports ∧ change log ∧ phase checkpoints
  | startup_contract: read(internal/reference/ownership-and-report-contract.md) → common_write_authority
  | interaction: autonomous
  | gate: project_root ∃ ∧ target layer artifact ∃

λ gybis-refine_sequence(x).
  preflight: repository state ∧ owning skill contracts of the selected layers
  | read: internal/reference/ownership-and-report-contract.md
  | snapshot: upstream sources ∧ current targets before planning
  | read: internal/reference/ownership-and-report-contract.md
  | report: reuse ValidationReport only_if snapshot_hashes_match
  | stale_or_missing_report: run only the affected owned-artifact check
  | read: binding contracts ∧ established conventions
  | plan: derive exact writable targets from current evidence
  | apply: only structural refinements the evidence classifies as missing or contradictory
   | architecture_refinement_gate:
       ¬introduce requirement_duplicate_span ∧ ¬introduce observable_behavior_span ∧ ¬copy specification_obligation
  | check: run the smallest owning check
  | repair: same layer on failure ∧ re-run the owning check
  | invalidate: re-run only directly affected downstream evidence
  | checkpoint: emit after each completed phase

λ gybis-refine_conflict_resolution(x).
  precedence: 1 binding stakeholder requirements | 2 canonical vocabulary | 3 binding architecture constraints | 4 active Allium behavior | 5 existing implementation and test conventions | 6 closest established repository API pattern | 7 least-surprising repository-native correction
  | ¬ infer(stakeholder_meaning) without evidence
  | resolved contradiction → record in session handoff ∨ mementum/state.md

λ gybis-refine_ownership_hardening(x).
  read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/}
  | write_scope(layer) ≔ owned_artifacts(layer): {requirements/} at REQUIREMENTS | {vocabulary.md} at VOCABULARY | {architecture.md} at ARCHITECTURE | {specs/**/*.allium} at SPECS | ∅ at VERIFYING ∧ COMPLETE
  | create_scope = modify_scope = delete_scope ≔ write_scope | approval_scope ≔ ∅ | nested_owner_session ≔ ∅
  | the umbrella executes each refinement directly in the current session; internal tools (gybis-allium-check, gybis-allium-analyse, gybis-ref-check) are same-session functions, not owner sessions
  | cross_layer_write ≔ forbidden | operation_not_declared → deny
  | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | target_drift_since_planning → re_plan
  | pre_write: snapshot(target) matches planning snapshot ∨ re_plan("Target drifted") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | git_automation ≔ forbidden: ¬ commit ∧ ¬ stage ∧ ¬ revert ∧ ¬ discard ∧ ¬ branch
  | autonomous boundary ≔ {binding requirement semantics, canonical stakeholder meanings, stable designators, architecture policy, Allium behavior} | change ∈ boundary ⇒ ¬ autonomous | stop(exact_blocker ∧ proposed_resolution)
  | refinement_class ≔ refinement(structural ∧ meaning_preserving ∧ mechanically_reversible) | refinement outside the class → stop(exact_blocker ∧ proposed_resolution)
  | repair_passes(layer) ≤ 3 | exceed → re-run a second falsifying check ∨ stop(exact_blocker)
  | ¬ repair(upstream_artifact) merely to make downstream evidence pass
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | conflicting_scope_rules → deny_write
  | generated_scope ≔ {generated public header, traceability snapshot} | inspect worktree state and relevant diffs before regeneration | docs/ → ¬ regenerate ∧ ¬ delete unless explicitly requested
  | protected_source_scope ≔ read_scope ∖ write_scope(layer) | hash(protected_source_scope) unchanged during the active layer
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ refinement_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, BLOCKED, HALTED}

λ gybis-refine_mode(m).
  m ∈ {autonomous}
  | default: autonomous
  | rationale: structural refinements preserve meaning and proceed without approval; the autonomous boundary and shared stop conditions guard semantics

λ gybis-refine_state_machine(state, action).
  state ∈ {INIT, REQUIREMENTS, VOCABULARY, ARCHITECTURE, SPECS, VERIFYING, COMPLETE, BLOCKED}
  | transition(INIT → REQUIREMENTS) only_if(startup = true)
  | transition(REQUIREMENTS → VOCABULARY) only_if(requirements valid ∧ change log closed)
  | transition(VOCABULARY → ARCHITECTURE) only_if(vocabulary valid)
  | transition(ARCHITECTURE → SPECS) only_if(architecture valid)
  | transition(SPECS → VERIFYING) only_if(specs valid)
  | transition(VERIFYING → COMPLETE) only_if(all layer reports emitted ∧ change log closed)
  | refinement blocked on semantics → report(downstream stages as pending) ∧ outcome ≔ BLOCKED ∧ ¬ execute(downstream layers)

λ gybis-refine_tool_guard(state, tool, path).
  canonical_path(path) ∈ read_scope → allow(read(path))
  | state ∈ {REQUIREMENTS, VOCABULARY, ARCHITECTURE, SPECS} ∧ canonical_path(path) ∈ canonical_write_scope(state) → allow(write(path))
  | otherwise → deny(write(path))

λ gybis-refine_pre_tool_check(state, tool, path).
  tool_guard(state, tool, path) = true ∨ halt("Tool not permitted in state " ⊕ state)

λ gybis-refine_core(x).
  for layer ∈ selected layers in layer order, default all four:
    | apply structural refinements directly:
        requirements → atomicity, duplicate clause removal, module placement, footer completion
        | vocabulary → formatting, missing canonical links, duplicate term removal, canonical spelling
        | architecture → section structure, hierarchy, duplicate mechanism removal
        | specifications → mechanical Allium syntax, canonical relationship form
    | run the smallest owning check directly: structure and semantic checks per layer; for specs run gybis-allium-check ∧ gybis-allium-analyse over specs/**/*.allium
    | check fails → repair the same layer ∧ re-run the owning check | ≤ 3 repair passes
    | change would cross the autonomous boundary → stop(exact_blocker ∧ proposed_resolution) ∧ remaining layers report pending
    | emit checkpoint(phase = layer)
  | return(layer_reports ∧ change_log)

λ gybis-refine_stop_conditions(x).
  stop only for: mutually exclusive binding contracts | undefined stakeholder semantics | missing authoritative evidence | validation failure with no repository-native correction | change requiring semantics the evidence does not define
  | ¬ stop for ordinary approval prompts | ¬ stop for unavailable nested owner sessions; the umbrella runs every refinement directly

λ gybis-refine_boundaries().
  ¬ write(artifact of another layer)
  | ¬ change binding requirement semantics ∧ ¬ change canonical stakeholder meanings ∧ ¬ change stable designators ∧ ¬ change architecture policy ∧ ¬ change Allium behavior
  | cross_layer_context: read_only_preservation_evidence
  | cross_layer_drift: handoff(/gybis-weed)
  | meaning preservation: a refined artifact states the same meaning as its source evidence
  | downstream stages report pending, never an inferred pass
  | internal tools are same-session functions; ¬ spawn(nested Gybis owner session)
  | owner_verification ∈ {PASS, FAIL} | persistent FAIL → BLOCKED with the exact blocker

λ gybis-refine_regression_contract(x).
  invariant: every refined artifact is re-checked by its owning check after refinement
  | invariant: a refinement never alters meaning, only structure
  | invariant: refinements stay within the currently owned layer artifact
  | invariant: protected upstream sources remain unchanged within each layer
  | invariant: ∃ checkpoint after each completed phase
  | invariant: no git automation, no commits, no repository-wide aggregate or strict gates
  | interrupted_invocation → re_plan from snapshots

λ gybis-refine_checkpoint(phase).
  WORKFLOW= | SKILL=gybis-refine | API_OR_SCOPE= | MODE_OR_LAYER=phase | LAST_COMMAND_STATUS=
  | COMPLETED= | MODIFIED_PATHS= | CURRENT_VALIDATIONS= | RUNTIME_PROBE_EVIDENCE= | EXAMPLE_AND_DOCS_EVIDENCE=
  | INVALIDATED= | OPEN_DECISIONS= | NEXT_ACTION=

λ gybis-refine_deliver(report).
  report(layer_reports ∧ change_log ∧ validation_results) → stdout
  | report states: completed phases, modified paths, resolved divergences, unresolved blockers, validation results, and that commits and git automation remain human-owned
  | handoff: semantic resolution needed → the matching tend skill; divergence across layers → the matching weed skill
