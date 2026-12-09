# Claude Code guardrails: permissions, sandbox, hooks (Windows 11)

Research for issue #52, input to #46. Scope: Claude Code only, native Windows 11 (PowerShell + Git Bash), VS Code, an Obsidian vault, cloned GitHub repos. Researched 2026-12-09 from the official docs at code.claude.com. Nothing on Andre's machine was changed.

Short names for sources (all under `https://code.claude.com/docs/en/`):

- **[perm]** `permissions`
- **[modes]** `permission-modes`
- **[sbx]** `sandboxing`
- **[hooks]** `hooks`
- **[hooks-guide]** `hooks-guide`
- **[sec]** `security`
- **[sub]** `sub-agents`
- **[set]** `settings`
- **[ref]** `settings-reference`
- **[env]** `env-vars`
- **[head]** `headless`
- **[vsc]** `vs-code`
- **[sched]** `scheduled-tasks`

Limits of this research: the docs pages are large and my fetch tool returned summaries and truncated text for several of them (noted below where it matters). Quoted text is from the pages as returned. The docs change often (versions cited are as the docs state them); re-check before relying on a version-gated key.

---

## 1. Permission rules, modes, directories

**Rules.** Three kinds: allow, ask, deny. "Rules are evaluated in order: deny, then ask, then allow. The first match in that order determines the outcome, and rule specificity doesn't change the order." An allow rule cannot carve an exception out of a deny rule, and a matching ask rule prompts even when a narrower allow matches. [perm, "Manage permissions"]

**Enforced by the tool, not the model.** "Permission rules are enforced by Claude Code, not by the model. Instructions in your prompt or `CLAUDE.md` shape what Claude tries to do, but they don't change these rules." [perm]

**Scopes and precedence.** Settings files: `~/.claude/settings.json` (user; on Windows `%USERPROFILE%\.claude`), `.claude/settings.json` (project), `.claude/settings.local.json` (local), plus managed settings. Precedence highest first: managed, command line, local, project, user. Permission lists merge across files, and "If a tool is denied at any level, no other level can allow it." [set; perm "Settings precedence"]

**Permission modes** [perm "Permission modes"; modes]:

| Mode | What it does |
| :- | :- |
| `default` ("Manual") | Prompts before most edits, shell commands, network requests |
| `acceptEdits` | Auto-accepts file edits and common filesystem commands (`mkdir`, `touch`, `mv`, `cp`) in the working directory or additional directories |
| `plan` | Read-only exploration, no edits |
| `auto` | A background classifier model reviews actions instead of you |
| `dontAsk` | Auto-denies everything that would prompt; only pre-allowed tools run |
| `bypassPermissions` | Skips prompts. Docs: only for isolated containers/VMs |

