---
icon: wrench
---

# Claude Code: Automation & Troubleshooting

## 15. Non-interactive mode (`-p` / `--print`) — the Agent SDK CLI

`-p` turns any `claude` invocation into a one-shot, scriptable batch call: prompt in → result out → exit with a status
code your scripts can branch on.

```bash
claude -p "Find and fix the bug in auth.py" --allowedTools "Read,Edit,Bash"
```
### Key flags

| Flag                                           | Purpose                                                                                                                                                                                                                 |
|------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `--bare`                                       | Skip auto-discovery of hooks/skills/subagents/plugins/MCP/auto memory/CLAUDE.md — faster, reproducible across machines. **Recommended for CI.** Needs `ANTHROPIC_API_KEY` since it doesn't use your subscription login. |
| `--output-format json` \| `stream-json`        | Structured output for scripts; `json` includes `total_cost_usd` per invocation                                                                                                                                          |
| `--json-schema '<schema>'`                     | Force output to conform to a JSON Schema, returned in `structured_output`                                                                                                                                               |
| `--allowedTools "Read,Edit,Bash"`              | Pre-approve specific tools so the run never blocks on a prompt                                                                                                                                                          |
| `--permission-mode auto\|acceptEdits\|dontAsk` | Set a baseline instead of listing every tool — **`-p` always starts in Manual mode by default, on every plan**, so you must set this explicitly for CI                                                                  |
| `--permission-prompts none`                    | Deny anything that would need human input rather than hang waiting for it — essential for scheduled/unattended jobs                                                                                                     |
| `--continue` / `--resume <id>`                 | Chain follow-up `-p` calls into the same conversation                                                                                                                                                                   |
| `--append-system-prompt "..."`                 | Add instructions on top of the default system prompt (good for turning Claude into a project-specific linter/reviewer)                                                                                                  |

### Real Problem: "My CI `-p` run hangs forever"

It's waiting on a permission prompt nobody can answer. Add `--permission-prompts none` (denies anything unresolved
instead of hanging) and/or set an explicit `--permission-mode` (`dontAsk` for a hard allowlist, `auto` for
classifier-reviewed autonomy). Piped stdin is also capped at **10MB** — for bigger inputs, write to a file and reference
the path instead of piping.

### Real Problem: "Background dev server / watch process I started got killed"

By design: any background Bash task you start during a `-p` run is terminated ~5 seconds after the final result prints
and stdin closes. `-p` is for single batch invocations, not long-lived services — use an interactive or background
session instead if you need something to keep running after the call returns.

### Useful patterns

```bash
# Pipe data through Claude (build logs, diffs, etc.)
cat build-error.txt | claude -p 'explain the root cause of this build error' > output.txt

# Use as a project-specific linter in package.json
"lint:claude": "git diff main | claude -p \"you are a typo linter...\""

# Structured extraction
claude -p "Extract function names from auth.py" --output-format json \
  --json-schema '{"type":"object","properties":{"functions":{"type":"array","items":{"type":"string"}}}}'
```
---

## 16. CI/CD Integration

### GitHub Actions — two ways to set up

1. **Quick setup (recommended)**: inside Claude Code, run `/install-github-app` — walks you through installing the
   GitHub App and secrets, and optionally creates the workflow file for you (as of v2.1.187 you can install just the App
   and skip workflow setup).
2. **Manual**: install the Claude GitHub App → add `ANTHROPIC_API_KEY` (or `CLAUDE_CODE_OAUTH_TOKEN` for Pro/Max
   subscription auth via `claude setup-token`) as a repo secret → copy the example workflow into `.github/workflows/`.

Once set up, mention **`@claude`** in any issue or PR comment and Claude analyzes the code, implements changes, and
pushes commits/opens a PR — respecting your `CLAUDE.md`. You can also trigger it on any GitHub event (opened PR,
schedule, etc.) with a fixed prompt for automated review/triage.

**Real Problem: "@claude isn't responding in comments"** — usually one of: the GitHub App wasn't actually installed on
that repo, the workflow file's trigger condition doesn't match the event (check the `if:` condition matches
`issue_comment` + `contains(...,'@claude')`), or the API key/OAuth token secret is missing/expired.

**Best practices**: define project standards in CLAUDE.md (so CI-run Claude follows the same conventions as your local
sessions), keep credentials in repo secrets (never inline), and set spend/turn limits so a misconfigured trigger doesn't
run wild.

### GitLab CI/CD

Same idea — `@claude` mentions in issues/MRs, quick or manual setup, supports Bedrock/Vertex/Foundry via OIDC.
Configuration lives in `.gitlab-ci.yml` job definitions instead of workflow YAML.

### Agent SDK (build your own automation)

For anything beyond "respond to @claude" — custom orchestration, structured tool-approval callbacks, native message
objects — use the **Agent SDK** (Python/TypeScript packages, or the `-p` CLI as a lighter-weight interface). It gives
you the same agent loop, tools, and context management that power Claude Code itself, callable as a library.

---

## 17. Consolidated Runtime Troubleshooting Reference

### Authentication & authorization

| Error                                                               | Cause / Fix                                                                                                                                                                      |
|---------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `API Error: 401 Invalid authentication credentials`                 | Token expired — `/login` again; check system clock is accurate (token validation is time-sensitive)                                                                              |
| `This organization has been disabled` (despite active subscription) | A stale `ANTHROPIC_API_KEY` env var is silently overriding your subscription auth. `unset ANTHROPIC_API_KEY`, remove from shell profile, `/status` to confirm active auth method |
| `403 Forbidden`                                                     | Pro/Max: check subscription active at claude.ai/settings. Console: confirm the "Claude Code" or "Developer" role is assigned                                                     |

