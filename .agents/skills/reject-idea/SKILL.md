---
name: reject-idea
description: >-
  Reject a proposed product requirements document (PRD). Use this skill when the
  user says something like "reject this idea", "reject this PRD", "the PRD was
  not approved", or "we're not going to build <topic>". Do not use this skill to
  delete a PRD, to withdraw one that was never proposed, or to reject a
  specification proposal.
compatibility: >-
  requires Read, Edit, Glob, Bash (git, gh)
license: CC0-1.0
---

# Reject idea

Transition a PRD from `PROPOSED` to `REJECTED`. A rejected PRD is not
discarded: its document is merged into `latest/main` and preserved permanently
in `ideas/` as the record of the decision and its rationale, so the same ground
is not needlessly covered again later.

## Parameters

Infer the inputs from the conversation, working directory, and environment.
Ask the user if a required input is missing or ambiguous.

- **Target (REQUIRED)** — The PRD to reject. Infer it from the checked-out
  branch (`latest/idea/<slug>`). If on `latest/main`, use the user's
  description, or list the open `#proposed` pull requests and ask the user to
  choose.

- **Explicit confirmation that the decision is to reject (REQUIRED)** — Ask the
  user directly. Rejection is irreversible in this lifecycle: reopening the
  question means drafting a fresh PRD.

- **Reasons for the decision (REQUIRED)** — Infer them from the conversation or
  the discussion thread, and ask the user if neither gives them.

- **Decision date (OPTIONAL)** — The date the rejection was decided. Assume
  today if the user does not say otherwise.

## Success criteria

- The document's `Status` field MUST be `REJECTED`, `Last updated` MUST be
  today's date, and `Decided by`, `Decision date`, and the `Decision` section
  MUST be filled in.

- The pull request MUST carry `#rejected` and MUST NOT carry `#proposed`.

- The pull request MUST be squash-merged into `latest/main` with the message
  `update: <short lowercase description> - REJECTED`, and its branch
  deleted upstream.

- The discussion thread MUST be closed as resolved.

- A row for the PRD MUST have been added to `ideas/INDEX.md` on `latest/main`,
  with the next sequential number and `REJECTED` status.

- The PRD document MUST NOT have been deleted, and MUST NOT have changed
  outside its metadata header, `Status`, and `Decision` section.

## Step-by-step instructions

1.  Identify the PRD and confirm the decision.

    Infer the target from the checked-out branch (`latest/idea/<slug>`). If on
    `latest/main`, use the user's description to infer the target if they gave
    one; otherwise list the open `#proposed` pull requests and ask the user to
    choose:

    ```sh
    gh pr list --label "#proposed" --json number,title,headRefName
    ```

    Check out the branch and read `ideas/<slug>/README.md`. Check its `Status`
    field is `PROPOSED`, and confirm with the user that review has concluded and
    the decision is to reject.

2.  Verify the rules.

    Report any failure and stop without changing anything.

3.  Update the document.

    - Set the `Status` field to `REJECTED`.
    - Update `Last updated` to today's date.
    - Fill in `Decided by` and `Decision date`.
    - Replace the placeholder in the `Decision` section with the outcome and the
      reasons for it.

    Change nothing else — the document's substance is immutable from this
    point, and it is about to become the permanent record of the decision.

4.  Switch the lifecycle label.

    ```sh
    gh pr edit <number> --add-label "#rejected" --remove-label "#proposed"
    ```

5.  Commit and push.

    The push is mandatory: the merge in the next step lands the _remote_
    branch, so an unpushed commit would leave `Status: REJECTED` behind.

    ```sh
    git add ideas/<slug>/
    git commit -m "update: <short lowercase description>"
    git push
    ```

6.  Merge the pull request.

    Confirm with the user that the pull request is ready to merge into
    `latest/main` — do not merge without explicit instruction. Once confirmed,
    squash-merge it and delete the source branch upstream:

    ```sh
    gh pr merge <number> --squash --subject "update: <short lowercase description> - REJECTED" --delete-branch
    ```

7.  Delete the branch, if it was not deleted automatically.

    ```sh
    git push origin --delete latest/idea/<slug>
    ```

8.  Close the discussion thread.

    The PRD has merged, so its discussion is now closed. Find the discussion
    linked from the document's `Discussion thread` field, look up its node
    ID, and close it as resolved — `gh` has no native discussion command, so
    use the GraphQL API:

    ```sh
    gh api graphql -f query='
      query($owner:String!, $name:String!, $number:Int!) {
        repository(owner:$owner, name:$name) { discussion(number:$number) { id } }
      }' -F owner=<owner> -F name=<repo> -F number=<discussionNumber>

    gh api graphql -f query='
      mutation($id:ID!) {
        closeDiscussion(input:{discussionId:$id, reason:RESOLVED}) { discussion { closed } }
      }' -F id=<discussionId>
    ```

9.  After merge, assign the PRD number.

    The number is assigned only after merge. First check out `latest/main` and
    pull the merge.

    ```sh
    git checkout latest/main
    git pull --rebase
    ```

    Find the highest number in [the index](../../../ideas/INDEX.md), increment
    by one, and zero-pad to four digits (eg. `0006` → `0007`). Add a row for
    this PRD — its number, title, `REJECTED` status, `Decision date`, and a link
    to its directory (`ideas/<slug>/`).

    Commit this directly to `latest/main`, and push:

    ```sh
    git add ideas/INDEX.md
    git commit -m "chore: assign prd <number>"
    git push
    ```

10.  Report what you did, naming the number the PRD was assigned.

## Rules

- You MUST NOT reject a PRD that is not currently `PROPOSED`.

  Only a proposal that has been through stakeholder review can be rejected.
  A PRD still in draft is withdrawn by abandoning its branch, not by
  rejection.

- You MUST NOT delete the PRD document.

  Rejected PRDs are archived permanently as the record of the decision and
  its rationale. Deleting one destroys the institutional memory of a question
  already settled.

- Stakeholder review MUST have concluded, and the user MUST have explicitly
  confirmed that the decision is to reject.

  Do not proceed on an inference. Get the confirmation in words.

- The document MUST be a complete record of the decision.

  The `Outcome` and `Scope` sections are substantive, and the `Decision` section
  explains why the idea was turned down. The document is about to be archived
  permanently, so its rationale has to stand on its own without the discussion
  thread. It does not have to be ready to specify: a gap may be the reason for
  rejecting it.

- You MUST push before merging.

  `gh pr merge` merges what is on the remote. A status change committed
  locally but not pushed is silently dropped from `latest/main`, leaving the
  merged PRD still reading `PROPOSED`.

- You MUST NOT merge without explicit instruction from the user.

  Confirm the pull request is ready to merge before running the merge
  command.

- Once merged, you MUST NOT change any document field other than `Status`,
  `Last updated`, and cross-references.

  To revisit a rejected idea, draft a new PRD rather than editing this
  one.

## Edge cases

- If the direct push to `latest/main` in step 9 is rejected by branch
  protection, then move the commit to a new branch, push that, and open a small
  pull request for it. Tell the user why, and wait for their go-ahead before
  merging it. The step normally pushes directly because the next sequential
  number gives a reviewer nothing to weigh in on.
