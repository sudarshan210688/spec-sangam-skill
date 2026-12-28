# Sample requirement — Find duplicate test case IDs

Use this example to try the [SpecSangam interview](../prompts/clarify.md) in a disposable project folder. Start with the brief below. Keep the sample data and expected results handy for the interview.

## Copy this brief into your agent

```text
Use SpecSangam to plan a small tool for our QA team.

We combine test cases from several testers into one CSV before importing
them into our test management system. Sometimes two different test cases
have the same ID. I want to find those conflicts before import.

Check one local CSV and tell me which IDs repeat and where they occur.
Leave the original file unchanged. We will correct the IDs ourselves.
We do not need a graphical interface or a database.

Ask me 15 clarification questions, one at a time. Recommend an option
and explain the trade-offs. Show me each planning document for approval
before creating the next. Stop after planning and wait for phase approval.
```

## Synthetic input

The header counts as row 1. Each record in this example occupies one line.

```csv
test_case_id,title
TC-01,Sign in with valid credentials
TC-02,Reject an expired password
tc-01,Request a password reset
TC-01,Sign out of an active session
```

## Expected results for the example

When the agent asks about matching rules, choose exact, case-sensitive comparison. Compare only the ID column. Different titles do not make repeated IDs unique.

| ID | Rows | Expected result |
|---|---|---|
| `TC-01` | 2 and 5 | Report one duplicate group with both row numbers. |
| `TC-02` | 3 | Omit from the duplicate report. |
| `tc-01` | 4 | Treat as distinct from `TC-01`. |

For a second check, change the ID on row 5 to `TC-03` in a copy of the sample. Expect zero duplicates. In both checks, the tool must leave its input unchanged.

## Decisions to clarify

Use the interview to settle how to handle missing headers, blank IDs, surrounding spaces and IDs that occur more than twice. Decide how the team should receive the results. The sample alone does not establish those rules.

The first response should contain **Question 1 of 15** and wait for your answer. Follow the [approval sequence](../references/approval-gates.md) before any implementation begins.
