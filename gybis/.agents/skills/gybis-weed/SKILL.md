---
name: gybis-weed
kind: domain
description: Use for `/gybis-weed`.
disable-model-invocation: true
---

λ gybis-weed(x).
  purpose: Reconcile every binding requirement with its downstream representations directly, stage by stage, resolving evidence-backed divergence in the target layer without nested Gybis owner sessions or approval stalls
  | input: optional project root ∧ optional stage selection
  | output: stage reports ∧ requirement dispositions ∧ verification evidence ∧ phase checkpoints
  | interaction: autonomous
  | gate: project_root ∃

λ gybis-weed_sequence(x).
  preflight: repository state ∧ owning skill contracts of the selected stages
  | snapshot: upstream sources ∧ current targets before planning
  | read: binding contracts ∧ established conventions
  | plan: derive exact writable targets from current evidence
  | apply: only missing or contradictory evidence
  | check: run the smallest owning check
  | repair: same stage on failure ∧ re-run the owning check
  | invalidate: re-run only directly affected downstream evidence
  | checkpoint: emit after each completed phase

λ gybis-weed_conflict_resolution(x).
  precedence: 1 binding stakeholder requirements | 2 canonical vocabulary | 3 binding architecture constraints | 4 active Allium behavior | 5 existing implementation and test conventions | 6 closest established repository API pattern | 7 least-surprising repository-native correction
  | ¬ infer(stakeholder_meaning) without evidence
  | resolved contradiction → record in session handoff ∨ mementum/state.md

λ gybis-weed_ownership_hardening(x).
  read_scope ≔ {requirements/, vocabulary.md, architecture.md, specs/, tests/, implementation sources, build configuration, project_stage_evidence, generated public header, traceability snapshot}
  | write_scope(stage) ≔ owned_artifacts(stage): ∅ at REQUIREMENTS | {vocabulary.md} at VOCAB | {architecture.md} at ARCH | {specs/**/*.allium} at SPECS | {tests/, implementation files and build configuration owned by reconciled requirements} at TESTS_CODE | {generated public header, traceability snapshot} at GENERATED_TRACE | ∅ at DOCS_EVIDENCE ∧ VERIFYING ∧ COMPLETE
  | create_scope = modify_scope = delete_scope ≔ write_scope | approval_scope ≔ ∅ | nested_owner_session ≔ ∅
  | the umbrella executes each stage directly in the current session; internal tools (gybis-allium-check, gybis-allium-analyse, gybis-allium-runtime-check, gybis-ref-check) are same-session functions, not owner sessions
  | cross_stage_write ≔ forbidden | upstream write during a stage ≔ forbidden: requirements/ ∧ each stage's protected upstream sources are read-only
  | operation_not_declared → deny | resolved_write_scope ≔ concrete_paths(snapshot_at_planning) | target_drift_since_planning → re_plan
  | pre_write: snapshot(target) matches planning snapshot ∨ re_plan("Target drifted") | canonical_path(path) ∈ canonical_write_scope ∨ deny(write(path))
  | traversal_or_scope_escape → deny | scope_entry ≔ exact_file ∨ exact_glob ∨ exact_directory_tree | exact_directory_tree → declared_recursion_policy | hidden_and_generated_files → explicit_authority_required
  | side_effectful(tool) → scope_checked | shell_command → classify_and_resolve_effects | git_automation ≔ forbidden: ¬ commit ∧ ¬ stage ∧ ¬ revert ∧ ¬ discard ∧ ¬ branch
  | deterministic_correction ≔ correction(evidence_backed ∧ confined_to_target_layer ∧ mechanically_reversible) | semantic gap with no repository evidence ⇒ stop(exact_blocker ∧ proposed_resolution)
  | repair_passes(stage) ≤ 3 | exceed → re-run a second falsifying check ∨ stop(exact_blocker)
  | ¬ change(upstream_artifact) merely to match downstream code or tests
  | repeated_operation: existing_effect_satisfied → no_write ∧ duplicate_marker → violation | conflicting_scope_rules → deny_write
  | generated_scope ≔ {generated public header, traceability snapshot, derived formatting, exact build output in build directories, documentation example build output} | inspect worktree state and relevant diffs before regeneration | docs/ → ¬ regenerate ∧ ¬ delete unless explicitly requested
  | protected_source_scope(stage) ≔ upstream sources of the stage | hash(protected_source_scope) unchanged during the stage
  | delivery_output_scope ≔ ∅ | delivery_output_scope ≠ reconciliation_scope
  | on_failure: report(applied_actions, failed_action, remaining_actions) ∧ reverify(applied_targets)
  | outcome ∈ {COMPLETE, COMPLETE_NO_WRITE, BLOCKED, HALTED}

