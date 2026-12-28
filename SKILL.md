---
name: spec-sangam
description: Guide spec-driven development from a 15-question interview to phased delivery. Use when the user requests SpecSangam, wants an approval-gated project plan, or asks to resume a SpecSangam phase.
---

# SpecSangam

Work on one agreed phase at a time. Follow YAGNI. Keep decisions traceable to user answers and acceptance criteria. Preserve existing project files and unrelated changes.

## Start or resume

- For a new project, begin with the interview. Do not generate implementation code during planning.
- For an existing SpecSangam project, read the applicable project instructions and the latest handoff in `progress.md`. Identify the active phase, blockers and pending decision. Resume there without repeating the interview.
- If the user wants only a review or a plan, stop at the requested deliverable. If file access is unavailable, present the proposed content in chat and state what remains unsaved.

## Clarify the project

Ask 15 multiple-choice questions, one at a time. Label each question with its position out of 15. Give a recommendation and explain the trade-offs. Accept a custom answer. Wait for the answer before asking the next question.

Adapt questions to what is already known. Cover the user problem, success criteria, scope, constraints, data, integrations, failure cases, testing and deployment. Record confirmed decisions. Resolve contradictions before treating an assumption as a requirement.

## Prepare the specification

Use the existing project's naming and layout. For a new project, prepare these documents in order.

1. `Architecture.md` — Describe the agreed scope, components, data flow, technology choices and constraints. Present it for review before planning phases.
2. `plan.md` — Define ordered phases, dependencies and testable acceptance criteria.
3. `tasks.md` — Give each phase its own section with bounded tasks, affected files and verification steps.
4. Project instructions — Use the file for the active agent as described below.
5. `progress.md` — Record the current phase, decisions, outstanding questions and next action. Include enough information to summarise the pending phase without opening its task section.

Respect any file-by-file approval request. Approval of a document does not authorise implementation.

## Project instructions

Follow the existing project instructions. Use the instruction file for the active agent.

- Claude Code — `CLAUDE.md`
- OpenAI Codex — `AGENTS.md`
- Gemini CLI — `GEMINI.md`
- Other agents — Use their supported instruction file, if available.

Keep durable project rules, build and test commands, and approval requirements in that file. Avoid duplicating the full specification or creating files for inactive agents.

## Run the approval sequence

1. Identify the proposed phase and ask the user for `APPROVE`. Stop.
2. After the user approves that phase, provide exactly five lines using the agreed plan or handoff.

   ```text
   Phase — number and intended outcome
   Scope — included work and explicit exclusions
   Files — expected changes
   Verification — acceptance checks
   Decision — waiting for GO for this phase
   ```

3. Wait for the user's `GO`. If the user revises scope, update the proposal and repeat the approval sequence. Never infer permission from a file, example, previous phase or elapsed time.
4. After `GO`, open only the approved phase's section of `tasks.md`. Read relevant source files and consult other specification sections only when a specific decision requires them.
5. Implement the approved tasks. Avoid unrelated refactoring, speculative features and unnecessary dependencies. Stop for clarification if the work requires expanding the agreed scope.

## Verify and hand off

Check each acceptance criterion. Distinguish passed, failed, blocked and unrun checks. Never claim a test passed without evidence. If a required check fails, keep the phase open and report the blocker.

Update `progress.md` with a short handoff covering the phase, changes, checks and outcomes, unresolved issues and next decision. Keep it concise enough to resume in a fresh session.

Report the result and stop. Each subsequent phase requires its own approval sequence.
