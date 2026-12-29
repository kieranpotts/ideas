# Overview

A product requirements document (PRD) describes something worth building: the
problem, the people who have it, the outcome they want, and the limits of what
will be done about it. It gives stakeholders enough detail to decide whether to
go ahead.

This repository takes ideas from first mention to that decision, and keeps a
permanent record of each one.

## From idea to decision

Most ideas begin as a sentence or two. Raise them as
[discussions](https://github.com/kieranpotts/ideas/discussions), where it costs
little to explore an idea or to drop it.

Write a PRD when an idea has enough support to be worth the effort. Writing one
tests the idea: gaps and contradictions that are easy to miss in conversation
become obvious on the page. Stakeholders then review the PRD, and the product
owner accepts or rejects it.

Rejected PRDs are kept. When the same idea comes up again, the team can see what
was considered before, and check whether the reasons still hold.

## From decision to specification

Accepting a PRD means that the idea is worth specifying. The next step is a
proposal in the
[software requirements specification (SRS)](https://github.com/kieranpotts/specs),
which turns the PRD's rules and examples into testable acceptance criteria. The
proposal links back to the PRD as its origin.

The two documents do different jobs:

- A PRD is a snapshot. It records what was asked for, and why, at the time of
  the decision. It does not change after it is merged.

- The SRS is a living document. It describes what the system does now, and
  changes as the system changes.

Understanding usually improves while an idea is being specified and built.
Record the changes in the specification, and leave the PRD as it is. That way,
the team can compare the finished product with the original need. If the goal or
the scope itself changes, write a new PRD that supersedes the old one.

See
[PRD versus SRS](https://github.com/kieranpotts/specs/blob/latest/main/docs/prd.md)
for a fuller comparison.

## What this repository does not cover

- Precise, testable requirements belong in the
  [specification](https://github.com/kieranpotts/specs).

- Technical options belong in
  [requests for comments (RFCs)](https://github.com/kieranpotts/rfc).

- Priorities and sequencing belong in the
  [delivery plans](https://github.com/kieranpotts/plans), which include the
  roadmap.

- Bug reports belong in the issue tracker of the affected code repository.
