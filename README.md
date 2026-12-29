# 💡 Product Ideas

<!-- Agents MUST read `./AGENTS.md`. This document is primarily for humans. -->

**A template for devising product ideas and preparing requirements documents**
via version control.

Use a product requirements document (PRD) to pitch a new product, feature, or
improvement for [Project Name], agree on what it should achieve, and record
whether to pursue it. The archive includes rejected ideas so future readers
can see why the team turned them down.

An accepted PRD is the starting point for a change to the
[software requirements specification](https://github.com/kieranpotts/specs),
which makes the requirements precise and testable.

> [!NOTE]
> See also [TS-1](https://kieranpotts.com/standards/001),
> a technical standard for software requirements specifications, which
> explains how a PRD differs from a specification.

## Contents

- [**Ideas**](./ideas/) — The permanent archive of every PRD the team has
  decided on, including those that were ultimately rejected.

  - The [`INDEX`](./ideas/INDEX.md) lists all accepted, rejected, and
    superseded PRDs. See
    [open PRDs](https://github.com/kieranpotts/ideas/pulls) for those being
    written or under review, and
    [discussions](https://github.com/kieranpotts/ideas/discussions) for raw
    ideas.

  - Use the [`TEMPLATE`](./ideas/TEMPLATE.md) to start a new PRD.

- [**Contributing**](./CONTRIBUTING.md) — Step-by-step instructions to raise
  an idea, write it up, and shepherd it to a decision.

- [**Agents**](./AGENTS.md) and [**Skills**](./.agents/skills/) — Guidance and
  reusable workflows for coding agents.

- [**Documentation**](./docs/) — Further guidance on developing product ideas
  and writing useful requirements documents.

## Ecosystem

Use these seven repositories to answer different questions about the same
system.

- [**💡 Product Ideas**](https://github.com/kieranpotts/ideas) (this
  repository) — What should we build next, and why?

- [**📋 Software Requirements Specification (SRS)**](https://github.com/kieranpotts/specs)
  — What does the system do today? What changes have been proposed?

- [**📐 Design Docs**](https://github.com/kieranpotts/design) —
  How is the production system structured, and how do its parts interact?

- [**🗺️ Delivery Plans**](https://github.com/kieranpotts/plans) —
  Which tasks depend on each other, and what will ship next?

- [**💬 Requests for Comments (RFCs)**](https://github.com/kieranpotts/rfc) —
  Which technical options did the team consider, and why did it choose one?

- [**🔍 Architecture Audits**](https://github.com/kieranpotts/audits) —
  What structural problems did reviewers find in the code and data?

- [**⚠️ Risk Register**](https://github.com/kieranpotts/risks) —
  Which security and privacy risks remain, and how are they being managed?

The [**✨ Agent Skills**](https://github.com/kieranpotts/skills) collection
helps automate workflows across these repositories.

Separate repositories are useful when several teams or codebases share the
same documentation. For a standalone project, such as a small library, you
can keep the documentation alongside the code.

-----

Copyright © 2020-present Kieran Potts, [CC0 license](./LICENSE.txt)
