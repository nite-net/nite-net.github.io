---
title: Command-line interface
description: Every NiteFx command, its arguments, options and aliases.
---

# Command-line interface

<p class="lead">The <code>nite</code> tool creates projects, manages packages, builds for production and runs the dev loop. Run <code>nite --help</code>, or <code>nite &lt;command&gt; --help</code>, for the same information in your terminal.</p>

| Command | Aliases | Summary |
|---|---|---|
| [`nite init`](#nite-init) | | Create a project, or import an existing one |
| [`nite install`](#nite-install) | `add`, `i` | Install packages, or add new ones |
| [`nite remove`](#nite-remove) | `rm`, `delete`, `uninstall` | Remove packages |
| [`nite list`](#nite-list) | `ls` | Show installed packages |
| [`nite update`](#nite-update) | `up` | Check for and apply package updates |
| [`nite build`](#nite-build) | | Production build into `wwwroot/_nite` |
| [`nite watch`](#nite-watch) | | `dotnet watch` with NiteFx handling the browser |
| [`nite agents`](#nite-agents) | | Set up coding agents with a NiteFx skill |
| [`nite prompt`](#nite-prompt) | | Print a prompt for a coding agent |
| [`nite config`](#nite-config) | | Show or change settings |
| [`nite cache`](#nite-cache) | | Manage the download cache |
| [`nite version`](#nite-version) | `--version` | Show versions |
| [`nite update-self`](#nite-update-self) | | Update the tool |

## Common options

Commands that work on a project (`install`, `remove`, `list`, `update`, `build`, `watch`) take:

| Option | Meaning |
|---|---|
| `-C`, `--dir <DIRECTORY>` | The project folder (the one with `nite.json`). Defaults to the current folder. |
| `--verbose` | Show debug output. |

Exit codes: `0` on success, `1` on an error, `130` when interrupted with Ctrl+C.

---

## nite init

Create a project, then install its packages.

```text
nite init [DIRECTORY] [OPTIONS]
```

`DIRECTORY` defaults to the current folder. It must be empty (files such as `.git` and `README.md` are fine) unless you pass `--force`, and must not already contain a project file.

| Option | Meaning |
|---|---|
| `-t`, `--template <TEMPLATE>` | `spa` (a React app with an API) or `islands` (Razor Pages with React islands). Defaults to the `init.template` setting, which defaults to `spa`. |
| `-n`, `--name <NAME>` | Project name. Defaults to the folder name. |
| `-f`, `--framework <FRAMEWORK>` | `net10.0` or `net11.0`. Defaults to the newest one the installed .NET SDK can build (`dotnet --version` in that folder, so a `global.json` counts). |
| `--empty-app` | Skip the starter page. In the `spa` template `Client/App.tsx` returns an empty fragment and `Program.cs` has no demo endpoint; in `islands` the home page is blank. The starter's own files (`Moon.cs`, the moon components and its photo) are not written. Not with `--from`. |
| `--from <PATH>` | Import an existing npm, Yarn, pnpm or Bun project (Vite or Create React App). The source is not changed. See [Importing](../guides/importing.md). |
| `--dry-run` | With `--from`: show what would be imported and write nothing. |
| `--force` | Create the project in a folder that already has files. Existing files are never overwritten. |
| `--no-install` | Skip installing packages. |
| `--no-agents` | Skip the coding-agent files (`.agents/skills`, `AGENTS.md`, `CLAUDE.md`). Run [`nite agents init`](#nite-agents) later to add them. |
| `--nite-source <PATH>` | Reference a NiteFx source checkout instead of the `Nite` NuGet package. |
| `--verbose` | Show debug output. |

```bash
nite init                              # SPA in the current folder
nite init my-app                       # SPA in ./my-app
nite init my-site --template islands   # Razor Pages with islands
nite init my-app --empty-app           # without the moon phase starter page
nite init my-app --from ../vite-app --dry-run
```

## nite install

Install the packages in `nite.json`, or add new ones. Aliases: `nite add`, `nite i`.

```text
nite install [PACKAGES] [OPTIONS]
```

| Argument / option | Meaning |
|---|---|
| `PACKAGES` | Packages to add: `react`, `react@^19`, `@types/react@latest`. Omit to install everything in `nite.json`. |
| `-D`, `--dev` | Add to `devDependencies`. |
| `-E`, `--exact` | Save the exact version instead of a `^` range. |

A bare name or a dist-tag is saved as `^<version>` (or the exact version with `-E`); a range is saved as written. Comments and formatting in `nite.json` are kept.

```bash
nite install
nite add react-router zod
nite add -D @types/node typescript
nite add -E lodash-es@4.17.21
```

## nite remove

Remove packages from `nite.json` and `node_modules`. Aliases: `nite rm`, `nite delete`, `nite uninstall`.

```text
nite remove <PACKAGES> [OPTIONS]
```

```bash
nite rm react-router
```

## nite list

Show installed packages: each direct dependency's range and installed version. Alias: `nite ls`.

```text
nite list [OPTIONS]
```

| Option | Meaning |
|---|---|
| `-a`, `--all` | Include transitive dependencies, with the package they are nested under when not hoisted. |

## nite update

Show current, wanted and latest versions, then update. Alias: `nite up`.

```text
nite update [PACKAGES] [OPTIONS]
```

| Argument / option | Meaning |
|---|---|
| `PACKAGES` | Only these packages. Omit to update everything. |
| `-c`, `--check` | Only report what is outdated; change nothing. |
| `-L`, `--latest` | Move ranges in `nite.json` to the latest versions, across major versions too. |

*Wanted* is the newest version the current range allows; *latest* is the registry's `latest` tag. Without `--latest`, ranges stay as they are and the lockfile moves to the wanted versions.

```bash
nite update --check
nite update
nite update react react-dom --latest
```

## nite build

The production build: installs packages, then builds every entry into `wwwroot/_nite` and prints a table of the outputs and their sizes. `dotnet publish -c Release` runs it for you.

```text
nite build [OPTIONS]
```

See [Production builds and deployment](../guides/deployment.md).

## nite test

Run the client's tests with Vitest, configured from `nite.json`. Installs packages first, writes `.nite/vitest.config.mjs`, then runs Vitest with Node.js, which tests need (the app never does).

```text
nite test [FILTERS] [OPTIONS] [-- VITEST_ARGUMENTS]
```

| Option | Meaning |
|---|---|
| `FILTERS` | Only test files whose path contains one of these. |
| `-w`, `--watch` | Keep running and re-run tests when files change. |
| `--ui` | Open the Vitest UI (implies `--watch`). While it runs, the app also serves it at `/_nite/vitest/`. Needs `@vitest/ui`. |
| `--coverage` | Collect coverage for this run, into `.nite/coverage`. |

Everything after `--` goes to Vitest. The exit code is Vitest's. See [Testing](../guides/testing.md).

```bash
nite test
nite test Counter --watch
nite test -- --reporter verbose
```

## nite watch

Run `dotnet watch` with NiteFx handling the browser.

```text
nite watch [OPTIONS] [-- DOTNET_WATCH_ARGUMENTS]
```

| Option | Meaning |
|---|---|
| `--browser-refresh` | Keep `dotnet watch`'s own browser refresh, which reloads the page after every C# change. Useful for Razor Pages and MVC; off by default so single-page apps keep their state. |
| `--no-auto-restart` | Let `dotnet watch` ask (or wait for Ctrl+R) when an edit needs a restart, instead of restarting the app automatically. |

Everything after `--` goes to `dotnet watch`. The variables `nite watch` sets, and why, are on [Hot reload](../guides/hot-reload.md#variables-nite-watch-sets).

```bash
nite watch
nite watch --browser-refresh
nite watch -- --launch-profile https
```

## nite agents

Set up coding agents (Claude Code, Codex, Cursor and others) with a skill that describes how to use NiteFx. The skill is part of the `nite` tool, so it always matches the installed version. See [Coding agents](../guides/coding-agents.md) for what it writes and why.

```text
nite agents init [OPTIONS]
nite agents update [OPTIONS]
nite agents check [OPTIONS]
```

| Command | What it does |
|---|---|
| `nite agents init` | Write `.agents/skills/nitefx/`, a marked block in `AGENTS.md`, and a shim for each agent named. Safe to run again. |
| `nite agents update` | Rewrite the skill and the `AGENTS.md` block for the installed version. Run it after `nite update-self`. |
| `nite agents check` | Exit with code 1 if the skill or block is missing or from another version. For CI. |

| Option | Meaning |
|---|---|
| `--agents <LIST>` | Comma-separated: `claude`, `codex`, `cursor`, `copilot`, `gemini`. Defaults to `claude` for `init`, and to the agents already set up for `update` and `check`. |
| `--copy` | Copy the skill into `.claude/skills` instead of linking it. This is also the fallback when the link cannot be made, as on Windows without symlinks. |
| `--dry-run` | Show what would change and write nothing. |
| `-C`, `--dir <DIRECTORY>` | The project folder. Defaults to the current folder. |

```bash
nite agents init --dry-run
nite agents init --agents claude,codex
nite agents check          # in CI: fails when the skill is out of date
```

## nite prompt

Print a prompt for a coding agent to stdout, to pipe into the agent.

```text
nite prompt upgrade --from <VERSION>
```

`upgrade` prints instructions for moving a project from `VERSION` to the installed NiteFx version: the steps to run, then the changes from each release in between that can affect an app.

```bash
nite prompt upgrade --from 0.11.0 | claude -p
```

## nite config

Show or change settings. Credentials are never stored here; they stay in `.npmrc`. See [Settings and directories](settings.md).

| Command | Meaning |
|---|---|
| `nite config list` (`ls`) | Effective settings for the current folder. `--show-origin` shows where each value comes from; `-C <dir>` includes another project's `nite.json` and `.npmrc`. |
| `nite config get <KEY>` | Print one setting. |
| `nite config set <KEY> <VALUE>` | Set a value in the user config. |
| `nite config unset <KEY>` (`delete`) | Remove a value from the user config. |
| `nite config path` | Print the user config file's path. |

Keys: `registry`, `@scope:registry` and `init.template`. Registry values must be `http` or `https` URLs; `init.template` must be `spa` or `islands`.

```bash
nite config set @acme:registry https://npm.acme.dev/
nite config set init.template islands
nite config list --show-origin
```

## nite cache

Manage the per-user download cache: package tarballs, registry metadata, and the esbuild and Sass binaries.

| Command | Meaning |
|---|---|
| `nite cache dir` | Print the cache folder. |
| `nite cache clean` (`clear`) | Delete the cache, including folders older NiteFx versions left behind. Everything downloads again on next use. |
| `nite cache verify` | Re-check cached tarballs against their integrity hashes and remove corrupt ones. |

## nite version

Print the nite version, with the esbuild version it drives and the .NET runtime.

```text
$ nite version
nite 0.7.0 (1696a82fcaf5)
esbuild 0.28.2, .NET 10.0.13
```

## nite update-self

Update the `nite` tool with `dotnet tool update`, wherever it is installed: a local tool manifest (when one in the current folder or above lists `Nite.Cli`), the global tools folder, or a custom `--tool-path`.

| Option | Meaning |
|---|---|
| `--version <VERSION>` | Install a specific version. |
| `--prerelease` | Allow prerelease versions. |
