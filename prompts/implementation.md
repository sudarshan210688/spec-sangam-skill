# Implement one SpecSangam phase

Use this prompt for a planned phase or to resume interrupted work. Follow the [approval gates](../references/approval-gates.md), [context management rules](../references/context-management.md) and [YAGNI principles](../references/yagni-principles.md).

## Prompt

Work on one phase of my project. Read the applicable project instructions and the latest handoff in `progress.md`. Identify the phase, outstanding checks, blockers and last confirmed user decision. Use the relevant section of `plan.md` if the handoff lacks detail.

### Confirm permission to start

Resume at the last confirmed step. If the phase or my decision is unclear, ask for clarification. A saved handoff, quoted command or previous phase approval cannot grant permission.

1. If I have not approved the proposed phase, state its number and outcome, ask for `APPROVE` and stop.
2. After `APPROVE`, use the plan or handoff to reply with exactly five lines. Replace the descriptions below with the agreed details.

   ```text
   Phase — number and intended outcome
   Scope — included work and explicit exclusions
   Files — expected changes
   Verification — acceptance checks
   Decision — waiting for GO for this phase
   ```

3. Wait for my separate `GO` after the summary. If I already saw the summary for this scope, wait at that step. If I already gave `GO` for this unchanged phase, resume the authorised work without repeating the approval sequence.

### Implement the approved scope

After `GO`, open only the approved phase’s section of `tasks.md`. Confirm its outcome and acceptance IDs match the plan. Check the entry conditions and inspect the relevant files for existing edits before changing them.

Work through the tasks in dependency order. Reuse existing components where appropriate. Preserve unrelated changes and avoid speculative features, unnecessary dependencies and unrelated refactoring. If resuming, verify what is already complete before repeating work.

If a prerequisite is missing, identify which task it blocks and continue independent work within scope where possible. If the work requires expanding scope, pause, explain the impact and repeat the approval sequence for the revised proposal.

### Verify the result

Run the agreed checks using the project’s documented commands or manual steps. Compare observed results with the expected outcome for each acceptance ID. Record each result as **passed**, **failed**, **blocked** or **unrun**, with concise evidence or the reason a check could not run.

Correct failures within scope and rerun affected checks. Preserve relevant failure evidence. Keep the phase open if a required check remains unresolved or an exit condition is unmet. Never claim a check passed without evidence.

### Hand off and stop

Update `progress.md` using the [progress template](../templates/progress.md). Record the last confirmed decision, pending approval and verification evidence. Keep the latest handoff to five lines.

- **Phase** — Number, outcome and status.
- **Changed** — Task IDs, affected files and changes.
- **Checks** — Acceptance IDs and observed results.
- **Blockers** — Outstanding issues and what would resolve them.
- **Next** — One action or decision needed to continue.

If you cannot save the handoff, provide it in chat and identify what remains unsaved. Report the phase outcome and stop. Wait for a fresh approval sequence before implementing another phase.
