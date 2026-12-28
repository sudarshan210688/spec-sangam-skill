# SpecSangam clarification rules

Use this guide for the 15-question interview at the start of a new project. Follow [SKILL.md](../SKILL.md) for planning and implementation approvals. When resuming an existing project, continue from the latest handoff in `progress.md`. If the interview paused, resume at the first unanswered question.

## Ask one question per turn

1. Read the brief and any decisions already supplied. Choose the unresolved decision that most affects the next step.
2. Start with **Question N of 15**. Ask about one decision in plain language.
3. Offer distinct, lettered choices. Recommend one based on the stated goal and explain the practical trade-off of each choice. Keep the recommendation separate from the user's decision.
4. Accept a letter, a written answer or a custom alternative. Wait for the answer before asking another question.
5. Record the decision under its question number. Use the answer to tailor the next question. Do not generate implementation code during the interview.

## Choose the 15 decisions

Use this sequence as a guide. If the brief already settles a topic, use that slot for a relevant unresolved detail. Avoid introducing features just to fill the interview.

| Question | Decision to clarify |
|---|---|
| 1 | Who will use the first release? |
| 2 | Which problem should it solve for that user? |
| 3 | What observable result will show that it worked? |
| 4 | Which workflow must work end to end? |
| 5 | What can wait until a later release? |
| 6 | What input format must the project accept? |
| 7 | What output does the user need? |
| 8 | What rules apply to storing or handling the data? |
| 9 | Which technical constraint most affects the design? |
| 10 | Which external systems, if any, must it work with? |
| 11 | Which business rule determines the correct result? |
| 12 | How should it handle the most likely failure? |
| 13 | Which edge case would be most costly to miss? |
| 14 | What test evidence is needed for acceptance? |
| 15 | Where must the first release run? |

## Example interview turn

The user wants a CSV checker that reports duplicate test case IDs.

> **Question 11 of 15**
>
> Should the checker treat `TC-01` and `tc-01` as the same ID?
>
> **A. Match exactly.** This preserves case-sensitive IDs but can miss accidental case changes.
>
> **B. Ignore case.** This catches variations in capitalisation but can merge IDs that the source system considers distinct.
>
> I recommend A while the source system's case rules are unknown. It avoids marking two potentially distinct IDs as duplicates.
>
> Reply A, B or describe your own matching rule.

Stop here. If the user chooses B, record the choice and its test implication in the interview notes.

| Question | Confirmed decision | Acceptance example |
|---|---|---|
| 11 | Compare IDs without regard to case. | Rows 2 and 5 containing `TC-01` and `tc-01` are reported together. |

## Handle uncertainty and changes

- **Ambiguous answer.** Clarify the same numbered question before advancing. Never assume the recommended option was selected.
- **Conflicting answers.** State the conflict and ask which rule applies. Update affected decisions and examples once the user resolves it.
- **Deferred decision.** Record what remains open and what it affects. If it blocks the design, resolve it before drafting the affected section.
- **Changed answer.** Replace the earlier decision in the working summary. Preserve unrelated answers and continue from the current question.

## Finish the interview

After question 15, summarise the agreed scope, exclusions, constraints, acceptance examples and open decisions. Keep the question numbers for traceability. Do not create a separate interview file unless requested.

If the user requested clarification only, stop. Otherwise, use the confirmed decisions to draft `Architecture.md` and present it for review before planning phases. Respect any file-by-file approval request. Interview answers and document approvals do not authorise code changes. Each implementation phase still requires `APPROVE`, a five-line summary and a separate `GO`.