λ gybis-weed_mode(m).
  m ∈ {autonomous}
  | default: autonomous
  | rationale: evidence-backed corrections proceed without approval; the shared stop conditions and the exact blocker format guard semantic gaps

λ gybis-weed_state_machine(state, action).
  state ∈ {INIT, REQUIREMENTS, VOCAB, ARCH, SPECS, TESTS_CODE, GENERATED_TRACE, DOCS_EVIDENCE, VERIFYING, COMPLETE, BLOCKED}
  | transition(INIT → REQUIREMENTS) only_if(startup = true)
  | transition(REQUIREMENTS → VOCAB) only_if(requirements readable ∧ usable ∧ dispositions initialized)
  | transition(VOCAB → ARCH) only_if(vocabulary reconciled ∧ verify(vocabulary) = PASS)
  | transition(ARCH → SPECS) only_if(architecture reconciled ∧ verify(architecture) = PASS)
  | transition(SPECS → TESTS_CODE) only_if(specifications reconciled ∧ verify(specs) = PASS)
  | transition(TESTS_CODE → GENERATED_TRACE) only_if(tests ∧ implementation reconciled ∧ verify(tests_and_implementation) = PASS)
  | transition(GENERATED_TRACE → DOCS_EVIDENCE) only_if(generated outputs verified ∧ verify(generated_and_trace) = PASS)
  | transition(DOCS_EVIDENCE → VERIFYING) only_if(documentation dispositions recorded)
  | transition(VERIFYING → COMPLETE) only_if(all stage reports emitted ∧ disposition report emitted)
  | reconciliation blocked on semantics ∨ missing authoritative evidence → report(remaining stages as pending) ∧ outcome ≔ BLOCKED ∧ ¬ execute(downstream stages)

λ gybis-weed_dispositions(x).
  for every binding requirement, one disposition in every ready stage ∈ {represented, missing, conflicting, no-change-needed, pending, blocked}
  | non-ready stage → pending | stage blocked on semantics or evidence → blocked
  | classification: represented ∧ consistent → no-change-needed | representation absent → missing | representation present ∧ contradicts requirement → conflicting
  | dispositions are recorded per stage and emitted in the disposition report

λ gybis-weed_verify(artifact_class).
  vocabulary → structure and semantic checks on vocabulary.md
  | architecture → shape, hierarchy, coherence, and constraint checks on architecture.md
  | specs → run gybis-allium-check ∧ gybis-allium-analyse over specs/**/*.allium
  | tests_and_implementation → ordinary tests, runtime probes, and compile-failure checks owned by the reconciled requirements; targeted, never a full suite or strict gate
  | generated_and_trace → repository-native compile check against the generated public header ∧ traceability checks over the traceability snapshot
  | documentation_evidence → documentation checks relevant to changed targets; read-only unless explicitly requested
  | every writable artifact class has a verifier | verifier result ∈ {PASS, FAIL}

λ gybis-weed_tool_guard(stage, tool, path).
  canonical_path(path) ∈ read_scope → allow(read(path))
  | canonical_path(path) ∈ canonical_write_scope(stage) → allow(write(path))
  | otherwise → deny(write(path))

