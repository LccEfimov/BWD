# docs/IMPLEMENTATION.md

## Execution protocol
- Read `AGENTS.md`.
- Read the relevant `docs/plans/<task-slug>.md` if it exists.
- Treat the plan file as the source of truth.
- Work milestone by milestone.
- After each milestone:
  - run validations
  - fix failures immediately
  - update the plan file if facts changed
- Keep diffs scoped to the current task.
- Do not expand into adjacent features without explicit instruction.

## Validation protocol
Run the smallest meaningful validation first, then broader checks:
1. targeted tests
2. typecheck
3. lint
4. build
5. smoke run if infra or runtime behavior changed

## Safety protocol
Stop and report if you find:
- exposed secrets
- missing auth verification
- unsafe wallet flow
- unverifiable Telegram identity flow
- destructive migration risk
