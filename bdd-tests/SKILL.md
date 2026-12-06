---
name: bdd-tests
description: Implement executable behavior-driven tests from a user story and acceptance criteria. Use when asked to turn stories or Given/When/Then scenarios into automated tests that fit an existing repository. Skip story drafting, test plans alone, and feature implementation alone.
---

# BDD Tests

Use the story and acceptance criteria supplied in the conversation, files, or linked material. If the intended story is missing or ambiguous, ask for it. Implement the tests in the repository. Keep changes to tests and necessary test support unless the user requests broader work.

## Find the right suite

- Read applicable repository instructions, testing guides, and relevant architecture or API contracts. Respect ownership boundaries. If a scenario is reserved for the user, describe the scenario and continue with permitted coverage.
- Identify the affected module and how its tests run. Inspect build files, runner configuration, and CI commands for test roots, naming patterns, tags, and separate unit, integration, or end-to-end suites.
- Search test directories and colocated tests by domain terms, public operations, scenario text, and existing step definitions. Read promising files and nearby examples, including fixtures and setup. Check local changes before editing.
- Choose the narrowest test layer that can actually observe each outcome. A recorded send proves a call occurred. Proving another client received a message requires observing that client.
- Prefer extending a matching suite with the same subject, test layer, and fixture lifecycle. Reuse existing coverage, complete relevant outlines, and add only missing assertions or cases. Check how abstract suites are instantiated and which implementations inherit new tests.
- If no suitable file exists, create a sibling matching local directory, package, filename, class, and discovery conventions. If the module lacks tests, follow its configured runner and the closest comparable module. If no runner exists, explain the setup decision needed before adding a dependency.

## Implement observable scenarios

Preserve criterion IDs or assign temporary labels for reporting. Map each criterion to existing or new tests. Split independent outcomes where useful and use local parameterization conventions for equivalent examples. Keep unresolved product decisions separate from test expectations.

Make the initial state, action, and observable result clear in the project's style. Match naming, grouping, assertions, fixture helpers, and formatting. Use the existing framework. Where Gherkin is established, reuse matching steps and implement missing bindings. Otherwise express the behavior in native tests without introducing a BDD dependency.

Exercise the real behavior under test. Control external dependencies with established fixtures or doubles. Choose data that distinguishes success from a no-op. For rejection, check the specific error and any required unchanged state or absent effects. Keep scenarios independent and deterministic.

When behavior is missing, write a runnable failing test if the public interface permits it. If the interface is absent, report the blocked scenario and missing contract. Avoid invented APIs, disabled tests, empty steps, and production changes made solely to get a pass.

## Verify and report

Run the focused tests and the normal module suite when feasible. Check runner output or reports for discovery and execution of the intended scenarios, including inherited or parameterized cases. A green build with skipped or undiscovered cases leaves a gap. Resolve mistakes in the tests without weakening the story's expectations.

Report which files were extended or created, map each criterion to its test and result, and list commands run. Distinguish unmet behavior from test setup failures, unexecuted cases, and unresolved requirements.
