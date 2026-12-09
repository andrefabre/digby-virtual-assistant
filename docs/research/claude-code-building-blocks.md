# Claude Code building blocks and model choice

Research for issue #51, input to #46. Scope: Claude and Claude Code only. Researched 2026-12-09 from Anthropic's own documentation. Nothing was installed or run. Where the docs say nothing, this file says so.

Sources (short names used below):

- **CC-features**: https://code.claude.com/docs/en/features-overview
- **CC-skills**: https://code.claude.com/docs/en/skills
- **CC-subagents**: https://code.claude.com/docs/en/sub-agents
- **CC-models**: https://code.claude.com/docs/en/model-config
- **CC-overview**: https://code.claude.com/docs/en/overview
- **CC-loop**: https://code.claude.com/docs/en/scheduled-tasks
- **CC-desktop-sched**: https://code.claude.com/docs/en/desktop-scheduled-tasks
- **CC-cloud-sched**: https://code.claude.com/docs/en/routines
- **CC-headless**: https://code.claude.com/docs/en/headless
- **API-skills**: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview
- **API-best**: https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices
- **API-models**: https://platform.claude.com/docs/en/models/overview
- **API-pricing**: https://platform.claude.com/docs/en/about-claude/pricing
- **Skills-repo**: https://github.com/anthropics/skills (README, and `skills/skill-creator/SKILL.md`)

## 1. The building blocks and what each is for

All from CC-features ("Match features to your goal") unless noted.

| Block | What it is | Use it when |
| --- | --- | --- |
| CLAUDE.md | Persistent context loaded every session | Rules and facts Claude should always know. Keep under 200 lines. |
| Skill | A markdown file (`SKILL.md`) of instructions, knowledge or a workflow. Claude loads it when relevant, or you run it as `/name`. | Reusable content or a repeatable task. The docs call skills "the most flexible extension". |
| Subagent | A worker with its own context window and its own model. Only its summary returns. | A side task that would flood the main conversation, or a worker type you keep reusing (CC-subagents). |
| Slash command | Merged into skills. Old `.claude/commands/` files still work. New work should be a skill (CC-skills, "Relation to slash commands" / the page says custom commands have been merged into skills). | Same as skill. |
| Hook | A script, HTTP call, prompt or subagent that fires on a lifecycle event (for example after every file edit). | Something that must happen every time, without Claude deciding. "Put guardrails in hooks": an instruction in CLAUDE.md or a skill is a request, a hook is enforcement. |
| Script | Not a separate Claude Code feature. Scripts sit inside a skill's `scripts/` folder and are run, not read into context (CC-skills; API-skills "Level 3"). | Deterministic steps (file conversion, validation). API-best: scripts are "more reliable than generated code" and save tokens. |
| MCP server | Connection to an external service (tools and data). | Claude needs data or actions outside the repo. A skill can then teach it how to use the connection. |
| Plugin | A package bundling skills, hooks, subagents and MCP servers. Plugin skills are namespaced. | Reusing one setup across repos, or sharing it. |
| Dynamic workflow | A script Claude writes that runs many subagents in the background and returns one result. | Work that outgrows a handful of subagents (CC-features). |
| Scheduled and background runs | See section 5. | |

What the docs say about choosing:

- "Skills are reusable content you can load into any context. Subagents are isolated workers" (CC-features, "Skill vs Subagent"). They combine: a subagent can preload skills, and a skill can run in a subagent with `context: fork`.
- The docs give a build-up order with triggers (CC-features, "Build your setup over time"): add to CLAUDE.md when Claude gets something wrong twice; make a skill when you paste the same playbook for the third time; add a subagent when a side task floods the conversation; add a hook when something must happen every time; add a plugin when a second repo needs the same setup.
- Docs are silent on "agents" and "workflows" as used in #46. Claude Code's terms are subagent and dynamic workflow. A "template" is not a Claude Code feature. A template would be a file inside a skill (the best-practices page has a "Template pattern": a template in `SKILL.md` or a reference file).

## 2. How skills load, cost, and size guidance

Loading (API-skills "How Skills work"; CC-skills "How skills load into context"; CC-features "Context cost by feature"):

1. Always loaded: the skill's name and description, about 100 tokens per skill (API-skills table).
2. Loaded when the skill is used: the `SKILL.md` body, "under 5k tokens" (API-skills table). In Claude Code it then stays in the conversation for later turns (CC-skills).
3. Loaded only when read: other files in the skill folder. Scripts run and only their output enters context.

