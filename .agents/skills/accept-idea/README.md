# Accept idea

Handles the `PROPOSED` → `ACCEPTED` transition.

Checks the product requirements document (PRD) is ready to accept, records the
decision and the reasons for it, and swaps the pull request's lifecycle label to
`#accepted`. It then merges the document into `latest/main`, closes the
discussion thread, and assigns the PRD its number in the index.

The agent is told not to start the specification. Accepting a PRD means that it
is worth specifying, which happens separately.

## Interactivity

Interactive. The agent may prompt the user to choose which PRD to accept, and
must obtain the user's explicit confirmation before the pull request is merged.
It is not suitable for unattended use.

## How to invoke

> Accept idea

> Accept this PRD

> Approve this PRD

> We're going ahead with self-service refunds

## Outcomes

The PRD is merged into `latest/main` with the status `ACCEPTED`, and has a
number in the index. Its branch is deleted and its discussion thread is closed.
If the PRD isn't ready to accept, the agent lists the gaps and changes nothing.

If branch protection blocks the index update, the agent opens a small pull
request for it and waits for your go-ahead.

## Recommended models

A mid-tier model is sufficient for this skill. The state transition is
procedural, but judging whether the PRD is ready requires a bit more effort.

## Related skills

- [**propose-idea**](../propose-idea/) — Opens the review period that this skill
  closes in the PRD's favor.

- [**reject-idea**](../reject-idea/) — The other outcome of the same review
  period, for an idea that is not taken forward.

- [**supersede-idea**](../supersede-idea/) — Retires an accepted PRD when a
  later one replaces it.

## References

- [Contributing guidelines](../../../CONTRIBUTING.md) — The PRD lifecycle, the
  permitted state transitions, and the workflow this skill implements a step of.

- [Ready to accept](../../../docs/ready-to-accept.md) — The checklist this skill
  verifies.
