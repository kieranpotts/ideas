# Contributing

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

Anyone can raise an idea, and anyone with write access can write one up as a
product requirements document (PRD). Use this guide to take an idea from first
mention to a decision. See the [documentation](./docs/) for help deciding what
to write up and what to include.

> [!IMPORTANT]
> The terms REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD, SHOULD NOT,
> OPTIONAL, and MAY have the meanings defined in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Lifecycle

Record the current state in the document's `Status` field. From the first
review onward, keep the pull request (PR) label in sync with that field.
Replace the previous state label at each transition. When a later PRD
supersedes an earlier one, update the original, merged PR.

- `DRAFT`: The PRD is being written.

- `PROPOSED`: The PRD is complete and open for feedback from stakeholders.

- `ACCEPTED`: The idea is worth pursuing, and the PRD is ready to be turned into
  a specification.

- `REJECTED`: The idea will not be taken forward.

- `SUPERSEDED`: The PRD, previously accepted, has been replaced by a later one.

The diagram and table show all permitted transitions.

```mermaid
stateDiagram-v2
  direction LR
  [*] --> DRAFT
  DRAFT --> PROPOSED
  PROPOSED --> ACCEPTED
  PROPOSED --> REJECTED
  ACCEPTED --> SUPERSEDED
  REJECTED --> [*]
  SUPERSEDED --> [*]
```

| From        | To         | Condition                                     |
| ----------- | ---------- | --------------------------------------------- |
| _(new PRD)_ | DRAFT      | Idea worth pursuing. PRD being written.       |
| DRAFT       | PROPOSED   | PRD complete. Feedback solicited.             |
| PROPOSED    | ACCEPTED   | Ready, and approved by the product owner.     |
| PROPOSED    | REJECTED   | The product owner decides not to pursue it.   |
| ACCEPTED    | SUPERSEDED | Replaced by a newer, accepted PRD.            |

Transitions not listed above are not permitted. A PRD MUST NOT move backwards
and MUST NOT skip states.

To abandon a `DRAFT`, close the PR without merging and delete the branch.
Reserve `REJECTED` for a complete PRD that stakeholders reviewed and declined.

