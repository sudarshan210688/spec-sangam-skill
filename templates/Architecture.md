# [Project name] — Architecture

**Review status** — Draft

<!--
Use the confirmed answers from the 15-question interview. Replace bracketed prompts
and cite the actual question numbers, such as Q3 and Q11. Do not assume the
interview followed a fixed topic order. Remove unused rows and optional sections.
Keep unresolved choices under Open decisions. If a choice blocks the design,
resolve it before drafting the affected section. Remove these notes before review.
-->

## 1. Purpose and scope

[Describe who will use the system, the problem they face and the observable outcome they need.]

| Scope | Agreement | Source |
|---|---|---|
| Included | [Workflow the first release must support] | [Q#] |
| Excluded | [Explicit exclusions or deferred work] | [Q#] |
| Existing behaviour | [What must continue to work unchanged] | [Q# or existing contract] |

## 2. Constraints and technology choices

[Identify where the system will run and which existing tools, standards or limits constrain the design.]

| Decision | Reason | Trade-off | Source |
|---|---|---|---|
| [Chosen runtime, library or design approach] | [Current requirement it satisfies] | [Cost or limitation accepted] | [Q# or project constraint] |

## 3. Components and responsibilities

[Explain how the smallest set of components supports the agreed workflow. Identify any existing components being reused.]

| Component | Responsibility | Input | Output |
|---|---|---|---|
| [Name] | [What it owns] | [Data or event received] | [Result and recipient] |

## 4. Data flow and boundaries

1. **Entry** — [Who supplies the input, its format and how it enters the system.]
2. **Validation** — [Which component checks the input and which rules it applies.]
3. **Processing** — [How components exchange or transform the data to produce the result.]
4. **Delivery** — [Where the result goes and what the user sees.]

**Data handling** — [Identify sensitive fields, access restrictions, retention and what may appear in logs or reports. State whether any data leaves the device or organisation.]

**External integrations** — [For each required integration, describe the service, exchanged data, access requirements and failure behaviour. Omit if none.]

## 5. Behaviour and acceptance examples

Use observable examples to show how the design meets the agreed requirements. Carry these identifiers into the plan after review.

| ID | Scenario | Input or condition | Expected result | Source |
|---|---|---|---|---|
| AC-01 | Main workflow | [Representative valid input] | [Observable success] | [Q#] |
| AC-02 | Failure | [Invalid input or unavailable dependency] | [User-visible response and state preserved] | [Q#] |
| AC-03 | Boundary case | [Agreed edge condition] | [Exact expected behaviour] | [Q#] |

## 6. Open decisions

| Unresolved question | What depends on it | Evidence or decision needed |
|---|---|---|
| [Question or conflicting answers] | [Affected component or behaviour] | [What would settle it] |

## 7. Architecture review

- [ ] Scope and exclusions match the confirmed answers.
- [ ] Each component and dependency serves a current requirement.
- [ ] The data flow covers the main workflow and relevant failure paths.
- [ ] Acceptance examples are testable and traceable to user decisions.
- [ ] No unresolved decision blocks phase planning.

**User decision** — Pending review.

Present this document for review and stop. Once the user approves the architecture, proceed to `plan.md` if requested. Implementation requires a separate phase approval, a five-line summary and the user's `GO`.
