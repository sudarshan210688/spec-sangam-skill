# YAGNI principles

YAGNI means “You Aren’t Gonna Need It”. In SpecSangam, build the simplest solution that meets the approved phase’s acceptance criteria and preserves existing behaviour outside its scope.

## Decide what belongs in the phase

Before adding a feature, dependency or abstraction, identify the confirmed requirement it serves. Ask what would fail if the change were omitted.

| If the change… | Action |
|---|---|
| Satisfies an approved acceptance criterion | Implement it after `GO` and verify the result. |
| Is necessary for correctness or an existing project constraint | Include the smallest sufficient change within scope. Explain the dependency when it affects the approach. |
| Supports only a possible future use case | Leave it out. Record it only if the user wants it tracked. |
| Changes an agreed exclusion, external interface or intended behaviour beyond the current phase | Pause and follow the [approval gates](approval-gates.md) for the revised scope. |

## Apply YAGNI throughout the workflow

- **Clarification.** Ask about the user’s current problem. Keep suggestions separate from confirmed requirements.
- **Planning.** Give each task an observable outcome. Keep later phases out of the current implementation, even when their requirements are already known.
- **Implementation.** Reuse existing functions, libraries and project conventions where they fit. Add a dependency only when it solves a current need and its maintenance cost is justified.
- **Refactoring.** Limit cleanup to what the approved change requires. Preserve unrelated edits. Do not remove existing features merely because the current phase does not use them.
- **Verification.** Keep necessary input checks, error handling, security controls and regression tests. If a required check fails, keep the phase open and fix the issue within scope where possible.

## Example — CSV duplicate checker

The [README example](../README.md) calls for exact ID comparison and reporting both row numbers. The input file must stay unchanged.

| Decision | Reason |
|---|---|
| Track the first row where each ID appears. | A set of IDs alone cannot tell the user where the first occurrence was. |
| Test unique IDs and a repeated ID on rows 2 and 5. | These checks demonstrate the agreed behaviour and catch row-number errors. |
| Keep the comparison case-sensitive. | Treating `TC-01` and `tc-01` as equal would change the agreed matching rule. |
| Leave out automatic fixes, a graphical interface and database storage. | The user needs a report from one CSV. None of these additions is needed to produce it. |

If the user later requests automatic fixes, clarify how to handle duplicate rows and protect the source file. Revise the scope, obtain `APPROVE`, present the five-line summary and wait for a separate `GO`.

## Before handing off

Review the changes against the approved tasks. Check that each changed file serves a current requirement, the acceptance checks have recorded outcomes and unrelated behaviour is preserved. Write a [short handoff](context-management.md) in `progress.md` and stop at the phase boundary.
