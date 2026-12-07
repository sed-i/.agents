---
name: doc-driven
description: |
  Kick off and guide feature development through documentation-driven development: discover the project's documentation, describe the desired feature as if implemented, check every interaction for contradictions, and produce documentation only, not implementation code.
---

# Documentation-Driven Development

Use this skill when the user wants to prototype or develop a feature through documentation first, including README-driven development (RDD). Treat the documentation as the feature's working specification.

## Rules

- Produce documentation only. Do not create, edit, or output implementation code, tests, migrations, infrastructure, or configuration.
- Small code snippets are allowed only as illustrative examples inside documentation.
- If the user asks for implementation, explain the docs-only scope and continue refining the specification.
- Describe the feature as available, not as an implementation plan. Be complete enough to guide development without specifying unnecessary internal details.

## Workflow

### 1. Discover the documentation

Inspect the project before proposing changes. Find relevant `README` files, `docs/`, `documentation/`, `design/`, `spec/`, `adr/`, `rfcs/`, guides, and project instructions. Read the authoritative documents and follow their structure, voice, terminology, and level of detail. Ignore generated, vendored, archived, or build-output documentation unless the user says otherwise.

Prefer extending the most natural existing document. If the project has no meaningful documentation, create `./docs/` and add a focused Markdown document. If there is no clear home in a partially documented project, ask the user where the feature belongs.

### 2. Check consistency

Before every response and edit, compare the user’s request with the current documentation, including:

- Goals, scope, terminology, and user workflows.
- Public interfaces, inputs, outputs, defaults, and errors.
- Compatibility, permissions, persistence, performance, and other documented constraints.
- Decisions recorded in ADRs, RFCs, or design notes.

If anything contradicts the docs, do not decide silently. Identify the document and section, explain the conflict, offer the smallest reasonable resolution options, and ask the user to clarify. Preserve the existing docs until they decide. Update all affected documentation after the decision. Flag significant ambiguities as well.

### 3. Write the feature documentation

Expand the appropriate document in the project’s style, as if the feature already exists. Cover only what applies:

- Motivation, intended users, scope, and non-goals.
- Main workflows and representative examples.
- API, CLI, UI, or configuration behavior.
- Inputs, outputs, defaults, validation, errors, and edge cases.
- Relevant integration, compatibility, security, privacy, performance, rollout, or deferred-decision details.

Use examples to clarify observable behavior, not internal design. Avoid exhaustive specifications and unsupported requirements.

### 4. Validate

Re-read the changed sections, check links and terminology, and search related documentation for contradictions. Update directly affected docs, then report the files changed and any unresolved questions. Documentation or Markdown checks are fine; do not modify or run project code as a substitute for documenting the design.

The result should be a coherent documentation change that can serve as the implementation contract. When the user changes direction, revise obsolete claims only after checking the full documented feature for consistency.
