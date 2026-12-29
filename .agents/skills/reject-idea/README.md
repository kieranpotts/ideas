# Reject idea

Handles the `PROPOSED` → `REJECTED` transition.

Records the rejection and the reasons for it in the product requirements
document (PRD), swaps the pull request's lifecycle label to `#rejected`, merges
the document into `latest/main` as a permanent record of the decision, closes
the discussion thread, and assigns the PRD its number in the index.

The agent is told never to delete a rejected PRD. The archive keeps every
decision, including the ones that went the other way, so the same ground is
not needlessly covered again later.

## Interactivity

Interactive. The agent may prompt the user to choose which PRD to reject, and
it must obtain the user's explicit confirmation twice: once that the decision
really is to reject, and again before the pull request is merged. It is not
suitable for unattended use.

## How to invoke

> Reject idea

> Reject this PRD

> The PRD was not approved

> We're not going to build personalized recommendations

## Outcomes

The PRD is merged into `latest/main` with the status `REJECTED`, and has a
number in the index. Its branch is deleted and its discussion thread is closed.

If branch protection blocks the index update, the agent opens a small pull
request for it and waits for your go-ahead.

## Recommended models

A mid-tier model is sufficient for this skill. The steps are procedural, but
holding the confirmation gate in front of them requires a bit more effort.

## Related skills

- [**propose-idea**](../propose-idea/) — Opens the review period that this skill
  closes against the PRD.

- [**accept-idea**](../accept-idea/) — The other outcome of the same review
  period, for an idea that is taken forward.

- [**draft-idea**](../draft-idea/) — The way back in. A rejected idea is
  revisited by drafting a fresh PRD, never by editing the rejected one.

## References

- [Contributing guidelines](../../../CONTRIBUTING.md) — The PRD lifecycle, the
  permitted state transitions, and the workflow this skill implements a step of.
