# SpecSangam

SpecSangam – A lightweight, human-controlled Spec-Driven Development skill for AI coding agents with structured clarification, approval gates, phased implementation and context optimisation.

**`APPROVE` requests a five-line phase summary. Only `GO` authorises implementation of that phase.** Send them as separate replies.

## Set up the skill

Use a coding agent that can read Markdown instructions. To implement changes and run checks, the agent also needs access to your target project and its development tools.

1. Extract the standalone package into its own folder. Keep this guide beside [SKILL.md](SKILL.md).
2. Open your target project in your agent. If the agent supports local skills, register the extracted folder using its skill manager. Otherwise, attach or reference `SKILL.md` in the conversation and ask the agent to follow it.
3. If you use Agensi, connect your agent to Agensi through MCP and select the skill once it is available. See the [Agensi connection guide](https://www.agensi.io/docs/mcp-server).

Choose either local access or Agensi. The workflow does not require changes to the original SpecSangam repository. If the agent cannot write project files, it can draft the documents in chat and identify what remains unsaved.

## Start a new project

Copy this prompt and replace the example with your own goal.

```text
Use SpecSangam to plan a tool that checks a CSV of test cases for duplicate IDs.
Ask the 15 clarification questions one at a time.
Show me each planning document for approval before creating the next.
Stop after planning and wait for my phase approval.
```

Expect **Question 1 of 15** first. Each question includes options, a recommendation and trade-offs. Choose an option or give your own answer. The agent uses your decisions to define the scope and acceptance criteria.

## Review the project documents

These documents belong to the project you are building. For an existing project, keep its established names and layout.

| Order | Document | What to review |
|---|---|---|
| 1 | `Architecture.md` | Scope, constraints, components, data flow and technology choices. Review this before phase planning. |
| 2 | `plan.md` | Phase order, dependencies and measurable acceptance criteria. |
| 3 | `tasks.md` | One section per phase, including affected files and verification steps. |
| 4 | Active agent’s instruction file | Project rules, build commands, test commands and approval requirements. |
| 5 | `progress.md` | Current phase, decisions, open questions and the next action. |

Use `CLAUDE.md` for Claude Code, `AGENTS.md` for OpenAI Codex or `GEMINI.md` for Gemini CLI. Other agents can use their supported equivalent. Preserve existing instructions and avoid creating files for inactive agents.

Approving a planning document allows the next agreed planning step. Implementation requires a separate phase decision.

## Run one phase

When the agent proposes a phase, reply `APPROVE` to review its scope. For the CSV example, the agent might return these five lines.

```text
Phase — 1. Detect duplicate test case IDs in a CSV file.
Scope — Compare exact IDs. Exclude automatic fixes and a graphical interface.
Files — Add check_ids.py and tests/test_check_ids.py.
Verification — Unique IDs pass. Repeated IDs report both row numbers.
Decision — Waiting for GO for Phase 1.
```

If the summary matches your intent, reply `GO`. To change the scope, describe the change instead. The agent revises the proposal and repeats the approval sequence.

After `GO`, the agent opens the approved section of `tasks.md`, reads the relevant source files and implements only the agreed work. It checks each acceptance criterion and records the outcome as passed, failed, blocked or unrun. A failed required check keeps the phase open.

The agent updates `progress.md` with changes, evidence, unresolved issues and the next decision, then stops. Repeat the approval sequence for each new phase.

## Resume in a new session

```text
Resume SpecSangam from the project instructions and progress.md.
Tell me the current phase, outstanding checks and next decision.
Wait for my response before starting any new phase.
```

The agent should resume at the recorded decision without repeating the interview. If the handoff is incomplete, clarify the missing decision before proceeding. A previous phase’s approval never carries over.

## Check the workflow before using it on a real project

Try the CSV example in a disposable folder. Confirm that the agent asks one question at a time, waits after the five-line summary and makes no implementation changes until you reply `GO`. After the phase, check that the handoff records actual test results and that the next phase has not started.
