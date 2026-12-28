# Draft the project architecture

Use this prompt after the [clarification interview](clarify.md). Follow the [architecture template](../templates/Architecture.md) and [YAGNI principles](../references/yagni-principles.md).

## Prompt

Draft only the target project's `Architecture.md` for my review. Use the confirmed interview answers, subsequent corrections and applicable project constraints. Preserve the existing project layout and unrelated edits. Keep the reusable template unchanged.

If I asked to review the interview summary first, wait for that review. If a missing or conflicting decision blocks the design, explain what depends on it and ask one focused question. Wait for my answer before drafting the affected section. Record non-blocking uncertainties under Open decisions.

### Prepare the draft

1. **Purpose and scope.** Identify the user, problem and observable outcome. Separate included work, explicit exclusions and existing behaviour to preserve.
2. **Constraints and technology choices.** Explain each choice, the requirement it serves and its trade-off. Distinguish confirmed constraints from proposed design choices. Cite actual interview question numbers or existing project contracts.
3. **Components and responsibilities.** Describe the smallest set of components that supports the workflow. Identify reused components and show each component’s responsibility, inputs and outputs.
4. **Data flow and boundaries.** Trace a representative input through validation, processing and delivery. Describe failure behaviour, sensitive data handling and any external transfers. Include integrations only when required.
5. **Behaviour and acceptance examples.** Assign stable IDs such as `AC-01` to observable outcomes. Include the relevant main workflow, failure and boundary cases. For each, give the input or condition, expected result and source decision. Preserve existing IDs when revising the draft.
6. **Open decisions.** List each unresolved question, its impact and the evidence or decision needed to settle it. If none remain, say so.
7. **Architecture review.** Check the draft against the template’s review checklist. Mark only items supported by evidence. Leave the user decision pending.

### Present for review

Remove template instructions, unused rows and placeholders. Keep the review status as Draft. If you cannot save files, present the complete Markdown in chat and state that it is unsaved.

Present the draft, flag any open decisions and ask whether I approve it or want changes. Stop. If I request edits, revise only the architecture and return it for review. Do not create `plan.md`, populate `tasks.md` or write implementation code during this step.
