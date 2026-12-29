# Best practices

## Start with the problem

Describe the problem before the solution. "Shoppers wait three days for a
refund" leaves room for several answers. "Add a refund button" allows only one,
and hides the reason for wanting it.

If someone brings you a solution, ask what it would let them do that they can't
do today.

## Decide what to write up

Write a PRD when stakeholders need to agree on a goal and its limits: a new
product, a new capability, or a significant change to an existing one. Use the
discussion to find out whether there is enough interest.

Small, uncontroversial changes can go straight to a proposal in the
[specification](https://github.com/kieranpotts/specs). Bugs need neither.

## Cover one capability

Keep each PRD to something that can be accepted or rejected as a whole. If
reviewers want half of it, split it into two and link them.

## Agree on what is excluded

Listing what you will not do prevents more misunderstanding than any other part
of the document. Include anything a reasonable reader might expect to be
covered.

## Pair every rule with examples

A rule on its own is easy to agree with and easy to misread. Give a real case
where it applies, and a similar case where it doesn't. The second one shows
where the boundary is, and is often where people discover that they disagree.

## Choose a measure you can check

Pick a success measure that you can observe after launch, with a target and a
date. "Improve satisfaction" can't be checked. "70% of refunds completed without
support within three months" can.

## Separate facts from assumptions

Record what customers have told you as requirements, and what you believe as
assumptions. Test the assumptions that would sink the idea if they turned out to
be wrong. Sometimes that is enough to reject it.

## Keep the design out

Use words that everyone affected by the change would understand. Leave out
screens, data structures, and technology, unless one of them is a genuine
constraint on the business. Those choices are made later, by people who will
need room to make them well.

## Record the reasons for the decision

Explain a decision so that someone who wasn't there can follow it. For a
rejected idea, say what would have to change for the team to reconsider.