### Context & requests

| Error                                                    | Cause / Fix                                                                                                                                 |
|----------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| `Prompt is too long` / `Context exceeds the token limit` | Run `/compact` or `/clear`; check `/context` for what's eating the window (CLAUDE.md, MCP servers, skills, subagent output)                 |
| `Error during compaction: Conversation too long`         | Even the summarization step overflowed — start a fresh session, and next time compact earlier rather than letting a session run to the wall |
| `Model is restricted by your organization's settings`    | Your org's `availableModels` allowlist excludes what you requested — pick from the allowed list or ask an admin                             |

### Server / network

| Error                                        | Cause / Fix                                                                                                                                    |
|----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| `API Error: 500` / repeated `529 Overloaded` | Transient — Claude Code auto-retries; if persistent, wait and retry manually                                                                   |
| `Request timed out` / `No response from API` | Check network/proxy; corporate proxies often need `HTTPS_PROXY`/`HTTP_PROXY` set and `NODE_EXTRA_CA_CERTS` pointed at your corporate CA bundle |
| `Unable to connect to Anthropic services`    | Network/firewall blocking the API host — same diagnostic pattern as install-time connectivity issues (Part 1)                                  |

### Usage limits

| Error                                                   | Cause / Fix                                                                                                                                             |
|---------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|
| `You've hit your session limit` / `spend limit reached` | Check `/usage` for a breakdown by skill/subagent/plugin/MCP server (paid plans) to find the driver; adjust model choice or session hygiene (Part 3 §14) |
| `Credit balance is too low`                             | Add usage credits (subscription) or check Console billing (API)                                                                                         |

### Tool / permission errors

| Error                                    | Cause / Fix                                                                                  |
|------------------------------------------|----------------------------------------------------------------------------------------------|
| `Agent would be spawned with zero tools` | A subagent's `tools:` list has misspelled/unavailable entries — check exact tool names       |
| `subagent_type is required`              | An Agent tool call omitted the type and no `general-purpose` fallback exists in this session |
| `Tool input schema is invalid`           | Usually an MCP server bug — check the server's tool definitions                              |

### General diagnostics

- **`claude doctor`** — one-shot health check: PATH, binary integrity, keychain, shell config, dropped settings entries,
  duplicate subagent names
- **`/status`** — which settings files/managed sources are actually active for this session
- **`/context`** — live breakdown of what's occupying the context window right now
- **`claude --debug`** (or `/debug` mid-session, or `claude --debug-file /tmp/claude.log`) — full hook/tool execution
  log, essential for silently-failing hooks or skills
- **`/doctor`** — proposes CLAUDE.md trims, flags duplicate subagent names, estimates skill-listing context cost

---

## 18. Quick-Reference Cheat Sheet

**Install**

<choices sync="os">
<choice label="macOS / Linux / WSL">

```bash
curl -fsSL https://claude.ai/install.sh | bash
```
</choice>
<choice label="Windows">

```powershell
irm https://claude.ai/install.ps1 | iex
```
</choice>
</choices>

**Everyday commands**
| Command | Does |
|---|---|
| `claude` | Start interactive session in cwd |
| `claude --continue` / `--resume` | Resume most recent / pick a session |
| `claude --worktree <name>` | Isolated parallel session on its own branch |
| `Shift+Tab` | Cycle permission modes |
| `/init` | Auto-generate CLAUDE.md from the codebase |
| `/memory` | Browse/edit CLAUDE.md, auto memory, toggle auto memory |
| `/context` | See what's filling the context window |
| `/compact` / `/clear` | Summarize / wipe conversation |
| `/agents` (legacy) → now: edit `.claude/agents/*.md` directly, or ask Claude | Manage subagents |
| `/hooks` | Browse configured hooks (read-only view) |
| `/mcp` | Manage/authenticate MCP servers in-session |
| `/skills`, `/skill-doctor` | List skills; find unused/costly ones |
| `/permissions` | View/edit allow-ask-deny rules, recently denied |
| `/usage` | Cost & token breakdown |
| `/status` | Active settings sources, auth method |
| `claude doctor` | Full health check |
| `claude mcp add/list/remove` | Manage MCP servers from the shell |
| `claude -p "..."` | Non-interactive one-shot run |

**Key files**
| File | Purpose |
|---|---|
| `CLAUDE.md` / `.claude/CLAUDE.md` | Project instructions (commit it) |
| `CLAUDE.local.md` | Personal project prefs (gitignored) |
| `~/.claude/CLAUDE.md` | Personal, all projects |
| `.claude/rules/*.md` | Topic-scoped instructions, optionally path-scoped |
| `.claude/settings.json` | Team settings (commit it) |
| `.claude/settings.local.json` | Personal project overrides (auto-gitignored) |
| `~/.claude/settings.json` | Personal global settings |
| `.mcp.json` | Project-scoped MCP servers (commit it) |
| `.claude/agents/*.md` | Subagent definitions |
| `.claude/skills/<name>/SKILL.md` | Skills |
| `~/.claude/agents/`, `~/.claude/skills/` | Personal versions of the above |

---

*End of notes. This covers: install & setup, CLAUDE.md & memory, everyday workflows, permission modes & auto mode,
hooks, MCP, subagents, skills, plugins, settings precedence, sandboxing & security, cost/context management,
non-interactive mode, CI/CD, and a consolidated troubleshooting + cheat sheet. If you want a deeper dive on any single
topic (e.g. Agent SDK internals, agent teams, dynamic workflows, enterprise/managed-settings deployment) — just ask.*

---

[← Previous](SkillsAndSettings.md)
