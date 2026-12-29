# [Project Name] – Product Ideas

> [!IMPORTANT]
> The capitalized words REQUIRED, MUST, MUST NOT, RECOMMENDED, SHOULD,
> SHOULD NOT, OPTIONAL, and MAY are to be interpreted as described in
> [IETF RFC 2119](https://www.ietf.org/rfc/rfc2119.txt).

## Project overview

A template for product ideas, written up as product requirements documents
(PRDs) — what to build next, for whom, and why.

This repository is documentation, not code. There is nothing to build, lint,
or run.

## Project structure

- **`ideas/`** — The permanent, append-only archive of every PRD, including
  rejected ones. Each PRD is a directory (`ideas/<slug>/`) with a `README.md`
  file being the PRD itself. `INDEX.md` is the numbered catalog of accepted,
  rejected, and superseded PRDs. `TEMPLATE.md` is the starting point for a new
  PRD.

- **`docs/`** — General guidelines for humans and agents to get the most out
  of the process.

## Lifecycle

`DRAFT` → `PROPOSED` → `ACCEPTED` → `SUPERSEDED`, or `PROPOSED` → `REJECTED`.
No other transitions: never skip or reverse a state.

State is recorded in the document's `Status` field and, from `PROPOSED` on, as a
PR label (`#proposed`, `#accepted`, etc.), replacing the previous state's label.
To abandon a `DRAFT`, close its PR unmerged and delete the branch.

`ACCEPTED` means "worth specifying". It does not mean specified, scheduled, or
released: the software requirements specification (SRS) tracks what follows.

## Workflow

1.  Raise the raw idea as a discussion in the `Ideas` category.

2.  If it is worth pursuing, branch off `latest/main` as `latest/idea/<slug>`.

3.  Write `ideas/<slug>/README.md` from the template.

4.  Commit and open a draft PR titled `create: <description>`, description all
    lowercase. Link it to the discussion, and record both in the document's
    `PR` and `Discussion thread` fields.

5.  When ready, mark the PR ready and label it `#proposed`. Gather feedback in
    the discussion, and revise.

6.  On a decision, set `ACCEPTED` or `REJECTED`, complete the `Decision`
    section, swap the label, and squash-merge as
    `update: <description> - ACCEPTED|REJECTED`.

7.  Close the discussion, delete the branch, then add the PRD to
    `ideas/INDEX.md` with the next number, committing direct to `latest/main`.

8.  Specify an accepted PRD in the SRS, linking back to the merged PRD as the
    proposal's `Origin`.

## Tools

- **`make format`** — Format the Markdown files, in place. To format only some
  files, run `./run/format <file>...` directly.

## Rules

- Write in American English, and in business language. A PRD MUST NOT contain
  code, API or schema names, technical designs, or acceptance criteria.

- `latest/main` is the default branch. It MUST NOT contain a `DRAFT` or
  `PROPOSED` PRD.

- Each PRD SHOULD cover one capability that can be decided independently of any
  other. Link related PRDs.

- A PRD MUST keep the metadata header and `Status`, `Related`, and `Decision`
  sections from `ideas/TEMPLATE.md`, whichever tool or skill writes its content.

- Never invent requirements. Anything the customer did not say belongs under
  `Assumptions`, and anything unresolved under `Open questions`.

- Supporting artifacts MUST be referenced from the PRD's `README.md`.

- Once `PROPOSED`, SHOULD NOT change materially except in response to feedback.

- A PRD MUST NOT be accepted unless it is
  [ready to accept](./docs/ready-to-accept.md).

- In merged PRDs, only `Status`, `Last updated`, and cross-references MAY
  change. To change what was agreed, write a new PRD that supersedes it.

- Merged PRDs, including rejected ones, MUST NOT be deleted, and their
  directories MUST NOT be renamed. Other repositories link to them.

- The issue tracker MUST NOT be used to manage ideas, only repository
  maintenance.

- Agents SHOULD use `tmp/` at the repository root as their scratchpad. Create
  the directory as needed. Git ignores its contents.

## Skills

The `.agents/skills/` directory provides on-demand skills for managing the
lifecycle of PRDs. See the `README` in that directory for descriptions of the
available skills and their triggers. It is RECOMMENDED to use these skills
to drive state transitions.

`.claude/skills` is a symlink to `.agents/skills` for auto-discovery by
Claude Code.

## References

The following technical standards (TS) govern this project. Fetch and ingest
the relevant standards as needed for the task.

- [**TS-1: Software Requirements Specification**](https://kieranpotts.com/standards/001/AGENTS.md)
- [**TS-25: Technical Documentation**](https://kieranpotts.com/standards/025/AGENTS.md)
- [**TS-26: Technical Writing Style Guide**](https://kieranpotts.com/standards/026/AGENTS.md)
- [**TS-9: Version Control**](https://kieranpotts.com/standards/009/AGENTS.md)
