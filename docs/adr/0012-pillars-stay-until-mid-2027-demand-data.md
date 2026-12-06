---
status: accepted
date: 2026-12-06
supersedes: ADR-0011
---

# All four Pillars stay; per-Pillar decisions wait for demand data, mid 2027 at the earliest

ADR 0003 made Exegesis a product business, noting that three of the four
Pillars sell services. ADR 0011 then said per-Pillar kill/adjust/scale
decisions wait for the Jan 2027 review. The Demand Engine only starts
collecting data in January 2027, so no real read is possible before mid 2027.
This supersedes ADR 0011 in full and restates what still holds.

## The decision

- **Definitions.** DLV is a product: an app sold for a recurring fee. DRMO,
  Legal AI and Cyber Services are services (assessments, audits, scanning a
  client's file). A recurring audit is still a service, because each sale
  takes Andre's time.
- **No Pillar is dropped or reshaped now.** All four stay. Demand decides, not
  design.
- **Jan 2027 review** only confirms the Demand Engine is collecting data. No
  Pillar decisions.
- **Mid 2027 at the earliest**, for each Pillar ask two things: is anyone
  buying, and does each sale need Andre's time or does software do the work?
  Then decide keep, change or drop. The second answer shows which Pillars
  could keep running once Andre works in a law firm.
- **Time per customer once employed** is not decided: there are no clients
  yet and the Pillars may change, so it cannot be predicted.

## Restated from ADR 0011 (Floors from 2027)

- **Business:** 20h/week in a Break week; 2h/week in each in-semester Week
  type (Teaching, Independent Study, Assessment Revision, Final Assessment),
  no cut in exam weeks.
- **Career:** 2h/week, every Week type.
- **Financial:** 1h per fortnight, every fortnight.
- Education and Health & Fitness unchanged. Work (40h/week) is not a Category
  Floor. Lecture and workshop hours count inside a unit's study hours.
- No Business Floor through end of 2026; one placeholder line stays in the
  Weekly Execution Plan, not per-Pillar.
- Sep 14 gate already held early (Jul 25): analytics broken, not an absence of
  demand. The remaining 2026 gates are binary: ~Nov 1 "is analytics working
  again?", Dec 31 "is analytics collecting for all doors?".
- No long-range revenue/customer/date target through 2030, until a Pillar is
  chosen to proceed. Zero Stripe sales to date.
- The portfolio site's business half (exegete.com.au services) is a Business
  content item.
- Financial: the Security+ $600 fee is solved (tracker projected $600 by Nov
  25); Bachelor of IT is $0 upfront; law degree fees untracked until the
  institution is chosen (~2028); $0 savings buffer is the real gap, with the
  target figure waiting for a 2027 budget planning pass; no long-range
  income/savings target below the 2033 Destination figure ($300k/year,
  debt-free, $20k savings). The Exegesis-revenue-vs-$80k-salary comparison
  lives under Business.

## Consequences

- The Business entry in `docs/categories.md` now says no per-Pillar decision
  before mid 2027.
