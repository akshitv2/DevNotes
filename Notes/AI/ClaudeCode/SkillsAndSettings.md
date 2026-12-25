---
icon: settings
---

# Claude Code: Skills, Plugins, Settings & Cost

## 10. Skills — reusable instructions & procedures

A **skill** is a `SKILL.md` file (YAML frontmatter + markdown instructions) that Claude loads **on demand**, not into
every session's baseline context — the opposite tradeoff from CLAUDE.md. Custom slash commands (`.claude/commands/*.md`)
have been merged into skills; a command file still works, but a skill folder additionally supports supporting files and
finer invocation control.

<callout type="tip" title="Rule of thumb">
if you keep pasting the same instructions/checklist into chat, or a CLAUDE.md section has grown into
a multi-step *procedure* rather than a fact — that's a skill, not a CLAUDE.md entry.
</callout>

### Minimal skill

```text
mkdir -p ~/.claude/skills/summarize-changes
```
```yaml
# ~/.claude/skills/summarize-changes/SKILL.md
---
description: Summarizes uncommitted changes and flags anything risky. Use when the user asks what changed or wants a commit message.
---
## Current changes
!`git diff HEAD`

  ## Instructions
Summarize the changes above in 2-3 bullets, then list risks.
```
The `` !`command` `` syntax **runs the shell command first** and inlines its live output — this is "dynamic context
injection."

### Where skills live

| Location             | Scope                                                                |
|----------------------|----------------------------------------------------------------------|
| `~/.claude/skills/`  | Personal, all your projects                                          |
| `.claude/skills/`    | Project (commit it)                                                  |
| Plugin's `skills/`   | Wherever the plugin is enabled, namespaced `/plugin-name:skill-name` |
| Managed settings dir | Org-wide                                                             |

### Controlling who can invoke a skill

| Frontmatter                      | You can run it | Claude can run it | Use for                                                                                                                   |
|----------------------------------|----------------|-------------------|---------------------------------------------------------------------------------------------------------------------------|
| (default)                        | Yes            | Yes               | Most skills                                                                                                               |
| `disable-model-invocation: true` | Yes            | No                | Side-effecting actions: `/deploy`, `/commit`, `/send-slack-message` — you don't want Claude deciding to deploy on its own |
| `user-invocable: false`          | No             | Yes               | Background knowledge Claude should just *know*, not a runnable command                                                    |

### Real Problem: "My skill never triggers automatically"

Almost always the `description` field is too vague. Write it as the literal phrases a user would say ("Use when the user
asks what changed, wants a commit message, or asks to review their diff"), not an abstract capability label. Test by
typing one of those phrases verbatim. Also: skill files are discovered at **session start** — a brand-new skill
directory needs a restart (existing skills in an existing directory hot-reload).

### Real Problem: "Skill triggers on the wrong requests / too often"

Narrow the description; or force manual-only with `disable-model-invocation: true`.

### Real Problem: "Skill descriptions keep getting truncated / my skills feel less reliable as I add more"

The full skill listing (names + descriptions) is loaded into context on every turn, budgeted at ~1% of the model's
context window. Once you have many skills, Claude Code shortens/drops descriptions starting with your **least-used**
skills. Run `/skill-doctor` to see the cost and usage of every skill and turn off ones you don't need (
`skillOverrides: {"name": "off"}`).

### Real Problem: "Skill worked, then silently stopped influencing behavior mid-session"

Content isn't gone — Claude is probably just choosing a different approach. Skill content is not re-read on later turns;
strengthen the description/instructions, or enforce deterministically with a **hook** instead. After heavy `/compact`,
older invoked skills can be fully dropped from a shared re-attachment budget — re-invoke the skill if you notice this.

### Run a skill in an isolated subagent

`context: fork` + `agent: Explore` runs the skill's instructions as a background subagent task — good for research-style
skills where you don't want the exploration clogging your main context.

---

## 11. Plugins

Plugins bundle skills, subagents, hooks, and MCP servers into one shareable install. Add a marketplace, then install:

