---
name: draft-idea
description: >-
  Scaffold a product requirements document (PRD) for a new product idea. Use
  this skill when the user wants to write up an idea, or says something like
  "draft an idea", "new idea", "start a PRD", or "write up this discussion as a
  PRD". Do not use this skill to write the content of the PRD, or to draft a
  proposal for the software requirements specification.
compatibility: >-
  requires Read, Write, Edit, Bash (git, gh)
license: CC0-1.0
---

# Draft idea

Scaffold a new PRD, ready for its author to complete and take forward to
stakeholders. This is the entry point to the PRD lifecycle, and it leaves the
PRD at `DRAFT`. Do not write the PRD's content sections.

## Parameters

Infer the inputs from the conversation, working directory, and environment.
Ask the user if a required input is missing or ambiguous.

- **Description of the idea (REQUIRED)** — A one-line summary. Take it from the
  discussion thread if the user supplies one. Prompt the user if the
  surrounding context does not supply either.

- **Discussion thread (OPTIONAL)** — The number or URL of the discussion where
  the idea was raised. When absent, this skill looks for one, and opens one if
  there is none.

## Success criteria

- Branch `latest/idea/<slug>` MUST exist and MUST be checked out.

- `ideas/<slug>/README.md` MUST exist, a copy of `ideas/TEMPLATE.md` with the
  metadata header filled in and its `Status` field set to `DRAFT`.

- A draft pull request titled `create: <short lowercase description>` MUST be
  open, carrying no lifecycle label.

- Exactly one discussion thread MUST be open for the idea, linked from the
  document's `Discussion thread` field and from the pull request body.

- The document's content sections MUST still hold the template's placeholder
  text, and a PRD number MUST NOT have been assigned.

## Step-by-step instructions

1.  Determine the description and slug.

    Establish a short, hyphen-delimited slug, eg. `self-service-refunds`. Derive
    it from what the user said about the idea, or from the discussion. Prompt
    the user if neither describes it.

2.  Check for earlier PRDs on the same subject.

    Search [the index](../../../ideas/INDEX.md) and the open pull requests. If
    the idea was accepted or rejected before, tell the user and ask whether to
    continue before you create anything.

3.  Create the branch.

    ```sh
    git checkout latest/main
    git pull --rebase
    git checkout -b latest/idea/<slug>
    ```

4.  Create the PRD from the template.

    Copy `ideas/TEMPLATE.md` to `ideas/<slug>/README.md`.

5.  Fill in the title and metadata header.

    - `Authors`: the Git user's name and GitHub handle — run
      `git config user.name` if needed.
    - `Created` and `Last updated`: today's date, in `YYYY-MM-DD` format.
    - `Status`: `DRAFT`.

    Leave the content sections as they are. Leave the remaining metadata fields
    blank for now — except `PR` and `Discussion thread`, which are filled in
    later in this procedure.

6.  Commit and open a draft pull request.

    ```sh
    git add ideas/<slug>/
    git commit -m "create: <short lowercase description>"
    git push -u origin latest/idea/<slug>
    gh pr create --draft --title "create: <short lowercase description>" --fill
    ```

    Record the returned PR number in the document's `PR` field.

7.  Find or open the discussion thread.

    Use the thread the user supplied. Otherwise, look for an open discussion of
    the same idea. `gh` has no native discussion command, so use the GraphQL
    API, which also returns the IDs you need to create one:

    ```sh
    gh api graphql -f query='
      query($owner:String!, $name:String!) {
        repository(owner:$owner, name:$name) {
          id
          discussionCategories(first:20) { nodes { id name } }
          discussions(first:100, states:OPEN) { nodes { number title url } }
        }
      }' -F owner=<owner> -F name=<repo>
    ```

    If there is a likely match, confirm it with the user. If there is none,
    create a discussion in the `Ideas` category and capture its URL:

    ```sh
    gh api graphql -f query='
      mutation($repoId:ID!, $categoryId:ID!, $title:String!, $body:String!) {
        createDiscussion(input:{repositoryId:$repoId, categoryId:$categoryId, title:$title, body:$body}) {
          discussion { url }
        }
      }' -F repoId=<repoId> -F categoryId=<categoryId> \
        -f title="idea: <short lowercase description>" \
        -f body="Discussion thread for the <short lowercase description> PRD (PR #<number>). Please leave all feedback here, not on the pull request."
    ```

8.  Cross-link the thread and the pull request.

    Record the discussion's URL in the document's `Discussion thread` field, and
    add it to the pull request body:

    ```sh
    gh pr edit <number> --body "$(gh pr view <number> --json body -q .body)

    Discussion thread: <discussionUrl> — Please leave all review feedback there, not on this pull request."
    ```

    If the thread already existed, add a comment to it that links to the pull
    request:

    ```sh
    gh api graphql -f query='
      query($owner:String!, $name:String!, $number:Int!) {
        repository(owner:$owner, name:$name) { discussion(number:$number) { id } }
      }' -F owner=<owner> -F name=<repo> -F number=<discussionNumber>

    gh api graphql -f query='
      mutation($id:ID!, $body:String!) {
        addDiscussionComment(input:{discussionId:$id, body:$body}) { comment { url } }
      }' -F id=<discussionId> \
        -f body="This idea is being written up as a PRD in PR #<number>. Please leave all feedback here, not on the pull request."
    ```

    Then commit and push the document change:

    ```sh
    git add ideas/<slug>/
    git commit -m "chore: link pull request and discussion thread"
    git push
    ```

9.  Report what you did. Tell the user that the PRD can now be written, by hand
    or in a discovery session on this branch, following
    [the best practices](../../../docs/best-practices.md).

## Rules

- You SHOULD only draft a PRD for an idea that stakeholders need to agree on.

  Small changes go straight to a proposal in the software requirements
  specification, and bugs go to the issue tracker of the affected code
  repository. If the request looks too small to warrant a PRD, say so before
  drafting.

- You MUST NOT bundle more than one PRD into a single branch or pull request.

  Each PRD has to be reviewable, decidable, and mergeable on its own. If the
  user describes several independent ideas, recommend a separate PRD for each.

- You MUST branch from `latest/main`, not from any other branch.

  If the local `latest/main` is behind the remote, pull first, rebasing to keep
  the history linear.

- You MUST open the pull request as a draft.

  The draft status is what distinguishes `DRAFT` from `PROPOSED` on the remote.

- You MUST NOT open a second discussion for an idea that already has one.

  The thread where the idea was raised is where its review continues, so that
  the whole conversation is in one place.

- You MUST NOT assign a PRD number.

  Numbers are assigned in `ideas/INDEX.md` only when a PRD is merged into
  `latest/main`.

- You MUST NOT write the PRD's content sections.

  Requirements come from the customer. Placeholder text shows what still has to
  be asked; plausible invention hides it.

## Edge cases

- If the `gh` client is unavailable or not authenticated, then stop and report
  the failure. Leave the branch and the document in place so the user can open
  the pull request and discussion by hand.

- If the repository has no `Ideas` discussion category, then create the
  discussion in the closest available category and tell the user.