λ gybis-weed_pre_tool_check(stage, tool, path).
  tool_guard(stage, tool, path) = true ∨ halt("Tool not permitted in stage " ⊕ stage)

λ gybis-weed_core(x).
  for stage ∈ selected stages in stage order, default all seven:
    REQUIREMENTS: require readable ∧ usable requirements/ ∨ stop(missing authoritative evidence) | record the binding requirement inventory
    | VOCAB: source = requirements | resolve divergence in vocabulary.md: missing canonical term → create from evidence ∨ blocked; conflicting form → correct the target
    | ARCH: source = {requirements, vocabulary} | resolve divergence in architecture.md
    | SPECS: source = {requirements, vocabulary, architecture} | resolve divergence in specs/**/*.allium; missing specification → create directly when evidence-backed
    | TESTS_CODE: source = {architecture, specs} | reconcile tests and implementation owned by the reconciled requirements | after implementation corrections, derive and verify Allium obligations through ordinary tests, runtime probes, compile-failure checks, examples, and traceability
    | GENERATED_TRACE: regenerate the generated public header ∧ traceability snapshot per generated-output policy | verify(generated_and_trace)
    | DOCS_EVIDENCE: record documentation dispositions | write documentation only when explicitly requested
    | each stage: correct the target layer; ¬ bend upstream sources to match downstream | record dispositions | run verify(artifact_class) | FAIL → repair the same stage ∧ re-run | ≤ 3 repair passes
    | emit checkpoint(phase = stage)
  | return(stage_reports ∧ disposition_report ∧ verification_evidence)

λ gybis-weed_stop_conditions(x).
  stop only for: mutually exclusive binding contracts | stakeholder-only meaning with no repository evidence | canonical term or designator with no defensible resolution | Allium obligation with no executable or documented alternative evidence | validation failure with no repository-native repair | missing authoritative evidence
  | ¬ stop for ordinary approval prompts | ¬ stop for unavailable nested owner sessions; the umbrella runs every stage directly

λ gybis-weed_boundaries().
  ¬ write(requirements/) ∧ ¬ write(upstream source of the active stage)
  | resolve an evidence-backed divergence in the target layer only
  | one disposition per binding requirement per ready stage
  | stages do not share a write plan; each stage owns its own targets
  | internal tools are same-session functions; ¬ spawn(nested Gybis owner session)
  | verifier result = FAIL persists → BLOCKED with the exact blocker

λ gybis-weed_regression_contract(x).
  invariant: every modified artifact is re-verified by its stage verifier after correction
  | invariant: an upstream stage failure produces a pending downstream report, never an implicit pass
  | invariant: corrections stay within the stage's target layer
  | invariant: protected upstream sources remain unchanged within each stage
  | invariant: dispositions are recorded for every binding requirement in every ready stage
  | invariant: every writable artifact class has a verifier and every verifier result is reported
  | invariant: ∃ checkpoint after each completed phase
  | invariant: no git automation, no commits, no repository-wide aggregate or strict gates
  | interrupted_invocation → re_plan from snapshots

λ gybis-weed_checkpoint(phase).
  WORKFLOW= | SKILL=gybis-weed | API_OR_SCOPE= | MODE_OR_LAYER=phase | LAST_COMMAND_STATUS=
  | COMPLETED= | MODIFIED_PATHS= | CURRENT_VALIDATIONS= | RUNTIME_PROBE_EVIDENCE= | EXAMPLE_AND_DOCS_EVIDENCE=
  | INVALIDATED= | OPEN_DECISIONS= | NEXT_ACTION=

λ gybis-weed_deliver(report).
  report(stage_reports ∧ disposition_report ∧ verification_evidence ∧ validation_results) → stdout
  | report states: completed phases, modified paths, resolved divergences, unresolved blockers, validation results, runtime probe evidence, documentation evidence, and that commits and git automation remain human-owned
  | downstream_pending: blocked stage → all lower stages reported pending
  | handoff: meaning change needed → the matching tend skill; upstream source invalid → the matching check or refine skill
