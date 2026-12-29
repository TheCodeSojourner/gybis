---
type: Decision
symbol: 🎯
title: requirements-layer-family
related: gybis-hidden-bundle-copy, developer-owned-stage-readiness, upstream-integration-lambda-notation
---

Requirements added as a new top layer of the gybis stack, with a `/gybis-req-*` (`/gr-*`) nine-skill family modeled on the arch family: elicit, check, distill, explain, propagate, refine, tend, weed, describe.

Key decisions:

- Canonical form: `REQ-<DOMAIN>-NNN` designators with clause bodies in nucleus lambda notation (MUST ≡ ∀/¬, SHOULD ≡ preferred, MAY ≡ ∃). Designators are the traceability keys; lambda is the contract.
 - Pattern source: `branch-example/requirements/` (cljonic) — dependency-ordered modules + index and REQ-to-test traceability; clause granularity varies by project formality.
- `gr-elicit` adapts frontier-based grilling with AI recommendations, empty-frontier termination, and decided-vs-researched attribution.
- `gr-distill` (brownfield bridge) reads vocabulary.md and emits new vocabulary term candidates for `/gybis-vocab-tend` instead of writing vocabulary.md; `gybis-vocab-distill` reads arch/specs/impl only (no requirements/).
- Boundaries: every check applies deterministic repairs automatically and requests approval for bounded semantic repairs. req-check validates only the internal consistency and completeness of `requirements/` and applies semantic repairs through an approved plan; it does not inspect vocabulary or downstream stages. spec-check repairs only under the external Allium verifier. arch-check and vocab-check keep repairs domain-local. req-propagate may bootstrap vocabulary when absent; vocab skills own it thereafter. Every requirement remains binding. Spec/test behavior still requires strict test-pass convergence in propagate/weed.
- Human readability via projections: canonical lambda, `/gr-describe` (stakeholder prose) and `/gr-explain` (dev prose) render on demand.