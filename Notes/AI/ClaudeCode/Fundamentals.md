---
icon: terminal
---

# Claude Code: Fundamentals

---

## 1. What Claude Code Is

Agentic coding tool that reads your codebase, edits files, runs shell commands, and integrates with dev tools (git,
GitHub/GitLab, MCP servers, browsers). Provides following interfaces:

- **Terminal CLI** — the full-featured original, `claude` command
- **VS Code extension/JetBrains plugin/Cursor**
- **Desktop app** (macOS, Windows, Linux beta) — visual diffs, parallel sessions, scheduling
- **Web** — claude.ai/code, run tasks with no local setup, works from mobile too
- **Slack** (`@Claude` mentions), **GitHub Actions**, **GitLab CI/CD**, **Chrome extension** (browser automation)

### Core capabilities

- Explore/understand codebases, trace execution paths
- Fix bugs from an error message or symptom description
- Build features across multiple files
- Git workflows: commit, branch, **create PRs** (`gh pr create`) directly
- Connect external tools via **MCP** (Jira, Slack, databases, Google Drive, etc.)
- Customize via **CLAUDE.md**, **auto memory**, **skills**, **hooks**
- Run **subagents** in parallel; **agent teams**; the **Agent SDK** for fully custom agents
- **Schedule** recurring work: Routines (cloud), Desktop scheduled tasks, `/loop`

---

General diagnostic tool: **`claude doctor`** — checks PATH, binary integrity, keychain, shell config, and more in one
shot.

---

## 2. CLAUDE.md and Memory (the most important customization mechanism)

Every session starts with a **fresh context window**. Two mechanisms carry knowledge across sessions:

### CLAUDE.md (you write it)

Markdown file with persistent instructions, loaded at the start of every session as a **user message** (not baked into
the system prompt — so it's followed, not enforced).

**Locations, in load order (broad → specific; later = read last = weighted more):**

| Scope                                               | Location                                    | Shared with                           |
|-----------------------------------------------------|---------------------------------------------|---------------------------------------|
| Managed/org policy Linux/WSL/C: (Program files Win) | Everyone on the machine, cannot be excluded |                                       |
| User                                                | `~/.claude/CLAUDE.md`                       | Just you, all projects                |
| Project                                             | `./CLAUDE.md` or `./.claude/CLAUDE.md`      | Team, via git                         |
| Local                                               | `./CLAUDE.local.md`                         | Just you, this project — gitignore it |

More specific prompts (e.g. project ones) overwrite less specific ones (e.g. project level overwrite global ones)

Run **`/init`** to auto-generate a starting CLAUDE.md by having Claude analyze the codebase (build commands,
conventions, structure). It won't clobber an existing file — it proposes edits instead.

**Writing effective CLAUDE.md:**

- Keep it **under ~200 lines**; larger files burn context and reduce how reliably instructions are followed
- Use headers/bullets, not dense prose
- Be concrete and *verifiable*: "Use 2-space indentation" beats "format code properly"
- Watch for contradictions across nested CLAUDE.md files — Claude may pick one arbitrarily
- `@path/to/file` import syntax pulls in other files (max depth 4); wrap in backticks to mention a path *without*
  importing it
- If you already have `AGENTS.md` (shared with other coding agents), just add `@AGENTS.md` at the top of `CLAUDE.md`, or
  symlink `CLAUDE.md → AGENTS.md`
- **`.claude/rules/*.md`** — split large CLAUDE.md into topic files; add YAML frontmatter `paths: ["src/api/**/*.ts"]`to
  make a rule load *only* when Claude touches matching files (saves context)
- In big monorepos, use `claudeMdExcludes` to skip irrelevant ancestor CLAUDE.md files

### Auto memory (Claude writes it, on its own)

Claude automatically saves 4 kinds of notes to `~/.claude/projects/<project>/memory/`:

- `user` — your role/preferences
- `feedback` — corrections you've given
- `project` — ongoing work/decisions not derivable from code
- `reference` — where to find external info (ticket tracker, dashboard, etc.)

It skips anything derivable from the codebase or already in CLAUDE.md. Only the first 200 lines / 25KB of the`MEMORY.md`
index load at session start; topic files load on demand. On by default; toggle with `/memory` or
`autoMemoryEnabled: false` in settings.

### Real Problem: "Claude isn't following my CLAUDE.md"

1. Run `/context` → check **Memory files** actually loaded the file you edited
2. Verify the file is in a location that's actually loaded for *this* session (see table above)
3. Make instructions more specific/concrete
4. Check for **conflicting instructions** across files
5. If it's something that must happen *every time* deterministically (before every commit, after every edit) — **that's
   not a CLAUDE.md job, it's a hook job.** CLAUDE.md is guidance; hooks are enforcement.

---

## 5. Everyday Workflows (prompt recipes)

- **Codebase overview**: "give me an overview of this codebase" → then narrow: "explain the main architecture
  patterns", "what are the key data models?"
- **Find code**: "find the files that handle user authentication" → "trace the login process from front-end to database"
- **Fix a bug**: paste the error / reproduction command → "suggest a few ways to fix X" → "update file.ts to add the
  fix"
- **Refactor**: "find deprecated API usage" → get suggestions → apply in **small, testable increments** → run tests
- **Tests**: "find functions in X not covered by tests" → "add tests" → "add edge case tests" → "run the new tests and
  fix failures"
- **PRs**: just say "create a pr" — Claude stages, writes the message, and runs `gh pr create` / `glab mr create`. Find
  that session later with `claude --from-pr 1234`.
- **Docs**: "find functions without JSDoc in the auth module" → generate → review
- **Images**: drag-drop, `Ctrl+V` paste, or give a path. Great for screenshots of errors, UI mockups → CSS, diagrams →
  schema changes
- **@-references**: `@src/utils/auth.js` includes a file's full content instantly; `@src/components` lists a directory;
  `@github:repos/owner/repo/issues` pulls MCP resource data
- **Resume work**: `claude --continue` (most recent session in this dir), `claude --resume` (picker), or `/resume`inside
  a session
- **Parallel work**: `claude --worktree feature-auth` in one terminal, a different worktree name in another — isolated
  checkouts, no edit collisions. Monitor many from one screen with **agent view** (`claude agents` / background
  sessions).
- **Plan before editing**: `claude --permission-mode plan` or `Shift+Tab` to plan mode — Claude researches and proposes
  without touching files until you approve
- **Delegate research to a subagent**: "use a subagent to investigate how our auth system handles token refresh" — keeps
  your main context clean since only the summary comes back
- **Pipe into scripts**: `git log --oneline -20 | claude -p "summarize these commits"` — full Unix philosophy support,
  use in CI/pre-commit hooks

### Scheduling recurring tasks — pick the right one

| Option                      | Runs where                          | Best for                                                                                                          |
|-----------------------------|-------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| **Routines**                | Cloud (even when your laptop's off) | PR reviews, dependency audits, anything that should run unattended; can trigger on API calls or GitHub events too |
| **Desktop scheduled tasks** | Your machine via Desktop app        | Needs local files/tools/uncommitted changes                                                                       |
| **GitHub Actions**          | Your CI                             | Repo-event-tied or cron-in-workflow-config tasks                                                                  |
| **`/loop`**                 | Current CLI session only            | Quick polling; dies when the session ends                                                                         |

---

[Next: Permissions, Hooks, MCP & Subagents →](PermissionsAndExtensions.md)
