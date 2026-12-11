---
title: Troubleshooting
description: Common problems with NiteFx and how to fix them.
---

# Troubleshooting

<p class="lead">Symptoms, their usual causes, and the fix. Run CLI commands with <code>--verbose</code> for debug output; in the app, raise the <code>Nite</code> log category to <code>Debug</code> in <code>appsettings.Development.json</code>.</p>

```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Nite": "Debug"
    }
  }
}
```

Warnings with a code, such as NITE1002, have their own page in the [log message reference](reference/diagnostics/index.md).

## Known issues

Problems that come from tools NiteFx runs on top of, and that NiteFx cannot fix itself.

### `nite watch` exits with "Unexpected true - file HotReloadMSBuildWorkspace.cs" after you add a file to `wwwroot`

While `nite watch` (which runs `dotnet watch`) is running, adding a new file under `wwwroot/` stops the app, and `dotnet watch` exits with an error like this:

```text
dotnet watch ⌚ File added: ./wwwroot/favicon.ico
dotnet watch ❌ An unexpected error occurred: System.InvalidOperationException: Unexpected true - file HotReloadMSBuildWorkspace.cs line 158
   at Microsoft.CodeAnalysis.ExternalAccess.HotReload.Api.HotReloadMSBuildWorkspace.UpdateFileContentAsync(...)
```

