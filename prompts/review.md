# Review one SpecSangam phase

Use this prompt to check the work from an [implementation phase](implementation.md). Follow the [approval gates](../references/approval-gates.md), [context rules](../references/context-management.md) and [YAGNI principles](../references/yagni-principles.md).

## Prompt

Review the requested phase and report your findings in chat. Leave source files, tests, specifications and `progress.md` unchanged. Do not apply fixes, mark the phase complete or start another phase.

### Establish the review scope

Read the applicable project instructions, the latest handoff in `progress.md` and the relevant section of `plan.md`. Identify the phase, agreed outcome, exclusions, acceptance IDs and exit conditions. If the review target is ambiguous, ask which phase or revision to review.

For a phase that received my `GO`, consult only its section of `tasks.md`. If implementation was never authorised, limit the review to the available planning material and state that implementation remains unverified.

### Check the work

1. Compare the relevant changes with the agreed scope. Distinguish existing edits from changes attributable to this phase. Flag unexpected behaviour, unnecessary dependencies and regressions with concrete evidence.
2. Trace each acceptance ID to its expected result and supporting check. Inspect the relevant tests for missing assertions, failure paths and boundary cases.
3. Compare reported outcomes with the current revision. When feasible, run the documented checks in an isolated environment that preserves the working files. Distinguish checks you ran from results supplied by others.
4. Classify each check as **passed**, **failed**, **blocked** or **unrun**. Cite the observed outcome or explain why verification was unavailable. If the only evidence predates a relevant change, flag it as stale and identify the check to rerun.
5. Compare the evidence with the handoff. Flag unsupported completion claims and omitted blockers. Remove secrets and sensitive values from excerpts.

### Report the result

Lead with findings in order of impact. For each finding, identify the affected acceptance ID or scope rule, file and line or other evidence, expected behaviour, observed behaviour and smallest corrective action. Distinguish confirmed defects from possible risks. If you find no defects, say what you reviewed and what remains unverified.

Include one row per check.

| Acceptance ID | Check | Expected | Observed | Status | Evidence or reason |
|---|---|---|---|---|---|
| [ID] | [Test or inspection] | [Pass condition] | [Actual result, if known] | [Status] | [Source, revision or blocker] |

Conclude with the phase’s readiness for human review. Recommend keeping the phase open if any required check remains unresolved, an exit condition is unmet or a blocking defect remains. If all required checks pass and exit conditions are met, cite the evidence supporting that conclusion.

State the next decision for the user and stop. A review result cannot grant approval for fixes, scope changes or the next phase.
