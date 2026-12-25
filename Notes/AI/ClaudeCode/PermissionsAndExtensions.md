---
icon: plug
---

# Claude Code: Permissions, Hooks, MCP & Subagents

## 6. Permission Modes

Every action Claude takes either runs automatically or prompts you first — the **permission mode** decides where that
line is.

| Mode                   | Config value        | What runs without asking                                                                                      | Best for                                                                                      |
|------------------------|---------------------|---------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| **Manual**             | `default`           | Reads only                                                                                                    | Reviewing every action, sensitive work                                                        |
| **Accept Edits**       | `acceptEdits`       | Reads + file edits + safe filesystem commands (`mkdir`, `touch`, `mv`, `cp`, `rm`, `sed`) in your working dir | Iterating on code you'll review via `git diff` after                                          |
| **Plan**               | `plan`              | Reads, plus classifier-approved commands during research                                                      | Explore before touching anything                                                              |
| **Auto**               | `auto`              | Everything, reviewed in the background by a separate classifier model                                         | Long tasks, less prompt fatigue — **this is the default starting mode on Pro/Max/Team plans** |
| **Don't Ask**          | `dontAsk`           | Reads + pre-approved tools; anything else is **denied**, never asked                                          | Locked-down CI/scripts                                                                        |
| **Bypass Permissions** | `bypassPermissions` | Everything, no checks                                                                                         | **Only** in isolated containers/VMs — never on your host machine                              |

Cycle modes with **`Shift+Tab`**. Start a session in a specific mode: `claude --permission-mode plan`.

### Auto mode (the default you'll hit first)

A separate **classifier model** (Sonnet 5 by default) reviews each risky action instead of you. It blocks things like:

- `curl | bash`, sending secrets externally, production deploys/migrations, force pushes, mass cloud-storage deletion,
  `git reset --hard`/`rm -rf` on uncommitted work, merging your own unreviewed PR, disabling CI checks, printing live
  credentials, tunneling a local service to the public internet.

It allows by default: local file ops in your working dir, installing deps from lockfiles, reading `.env` and sending its
creds to the matching API, read-only HTTP, pushing to any branch of the current repo (including default branch), opening
a PR that matches your request.

### Protected & critical paths (apply in **every** mode except bypass)

- **Protected paths** (`.git`, `.claude`, `.vscode`, `.npmrc`, shell rc files, etc.) always prompt for writes — even an
  explicit `allow` rule in settings can't silently approve them.
