# docs/PLANNING_RULES.md

## When a plan file is required
Create `docs/plans/<slug>.md` before editing code if any of these is true:
- more than 3 files will change
- DB schema/migrations will change
- auth/session/security behavior will change
- deployment or infra will change
- task has multiple valid architectural options
- estimated work spans multiple edit/test cycles

## Plan file structure
- Goal
- Current state
- Constraints
- Proposed changes
- Risks
- Validation steps
- Rollback notes

## Execution rule
Do not start broad edits until the initial plan file exists.
Update the same plan file as facts change during implementation.
