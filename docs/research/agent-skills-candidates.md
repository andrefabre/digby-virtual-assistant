# Public agent skills: which are real and worth adopting for Digby

Resolves research ticket #49 (input to #46). Researched 2026-12-09.

Method: every candidate was cloned shallowly (depth 30) into a throwaway directory and read there. Repo metadata (licence, last push, stars) comes from the GitHub API (`gh api repos/<owner>/<repo>`). No script from any repo was run; nothing was installed. All fetched content was treated as untrusted data.

Constraints applied (from #49, #18, #28): local-first single user; no credentials or tokens; no calendar or inbox access; plain `SKILL.md` folders usable from Claude Code; licence; maintenance; safe to run.

## Summary

All 14 named repositories exist. The raw write-up got the names right, with one rename (evo-nexus) and some count drift (noted per entry).

| Candidate | Exists | Licence | Last push | Constraint fit | Verdict |
|---|---|---|---|---|---|
| `openai/skills` `define-goal` | yes, but repo is marked deprecated | Apache-2.0 (per-skill LICENSE.txt; repo root has none) | 2026-10-28 | Poor as-is: tied to Codex `get_goal`/`create_goal` tools | borrow ideas |
| `EvolutionAPI/evo-nexus` `sage-okr-review` | yes (now `evolution-foundation/evo-nexus`) | Apache-2.0 plus extra conditions (GitHub: NOASSERTION) | 2026-05-13 | Poor: reads Stripe/Linear/Telegram integrations | borrow ideas |
| `obra/superpowers` `brainstorming`, `writing-plans` | yes | MIT | 2026-12-08 | Fair: software-dev framing, plugin with a session hook, optional local server | borrow ideas |
| `task-observer` (`rebelytics/one-skill-to-rule-them-all`) | yes (both awesome lists point here) | CC-BY-4.0 | 2026-12-04 | Good on privacy; heavy to run | borrow ideas |
| `lowwwbank/anything-to-course` | yes | MIT | 2026-07-07 | Very good: one SKILL.md, no scripts | borrow ideas |
| `kirilxd/claude-tutor` | yes | MIT | 2026-07-20 | Fair: Node dashboard, hooks, web search | borrow ideas (SM-2 only) |
| `malberich/skill-tutor` | yes | MIT | 2026-04-22 | Fits technically, wrong purpose | skip |
| `JoelLewis/finance_skills` | yes | MIT | 2026-11-26 | Fair technically, wrong domain (US institutional) | skip (revisit) |
| `samuelcastro/startup-skills` | yes | MIT | 2026-06-17 | Very good: pure markdown | borrow ideas (later) |
| `shawnpang/startup-founder-skills` | yes | MIT | 2026-03-16 | Good technically, generic and stale | skip |
| `oferregev81pt/ai-pm-skills` | yes | MIT | 2026-10-19 | Good technically, product-management scope | skip |
| `coreyhaines31/marketingskills` | yes | MIT | 2026-12-09 | Mixed: skills fine, repo wired to API keys and MCP gateways | skip (revisit for Business) |
| `anthropics/skills` (document and brand skills) | yes | Apache-2.0 (each skill's LICENSE.txt) | 2026-12-04 | Good; document skills ship Python scripts | adopt (selectively, after script review) |
| `VoltAgent/awesome-agent-skills` | yes | MIT | 2026-12-07 | n/a, a directory | borrow ideas (as a discovery source) |
| `JackyST0/awesome-agent-skills` | yes | CC0-1.0 | 2026-12-09 | n/a, a directory | skip |

Cross-cutting finding: no candidate is a drop-in for Digby's planning. The two strongest sources of reusable ideas are `task-observer` (how skills get improved, relevant to #46 question 2) and `anything-to-course` (study design). Digby's existing `skills-lock.json` already pins skills from `mattpocock/skills`, which suggests the vault's skill set is already curated from one trusted source rather than a mass install.

## Per-candidate findings

### 1. `openai/skills` `define-goal`

- **Exists:** yes. `skills/.curated/define-goal/` with `SKILL.md`, `LICENSE.txt`, `agents/openai.yaml`. Added 2026-05-21 ("[codex] Add define-goal skill (#417)").
- **What it does:** turns a fuzzy intention into a measurable goal (outcome, verification evidence, scope, stop condition) and then calls a `create_goal` tool. It rejects activity goals such as "keep investigating". Its own text says it covers goal creation only, not snapshots or logs.
- **Licence:** Apache-2.0 in the skill folder. The repo root has no LICENSE, so GitHub reports none. Cite the per-skill file.
- **Activity:** repo last push 2026-10-28; last repo commit in the clone 2026-06-23. The README opens with "This repository is deprecated" and points to `openai/plugins`.
- **Constraint fit:** steps 5 and 6 depend on Codex's `get_goal` and `create_goal` tools, which do not exist in Claude Code. The quality bar (concrete outcome, evidence, threshold, scope, when to stop and ask) is plain text and portable.
- **Verdict: borrow ideas.** The "goal quality bar" and the rule against activity goals map well onto Digby goals and Floors. Do not install. About 15 lines of the skill are worth copying into an existing grilling or planning skill, with attribution.

### 2. `EvolutionAPI/evo-nexus` `sage-okr-review`

- **Exists:** yes, but the repo has moved to `evolution-foundation/evo-nexus` (the old name redirects). The skill lives at `.claude/skills/sage-okr-review/SKILL.md`.
- **What it does:** defines or updates quarterly OKRs. The update path pulls numbers from `/int-stripe` (revenue), `/int-linear-review` (issues) and report folders, then classifies each key result green, amber or red. The definition path interviews the user and writes `workspace/strategy/okrs/...`.
- **Licence:** `LICENSE` is Apache-2.0 "with additional conditions": no removing logo or copyright in frontend components, and a visible usage notice if EvoNexus is part of any project (commercial licence otherwise). GitHub reports NOASSERTION. Not a standard open licence; treat as restricted.
- **Activity:** last commit 2026-05-12 (about 7 months before this research). The skill file itself last changed 2026-04-20.
- **Constraint fit:** fails. It assumes Stripe, Linear and Telegram integrations (credentials) and a multi-agent dashboard stack (Docker, scheduler). Also internally inconsistent (English instructions, Portuguese example headings).
- **Verdict: borrow ideas.** Four rules are worth lifting as ideas, not text: key results are numbers not activities; a baseline is required; do not fabricate data (mark "pending"); at most four objectives a quarter. The rest is unusable here. Do not copy text, given the licence conditions.

### 3. `obra/superpowers` `brainstorming`, `writing-plans`

- **Exists:** yes. 15 skills under `skills/` including `brainstorming` and `writing-plans`. MIT. Last commit 2026-11-03 (v7.0.2); last push 2026-12-08. Very high stars (about 335k), a weak signal.
- **What it does:** `brainstorming` is a pre-work questioning skill (asks what you actually want and why, lays out approaches, has you choose one). It now says it applies "in software or out of it". `writing-plans` writes bite-sized implementation plans to `docs/superpowers/plans/` for a coding engineer, with TDD and frequent commits.
- **Constraint fit:** the skills are plain markdown. But the project is a plugin: `hooks/hooks.json` registers a `SessionStart` hook that runs `hooks/session-start` and injects `using-superpowers` into every session. `brainstorming` also bundles an optional local HTTP server (`scripts/server.cjs`, binds 127.0.0.1, random port, token in the URL) for a "visual companion". I read the hook header and the server start script only, not the whole server.
- **Verdict: borrow ideas.** `brainstorming` overlaps with the grilling skill Digby already uses, and `writing-plans` is engineered for code. The useful ideas are "check what you already know before asking" and "lay out approaches and get a pick". Installing the whole plugin would change every session via the hook, which is more than Digby needs.

### 4. `task-observer` (via VoltAgent and JackyST0 lists)

- **Exists:** yes. Both lists link `https://github.com/rebelytics/one-skill-to-rule-them-all`. JackyST0's table gives 4.1k stars; the API says 4140, so that claim is accurate. Name in repo: skill `task-observer`, version 3.14.0, single skill in `skills/task-observer/`.
- **What it does:** logs corrections, repeated workflows and judgement calls from sessions as numbered observations with evidence, stages proposed skill edits, and applies nothing until the user approves. Includes a weekly review, a scan at session start, and shell scripts for logging and staging patches. The README claims 2,600+ observations across 90 skills and 100+ contributors; I could not verify those figures, only that the repo has evals, a user guide and recent commits.
- **Licence:** CC-BY-4.0 (attribution required; unusual for software, fine for a text skill).
- **Activity:** last commit 2026-12-04, last push 2026-12-04. Very active.
- **Constraint fit:** good on privacy: the SKILL.md states normal operation fetches nothing and uses no network (three opt-in exceptions). I grepped the `scripts/` shell files for `curl`, `wget`, `ssh`, `eval` and found no network calls, only `rm -rf` of its own temp directories; I did not read each script line by line. Costs: `SKILL.md` is 599 lines and loads in every session; the intended Claude Code setup adds a session-start hook and a 31-line CLAUDE.md block; install route offered is `npx skills@1.8.1 add ...` (Node), which would pull code at install time.
- **Verdict: borrow ideas.** This is the closest published match to #46's "how does Digby improve its own systems": evidence-logged observations, approval before any skill is edited, and a periodic review. A lighter Digby version (one log file, one weekly review step) would likely fit better than the full 90-skill machinery. Revisit full adoption only if the light version proves too thin.

### 5. `lowwwbank/anything-to-course`

- **Exists:** yes. MIT. Three commits, all 2026-07-03 to 2026-07-07 (v1.0). 44 stars. Single author.
- **What it does:** turns source material or a topic into a self-study course. A 189-line `SKILL.md` plus references (`learning-science.md`, `practice-design.md`, `course-blueprint.md`, `quality-rubrics.md`, `study-mode.md`). Design unit is a learner capability, not a topic; builds in retrieval practice, spaced repetition, interleaving and confidence calibration. Has a "study mode" for tutoring.
- **Constraint fit:** best of the education candidates. No scripts, no hooks, no network use beyond whatever the agent already has. Plain SKILL.md folder.
- **Maintenance risk:** about 5 months since last commit, single maintainer, no history of use. Learning-science claims in `references/learning-science.md` were not independently checked.
- **Verdict: borrow ideas.** Overlaps the existing tutor skills, which are heavily used and shaped by Andre's feedback (one question at a time, terms first, no unrequested drills). Its capability-first design and quality rubric could improve a course-building step. Low risk to try later, but it is not a replacement.

### 6. `kirilxd/claude-tutor`

- **Exists:** yes. MIT. 167 stars. Last commit 2026-07-20 (a YAML fix); first commit 2026-03-01.
- **What it does:** a Claude Code plugin with five skills (`learn`, `quiz`, `review`, `resources`, `dashboard`). Builds a plan from web research, quizzes with adaptive difficulty, schedules reviews with SM-2 spaced repetition, stores data as JSON in `~/.claude/learning/`.
- **Constraint fit:** local data, no credentials, but not plain SKILL.md: a Node/Express dashboard (`skills/dashboard/server`, localhost:3847, needs `npm install` of express), a session-start script (`hooks/session-start.js`, reads the learning index) and a path guard script (`hooks/enforce-paths.js`, blocks writes to the wrong folder); I did not see how they are registered. `learn` and `resources` use WebSearch and WebFetch (3 to 5 searches per topic). It also writes outside the vault, to the home directory.
- **Verdict: borrow ideas.** Only the SM-2 spaced-repetition scheduling is new relative to Digby's tutors. Take the idea, not the plugin. The auto-quiz flow conflicts with Andre's stated preference against unrequested drills.

### 7. `malberich/skill-tutor`

- **Exists:** yes. MIT. 2 stars, 2 commits, both on 2026-04-22.
- **What it does:** takes an existing Claude skill and produces a learning path so a human can learn to do the task without Claude (diagnoses the learner, chunks into "links", interleaved challenges). Single 244-line SKILL.md plus references and an eval set.
- **Constraint fit:** technically fine, plain SKILL.md, no scripts.
- **Verdict: skip.** Purpose does not match: Digby needs skills that run study and planning, not skills that teach people to replace skills. No traction or maintenance history.

### 8. `JoelLewis/finance_skills`

- **Exists:** yes. MIT. 287 stars. Last commit 2026-11-26.
- **Claim check:** the repo description says 81 skills; the README says 91 and I counted 91 `SKILL.md` files across 7 plugins.
- **What it does:** knowledge skills for financial-services work: advisory practice, compliance (Reg BI, FINRA/SEC), trading operations, client operations, data integration, wealth management. About 37 Python reference scripts (numpy, scipy). The README disclaims it is not financial advice.
- **Constraint fit:** no credentials seen in a keyword grep, but the content targets US institutional and advisory work. Only a small slice is personal finance (`emergency-fund`, `savings-goals`, `debt-management`, `retirement-decumulation`, `tax-efficiency`, `insurance-planning`). Tax and retirement rules are US-centric, which conflicts with Andre's Australian context. I did not read these skills' content for accuracy.
- **Verdict: skip.** Revisit only for the Financial Category, and then read the handful of personal-finance skills for Australian applicability. Do not install the plugin set.

### 9. `samuelcastro/startup-skills`

- **Exists:** yes. MIT. 6 stars. Last commit 2026-06-16.
- **What it does:** 13 markdown skills: a hub (`founder-playbook`, which diagnoses lifecycle stage) routing to 12 function skills (idea validation, business model, fundraising, finance, sales and so on). It says it is adapted from Linas Beliūnas's "One-Person Unicorn" and Anthropic's "Founder's Playbook"; I did not check those upstream sources.
- **Constraint fit:** pure markdown, no scripts, no credentials. Little adoption signal.
- **Verdict: borrow ideas** for the Business Category, later. The stage-diagnosis hub (decide stage first, then route) matches Digby's own "scale to the job" principle from #46.

### 10. `shawnpang/startup-founder-skills`

- **Exists:** yes. MIT. 403 stars. Last commit 2026-03-16 (about 9 months stale).
- **What it does:** 50 SKILL.md files covering founder tasks (cold outreach, board update, churn analysis, cicd-setup, security-review and so on). Its README says it pairs each task with "the best open-source skill", and credits `marketingskills` as inspiration. Five skills mention tokens or API keys.
- **Verdict: skip.** Breadth without depth, stale, and aimed at a startup founder with a team-less company in the US sense, not an Australian job-seeker or small business. Nothing here that the other business candidates do not cover better.

### 11. `oferregev81pt/ai-pm-skills`

- **Exists:** yes. MIT. 0 stars. Last commit 2026-10-19.
- **What it does:** two plugins: `idea-to-mvp` (raw idea to lean MVP PRD in 8 interactive steps) and `roadmap-prioritizer` (RICE, MoSCoW, Kano, Now-Next-Later). 13 SKILL.md files, no scripts.
- **Verdict: skip.** Product management for software products; no adoption evidence; little overlap with the planning and education needs in #46.

### 12. `coreyhaines31/marketingskills`

- **Exists:** yes. MIT. About 65k stars. Last commit 2026-12-08, last push 2026-12-09, so well maintained.
- **What it does:** 53 `SKILL.md` marketing skills (CRO, copy, SEO, analytics, ads) plus a `tools/` directory of 100+ JavaScript API clients and integration guides.
- **Constraint fit:** the skill text is portable, but the repo is built around third-party API keys (for example `SCRAPECREATORS_API_KEY` in a teardown script) and recommends MCP gateways (Composio, Magister). The README promotes the author's agency and a commercial agent (Magister), and the skills say so when naming it. That conflicts with "no credentials or tokens" and with the Composio-style connectors #49 flags.
- **Verdict: skip.** Possible later source of copywriting guidance for the Business Category; if so, copy individual skill folders, never the `tools/` directory.

### 13. `anthropics/skills` (document and brand skills)

- **Exists:** yes. 206k stars. Last commit 2026-12-04. Skills present: `docx`, `pdf`, `pptx`, `xlsx`, `brand-guidelines`, `skill-creator`, `doc-coauthoring`, `claude-api`, `mcp-builder`, `internal-comms` and others.
- **Licence:** the checked-out `LICENSE.txt` in `docx`, `pdf`, `pptx`, `xlsx`, `brand-guidelines` and `skill-creator` is the Apache-2.0 text. The repo root has no LICENSE file, so GitHub reports none. Licence status of each skill should be re-confirmed from its own folder before copying.
- **What they do:** document skills create and edit Word, PDF, PowerPoint and Excel files, with bundled Python scripts (for example `docx/scripts/accept_changes.py`, `comment.py`, `office/`). `brand-guidelines` applies Anthropic's own brand look, so it is irrelevant to Digby. `skill-creator` helps write, test and improve skills, with `scripts/`, `eval-viewer/` and `agents/`.
- **Constraint fit:** local, no credentials, plain SKILL.md folders. The caveat is the scripts: I did not read them, so safe-to-run is unverified.
- **Verdict: adopt, selectively and later.** First-party, active, plain folders. Most useful for #46: `skill-creator` (build and improve skills) and `docx`/`xlsx`/`pdf` for templates and exports. Skip `brand-guidelines`. Read each script folder before installing anything. Note that a Claude Code session may already expose some of these skills through its own bundled set, so check before copying.

### 14. `VoltAgent/awesome-agent-skills`

- **Exists:** yes. MIT. About 38k stars. Last commit 2026-12-07.
- **What it is:** a curated link list. Its description says "1000+ skills"; I counted 1,317 bold link entries in the README, so the claim is plausible. It states a policy of favouring skills from real engineering teams over "mass AI-generated" content. It lists `task-observer` as "Meta-skill for continuous skill improvement & automatic skill creation", which matches the repo.
- **Spot check:** 12 randomly chosen linked repos were all real and pushed between 2026-03 and 2026-12. I did not vet any listed skill's contents. Many entries are vendor-promoted and the page carries sponsor placements.
- **Verdict: borrow ideas**, meaning use it as a discovery directory when a specific need arises (for example the Financial Category). Nothing to adopt from the list itself, and listing is not a safety review.

### 15. `JackyST0/awesome-agent-skills`

- **Exists:** yes. CC0-1.0. 675 stars. Last commit 2026-12-09 (a bot "chore: sync search index").
- **What it is:** a smaller list, README mainly in Chinese, with a table of skills including a `task-observer` row (4.1k stars, accurate) and a `docs/skills.json` index.
- **Verdict: skip.** Redundant with VoltAgent's list and anthropics' own repo. It is useful only as a second index.

## Things not verified

- No script in any third-party repo was run, and most were not read in full. Safe-to-run is a keyword grep plus partial reads, not an audit.
- Claims in READMEs that I could not confirm independently: task-observer's 2,600 observations and 100+ contributors; skills.sh install counts; the learning-science claims in `anything-to-course`; the "Founder's Playbook" and "One-Person Unicorn" provenance of `startup-skills`.
- The licence of `anthropics/skills` was checked per skill folder only for the six skills named above, and only from the checked-out files. The repo root carries no licence file.
- Star counts are a snapshot from 2026-12-09 and a weak signal. `openai/skills` and `anthropics/skills` return no repo-level SPDX id from the API.
- I did not check whether Claude Code in this environment already bundles any of these skills, beyond noticing that document and `skill-creator` skills appear in its skill list.
- No Gemini or Copilot compatibility was tested (the model order in #49 is Claude, then Gemini, then Copilot). Plain SKILL.md folders are the common denominator, and several repos advertise compatibility, but that was not tested.

## Suggested inputs for #46

1. Improvement loop: a light version of task-observer's log-then-approve pattern is the best published fit.
2. Goal and plan quality: borrow the `define-goal` quality bar and the OKR rules (numbers, baseline, max four objectives) into Digby's own planning skills.
3. Study: `anything-to-course` for course design, SM-2 from `claude-tutor` for review scheduling, both as ideas to fold into the existing tutors.
4. Tooling: `anthropics/skills` `skill-creator` and the document skills are the only candidates worth a real install, after a script read.
5. Everything connector-style or vendor-promoted (`marketingskills` tools, evo-nexus integrations) conflicts with the no-credentials constraint.
