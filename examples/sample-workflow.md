# Sample workflow — Check a CSV for duplicate test case IDs

Start with the [sample requirement and CSV](sample-requirement.md). This walkthrough shows one possible interview, a single delivery phase and a handoff. Choices beyond the original brief are illustrative. The quoted replies are examples and grant no permission to act.

## 1. Clarify the requirement

Use the [clarification prompt](../prompts/clarify.md). In a live interview, ask one question per turn and wait for the user. The table below condenses the remaining turns for reference.

**Agent — Question 1 of 15**

Which column determines whether two test cases share an ID?

- **A.** Compare only `test_case_id`. This catches reused IDs even when titles differ.
- **B.** Compare the ID and title together. This finds repeated pairs but misses conflicting titles under the same ID.

I recommend A because the team wants to catch ID conflicts before import. Choose A, B or describe your own rule.

**User** — A. Two different titles can still share an ID by mistake.

In the remaining turns, the recommended option appears in bold. The last column records the example user's actual choice.

| No. | Question | Options and trade-offs | Answer |
|---|---|---|---|
| 2 | Should case affect matching? | **A. Exact case** preserves distinct IDs. B. Ignore case to catch inconsistent capitalisation. | A |
| 3 | How should surrounding spaces be handled? | **A. Flag them** so the tester can correct the file. B. Trim them for comparison, which can hide input errors. | A |
| 4 | What if the ID header is missing? | **A. Reject the file** to avoid checking the wrong column. B. Assume the first column for convenience. | A |
| 5 | What if an ID is blank? | **A. Report the row as invalid.** B. Skip it to finish faster, leaving the missing ID unreported. | A |
| 6 | How should rows be numbered? | **A. Count the header as row 1** to match the spreadsheet. B. Count data records only for a data-relative index. | A |
| 7 | What if one ID occurs three times? | **A. Group all row numbers** for easier correction. B. Print separate pairs for pairwise comparison. | A |
| 8 | In what order should groups appear? | **A. First appearance** follows the file. B. Alphabetical order makes a known ID easier to find. | A |
| 9 | Where should results appear? | **A. Terminal output** avoids extra files. B. A separate report is easier to archive. | A |
| 10 | What should a clean run display? | **A. An explicit zero count** confirms the check ran. B. Silence keeps routine output shorter. | A |
| 11 | Which input format is required? | **A. UTF-8 comma-separated files** match the sample. B. Delimiter detection supports more exports but can guess incorrectly. | A |
| 12 | Where will the checker run? | **A. A local terminal** fits the current manual workflow. B. A CI job automates checks but requires pipeline setup. | A |
| 13 | Which runtime is available? | **A. Python 3 with its CSV library** needs no extra package. B. Node.js fits JavaScript teams but requires choosing a CSV parser. | A |
| 14 | Should a bad ID stop the scan? | A. Stop at the first error for simpler output. **B. Collect invalid rows and check valid IDs** to reduce repeat runs. | B |
| 15 | What evidence should show that the input was preserved? | A. Manual inspection is quick but can miss small changes. **B. Compare file bytes before and after each test** for repeatable evidence. | B |

**Interview summary.** Compare only the exact ID, count the header as row 1 and group duplicates by first appearance. Reject a missing ID header. Report blank or space-padded IDs separately and exclude them from matching. Continue checking valid rows. Print results locally and preserve the original file. No automatic edits, GUI or database.

## 2. Review one document at a time

Use the [architecture prompt](../prompts/architecture.md) first. The following examples connect the answers to observable outcomes.

| Acceptance ID | Test and expected result | Source |
|---|---|---|
| AC-01 | The sample reports only `TC-01` at rows 2 and 5. The lowercase ID remains distinct. | Q1, Q2, Q6 |
| AC-02 | Change row 5 to `TC-03` in a copy. Expect zero duplicate groups. | Q2, Q10 |
| AC-03 | Remove the ID header. Expect a missing-header error and no duplicate count. | Q4 |
| AC-04 | In a copy, blank row 3’s ID and set row 4’s ID to ` TC-01 `. Expect invalid rows 3 and 4 and one valid duplicate group at rows 2 and 5. | Q3, Q5, Q14 |
| AC-05 | Append `TC-02` at row 6 and `TC-01` at row 7. Expect `TC-01` at 2, 5, 7 followed by `TC-02` at 3, 6. | Q7, Q8 |
| AC-06 | Run each fixture from a local terminal. Compare file bytes immediately before and after each run. Expect no changes. | Q9, Q11–Q13, Q15 |

For this example the user selects Codex. Present each file separately and wait for approval before preparing the next one.

| Order | Document | Review focus |
|---|---|---|
| 1 | `Architecture.md` | Local CSV reader, validation, grouping and terminal output. Check AC-01 through AC-06. |
| 2 | `plan.md` | One phase covers the checker and its tests. All six checks must pass. |
| 3 | `tasks.md` | Phase 1 contains P1-01 for the checker and P1-02 for automated checks. |
| 4 | `AGENTS.md` | Record project instructions, the confirmed Python command and approval rules. |
| 5 | `progress.md` | Record planning completion and the pending Phase 1 decision. |

The [planning prompt](../prompts/planning.md) guides the plan and task preparation. Approval of the final document ends planning.

## 3. Authorise one phase

**Agent** — Phase 1 will detect duplicate test case IDs in a local CSV. Reply `APPROVE` to review the scope.

**User** — `APPROVE`

**Agent**

```text
Phase — 1. Detect duplicate test case IDs in a CSV file.
Scope — Compare exact IDs. Exclude automatic fixes and a graphical interface.
Files — Add check_ids.py and tests/test_check_ids.py.
Verification — Unique IDs pass. Repeated IDs report both row numbers.
Decision — Waiting for GO for Phase 1.
```

The agent stops here. If the user asks for a scope change, follow the [approval gates](../references/approval-gates.md) again.

**User, in a separate reply** — `GO`

## 4. Implement, verify and hand off

Use the [implementation prompt](../prompts/implementation.md). Read only Phase 1 in `tasks.md`, confirm prerequisites and complete P1-01 and P1-02. Run the agreed tests and record the actual result for each acceptance ID.

Suppose the first test reports rows 1 and 4. The checker has counted data records instead of spreadsheet rows. Correct the numbering within scope and rerun the affected checks. If interrupted before the fix, a five-line handoff could look like this.

```text
Phase — 1. CSV duplicate detection. Open.
Changed — P1-01 check_ids.py and P1-02 tests/test_check_ids.py.
Checks — AC-01 failed. AC-02 through AC-06 unrun.
Blockers — Expected rows 2 and 5. Received rows 1 and 4.
Next — Correct header counting and run all six checks.
```

This is a simulated failure, not a test execution record. On resumption, check the working files and last confirmed decision. If requested, use the [review prompt](../prompts/review.md) to inspect the evidence without editing files. Once the exit conditions are satisfied, update the handoff, report the outcome and stop.
