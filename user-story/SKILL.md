---
name: user-story
description: Turn a natural-language feature request into a user story with testable acceptance criteria informed by the repository’s architecture documents. Use when asked to draft or refine a story, backlog item, or acceptance criteria. Skip requests solely to implement a feature.
---

# User Story

Identify the actor, desired outcome, and reason from the request and conversation. If no feature was supplied, ask for a brief description. Return the draft in chat unless the user specifies another destination. Drafting alone does not authorize implementation, repository edits, or ticket creation.

## Check the repository before drafting

- Locate the repository root and the affected module. Read applicable AGENTS.md instructions and follow documentation links in relevant READMEs.
- Search filenames and document contents across the repository, including local untracked docs. Look for ARCHITECTURE.md, design documents, architecture decision records (ADRs), and feature-specific terms. Check both shared and module-level docs. Skip generated and vendor trees.
- Read the sections that govern the requested behavior. Check decision status, scope, and explicit supersession. Distinguish current constraints from proposals and planned capabilities from shipped behavior.
- If the feature changes an existing decision, preserve the requested outcome and flag the change with a source. If competing interpretations affect acceptance, state the decision needed and keep disputed behavior conditional. Never silently drop the feature or assume approval of a new policy.
- If the repository is inaccessible or no relevant documentation is found, say which applies and draft from the request. Do not invent sources or project rules.

## Write the story

Use the user's or repository's story format when available. Otherwise provide the following in order.

1. **Title** — name the outcome in the project's vocabulary.
2. **User story** — “As a [role], I want [capability] so that [benefit].” Keep one coherent user goal.
3. **Acceptance criteria** — number scenarios AC1, AC2, and so on. Use Given for the starting state, When for the action, and Then for an observable, pass-or-fail result. Cover the main success path and relevant boundaries or failures. Include what must remain unchanged after rejection when it matters.
4. **Architecture notes** — link each material constraint or conflict to the repository file and heading or line that supports it. Identify which criteria it affects. Keep internal design choices here unless they are explicit acceptance requirements.
5. **Assumptions and open questions** — include only unresolved choices that could change scope or expected results. Omit this section when empty.

Check that every requested outcome has a criterion or a clearly identified open decision. Remove duplicate scenarios, implementation tasks, and unsupported requirements such as invented time limits or permissions. A tester should be able to tell whether each criterion passed.
