# Inventory of existing study, job-application, business and planning systems

Research for issue #50, as input to #46. Read-only survey of the Obsidian vault
(`C:\Users\andre\Documents\Obsidian_Domain_Workspace\Domain_Workspace`, "the vault")
and `C:\Users\andre\.claude\skills`. Surveyed 2026-12-09. Nothing was changed or run.

## How to read this

- **Evidence for "last use":** the vault's git history is thin (one initial commit on
  2026-07-31, then automatic "vault backup" commits), so it cannot show when a system
  was last used. Dates below are file modified dates (mtime). A date means the file was
  last edited, not that a person ran it.
- **Status words:** in use = edited or its output produced in the last ~2 months and
  nothing says it was dropped. Stale = not touched for 3+ months, still plausible to
  reuse. Abandoned = the files say it was replaced or not followed, or it was never built.
- **Unit-level vs system-level:** each row is one system, not every file.

## Summary

| Area | System | Status |
|---|---|---|
| Study | Tutor skill (`06-education/.claude/skills/tutor`) | In use |
| Study | `ai-tutor-instructions.md`, `_tutor/CLAUDE.md`, `CONVENTIONS.md` | In use (instructions need the retrospective's changes) |
| Study | `convert_to_md.py` | In use, known weak |
| Study | Exam cheat-sheet workflow and the unit cheat sheets | In use (Nov 2026) |
| Study | Ingest/MOC/quiz/rubric workflows and 7 note templates | Stale (notes stopped Aug-Sep 2026) |
| Study | Unit SPEC / PLAN / TASKS pattern | In use, semester now over |
| Career | v1 pipeline (`.mcp/prompts` 00-12, 3 PowerShell scripts, WORKFLOW txt files) | Abandoned in practice |
| Career | `job-applications-tracker.md` | Stale |
| Career | v2 design (Apr 2026: gates, canonical SPEC, agents) | Abandoned (never built) |
| Career | Free-form CV work in `judicial_support_officer_application/` | In use |
| Business | Doors pipeline for Exegete (DRMO) | In use |
| Business | Doors pipelines for DLV and Cyber | In use |
| Business | Doors pipeline for Legal | Stale |
| Business | DRMO security checker, security-assessment-toolkit, validation tracker, `.github/agents/drmo-*` | Stale |
| Business | DLV MVP1 folder | Stale |
| Planning | `10-weekly-execution` template and weekly plans | Abandoned |
| Planning | `13-strategic-plans` Q3-Q4 SPEC/PLAN/TASKS | In use |
| Planning | `DIGBY-MODEL-INDEX.md` | In use |
| Planning | Earlier strategic docs (Q2 plan, pathways, 2026 plan, blueprint) | Stale / superseded |
| Skills | 42 user-level skills in `~/.claude/skills` | Installed, none are Andre's own |

## 1. Study

Folder: `06-education/`. Design source: `_tutor/BUILD-SPEC.md` (approved 2026-06-28).
Rule across all of it: the tutor critiques, tests and coaches; it never writes
submissions or assignment code.

| System | Type | What it does | Where | Last mtime | Status |
|---|---|---|---|---|---|
| tutor | skill (project-level, user-authored) | Router. Loads the tutor rules and `_tutor/CLAUDE.md`, asks for unit code, reads that unit's SPEC/PLAN/TASKS, asks topic and mode, ends with a checkpoint. Hard-coded to the four Semester 2 2026 units. | `06-education/.claude/skills/tutor/SKILL.md` | 2026-08-09 | In use. The retro says "the tutor, customised per unit, worked okay". Needs re-pointing at next semester's units. |
| ai-tutor-instructions | instruction file | Learner profile, teaching philosophy, communication rules, session protocols, exam practice mode. Titled "Semester 2, 2026", "Last Updated June 2026". | `06-education/ai-tutor-instructions.md` | 2026-07-05 | In use. Does not hold the retro's new rules (see section 5). |
| _tutor/CLAUDE.md | agent brief | Vault layout, workflow table, settled decisions, venv notes. | `06-education/_tutor/CLAUDE.md` | 2026-11-08 | In use (edited when the cheat-sheet workflow was added). |
| CONVENTIONS, BUILD-SPEC | reference docs | Note schemas, tags, naming; the original build spec. | `06-education/_tutor/` | 2026-06/07 | CONVENTIONS in use as reference. BUILD-SPEC is done (one-off). |
| convert_to_md.py | script (MarkItDown) | Converts one pdf/docx/pptx/xlsx/image/html file to Markdown into a unit's `sources/`. Needs `06-education/.venv`. | `06-education/_tutor/convert_to_md.py` | 2026-07 (script); newest converted source 2026-10-01 (MAS183) | In use. Retro says it loses images from labs, workshops and PowerPoints. |
| 7 note templates | templates | concept, topic, unit MOC, degree MOC, assessment, practice quiz, rubric check. | `_tutor/templates/` | 2026-06-29 | Stale. Never edited since creation. |
| ingest-generate, moc-update, quiz-generate, rubric-check | workflows (Markdown instructions) | Source to topic note + concept notes to MOC; MOC upkeep; quiz from notes; check a draft against a rubric. | `_tutor/workflows/` | 2026-06-29 | Stale. Output evidence: topic notes 11-12 per unit, last written 2026-07-25 to 08-22; unit MOCs last edited 07-05 to 08-12; `Concepts/` has 194 notes, newest 2026-09-27. After that, work moved into labs/, exams/, lectures/ folders. Rubric folders hold 2 files each for ICT170, ICT285, MAS183 (Sep-Oct); none for ICT169. I found no saved output of quiz-generate. |
| exam-cheatsheet-compile | workflow | Builds a printable cheat-sheet (Artifact) from exam guidance and past papers; Andre copies it by hand. | `_tutor/workflows/exam-cheatsheet-compile.md` | 2026-11-07 | In use. |
| Cheat sheets | outputs | ICT170 `exams/ict170_exam_reference.html`; ICT285 `exams/cheat_sheet.html`; MAS183 `tutorials/MAS183_cheat_sheet.md`; ICT169 `labs/timed_runs/exam_cheat_sheet.md`. | unit folders | Nov 2026 | In use for exams. The retro names three and says the third was not located: the MAS183 and ICT169 files above are candidates. |
| Exam practice material | outputs | ICT285 five practice exams with marking guides plus SQL bank; ICT169 practice questions (421 files in `exams/`); ICT170 mock exam, question bank, walkthroughs; MAS183 `exam_prep/` PDFs. | unit `exams/` folders | up to 2026-11-18 | In use. Made by hand and by sessions, not by a saved workflow. |
| SPEC / PLAN / TASKS | planning pattern | Per degree, semester and unit. Semester files are the execution tracker. | `bachelor-it-murdoch/Planning/`, `semester-2-2026/`, each unit | TASKS 2026-11-18, PLAN 2026-11-09 | In use through the semester. `TASKS.md` still says Distinction is 70%+ (lines 320, 334) and has 109 unticked boxes against 87 ticked. |
| RETROSPECTIVE | document | Semester 2 review. | `semester-2-2026/RETROSPECTIVE.md` | 2026-11-18 (committed 2026-11-22) | Current. See section 5. |

Could not determine: which workflows were run by a session versus written by hand
(no session logs in the vault); whether `certifications/` (Security+, Google cert,
hacker lab) uses any of this (not reviewed); whether a unit-level tutor customisation
exists beyond the unit SPEC/PLAN/TASKS (the skill reads those, nothing else per unit
was found).

## 2. Job applications and career

Folder: `05-career-employment/`.

### What exists

| System | Type | What it does | Where | Last mtime | Status |
|---|---|---|---|---|---|
| v1 prompt chain | 13 prompt files (index + 12 prompts: summary, skills, tailoring, audit, cover letter, keywords, package generator, selection-criteria writer) | Generates resume, cover letter and selection-criteria answers. Designed for the heavy case. | `.mcp/prompts/00-12` (vault root) | 2026-01-19 to 01-25 | Abandoned in practice (below). |
| PowerShell tooling | scripts | `New-JobApplication.ps1` (interactive package generator, updates tracker), `New-MasterResume.ps1`, `Convert-DocxToMarkdown.ps1`, `Convert-PdfToMarkdown.ps1`. Not run by me. | `05-career-employment/*.ps1` | 2026-01-19 to 02-01 | Abandoned. Tracker has paths to an old `VSCode_Workspaces` folder. |
| Role workflows | text files | Step-by-step chat workflows for Change Specialist and Judicial Support Officer (2026 Jan). | `WORKFLOW-*.txt` | 2026-01-19, 01-24 | Abandoned (one-off per role). |
| Tracker | table | Application log. 5 rows: 4 from Jan (some duplicated, old paths) and Insignia on 2026-09-06. | `job-applications-tracker.md` | 2026-09-06 | Stale. The Oct, Nov and Dec applications are not in it. |
| Master resume, resumes, cover letters, JDs | content library | 55 resume files, 10 cover letters, 17 job descriptions, 3 selection-criteria answers (last 2026-02-15). | `resumes/`, `cover-letters/`, `job-descriptions/`, `selection-criteria/` | resumes to 2026-10-02 | Library still read from. Selection-criteria stopped Feb. `interview-prep/` is empty; `chats/` has one file. |
| Critical analysis, v2 solution design, cleanup proposal | design docs (Claude Opus 4.7 + Andre, 2026-04-30) | After "8 months, no offers": rebuild as gates (Fit, Truth, Recruiter), a canonical SPEC (profile/claims), agents, an outcome ledger. Cleanup proposal lists what to delete or archive. | `SYSTEM-CRITICAL-ANALYSIS`, `SOLUTION-DESIGN`, `CLEANUP-PROPOSAL` (all 2026-04-30) | 2026-04-30 | Abandoned. Solution design status is "Draft for review". No `.agents/` folder exists in the vault. No decision box in the cleanup proposal is ticked, and the files it proposed to delete or archive are all still in place. |
| JSO / Registrars Associate application | free-form working files | CV drafts, JDF-to-experience mapping, an "Agreed Decisions" note, statement of suitability. Done in conversation, no pipeline. | `judicial_support_officer_application/` | 2026-12-06 | In use. Not committed to git yet (untracked). |
| `.copilot/` | context files | Coding standards, glossary, prompt templates, business context. | `.copilot/` | 2026-01 to 06-13 | Stale. The analysis cites `.copilot/career-context.md`; I did not find that file. |

### What the files say about use

- The Apr 2026 analysis found drift and unverifiable claims in generated output (for
  example the Apr resume dropped contact details and the Rio Tinto role, and named the
  wrong Scrum certification) and "8 months of use, no offers".
- The recent files fit what #46 says (not used on the last two applications). The
  Nov 29 JSO application and Dec 6 Registrars Associate application are a CV plus an
  agreed-decisions note and one statement. The decisions note records that the contact
  person said no cover letter or criteria statement was needed. That is a CV-only job, not
  the heavy case the pipeline was built for.
- The Sep 6 Insignia application follows the old naming and tracker pattern, so it may
  have used v1. Whether the prompts were actually run I cannot tell from the files.

## 3. Business

| System | Type | What it does | Where | Last mtime | Status |
|---|---|---|---|---|---|
| Exegete doors pipeline | Python scripts + matrix + static site | `expand_matrix.py` to `prefetch_sources.py` (fetch primary sources) to `generate_door.py` (Claude API) to source-policy gate to `build_html.py` / `build_llms_txt.py` to `publish.ps1`. Stripe payment links. Has tests. | `01-drmo-business/exegete-doors/` (about 5,000 files incl. build output) | 2026-11-29 (git shows `static/`, `build_html.py`, `generate_door.py`, matrix modified, uncommitted) | In use. PLAN says 155 doors live as of 2026-06-15. |
| DLV doors | copy of the pipeline | Same scripts, Digital Legacy Vault pillar. | `02-dlv-business/dlv-doors/` | 2026-11-29 | In use. |
| Cyber doors | copy of the pipeline | Same scripts, Cyber pillar. `samples/door_structure_rules.md` (agreed 2026-11-29, untracked) fixes the shape and wording of every door. | `12-cyber-business/cyber-doors/` | 2026-11-29 | In use. |
| Legal doors | copy of the pipeline | Same scripts, Legal pillar. | `11-legal-agentic-business/legal-doors/` | 2026-07-26 | Stale (4+ months). |
| Source policy, strategy | docs | Truth-integrity rules the scripts enforce; experiment design. | `exegete-doors/source-policy.md`, `strategy.md` | 2026 | In use (the rules are re-stated in `door_structure_rules.md`). |
| DRMO SPEC / PLAN / TASKS | planning docs | Operating model; strategy revised 2026-05-13 from interview-led to signal-led. | `01-drmo-business/` | PLAN and TASKS 2026-06-11 | Stale. |
| DRMO security checker | prototype (own git repo, src, tests) | Security checker prototype. Not run. | `01-drmo-business/drmo-security-checker/` | 2026-06-14 (README 02-14) | Stale. |
| Security-assessment toolkit, validation tracker, task lists | docs/templates | Service-delivery and interview-led validation tooling. | `01-drmo-business/security-assessment-toolkit` (41 files), `drmo-validation-tracker`, `task-lists` | 2026-01-25 to 02-01 | Stale. Superseded by the doors approach on 2026-05-13 per the PLAN's own revision note. |
| DRMO agents | 4 Copilot agent files (ops, outreach, strategy, validation) | Role briefs that read the DRMO tracker/TASKS. | `.github/agents/drmo-*.agent.md` | 2026-04-16 | Stale. Pre-date the May strategy change. |
| business-tools-tracker | table | Calendly, Zoom, etc. | `01-drmo-business/business-tools-tracker.md` | 2026-06-12 (heading says Jan 31) | Stale. |
| DLV MVP1 | product folder, 49 files | MVP build notes. | `02-dlv-business/digital-legacy-vault-MVP1/` | 2026-02-15 | Stale. |
| AI File Readiness Checker build | project folder, 3,089 files (likely includes dependencies) | Not reviewed in detail. | `11-legal-agentic-business/06_AI_File_Readiness_Checker_Build/` | 2026-07-31 | Stale. |

Empty folders: `01-drmo-business/case-studies`, `drmo-agent-build`, `03-aukus-consulting`,
`07-health-fitness`, `08-financial`. There is no Health & Fitness or Financial system in
the vault.

Could not determine: how many doors each pipeline has generated now (build output is
git-ignored; the PLAN's 155 is the last stated figure); the state of the Stripe and
GitHub Pages deployment; whether a "Demand Engine" system exists as files (not found
under that name).

## 4. Planning

| System | Type | What it does | Where | Last mtime | Status |
|---|---|---|---|---|---|
| Weekly execution plans | template + 3 plans | Week-by-week hour-budgeted plan with daily tables. The template is hard-coded to the Q1 2026 sprint and repeats one paragraph four times. | `10-weekly-execution/` | template 2026-03-07; plans 02-01 to 02-15 (weeks 2, 3, 5) | Abandoned. The Q3-Q4 PLAN still tells Andre to write a weekly plan each Sunday in this folder; none after 2026-02-15 exist there. A weekly plan kept elsewhere would not show up in this survey. |
| Strategic plan Q3-Q4 2026 | SPEC / PLAN / TASKS | Daily rhythm and phase rules; TASKS reconciled with actuals to Nov 22. | `13-strategic-plans/2026-Q3-Q4/` | SPEC/PLAN 2026-09-04; TASKS 2026-11-22 | In use. |
| DIGBY-MODEL-INDEX | tracking note | Destination, five Categories, where decisions live (points to the digby repo). | `13-strategic-plans/DIGBY-MODEL-INDEX.md` | 2026-12-06 | In use. |
| Q2 plan, 2026 plan, pathways, 2026-2041 blueprint | strategy docs | Earlier planning layers. | `13-strategic-plans/` | 2026-04-30 to 07-31 | Stale / superseded (the 2026 plan is in `_archive/`). |

## 5. Semester 2 retrospective: improvement list

Source: `06-education/bachelor-it-murdoch/semester-2-2026/RETROSPECTIVE.md` (written
2026-11-18, results pending). The retro says nothing has been done yet and that all of
this is to happen before week 1 (late Feb 2027). Right-hand column is my check against
the files, not the retro's words.

**Central finding:** results followed execution. The plan was good; it was not carried
out on most days (exercise skipped, low mood from work, late screens and poor sleep, shift
work clashing with live assessments). What worked: the per-unit tutor, and HTML cheat
sheets, which should be used all semester, not only at exams.

| # | Improvement (retro section 7) | State of the existing system |
|---|---|---|
| 1 | Execution foundations: exercise, sleep, diet, work. No laptops in the bedroom, screens off at 10pm. | Not a tutor or planning-system item. Health & Fitness has no files in the vault. |
| 2 | Study method: add written short-answer and scenario practice (3-4 sentences with key terms) and written recall sessions into the weekly plan, not exam week. | `quiz-generate.md` has application scenarios but no written short-answer mode. `ai-tutor-instructions.md` exam mode mentions "short-answer explanation" only. No weekly plan is in use to hold the sessions. |
| 3 | Tutor rules as standing rules: one question at a time; small amounts of information; lecture content first; simple to slightly harder, not simple to complex; a standing context block so sessions start with enough context; short-answer and scenario practice in the quiz workflow. | `ai-tutor-instructions.md` has "limit choices to 2-3 options" and "start simple, layer complexity", but none of the six retro rules appear in it. The tutor skill has no standing context block. |
| 4 | Model choice: different models for different units or session types (theory, coding, network configuration). To be researched. | No model guidance anywhere in the tutor files. Not started. |
| 5 | Lecture note template and a repeatable workflow taking unit, file path and template (not only a converter). Labs, workshops and PowerPoints are hard to parse and lose images in conversion. | `convert_to_md.py` converts only. The 7 templates have no lecture-note template. `ingest-generate.md` is the nearest workflow and went stale after August. |
| 6 | Screenshots: a better way to get lecture screenshots into notes, with searchable image names. | Not started. The vault root holds many loose images ("Pasted image 2026...png"), and `exams/ict170_quiz_screenshots/` exists. |
| 7 | Cheat sheets: build and use HTML cheat sheets during the semester. | The exam-cheatsheet-compile workflow exists (Nov 7) and is built for exams only. |
| 8 | Set up next semester's units (ICT201, ICT284, ICT291, ICT280), held until items above are done. | Not started. The tutor skill's unit table lists only the old four. |
| - | Correct the TASKS.md target from 70%+ to 80%+. | Not done (lines 320 and 334 still say 70%+). |

Other points in the retro that matter for #46:

- Short-answer and scenario weakness showed up in every unit.
- Session environment: terminal first, then the Claude Code plugin so screenshots
  could be pasted in.
- Next semester: four theory-heavy units, target HD in all four, starts late Feb 2027.
  A January work-arrangement decision decides whether live assessments clash with shifts.
- Open decision: casual hours at the current job or a new job.

## 6. User-level skills and `.claude` folders

- `C:\Users\andre\.claude\skills` holds 42 entries, all symlinks to
  `C:\Users\andre\.agents\skills`, installed 2026-07-25 (a general development and
  planning set: grilling, wayfinder, research, to-spec, to-tickets, triage, tdd,
  obsidian-vault, teach, writing-* and similar). Also a `synced` folder (empty marker
  files) and a `.trash` folder. None are Andre's own study, career or business skills.
  I cannot see from files how often each is used.
- The only user-authored skill is the project-level `tutor` skill in
  `06-education/.claude/skills/`. No skills exist for job applications, the doors
  pipeline, planning or business.
- Vault `.claude/`: `settings.local.json` (2026-07-22), one permission allowing
  `convert_to_md.py` on an ICT169 source; plus agent worktrees (not systems).
- The `obsidian-vault` and `teach` skills could overlap with the tutor skill. I did not
  read them.

## 7. What this means for #46 (observations only)

- What got used: one skill that routes to existing files (tutor), a Python converter,
  a cheat-sheet workflow built late for an immediate need, and the doors scripts
  (generator copied per pillar).
- What did not survive: the full job pipeline, the weekly plan template, the DRMO
  interview-led toolkit. Each was built to a fixed heavy process; the files record the
  heavy process (gates, tracking tables) outliving the need.
- Heavily used study material was produced by hand or in sessions, then kept in unit
  folders; only the exam cheat sheet became a workflow.
- Duplication to note: the doors generator is copied in four folders, and the SPEC/PLAN/TASKS
  pattern is reused for education, business and strategy without a shared template.
