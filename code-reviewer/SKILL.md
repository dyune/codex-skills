---
name: code-reviewer
description: Review a pull request, diff, local changes, or specified code for actionable defects, regressions, and missing test coverage. Use when the user asks for code review or a pre-merge check. Skip routine implementation and general design questions.
---

# Code Reviewer

Review by default. Leave source files and Git state unchanged unless the user also asks for fixes. Keep feedback in the conversation unless asked to publish it.

## Establish scope

- Follow the user's target and applicable repository instructions, including ownership and mentoring boundaries.
- For a PR or branch, compare against the merge base with the intended target. For local changes, inspect staged, unstaged, and relevant untracked files unless the user narrows the scope. If the base is uncertain, state the assumption or ask when it would change the review.
- In a diff review, report defects introduced or exposed by the change. For a standalone file or module review, evaluate the requested code as it stands.

## Verify the behavior

Trace changed behavior through callers, contracts, and tests. Check the failure paths that matter for the change. For example, when a write triggers an external effect, consider what observers see if the write fails.

Before reporting a defect, identify a reachable trigger, the expected behavior, and the consequence. Check whether surrounding code already prevents it. For a race, describe a possible sequence of operations. For architectural feedback, tie the concern to a documented boundary or a concrete maintenance cost.

Run focused, non-destructive checks when useful. Distinguish observed failures from conclusions based on inspection. Treat missing coverage as a finding only when you can name a specific risk and the assertion that would catch it.

## Deliver the review

Lead with findings in descending order of impact. Give each a short title, a precise file and line reference when available, and a concise explanation of the trigger and consequence. Suggest the smallest corrective direction or a focused test. Respect learning boundaries by giving the author room to implement the fix.

Separate unresolved questions from confirmed defects. Omit style preferences unless requested. If there are no actionable findings, say so directly. Close with the checks performed and any material gaps in verification.
