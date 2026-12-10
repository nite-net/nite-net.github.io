---
title: ASP.NET Core integration
description: AddNite, NiteOptions, UseNite, MapNiteSpa and INiteAssets, the parts of NiteFx your Program.cs uses.
---

# ASP.NET Core integration

<p class="lead">Three extension methods connect NiteFx to an app: <code>AddNite</code> registers services, <code>UseNite</code> mounts the dev server, and <code>MapNiteSpa</code> serves an HTML entry. All are in the <code>Nite</code> namespace.</p>

```csharp
using Nite;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddNite();

var app = builder.Build();
app.UseNite();
// ... endpoints, Razor Pages ...
app.MapStaticAssets();
app.MapNiteSpa();
app.Run();
```

## AddNite

```csharp
IServiceCollection AddNite(this IServiceCollection services, Action<NiteOptions>? configure = null)
```

Registers the dev server, the production asset reader and <xref:Nite.Assets.INiteAssets>, which resolves to whichever applies in the current mode. Required by `UseNite`, `MapNiteSpa` and the tag helpers. Calling it more than once is harmless.

### NiteOptions

| Property | Type | Default | Meaning |
|---|---|---|---|
| `Mode` | <xref:Nite.NiteMode> | `Auto` | `Auto`: the dev server in the Development environment, the build output everywhere else. `Development` or `Production` force one. |
| `ProjectDirectory` | `string?` | the content root | The folder holding `nite.json`, when it is not the content root. |
| `ClientConfig` | `Func<HttpContext, object?>?` | none | Values for client code, worked out per request and read with `import { config } from "nite:config"`. See [Values from the running server](../guides/environment.md#values-from-the-running-server). |
| `ClientConfigAsync` | `Func<HttpContext, Task<object?>>?` | none | The same, for an async callback. Set one or the other. |
| `CspNonce` | `Func<HttpContext, string?>?` | none | The request's Content Security Policy nonce, which NiteFx puts on every script and style it writes into a page. See [Content Security Policy](#content-security-policy). |

```csharp
builder.Services.AddNite(options =>
{
    options.Mode = NiteMode.Production;              // serve the build output while developing
    options.ProjectDirectory = Path.Combine(builder.Environment.ContentRootPath, "frontend");
});
```

## UseNite

```csharp
IApplicationBuilder UseNite(this IApplicationBuilder app)
```

In development, starts the dev server (package install, pre-bundling, file watching) in the background and mounts it at `/_nite`: compiled modules, dependencies, the browser runtime and the hot-update WebSocket. In production the build output is ordinary static files, served by `MapStaticAssets` or `UseStaticFiles`; `UseNite()` only sends the ones with a content hash in their name (bundles, chunks, assets and their source maps) with `Cache-Control: public, max-age=31536000, immutable`, including their compressed variants and `304` responses. `manifest.json` and HTML entries keep the static file server's caching.

Call it early: before `UseRouting`, `UseStaticFiles`, `MapStaticAssets` and anything else that could answer `/_nite/...`. It enables WebSockets for its own branch only. The URLs it serves are listed in [Dev server URLs](dev-server-urls.md).

## MapNiteSpa

```csharp
IEndpointConventionBuilder MapNiteSpa(this IEndpointRouteBuilder endpoints, string page = "index.html", string? apiPrefix = "/api", string? path = null)
```

Serves an HTML entry from the client root for `/` and, as a fallback, for any other `GET` or `HEAD` request to a path without a file extension that no other endpoint handled. Client-side routes survive a refresh, and real endpoints always win.

| Parameter | Meaning |
|---|---|
| `page` | The HTML entry, relative to the client root. |
| `apiPrefix` | Requests under this path never fall back: a mistyped API call gets a 404 instead of a page of HTML. `null` disables the check. |
| `path` | Serve the page only under this path: `"/login"` answers `/login` and `/login/…`. Map several apps this way, plus one without a path for everything else; the more specific path wins. See [More than one page](../guides/single-page-apps.md#more-than-one-page). |

In development the page is read from source on every request, with NiteFx's head (import map, dev client, Fast Refresh runtime) injected. In production it is the built copy from `wwwroot/_nite`. In both, the request's path base is added to its root-relative URLs (see [Hosting under a path base](#hosting-under-a-path-base)). When `NiteOptions.ClientConfig` is set, its values are added at the top of `<head>`. Pages are sent with `Cache-Control: no-cache`, or `private, no-store` when they carry client config, which may differ per user and should not outlive the visit in the browser's cache either.

It returns the fallback endpoint's convention builder, so endpoint conventions apply:

```csharp
app.MapNiteSpa().RequireAuthorization();       // the whole SPA behind login
```

## INiteAssets

<xref:Nite.Assets.INiteAssets> answers "what does this page need?" in the current mode. The tag helpers and `MapNiteSpa` are built on it; use it directly for custom endpoints or layouts.

| Member | Returns |
|---|---|
| `IsDevelopment` | Whether the dev server is active. |
| `GetHeadAsync(context)` | A <xref:Nite.Assets.NiteHead>: the import map, preloads and scripts for `<head>`. `ToHtml()` renders it. |
| `GetIslandAsync(name, context)` | A <xref:Nite.Assets.NiteAsset> for an island: its module URL, stylesheets and preloads. |
| `GetModuleAsync(source, context)` | The same for a module in the client root. |
| `GetHtmlAsync(page, context)` | An HTML entry as it should be served. |

Serve a second single-page app at its own path:

```csharp
app.MapGet("/admin/{**path}", async (HttpContext context, INiteAssets assets) =>
    Results.Content(await assets.GetHtmlAsync("admin.html", context), "text/html"));
```

Render NiteFx's head in a layout that is not a Razor view:

```csharp
var head = await assets.GetHeadAsync(context);
html.Append(head.ToHtml());
```

`ToHtml(nonce)` adds a Content Security Policy nonce to each script it writes; `<nite-head />` passes `NiteOptions.CspNonce` itself.

## Hosting under a path base

An app can be served from a subfolder: `https://example.com/shop/`, an IIS virtual application, or behind a reverse proxy that routes `/shop` to it. One build works at the site root and under any path base, with nothing to set in `nite.json` and no rebuild per deployment. NiteFx reads ASP.NET Core's `Request.PathBase`, so set it before `UseNite()`:

```csharp
var app = builder.Build();
app.UsePathBase("/shop");
app.UseNite();
app.UseRouting();
app.MapStaticAssets();
app.MapGet("/api/products", ...);
app.MapNiteSpa();
```

Call `UseRouting()` after `UsePathBase()`. A `WebApplication` otherwise runs routing at the start of the pipeline, before the path base is taken off, so `/shop/api/products` matches no endpoint and your API answers 404 while the pages still load.

- **IIS** sets the path base of a virtual application by itself; there is nothing to add.
- **A reverse proxy that strips the prefix** (it receives `/shop/cart` and forwards `/cart`) can send it in `X-Forwarded-Prefix`, which `UseForwardedHeaders` turns into the path base. Allow only your proxy to set it:

  ```csharp
  builder.Services.Configure<ForwardedHeadersOptions>(options =>
  {
      options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto | ForwardedHeaders.XForwardedPrefix;
      options.KnownProxies.Add(IPAddress.Parse("10.0.0.5"));
  });
  // ...
  app.UseForwardedHeaders();
  app.UseNite();
  app.UseRouting();
  ```

  Proxies that add an `X-Forwarded-Prefix` of their own may need it turned off first. YARP, for one, sends its own path base, which is empty, and so removes the header; see [`samples/Nite.PathBase`](https://github.com/nite-net/nite/tree/main/samples/Nite.PathBase) for a working configuration.
- **A proxy that keeps the prefix** (it forwards `/shop/cart` as is) needs `app.UsePathBase("/shop")`, as above.

What follows the path base:

- Script, stylesheet and preload tags from `MapNiteSpa` and the tag helpers, in development and production.
- Root-relative `src` and `href` links in an HTML entry: `<link rel="icon" href="/favicon.ico">` is served as `/shop/favicon.ico`. Links that already start with the path base are left alone.
- Everything inside the production bundles. Lazy chunks and `url()`s in stylesheets are relative to the file that loads them, and an image imported from code (`import logo from "./logo.svg"`) becomes an absolute URL resolved from the script's own location, as in Vite.
- `import.meta.env.BASE_URL`, which is the path base with a trailing slash (`"/shop/"`), and Create React App's `process.env.PUBLIC_URL` (`"/shop"`). Pass it to your router:

  ```tsx
  <BrowserRouter basename={import.meta.env.BASE_URL}>
  ```

[`samples/Nite.PathBase`](https://github.com/nite-net/nite/tree/main/samples/Nite.PathBase) runs two apps behind one reverse proxy, one each way, and [Two React apps on one host](../../blog/two-apps-one-host.md) walks through it.

Code that writes root-relative URLs itself, such as `fetch("/api/todos")`, is yours to prefix: ``fetch(`${import.meta.env.BASE_URL}api/todos`)``.

## Path base or MapNiteSpa?

Both put a React app under a path such as `/main/app`, but they answer different questions: does the prefix belong to the app, or to the host the app is mounted on?

**The prefix belongs to the app: use `MapNiteSpa(path: ...)`.** One app, one build and one deployment serve several pages at routes the app owns, such as a login page at `/login` and the main app at `/main/app`:

```csharp
app.MapNiteSpa("login/index.html", path: "/login");
app.MapNiteSpa(path: "/main/app");
```

Only those routes move. `/_nite/`, your API endpoints and `import.meta.env.BASE_URL` stay at the site root, so `BASE_URL` is `/` and each app's router needs its base written out: `<BrowserRouter basename="/main/app">`. The apps share chunks, so a second one costs only its own code. See [More than one page](../guides/single-page-apps.md#more-than-one-page).

**The prefix belongs to the host: use a path base.** Something outside the app (an IIS virtual application, a reverse proxy, a load balancer) mounts the whole app under `/shop`, usually because other apps or servers share the host. Then everything the app serves moves together: pages, `/_nite/`, API endpoints and redirects. `BASE_URL` follows on its own, so the same build runs at `/` and at `/shop` with nothing written out. See [Hosting under a path base](#hosting-under-a-path-base).

A proxy that strips the prefix does not remove the need for a path base. Stripping fixes the requests coming in: the app receives `/api/orders` rather than `/shop/api/orders`. It does nothing for the URLs going out. The page still links `/_nite/main-X.js` and `/favicon.ico`, the router still thinks it is at `/`, and redirects and cookie paths still point at the root, where the browser reaches the proxy and not your app. So the app has to learn its public prefix, which is what `X-Forwarded-Prefix` and `UseForwardedHeaders` are for.

**Combining them works, but gives every page two addresses.** `UsePathBase("/main/app")` takes the prefix off when a request has it and lets other requests through unchanged. With `UsePathBase("/main/app")`, `MapNiteSpa("login/index.html", path: "/login")` and `MapNiteSpa()`, the main app answers at `/main/app/` and also at `/`, the login page answers at `/login` and also at `/main/app/login`, and every endpoint answers with and without the prefix. Each page works at either address (`BASE_URL` matches the one it was loaded from), but it is rarely what you want. Combine them only when the host mounts the app under a prefix and you also want routes outside it, and then route only the addresses you mean to use to the app.

## Content Security Policy

A strict policy allows only scripts that carry a nonce, a random value that changes on every request, so a script injected into the page does not run. NiteFx writes inline scripts and styles of its own (the import map, client config, and in development the dev client, CSS imported from modules and the error overlay), so tell it the request's nonce:

```csharp
builder.Services.AddNite(options => options.CspNonce = context => context.Items["csp-nonce"] as string);
// ...
app.Use(async (context, next) =>
{
    var nonce = Convert.ToBase64String(RandomNumberGenerator.GetBytes(18));
    context.Items["csp-nonce"] = nonce;
    context.Response.Headers.ContentSecurityPolicy =
        $"default-src 'self'; script-src 'self' 'nonce-{nonce}'; style-src 'self' 'nonce-{nonce}'; " +
        "object-src 'none'; base-uri 'none'; frame-ancestors 'none'";
    await next();
});
app.UseNite();
```

Pages from `MapNiteSpa` and `<nite-head />` then get the nonce on every `<script>`, and the styles the dev server injects copy it from the page, so the same policy works in development and production with no `'unsafe-inline'`. Register the middleware before `UseNite()` and your endpoints, so the nonce exists when NiteFx writes a page. [`samples/Nite.Identity`](https://github.com/nite-net/nite/tree/main/samples/Nite.Identity) does this along with the other usual security headers.

## The C# hot reload event

NiteFx registers a `MetadataUpdateHandler` in its assembly. When `dotnet watch` (or an IDE) applies a hot reload to the running app in development, connected pages receive a `nite:server-update` event. There is nothing to configure. See [Hot reload](../guides/hot-reload.md#c-changes).

## Middleware order

A typical full pipeline:

```csharp
var app = builder.Build();

if (!app.Environment.IsDevelopment())
{
    app.UseExceptionHandler("/Error");
    app.UseHsts();
}

app.UseHttpsRedirection();
app.UseNite();                 // before routing and static assets
app.UseRouting();
app.UseAuthentication();
app.UseAuthorization();

app.MapStaticAssets();
app.MapRazorPages().WithStaticAssets();
app.MapControllers();
app.MapNiteSpa();              // last: it is a fallback

app.Run();
```

## API reference

The generated [API reference](../../api/index.md) has every type and member.
