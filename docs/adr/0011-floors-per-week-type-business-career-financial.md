---
status: superseded by ADR-0012
date: 2026-12-06
supersedes: ADR-0007, ADR-0008
superseded: 2026-12-06
---

Superseded by [ADR 0012](./0012-pillars-stay-until-mid-2027-demand-data.md).

# Business, Career and Financial carry Floors per Week type from 2027

ADR 0007 gave Business no Floor and ADR 0008 gave Financial none, both
because the Floor idea was then only a single weekly number and neither
Category could honestly protect one. With Week types settled (issue #42,
`docs/academic-calendar.md`), a Floor can vary by the kind of week, and the
reasons for "no Floor" no longer hold for 2027. This supersedes both ADRs in
full and restates what still stands from each.

## The decision (Floors, from 2027)

- **Business:** 20h/week in a Break week; 2h/week in each in-semester Week
  type (Teaching, Independent Study, Assessment Revision, Final Assessment),
  with no cut in exam weeks.
- **Career:** 2h/week, every Week type.
- **Financial:** 1h per fortnight, every fortnight (budget review and update).
- Education and Health & Fitness are unchanged. Work (40h/week) is not a
  Category Floor. Lecture and workshop hours count inside a unit's study
  hours.

## Restated from ADR 0007 (Business)

- **No Floor through end of 2026**, as decided; the new Floor applies from 2027.
- One placeholder line stays in the Weekly Execution Plan, not per-Pillar,
  for optional ad-hoc momentum.
- The Sep 14 gate already happened early on Jul 25 and found the analytics
  instrumentation broken (Umami free tier gone), not an absence of demand.
  The remaining 2026 gates are binary: ~Nov 1 "is analytics working again?",
  Dec 31 "is analytics collecting for all doors?". Per-Pillar
  kill/adjust/scale decisions wait for the Jan 2027 review.
- No long-range revenue/customer/date target through 2030, until a Pillar is
  chosen to proceed. Zero Stripe sales to date folds into the Jan 2027
  analytics review.
- The portfolio site's business half (exegete.com.au services) is a Business
  content item.

## Restated from ADR 0008 (Financial)

- The Security+ $600 fee is solved, not a blocker: a $50/fortnight tracker
  projected to hit $600 by Nov 25.
- Bachelor of IT is $0 upfront (HECS-HELP); law degree fees stay untracked
  until the institution is chosen (revisit ~2028).
- Real gap: $0 in any savings/emergency buffer. The target figure (save rate
  and 12-month goal) waits for a 2027 budget planning pass; no long-range
  income/savings/net-worth target below the 2033 Destination figure
  ($300k/year, debt-free, $20k savings).
- The Exegesis-revenue-vs-$80k-salary comparison lives under Business.

## Consequences

- The Business and Financial entries in `docs/categories.md` already carry
  the new Floors (issue #43).
