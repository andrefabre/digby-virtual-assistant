---
# Canonical record of Week types. Monday-Sunday weeks, aligned to the Murdoch
# academic calendar. Every Floor, Weekly Execution Plan and unit SPEC/PLAN/TASKS
# points here; none restate these dates. Week type names: see CONTEXT.md.
year: 2027
week_types: [Teaching, Independent Study, Assessment Revision, Final Assessment, Break]
semesters:
  - name: Semester 1
    weeks:
      - { type: Teaching,            teaching_weeks: "1-5",   from: 2027-02-22, to: 2027-03-28 }
      - { type: Independent Study,   teaching_weeks: "6",     from: 2027-03-29, to: 2027-04-04 }
      - { type: Teaching,            teaching_weeks: "7-8",   from: 2027-04-05, to: 2027-04-18 }
      - { type: Independent Study,   teaching_weeks: "9",     from: 2027-04-19, to: 2027-04-25 }
      - { type: Teaching,            teaching_weeks: "10-14", from: 2027-04-26, to: 2027-05-30 }
      - { type: Assessment Revision, teaching_weeks: "15",    from: 2027-05-31, to: 2027-06-06 }
      - { type: Final Assessment,    teaching_weeks: "16-17", from: 2027-06-07, to: 2027-06-20 }
  - name: Semester 2
    weeks:
      - { type: Teaching,            teaching_weeks: "1-5",   from: 2027-07-26, to: 2027-08-29 }
      - { type: Independent Study,   teaching_weeks: "6",     from: 2027-08-30, to: 2027-09-05 }
      - { type: Teaching,            teaching_weeks: "7-9",   from: 2027-09-06, to: 2027-09-26 }
      - { type: Independent Study,   teaching_weeks: "10",    from: 2027-09-27, to: 2027-10-03 }
      - { type: Teaching,            teaching_weeks: "11-14", from: 2027-10-04, to: 2027-10-31 }
      - { type: Assessment Revision, teaching_weeks: "15",    from: 2027-11-01, to: 2027-11-07 }
      - { type: Final Assessment,    teaching_weeks: "16-17", from: 2027-11-08, to: 2027-11-21 }
break:
  # Every week not inside a semester above.
  - { from: 2027-01-01, to: 2027-02-21 }
  - { from: 2027-06-21, to: 2027-07-25 }
  - { from: 2027-11-22, to: 2027-12-31 }
---

# Academic calendar 2027

The frontmatter is the record. Semester 1 runs 22 Feb to 20 Jun 2027; Semester 2 runs 26 Jul to 21 Nov 2027. Teaching-week numbers follow the university's numbering (Assessment Revision is week 15).

Add each new year as its own file or block; do not edit past years.
