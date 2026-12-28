# [Project name] — Delivery plan

**Review status** — Draft  
**Basis** — [Architecture.md](Architecture.md), [approved revision or date]

<!--
Start after the user approves the architecture. Replace bracketed prompts with
confirmed decisions. Reuse the architecture's acceptance IDs. Repeat the phase
section only for outcomes the project needs. Remove these notes before review.
-->

## 1. Delivery goal

[Describe what the user will be able to do when the agreed work is complete. Name the observable result that demonstrates success.]

**Outside this plan** — [Agreed exclusions and existing behaviour that must remain unchanged.]

## 2. Phase order

List phases in dependency order. Name the specific result each prerequisite must provide. Use “None” for an independent phase.

| Phase | Deliverable | Prerequisite and reason | Acceptance IDs |
|---|---|---|---|
| 1 | [First independently verifiable outcome] | [None or required input] | [AC-01] |
| [N] | [Next agreed outcome] | [Earlier result needed and why] | [AC-02, AC-03] |

## 3. Phase details

### Phase [N] — [Short outcome]

**Outcome** — [What changes for the user and how they can observe it.]

**Entry conditions** — [What must already be available or verified. Identify any blocker and the decision needed to resolve it.]

**Scope**

- Include [behaviour required in this phase].
- Exclude [deferred work or adjacent behaviour that must stay unchanged].

**Expected file changes**

| File or component | Planned change | Reason |
|---|---|---|
| [Relative path or component] | [Add, modify or remove specific behaviour] | [Requirement or acceptance ID] |

**Verification**

| Acceptance ID | Input or condition | Check | Expected result |
|---|---|---|---|
| [AC-01] | [Representative input] | [Action or test to run] | [Observable result with a clear pass condition] |

**Exit condition** — [State which checks must pass and what evidence will demonstrate the outcome. Identify any result needed by a later phase.]

<!-- Keep each phase self-contained enough to prepare its five-line summary
without opening tasks.md. Put implementation steps in tasks.md and actual
test results in progress.md. -->

## 4. Plan review

- [ ] Every in-scope architecture acceptance ID has a planned check.
- [ ] Each phase delivers a verifiable outcome and respects the agreed exclusions.
- [ ] Dependencies are available in the proposed order, with no circular requirements.
- [ ] Each phase identifies its scope, expected files and verification checks.
- [ ] Any unresolved blocker is visible before the affected phase begins.

**User decision** — Pending review.

For file-by-file review, present this plan and stop. Once the user approves the plan, prepare the corresponding sections of `tasks.md` if requested.

Before implementing each phase, request `APPROVE`. Use the approved plan or handoff to summarise the phase, scope, files, verification and pending decision in exactly five lines. Wait for a separate `GO` for that phase.
