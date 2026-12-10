---
title: Contributing
description: How to send ideas and bug reports for NiteFx, and how to build it from source and run its tests.
---

# Contributing

> [!IMPORTANT]
> We do not accept pull requests, for NiteFx or for this documentation. Instead, we welcome bug reports and ideas: new features, improvements to existing ones, and fixes to the docs, written as a description or as a prompt. Send them as a [GitHub issue](https://github.com/nite-net/nite/issues). See [Ideas and bug reports](#ideas-and-bug-reports).

<p class="lead">NiteFx is developed on GitHub at <a href="https://github.com/nite-net/nite">nite-net/nite</a>. The rest of this page covers what a good report looks like, and how to build NiteFx from source to try an idea or reproduce a bug.</p>

## Ideas and bug reports

Everything goes through [issues](https://github.com/nite-net/nite/issues), including changes to this documentation.

- **A bug report:** include `nite version`, the command or request that fails, and the output with `--verbose` (or `Nite` logging at `Debug`). A small project that shows the problem helps most.
- **A new feature or an improvement:** say what you are trying to do and what gets in the way, before how you would solve it. A comment on an existing issue counts too, and is how the [roadmap](roadmap.md) gets reordered.
- **A prompt:** if you have worked out a change with a coding agent, the prompt that describes it is welcome in place of a patch. Say what it should change and how you would check that it worked.

## Building from source

You need the .NET 11 SDK, which builds and tests the `nite` tool for both .NET 10 and .NET 11 (install the .NET 10 runtime too, to run the .NET 10 tests). The .NET 10 SDK also works: it builds and tests the .NET 10 version only. No other tools.

```bash
git clone https://github.com/nite-net/nite
cd nite
dotnet build
```

The repository:

```text
src/Nite/            the library: dev server, esbuild client, npm client, CSS pipeline, build, tag helpers
src/Nite.Cli/        the `nite` command-line tool
src/Nite.Templates/  the dotnet new templates, which `nite init` also writes
build/Nite.targets   MSBuild integration, packed into the Nite package
samples/Nite.Spa     a React SPA with a minimal API
samples/Nite.Sample  Razor Pages with React islands
tests/Nite.Tests     unit and integration tests
```

Run the CLI from source with `dotnet run --project src/Nite.Cli -- <command>`, and point a test project at your checkout with `nite init my-app --nite-source <path-to-nite>` (see [Getting started](getting-started.md#install-nitefx)).

## Tests

```bash
dotnet test                                          # everything; integration tests need network
dotnet test --filter "Category!=Integration"         # offline
```

Integration tests run a real esbuild process and install real packages (PostCSS, Less, Sass, Tailwind) from npm into temporary folders. They download once per machine and use the cache afterwards.

## Templates

The project templates are ordinary files in `src/Nite.Templates/content/spa` and `content/islands`. `dotnet new` reads them through each folder's `.template.config/template.json`; the CLI embeds the same files and fills the placeholders itself for `nite init`. The placeholders are `NiteApp` (the project file name), `NITE_TITLE`, `NITE_NAMESPACE`, `NITE_PORT` and `NITE_VERSION`. `TemplateTests` fails if a file uses a placeholder that template.json has no symbol for, if the CLI is missing one of the folder's files, or if `nite init` would leave a placeholder unfilled.

To try the template pack locally:

```bash
dotnet pack src/Nite.Templates -o /tmp/nite-templates
dotnet new install /tmp/nite-templates/Nite.Templates.<version>.nupkg
dotnet new nite-spa -o /tmp/try-it
```

## Continuous integration and releases

[`.github/workflows/ci.yml`](https://github.com/nite-net/nite/blob/main/.github/workflows/ci.yml) builds and tests every push and pull request, including the integration tests, and packs `Nite`, `Nite.Cli` and `Nite.Templates`. CI packages are prereleases of the next patch after the newest release tag (`0.6.1-ci.<run number>` after `v0.6.0`) and are kept as the run's `packages` artifact, so you can try a pull request's build without packing it yourself.

The release tag is the version; nothing in the repository holds it. (`Directory.Build.props` says `0.0.0-dev`, which only local builds use. `nite init` from a local build needs `--nite-source`, since no package of that version exists.) To release:

1. Move the changelog's "Unreleased" section under the new version's heading.
2. Push the tag: `git tag v0.6.0 && git push origin v0.6.0`. Prereleases work too: `v0.6.0-beta.1`.

The tag's build packs that version and pushes the three packages to nuget.org with [trusted publishing](https://learn.microsoft.com/nuget/nuget-org/trusted-publishing): the job trades a GitHub OIDC token for an API key that lasts an hour, so no long-lived key is stored anywhere. It runs in the `nuget` environment, where you can require an approval before publishing.

Publishing needs two things set up once:

- A trusted publishing policy on nuget.org (**Account settings > Trusted Publishing**), created by the account that owns the `Nite`, `Nite.Cli` and `Nite.Templates` packages: repository owner `nite-net`, repository `nite`, workflow file `ci.yml`, environment `nuget`.
- A `NUGET_USER` secret in the NiteFx repository holding that account's nuget.org profile name (not its email address).

Re-running a release that half-failed is safe: packages already on nuget.org are skipped. A tag that is not a version (`v1`, `vnext`) fails the build before anything is packed.

## This documentation

The site is built with [DocFX](https://dotnet.github.io/docfx/) from [nite-net/nite-net.github.io](https://github.com/nite-net/nite-net.github.io). To report a mistake or a gap, open an [issue](https://github.com/nite-net/nite/issues). To preview the site locally:

```bash
git clone https://github.com/nite-net/nite-net.github.io
cd nite-net.github.io
./build.sh serve           # builds the API reference from a nite checkout, then serves the site
```

Pages are Markdown with [DocFX extensions](https://dotnet.github.io/docfx/docs/markdown.html) (alerts such as `> [!NOTE]`, tabs, cross-references to API types with `<xref:Nite.NiteOptions>`). The API reference is generated from the XML documentation comments in the NiteFx source, so a mistake there is a NiteFx issue like any other.

## License

NiteFx is licensed under the [Apache License 2.0](https://github.com/nite-net/nite/blob/main/LICENSE). By sending an idea, a prompt or a report, you agree that NiteFx may use it under that license.
