# Draft idea

Scaffolds a new product requirements document (PRD), ready to be written up.

Cuts a `latest/idea/<slug>` branch from `latest/main`, prepares a fresh PRD from
the template, opens a draft pull request, and links it to the idea's discussion
thread. If the idea has not been discussed yet, the agent opens a thread. The
PRD's status is set to `DRAFT`.

The agent is told not to write the PRD's content. That comes from the author, or
from a discovery session with the customer.

## Interactivity

Interactive. The agent may prompt for a description of the idea if none can be
found in the surrounding context. It is not suitable for unattended or
away-from-keyboard use.

## How to invoke

> Draft idea

> Draft a PRD

> Start a PRD for self-service refunds

> Write up discussion #11 as a PRD

## Outcomes

You get a `latest/idea/<slug>` branch holding the new document, with its
metadata filled in. A draft pull request and a discussion thread are open and
linked to each other. The content sections are left to be written.

## Recommended models

A fast, cheap model is sufficient for this skill. The scaffolding is mechanical.

## Related skills

- [**propose-idea**](../propose-idea/) — Picks up where this skill stops, once
  the PRD has been written: it checks the document for completeness and takes
  the pull request out of draft for stakeholder review.

## References

- [Contributing guidelines](../../../CONTRIBUTING.md) — The PRD lifecycle, the
  permitted state transitions, and the workflow this skill implements the first
  steps of.

- [PRD template](../../../ideas/TEMPLATE.md) — The document this skill copies to
  create a new PRD.
