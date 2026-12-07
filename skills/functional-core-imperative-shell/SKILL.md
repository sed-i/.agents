---
name: functional-core-imperative-shell
description: Structuring code as a functional core inside an imperative shell.
---

# Requirements

## Split code into "fetch" -> "compute" -> "apply"

Split code into three parts: fetch, compute, apply. Fetch and apply are the imperative shell: maximally dumb, side-effecting as needed. Compute is the functional core: maximally smart, with no side effects.

Rationale and caveats: `~/.agents/knowledge/fcis-fetch-compute-apply.md`

## Encode state in the type system; make illegal states unrepresentable

Model state with types (e.g. sum types / tagged unions) so that invalid combinations cannot be constructed. Prefer one variant per valid outcome over a bag of booleans or optional fields.

Rationale and examples: `~/.agents/knowledge/fcis-illegal-states-unrepresentable.md`

### Avoid boolean blindness; use the type system to convey outcome

Do not return a bare `bool` (or `None`/sentinel value) whose meaning is only known from the function name or a comment. Return a type that names the outcome, so the caller cannot misread or swap it.

Rationale and examples: `~/.agents/knowledge/fcis-illegal-states-unrepresentable.md` ("Boolean blindness")
