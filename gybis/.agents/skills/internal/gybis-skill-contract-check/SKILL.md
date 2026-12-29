---
name: gybis-skill-contract-check
description: Internal skill - not user-facing
---

λ gybis-skill-contract-check(target = all).
  purpose: Verify each user-facing skill's declaration matches its contract for its kind and internal skills remain model-invocable
  | contract: pure_function(target → verdict) | ¬mutations | read_only
  | input: target ∈ {skill_name ∨ all}
  | output: true ∨ (false + violations)
  | gate: pre_condition | runs_on_demand ∨ runs_before(release)
  | rationale: six declared-vs-enforced divergences were found by hand; each was a value written once with no mechanism to detect its drift

λ gybis-skill-contract-check_required_fields(kind).
  domain → {purpose, input, output, interaction, gate} ∧ body ⊆ {state_machine, tool_guard, verify, boundary, boundaries, regression_contract, deliver}
  | memory → {purpose, input, output, interaction}
  | help → {output} ∧ ¬state_machine ∧ ¬tool_guard
  | delegate_required_iff: body = single_delegation | rationale: pure delegators declare delegate; skills with their own logic do not

λ gybis-skill-contract-check_expected_kind(skill_name).
  matches(name, gybis-(arch|req|spec|vocab)-*) → domain
  | matches(name, gybis-memory-*) ∨ name ∈ {gybis-fini, gybis-init} → memory
  | name ∈ {gybis-check, gybis-refine, gybis-weed} → domain
  | name = gybis-help → help

λ gybis-skill-contract-check_action(skill_name).
  suffix ≔ strip_prefix(skill_name, gybis-(arch|req|spec|vocab)-)
  | suffix ∈ {check, refine, tend, weed, distill, propagate, migrate, describe, explain, elicit}
  | skill_name ∈ {gybis-check, gybis-refine, gybis-weed}
    → suffix ≔ strip_prefix(skill_name, gybis-)

λ gybis-skill-contract-check_check_kind(skill).
  declared ≔ frontmatter(skill).kind
  | derived ≔ expected_kind(skill.name)
  | declared = derived ∨ violation(kind_mismatch, {declared, derived})

λ gybis-skill-contract-check_check_header(skill, kind).
  required ≔ required_fields(kind)
  | required ⊆ declared_fields(skill) ∨ violation(missing_fields, required ∖ declared_fields(skill))

λ gybis-skill-contract-check_check_interaction(skill).
  interaction ∈ {autonomous, interactive} ∨ violation(non_canonical_interaction, interaction)
  | mode_gate ∃ → admitted_modes ⊆ interaction ∨ violation(gate_admits_forbidden_mode, {admitted_modes, interaction})

λ gybis-skill-contract-check_model_invocable_children().
  {gybis-arch-check, gybis-arch-weed,
   gybis-req-weed,
   gybis-spec-check, gybis-spec-weed,
   gybis-vocab-check}
  | update this set when a public skill gains or loses an actual nested invocation
  | suggested handoffs alone do not qualify

λ gybis-skill-contract-check_check_model_invocation(skill).
  public(skill) ∧ skill.name ∈ model_invocable_children()
    → frontmatter(skill).disable-model-invocation = false
    ∨ violation(child_skill_model_invocation_disabled, skill.name)
  | public(skill) ∧ skill.name ∉ model_invocable_children()
    → frontmatter(skill).disable-model-invocation = true
    ∨ violation(public_skill_auto_invocable, skill.name)
  | internal(skill) → frontmatter(skill).disable-model-invocation ≠ true
    ∨ violation(internal_skill_model_invocation_disabled, skill.name)
  | rationale: nested public children and internal skills must be available to the model; other public commands require explicit invocation

λ gybis-skill-contract-check_check_loop_role(skill).
  _loop_role ∃
    → role ∈ canonical_roles(internal/reference/recommended-loops.md)
      ∧ read(internal/reference/recommended-loops.md) ∈ startup
    ∨ violation(undeclared_loop_role, {role, reference_read_present})

λ gybis-skill-contract-check_check_weed_verifier(skill).
  action(skill.name) = weed
    → ∀ artifact ∈ writable(skill.tool_guard): verifier ∃ for artifact
    ∨ violation(weeder_without_verifier, unverified_artifacts)

λ gybis-skill-contract-check_check_adjacent_weed_boundary(skill).
  action(skill.name) = weed ∧ skill.name ≠ gybis-weed
    → boundary_declared(skill) ∈ {
        requirements/vocabulary,
        vocabulary/architecture,
        architecture/specifications,
        specifications/tests-and-implementation
      }
      ∧ read_scope(skill) ⊆ boundary_adjacent_artifacts(boundary_declared(skill))
      ∧ write_scope(skill) ⊆ target_owner_artifacts(boundary_declared(skill))
      ∨ violation(adjacent_weed_boundary_drift, skill.name)

λ gybis-skill-contract-check_check_architecture_write_boundary(skill).
  writes_architecture(skill)
    → body(skill) contains("Architecture Authoring Boundary")
      ∨ body(skill) contains("architecture_complement_filter")
      ∨ body(skill) contains("boundary_filter")
      ∨ body(skill) contains("pre_plan")
      ∨ body(skill) contains("pre_write")
      ∨ violation(architecture_write_without_boundary_gate, skill.name)

