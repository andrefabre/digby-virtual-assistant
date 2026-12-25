---
status: accepted
date: 2026-12-25
supersedes: ADR-0006
---

# Career carries a 2h/week Floor from 2027; the portfolio site still splits by function

ADR 0006 gave Career no weekly Floor because its only work then was waiting
for the JSO role to re-advertise. ADR 0011 (restated in ADR 0012) gave Career
a Floor of 2h/week from 2027, and the 2027 annual plan, approved 2026-12-25,
gave Career steady work to spend it on: the website and LinkedIn profile, a
job application engine, and two networking events. This supersedes ADR 0006
in full and restates what still holds.

## The decision

- **Floor: 2h/week, every Week type, from 2027** (from ADR 0011, restated in
  ADR 0012). Through 2026 Career had no Floor. The Floor funds the Career key
  results in the annual and six-month plans; in Q1/Q2 2027 it is a 1h block
  on Saturday and Sunday.
- **Job applications are event-triggered, outside the Floor.** When a role
  Andre wants is advertised, Digby creates a task for it; nothing is tracked
  while waiting. The application engine key result exists so that each
  application takes 4 hours or less. JSO is no longer named in the Career
  objective.
- **The portfolio site splits by function, not by repo** (restated from ADR
  0006). The career half (experience, projects, LinkedIn link) sits under
  Career and is now a 2027 H1 key result. The business half (exegete.com.au
  service pages) sits under Business with the Exegesis doors work. Separate
  repos remain a build decision.
- **Networking is active, not parked.** Two networking events in 2027, one
  each half, are a committed key result.
- **Still open** (restated from ADR 0006): no intermediate role target
  between now and the 2033 specialist role (ADR 0003, ADR 0010); and the move
  to casual work if permanent part-time is not approved has no fixed
  trigger. It is a manual decision, recorded as an assumption and a risk in
  the 2027 annual plan, not one Digby prompts toward.

## Consequences

- `docs/categories.md`'s Career entry should drop the JSO-only Floor note,
  "Networking (parked)" and "no allocation" for the portfolio site.