What that means for cost and for keeping many skills:

- API-skills: "you can install many Skills without context penalty: until a Skill is triggered, only its name and description occupy context." Cost per idle skill is the description only.
- The cost is not zero. Descriptions are in every request (CC-features). Claude Code truncates each skill's description plus `when_to_use` text at 1,536 characters in its listing (CC-skills). The platform docs cap `description` at 1,024 characters and `name` at 64 characters, lowercase letters, numbers, hyphens (API-skills, "Skill structure"). Use the stricter 1,024 if skills must work on both.
- Too many or overlapping descriptions hurt selection: "If descriptions are vague or overlap, Claude may load the wrong skill or miss one that would help" (CC-features, Skills tab). API-best says Claude picks from "potentially 100+ available Skills".
- Skills you only ever want to run by name can be hidden from the listing: `disable-model-invocation: true` keeps the description out of context and stops Claude invoking it on its own (CC-skills; CC-features). Zero cost until you type `/name`.
- Docs give no hard cap on the number of skills. They are silent on it.

Size and structure guidance:

- Keep `SKILL.md` under 500 lines; move detail to separate files (CC-skills; API-best "Progressive disclosure patterns").
- Keep references one level deep from `SKILL.md`; add a table of contents to reference files over 100 lines (API-best).
- Be concise: "Claude is already very smart. Only add context Claude doesn't already have" (API-best "Concise is key").
- Match strictness to the task: loose text for judgment tasks, an exact script for fragile ones (API-best "degrees of freedom"). This is the doc-backed answer to "scale the system to the job" in #46: a skill can have a light default path and point to heavier reference files only when the job needs them.
- Name skills consistently; gerund form (`processing-pdfs`) is suggested, avoid vague names like `helper` (API-best "Naming conventions"). Third-person descriptions that say what it does and when to use it.
- Where skills live in Claude Code: `~/.claude/skills/` (personal) or `.claude/skills/` (project), or in plugins (API-skills "Where Skills work"). Same-named skills: personal beats project; plugin skills are prefixed with the plugin name (CC-features, "Precedence").
- Skills from outside are code and instructions: "Use Skills only from trusted sources" and audit all bundled files (API-skills "Security considerations"). Relevant to #46's open question about surveying other people's skills. Anthropic's own repo says its example skills are "for demonstration and educational purposes only" and to "test skills thoroughly" (Skills-repo README).

## 3. Which model for which task

Current lineup (API-models, "Latest models"; prices from API-pricing, per million tokens, input / output):

| Model | Anthropic's description | Speed | Price |
| --- | --- | --- | --- |
| Fable 5.2 | "demanding reasoning and long-horizon agentic work" | Moderate | $8 / $40 |
| Opus 5.5 | "long-running agentic coding and knowledge work" | Moderate | $4 / $20 |
| Sonnet 5.5 | "the best combination of speed and intelligence" | Fast | $2 / $10 |
| Haiku 5.5 | "high-volume, latency-sensitive tasks such as classification, extraction, and routing" | Fastest | $0.10 / $0.50 (prompts up to 100k tokens; $0.50 / $2.50 above) |

Notes:

- All four have a 1M-token context window (API-models). Older models (Opus 4.x, Sonnet 4.6, Haiku 4.5) are still listed.
- Anthropic's own pick: "start with Claude Opus 5.5 for most workloads. Use Claude Fable 5.2 for demanding reasoning and long-horizon agentic work, or when your evals on Claude Opus 5.5 at higher effort still fall short" (API-models). API-pricing "Cost optimization": "Haiku for simple tasks, Sonnet for most production workloads, and Opus for the most complex reasoning." The two pages differ on the default (Opus vs Sonnet); the models page is the newer framing.
- Relative cost, from the price table: Opus 5.5 is 2x Sonnet 5.5; Fable 5.2 is 4x Sonnet; Sonnet is 20x Haiku on input. These are API prices. Docs do not say how Claude Code subscription plans count usage per model; they only say Fable "may bill to usage credits" (CC-models, "Availability notes").
- Availability in Claude Code (CC-models): aliases `opus`, `sonnet`, `haiku`, `fable`, plus `opusplan` (Opus while planning, Sonnet to execute). On the Anthropic API and paid plans the `default` model is Opus 5.5. No Fable model is the default on any plan; it must be chosen explicitly. Minimum Claude Code versions apply (Sonnet 5.5 needs v2.1.284+, Haiku 5.5 v2.1.293+).
- Effort level is a second dial (CC-models, "Effort levels"): `low`, `medium`, `high`, `xhigh`, `max`. Opus 5.5, Sonnet 5.5, Haiku 5.5 default to `medium`. Thinking cannot be turned off on these models.
- Models can differ in what a skill needs: API-best says to "Test your Skill with all the models you plan to use": Haiku (does it give enough guidance?), Sonnet (clear and efficient?), Opus (does it avoid over-explaining?).

