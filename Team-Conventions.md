# Team Conventions

## Title Naming Convention

Infinitive verb + specific object + context in parentheses (if applicable).

Examples:
- `Design main menu wireframe (desktop and mobile)`
- `Implement document CRUD (upload, replace, delete, categorize)`
- `Integrate Spanish text-to-speech service`

Standard team verbs (always use the same verb for the same type of work):

| Verb | Meaning |
|---|---|
| Design | UX/architecture work prior to coding |
| Implement | Writing functional code |
| Define | Documenting a decision or rule, without necessarily coding |
| Configure | Adjusting existing tools/infrastructure |
| Integrate | Connecting an external service (API, model, etc.) |
| Build | Creating a complete view/component/flow |
| Validate | Testing and confirming compliance with a criterion |
| Document | Creating a written record for the team |

## Task Description Template

```markdown
**Related Story:** US-XX — story name

**Context:**
Why this task exists within the story (2-3 lines).

**What needs to be done:**
2-4 line explanation of the task.

**Definition of Done:**
- [ ] Concrete, verifiable criterion 1
- [ ] Concrete, verifiable criterion 2
- [ ] Concrete, verifiable criterion 3

**Technical notes / dependencies:**
(optional) Tools to be used, decisions already made, tasks it depends on.
```

> **Definition of Done Status:** Current tasks already have the title and base description populated, but the DoD is filled in during sprint planning (once it is known for certain what will be built that week and with which tool). Do not leave tasks "in progress" without a defined DoD.

## Project Fields

| Field | Values ​​| Filled in when |
|---|---|---|
| Type | Epic / Story / Task | Upon issue creation |
| Priority | P0 / P1 / P2 | Upon issue creation (inherited from the backlog) |
| Story Points | Fibonacci (1, 2, 3, 5, 8, 13) | Stories only; upon issue creation |
| Sprint | Corresponding iteration | During sprint planning |
| Status | Based on board workflow | Updated during the sprint |

