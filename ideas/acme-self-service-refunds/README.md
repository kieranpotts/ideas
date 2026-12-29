# Self-service refunds

> [!NOTE]
> This is a sample PRD, included to illustrate the format. It describes a
> fictional product for a fictional business ("acme").

- Authors: John Smith [@johnsmith]
- Created: 2026-03-17
- Last updated: 2026-04-09
- Decided by: Jane Doe
- Decision date: 2026-04-09
- PR: #12
- Discussion thread: https://github.com/acme/ideas/discussions/11

## Status

ACCEPTED

## Related

- Supersedes —
- Superseded by —
- Depends on —
- Related to —

## Summary

Let shoppers request a refund for a recent order themselves, and refund
straightforward requests without involving the support team.

## Outcome

**Problem:**

Shoppers can only get a refund by emailing support. They wait three working days
on average for a reply, and many write again to ask what is happening. Refund
requests take up about a third of the support team's time.

**Goal:**

Shoppers get a quick, predictable answer to a refund request. The support team
spends its time on the cases that need judgment.

**Why now:**

Online payment launched in December 2025. Refund requests have risen every month
since, and support is about to hire just to keep up.

**Success measure:**

Within three months of launch, 70% of refund requests are completed without
support involvement, and the average wait for a decision falls below one hour.

## Stakeholders

- **Shoppers:** Want their money back quickly, and to know where their request
  stands.

- **Support team:** Stops handling routine refunds. Continues to review the
  requests that fall outside the rules.

- **Finance team:** Reconciles refunds against payments, and needs a reason
  recorded for each one.

- **Head of Product:** Decides whether to pursue this, and whether it worked.

## Scope

**In-scope:**

- Requesting a refund for a whole order, or for individual items in it.
- Refunding automatically when a request meets the rules.
- Passing every other request to the support team.
- Telling the shopper the outcome.

**Out-of-scope:**

- Exchanges and store credit.
- Arranging or paying for return shipping.
- Changing the refund policy itself.
- Detecting fraud, beyond the value limit below.

## Rules

1.  A shopper can only request a refund for their own order.
2.  A refund is automatic if it is requested within 30 days of delivery and is
    worth $100 or less.
3.  A request that is not refunded automatically is passed to the support team,
    never declined automatically.
4.  An automatic refund goes back to the payment method used for the order.
5.  An item can only be refunded once.

## Examples

- **Rule 1, applies:** Priya signs in and requests a refund for a lamp she
  ordered last week.

- **Rule 1, doesn't apply:** Priya's partner ordered the lamp from their own
  account. Priya can't request the refund, but her partner can.

- **Rule 2, applies:** Sam requests a $40 refund 12 days after delivery. It is
  approved immediately.

- **Rule 2, doesn't apply:** Sam requests a $140 refund 12 days after delivery.
  It is within 30 days, but over the limit.

- **Rule 3, applies:** Sam's $140 request goes to the support team, and Sam is
  told that someone will review it.

- **Rule 3, doesn't apply:** Sam's $40 request was refunded automatically, so
  the support team never sees it.

- **Rule 4, applies:** Lee paid by credit card. The refund goes to that card.

- **Rule 4, doesn't apply:** Lee's card has since expired and the payment
  provider can't return the money to it. The support team arranges the refund
  with Lee directly.

- **Rule 5, applies:** Ana was refunded for one of two mugs. She can't request
  another refund for the same mug.

- **Rule 5, doesn't apply:** Ana can still request a refund for the second mug.

## Non-functional requirements

- A shopper gets a decision on an automatic refund within one minute, for 95% of
  requests.
- The request process meets WCAG 2.2 AA accessibility guidelines.
- A record of every refund, with its reason, is kept for seven years.

## Assumptions

- Most refund requests are for $100 or less. Support's estimate has not been
  checked against the payment records.
- Shoppers will give an honest reason for the refund if asked.

## Open questions

- Should the $100 limit vary by country? This doesn't block a decision: launch
  is in one country. (Owner: Finance team)

## Decision

Accepted. The support team confirmed the volume of routine requests, and the
finance team agreed to the $100 limit for launch. An earlier draft let the
system decline requests automatically. Reviewers objected that a wrong refusal
would cost more goodwill than a manual review costs time, so rule 3 was added.

## References

- [Web Content Accessibility Guidelines (WCAG) 2.2](https://www.w3.org/TR/WCAG22/)
