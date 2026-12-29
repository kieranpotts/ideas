# Supersede idea

Handles the `ACCEPTED` → `SUPERSEDED` transition.

Retires an accepted product requirements document (PRD) once a later accepted
PRD has replaced it. Cross-references the two documents by their index numbers,
sets the old PRD's status to `SUPERSEDED`, updates its row in the index, and
relabels its original pull request.

Both PRDs are already merged, so the change is committed directly to
`latest/main` rather than through a pull request. The superseded document itself
is never deleted or rewritten.

## Interactivity

Interactive. The agent may prompt for either PRD when the pair cannot be
inferred from what the user said. Once both are identified, the change is
applied without further prompting, unless branch protection blocks the push. The
agent then opens a small pull request and waits for your go-ahead to merge it.

## How to invoke

> Supersede idea

> Supersede this PRD

> This PRD is replaced by the one for refunds and exchanges

## Outcomes

The old PRD's status is `SUPERSEDED` in its document, in the index, and on its
original pull request. The two documents refer to each other by number. The
change is pushed to `latest/main` in one commit.

## Recommended models

A fast, cheap model is sufficient for this skill. Identifying the two PRDs and
editing four fields is mechanical work.

## Related skills

- [**accept-idea**](../accept-idea/) — Puts a PRD into the `ACCEPTED` state that
  this skill retires it from, and assigns the index numbers the supersession is
  expressed in.

- [**draft-idea**](../draft-idea/) — Starts the successor PRD. A successor has
  to be accepted before it can supersede anything.

## References

- [Contributing guidelines](../../../CONTRIBUTING.md) — The PRD lifecycle, the
  permitted state transitions, and the workflow this skill implements the final
  step of.

- [Index](../../../ideas/INDEX.md) — The numbered catalog whose row this skill
  changes to `SUPERSEDED`.