A PRD is merged as soon as it is decided. It does not track what happens next.
To find out whether an accepted idea has been specified or released, see the
[software requirements specification](https://github.com/kieranpotts/specs).

## Workflow

> [!TIP]
> [Agent skills](./.agents/skills/) are available to help automate some steps in
> this workflow. Using agents for state transitions is RECOMMENDED.

1.  Raise the idea as a
    [discussion](https://github.com/kieranpotts/ideas/discussions) in the
    "Ideas" category. Describe the problem, and a rough solution if you have
    one. Most ideas need go no further than this. Close the discussion if the
    idea is not worth writing up.

2.  To take the idea forward, branch off `latest/main` using the naming
    convention `latest/idea/<slug>`, where `<slug>` is a short,
    hyphen-delimited description of the idea, eg.
    `latest/idea/self-service-refunds`.

3.  Change to the new branch. Copy the [template](./ideas/TEMPLATE.md) to
    `ideas/<slug>/README.md`.

4.  Draft the PRD. See the [index](./ideas/INDEX.md) for examples.

5.  Supporting files are OPTIONAL. Store research, sketches, and other
    evidence alongside the PRD and link to each file from `README.md`.

6.  Commit your changes and open a pull request titled `create: <description>`,
    initially as a draft. Link the PR and the discussion to each other, and
    record both in the PRD.

7.  When the PRD is ready for review, set `Status` to `PROPOSED`, mark the PR
    ready, and apply `#proposed`.

8.  Invite comments from the stakeholders the PRD names. Revise it in response
    to their feedback, and settle any open question that blocks a decision.

9.  Record the decision. Set `Decided by` and `Decision date`, and explain the
    outcome in the `Decision` section. Replace `#proposed` with the label that
    matches the decision.

    - **Accepted.** Check the PRD is
      [ready to accept](./docs/ready-to-accept.md). Set `ACCEPTED` and apply
      `#accepted`. Squash-merge with `update: <description> - ACCEPTED`.
    - **Rejected.** Set `REJECTED` and apply `#rejected`. Squash-merge with
      `update: <description> - REJECTED`.

10.  Close the discussion and delete the branch. Add the PRD to the
     [index](./ideas/INDEX.md) with the next sequential number and commit
     the index change directly to `latest/main`.

11.  To take an accepted PRD forward, open a proposal in the
     [specs repository](https://github.com/kieranpotts/specs). Link to the
     merged PRD from the proposal's `Origin` field.

12.  If a later accepted PRD replaces this one, link both PRDs by index number
     using `Supersedes` and `Superseded by`. Mark the original PRD
     `SUPERSEDED`, update its `Last updated` date and index row, and replace
     `#accepted` with `#superseded` on its merged PR.

## Rules

- Not every change needs a PRD. Write one for a new product, a new capability,
  or a significant change to an existing one, where stakeholders need to agree
  on the goal and scope. Smaller changes MAY go straight to a proposal in the
  [specs repository](https://github.com/kieranpotts/specs).

- All artifacts MUST be written in American English.

- PRDs MUST be written in business language that a non-technical reader can
  follow. They MUST NOT contain code, technical designs, or formal acceptance
  criteria. Technical decisions belong in an
  [RFC](https://github.com/kieranpotts/rfc), and acceptance criteria in the
  [specification](https://github.com/kieranpotts/specs).

- Each PRD MUST have one main Markdown file, named `README.md`. Other artifacts
  in the directory MUST be referenced from it – if it's not referenced, it's
  not part of the PRD.

- Each PRD SHOULD cover one capability that can be reviewed, decided, and
  specified independently of any other. One PRD MAY lead to several proposals
  in the specification.

- Reviewers SHOULD discuss the idea in the linked thread and use PR comments
  for edits to the PRD.

- Once a PRD is `PROPOSED`, the author SHOULD NOT make further material
  changes to it except in response to reviewer feedback.

- The [`ideas/`](./ideas/) directory MUST be treated as an append-only log. Once
  a PRD is merged into `latest/main`, its document is immutable – only the
  `Status` field, `Last updated` date, and cross-references MAY change
  thereafter. Specifications link to the merged PRD as the record of what was
  originally asked for, so it has to stay as it was when it was agreed.

- PRDs in the `latest/main` branch, including `REJECTED` ones, MUST NOT be
  deleted, and their directories MUST NOT be renamed. To change what was agreed,
  or to revisit a rejected idea, write a new PRD.

- The issue tracker MUST NOT be used for managing ideas; it is reserved for
  maintenance work on this repository itself.

## Tools

### Pre-commit hooks

The [pre-commit](https://pre-commit.com) framework is RECOMMENDED for
local validation. Install it once for your user account.

```bash
pipx install pre-commit
```

Run the following command in each repository where you want to enable checks.

```bash
pre-commit install
```

This installs the `pre-commit` and `commit-msg` hooks. To change which checks
run, edit [the pre-commit configuration](./.pre-commit-config.yaml).

## Contributor license agreement

<!-- Delete this for closed source projects. -->

By opening a pull request to this repository, you accept and agree to the
following terms and conditions:

- You agree that your contribution may be distributed under the terms of the
  [CC0 1.0 Universal license](./LICENSE.txt), effectively releasing it to the
  public domain.

- You certify that your contribution is either created in whole by you and you
  have the right to distribute it under the designated license, or is based on a
  previous work with a compatible license that permits distribution and
  modification under the designated license.

- You understand and agree that your contribution is public and that a record of
  it, including all personal information you submit with it, is maintained
  indefinitely and may be redistributed consistent with the designated license.