How a model is chosen per skill or per subagent:

- Skill: `model:` field in the frontmatter sets the model "for the turn" when the skill runs with `/name`. It accepts `/model` values or `inherit`. A skill also takes `effort:` (CC-skills; CC-models).
- Skill in its own context: `context: fork` runs the skill as a subagent that does not see the conversation (CC-skills).
- Subagent: `model:` field accepts `sonnet`, `opus`, `haiku`, `fable`, a full model ID, or `inherit`. Default is the same model as the main conversation. Order of precedence: the model Claude passes when it starts the subagent, then the definition's `model`, then the `CLAUDE_CODE_SUBAGENT_MODEL` environment variable, then the main conversation's model (CC-subagents, "How to choose a model").
- Cost control by routing: the subagent page lists "control costs by routing work to cheaper models like Haiku". The built-in Explore subagent can be overridden by defining your own `Explore` with `model: haiku` (CC-subagents).
- Session: `/model <alias>`, `claude --model`, `ANTHROPIC_MODEL`, or the `model` setting (CC-models).
- Docs are silent on any automatic "pick the best model for this task" feature. The choice is declared by you in frontmatter or settings, apart from `opusplan`.

## 4. Testing and improving skills, and Claude building its own

- Anthropic's own method (API-best, "Evaluation and iteration"): build evaluations first; run Claude on representative tasks without the skill to find gaps; write at least three evals; measure a baseline; write minimal instructions; iterate. The page notes "There is not currently a built-in way to run these evaluations. You can create your own evaluation system." Its checklist asks for at least three evaluations and testing on Haiku, Sonnet and Opus.
- Claude helps build and refine skills (API-best, "Develop Skills iteratively with Claude"): one Claude instance ("Claude A") drafts and refines the skill, a fresh instance ("Claude B") uses it on real tasks, you observe where B struggles and take that back to A. Quote: "You don't need special system prompts or a 'writing skills' skill to get Claude to help create Skills. Ask Claude to create a Skill."
- Claude Code docs say you can ask Claude to turn a procedure you keep repeating into a skill (CC-skills, "Create your first skill"; CC-features "Build your setup over time": a workflow you keep tweaking by hand "is a skill that needs another revision").
- `skill-creator` (Skills-repo, `skills/skill-creator/SKILL.md`): a skill for creating, testing and improving skills. Its workflow: capture intent; write `SKILL.md`; write 2-3 test prompts into `evals/evals.json`; run each with the skill and a baseline (no skill, or the old version) using subagents in parallel; grade with assertions; aggregate a benchmark (tokens and duration recorded); open an eval viewer for human review; iterate; then optimise the description using about 20 should-trigger and should-not-trigger queries with a train/test split, up to 5 iterations. Description optimisation calls `claude -p`. Needs Python and subagent support. It warns Claude tends to undertrigger skills, so descriptions should be a little "pushy".
- Caveat: the Skills-repo README does not mention `skill-creator`; it exists in the repo's `skills/` folder and the details above come from its `SKILL.md`, not from the README or a docs page. Also, the repo README says the skills are for demonstration only. I did not run it. The Anthropic docs page for Claude Code skills (CC-skills) was read only to its first 100,000 characters, so a built-in evals feature mentioned later on that page would have been missed.
- Other built-in aids from the docs: `/doctor` proposes trims for an oversized CLAUDE.md (CC-features); `--output-format json` returns cost per run (`total_cost_usd`, per-model breakdown), useful for measuring skill cost (CC-headless).

## 5. What can run unattended or on a schedule locally

From CC-loop ("Compare scheduling options"), CC-desktop-sched, CC-cloud-sched, CC-headless:

