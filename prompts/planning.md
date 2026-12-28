# Plan delivery in phases

Use this prompt after the user approves the [architecture draft](architecture.md). Follow the [plan template](../templates/plan.md), [YAGNI principles](../references/yagni-principles.md) and [approval gates](../references/approval-gates.md).

## Prompt

Prepare the target project's `plan.md` from the approved `Architecture.md`. Preserve the project's naming conventions, existing decisions and unrelated edits. Keep the reusable templates unchanged.

Confirm which architecture revision I approved. If approval is unclear or a missing decision prevents reliable planning, explain the impact and ask one focused question. Wait for my answer before continuing. Record any non-blocking uncertainty against the phase it affects.

### Draft the plan

1. **Delivery goal.** Describe the observable result the user needs. List exclusions and existing behaviour that must remain unchanged.
2. **Phase order.** Choose the fewest phases that produce independently verifiable outcomes. One phase is sufficient when it covers the agreed work. For each dependency, name the earlier result that is needed and explain why.
3. **Phase details.** Give each phase a stable number and a short outcome. Define entry conditions, included and excluded work, affected files or components, verification checks and exit conditions. Include enough detail to prepare the five-line phase summary without opening `tasks.md`.
4. **Plan review.** Trace every in-scope acceptance ID from the architecture to at least one planned check. For each check, specify an input or condition, the action and an observable pass condition. Identify the evidence needed to close the phase. Flag missing coverage, circular dependencies and changes outside the agreed scope.

Keep detailed implementation steps for the task document. Describe future checks without claiming they have run. Remove unused template rows and placeholders.

### Stop for plan review

Present `plan.md` as a draft with the user decision pending. Summarise the phase order and any blockers. If you cannot save the file, show the complete Markdown and identify it as unsaved. Ask whether I approve the plan or want revisions, then stop.

If I request changes, revise only the plan and present it again. If a requested change conflicts with the approved architecture, identify the conflict and ask how to resolve it before changing either document.

### After plan approval

Only if I also request task preparation, use the [phase task template](../templates/phase-task.md) to prepare one section per approved phase in `tasks.md`. Preserve phase numbers, outcomes and acceptance IDs. Follow any file-by-file review instructions.

Plan approval does not authorise implementation. Before starting a phase, request `APPROVE`, present the five-line summary and wait for a separate `GO`.
