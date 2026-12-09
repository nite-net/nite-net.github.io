---
title: Plan for remaining pre-1.0 features
description: How NiteFx 0.11 will add hosting under a path base, Vite import suffixes and SVG components, assets from object storage, and Subresource Integrity, and what comes after it on the way to 1.0.
---

# Plan for remaining pre-1.0 features

<p class="lead">November 28, 2026. Three features planned for 0.9 did not ship: Subresource Integrity, <code>?raw</code> and <code>?url</code> imports, and hosting under a path base. All three now ship in 0.11, together with a fourth that makes one of them worth having: serving assets from object storage. This post is the plan, including the parts we have not settled yet.</p>

> [!NOTE]
> Update, December 9, 2026: 0.11 shipped Fast Refresh work instead, so the four features below move to 0.12, and `nite audit` and `overrides` to 0.13. The [roadmap](../docs/roadmap.md) has the current order.

## The remaining work

```mermaid
flowchart TB
    subgraph R1["0.11: deploy anywhere, import more apps"]
        direction LR
        A1["Hosting under<br>a path base"] --> A2["?raw, ?url, ?inline<br>and SVG components"]
        A2 --> A3["assetBase and<br>nite assets push"]
        A3 --> A4["Subresource<br>Integrity"]
    end
    subgraph R2["0.12: vulnerable packages"]
        direction LR
        B1["nite audit"] ~~~ B2["overrides"]
    end
    subgraph R3["1.0: one set of types"]
        direction LR
        C1["Typed client<br>from OpenAPI"] ~~~ C2["Zod validation and<br>typed ProblemDetails"] ~~~ C3["Stable<br>public API"]
    end
    subgraph R4["After 1.0"]
        direction LR
        D1["staticAssets for<br>static site hosts"] ~~~ D2["Node-free test runner<br>(experiment)"]
        D2 ~~~ D3["Request hooks on<br>the typed client"] ~~~ D4["Build and asset<br>pipeline plugins"]
    end
    R1 --> R2 --> R3 --> R4
```

Inside 0.11 the order matters. Path base changes the layout and URLs of the build output, `?url` reuses the asset URL mechanism path base needs, `assetBase` decides the final URLs, and integrity hashes are computed over the final files and keyed by those URLs. Built in that order, nothing gets redone. The [roadmap](../docs/roadmap.md) has the plans for 0.12 and 1.0.

| Feature | Why it matters |
| --- | --- |
| Hosting under a path base | IIS virtual applications and reverse proxies that serve an app from a subfolder are common, and lazy chunks and `url()` assets break there today. |
| `?raw`, `?url`, `?inline` and SVG components | `nite import` already warns about all of them; they are the most common reason an imported Vite or Create React App project needs hand edits. |
| `assetBase` and `nite assets push` | Serving bundles from Amazon S3, Azure Blob Storage or Cloudflare R2 takes traffic off the app. |
| Subresource Integrity | With assets on another origin, the hash in the page is what stops a tampered bundle from running. |

### A note on upgrading

This was first planned as 0.10.1, but a release with new features gets a new minor version, so it is 0.11.0, and `nite audit` and `overrides` move to 0.12. Two changes are visible on upgrade. Every built file is renamed once by the new output layout, so browsers download every bundle again the first time. And the build manifest moves to version 2. Neither breaks an app that runs `nite build` when it publishes, which is how the templates work.

## Hosting under a path base

The production bundle will no longer assume it is served from the site root, so one build runs at `/`, `/shop` or an IIS virtual application without rebuilding.

Today `nite build` passes esbuild `--public-path=/_nite`, which esbuild prefixes onto lazy chunk imports, CSS `url()`s and the URLs of assets imported from JavaScript alike. HTML is already fine: `MapNiteSpa` and the tag helpers add the request's path base.

We checked what esbuild 0.25 writes without a public path. Lazy imports become `import("./chunks/lazy-U24JH6BC.js")` and CSS becomes `url("./assets/logo-YOVI65JH.svg")`. Both resolve against the file that contains them, so they are right under any base with no help at run time. The one thing that breaks is an asset imported from JavaScript: `import logo from "./logo.svg"` gives `"./assets/logo-YOVI65JH.svg"`, relative to the output folder, but an `img` element resolves it against the page.

### Design