| Option | Where | Machine must be on | Local files | Notes |
| --- | --- | --- | --- | --- |
| `/loop` and session cron | Your machine, inside an open CLI session | Yes, and the session must stay open | Yes | Minimum 1 minute. Recurring tasks expire after 30 days. No catch-up for missed runs. Closing the terminal stops it. Only runs skills Claude may invoke itself (not `disable-model-invocation` ones). |
| Desktop scheduled tasks | Your machine, Claude Desktop app | Yes: "only fires while the app is open and your computer is awake" | Yes | Needs the paid Desktop app (CC-overview). Hourly, daily, weekdays, weekly, manual or custom cron; form minimum 1 hour. If the computer sleeps through a run it is skipped, then one catch-up run fires on wake (looks back 7 days). Each task is stored as a `SKILL.md` at `~/.claude/scheduled-tasks/<name>/`. Per-task permission mode and model. |
| Cloud scheduled tasks | Anthropic cloud | No | No: fresh clone of a repo | Minimum 1 hour. Needs repos and connectors, so it does not fit a local-only, no-credentials MVP. Research preview. |
| `claude -p` (headless CLI) | Your machine | Yes | Yes | Non-interactive single run, exit code for scripts, `--output-format json`, `--allowedTools` and `--permission-mode` to avoid prompts, `--permission-prompts none` for unattended jobs. Docs show it piped and in CI; they do not describe wiring it to Windows Task Scheduler or cron, but nothing prevents calling it from either. |

Credentials point for #18: Desktop scheduled tasks and normal `claude -p` use your existing Claude login. Only `--bare` mode "never reads OAuth credentials or the system keychain" and needs `ANTHROPIC_API_KEY` (CC-headless). So "no credentials" in the sense of no extra API keys is possible if scheduled runs use the logged-in app or a non-bare `claude -p`. Docs do not say whether a subscription login is allowed for unattended `claude -p` use beyond the mention that, without `--bare`, it works as an interactive session would. Check the terms before relying on it.

Other facts relevant to unattended runs:

- Unattended permission: in Manual mode a non-interactive call that needs approval is denied unless something approves it; set a permission mode or allow rules per task (CC-headless "Auto-approve tools"; CC-desktop-sched "Permissions for scheduled tasks").
- Skills can be run by name from `-p` (`claude -p "/skill-name"`), but skills from MCP servers do not work in `-p` (CC-headless).
- Plain `claude -p` loads project hooks and MCP servers even in an untrusted folder with no prompt (CC-headless warning). Use `--bare` to avoid that, at the cost of needing an API key and losing skills and CLAUDE.md auto-discovery.
- Hooks cost zero context and run deterministically on events (CC-features), but hooks do not run in `--bare` mode.
- Dynamic workflows and background agents exist (CC-overview, CC-features) for long jobs; the docs list them but this research did not read their pages in detail.

## 6. What this means for #46

Plain statements, each backed above.

1. Claude Code has no separate "agent", "workflow" or "template" building blocks that match #46's candidate list one to one. The mapping is: skill (instructions and process, the default block), subagent (isolated worker, own model), dynamic workflow (script running many subagents), script (lives inside a skill), template (a file inside a skill). A Category system can be one or more skills plus scripts, with subagents only where context isolation or a cheaper model helps.
2. Skills fit "scale to the job": a light `SKILL.md` for the common case with heavier steps in separate reference files that load only when needed. Idle cost is about 100 tokens per skill, so many small skills are cheap; unclear or overlapping descriptions are the real risk.
3. Anything that must happen every time (for example never touching an assignment submission) belongs in a hook, not in a skill or CLAUDE.md.
4. Model choice is declared, not automatic: `model:` and `effort:` in skill and subagent frontmatter. A sensible reading of the docs is: Sonnet 5.5 as the working default for daily tasks, Haiku 5.5 for high-volume routing and extraction subagents, Opus 5.5 for hard reasoning and for building or improving systems, Fable 5.2 only when Opus at high effort falls short. This is a judgment from Anthropic's descriptions and price table, not a rule the docs state. Anthropic's own default advice is Opus 5.5 first. Test each skill on more than one model.
5. Digby building and improving its own skills is supported: Claude can draft a skill from a task just done, and `skill-creator` adds evals, baselines and description tuning. It is a skill in a demonstration repo, not a documented feature; vet it before use and treat other people's skills as code to audit.
6. Local scheduling: the realistic no-extra-credentials options are Desktop scheduled tasks (app open, computer awake, one catch-up run) and `claude -p` from a local scheduler. `/loop` is session-bound and expires. Cloud tasks need a repo and connectors and conflict with the local-first MVP.
7. Gaps to close before building: whether unattended `claude -p` on a subscription login is permitted; whether Desktop scheduled tasks are acceptable given the app must be open; how `model:` frontmatter behaves in scheduled runs (Desktop tasks have their own model picker).
