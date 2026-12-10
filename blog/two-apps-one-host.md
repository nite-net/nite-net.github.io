---
title: Two React apps on one host, under /shop and /admin
description: A walkthrough of samples/Nite.PathBase, two separate NiteFx apps served by one reverse proxy under different paths with the path base hosting added in 0.12.0.
---

# Two React apps on one host, under /shop and /admin

<p class="lead">December 10, 2026. NiteFx 0.12.0 lets one build run under any path base. This post walks through <a href="https://github.com/nite-net/nite/tree/main/samples/Nite.PathBase"><code>samples/Nite.PathBase</code></a>: two separate apps, each with its own React client, API and deployment, put on one host by a reverse proxy, one at <code>/shop</code> and one at <code>/admin</code>.</p>

## Why you would do this

A storefront and a back office are often separate apps: different teams, different release schedules, different authorization. Users and browsers would still rather see one site, `example.com/shop` and `example.com/admin`, with one certificate and one cookie domain. Something in front routes by path: nginx, a cloud load balancer, Azure Front Door, an IIS site with two virtual applications, or a small ASP.NET Core app running [YARP](https://learn.microsoft.com/aspnet/core/fundamentals/servers/yarp/yarp-overview), which is what the sample uses.

Before 0.12, a NiteFx app in that position had a problem: its HTML followed the path base, but the URLs inside its JavaScript and CSS pointed at `/_nite/...` on the site root, where nothing answers. Now they don't.

## The layout

```mermaid
flowchart LR
    B["Browser"] --> G["Gateway :5310<br>(YARP)"]
    G -- "/shop/... as is" --> S["Shop :5311<br>UsePathBase(&quot;/shop&quot;)"]
    G -- "/admin/... → /...<br>X-Forwarded-Prefix: /admin" --> A["Admin :5312<br>UseForwardedHeaders()"]
```

The two apps learn their path base in the two ways proxies usually pass it:

- **The proxy keeps the prefix.** The Shop app receives `/shop/api/products` and is told, in its own `Program.cs`, that `/shop` is its base.
- **The proxy strips the prefix and says what it was.** The Admin app receives `/api/orders` with an `X-Forwarded-Prefix: /admin` header, and ASP.NET Core's forwarded headers middleware turns that into the path base.

Either way the app ends up with `Request.PathBase` set to its folder, and that is the only thing NiteFx reads. Neither app's `nite.json` mentions a path, and neither build has one baked in.

## The gateway

The gateway is a few lines of C# and some configuration:

```csharp
builder.Services.AddReverseProxy().LoadFromConfig(builder.Configuration.GetSection("ReverseProxy"));
// ...
app.MapReverseProxy();
```

```json
"shop": {
  "ClusterId": "shop",
  "Match": { "Path": "/shop/{**rest}" }
},
"admin": {
  "ClusterId": "admin",
  "Match": { "Path": "/admin/{**rest}" },
  "Transforms": [
    { "PathRemovePrefix": "/admin" },
    { "X-Forwarded": "Set", "Prefix": "Off" },
    { "RequestHeader": "X-Forwarded-Prefix", "Set": "/admin" }
  ]
}
```

The `"Prefix": "Off"` line matters. YARP sends `X-Forwarded-Prefix` by default, but with the gateway's own path base, which is empty, and an empty value removes the header. Turning that part off lets the next transform set the prefix that was stripped. Without it, the Admin app thinks it lives at the root, and its pages ask for `/_nite/...` from the gateway, which has nothing there.

The gateway also redirects `/shop` to `/shop/` (and the same for `/admin`), so every URL in the app sits inside its folder.

## The Shop app: keeping the prefix

```csharp
var app = builder.Build();

app.UsePathBase("/shop");
app.UseNite();
app.UseRouting();

app.MapGet("/api/products", () => Catalog.Products);
app.MapStaticAssets();
app.MapNiteSpa();
```

`UsePathBase` moves `/shop` from `Request.Path` to `Request.PathBase`. The `UseRouting()` after it is the line people miss. A `WebApplication` runs routing at the very start of the pipeline unless you call `UseRouting()` yourself, so without it routing sees `/shop/api/products`, matches nothing, and the API answers 404 while the page itself loads fine. We hit this building the sample; the docs now say so.

## The Admin app: trusting the header

```csharp
builder.Services.Configure<ForwardedHeadersOptions>(options =>
    options.ForwardedHeaders = ForwardedHeaders.XForwardedFor | ForwardedHeaders.XForwardedProto | ForwardedHeaders.XForwardedPrefix);

var app = builder.Build();

app.UseForwardedHeaders();
app.UseNite();
app.UseRouting();
```

`UseForwardedHeaders` only believes headers from known proxies, which by default means loopback. That fits a sample where everything runs on one machine. In production, add your proxy's address to `KnownProxies` (or its network to `KnownNetworks`), and only that. A path base taken from any caller who sends the header is a way for strangers to change your app's URLs.

## The client code

Both clients are ordinary React apps. Three things make them work anywhere.

**The router's base.** `import.meta.env.BASE_URL` is the path base with a trailing slash, found at run time: `"/shop/"` behind the gateway, `"/"` when the app runs on its own.

```tsx
<BrowserRouter basename={import.meta.env.BASE_URL}>
  <App />
</BrowserRouter>
```

**API calls.** A root-relative `fetch("/api/products")` goes to the gateway's root, which is no app at all. The sample builds API URLs from the same base:

```ts
export async function get<T>(path: string): Promise<T> {
  const response = await fetch(`${import.meta.env.BASE_URL}api/${path}`);
  if (!response.ok) throw new Error(`GET ${path} failed: ${response.status}`);
  return response.json() as Promise<T>;
}
```

**Links to the other app.** Where the Admin app lives is the gateway's business, not the Shop's, so it comes from configuration and reaches the page through [client config](../docs/guides/environment.md#values-from-the-running-server):

```csharp
builder.Services.AddNite(options => options.ClientConfig = _ => new
{
    OtherApp = builder.Configuration.GetSection("OtherApp").Get<OtherApp>(),
});
```

```tsx
{config.otherApp && <a href={config.otherApp.url}>{config.otherApp.name} →</a>}
```

Everything else needs no code at all:

- `index.html` links its icon as `/favicon.png`, as if the app were at the root. NiteFx adds the path base when it serves the page, so the browser asks for `/shop/favicon.png`.
- The Cart and Orders pages are `React.lazy` routes. In production their chunks are imported by relative URLs (`./Cart-6VPRBHYK.js`), so they load from wherever the main bundle came from.
- Product images are imported from code (`import hat from "../images/hat.svg"`). In production each import becomes `new URL("./assets/hat-WBZVUKCT.svg", import.meta.url)`, resolved from the bundle's own location.
- The page background is a `url()` in CSS, which is relative to the stylesheet.

## What we checked

We ran the three apps in development and with published Release builds, and drove a real browser (Chromium, through Playwright) through the gateway: the product list and its images, a reload on the lazy `/shop/cart` route, the link across to `/admin/`, and the Orders page. Every request succeeded in both modes. In development, editing `Cart.tsx` updated the open page through the gateway's WebSocket at `/shop/_nite/ws`, without a reload.

The published Shop app also runs on its own at `http://localhost:5311/`, with no gateway and no rebuild: one build, any base.

## Try it

```bash
cd samples/Nite.PathBase/Shop && nite watch
cd samples/Nite.PathBase/Admin && nite watch
dotnet run --project samples/Nite.PathBase/Gateway
```

Then open <http://localhost:5310/>. The [sample's README](https://github.com/nite-net/nite/tree/main/samples/Nite.PathBase) has the production steps, and [Hosting under a path base](../docs/reference/aspnet.md#hosting-under-a-path-base) has the reference, IIS included.
