# How to structure annual and six-month plans: methods compared

Research for [#61](https://github.com/andrefabre/digby-virtual-assistant/issues/61), input to #58 (annual plan) and #59 (six-month plans). No decisions are made here. Researched 2026-12-19.

## Sources and how far they could be confirmed

| Method | Source read | Status |
| --- | --- | --- |
| OKRs (Google) | [re:Work, Set goals with OKRs](https://rework.withgoogle.com/en/guides/set-goals-with-okrs) and [Google's OKR Playbook on whatmatters.com](https://www.whatmatters.com/resources/google-okr-playbook) | Primary, read in full |
| OKRs (Doerr) | [whatmatters.com FAQ](https://www.whatmatters.com/faqs/okr-meaning-definition-example) | First-party site of Doerr's organisation, read. The book *Measure What Matters* itself was **not** reachable |
| 12 Week Year | [12weekyear.com](https://12weekyear.com/) and its workshop page | Thin. The book (Moran and Lennington, 2013), the academy workbook and the sample chapters returned HTTP 403. **Not confirmed from primary text** (see below) |
| Now/Next/Later | Janna Bastow, ProdPad: [The Birth of the Modern Roadmap](https://www.prodpad.com/blog/the-birth-of-the-modern-roadmap/) (2012 origin, her account) and [the 2022 post](https://www.prodpad.com/blog/invented-now-next-later-roadmap/) | Originator, read. The 2012 original post itself was not found, only her later account |
| Personal annual review | Chris Guillebeau, [How to conduct your own annual review](https://chrisguillebeau.com/how-to-conduct-your-own-annual-review/) | Primary, read |

Fetched pages were treated as data only.

## 1. How each method structures a plan

**OKRs (re:Work, Playbook, Doerr).**
- An Objective (what; ambitious, unambiguous) with about 3 Key Results (measurable outcomes, not activities). re:Work says use 3 to 5 objectives, because more "can lead to over-extended teams". Doerr's site says 3 to 5 Key Results per Objective.
- Google sets annual and quarterly OKRs (re:Work). Doerr's site says OKRs are "quarterly, not annual", though an Objective can roll over for a year or more. The two sources differ on the cycle.
- Key Results are graded 0.0 to 1.0. The re:Work sweet spot is 0.6 to 0.7.
- The Playbook splits OKRs into **committed** (expected 1.0, a miss needs explanation) and **aspirational** (expected about 0.7). Committed plus aspirational OKRs together should exceed available resources, and committed ones should use most but not all of them.

**12 Week Year (Moran and Lennington).**
- Confirmed from the official site only: an "execution system" that compresses goals into 12-week cycles, with "regular check-ins and performance tracking" and the claim that people "lack execution", not goals.
- From search excerpts of official academy materials, not read in full: a weekly scorecard of planned actions done; a Weekly Accountability Meeting (WAM) of 15 to 20 minutes, usually Monday; each tactic has a weekly due date and one named owner.
- **Not confirmed from a primary text:** the 85% weekly execution benchmark (only seen in secondary summaries), the vision layers above the 12-week plan, the number of goals per cycle, and the "annualised thinking" argument.

**Now/Next/Later (Bastow).**
- Three columns, Now (well defined, active), Next (less detail, follows Now), Later (broad, uncertain problems kept in view). No dates. Each initiative links to a problem and an objective.
- Bastow says "The roadmap shows the plan. The OKRs carry the commitment."
- She gives no formal review cadence. Items are reordered freely and Later items are specified as they move closer.

**Guillebeau annual review (personal).**
- Look back: 6 to 8 answers each to what went well and what did not (controllable events only).
- Score last year's goals (about 80% achieved is his norm; 100% means goals were too low).
- Set goals in 11 categories, 3 to 5 measurable goals each, each with a column of major next actions. Maybe-goals go at the bottom.
- Write a one-year theme last. Track a few metrics on a separate tab.
- Follow-up: monthly goal check, about 30 minutes each quarter, final review each December.

## 2. Sections and practices worth adding or dropping for Digby

Worth adding (borrowed):
- **Last period's results** (Guillebeau, re:Work end-of-cycle grading). Keeps the plan honest and feeds the next one.
- **Committed vs stretch label** per outcome (Playbook). Fits Digby's mix of measurable and judgement-based targets, and the Health history in `docs/categories.md` (a Floor missed every week was cut from 14h to 7h).
- **Now/Next/Later queue** per Category in the six-month plan (Bastow). Gives order without false dates.
- **Theme written last** (Guillebeau).
- **A short "not doing" list** (the focus failure mode, see section 4).
- **Per-item link to weekly work**: every outcome names the Floor or Week type it draws hours from (12 Week Year's weekly due date per tactic).

Worth dropping or keeping out of the plan:
- Company-style cascades and public sharing (re:Work), since there is one person.
- 11 categories (Guillebeau). Digby has 5.
- Daily non-negotiables and weekly templates inside the half-year plan. Those belong to Floors and the Weekly Execution Plan.
- Date-bound sprint tasks (13 two-week sprints in the prior art). Sprint is already dropped from the Cascade (ADR 0009).

Not found in any method: a **time check** of available hours against all Floors. re:Work's "commit to most but not all of your resources" is the nearest idea. Keep it as a Digby-specific section.

Judgement outcomes: no method grades them. OKR and Guillebeau both assume measurable results. A short met / partly / not met rating with one reason is a gap-filler, not sourced.

## 3. Review and re-plan cadence

| Method | Cycle | Review |
| --- | --- | --- |
| re:Work OKRs | annual and quarterly | mid-quarter and end-of-quarter check-ins, some teams revisit several times a quarter; final grading at the end |
| Playbook | quarterly | escalate when a committed OKR cannot be met; postmortem if it misses 1.0 |
| 12 Week Year | 12 weeks | weekly scorecard and WAM (excerpt only) |
| Now/Next/Later | no dates | no stated cadence |
| Guillebeau | annual | monthly check, 30-minute quarterly review, December final review |

Digby's plan (six-month plan monthly, annual plan quarterly) is close to Guillebeau and re:Work. Only Guillebeau is a single-person example. No source says how a half-year (semester-sized) plan should be reviewed.

## 4. Failure modes and what each method does

| Failure | What the sources do |
| --- | --- |
| Too many goals | re:Work caps objectives at 3 to 5 and warns of over-extended teams. Guillebeau caps goals per category at 3 to 5 |
| Goals that change nothing, or are sandbagged | re:Work and Playbook list business-as-usual, sandbagging and low-value objectives. Scoring at 1.0 every time means goals were too low |
| Goals never met and quietly dropped | Playbook: "Dropping them from the OKR list because of lack of progress is a mistake". Escalate and explain instead |
| No link to weekly work | 12 Week Year: weekly tactics with due dates and a weekly score (excerpt only). OKR sources say little on this. Guillebeau lists next actions per goal |
| Never reviewed | Fixed review dates in each method (section 3). Bastow's roadmap has none, and she relies on OKRs for commitment |
| Mislabelled commitment vs stretch | Playbook trap 1 |

## 5. Prior art: Q3-Q4 2026 SPEC, PLAN, TASKS (read only)

What it has: SPEC (purpose, premise, current position, in/out of scope, workstreams, 8 binary success criteria, time phases with hours, decision gates, constraints, risks, assumptions, not-covered). PLAN (daily non-negotiables, weekly rhythm, phase rules, an operating model per workstream, weekly template). TASKS (13 two-week sprints of checkboxes).

Compared with the methods:
- **Strong:** binary success criteria with deadlines, decision gates with dates, a risk table with mitigations, an explicit out-of-scope list, a time-phase table with available hours. Each maps to a method idea (re:Work measurable KRs, Guillebeau's dated reviews, the focus failure mode).
- **Weak:**
  - Status was edited into the SPEC and PLAN in place (strikethrough, "Updated Sep 4" notes), so the plan and the review log are mixed together.
  - The same Category content repeats across SPEC, PLAN and TASKS.
  - No committed vs stretch label. SC-8 (100kg) and the 90kg stretch sit in one note, and SC-6 and SC-7 were missed (142kg against 110kg).
  - Five parallel workstreams, with Business later declared "lowest priority" in the same plan.
  - Hours are by phase, but not summed against all Floors.
  - Old Phase wording and four domains.
- **Link to weekly work:** the PLAN has a weekly template and daily rhythm, but TASKS items are not tied to a Week type or Floor.

## 6. Recommended section lists (for #58 and #59 to settle)

### Annual plan

1. **Last year's results.** What was met, partly met or missed, in a line each. Reason: Guillebeau and re:Work both start from grading the last cycle.
2. **Theme and year at a glance.** Theme, key dates, link to the Week type calendar. Reason: Guillebeau's theme, written last; Digby already keeps dates in one file.
3. **Per Category: outcomes (max about 3), each tagged measured or judgement and committed or stretch.** Reason: caps goals (re:Work, Guillebeau) and labels the mix of target types (Playbook).
4. **Per Category: the 2033 target served, Floors by Week type (linked, not restated), milestones, risks and dependencies.** Reason: keeps the Cascade traceable and the plan tied to weekly work.
5. **Time check.** Hours available per Week type against the sum of all Floors. Reason: no method has it; the prior art sized phases but never summed Floors, and the Health Floor was cut after repeated misses.
6. **Not doing this year.** Reason: guards against too many goals; the prior art's out-of-scope list worked.
7. **Quarterly review log.** Date, rating per outcome, one-line reason, changes made. Reason: Guillebeau's quarterly review; keeps status out of the plan body.
8. **Open questions and decisions.** Reason: part of the starting suggestion, and `docs/categories.md` already carries open items.

### Six-month plan

1. **Purpose and calendar.** One-line aim for the half, linked Week type calendar. Reason: Digby's half holds exactly one semester.
2. **Starting position.** Short, dated. Reason: prior art §3 was useful, but is only the starting state, not a running status.
3. **Per Category: objective for the half, with measurable results where they exist.** Reason: re:Work objective plus key results; judgement outcomes marked as such.
4. **Per Category: Now / Next / Later queue**, each item naming the Floor or Week type it draws on. Reason: Bastow's order without dates, and a link to weekly work.
5. **Hours check by Week type.** Floors against capacity for each Week type in the half. Reason: prior art time phases, made complete.
6. **Dated gates and decisions.** Reason: the prior art's Decision Gates (e.g. Review Gates) worked.
7. **Risks, and not doing this half.** Reason: failure-mode controls; kept from the prior art.
8. **Monthly review log.** Date, rating per objective, one-line reason, changes. Reason: Digby's monthly cadence; re:Work mid-cycle check-ins.
9. **End-of-half review.** Feeds the next plan's "Last period's results". Reason: re:Work end-of-quarter grading, Guillebeau's final review.

Dropped from the prior art: daily non-negotiables, weekly template, 13 sprint task lists (sprints are gone from the Cascade; recurring methods belong elsewhere).

## 7. Not confirmed

- 12 Week Year: the book and workbook were not readable (403). The 85% benchmark, vision layers, goals per cycle and the annualised-thinking argument are unconfirmed from primary text.
- Doerr's book *Measure What Matters* and Grove's *High Output Management* (OKR origin) were not read. Only Doerr's website was.
- Bastow's 2012 original post was not found, only her later accounts.
- OKR sources differ on annual vs quarterly cycles, and none addresses a half-year plan.
- No source covers judgement-based targets, a time check against minimum hours, or whether a plan should be one document or three. Those recommendations are reasoned from the prior art, not sourced.
