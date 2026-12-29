# Ready to accept

Use this checklist before moving a PRD from `PROPOSED` to `ACCEPTED` in the
[PRD lifecycle](../CONTRIBUTING.md#lifecycle). A PRD MUST meet every criterion
before acceptance.

Use the discussion thread to decide whether the idea is worth pursuing. Use this
checklist to decide whether there is enough here to write a specification from.

## The checklist

- **The outcome is clear.** The PRD states the problem, the goal, the reason to
  act now, and a success measure that can be checked after launch.

- **The stakeholders are known.** It is clear who is affected by the change, and
  who can accept it.

- **The scope is stated in both directions.** The PRD lists what is included and
  what is deliberately excluded.

- **Every rule is a clear, declarative statement.** Two readers would understand
  it the same way.

- **Every rule has examples.** Each has at least one case where it applies, and
  one similar case where it doesn't.

- **Non-functional requirements are addressed.** Each has a measurable target
  where one exists. If there are none, the PRD says "None known".

- **Assumptions are separated from facts.** Anything the customer did not say is
  listed as an assumption.

- **No open question blocks the specification.** Any that remain have an owner,
  and can be answered later without changing a rule or the scope.

- **The document is free of technical design.** A non-technical stakeholder can
  follow every sentence.

These criteria do not apply to a rejected PRD. A missing answer may be the
reason for rejecting it.

## When a PRD is not ready

Report the specific gap and pause. The author revises the PRD and brings it back
through the checklist. It stays in `PROPOSED` while it is being revised, and
MUST NOT move backwards to `DRAFT`.

## Related

- [Best practices](./best-practices.md): How to write a PRD that passes this
  checklist.

- [Contributing guide](../CONTRIBUTING.md): The full lifecycle this checklist
  sits within.

- [`/accept-idea` skill](../.agents/skills/accept-idea/SKILL.md): The agentic
  workflow that verifies this checklist when moving a PRD from `PROPOSED` to
  `ACCEPTED`.
