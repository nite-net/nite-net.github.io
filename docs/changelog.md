---
title: Changelog
description: Notable changes in each version of NiteFx.
---

# Changelog

<p class="lead">Notable changes, newest first. Before 1.0, NiteFx does not follow semantic versioning strictly: a patch release may add a feature that breaks nothing within its minor version. A change that would break the API bumps the minor version instead, and its release notes carry a warning. From 1.0 on, NiteFx follows semantic versioning strictly.</p>

## Unreleased

### Added

- **A moon phase starter page.** `nite init` and the `dotnet new` templates now start as a page that shows tonight's moon, instead of a click counter. The server works out the phase (`Moon.cs`, `GET /api/moon?date=yyyy-mm-dd`) and React draws it over a photograph of the moon, shaded by the phase, with a slider for the days around today. In the islands template, `Index.cshtml` works out today's moon on the server and passes it to the island as its props. The page follows the system's light or dark theme with `light-dark()` colors and a `color-scheme` meta tag, so there is no script and no flash. The photo is CC0 by Stephen Rahn, and the page credits it. ([Getting started](getting-started.md#create-an-app))

- **`nite init --empty-app`.** Skips the starter page: `Client/App.tsx` returns an empty fragment (the islands home page is blank), and `Program.cs` has no demo endpoint. The stylesheet and `AGENTS.md` lose the parts that describe the page. Not available with `--from`. ([`nite init`](reference/cli.md#nite-init))

### Changed

- **The tutorial builds Moonwatch**, the moon phase page, in place of the todo app. It starts from `nite init --empty-app`. ([Tutorial](tutorial.md))

- **`nite init --from` no longer adds a demo endpoint.** An imported project gets a `Program.cs` without `/api/hello`; the hint after the import still says where your API goes.

## 0.12.1

### Added

- **`nite agents init`, `update` and `check`.** Sets a repo up for coding agents. `nite agents init` writes a NiteFx skill to `.agents/skills/nitefx/` that always matches the installed version, a marked block in `AGENTS.md` that leaves the rest of the file alone, and, for Claude Code, a `.claude/skills` link and a `CLAUDE.md` that imports `AGENTS.md`. Choose agents with `--agents claude,codex,cursor,copilot,gemini`, copy instead of link with `--copy`, and preview with `--dry-run`. `nite agents update` rewrites everything for the installed version, and `nite agents check` exits 1 when anything is missing or stale, so CI can run it. ([Coding agents](guides/coding-agents.md))

- **`nite prompt upgrade --from <version>`** prints upgrade instructions for your project, ready to pipe into an agent, for example `nite prompt upgrade --from 0.10.0 | claude -p`. ([Upgrading with an agent](guides/coding-agents.md#upgrading-with-an-agent))

- **A prompt for the impatient.** The top of Getting started has a prompt with a Copy button. Paste it into an AI chat or coding agent and it installs NiteFx, creates an app and starts it. ([Getting started](getting-started.md#for-the-impatient))

- **Known issues.** Troubleshooting has a Known issues section, and the agent skill carries the same list. ([Known issues](troubleshooting.md#known-issues))

- **A path base sample.** `samples/Nite.PathBase` runs two NiteFx apps behind one reverse proxy, at `/shop` and `/admin`.

### Changed

- **`nite init` sets up coding agents.** It now runs `nite agents init` for Claude Code. Pass `--no-agents` to skip it. The project templates already include an `AGENTS.md`, so the NiteFx block is added to it.

## 0.12.0

### Added

- **Hosting under a path base.** One build now works at the site root and under any path base: a subfolder such as `/shop`, an IIS virtual application, or a reverse proxy that forwards a prefix. Production bundles no longer have `/_nite/` baked in: lazy chunks and `url()`s in stylesheets are relative to the file that loads them, and images and fonts imported from code resolve from the script's own location, as in Vite. Root-relative `src` and `href` links in HTML entries, such as `/favicon.ico`, get the path base too. Set the path base with `UsePathBase`, IIS or `X-Forwarded-Prefix`; there is nothing to configure in `nite.json`. ([Hosting under a path base](reference/aspnet.md#hosting-under-a-path-base))

- **`import.meta.env.BASE_URL` is the path base** (`"/shop/"`), found at run time, so an app that passes it to React Router's `basename` works under a subfolder unchanged. Create React App's `process.env.PUBLIC_URL` follows it too (`"/shop"`). ([Built-in values](guides/environment.md#built-in-values))

### Changed

- **Every built file is renamed once.** All scripts and stylesheets now sit at the top of `wwwroot/_nite/` (the `chunks/` folder is gone, and an entry such as `admin/app.ts` builds to `admin-app-[hash].js`). Browsers download every bundle again after the upgrade, once. Nothing changes for apps that run `nite build` on publish, which is how the templates work.

### Fixed

- **`url()` in stylesheets in development.** Images and fonts referenced from CSS pointed at `/_nite/_nite/src/…` and failed to load in development, at the site root as well as under a path base.

## 0.11.0

### Added

- **Experimental: React's own Fast Refresh transform.** `"experimental": { "fastRefresh": true }` in `nite.json` replaces the dev server's pattern-based component detection with a port of `react-refresh/babel`, run on esbuild's output with the JavaScript parser NiteFx already ships. It finds components the way React's transform does, so custom higher-order components keep their state, and it signs custom hooks too, in `.ts` and `.js` files as well as `.tsx`: a custom hook that changes its hooks remounts the components using it, where the page used to reload with errors. Changing a `useState` initial value now remounts, as in Vite, and `// @refresh reset` is honored. In our bench of 17 edit scenarios it gets all 17 right, against 12 for the current engine and 15 for Vite 8 with `@vitejs/plugin-react` 6, at the same speed and memory. Off by default while it is experimental. ([Experimental settings](reference/nite-json.md#experimentalfastrefresh))

- **`changeDelay`.** How long, in milliseconds, the dev server waits after a source file changes before compiling it, so a save written in several steps compiles once. The default stays 60. Editors that save in one write work well much lower, and 15 halves the median time from save to screen. ([changeDelay](reference/nite-json.md#changedelay))

### Fixed

- **A save no longer occasionally reloads the page.** Editors save by emptying a file and then writing it. When the machine was busy and the gap between the two was longer than the change delay, the dev server compiled the empty file, its importers failed to link ("does not provide an export named 'default'"), and the page reloaded. A file that reads as empty is now given up to 100 ms to be written, as Vite does.

## 0.10.0

### Added

- **A minimum release age for packages.** `"minimumReleaseAge": "3d"` in `nite.json` makes `nite add`, `nite update` and any install that resolves pass over versions published less than three days ago, which avoids most malicious releases, since those are usually removed within days. Tags follow it (`nite add react` saves the newest version old enough), versions already locked stay, and `minimumReleaseAgeExclude` lists packages or `@scope/*` it does not apply to. ([A minimum release age](guides/packages.md#a-minimum-release-age))

- **Packages with native parts install.** Optional dependencies are now resolved for every platform into `nite.lock.json` and installed where their `os`, `cpu` and `libc` fit, so packages that ship their binaries that way (Vite, Rolldown, Rollup, Lightning CSS, esbuild's npm package) work, Vitest among them. The lockfile stays the same on every machine. An existing lockfile is re-resolved once, keeping its versions. ([Platform-specific packages](guides/packages.md#platform-specific-packages))

- **`nite test`.** Runs the client's tests with Vitest, from a configuration NiteFx writes from `nite.json` on every run: path aliases, `import.meta.env` (in `test` mode), `nite:config` with values from `test.config`, and the JSX import source carry over, and a `vitest.config.ts` of your own is merged over it. `--watch`, `--ui`, `--coverage` and file filters work as in Vitest; coverage reports go to `.nite/coverage`. Tests need Node.js; the app still never does. ([Testing](guides/testing.md))

- **Imported projects keep their tests.** `nite import` keeps a project's test packages (Vitest, Testing Library, jsdom and the like) and its `vitest.config`, and moves Jest tests, Create React App's among them, to Vitest: it adds Vitest and jsdom, turns on `globals`, runs `setupTests` first, and maps `jest.fn()` and friends to `vi`. What cannot move (`jest.mock` hoisting, a Jest configuration, snapshot format) gets a warning. ([Importing a Vite or CRA project](guides/importing.md#what-it-does))

- **The Vitest UI and coverage report inside your app.** While `nite test --ui` runs, the dev server shows its UI at `/_nite/vitest/`, on the app's own address; Vitest's token still guards it, and only the local machine and the app's own pages are let through. The last coverage report is at `/_nite/coverage/`. ([The Vitest UI in your app](guides/testing.md#the-vitest-ui-in-your-app))

### Changed

- Package documents are requested gzip-compressed, so resolving downloads less.

### Fixed

- **Stopping the app no longer waits 30 seconds when a browser tab is open.** The dev server's hot-update socket (`/_nite/ws`) kept its request running through shutdown, so the host sat out the whole `HostOptions.ShutdownTimeout` before exiting. That made Ctrl+C and `dotnet watch` restarts slow, and .NET Aspire's Restart and Rebuild fail with "timed out waiting for process to stop". The socket now closes with status 1001 ("going away") as soon as the app starts stopping, and the page reconnects and reloads once the app is back as before. If you shortened `ShutdownTimeout` to work around this, you can remove that setting. ([The dev client](reference/browser-runtime.md#the-dev-client))

## 0.9.1

### Fixed

- **Decorators compile the same in development and production.** The dev server compiled modules without the tsconfig, and `nite build` used it only when it declared path aliases, so `experimentalDecorators` and `useDefineForClassFields` (which Lit components need) could apply in one and not the other. Both now use the client's tsconfig, including `extends` and the app config of Vite's `references` layout. If your tsconfig turns these options on, development builds now honor them. ([Decorators and class fields](guides/typescript.md#decorators-and-class-fields))
- **The `nite` tool runs on .NET 11.** It ships builds for .NET 10 and .NET 11, so it installs and starts on a machine that has only one of them, and it rolls forward to later major versions. ([Requirements](getting-started.md#requirements))
- **Two `nite` commands no longer race to download esbuild.** The esbuild package cache is locked across processes, and a folder that already holds the binary is never deleted, so commands (or test runs for two frameworks) started at the same time no longer extract over each other.
- **A tsconfig value of the wrong type no longer throws.** NiteFx treats it as unset.

### Added

- **New projects on .NET 11.** `nite init -f net11.0` and `dotnet new nite-spa -f net11.0` (and `nite-islands`) create a project that targets .NET 11. `nite init` picks the newest framework your SDK can build, so on a .NET 11 SDK it targets .NET 11 without the option; `dotnet new` defaults to `net10.0`. ([nite init](reference/cli.md#nite-init))

## 0.9.0

### Changed

- **Hashed build output is cached as immutable.** In production, `UseNite()` sends bundles, chunks and assets (everything with a content hash in its name) with `Cache-Control: public, max-age=31536000, immutable`, so repeat visits load them without a single request, where each file used to cost a `304`. `manifest.json` and HTML pages still revalidate. Nothing to change in your app. ([Caching and CDNs](guides/deployment.md#caching-and-cdns))

## 0.8.2

### Changed

- **Nite is now NiteFx**, short for Nite Framework, and the docs moved to [nitefx.dev](https://nitefx.dev). Old links to `nite-net.github.io` redirect. Nothing in your project changes: the packages, the `Nite` namespace and the `nite` command keep their names.

### Added

- **Nite.Diagnostics: log messages as Markdown.** A new, separate package for any .NET project: each log message is a Markdown file whose front matter a source generator compiles into a structured `ILogger` method (backed by `LoggerMessage.Define`, with the message's code as the event name), and whose body documents it. Mistakes in a file are build errors at that file and line. ([Log messages as Markdown](guides/log-messages.md))
- **Codes for NiteFx's warnings.** Three warnings now have a code, an event ID and a page: NITE1001 (a module missing from `entries`), NITE1002 (nothing to build) and NITE1003 (a peer dependency version mismatch). Their text is unchanged. ([Log messages](reference/diagnostics/index.md))
- **Privacy policy.** The [Privacy policy](privacy.md) lists the only network connections NiteFx makes. It collects no information.

## 0.8.1

### Added

- **`AGENTS.md` in new projects.** `nite init` and the `dotnet new` templates write an `AGENTS.md` for AI coding agents: the commands, the project layout, and the Vite and npm habits that do not apply. ([Working with an AI coding agent](getting-started.md#working-with-an-ai-coding-agent))
- **Docs for agents.** The site publishes [`llms.txt`](https://nitefx.dev/llms.txt), [`llms-full.txt`](https://nitefx.dev/llms-full.txt) and a Markdown copy of every page.

## 0.8.0

### Added

- **Several single-page apps in one app.** `MapNiteSpa(page, path: "/login")` serves a page under its own path (and its client-side routes), next to a catch-all app; each is an endpoint with its own authorization. ([More than one page](guides/single-page-apps.md#more-than-one-page))
- **Content Security Policy nonces.** `NiteOptions.CspNonce` gives NiteFx the request's nonce, which it puts on the import map, client config and module scripts it writes, and in development on the dev client, CSS imported from modules and the error overlay. A strict policy without `'unsafe-inline'` then works in both. `NiteHead.ToHtml(nonce)` does the same for hand-written layouts. ([Content Security Policy](reference/aspnet.md#content-security-policy))
- **Identity sample.** `samples/Nite.Identity`: ASP.NET Core Identity with EF Core and SQLite, two seeded users, a public login app and a protected main app that receives the user's claims through client config. It follows the backend-for-frontend pattern: server-side sessions behind an HttpOnly `__Host-` cookie, antiforgery tokens, a strict nonce-based CSP, rate-limited sign-in with lockout, and a refusal to run outside Development with the published demo passwords.

### Changed

- Pages carrying client config are sent `Cache-Control: private, no-store` instead of `private, no-cache`, so the browser does not keep a signed-in user's page.

## 0.7.0

### Added

- **Client config.** `NiteOptions.ClientConfig` (or `ClientConfigAsync`) hands values from the running server to client code as each page is served: `import { config } from "nite:config"`. Unlike `NITE_PUBLIC_` variables, which are inlined at compile time, they can differ per environment and per request, so one build runs everywhere. `nite init` and the templates add `Client/nite-env.d.ts` to type them. ([Values from the running server](guides/environment.md#values-from-the-running-server))
- **Application Insights guide.** Browser telemetry with the Application Insights SDK: per-environment connection strings through client config, loading the SDK lazily, and one transaction from page load through API calls. The Aspire sample does all of it. ([Application Insights in the browser](guides/application-insights.md))
- **Telemetry.** OpenTelemetry traces and metrics through an `ActivitySource` and a `Meter` named `Nite` (`NiteTelemetry.SourceName`, `NiteTelemetry.MeterName`): dev server startup, per-request compiles, each stylesheet tool, hot updates, pre-bundling, package installs and production builds. No OpenTelemetry dependency. ([Telemetry, health checks and Aspire](guides/observability.md))
- **Health check.** `AddHealthChecks().AddNite()` reports a dev server that is still starting or failed to, and a production app missing its build output.
- **Aspire guide and sample.** Running a NiteFx app under Aspire: wiring, hot reload, passing service URLs to client code, and deploying. `samples/Nite.Aspire` has a NiteFx React app and an API service under one AppHost.
- Requests under `/_nite` are named after their route in traces (`GET /_nite/src/{**path}`) instead of a bare `GET`.

### Changed

- The dev server starts its work once the host has started, so OpenTelemetry sees the startup trace.

## 0.6.0

### Added

- **`dotnet new` templates.** The `Nite.Templates` package adds `nite-spa` and `nite-islands` to `dotnet new` and to the new-project dialogs of Visual Studio and Rider. They are the same files `nite init` writes. ([Getting started](getting-started.md#with-dotnet-new))

### Changed

- **Releases take their version from the tag.** Pushing `v0.6.0` publishes 0.6.0; there is no version to bump in `Directory.Build.props` first. CI builds are prereleases of the next patch after the newest tag. ([Contributing](contributing.md#continuous-integration-and-releases))

## 0.5.0

### Added

- **Install script warnings.** Packages the registry marks with `hasInstallScript` are reported when they are resolved, with specific messages for well-known ones (`core-js`, `esbuild`, `node-sass`, native addons such as `bcrypt`). ([Install scripts](guides/packages.md#install-scripts))
- **Continuous integration and NuGet releases.** A GitHub Actions workflow builds, tests and packs `Nite` and `Nite.Cli` on every push, and publishes them to nuget.org with trusted publishing (no stored API key) when a `v*` tag matching `Version` in `Directory.Build.props` is pushed. ([Contributing](contributing.md#continuous-integration-and-releases))

## 0.4.0

### Added

- `nite watch --no-auto-restart`.

### Changed

- `nite watch` sets `DOTNET_WATCH_RESTART_ON_RUDE_EDIT=1`, so edits that need a restart (such as a new endpoint in `Program.cs`'s top-level code) restart the app instead of being applied as a no-op that waits for Ctrl+R.
- Production builds add Vite's default browser targets when `target` names only a language version, so CSS nesting and other new syntax are lowered.

## 0.3.0

### Added

- **Stylesheets.** Sass (the native Dart Sass compiler, over its embedded protocol), Less, Tailwind CSS 4 and the project's PostCSS config, in development and production, in the same order as Vite. CSS modules (`*.module.css`, `.module.scss`, `.module.less`) with `composes` and named exports. Package stylesheets imported from code (`import "@mantine/core/styles.css"`), and `url()` assets served in place during development. Hot updates follow everything a stylesheet depends on: imports, Sass partials, the PostCSS config, and new Tailwind classes in any project file, Razor views included. [Mantine](guides/mantine.md) works out of the box. ([Stylesheets](guides/stylesheets.md))
- **esbuild plugins in .NET.** The esbuild client implements esbuild's plugin protocol (`onResolve`, `onLoad`), so builds can call back into C#.
- **Importing projects.** `nite init --from` imports Vite and Create React App projects managed by npm, Yarn (classic and Berry), pnpm or Bun, keeping the versions their lockfiles pin, and reports what it could not bring along. Stylesheet tooling and `additionalData` are carried over. ([Importing](guides/importing.md))
- **Per-user directories and settings.** Configuration and caches follow the XDG Base Directory spec (`~/.config/nite`, `~/.cache/nite`). Layered settings from `NITE_REGISTRY`, `nite.json`, project and user `.npmrc`, and a user config edited with `nite config`. ([Settings](reference/settings.md))
- **Private registries.** Per-scope registries and `.npmrc` credentials (`_authToken`, `_auth`, `username`/`_password`, with `${VAR}` expansion), sent only to their own host. Registry metadata is cached and revalidated with ETags.
- `nite cache dir|clean|verify` and `nite config list|get|set|unset|path`.

### Fixed

- Version ranges whose alternatives include a dist-tag (`>=3.0.0 || >=4.0.0 || insiders`) no longer fail to install.

## 0.2.0

### Added

- **A new `nite` CLI** built on Spectre.Console: `init` (with `spa` and `islands` templates), `install` (`add`, `i`), `remove` (`rm`, `delete`, `uninstall`), `list` (`ls`), `update` (`up`, with `--check` and `--latest`), `build`, `watch`, `version` and `update-self`.
- `nite watch` runs `dotnet watch` with its browser refresh turned off, so single-page apps keep their state on C# changes; `--browser-refresh` keeps it for Razor Pages.
- The project logo and icon, used for the NuGet packages.

### Changed

- Licensed under the Apache License 2.0.

## 0.1.0

The first version.

- A development server inside ASP.NET Core (`UseNite`): TypeScript and JSX compiled on request by a long-lived esbuild service, bare imports through an import map to pre-bundled dependencies, and hot updates over a WebSocket.
- React Fast Refresh without Babel, driven by a module graph.
- C# hot reload forwarded to the page as a `nite:server-update` event.
- Single-page apps with `index.html` as an entry and `MapNiteSpa` for client-side routing.
- React islands in Razor Pages and MVC: `<island>`, `<nite-head>` and `<nite-module>`, with `load`, `idle`, `visible` and `media` loading strategies.
- An npm client in C#: semver resolution, hoisting, `nite.lock.json`, integrity checks.
- Production builds into `wwwroot/_nite` (minified, code-split, content-hashed), run automatically by `dotnet publish`.
- Environment variables from `.env` files with a public prefix, and tsconfig path aliases.
