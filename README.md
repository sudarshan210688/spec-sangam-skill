# SpecSangam

![SpecSangam](./SpecSangam-banner.png)

![Markdown](https://img.shields.io/badge/Markdown-26282B?style=flat-square) ![15 questions](https://img.shields.io/badge/15%20questions-934A25?style=flat-square) ![Human approval](https://img.shields.io/badge/Human%20approval-16645D?style=flat-square)

**Turn an idea into a plan you can review before your coding agent starts building.**

SpecSangam asks 15 questions, one at a time. Your answers shape the architecture, the work in each phase and the checks that show when it is complete.

[Use on Agensi](https://www.agensi.io/skills/specsangam-spec-driven-development) · [Skill instructions](SKILL.md) · [Examples](examples/) · [Templates](templates/)

> **APPROVE** asks for a five-line summary. Send **GO** in a separate reply to authorise implementation of that phase only.

## Start with a requirement

Register the downloaded skill folder in your agent’s skill manager, or reference [SKILL.md](SKILL.md) in chat with the supporting folders available. On Agensi, connect your agent through MCP and select SpecSangam. The skill itself needs no additional API key or runtime. Your agent needs project access and the relevant tools to edit files and run checks.

Try this prompt in your target project.

```text
Use SpecSangam to plan a CSV checker for duplicate test case IDs.
Ask me the 15 questions one at a time and explain your recommendation.
Let me review each planning document before you draft the next.
Stop before implementation.
```

One decision worth settling early is whether IDs like `TC-01` and `tc-01` count as duplicates. Choose a suggested answer or supply your own. Turn that decision into a test the agent can run.

## Review the plan

| Document | What to check |
| --- | --- |
| `Architecture.md` | Scope, constraints, data flow and technology choices |
| `plan.md` | Phase order, dependencies and measurable acceptance criteria |
| `tasks.md` | A section for each phase with affected files and verification steps |
| Agent instructions | Project conventions, build commands and approval rules |
| `progress.md` | Decisions, current phase, unanswered questions and next action |

Preserve existing project conventions. Use the active agent’s file, such as `CLAUDE.md`, `AGENTS.md` or `GEMINI.md`. If the agent cannot write files, ask it to draft the documents in chat and identify unsaved work.

## Review one phase

```mermaid
flowchart TD
  A[Review proposed phase] -->|APPROVE| B[Read five-line summary]
  B -->|Request changes| A
  B -->|GO| C[Implement this phase]
  C --> D[Check acceptance criteria]
  D --> E[Update progress and stop]
```

For the CSV checker, an example summary after **APPROVE** might read as follows.

```text
Phase      1 — Detect duplicate test case IDs
Scope      Compare exact IDs and leave the source file unchanged
Files      check_ids.py and tests/test_check_ids.py
Checks     Unique IDs pass and repeated IDs report both row numbers
Decision   Waiting for GO for Phase 1
```

If something is missing, revise the proposal and repeat the review. After **GO**, the agent records each check as passed, failed, blocked or unrun. A failed required check keeps the phase open. Review the evidence before approving another phase.

## Resume later

```text
Read the project instructions and progress.md.
Summarise the current phase, evidence and unresolved decisions.
Ask me what to do next before changing any files.
```

## License

[MIT](LICENSE) · [Original SpecSangam project](https://github.com/sudarshan210688/spec-sangam)
