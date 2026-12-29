Copy the "Summary" section from the PRD here.

- Discussion thread: [Link] (REQUIRED)

> [!IMPORTANT]
> Discuss the idea in the linked thread. Use PR comments for edits to the
> documents.

----

## Checklist

PRD authors MUST keep this checklist current. They MUST NOT merge until
the PRD is `ACCEPTED` or `REJECTED`. See the
[PRD lifecycle](../CONTRIBUTING.md#lifecycle).

### Open a draft PR

- [ ] Link to the idea's discussion thread above. Open one if there isn't one.
- [ ] Update the PRD with links to this PR and the discussion.
- [ ] Set the PRD's `Status` to `DRAFT`.

### Request comments (`DRAFT` → `PROPOSED`)

- [ ] The PRD is complete enough to invite stakeholder review.
- [ ] There is no placeholder text remaining in the PRD, except under
      `Decision`.
- [ ] Every open question names the person who should answer it.
- [ ] The PRD's `Status` is updated to `PROPOSED`.
- [ ] The PR is marked "ready for review" (taken out of draft status).
- [ ] The `#proposed` label is applied to the PR.

### Record the decision (`ACCEPTED` or `REJECTED`)

- [ ] Feedback is gathered from all the stakeholders named in the PRD.
- [ ] If accepted, the PRD is [ready to accept](../docs/ready-to-accept.md).
- [ ] The `Decision` section explains the outcome and the reasons for it.
- [ ] The `Decided by` and `Decision date` fields are filled in.
- [ ] The PRD's `Status` is `ACCEPTED` or `REJECTED`.
- [ ] The `#proposed` label is removed from the PR.
- [ ] Either the `#accepted` or `#rejected` label is applied to the PR.

### Merge

- [ ] Squash-merge the PR, with a message of the form `update: <description> -
      ACCEPTED|REJECTED`.
- [ ] Close the discussion thread.

### After merging

- [ ] Add the PRD to `ideas/INDEX.md`, with the next sequential number.
