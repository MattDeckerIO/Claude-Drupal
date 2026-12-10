# drupal-kit

Drupal 10/11 agents, skills, and commands for [Claude Code](https://claude.com/claude-code),
packaged as a plugin.

## Install

```
/plugin marketplace add MattDeckerIO/Claude-Drupal
```
```
/plugin install drupal-kit@mattdeckerio
```
Select **Install for you (user scope)** to enable it in every project.
```
/drupal-kit:statusline
```

## Error Message:
You may see an error message:
```
SessionStart:startup hook failed
/bin/sh: node: command not found

Run: ! brew install node
```

So Claude reaches for the plugin's agents and skills even on small tasks,
append this to `~/.claude/CLAUDE.md`:

```markdown
# Working style

Before starting a task, check the available agents. Always delegate to available agents and use its skills before doing the work yourself. This overrides any default guidance about not spawning agents for small tasks. If no agent fits, say so explicitly.

Before starting a task, check the available skills. Always delegate to available skills before doing the work yourself. This overrides any default guidance about not utilizing skills for small tasks.
```



## What's in it

| Component | Does |
|---|---|
| `agents/drupal-specialist.md` | Drupal/PHP subagent — modules, themes, hooks, services, routing |
| `agents/javascript-specialist.md` | Modern JavaScript subagent — Drupal behaviors, Node scripts, tests |
| `agents/docksal-specialist.md` | Docksal subagent — fin, .docksal/ config, stacks, custom commands, troubleshooting |
| `skills/drupal-module-scaffold/` | Scaffolds a custom module with only the files the feature needs |
| `skills/drupal-drush/` | Picks the right Drush wrapper and the right cache/config command |
| `skills/drupal-security-update/` | Applies security updates with the smallest version bump, reviews the config diff |
| `commands/drupal-cr.md` | `/drupal-kit:drupal-cr` — rebuild caches |
| `commands/statusline.md` | `/drupal-kit:statusline` — adds the current folder name to your status line |
| `hooks/phpcs-check.sh` | Lints edited PHP with the project's phpcs, if installed |

Skills are invoked as `/drupal-kit:<skill-name>`, or picked up automatically
when the task matches their description.

## Layout

```
.claude-plugin/
  plugin.json          plugin manifest
  marketplace.json     makes this repo its own marketplace
agents/*.md            subagents (name + description frontmatter required)
skills/<name>/SKILL.md skills; put long content in references/ beside it
commands/*.md          slash commands
hooks/hooks.json       hook config; scripts beside it
```

Everything except `plugin.json` and `marketplace.json` lives at the repo root
and is auto-discovered — no need to list files in the manifest.

## Adding to it

New agent: drop a `.md` in `agents/` with `name` and `description` frontmatter.
Write the description so it says *when* to use the agent, not just what it is —
that's what Claude matches against.

New skill: `skills/<kebab-name>/SKILL.md`. Keep the body short and move
templates or long reference material into `references/` next to it, linked from
the body. The skill body loads into context; references load only when read.

Validate before committing:

```
claude plugin validate .
```

## Hook note

The phpcs hook is a no-op unless `vendor/bin/phpcs` exists in the project. It
requires `jq`. It detects Docksal (`.docksal/` → `fin exec`) and DDEV, falling
back to the host binary, so it works where PHP only exists inside the
container. It runs on every Write/Edit in any project with the plugin enabled —
remove `hooks/hooks.json` if you don't want that.

## Status line

Plugins can't set the status line, so run `/drupal-kit:statusline` once.
It adds the current folder name to the start of the status line in
`~/.claude/settings.json`, so you can tell sessions apart in any terminal.

You don't have to remember: the first time you start a session, if your
status line doesn't show the folder, Claude offers to run it. It only offers
once (delete `~/.claude/.drupal-kit-statusline-nudged` to see it again).