1. Drop `--public-path`, so chunk imports and CSS `url()`s become relative.
2. Write every JavaScript file at the top of `/_nite/` rather than in `islands/` and `chunks/` folders. Every module is then one level from `assets/`, so one expression is right everywhere. The manifest already maps entries to files, so nothing outside the build depends on the folder layout.
3. Assets imported from JavaScript go through a small esbuild plugin that exports `new URL(url, import.meta.url).href` instead of the bare string. CSS keeps the plain file loader, since its relative `url()`s are already right.
4. Make `import.meta.env.BASE_URL` real. It is always `"/"` today, which is wrong for any imported Vite app that passes it to React Router's `basename`. The base is only known per request, so the build defines it as a global that the head tag helper and `MapNiteSpa` write into the page, with the CSP nonce.
5. Test development under a path base too. The dev server already builds relative URLs and honors the path base in redirects, but nothing tests it yet, so we are not claiming it works until something does.

There will be no build-time `base` setting in `nite.json` as in Vite. A base chosen per request covers every case it would, and one build per deployment is not what ASP.NET Core developers expect.

### Risks

- **A one-time cache refresh.** Every file name changes once.
- **Workers.** `new URL("./worker.ts", import.meta.url)` is unaffected, and workers stay unsupported in production builds, as [Limits](../docs/limits.md) describes.
- **Code that hard-codes `/_nite/`** has to use the tag helpers or the manifest instead. We expect this to be rare.

## `?raw`, `?url` and `?inline` imports, and SVG components

These work with Vite's meaning, in development, in `nite build` and in `nite test`:

| Import | Gives |
| --- | --- |
| `./notes.md?raw` | The file's contents as a string |
| `./photo.png?url` | The file's URL |
| `./icon.png?inline` | A `data:` URL |
| `./logo.svg?react` | A component, as with vite-plugin-svgr 4 and later |
| `{ ReactComponent } from "./logo.svg"` | A component, with the URL still the default export, as in Create React App |

`?worker` and `import.meta.glob` stay out. Each needs a second bundling pass or a search of the file system at build time, which is a different feature.

### Design

- **Build.** One esbuild plugin recognizes the suffixes, resolves the file without them, and loads it with the matching esbuild loader: `text` for `?raw`, `dataurl` for `?inline`, the path base asset plugin for `?url`, and JSX for SVG components. Plain `.svg` imports go through the same plugin so they can carry the `ReactComponent` export. It is always there, not only in imported projects; esbuild drops it when nothing uses it.
- **Development.** The dev server keeps the suffix as a query, finds the file without it, and answers with the matching module. Editing a file imported with `?raw` hot-updates the module that imports it.
- **SVG to JSX.** NiteFx converts SVG to JSX itself, in C#, rather than running svgr, which needs Babel. It drops the XML declaration, doctype and comments, maps attributes to their JSX names (`class` to `className`, `stroke-width` to `strokeWidth`, `style` strings to objects), passes the component's props to the root `svg`, and compiles with your `jsxImportSource`, so Preact works too. There is no SVGO step: optimizing SVGs is out of scope, and the output is minified anyway.
- **Types.** `nite-env.d.ts` in the templates and from `nite import` declares the new module shapes.
- **`nite test`.** Vitest handles `?raw`, `?url` and `?inline` already. The configuration NiteFx writes adds the SVG component transform, so tests see what the app sees.
- **`nite import`.** No more warnings for the suffixes or svgr, and `vite-plugin-svgr` is no longer carried over. `?worker` and `import.meta.glob` still warn.
- **`?url` always gives a file.** Vite inlines small assets as `data:` URLs; NiteFx will not, because a file is predictable and works with a strict Content Security Policy.

### Risks

- **SVG edge cases**: `style` elements, `foreignObject`, namespaced attributes and entities. The converter will be tested against real icon sets (Heroicons, Feather, Material). For a file it cannot convert, it falls back to inserting the inner markup as is, with a warning.
- **Combined queries.** Vite accepts combinations such as `?url&no-inline`. NiteFx accepts one known suffix and stops with a clear message for anything else, rather than half-supporting it.
- **Large `?raw` files** become part of the bundle, as in Vite.

## Serving assets from object storage

`assetBase` lets production pages load everything under `/_nite/` from Amazon S3, Azure Blob Storage or Cloudflare R2, usually behind that provider's CDN. The HTML, `manifest.json` and your API stay on the app.

### Design

- **A setting read at run time**, `NiteOptions.AssetBase` or `Nite:AssetBase` in configuration, so the same build runs with or without it. It is the full prefix the files live under, such as `https://assets.example.com/shop`; the path base is never added for you. Development ignores it.
- **Nothing changes in the build.** With path base's relative output, chunk imports, CSS `url()`s and asset URLs follow whatever origin served the entry, and the manifest is the same.
- **Every URL NiteFx writes** (the head tag helper, islands, modules and `MapNiteSpa` pages) starts with the asset base.
- **`crossorigin="anonymous"`** goes on stylesheet and module preload links, always, since it is harmless on the same origin.
- **A failed `import()` reloads the page once**, in the island loader and through a small helper for single-page app routers. It covers a lazy chunk that is missing after a deploy.
- **The asset origin is available to your Content Security Policy**, which must allow it in `script-src`, `style-src`, `font-src` and `img-src`.

