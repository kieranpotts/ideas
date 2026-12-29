# Agent skills

The following skills are available to support the management of product ideas,
and their product requirements documents (PRDs), via AI agents.

- **[draft-idea](./draft-idea/):** \
  Scaffolds a new PRD, ready to be written up.
  Cuts a `latest/idea/<slug>` branch from `latest/main`, prepares a fresh PRD
  from the template, opens a pull request in a draft state, and links it to the
  idea's discussion thread, opening one if there isn't one already.
  Sets the status to `DRAFT`.

- **[propose-idea](./propose-idea/):** \
  Handles the `DRAFT` → `PROPOSED` transition.
  Checks the PRD is complete and takes the pull request out of draft, ready
  for stakeholder review.

- **[accept-idea](./accept-idea/):** \
  Handles the `PROPOSED` → `ACCEPTED` transition.
  Checks the PRD is ready to accept, records the decision, and merges the PRD
  into the `latest/main` trunk.

- **[reject-idea](./reject-idea/):** \
  Handles the `PROPOSED` → `REJECTED` transition.
  Rejects a proposed PRD and merges its document as a permanent record of
  the decision.

- **[supersede-idea](./supersede-idea/):** \
  Handles the `ACCEPTED` → `SUPERSEDED` transition.
  Retires an accepted PRD once a later, accepted PRD has replaced it.

## Workflow

```mermaid
flowchart LR
  draft["🤖🧑<br/><b>draft-idea</b>"]:::interactive
  write["🧑<br/>write PRD"]:::anthropic
  propose["🤖🧑<br/><b>propose-idea</b>"]:::interactive
  accept["🤖🧑<br/><b>accept-idea</b>"]:::interactive
  reject["🤖🧑<br/><b>reject-idea</b>"]:::interactive
  supersede["🤖🧑<br/><b>supersede-idea</b>"]:::interactive

  draft ==> write
  write ==> propose
  propose ==> accept
  propose ==> reject
  accept -.-> supersede

  classDef agentic fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px
  classDef scripted fill:#e2e3e5,stroke:#4b5157,color:#383d41,stroke-width:1px
  classDef interactive fill:#cce5ff,stroke:#004085,color:#004085,stroke-width:2px,stroke-dasharray:6 3
  classDef anthropic fill:#d4edda,stroke:#155724,color:#155724,stroke-width:2px,stroke-dasharray:6 3
```

The skills in this project are focused on the mechanics of managing the
lifecycle of PRDs. For help with the content, instruct agents to use these
skills from my global skills collection:

- [**discover**](https://github.com/kieranpotts/skills/tree/latest/dev/skills/discover)
  interviews you about an idea and writes the PRD. Run it on the branch that
  `draft-idea` creates.

- [**specify**](https://github.com/kieranpotts/skills/tree/latest/dev/skills/specify)
  turns an accepted PRD into a software requirements specification.

## Compatibility

These skills are compatible with the [Agent Skills](https://agentskills.io/)
convention. Most agent harnesses support this convention natively, but
workarounds may be required for harnesses that do not.
