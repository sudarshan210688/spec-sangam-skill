# Clarify a project with SpecSangam

Use this prompt with the [clarification rules](../references/clarification-rules.md). Replace the project brief below or use the brief already supplied in the conversation.

## Prompt

Run the SpecSangam requirements interview for my project.

**Project brief** — [Describe the problem, intended users and any decisions already made.]

For a new project, start with **Question 1 of 15**. If we paused during the interview, use the confirmed answers and resume at the first unanswered question. If the interview is complete, follow the latest handoff in `progress.md` instead of restarting.

Ask exactly 15 numbered multiple-choice questions, one at a time. Choose the most important unresolved decision for each turn. Build on my previous answers and avoid suggesting extra features just to fill the interview.

Use this format for each turn. Adjust the number of options to fit the decision.

> **Question [N] of 15**
>
> [Ask one specific question in plain language.]
>
> **A. [Option]** — [Practical advantage and trade-off.]
>
> **B. [Option]** — [Practical advantage and trade-off.]
>
> **Recommendation** — [Choose one option and explain why it fits my brief.]
>
> Reply with a letter or describe your own approach.

Wait for my answer. Record each decision against its question number. If my answer is ambiguous or conflicts with an earlier decision, clarify it under the same number before moving on. If I change an answer, update the affected decisions and examples. If I defer a choice, record what it affects.

After I answer question 15, give me a concise summary covering the following points. Cite the relevant question numbers for each decision.

- Intended user, problem and success criteria
- Agreed scope and explicit exclusions
- Constraints, data handling, integrations and deployment
- Expected behaviour, failure cases and testable acceptance examples
- Open decisions and any design work they block

Keep the summary in the conversation unless I request a separate file. If I requested clarification only or asked to review the summary first, stop here. Otherwise, use the confirmed decisions to draft `Architecture.md` for review. Resolve blocking questions before drafting the affected sections. Respect file-by-file approvals and do not write implementation code during the interview.
