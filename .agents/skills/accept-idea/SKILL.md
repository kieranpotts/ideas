---
name: accept-idea
description: >-
  Accept a proposed product requirements document (PRD) and merge it. Use this
  skill when the user says something like "accept this idea", "accept this PRD",
  "approve this PRD", or "we're going ahead with <topic>". Do not use this skill
  to write a specification from a PRD, or to accept a specification proposal.
compatibility: >-
  requires Read, Edit, Bash (git, gh)
license: CC0-1.0
---

# Accept idea

Transition a PRD from `PROPOSED` to `ACCEPTED`: verify that it is ready, record
the decision, and merge the document into `latest/main`, where it becomes the
agreed input to a specification. Do not write the specification.

## Parameters

Infer the inputs from the conversation, working directory, and environment.
Ask the user if a required input is missing or ambiguous.

- **Target (REQUIRED)** — The PRD to accept. Infer it from the checked-out
  branch (`latest/idea/<slug>`). If on `latest/main`, use the user's
  description, or list the open `#proposed` pull requests and ask the user to
  choose.

- **Reasons for the decision (REQUIRED)** — Infer them from the conversation or
  the discussion thread, and ask the user if neither gives them.

- **Decision date (OPTIONAL)** — The date the approval was given. Assume today
  if the user does not say otherwise.

## Success criteria

- The document's `Status` field MUST be `ACCEPTED`, `Last updated` MUST be
  today's date, and `Decided by`, `Decision date`, and the `Decision` section
  MUST be filled in.

- The pull request MUST carry `#accepted` and MUST NOT carry `#proposed`.

- The pull request MUST be squash-merged into `latest/main` with the message
  `update: <short lowercase description> - ACCEPTED`, and its branch deleted
  upstream.

- The discussion thread MUST be closed as resolved.

- A row for the PRD MUST have been added to `ideas/INDEX.md` on `latest/main`,
  with the next sequential number and `ACCEPTED` status.

- The PRD document MUST NOT have changed outside its metadata header, `Status`,
  and `Decision` section.

## Step-by-step instructions

1.  Identify the PRD and confirm it is `PROPOSED`.

    Infer the target from the checked-out branch (`latest/idea/<slug>`). If on
    `latest/main`, use the user's description to infer the target if they gave
    one; otherwise list the open `#proposed` pull requests and ask the user to
    choose:

    ```sh
    gh pr list --label "#proposed" --json number,title,headRefName
    ```

    Check out the branch and read `ideas/<slug>/README.md`. Check its `Status`
    field is `PROPOSED` and the pull request carries `#proposed` and is not a
    draft:

    ```sh
    gh pr view <number> --json labels,isDraft
    ```

2.  Verify the rules.

    Read the document in full and check it against
    [the checklist](../../../docs/ready-to-accept.md) and each rule below.
    Report any failure and stop without changing anything.

3.  Update the document.

    - Set the `Status` field to `ACCEPTED`.
    - Update `Last updated` to today's date.
    - Fill in `Decided by` and `Decision date`.
    - Replace the placeholder in the `Decision` section with the outcome and the
      reasons for it.

    Change nothing else.

4.  Switch the lifecycle label.

    ```sh
    gh pr edit <number> --add-label "#accepted" --remove-label "#proposed"
    ```

5.  Commit and push.

    The push is mandatory: the merge in the next step lands the _remote_
    branch, so an unpushed commit would leave `Status: ACCEPTED` behind.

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
    gh pr merge <number> --squash --subject "update: <short lowercase description> - ACCEPTED" --delete-branch
    ```

7.  Delete the branch, if it was not deleted automatically.

    ```sh
    git push origin --delete latest/idea/<slug>
    ```

8.  Close the discussion thread.

    Find the discussion linked from the document's `Discussion thread` field,
    look up its node ID, and close it as resolved — `gh` has no native
    discussion command, so use the GraphQL API:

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

    First check out `latest/main` and pull the merge.

    ```sh
    git checkout latest/main
    git pull --rebase
    ```

    Find the highest number in [the index](../../../ideas/INDEX.md), increment
    by one, and zero-pad to four digits (eg. `0006` → `0007`). Add a row for
    this PRD — its number, title, `ACCEPTED` status, `Decision date`, and a link
    to its directory (`ideas/<slug>/`).

    Commit this directly to `latest/main`, and push:

    ```sh
    git add ideas/INDEX.md
    git commit -m "chore: assign prd <number>"
    git push
    ```

10.  Report what you did, naming the number the PRD was assigned. Tell the user
     that the PRD is ready to be specified, and that the resulting proposal
     should link to the merged PRD as its origin. If this PRD replaces an
     earlier one, say that the earlier one can now be superseded.

## Rules

- You MUST NOT accept a PRD that is not currently `PROPOSED`.

  Never accept a draft, and never move a PRD backwards.

- The PRD MUST meet every criterion in
  [the checklist](../../../docs/ready-to-accept.md).

  Once merged it can't be corrected, and whoever specifies it will have nothing
  else to go on.

- Stakeholder review MUST have concluded, and the user MUST have said that the
  decision is to accept.

- Every PRD listed under `Depends on` MUST itself be accepted.

- You MUST NOT fill a gap in the document yourself.

  Requirements come from the customer. Report the gap for the author to resolve.

- You MUST push before merging.

  `gh pr merge` merges what is on the remote. A status change committed
  locally but not pushed is silently dropped from `latest/main`, leaving the
  merged PRD still reading `PROPOSED`.

- You MUST NOT merge without explicit instruction from the user.

- Once merged, you MUST NOT change any document field other than `Status`,
  `Last updated`, and cross-references.

## Edge cases

- If the direct push to `latest/main` in step 9 is rejected by branch
  protection, then move the commit to a new branch, push that, and open a small
  pull request for it. Tell the user why, and wait for their go-ahead before
  merging it.