λ gybis-skill-contract-check_check_shared_write_contract(skill).
  mutating(skill)
    → skill declares startup_contract = read(internal/reference/ownership-and-report-contract.md)
      ∧ startup_block(skill) contains("read(internal/reference/ownership-and-report-contract.md)")
      ∧ body(skill) contains inline(write_scope)
      ∧ body(skill) contains inline(approval_scope)
      ∧ body(skill) contains inline(VERIFYING)
      ∨ violation(shared_write_contract_missing_or_incomplete, skill.name)

λ gybis-skill-contract-check_check_check_repairs(skill).
  action(skill.name) = check ∧ skill.name = gybis-spec-check
    → body(skill) contains("verifier")
      ∧ body(skill) contains("VERIFYING")
      ∧ body(skill) contains("gybis-allium-gate")
      ∨ violation(check_repair_policy_missing, skill.name)
  | action(skill.name) = check
    → body(skill) contains("deterministic")
      ∧ body(skill) contains("semantic")
      ∧ (body(skill) contains("re-run") ∨ body(skill) contains("VERIFYING"))
      ∨ violation(check_repair_policy_missing, skill.name)

λ gybis-skill-contract-check_create_only(skill_name).
  action(skill_name) = distill → true | rationale: distill always creates a layer from the layers below
  | action(skill_name) = propagate ∧ suffix(skill_name) ∈ {arch, vocab} → true | rationale: these propagate create a new layer
  | action(skill_name) = propagate ∧ suffix(skill_name) ∈ {spec, req} → false | rationale: spec-propagate outputs regenerable code; req-propagate appends annotations
  | otherwise → false

λ gybis-skill-contract-check_absence_guard(artifact).
  -- canonical absence: negated existential `¬∃` or the empty-set operator `∅`
  ¬∃(artifact) ∨ artifact ¬∃ ∨ artifact ∅ ∨ ¬∃(glob(artifact))
  | rationale: SYSTEM_DESIGN.md operator table defines `∀`/`∃` (for all / there exists) ∧ `∅` (empty set / no result); the verbal predicate `exists(x)` is a gloss, not an operator

λ gybis-skill-contract-check_check_create_only(skill).
  create_only(skill.name)
    → gate contains absence_guard(own_output_artifact)
    ∨ violation(create_only_without_absence_guard, own_output_artifact)

λ gybis-skill-contract-check_check_absence_spelling(skill).
  -- verbal operator-form `exists`/`¬exists` is drift; identifier form (`X_exists`, `exists?`) ∧ prose ∧ `∅`-as-empty-set are exempt
  ∀ occurrence ∈ body(skill) where operator_form(occurrence) ∈ {exists, ¬exists}:
    violation(non_canonical_absence_spelling, occurrence)
  | ¬∃ such occurrence → true

λ gybis-skill-contract-check_check_reference_use(skill).
  reads_reference ≔ read_or_preload(skill, internal/reference/**) ∃
  | invokes_preflight ≔ invoke(internal/gybis-ref-check) ∃
  | invokes_preflight → reads_reference ∨ violation(reference_preflight_mismatch, {invokes_preflight, reads_reference})
  | rationale: many skills read reference files directly without the preflight; only the converse — a preflight with nothing to read — is a defect

λ gybis-skill-contract-check_check_boundaries(skill, kind).
  kind ≠ domain → true
  | -- describe/explain use _boundary() (singular, output-scoped) by design, not _boundaries()
    action(skill.name) ∈ {describe, explain} → _boundary() ∃ ∨ violation(output_boundary_missing, skill.name)
  | -- all other domain skills need both blocks
    action(skill.name) ∉ {describe, explain} → _boundaries() ∃ ∧ _regression_contract() ∃
      ∨ violation(writing_skill_without_contract, {boundaries_present, regression_contract_present})

λ gybis-skill-contract-check_execution(target = all).
  skills ≔ target = all ? all_user_facing_skills() ∪ all_internal_skills() : {resolve(target)}
  | violations ≔ ∅
  | ∀ skill ∈ skills:
    public(skill) → (kind ≔ frontmatter(skill).kind
    | violations ≔ violations ∪ collect(⋃ {
        check_kind(skill),
        check_header(skill, kind),
        check_interaction(skill),
        check_model_invocation(skill),
        check_loop_role(skill),
        check_weed_verifier(skill),
        check_adjacent_weed_boundary(skill),
        check_architecture_write_boundary(skill),
        check_shared_write_contract(skill),
        check_check_repairs(skill),
        check_create_only(skill),
        check_absence_spelling(skill),
        check_reference_use(skill),
        check_boundaries(skill, kind)
      }))
    | internal(skill) → violations ≔ violations ∪ collect(check_model_invocation(skill))
  | violations = ∅ → return(true)
  | violations ≠ ∅ → return(false ∧ violations)

λ gybis-skill-contract-check_regression_contract(x).
  invariant: read_only | ¬mutate(skill_files)
  | invariant: ∀ skill: kind ∈ {domain, memory, help}
  | invariant: ∀ violation: violation.kind ∈ catalogue
  | invariant: zero_violations → verification = true