```text
/plugin marketplace add anthropics/claude-plugins-official
/plugin install skill-creator@claude-plugins-official
```
Plugin components load with a namespace prefix (`/my-plugin:skill-name`, `my-plugin:code-reviewer` subagent) so they
never collide with your own. Manage installed plugins and marketplaces from `/plugin`.

**Real Problem: "Installed a plugin but its skill/agent isn't showing up"** — run `/reload-plugins` (or
`/reload-plugins --force` if it warns your next message would re-read the conversation).

---

## 12. Settings — files, precedence, and the array-merge gotcha

Claude Code reads settings from JSON files at several **scopes**:

| Scope          | File                                              | Committed?           | Affects                                                                    |
|----------------|---------------------------------------------------|----------------------|----------------------------------------------------------------------------|
| Managed        | `managed-settings.json` / MDM / claude.ai console | N/A                  | Everyone in the org — can't be overridden (with a few security exceptions) |
| User           | `~/.claude/settings.json`                         | No                   | You, every project                                                         |
| Shared project | `.claude/settings.json`                           | **Yes**              | Everyone who clones the repo                                               |
| Project local  | `.claude/settings.local.json`                     | No (auto-gitignored) | Just you, this project                                                     |

**Precedence (highest wins): Managed → command line (`--settings`) → project local → shared project → user.**

### The #1 real-world gotcha: list keys **merge**, they don't override

`permissions.allow`, `permissions.deny`, etc. defined in multiple files are **combined**, not replaced by the
higher-precedence file. This is why teams get confused: adding `Bash(ls:*)` to your personal `deny` list in
`~/.claude/settings.json` and also to `allow` in `.claude/settings.local.json` does **not** make the local file win —
deny rules combine with allow rules from every scope, and (per the permission rule combination logic) the most
restrictive answer generally applies across an ask/deny vs allow conflict. **Don't assume "closer/more local file always
wins" for permission rules the way it does for plain scalar settings like `model`.**

### Real Problem: "I set a value and it's being ignored"

Checklist, in order:

1. Run `/status` → check **Setting sources** — did the file even load?
2. Is a **higher-precedence** file/flag/env var setting the same key? (`ANTHROPIC_MODEL` env var beats the `model`
   setting from *any* file, for example.)
3. Is this one of the few keys that simply **can't** be set from project/local scope? (e.g.
   `permissions.defaultMode: "auto"` or `"bypassPermissions"` only take effect from user or managed settings — not
   project files.)