- **Critical paths** (filesystem root, home dir, your working directory's parents, drive roots) can never be `rm -rf`'d
  via an allow rule or hook `"allow"` — this is a hard circuit breaker against model error, distinct from normal
  permission rules.

---

## 7. Hooks — deterministic automation

Hooks are shell commands (or HTTP/MCP/LLM calls) Claude Code runs automatically at fixed lifecycle points — **use these
when you need something to *always* happen**, not just usually happen (that's what CLAUDE.md is for).

### Key events

| Event                            | Fires                                                                                |
|----------------------------------|--------------------------------------------------------------------------------------|
| `SessionStart`                   | Session begins/resumes (matcher: `startup`,`resume`,`clear`,`compact`,`fork`)        |
| `UserPromptSubmit`               | Before your prompt reaches Claude                                                    |
| `PreToolUse`                     | Before a tool call — **can block it**                                                |
| `PermissionRequest`              | Right when Claude Code is about to show you a permission prompt — can auto-answer it |
| `PostToolUse`                    | After a tool call succeeds                                                           |
| `Stop`                           | When Claude finishes responding (not on interrupts)                                  |
| `SubagentStart` / `SubagentStop` | Subagent lifecycle                                                                   |
| `PreCompact` / `PostCompact`     | Around context compaction                                                            |
| `Notification`                   | Claude needs input/permission — great for desktop alerts                             |

### How a hook communicates

Reads JSON on **stdin**, replies via **exit code** + stdout/stderr:

- **Exit 0**: no objection (normal flow continues); for some events, stdout is injected as context
- **Exit 2**: **block** the action; stderr becomes Claude's feedback
- **Structured JSON on stdout** (exit 0): fine-grained control, e.g.
  `{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"deny","permissionDecisionReason":"..."}}`

### The 4 hooks everyone sets up first

1. **Notification hook** — desktop alert when Claude needs input (`osascript`/`notify-send`/PowerShell MessageBox)
2. **Auto-format after edits** — `PostToolUse` on `Edit|Write` →
   `jq -r '.tool_input.file_path' | xargs npx prettier --write`
3. **Block edits to protected files** — `PreToolUse` on `Edit|Write`, script checks path against `.env`/
   `package-lock.json`/`.git/`, exits 2 to block
4. **Re-inject context after compaction** — `SessionStart` with `matcher: "compact"` → echoes reminders back into
   context

### Real Problem: "My hook's JSON output has no effect"

Two usual causes:

- **Something else writes to stdout first** — most commonly an unconditional `echo` in your shell profile (`.bashrc`/
  `.zshrc`) that gets prepended, so the combined output no longer starts with `{` and Claude Code can't parse it as
  JSON. Fix: wrap profile echoes in `if [[ $- == *i* ]]; then ... fi` (only run in interactive shells).
- **A field at the wrong nesting level** — e.g. `permissionDecision` must be inside `hookSpecificOutput`, not top-level.
  Misplaced fields are silently ignored (check with `claude --debug`, search for "Hook JSON output had unrecognized
  keys").

### Real Problem: "Hook error in output" / "command not found"

- Script exited non-zero unexpectedly → test manually: `echo '{"tool_name":"Bash",...}' | ./my-hook.sh; echo $?`
- "command not found" → use `"$CLAUDE_PROJECT_DIR"/.claude/hooks/script.sh` (absolute path), not a relative one
- Script not executable → `chmod +x`
- "jq: command not found" → install jq or rewrite in Python/Node

### Real Problem: "Stop hook loop / Claude won't stop"

Claude Code force-stops a `Stop` hook after **8 consecutive blocks with no progress**. If your hook needs more
iterations, check the `stop_hook_active` field on the JSON input and exit 0 early to avoid infinite blocking, or raise
`CLAUDE_CODE_STOP_HOOK_BLOCK_CAP`.

### Real Problem: "Hooks aren't firing at all"

- Check `/hooks` — confirms registration and matcher
- Matchers are **case-sensitive** and exact (`Edit|Write`, not `edit|write`)
- Verify you used the right event (`PreToolUse` fires *before*, `PostToolUse` *after*)
- Settings file edits are usually picked up live, but if not, restart the session

### Security note

Only **exit-2 deny decisions in `PreToolUse`** are unconditionally enforced — they apply even in `bypassPermissions`
mode, which is the mechanism for org-wide guardrails users can't bypass by switching modes. The reverse isn't true: a
hook returning "allow" can't override a real `deny` rule from settings.

---

## 8. MCP (Model Context Protocol) — connecting external tools

MCP servers give Claude tools beyond its built-ins: query a database, search Jira, drive a browser, hit
Sentry/Linear/Notion, etc.

### Quickest path

```bash
# Hosted (HTTP) server, no auth
claude mcp add --transport http claude-code-docs https://code.claude.com/docs/mcp

# Local (stdio) server — runs as a subprocess via npx
claude mcp add playwright -- npx -y @playwright/mcp@latest

# Check status
claude mcp list
```
Status glyphs: `✔ Connected` / `! Needs authentication` / `✘ Failed to connect` / `⏸ Pending approval` /
`⊘ Disabled for this project`.

### Scopes (where the config lives)

| Scope             | File                                         | Available to                            |
|-------------------|----------------------------------------------|-----------------------------------------|
| `local` (default) | `~/.claude.json`, under this project's entry | Just you, this project                  |
| `project`         | `.mcp.json` in project root                  | Anyone who clones the repo (commit it!) |
| `user`            | `~/.claude.json`, top-level `mcpServers`     | Just you, every project                 |

`claude mcp add --scope project ...` → commit `.mcp.json` → teammates get a one-time approval prompt and then it just
works.

### Manual config example (`.mcp.json`)

```json
{
  "mcpServers": {
    "claude-code-docs": {
      "type": "http",
      "url": "https://code.claude.com/docs/mcp"
    },
    "playwright": {
      "type": "stdio",
      "command": "npx",
      "args": [
        "-y",
        "@playwright/mcp@latest"
      ]
    }
  }
}
```
### OAuth-gated servers (Sentry, Linear, Notion, GitHub…)

```bash
claude mcp add --transport http sentry https://mcp.sentry.dev/mcp
# then inside a session:
/mcp   # select sentry → Authenticate → completes in browser
```
Static-token servers instead: `--header "Authorization: Bearer <token>"` at add time.

### Real Problem: "/mcp shows No MCP servers configured"

- You ran `claude mcp add` from a **different project** — local-scope servers are tied to the directory (repo root)where
  you added them. Re-add from the right project, or use `--scope user`.
- You edited the wrong file — only `~/.claude.json` and `<project>/.mcp.json` are read. Not `~/.claude/mcp.json` or
  similar.
- Malformed JSON entry — Claude Code silently skips it; `claude mcp list` shows the parse warning.

### Real Problem: "Failed to connect" / "Connection error"

1. Check `claude mcp get <name>` for the exact HTTP status/error text
2. For HTTP servers: `curl -I <url>` — a `404`/`405` still confirms reachability (many MCP endpoints only answer POST);
   `401`/`403` means you need to authenticate; no response = network/URL problem
3. For stdio servers: run the exact command yourself in a terminal (e.g. `npx -y @playwright/mcp@latest`) to see the
   real underlying error — usually missing Node.js, a missing browser, or a missing `--` separator in how you registered
   it

### Real Problem: "Connection timed out at startup"

First run of an `npx`-based server can be slow while it downloads. Raise the default 30s timeout:
`MCP_TIMEOUT=60000 claude`.

### Real Problem: "Server connects but shows zero tools"

Usually a missing required env var (API key). Pass it via `--env KEY=value` on `claude mcp add`, or the `env` field in
`.mcp.json`. Check the server's own docs for what it needs.

### Real Problem: "I edited .mcp.json but nothing changed"

`.mcp.json` is read only at **session start** — restart the session. If servers still don't show, check`claude mcp list`
for parse warnings. If you previously declined the approval prompt, reset it:`claude mcp reset-project-choices`.

### Cost note

Each connected server's tool names and instructions load into **every session's context window**. Remove servers you're
not using.

---

## 9. Subagents — isolated context workers

A subagent runs in its **own fresh context window** with its own system prompt, tool access, and model. Use one when a
side task (log analysis, big codebase search, verbose test output) would flood your main context with things you don't
need to keep around — only the subagent's final summary comes back.

### Built-in subagents (auto-used)

- **Explore** — fast, read-only codebase search (inherits your model, capped at Opus)
- **Plan** — research agent used during plan mode
- **general-purpose** — full toolset, for complex multi-step delegated work

### Creating your own

Just ask Claude: *"Create a personal code-improver subagent in ~/.claude/agents/ that scans files for
readability/performance issues, read-only, using Sonnet."* Claude writes a markdown file with YAML frontmatter:

```markdown
---
name: code-reviewer
description: Reviews code for quality and best practices. Use proactively after code changes.
tools: Read, Grep, Glob
model: sonnet
---

You are a code reviewer. For each issue, explain the problem, show the current
code, and provide an improved version.
```
- **`.claude/agents/`** = project scope (commit it, team-shared)
- **`~/.claude/agents/`** = personal, all your projects
- The **`description`** field is what drives *automatic* delegation — write it as a trigger condition ("reviews code for
  security issues before commits"), not just a capability label. Vague descriptions route poorly.

### Real Problem: "Claude never delegates to my custom subagent"

Almost always a weak `description`. Compare "security expert" (rarely triggers) vs. "Proactively reviews code for
security vulnerabilities immediately after code changes" (triggers reliably). You can also force it:
`@code-reviewer look at the auth changes`, or make the whole session run as that agent: `claude --agent code-reviewer`.

### Real Problem: "Too many custom subagents and delegation got worse"

Combined subagent descriptions have a **15,000-token budget**; past that Claude Code warns at startup. More importantly,
flooding Claude with overlapping options makes automatic routing less reliable — most teams settle on a handful of
well-scoped agents, not a sprawling roster.

### Real Problem: "Subagent work isn't being remembered between sessions"

Add `memory: project` (or `user`/`local`) to the frontmatter — gives that subagent a persistent notes directory (
separate from main-conversation auto memory) it reads/writes on its own.

### Real Problem: "Subagent can run destructive commands I didn't expect"

Restrict with `tools:` (allowlist) or `disallowedTools:` (denylist) in frontmatter, and/or add a `PreToolUse` hook in
the subagent's own frontmatter to validate commands (e.g. a DB-read-only subagent that greps for
`INSERT|UPDATE|DELETE|DROP` and exits 2 to block).

### Subagents vs. Skills vs. Agent Teams vs. Forks — pick the right tool

| Need                                                                           | Use                                                                                           |
|--------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| Reusable *instructions/knowledge* for the main conversation                    | **Skill**                                                                                     |
| Isolate exploration/verbose output, get back a summary                         | **Subagent**                                                                                  |
| Multiple sessions that must talk to *each other* / coordinate                  | **Agent teams** (heavier, ~7x tokens in plan-heavy work)                                      |
| A side task that needs your *whole* conversation history without re-explaining | **Fork** (`/subtask`) — inherits everything, only its own tool calls stay out of your context |

### Chaining & parallel patterns

```text
Research the authentication, database, and API modules in parallel using separate subagents
```
```text
Use the code-reviewer subagent to find performance issues, then use the optimizer subagent to fix them
```
Caution: running many subagents that each return **detailed** results can itself consume significant context — ask for
terse summaries.

---

[← Previous](Fundamentals.md) · [Next: Skills, Plugins, Settings & Cost →](SkillsAndSettings.md)
