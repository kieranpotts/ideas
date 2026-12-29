# Propose idea

Handles the `DRAFT` → `PROPOSED` transition.

Checks the product requirements document (PRD) is complete, sets its status to
`PROPOSED`, applies the `#proposed` label, and takes the pull request out of
draft so that stakeholders can review it.

The agent is told not to decide whether to pursue the idea. Proposing invites a
decision; it does not take one.

## Interactivity

Interactive. The agent may prompt the user to choose which PRD to propose, when
the target cannot be inferred from the checked-out branch. Once the target is
known, the completeness check is applied without further prompting.

## How to invoke

> Propose idea

> Propose this PRD

> Take this PRD out of draft

> This PRD is ready for stakeholder review.

## Outcomes

If the PRD passes the check, its status is `PROPOSED`, and its pull request is
out of draft and labeled `#proposed`. If it doesn't, the agent lists what's
missing and changes nothing.

## Recommended models

A mid-tier model is sufficient for this skill. It checks a document for
completeness, and decides nothing about the merits of the idea.

## Related skills

- [**draft-idea**](../draft-idea/) — Scaffolds the PRD, its pull request, and
  its discussion thread. This skill picks the PRD up once it has been written.

- [**accept-idea**](../accept-idea/) — Takes the PRD forward once stakeholder
  review has concluded in its favor.

- [**reject-idea**](../reject-idea/) — Takes the PRD out of the lifecycle if
  stakeholder review concludes against it.

## References

- [Contributing guidelines](../../../CONTRIBUTING.md) — The PRD lifecycle, the
  permitted state transitions, and the workflow this skill implements a step of.
