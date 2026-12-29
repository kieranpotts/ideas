# Personalized recommendations

> [!NOTE]
> This is a sample PRD, included to illustrate the format. It describes a
> fictional product for a fictional business ("acme").

- Authors: John Smith [@johnsmith]
- Created: 2026-01-20
- Last updated: 2026-02-11
- Decided by: Jane Doe
- Decision date: 2026-02-11
- PR: #6
- Discussion thread: https://github.com/acme/ideas/discussions/4

## Status

REJECTED

## Related

- Supersedes —
- Superseded by —
- Depends on —
- Related to —

## Summary

Show each shopper a selection of products chosen for them, based on what they
have viewed and bought before.

## Outcome

**Problem:**

Shoppers see the same products on the home page whoever they are. Many leave
without finding anything that interests them.

**Goal:**

Shoppers discover relevant products sooner, and buy more often.

**Why now:**

Two competitors launched similar features last year.

**Success measure:**

Orders per returning shopper rise by 5% within six months of launch.

## Stakeholders

- **Shoppers:** Want to find relevant products quickly, without feeling watched.

- **Marketing team:** Currently chooses the home page products by hand, and
  would hand over part of that work.

- **Data protection officer:** Must approve any new use of shoppers' personal
  data.

- **Head of Product:** Decides whether to pursue this.

## Scope

**In-scope:**

- Recommending products on the home page to shoppers who are signed in.
- Letting shoppers turn recommendations off.

**Out-of-scope:**

- Recommendations in emails and advertising.
- Recommendations for visitors who are not signed in.
- Personalized prices.

## Rules

1.  Recommendations are only based on a shopper's own activity with acme.
2.  A shopper who turns recommendations off sees the standard home page.
3.  A product that is out of stock is never recommended.

## Examples

- **Rule 1, applies:** Priya viewed three desk lamps yesterday, and sees desk
  lamps on the home page today.

- **Rule 1, doesn't apply:** Priya viewed desk lamps on another store's site.
  That has no effect on what acme shows her.

- **Rule 2, applies:** Sam turns recommendations off, and sees the products the
  marketing team has chosen.

- **Rule 2, doesn't apply:** Sam turns recommendations back on, and sees
  personal recommendations again.

- **Rule 3, applies:** A lamp that suits Priya sells out, and disappears from
  her recommendations.

- **Rule 3, doesn't apply:** One lamp is left in stock, so it can still be
  recommended.

## Non-functional requirements

- The home page appears no more slowly than it does today.

## Assumptions

- Shoppers leave because the products are irrelevant, rather than because of
  price or choice.
- Enough shoppers sign in for recommendations to make a difference.

## Open questions

- Do shoppers need to give consent first? (Owner: Data protection officer)
- What share of visits are from shoppers who are signed in? (Owner: Marketing
  team)

## Decision

Rejected. The marketing team found that only 8% of visits are from shoppers who
are signed in, so even a large improvement for them would not reach the target.
The first assumption also has no evidence behind it. The need for consent would
reduce the audience further.

Reconsider this if the share of signed-in visits rises above 30%, or if research
shows that irrelevant products are why shoppers leave.

## References

None.
