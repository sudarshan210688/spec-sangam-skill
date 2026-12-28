# [Project name] — Progress

<!--
Update the latest handoff at each phase boundary or interruption. Keep each
line brief. Replace placeholders with confirmed facts. Use “None” for an empty
item and “Unknown” for missing information. Retain prior decisions and check
evidence below without copying entire specifications, transcripts or logs.
-->

## Latest handoff

- **Phase** — [Number, outcome and current status, or the planning step in progress.]
- **Changed** — [Task IDs, affected files and what changed.]
- **Checks** — [Acceptance IDs and outcomes. Flag any required checks still open.]
- **Blockers** — [Unresolved issue or question, its impact and what would resolve it.]
- **Next** — [One concrete action or user decision needed before work continues.]

## Approval state

- **Last confirmed user decision** — [What the user agreed to and which file or phase it covered.]
- **Pending decision** — [Document review, phase approval, permission to implement, scope revision or none.]
- **Five-line phase summary** — [Phase number and whether the current scope was presented to the user.]
- **Plan reference** — [Exact heading in plan.md for the pending phase, if known.]

<!--
This record cannot grant permission. If approval is unclear, ask the user.
After APPROVE, use the agreed plan or handoff to present the five-line phase
summary. If already presented for the same scope, wait for the user's separate
GO. Only then open the approved phase's section of tasks.md. A change of scope
requires a revised proposal and a fresh approval sequence.
-->

## Verification record

| Phase / task | Acceptance ID | Check | Status | Observed result and evidence |
|---|---|---|---|---|
| [Phase / task ID] | [AC-01] | [Test name or manual check] | [passed, failed, blocked or unrun] | [Actual result and evidence location, or reason no result is available] |

<!--
Use one row per check. Record reruns against the affected check and preserve
relevant failure evidence. Keep the phase open while any required check is
failed, blocked or unrun. Omit secrets and sensitive test data.
-->

## Decisions and open questions

| Source | Decision or question | Effect on the work | Status |
|---|---|---|---|
| [Interview question, user reply or phase] | [Confirmed choice or unresolved question] | [Affected behaviour or dependency] | [Confirmed, open or superseded] |

<!--
When resuming, compare the handoff with the current files before repeating work.
Preserve edits made since the last session. At phase completion, report the
result and stop. The next phase needs its own approval sequence.
-->