**Important default (verify on Andre's install).** "With Claude Code v2.1.283 or later, auto mode is the built-in starting permission mode for interactive terminal and VS Code sessions." [modes "Which mode a session starts in"; also sec]. Docs say of auto mode: "reduces permission prompts but does not guarantee safety". `permissions.disableAutoMode: "disable"` returns the starting mode to `default`. [modes; perm]. Auto mode's documented defaults allow "Local file operations in your working directory" and "Pushing to any branch of the repository you're working in, including the default branch". [modes]. So "approval first" is not the starting behaviour unless it is configured.

Also from [modes]: `permissions.defaultMode` set to `auto` or `bypassPermissions` in project settings files "doesn't take effect"; and in the VS Code extension the starting mode comes from `claudeCode.initialPermissionMode` (user settings; workspace values ignored; it does not accept `auto`), then the last mode picked, then user/managed `defaultMode`. [modes; vsc]

**Rules that always prompt (any mode).** "Claude Code doesn't auto-approve the following in any mode, including `bypassPermissions`": tools matched by an explicit **ask rule**, plus the recognised dangerous `rm` removals, and a few others. [modes "Actions no mode auto-approves"]. This is what makes `ask` rules the right primitive for a hard approval gate. (Caveat: in `dontAsk` mode, ask rules are denied rather than prompted. [modes])

**Directory scope.**
- Default: Claude can read/write (subject to prompts) in the directory it was launched in, the "primary working directory". Extend with `--add-dir`, `/add-dir`, or `permissions.additionalDirectories`. Additional directories "follow the same permission rules as the original working directory". [perm "Working directories"]
- Default behaviour is only a prompt: "The boundary is a permission prompt, so a Bash command you approve can still write anywhere your user account can." [sec]. In auto mode, reads outside the working directory are allowed without a prompt "apart from files on network paths" unless `blockReadsOutsideWorkingDirectories` is set. [modes]
- Hard limits for the file tools: `permissions.blockReadsOutsideWorkingDirectories` and `permissions.blockWritesOutsideWorkingDirectories` (writes key needs v2.1.314+) make the file tools refuse paths outside the working directories "in every permission mode, including `bypassPermissions`". Limitation, quoted: the writes key "doesn't limit shell commands, MCP tools, or the programs hooks run, so use sandboxing to limit where shell commands write." Either key set `true` in any scope is honoured even over managed settings. [perm "Block file-tool reads and writes outside the working directories"; set "Exceptions to managed settings precedence"]
- A directory trusted/added needs workspace trust; `project allow rules and additionalDirectories` from a project's `.claude/settings.json` only apply after the trust dialog is accepted. [perm "Project allow rules and workspace trust"]

**Path rule syntax** (Read/Edit, gitignore style): `//path` absolute, `~/path` home, `/path` relative to the settings source, `./path` or `path` relative to cwd. Warning: `/Users/alice/file` is NOT absolute. [perm "How path patterns match"]. **Not confirmed:** the docs excerpts I read give POSIX-style examples only; I did not find an explicit Windows drive-letter example for `//` rules (for example whether `//c/Users/...` or `//C:/Users/...` is correct). Test with `/permissions` before relying on it.

**What Read/Edit deny rules cover and don't.** Edit rules apply to all built-in file-editing tools; Read deny rules are applied on a "best-effort attempt" to Grep, Glob, `@file` mentions and IDE context. In Bash "some commands can still read or change a denied file", for example `grep -r pattern .` or "a Python or Node script that opens files itself". Fix offered: sandbox. [perm "What Read and Edit rules cover"]. `Write(path)`, `Glob(path)`, `Grep(path)` path rules do not match anything; use `Edit(...)`/`Read(...)`. [perm]. `.claudeignore` "has no effect". [perm]

**Bash/PowerShell rule limits.** Bash rules match the command text, so they "aren't a security boundary around the program": `Bash(curl *)` denies `curl ...` but not `/usr/bin/curl ...` or `sh -c 'curl ...'`; `Bash(git push *)` does not stop `git -C . push origin main`. [perm "What a Bash rule doesn't match"]. "Bash permission patterns that try to constrain command arguments are fragile." [perm]. Compound commands are split on `&&`, `||`, `;`, `|`, `&` and newlines, and every part must be allowed; deny and ask match any subcommand. [perm "Compound commands"]. PowerShell has its own `PowerShell(...)` rules; common aliases are canonicalised (so `Get-ChildItem *` matches `gci`, `ls`, `dir`), matching is case-insensitive, and Claude Code parses the PowerShell AST per subcommand. [perm "PowerShell"]. A bare tool name in deny (e.g. `Bash`) "removes the tool from Claude's context entirely". [perm]

**Windows-specific from the permissions docs:** UNC/network paths (`\\server\share`) always prompt and cannot be pre-approved by allow rules or hooks (v2.1.292+); the security page recommends against enabling WebDAV (it "may allow Claude Code to trigger network requests to remote hosts, bypassing the permission system"). [perm "Network paths"; sec]. Hooks/commands: see section 3.

---

## 2. Sandboxing and Windows status

- The sandbox is an OS-enforced boundary around **Bash, PowerShell and Monitor commands** and their child processes; it is **off by default**; enable with `/sandbox` or `sandbox.enabled`. [sbx]
- **Windows status, quoted:** "The sandbox runs on macOS, Linux, and WSL2. On native Windows, Claude Code runs commands unsandboxed. To use the sandbox on a Windows machine, run Claude Code inside a WSL2 distribution." With `failIfUnavailable` set, Claude Code "exits at startup" on native Windows. [sbx]. **Conclusion: on Andre's native Windows setup (PowerShell, Git Bash) there is no OS sandbox.** The docs' own recommendation for strong isolation is WSL2, or "run the whole Claude Code (local mode) process inside the sandbox runtime or a dev container". [sbx; sec "Working with sensitive code"]
- What it does when available: filesystem writes limited to the working directory, temp and added directories (reads are broad by default, including credential files unless `denyRead` / `credentials` entries are added); network goes through a proxy with a domain allowlist that starts empty. Tools: bubblewrap on Linux/WSL2, Seatbelt on macOS. [sbx]
- Not covered even where the sandbox works: Read, Edit, Write, WebFetch, WebSearch (these follow permission rules), command hooks, local MCP servers, the status line, `apiKeyHelper`; and `!` shell-mode commands "usually run unsandboxed". [sbx]
- Escape hatches (each weakens it): the unsandboxed retry (`dangerouslyDisableSandbox`, disabled with `allowUnsandboxedCommands: false`), `excludedCommands`, `filesystem.disabled`, nested-namespace options, Unix-socket options. [sbx]
- WSL2 with `/mnt/c`: launches of Windows binaries cross to the host over a Unix socket and are governed by the Unix-socket settings. [sbx]. (I did not verify how this plays out for a vault that lives on the `C:` drive; running Claude Code inside WSL2 against `C:` files is a larger change and was not investigated.)

---

## 3. Hooks

- Hooks are shell commands (or http, mcp_tool, prompt, agent handlers) run at lifecycle events; "deterministic control: certain actions always happen rather than relying on the LLM". Events relevant here: `PreToolUse`, `PermissionRequest`, `UserPromptSubmit`, `SessionStart`, `ConfigChange`, `SubagentStart/Stop`, among others. [hooks-guide; hooks]
- **What a PreToolUse hook can do.** Exit code 2 blocks the call (stderr goes to Claude). Or exit 0 with JSON `hookSpecificOutput.permissionDecision` = `allow`, `deny`, `ask` or `defer`. Exit 0 with no output means no decision. [hooks "Allow / deny / ask"]. `"ask"` "show[s] the user the normal permission prompt". [hooks-guide]
- **Strength of a hook block.** "`"deny"` in every permission mode: a hook that returns `permissionDecision: "deny"` blocks the tool even in `bypassPermissions` mode or with `--dangerously-skip-permissions`... This lets you enforce policy that users can't bypass by changing their permission mode." [hooks-guide]. An exit-2 hook "stops the tool call before permission rules are evaluated". [perm "Extend permissions with hooks"]
- **A hook `allow` does not override rules.** "PreToolUse hook decisions don't bypass permission rules": a matching deny rule still blocks, a matching ask rule still prompts. [perm "Precedence among rules, hooks, and mods"]. Exception noted in the docs: a locally installed "mod" can approve some calls a hook blocked when no managed settings are in force. [perm]. (I did not research mods further; ticket scope is settings/hooks.)
- **Failure behaviour (important).** "A timed-out hook does not block the call by default"; the call then goes through the normal permission flow. `"onFailure": "block"` (v2.1.295+) fails closed. On Windows without Git Bash, on `PreToolUse`/`PermissionRequest`, "any exit code other than 0 or 2 counts as a failure". [hooks "Timeouts", "Windows and shell notes"]. Also the `if` field filter is "best-effort"; use permissions for hard rules. [hooks]
- **Windows.** The `shell` field accepts `bash` (Git Bash on Windows) or `powershell`; default is `bash`, or `powershell` if Git Bash isn't installed. Exec form (`args`) needs a real `.exe`. Doc example runs `powershell.exe -NoProfile -ExecutionPolicy Bypass -File ...`. The official protect-files example normalises backslashes (`FILE_PATH="${FILE_PATH//\\//}"`) and uses `jq`. [hooks; hooks-guide]. `jq` availability on Andre's machine: not checked.
- **Common patterns from the docs.** (a) Block edits to protected files: PreToolUse on `Edit|Write`, script reads `.tool_input.file_path`, exits 2 on match (`.env`, `.git/`). (b) Block commands: PreToolUse on `Bash`, inspects `.tool_input.command`. (c) Block Bash URLs: "implement a hook that validates URLs in Bash commands". [hooks-guide; hooks; perm]. The hook input includes `tool_name`, `tool_input`, `cwd`, `permission_mode`, and for subagents `agent_id`/`agent_type`. [hooks]
- **Path-limit pattern.** A PreToolUse hook that resolves the target path (file tools: `tool_input.file_path`) and denies anything outside an allowlist of roots is the documented pattern shape; for Bash/PowerShell the hook only sees command text, so it is as fragile as a Bash rule ([perm]'s own warning about argument patterns). Hooks themselves are not sandboxed. [sbx]
- **Approval-gate pattern.** (i) `ask` rule for the tool, or (ii) PreToolUse hook returning `permissionDecision: "ask"` for matching calls. The ask rule is stronger (persists in every mode but `dontAsk`); the hook is more flexible (can inspect arguments).
- **Hooks inherit by project trust.** Project hooks in `.claude/settings.json` run only after workspace trust; but in `claude -p` mode "you see no workspace trust dialog" and the repo's hooks and `.mcp.json` servers are used (see section 4/6). [head; perm "What runs before you trust a folder"]
- **Tamper surface.** Claude can be asked to edit settings; `.claude` is a protected directory (writes prompt in default/acceptEdits, are classifier-routed in auto, denied in dontAsk, allowed in bypass). [modes "Protected paths"]. A `ConfigChange` hook can "audit or block settings changes during sessions". [sec]. Settings can be changed by anything that can write the file (Bash can).

---

## 4. Background agents, scheduled and non-interactive runs, subagents

**Subagents** [sub]:
- "Each inherits the parent conversation's permission rules." Unset `permissionMode` means the subagent inherits the parent's mode. If the parent is in `bypassPermissions`, `acceptEdits` or auto, the subagent uses that mode and ignores its own `permissionMode`; parent in `plan` forces plan. [sub]. (In auto mode, "Any `permissionMode` in the subagent's frontmatter is ignored." [modes])
- Settings, managed and plugin hooks "all apply inside subagents". Project subagent frontmatter hooks only run after workspace trust. [sub]
- Deny rules apply to subagents ("The rule applies to the main conversation and to subagents"). `Agent(name)` deny rules disable specific subagents. [sub; perm]. The page did not state outright that a subagent cannot bypass a deny rule; it states subagents run under the parent's rules. Sandbox inheritance to subagents: **not stated** in the part I read.
- `tools`/`disallowedTools` narrow a subagent's tools; "The subagent can still change files through Bash" if Bash is listed; a `disallowedTools` entry with a specifier like `Bash(git push *)` removes the whole Bash tool, not just that pattern. [sub]
- Background subagents do **not** auto-deny: "Background subagents surface every permission prompt in your main session". An answer lasting beyond one call "applies to the whole session, including your main conversation". [sub]. So a subagent approval can widen the whole session's permissions.
- Auto mode checks subagents at spawn (task description), per action, and the final report. [modes]

**Non-interactive (`claude -p`) and scheduled runs:**
- `claude -p` and the SDK start in Manual (default) mode (v2.1.302+); "Calls needing approval are denied unless you approve them with an allow rule, hook, `canUseTool` callback, or `--permission-prompt-tool`." [modes; head]
- Recommended locked-down pattern: `--permission-mode dontAsk --allowedTools "..."`. `permissions.denyInsteadOfPrompting: true` (user or managed settings) or `--permission-prompts none` denies would-be prompts so an unattended run continues. [modes; head; perm]
- **Trust hole to know about:** without `--bare`, `claude -p` "runs the hooks in a project's `.claude/settings.json` and connects the MCP servers in its `.mcp.json`, even in a folder you've never trusted", and `permissions.allow` rules from the project file are not used until trusted. For repos you did not write: `--setting-sources user`, `--bare`, or `--settings '{"disableAllHooks": true}'`. [head; perm "What runs before you trust a folder"]. Trade-off: `--bare` also skips your own `~/.claude` hooks, so a hook-based gate does not run in bare mode ("Hooks still don't run in bare mode when you pass them with `--settings`"). [head]. Bare mode does not use the subscription login (needs `ANTHROPIC_API_KEY`). [head]
- Three scheduling options [sched]: cloud tasks (Anthropic-managed, fresh clone, no local files, auto mode by default), Desktop scheduled tasks (local machine, permission prompts "Configurable per task"), and `/loop` (session-scoped, inherits the session's permissions, expires after 30 days, only fires while Claude Code is running). Details of per-task permission configuration for Desktop tasks (`desktop-scheduled-tasks` page) were not fetched.
- A `bypassPermissions` unattended run is documented only for containers/VMs: "Only use this mode in isolated environments". [perm; modes]
- A script/background job "that names its own output location": the docs do not describe this as a feature. What happens in practice is that an allow rule for a specific command (e.g. `Bash(python scripts/job.py)`) lets that process run, and the process's own file writes are not checked by permission rules ("a Python or Node script that opens files itself"). [perm]. This matches Andre's exception but also means an allowed script can write anywhere the Windows account can, since there is no sandbox on native Windows.

---

## 5. Recommended configurations and known limits (Anthropic guidance)

From [sec] and [perm] the documented layered approach is:
1. Permission rules (deny/ask/allow) and modes: control what Claude may try.
2. Hooks: custom runtime checks, including for things rules can't express.
3. Sandbox: OS-level enforcement for shell commands ("sandbox restrictions still apply even if a prompt injection bypasses Claude's decision-making"); "Use both for defense-in-depth". [perm "How permissions interact with sandboxing"]
4. For stronger isolation: run the whole Claude Code process in a dev container, VM, or the sandbox runtime. [sec; sandbox-environments page linked, not fetched]
5. Admin lock-ins: managed settings (`allowManagedPermissionRulesOnly`, `allowManagedHooksOnly`, `disableBypassPermissionsMode`). Managed settings need an administrator deployment path; a single-user Windows machine can use a local `managed-settings.json`, but I did not verify the Windows file location in the docs I read, so treat that as **unconfirmed**.

Known limits and bypasses stated by the docs:
- Bash deny/ask rules are not a boundary (alternate paths, `sh -c`, `git -C`). [perm]
- Read deny rules are best effort for non-file tools; scripts and `grep -r` can read denied files. [perm]
- The working-directory boundary is a prompt, not enforcement, for Bash. [sec]
- Auto mode "does not guarantee safety"; broad allow rules (`Bash(*)`, `Bash(python*)`) are dropped on entering auto mode. [modes]
- Hook timeouts fail open unless `onFailure: "block"`. [hooks]
- The `if` filter is best-effort. [hooks]
- Sandbox not available on native Windows. [sbx]
- No system is "completely immune to all attacks". [sec]
- Anthropic recommends reviewing commands before approval and "User responsibility: you're responsible for reviewing proposed code and commands". [sec]

---

## 6. Secrets and untrusted fetched content

**Secrets.**
- Block file tools: `Read(./.env)`, `Read(./.env.*)` or `Read(./secrets/**)` in `permissions.deny`. A Read deny also blocks Edit/Write on that path. [set "Edit a settings file"; perm "Read and Edit"]. This is best effort for Bash (see section 1).
- `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1`: "strip credentials from the environments of the subprocesses Claude Code starts, such as Bash commands, hooks, and stdio MCP servers. The scrub recognizes a credential by its variable name or its value, and it leaves GitHub tokens and proxy settings in place." [env]. I could not confirm platform support from the text I read (no Windows note seen). Note the scrub deliberately leaves GitHub tokens, which matters for repos Andre pushes to.
- `CLAUDE_CODE_MCP_ALLOWLIST_ENV=1` starts stdio MCP servers with a safe baseline environment. [env]
- `sandbox.credentials.envVars` / `files` hide credentials inside the sandbox (not available on native Windows). [ref; sbx]
- Sandbox default reads are broad: "including credential files such as `~/.ssh` and `~/.aws/credentials`". [sbx]
- Claude Code's own credential storage on Windows: "a file that inherits the access controls of your user profile directory". [sec]
- Keep secrets out of the vault and repos (not an Anthropic statement; practical consequence of the above, since Read deny is not a boundary).

**Untrusted content / prompt injection.**
- Anthropic's listed protections: permission prompts, network command approval (`curl`, `wget` prompt by default in Manual mode), WebFetch summarised by a separate model call ("Claude receives that call's answer instead of the raw page"), trust verification, command-injection detection, fail-closed matching. [sec "Protect against prompt injection"]
- Best practices from [sec]: review commands before approval; avoid piping untrusted content directly to Claude; verify changes to critical files; use VMs for scripts and tool calls "especially when interacting with external web services"; report suspicious behaviour with `/feedback`.
- "Using WebFetch alone doesn't prevent network access. If Bash is allowed, Claude can still use curl, wget, or other tools to reach any URL." Docs suggest deny `curl`/`wget` plus `WebFetch(domain:...)` allow, paired with the sandbox network allowlist if it must hold (sandbox: not on native Windows). [perm]
- In auto mode the classifier "looks for actions that ... follow hostile content Claude read". [modes]. That is an additional model-based layer, not a deterministic one.
- Project content can run code on open: hooks, `env`, `apiKeyHelper` in a repo's settings are used once the folder is trusted (and in `-p` mode without a dialog). Treat each cloned repo as code that can configure Claude Code. [perm "What runs before you trust a folder"]. For cloned repos: do not accept the trust dialog for repos you don't control without reading `.claude/` and `.mcp.json` first. (That advice is derived from the docs; they don't phrase it so.)
- MCP: Anthropic "does not security-audit or manage any MCP server"; project `.mcp.json` servers have their own approval prompt. [sec "MCP security"]

---

## Recommended set-up for Andre's requirements

Labels: **ENFORCED** = Claude Code enforces it deterministically (rules/hooks in settings). **BEST-EFFORT** = enforced for built-in file tools only, bypassable through shell. **INSTRUCTED** = only text in CLAUDE.md or prompts (not enforced). **NOT AVAILABLE** = cannot be done on native Windows per the docs.

Design principle: native Windows has no OS sandbox, so the hard controls are `permissions` rules, `blockReads/WritesOutsideWorkingDirectories`, hooks, and a decision about whether Claude gets a shell at all.

**Req 1 – Approval first for emails and DLV code changes.**
- Put the tool that sends email (MCP tool or script) behind an explicit **`ask` rule**, e.g. `mcp__<server>__send...` or `Bash(python .../send_email.py *)`. ENFORCED in every mode except `dontAsk`, where it is denied. [modes]. An ask rule beats any allow rule. [perm]
- DLV code: `Edit(<DLV path>/**)` as an `ask` rule (and `Bash(git push *)`, `Bash(git commit *)` as ask). ENFORCED for the built-in file tools; Bash variants (`git -C . push`) bypass the rule text. [perm]. Add a PreToolUse hook returning `"ask"` for Bash/PowerShell commands containing `push` or the DLV path to cover variants (BEST-EFFORT, command-text based).
- Because auto mode is the starting mode on current versions and allows pushing to the working repo's branches by default [modes], set `permissions.disableAutoMode: "disable"` in user settings so the starting mode is Manual. ENFORCED. Also consider `permissions.disableBypassPermissionsMode: "disable"` (works from any scope, including user). [perm "Managed settings"]
- Rule "approval first" written only in CLAUDE.md is INSTRUCTED only.

**Req 2 – Access limited to the vault and cloned repos.**
- Start Claude Code in the vault (or a repo) root; add the other roots with `permissions.additionalDirectories` (user settings). Set `blockReadsOutsideWorkingDirectories: true` and `blockWritesOutsideWorkingDirectories: true`. ENFORCED for Read/Edit/Write/Glob/Grep, in every mode. [perm]
- NOT covered: Bash and PowerShell commands, MCP tools, and programs hooks run. So a shell can still reach OneDrive or the whole `C:` drive. Choices, strongest first: (a) run Claude Code inside WSL2 and enable the sandbox (the only documented OS-level filesystem enforcement; not tested here, larger change, vault on `C:` makes it awkward); (b) deny shell tools entirely (`"deny": ["Bash", "PowerShell"]` removes them; Claude then cannot run scripts, git, or the background jobs Andre wants); (c) allow only specific narrow shell commands and add a PreToolUse hook that rejects commands naming paths outside the allowed roots (BEST-EFFORT, text-based, can be bypassed by indirection); (d) work in a VM/dev container with only the vault and repos mounted. Option (b) or (d) gives real enforcement; (c) is only a speed bump.
- `Read` deny rules for specific sensitive folders (OneDrive etc.) add a second layer for file tools; Windows drive-letter syntax for `//` rules is UNCONFIRMED, test with `/permissions`.
- A path rule written as "be careful to stay in the vault" in CLAUDE.md is INSTRUCTED only.

**Req 3 – No file created or edited without approval, except script/background-job output that names its own location.**
- Keep the default mode as Manual (`default`), not `acceptEdits`; do not use "Yes, don't ask again" for edits (it writes a session allow rule). In Manual mode, edits prompt by default. [perm "Permission system"]. Add a bare `Edit` ask rule for belt-and-braces: explicit ask rules "don't auto-approve in any mode". [modes]
- Exception for scripts: allow an exact command (`Bash(python scripts/weekly_plan.py)` or the PowerShell equivalent) in `permissions.allow` and let the script name its own output path. That script's writes are not checked by Edit rules ("a subprocess that ... opens files itself"). [perm]. Consequence: an allowed script has the full write reach of the Windows user account (no sandbox), so the script file itself must not be editable without approval (it falls under the Edit ask rule) and allow rules must be exact, no wildcards over interpreters (`Bash(python *)` would let Claude run any Python). Broad allow rules like `Bash(python*)` are also dropped in auto mode. [modes]
- Background jobs: `claude -p ... --permission-mode dontAsk --allowedTools "<exact commands>" --permission-prompts none` (or `denyInsteadOfPrompting: true`). ENFORCED: everything not pre-listed is denied. [head; modes]. Use `--bare` only if you accept that user-level hooks do not run (see section 4) and have an API key.
- Gap: allow rules in project `.claude/settings.json` only count after trust; local/user settings are the safer home for Andre's rules. [perm]

**Req 4 – Protect apps and computer (injection, unsafe scripts, secrets).**
- Deny rules on network shell tools (`Bash(curl *)`, `Bash(wget *)`, `PowerShell(Invoke-WebRequest *)`, `PowerShell(Invoke-RestMethod *)`) plus `WebFetch` domain allow/ask. BEST-EFFORT only: not a boundary per [perm]; there is no sandbox network allowlist on native Windows.
- Secrets: `Read` deny for `.env*`, key files, credential folders; `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB=1`; keep secrets out of the vault and repos. BEST-EFFORT; Windows support of the scrub UNCONFIRMED.
- Untrusted content: do not trust unknown repos' `.claude/` or `.mcp.json`; avoid `claude -p` in cloned repos you didn't write unless `--setting-sources user`; be careful with the first trust dialog. ENFORCED only by your own flags/habits.
- Strongest real mitigation the docs offer for "unsafe scripts or injection" is isolation (WSL2 sandbox, dev container, VM). [sec; sbx]
- PreToolUse hook with `onFailure: "block"` so a broken hook fails closed (v2.1.295+), and test it, since a hook that errors otherwise lets the call through to the normal permission flow. [hooks]
- Never `bypassPermissions` / `--dangerously-skip-permissions` outside a disposable VM/container. [perm; modes]

**Req 5 – Coding in VS Code.**
- The extension reads the same `~/.claude/settings.json` (rules, hooks). [vsc]. It starts in Auto unless `claudeCode.initialPermissionMode` (user VS Code settings; workspace value ignored) or the "last mode picked" says otherwise; Auto is not accepted by that setting, so combine with `disableAutoMode` above. [modes; vsc]. Leave `claudeCode.allowDangerouslySkipPermissions` at its default `false`. [vsc]
- The built-in IDE MCP server exposes `getDiagnostics` (read-only) and `executeCode` (Jupyter only; each run asks via a VS Code Quick Pick). [vsc]. Optional deny: `mcp__ide__getDiagnostics`, `mcp__claude-vscode__getDiagnostics` if you do not want editor diagnostics shared. [vsc]
- The VS Code approval card lets you pick which file a saved rule goes to, including the shared project file, so a "don't ask again" click can write an allow rule. [set "Permission rules combine differently"]

**What I could not confirm** (do not assume either way):
1. Windows drive-letter syntax for absolute `Read`/`Edit` rules (`//c/...` vs `//C:/...`).
2. Whether `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` works on native Windows.
3. Windows location of a local `managed-settings.json`, and whether a single-user machine should use it (not read; only mentioned as "system directory").
4. Whether subagents inherit sandbox settings; whether any subagent can circumvent a deny rule (docs say subagents run under the parent's rules; no explicit statement either way).
5. How Desktop scheduled tasks set per-task permissions (page `desktop-scheduled-tasks` not fetched).
6. WSL2 sandbox behaviour with a vault stored on the Windows `C:` drive (not investigated).
7. Whether Andre's installed Claude Code version is at or past the versions cited (2.1.283 for auto default; 2.1.295 for `onFailure`; 2.1.314 for the writes block key). Check with `claude --version`.
8. Several docs pages were returned truncated by the fetch tool (hooks reference beyond the first 100k characters; permission-modes, sub-agents, settings-reference, env-vars partly). Statements marked "not stated" mean not stated in the text I received, not necessarily absent from the docs.

**Not done on purpose:** no settings, hooks or permissions on Andre's machine were changed, and nothing was installed or run.