### `nite assets push`

The app never sees requests to the bucket, so its caching headers do not apply there. Buckets store `Content-Type` and `Cache-Control` per file, set when the file is uploaded, and a module script with the wrong content type is refused by the browser. `nite assets push` uploads `wwwroot/_nite` with both set correctly every time:

- the right content type for each file, and `Cache-Control: public, max-age=31536000, immutable` for every hashed file;
- no `manifest.json` or HTML pages, which stay with the app;
- nothing deleted, so a tab still showing the previous version finds its chunks. Content hashes make keeping old files safe, and a lifecycle rule on the bucket can expire them after a month.

It uses each provider's standard credentials: AWS profiles and environment variables, Azure's `DefaultAzureCredential`, and R2 through its S3-compatible API. Run it before the app goes live, so the new HTML never points at files that are not uploaded yet. The docs will include a GitHub Actions example: publish, push the assets, then deploy the app.

CORS is set once, on the bucket, and the docs will show how for each provider. Module scripts and fonts fail without it.

### When you do not need it

A CDN in front of your whole site, such as Cloudflare's proxy or Azure Front Door, already caches NiteFx's hashed files for a year, on the same origin, with no setting at all. Start there; `assetBase` is for when the files should not go through the app's origin at all.

## Subresource Integrity

`nite build` will hash every JavaScript and CSS file, and every tag NiteFx writes will carry an `integrity` attribute, so the browser refuses a file that does not match. It will be on by default from 0.11, and we will look at that default again before 1.0.

To be candid about the threat model: when bundles come from the app's own origin, integrity checks protect against very little, because whatever can rewrite a bundle on the way can usually rewrite the page that holds its hash. They matter once assets come from another origin, which is why `assetBase` ships first.

### Design

1. **Hashes in the manifest.** After esbuild writes the output, NiteFx computes `sha384` of each file on disk and records it in the manifest.
2. **Attributes on every tag**: module scripts, module preload links and stylesheet links, from the tag helpers, `MapNiteSpa` and built HTML pages.
3. **Lazy chunks and islands.** An `integrity` attribute covers only its own tag's request. Lazy chunks and islands are loaded by `import()`, which only an import map's `integrity` section can cover. Production pages get an import map with only that section, written per request with the path base or asset base and the CSP nonce. Browsers without import map integrity ignore it and keep the protection from the attributes.
4. **An opt-out**, `"integrity": false` in `nite.json`, for hosting behind a proxy that rewrites scripts.

### Risks

- **Page size.** The import map lists every JavaScript file, about 100 bytes each, so an app with 200 chunks adds about 20 KB to each page before compression. We will measure it on the largest sample.
- **Browser support.** Chromium has supported import map integrity since version 127; we will confirm Firefox and Safari support before writing the docs.
- **A second import map.** An app that writes its own import map in production now has two, which older browsers do not support.
- **Anything that changes files after the build** breaks the page, loudly. That is the point, but the error should lead to the opt-out quickly.

## After 1.0

These wait until after 1.0:

- **`staticAssets`**, for static site hosts such as Azure Static Web Apps, Cloudflare Pages, AWS Amplify and Firebase Hosting. They replace the whole site on every deploy and set headers in their own configuration files, so `nite build` would write `staticwebapp.config.json`, `_headers`, `firebase.json` headers or Amplify's custom headers, and keep the previous build's chunks available. The reload on a failed `import()` in 0.11 softens the problem in the meantime.
- **A test runner without Node**, an experiment: tests compiled by NiteFx and run in a real browser, reported through `dotnet test`. The [roadmap](../docs/roadmap.md#after-10-experiments) describes it. Vitest stays supported either way.
- **Request hooks on the typed client**, for auth headers, retries, logging and handling ProblemDetails errors in one place. 1.0's client will leave room for them.
- **Plugins for the build and asset pipeline**, written in C# so NiteFx stays free of Node: asset transforms (file in, file out) and HTML transforms (rewriting the HTML NiteFx serves), starting with image optimization.

## Decisions so far

- All four features ship in 0.11, in the order above. `nite audit` and `overrides` move to 0.12.
- `assetBase` targets S3, Azure Blob Storage and R2. Static site hosts come after 1.0, as `staticAssets`.
- Subresource Integrity is on by default when it ships, and the default is reviewed before 1.0.
- The `ReactComponent` export is always there for SVG imports.
- `nite assets push` ships with `assetBase`.

Tell us what we got wrong: open or comment on an [issue](https://github.com/nite-net/nite/issues).
