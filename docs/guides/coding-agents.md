---
title: Coding agents
description: Set up Claude Code, Codex, Cursor and other coding agents with a NiteFx skill that matches your installed version, and check it in CI.
---

# Coding agents

<p class="lead">NiteFx looks like Vite but is not Vite, and it is newer than most models' training data. <code>nite agents</code> gives a coding agent a short skill that says how a NiteFx app works, and the skill always matches the NiteFx version you have installed.</p>

New projects get this by default: `nite init` runs `nite agents init` for Claude Code. Add it to an existing project, or to other agents, with the commands below.

## What gets written

```bash
nite agents init
```

| Path | What it is |
|---|---|
| `.agents/skills/nitefx/SKILL.md` | The skill: commands, rules and where to read more. The canonical copy. |
| `.agents/skills/nitefx/references/` | Longer notes the skill points to: hosting and path bases, testing, and known issues with workarounds. |
| `AGENTS.md` | A short NiteFx block between `<!-- nite:begin -->` and `<!-- nite:end -->` markers that points at the skill. The file is created if it is missing. |
| `.claude/skills` | For `claude`: a link to `.agents/skills`. Only this folder is linked, never the whole `.claude` folder, which holds per-agent and per-user settings. |
| `CLAUDE.md` | For `claude`: a file that contains `@AGENTS.md`, which Claude Code imports, so `AGENTS.md` is the single source of truth. Not written if you already have one. |

The skill covers **using** NiteFx in an app, not contributing to NiteFx itself.

`nite agents init` never overwrites your own content. It only replaces the marked block in `AGENTS.md` and the files under `.agents/skills/nitefx`. Do not edit those; put your own notes elsewhere in `AGENTS.md`. Run `nite agents init --dry-run` to see what it would do first.

## Choosing agents

```bash
nite agents init --agents claude,codex,cursor
```

`claude` is the default. Codex, Cursor, Copilot and Gemini read `AGENTS.md`, so they need nothing beyond the block, which tells them where the skill is.

On Windows without symlink rights, or if you prefer plain files, use `--copy`: the skill is copied into `.claude/skills/nitefx` instead of linked. If `.claude/skills` is already a real folder, NiteFx adds a `nitefx` copy inside it and leaves your other skills alone.

## After upgrading NiteFx

```bash
nite update-self
nite agents update
```

`update` rewrites the skill and the `AGENTS.md` block for the installed version. Commit the result with the upgrade.

To catch a forgotten update in CI, run the check. It exits with code 1 when anything is missing or from another version:

```bash
nite agents check
```

## Upgrading with an agent

`nite prompt upgrade` prints instructions for moving a project from an older NiteFx to the installed one, including the changes in each release in between that can affect an app. Pipe it into your agent:

```bash
nite prompt upgrade --from 0.11.0 | claude -p
```

Read the diff afterwards: the agent applies the steps, you review them.

## See also

- [`nite agents` and `nite prompt` in the CLI reference](../reference/cli.md#nite-agents)
- [Getting started](../getting-started.md#for-the-impatient), for a prompt that sets up a whole app
