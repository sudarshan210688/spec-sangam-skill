<!--
Copy the section below into tasks.md once per phase in the approved plan.md.
Keep the phase number, outcome and acceptance IDs from the plan. Replace all
placeholders, add rows as needed and remove this comment. Use a level-two
heading for each phase so the agent can read one section at a time.

During execution, use the plan or handoff for the five-line summary after
APPROVE. Wait for a separate GO before opening the approved task section.
-->

## Phase [N] — [Short outcome]

**Outcome** — [Describe the observable change this phase delivers.]

**Entry conditions** — [List required inputs and prior results. Explain how to confirm each prerequisite before changing files.]

**In scope** — [Name the behaviour to implement.]

**Out of scope** — [Name exclusions and existing behaviour to preserve.]

### Tasks in execution order

| Task ID | Action | Affected file or component | Depends on | Acceptance ID |
|---|---|---|---|---|
| P[N]-01 | [Implement one bounded change] | [Relative path or component] | [Prerequisite or none] | [AC-01] |
| P[N]-02 | [Add or adapt a check for that change] | [Test path or verification target] | P[N]-01 | [AC-01] |

### Verification steps

| Acceptance ID | Setup and input | Command or manual steps | Expected result | Evidence to capture |
|---|---|---|---|---|
| [AC-01] | [Starting state and test data] | [Reproducible check] | [Specific pass condition] | [Test name, observed output or report location] |

### Exit and handoff

**Exit condition** — [Identify the required checks and the result needed by any dependent phase.]

- Record each check in `progress.md` as passed, failed, blocked or unrun. Include the observed result and evidence.
- If a required check fails, correct the issue within scope and rerun the affected checks. Keep the phase open while any required check remains unresolved.
- If completing the work requires a scope change, pause and request approval for the revised phase before proceeding.
- Update the handoff with the phase status, changed files, outstanding issues and next decision. Report the result and stop. The next phase requires its own approval sequence.
