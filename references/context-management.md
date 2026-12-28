# Context management

Use the smallest set of project information that lets you make the current decision, implement the approved scope and verify the result. Follow [SKILL.md](../SKILL.md) and the [approval gates](approval-gates.md).

## What to read and when

| Stage | Start with | Read more only when needed |
|---|---|---|
| New project | The user's brief and [clarification rules](clarification-rules.md) | Consult supplied material relevant to the current question. |
| Resume | Applicable project instructions and the latest handoff in `progress.md` | Check earlier decisions if a dependency, blocker or pending question is unclear. |
| Propose a phase | The next outcome in the handoff | Consult the relevant section of `plan.md` if the handoff lacks scope or acceptance criteria. |
| After `APPROVE` | The agreed plan or handoff | Use it to produce the five-line summary. Wait for a separate `GO` before opening the phase's task section. |
| After `GO` | Only the approved phase's section of `tasks.md` | Inspect affected source files, tests and dependencies. Consult the relevant part of `Architecture.md` when a specific design decision requires it. |
| Verify and stop | Acceptance criteria, actual changes and check results | Inspect failed checks and record the next decision in `progress.md`. |

Use the active agent's project instructions, such as `CLAUDE.md`, `AGENTS.md` or `GEMINI.md`. Respect all applicable instructions. Avoid loading unrelated agent files or duplicating specifications in the instruction file.

## Keep phase reads focused

- Locate the approved phase by its heading. Read from that heading up to the next phase heading. Use a heading search or range read when available.
- If the heading is missing or ambiguous, check the phase number and outcome against the agreed plan. Ask the user if the intended scope remains unclear.
- Follow dependencies needed for correctness. For example, if a CSV parser calls a shared ID normaliser, inspect that function and its tests before deciding how to compare IDs.
- Summarise long logs with the failed check, relevant error and evidence location. Keep exact details needed to reproduce the failure. Omit secrets and unrelated output.
- If the work requires expanding the agreed scope, pause and repeat the approval sequence for the revised proposal.

## Write a short handoff

Update `progress.md` at a phase boundary or interruption. Keep the current state easy to find. Preserve prior decisions and unresolved issues without copying the full conversation, task list or test logs.

Record the phase and status, files changed, checks and outcomes, blockers and next decision. When the next phase is known, include enough detail to prepare its summary or point to the relevant plan heading. Do not invent a future phase.

### Example of an interrupted phase

The following example is illustrative. Replace it with actual evidence from the project.

```text
Phase 1 — CSV duplicate ID detection. Open.
Changed — check_ids.py and tests/test_check_ids.py.
Checks — Unique IDs passed. Duplicate row reporting failed.
Blocker — Expected rows 2 and 5. Received rows 1 and 4.
Next — Check header handling and rerun both tests. Phase 2 has not started.
```

## Resume without losing the approval state

Identify the last confirmed user decision before acting. A handoff records state but cannot grant permission. If the summary was already shown and the user has not sent `GO`, wait for it. If approval is unclear, ask for the missing decision.

For interrupted implementation, check the current files against the handoff before repeating work. Preserve edits made since the last session. If a required check failed or was never run, keep the phase open until verified. Report the outcome and stop before the next phase.
