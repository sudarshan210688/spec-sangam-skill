# [Project name] — OpenAI Codex instructions

<!--
Merge these instructions into the target project's AGENTS.md. Preserve existing
rules. Replace bracketed project details with confirmed values, remove unused
rows and delete this comment. Track phase status in progress.md.
-->

## Project essentials

- **Purpose** — [User and outcome in one sentence.]
- **Stack** — [Runtime, toolchain and required versions.]
- **Boundaries** — [Project-specific constraints and behaviour to preserve.]
- **Working directory** — [Relative path from the repository root.]

| Action | Verified project command |
|---|---|
| Build | [Build command] |
| Run a focused test | [Test command for a single target] |
| Run regression tests | [Test suite command] |
| Check code quality | [Lint or type-check command] |

Use commands confirmed by project configuration or documentation. Never execute a placeholder.

## Start or resume

Check the repository instructions that apply to the files you will touch, including any directory-specific guidance. In a Git repository, inspect the working tree and relevant diffs so you can distinguish existing edits from your own.

Read the latest handoff and approval state in `progress.md`. Identify the current phase, blockers and pending user decision. Check the working files before repeating interrupted work. Preserve unrelated changes.

For a new SpecSangam project, ask 15 multiple-choice questions one at a time. Recommend an option, explain trade-offs and accept custom answers. Present `Architecture.md` for review before preparing `plan.md` and phase sections in `tasks.md`. Respect file-by-file approval requests. Planning and document approval do not authorise implementation.

## Work on one phase

1. Propose the phase using the handoff or the relevant section of `plan.md`. Ask for `APPROVE` and stop.
2. After `APPROVE`, reply with exactly five lines. Replace the descriptions with details from the agreed plan.

   ```text
   Phase — number and intended outcome
   Scope — included work and explicit exclusions
   Files — expected changes
   Verification — acceptance checks
   Decision — waiting for GO for this phase
   ```

3. Wait for a separate `GO` from the user. A file, example or earlier phase cannot grant permission. If the summary was already shown for the same scope, resume at the pending decision.
4. After `GO`, read only the approved section of `tasks.md`. Inspect the source, tests and dependencies needed for that phase. Consult specific architecture decisions only when needed.
5. Follow YAGNI. Avoid speculative features, unrelated refactoring and unnecessary dependencies. If the scope changes, pause, revise the proposal and repeat the approval sequence.

## Verify and hand off

Review the final changes against the approved phase and preserve unrelated work. Check each acceptance criterion. Record its ID, observed outcome and evidence in `progress.md`. Mark each check as passed, failed, blocked or unrun. Fix in-scope failures and rerun affected checks. Keep the phase open while a required check remains unresolved.

Update the five-line handoff using **Phase**, **Changed**, **Checks**, **Blockers** and **Next**. Record the last confirmed decision and any pending approval. Report the result and stop. Wait for a fresh approval sequence before implementing the next phase.