This is a bug in `dotnet watch`, not in NiteFx. It is tracked as [dotnet/roslyn#84062](https://github.com/dotnet/roslyn/issues/84062) and was reported on SDK 10.0.300 with a plain `dotnet new webapp`. A fix is proposed in [dotnet/roslyn#84063](https://github.com/dotnet/roslyn/pull/84063); check those pages for the SDK release that ships it. Editing or deleting files in `wwwroot`, and adding files outside it, are not affected. It does not reproduce on every SDK build (it did not on 10.0.116).

Until your SDK has the fix:

- Stop `nite watch` before adding files to `wwwroot`, then start it again. Or add the files first and start the watcher afterwards.
- If you add static files often, exclude `wwwroot` from the files `dotnet watch` tracks. This avoids the crash, but changes to those files are then no longer picked up while watching, so restart after editing them. In the project file:

  ```xml
  <ItemGroup>
    <Content Update="wwwroot/**" Watch="false" />
  </ItemGroup>
  ```

  The exclusion is untested against the affected SDK. If the crash still happens, remove it and use the first option.

### `nite watch` reports "error ENC0003: Updating 'attribute' requires restarting the application" in `AssemblyInfo.cs`

While `nite watch` is running, `dotnet watch` reports an error against the generated assembly info file, even though you did not edit it:

```text
ScreenRec.Server.AssemblyInfo.cs(16,12): error ENC0003: Updating 'attribute' requires restarting the application.
```

NiteFx does not generate or change assembly attributes, so this is not caused by NiteFx. The .NET SDK writes `obj/<Configuration>/<framework>/<Project>.AssemblyInfo.cs` on every build. Hot reload compares it with the previous build, and an assembly attribute that changed between two builds cannot be applied to a running app. The usual culprit is `AssemblyInformationalVersion`, which the SDK suffixes with the current git commit hash (`1.0.0+<hash>`). After you commit, the hash changes, the next rebuild writes a different attribute value, and hot reload reports ENC0003. A timestamp in an `AssemblyMetadata` attribute causes the same thing. This is a long-standing hot reload limitation, discussed in [dotnet/sdk#36666](https://github.com/dotnet/sdk/issues/36666).

Stopping `nite watch` and starting it again clears the error, because a fresh start rebuilds the app from scratch. To stop it coming back after each commit, keep the commit hash out of the version in the project file:

```xml
<PropertyGroup>
  <IncludeSourceRevisionInInformationalVersion>false</IncludeSourceRevisionInInformationalVersion>
</PropertyGroup>
```

If you want the hash in release builds, limit the setting to Debug with `Condition="'$(Configuration)' == 'Debug'"`. If the error persists, find the attribute on the line the error names (line 16 in the example) in the generated file. If it comes from a value that changes on every build, such as a build timestamp, make it constant while developing. As a last resort, set `GenerateAssemblyInformationalVersionAttribute` to `false` in Debug.

## Installing and starting

### "Package 'x' is not installed. Add it to dependencies in nite.json."

Code imports a package that is not in `node_modules`. Run `nite add x`. If it is in `nite.json` already, run `nite install` and check the output for errors.

### The first start is slow, or fails without network

The first run downloads esbuild and your packages. Later runs use the cache (`~/.cache/nite`) and the lockfile. Behind a proxy or without registry access, see [Private registries](guides/private-registries.md) and [Offline machines](reference/environment-variables.md#offline-and-air-gapped-machines).

### "'name@range' is not supported. Nite installs registry versions and ranges only."

A dependency uses `git:`, `file:`, `workspace:`, a URL or an `npm:` alias. Publish the package to a registry, or vendor its code into the client folder.

### A package fails at runtime with errors about a missing binary or `.node` file

It needs an install script or a native addon, which NiteFx does not run. NiteFx warns about packages with install scripts when it resolves them ([Install scripts](guides/packages.md#install-scripts)); run `nite update <package>` to see the message again. Look for a pure-JavaScript alternative, or a browser build of the package.

### "This nite is not running as a dotnet tool"

`nite update-self` only works for an installed tool. Running from a source checkout, pull and rebuild instead.

## Development

### Edits do not show up

- Check the file is under the client root (`Client/` by default). Files elsewhere are not watched, except Razor views for Tailwind.
- Check the page actually loads the module. Edits to files nothing imports do nothing, by design.
- Check the browser console for `[nite]` messages (they log at the `debug` level, so enable verbose logs) and for WebSocket errors.

### Every component edit reloads the page

Fast Refresh needs React as a dependency, `jsxImportSource` set to `react` and `fastRefresh` not `false`. If those are right, the edited module probably exports something besides components, so it is not a refresh boundary; move the non-component exports to another file. See [How Fast Refresh decides](guides/hot-reload.md#how-fast-refresh-decides).

### "Rendered more hooks than during the previous render" after an edit

A custom hook changed the order of the hooks it calls, which hook signatures do not see. Save again or reload.

### Adding an endpoint in Program.cs does nothing

`dotnet watch` treated the edit as one that "might not have any effect until the application is restarted" (ENC0118) and waited for Ctrl+R. `nite watch` restarts automatically; with plain `dotnet watch`, set `DOTNET_WATCH_RESTART_ON_RUDE_EDIT=1`. See [Hot reload](guides/hot-reload.md#changes-that-need-a-restart).

### The page reloads after every C# change

Plain `dotnet watch` injects a reload script. Use `nite watch`, or set `DOTNET_WATCH_SUPPRESS_BROWSER_REFRESH=1` in the environment (it is ignored in `launchSettings.json`).

### A Tailwind class has no effect

- Make sure the class name appears in full somewhere in the project, not assembled from pieces (`` `text-${color}-600` `` is never found).
- Check the file is not in a folder your `.gitignore` lists, or add `@source "<folder>"`.
- Tailwind 3 is not supported; check `nite list` shows `tailwindcss` 4.

### "Nite supports Tailwind CSS 4; this project has 3.x"

Upgrade with `npx @tailwindcss/upgrade` and the [upgrade guide](https://tailwindcss.com/docs/upgrade-guide).

### A PostCSS plugin fails with "Cannot find module" or a native addon error

The plugin needs a Node built-in NiteFx does not provide, or native code. Check the plugin's issue tracker for a browser-compatible build, or remove it. Run with `Nite` logging at `Debug` to see the full error.

### "Sass stylesheets need the sass-embedded (or sass) package"

Install it: `nite add -D sass-embedded`. NiteFx uses its version to download the matching native compiler.

### An island does not mount

- `<nite-head />` must be in the layout's `<head>`.
- `@addTagHelper *, Nite` must be in `_ViewImports.cshtml`; without it, `<island>` is rendered as an unknown HTML tag.
- The `name` is the path under the islands folder without extension, and is case-sensitive on Linux.
- Check the console for `[nite] island <name> failed`.

## Production

### "wwwroot/_nite/manifest.json was not found"

The app runs in production mode without a build. Publish with `-c Release` (which runs `nite build`), or run `nite build`. Check `NiteBuildEnabled` is not `false`, and that `ASPNETCORE_ENVIRONMENT` is what you expect.

### "Island 'x' is not in the Nite build" or "Module 'x' is not in the Nite build"

The build output is older than the code. Rebuild. For `<nite-module>`, add the module to `entries` in `nite.json`.

### Publish fails with "nite: command not found"

The build runs `nite build` with the `nite` tool on the `PATH`. Install the tool on the build machine, or set `NiteCommand` (for example to `dotnet tool run nite`). See [MSBuild properties](reference/msbuild.md).

### Assets 404 when the app runs under a path base

NiteFx takes the path base from `Request.PathBase`, so it must be set before `UseNite()`: call `app.UsePathBase("/shop")` first, or, behind a proxy that strips the prefix, forward it with `X-Forwarded-Prefix` and `UseForwardedHeaders`. A build from NiteFx 0.11 or earlier has the site root baked in; rebuild with 0.12 or later. Code that writes `/_nite/` or other root-relative URLs itself needs `import.meta.env.BASE_URL` in front. See [Hosting under a path base](reference/aspnet.md#hosting-under-a-path-base).

## Still stuck?

Open an issue on [GitHub](https://github.com/nite-net/nite/issues) with `nite version`, the command or request that fails, and the output with `--verbose` (or `Nite` logging at `Debug`).