4. Is the settings file itself broken? (Strict JSON — no comments, no trailing commas. A syntax error triggers a "
   Settings Error" dialog at startup; run `claude doctor` for details.)
5. For a **committed team key** that a teammate says isn't applying: some keys never apply from a shared repo file at
   all (see the settings reference "Scope" column), and `permissions.allow` / `additionalDirectories` / most `env`values
   only apply after that teammate **trusts the folder**.

### Real Problem: "I picked 'Yes, and don't ask again' but I still get prompted for that command"

That choice writes an `allow` rule to your **local** file — and an `allow` rule there does not outrank an **ask** rule
from a project or managed file. Ask/deny rules from higher scopes still win.

---

## 13. Sandboxing & Security

### The permission system (baseline)

Claude Code asks before file writes, shell commands (beyond a built-in read-only allowlist like `ls`/`cat`/
`git status`), and network access — see Part 2 for permission modes. Writes are, by default, confined to the directory
you started Claude Code in and its subdirectories; reads can go wider but the *first* out-of-scope read prompts you.

### The Bash Sandbox (OS-level, not just prompts)

On **macOS, Linux, and WSL2** (not native Windows — run inside WSL2 there), Claude Code can run Bash commands inside an
OS-enforced sandbox instead of just asking permission each time:

- **Filesystem isolation**: read access to your whole machine (minus denied paths), write access confined to the working
  directory and subdirectories you configure
- **Network isolation**: only domains you allow are reachable; everything else is blocked at the OS level, even if
  Claude tries
- Both matter together — network isolation alone still lets a compromised agent backdoor local files for later access;
  filesystem isolation alone still lets it exfiltrate secrets over the network.
- Enable with `/sandbox` (interactive) or `sandbox.enabled: true` in settings.
- Sandbox writes are still denied to Claude Code's own config/code files even *inside* the writable directory — this
  stops a sandboxed command from granting itself more permissions by editing settings/hooks.

### Real Problem: "Sandboxed command failed even though I approved it"

If the target path is outside the sandbox boundary, approving the *command* doesn't override the *sandbox* — they're two
separate layers. Claude Code will then offer to disable the sandbox and re-run; declining keeps you protected (this is
usually the right call unless you specifically intended the out-of-scope write).

### Protected & critical paths (recap from Part 2)

Even in `acceptEdits`/`auto` mode, writes to `.git`, `.claude`, shell rc files, etc. always prompt, and `rm -rf` against
the filesystem root/home dir/working-directory-parents is never silently approved by an allow rule or hook — this is a
hard circuit breaker independent of your settings.

### Isolation beyond the Bash sandbox

For untrusted/high-autonomy work, layer on stronger isolation: dev containers, a custom container, or a full VM — see "
Sandbox environments" in the docs. `bypassPermissions` mode should **only** ever be used inside one of these, never on
your bare host.

---

## 14. Managing Context & Cost

Claude Code bills by **API tokens** (unless you're on a flat subscription plan absorbing it). Real numbers from
Anthropic's enterprise deployment data: **~`13/developer/active-day, ~`150–250/developer/month** average, with 90% of
users under $30/active-day. The two most common cost blowouts: **long sessions never cleared**, and **leaving Opus as
the default model** for routine work.

### Where the tokens actually go

- **CLAUDE.md** loads in full, every session, every turn — a 5,000-token CLAUDE.md costs 5,000 tokens on message 1 *and*
  message 200. This is the single highest-leverage thing to trim (target <200 lines).
- The **conversation itself** re-sends on every turn (mitigated ~90% by prompt caching, but caching only discounts
  repeated tokens — it doesn't shrink what's being processed).
- **MCP servers** — every connected server's tool descriptions load into context whether you use them that session or
  not.
- **Skill listing** — names+descriptions of all your skills load every turn (see Part 3 §10).
- **Subagents** each get their own separate context window and separate cost.

### Concrete levers, roughly in order of impact

1. **`/clear` between unrelated tasks** — wipes accumulated context back to just CLAUDE.md. Do this every time you
   switch to something genuinely unrelated; don't carry a finished task's context into a new one.
2. **`/compact`** instead of `/clear` when the *old* context is still relevant to the next task — summarizes instead of
   wiping.
3. **Match the model to the task** — Sonnet handles the large majority of routine coding at a fraction of Opus's cost;
   reserve Opus for genuinely hard multi-file/architecture/security work.
4. **Keep CLAUDE.md lean and stable** — trim to what Claude can't infer from the codebase itself, and avoid editing it
   mid-session (invalidates the prompt cache, which is otherwise a ~90% discount on repeated tokens).
5. **Delegate high-volume/verbose work to subagents** — test runs, log analysis, big greps — so only the summary
   re-enters your main (billed-on-every-turn) context.
6. **Disconnect unused MCP servers.**
7. **Turn off unused skills** (`/skill-doctor`, `skillOverrides`).
8. **Check where it's going**: `/usage` for cost/attribution (on paid plans, breaks spend down by
   skill/subagent/plugin/MCP server), `/context` for a live breakdown of what's occupying the context window right now.

### Real Problem: "Usage climbed a lot partway through a long session, seemingly for no reason"

This is usually **context accumulation**, not a harder question — every prior turn gets re-sent as part of the
conversation on each new request. Long sessions also suffer "context rot": older instructions lose weight as more
content piles on top, which is a quality problem as much as a cost one. Fix: clear/compact proactively rather than
letting one session run for hours across unrelated subtasks.

---

[← Previous](PermissionsAndExtensions.md) · [Next: Automation & Troubleshooting →](AutomationAndTroubleshooting.md)
