---
title: "Tutorial: a full-stack app"
description: Build Moonwatch, a moon phase page with an ASP.NET Core API and a React frontend, and use every part of NiteFx's dev loop along the way.
---

# Tutorial: a full-stack app

<p class="lead">Build Moonwatch: a page that shows the moon for any day this month. The phase is worked out by a minimal API in C# and drawn by React over a photograph of the moon. Along the way you will use Fast Refresh, C# hot reload that reaches the page, client-side routing, CSS modules, environment variables and a production publish.</p>

You need NiteFx installed ([Getting started](getting-started.md#install-nitefx)). The whole tutorial takes about half an hour. Every project `nite init` creates starts as the finished version of this page, so if you get stuck, create one and compare.

## 1. Create the project

```bash
nite init Moonwatch --empty-app
cd Moonwatch
nite watch
```

`--empty-app` skips the moon page that `nite init` normally writes: `Client/App.tsx` returns an empty fragment, and `Program.cs` has no API yet. The browser opens on a blank page. Leave `nite watch` running for the rest of the tutorial; every step below is a save, not a restart.

## 2. Write the API

Create `Moon.cs` next to `Program.cs`. It works out the moon's phase from the average length of a lunar month, which is good to about a day:

```csharp
namespace Moonwatch;

/// <summary>The moon on one day: what /api/moon returns.</summary>
/// <param name="Cycle">Position in the cycle: 0 is new, 0.5 is full.</param>
/// <param name="Illumination">The lit fraction of the disc, 0 to 1.</param>
/// <param name="Age">Days since the new moon.</param>
public sealed record MoonInfo(DateOnly Date, string Phase, double Cycle, double Illumination, double Age, DateOnly NextFull);

/// <summary>The moon's phase from the mean length of a lunar month. Good to about a day.</summary>
public static class MoonPhase
{
    private const double Synodic = 29.530588853; // days between new moons
    private static readonly DateTime KnownNewMoon = new(2000, 1, 6, 18, 14, 0, DateTimeKind.Utc);

    public static MoonInfo On(DateOnly day)
    {
        var noon = day.ToDateTime(new TimeOnly(12, 0), DateTimeKind.Utc);
        var age = (noon - KnownNewMoon).TotalDays % Synodic;
        if (age < 0)
        {
            age += Synodic;
        }

        var cycle = age / Synodic;
        var phase = cycle switch
        {
            < 0.03 or >= 0.97 => "New moon",
            < 0.22 => "Waxing crescent",
            < 0.28 => "First quarter",
            < 0.47 => "Waxing gibbous",
            < 0.53 => "Full moon",
            < 0.72 => "Waning gibbous",
            < 0.78 => "Last quarter",
            _ => "Waning crescent",
        };
        var daysToFull = (Synodic / 2 - age + Synodic) % Synodic;

        return new MoonInfo(
            day,
            phase,
            cycle,
            Illumination: (1 - Math.Cos(2 * Math.PI * cycle)) / 2,
            age,
            NextFull: day.AddDays((int)Math.Round(daysToFull)));
    }
}
```

Now add an endpoint to `Program.cs`. Add `using Moonwatch;` at the top, and put this above `app.MapStaticAssets();`:

```csharp
// DateOnly binds from the query string: /api/moon?date=2026-12-13. A bad date is a 400.
app.MapGet("/api/moon", (DateOnly? date) => MoonPhase.On(date ?? DateOnly.FromDateTime(DateTime.Now)));
```

A new endpoint needs a restart, so `nite watch` restarts the app. The page waits for the server to come back and reloads (about ten seconds). Check the API directly at `/api/moon`, then at `/api/moon?date=2026-12-24` and at `/api/moon?date=nope`: ASP.NET Core answers the last one with a 400 and you wrote no code for it.

> [!NOTE]
> `app.MapNiteSpa()` serves `Client/index.html` for every path without a file extension, **except** paths under `/api`. A mistyped API URL gets a 404, not a page of HTML.

## 3. A typed API client

Create `Client/api.ts`:

```ts
// Same origin as the ASP.NET Core app: no CORS, no proxy, no base URL.
// This is MoonInfo in Moon.cs, as JSON.
export type MoonInfo = {
  date: string;
  phase: string;
  cycle: number; // 0 is new, 0.5 is full
  illumination: number; // 0 to 1
  age: number; // days since the new moon
  nextFull: string;
};

/** yyyy-mm-dd in the browser's time zone, `offset` days from today. */
export function isoDay(offset = 0) {
  const d = new Date();
  d.setDate(d.getDate() + offset);
  return d.toLocaleDateString("sv");
}

export async function getMoon(date: string, signal?: AbortSignal): Promise<MoonInfo> {
  const response = await fetch(`/api/moon?date=${date}`, { signal });
  if (!response.ok) throw new Error(`The API answered ${response.status}`);
  return response.json();
}

/** Runs `callback` when C# hot reload changes the server. Returns the unsubscribe function. */
export function onServerUpdate(callback: () => void) {
  addEventListener("nite:server-update", callback);
  return () => removeEventListener("nite:server-update", callback);
}
```

Nothing reloads when you save this file: no module on the page imports it yet.

## 4. Draw the moon

The moon is a photograph of the full moon with the part the sun does not reach shaded over it. Download the photo into `wwwroot`, which the server serves as it is:

```bash
curl -o wwwroot/moon.webp https://nitefx.dev/images/tutorial/moon.webp
```

(In PowerShell: `Invoke-WebRequest https://nitefx.dev/images/tutorial/moon.webp -OutFile wwwroot/moon.webp`.) The photo is by [Stephen Rahn](https://stocksnap.io/author/srahn) and is released under [CC0](https://stocksnap.io/photo/moon-planet-Z6ETWLE1A2), so you may use it freely; the finished page credits it anyway.

The shade needs two colors. Add them to the `:root` block of `Client/styles.css`, which already holds the page's light and dark colors as `light-dark()` tokens:

```css
  --moon-shade: #0a0f1f;
  --moon-ring: light-dark(#9aa3c4, #38425c);
```

Create `Client/MoonDisc.tsx`. It takes the position in the lunar cycle and draws the lit part with an SVG mask, whose edge is the terminator, the line between day and night on the moon:

```tsx
// cycle: 0 is new, 0.25 first quarter, 0.5 full, 0.75 last quarter.
// A photo of the full moon, with the part the sun does not reach shaded over it.
export function MoonDisc({ cycle }: { cycle: number }) {
  const waning = cycle > 0.5;
  const t = Math.cos(2 * Math.PI * (waning ? 1 - cycle : cycle));
  const rx = 50 * Math.abs(t); // width of the terminator ellipse
  const lit = `M60 10 A50 50 0 0 1 60 110 A${rx} 50 0 0 ${t > 0 ? 0 : 1} 60 10Z`;

  return (
    <svg viewBox="0 0 120 120" role="img" aria-label="Moon">
      <defs>
        <clipPath id="disc">
          <circle cx="60" cy="60" r="50" />
        </clipPath>
        <filter id="soft" x="-10%" y="-10%" width="120%" height="120%">
          <feGaussianBlur stdDeviation="1.4" />
        </filter>
        <mask id="shade">
          <rect width="120" height="120" fill="#fff" />
          <path d={lit} fill="#000" filter="url(#soft)" transform={waning ? "translate(120 0) scale(-1 1)" : undefined} />
        </mask>
      </defs>
      <g clipPath="url(#disc)">
        <image href="/moon.webp" x="10" y="10" width="100" height="100" />
        <rect width="120" height="120" fill="var(--moon-shade)" fillOpacity=".92" mask="url(#shade)" />
      </g>
      <circle cx="60" cy="60" r="50" fill="none" stroke="var(--moon-ring)" />
    </svg>
  );
}
```

Then show it from `Client/App.tsx`:

```tsx
import { useEffect, useState } from "react";
import { getMoon, isoDay, onServerUpdate, type MoonInfo } from "./api";
import { MoonDisc } from "./MoonDisc";

export function App() {
  const [moon, setMoon] = useState<MoonInfo | null>(null);

  useEffect(() => {
    const load = () => getMoon(isoDay()).then(setMoon);
    load();
    return onServerUpdate(load);
  }, []);

  return (
    <main>
      <h1>Moonwatch</h1>
      {moon && (
        <>
          <div style={{ width: 120 }}>
            <MoonDisc cycle={moon.cycle} />
          </div>
          <p>
            {moon.phase}, {Math.round(moon.illumination * 100)}% lit
          </p>
        </>
      )}
    </main>
  );
}
```

The page updates without a reload, and the moon in it is tonight's.

## 5. Scrub through the month

Replace `App` with a version that has a date slider. Moving it asks the API for another day:

```tsx
import { useEffect, useState } from "react";
import { getMoon, isoDay, onServerUpdate, type MoonInfo } from "./api";
import { MoonDisc } from "./MoonDisc";

export function App() {
  const [offset, setOffset] = useState(0); // days from today
  const [moon, setMoon] = useState<MoonInfo | null>(null);
  const day = isoDay(offset);

  useEffect(() => {
    const abort = new AbortController();
    const load = () => getMoon(day, abort.signal).then(setMoon);
    load();
    const unsubscribe = onServerUpdate(load);
    return () => {
      abort.abort(); // a slow answer for an old day must not replace a newer one
      unsubscribe();
    };
  }, [day]);

  return (
    <main>
      <h1>Moonwatch</h1>
      <input type="range" min={-15} max={15} value={offset} onChange={(e) => setOffset(+e.target.value)} />
      <p>{day}</p>
      {moon && (
        <>
          <div style={{ width: 120 }}>
            <MoonDisc cycle={moon.cycle} />
          </div>
          <p>
            {moon.phase}, {Math.round(moon.illumination * 100)}% lit
          </p>
        </>
      )}
    </main>
  );
}
```

Drag the slider and watch the moon grow and shrink: the shaded edge moves across the photograph.

## 6. Feel Fast Refresh

Drag the slider to a week from now, but leave it there. Now edit `App.tsx`: change `<h1>Moonwatch</h1>` to `<h1>Moon watch</h1>` and save.

The heading changes in about 150 ms, and the slider is still where you left it. NiteFx found that `App.tsx` exports only components, re-imported just that module, and let React swap the new function in while keeping its state. Edits to `api.ts` work too: NiteFx walks up from the changed module to the components that import it and refreshes those.

What resets state, and why:

- **Adding or removing a hook** in a component remounts that component (its hook list changed, so old state cannot map onto it).
- **Editing `main.tsx`** reloads the page: the entry module has no component boundary above it.

## 7. C# changes reach the page

Find a day that is a waxing gibbous moon, and leave the slider there. In `Moon.cs`, change `"Waxing gibbous"` to `"Fattening moon"` and save.

Hot reload applies the change in the running app and NiteFx sends the page a `nite:server-update` event. `App` listens for it through `onServerUpdate`, asks the API again for the same day, and the new name appears with nothing reloaded and the slider where it was.

> [!TIP]
> The event never fires in production, so `onServerUpdate` costs nothing there. Use it in any component that shows server data.

Change it back when you are done.

## 8. Routing

A day of the moon deserves its own address. Add React Router:

```bash
nite add react-router
```

The running dev server notices `nite.json` changed, pre-bundles the package and reloads the page. Wrap the app in a router in `Client/main.tsx`:

```tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router";
import { App } from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <BrowserRouter>
      <App />
    </BrowserRouter>
  </StrictMode>,
);
```

Now let the address hold the date. `/` is today and `/2026-12-24` is a specific day. In `Client/App.tsx`, move the component into a `Moonwatch` function that reads the date from the route instead of from state, and route to it:

```tsx
import { Route, Routes, useNavigate, useParams } from "react-router";

function Moonwatch() {
  const { date } = useParams(); // "2026-12-24" in /2026-12-24, undefined at /
  const navigate = useNavigate();
  const day = date ?? isoDay();
  const offset = Math.round((Date.parse(day) - Date.parse(isoDay())) / 86_400_000) || 0;

  // ...the same useEffect and the same markup, with the slider's onChange now:
  //   onChange={(e) => navigate(+e.target.value === 0 ? "/" : `/${isoDay(+e.target.value)}`)}
}

export function App() {
  return (
    <main>
      <Routes>
        <Route path="/:date?" element={<Moonwatch />} />
      </Routes>
    </main>
  );
}
```

Open `/2026-12-24` directly in a new tab: `MapNiteSpa` serves `index.html` for it, and the router takes over. Then open `/nope`. The API answers 400, `getMoon` throws, and the page says so, which is the error handling you did not have to write in C#.

The next two steps finish `App.tsx`, so the full file is at the end of step 10.

## 9. Configuration from the environment

Create `.env` in the project folder (next to `nite.json`):

```ini
NITE_PUBLIC_APP_NAME=Moonwatch
DATABASE_PASSWORD=never-reaches-the-browser
```

Use the name for the heading, in place of the text in `<h1>`:

```tsx
<h1>{import.meta.env.NITE_PUBLIC_APP_NAME}</h1>
```

Only variables starting with `NITE_PUBLIC_` reach client code; the password stays on the server. Editing `.env` reloads the page with the new values. See [Environment variables](guides/environment.md).

## 10. Style it with a CSS module

So far the page has used the plain styles in `Client/styles.css`. Give the moon a panel of its own in a CSS module. Create `Client/Moonwatch.module.css`:

```css
.panel { background: var(--surface); border: 1px solid var(--line); border-radius: 12px; }
.row { display: flex; justify-content: space-between; align-items: center; gap: 16px; padding: 14px 18px; flex-wrap: wrap; }
.row + .row { border-top: 1px solid var(--line); }
.moon { justify-content: flex-start; gap: 22px; padding: 22px 18px; }
.moon svg { width: 104px; height: 104px; flex: none; }
.phase { font-size: 1.5rem; font-weight: 600; letter-spacing: -0.01em; }
.muted { color: var(--muted); }
.label { display: block; font-size: 0.8rem; color: var(--muted); }
.grow { flex: 1; min-width: 200px; }
.grow input { width: 100%; accent-color: var(--accent); margin-top: 6px; }
.status { font-size: 0.85rem; }
.live { display: flex; align-items: center; gap: 7px; color: var(--ok); }
.live::before { content: ""; width: 8px; height: 8px; border-radius: 50%; background: currentColor; }
.error { color: var(--muted); }
.credit { color: var(--muted); font-size: 0.85rem; }
.credit a { color: inherit; }
```

Class names are scoped to the file, so `.panel` here never collides with a `.panel` anywhere else. They use the color tokens from `styles.css`, so the panel follows the system's light or dark setting with no script and no flash: `styles.css` declares `color-scheme: light dark`, and the page's `index.html` says the same in a `<meta name="color-scheme">` tag so the first paint already has the right colors.

Replace `Client/App.tsx` with the finished page:

```tsx
import { useEffect, useState } from "react";
import { Route, Routes, useNavigate, useParams } from "react-router";
import { getMoon, isoDay, onServerUpdate, type MoonInfo } from "./api";
import { MoonDisc } from "./MoonDisc";
import styles from "./Moonwatch.module.css";

function Moonwatch() {
  const { date } = useParams(); // "2026-12-24" in /2026-12-24, undefined at /
  const navigate = useNavigate();
  const day = date ?? isoDay();
  const offset = Math.round((Date.parse(day) - Date.parse(isoDay())) / 86_400_000) || 0;

  const [moon, setMoon] = useState<MoonInfo | null>(null);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const abort = new AbortController();
    const load = () =>
      getMoon(day, abort.signal)
        .then((m) => {
          setMoon(m);
          setError(null);
        })
        .catch((e: Error) => e.name !== "AbortError" && setError(e.message));
    load();
    const unsubscribe = onServerUpdate(load);
    return () => {
      abort.abort();
      unsubscribe();
    };
  }, [day]);

  return (
    <>
      <h1>{import.meta.env.NITE_PUBLIC_APP_NAME}</h1>
      <div className={styles.panel}>
        <div className={`${styles.row} ${styles.moon}`}>
          {moon && <MoonDisc cycle={moon.cycle} />}
          <div>
            <div className={styles.phase}>{error ?? moon?.phase ?? "Asking the server…"}</div>
            {moon && (
              <div className={styles.muted}>
                {Math.round(moon.illumination * 100)}% lit · day {moon.age.toFixed(1)} · full moon{" "}
                {new Date(`${moon.nextFull}T12:00`).toLocaleDateString(undefined, { month: "long", day: "numeric" })}
              </div>
            )}
          </div>
        </div>
        <div className={styles.row}>
          <label className={styles.grow} htmlFor="day">
            <span className={styles.label}>
              {new Date(`${day}T12:00`).toLocaleDateString(undefined, { weekday: "long", day: "numeric", month: "long" })}
            </span>
            <input
              id="day"
              type="range"
              min={-15}
              max={15}
              value={offset}
              onChange={(e) => navigate(+e.target.value === 0 ? "/" : `/${isoDay(+e.target.value)}`)}
            />
          </label>
          <button onClick={() => navigate("/")}>Today</button>
        </div>
        <div className={`${styles.row} ${styles.status}`}>
          <span className={styles.label}>GET /api/moon?date={day}</span>
          {!error && <span className={styles.live}>Live</span>}
        </div>
      </div>
      <footer className={styles.credit}>
        <a href="https://stocksnap.io/photo/moon-planet-Z6ETWLE1A2">Photo</a> by{" "}
        <a href="https://stocksnap.io/author/srahn">Stephen Rahn</a>, CC0
      </footer>
    </>
  );
}

export function App() {
  return (
    <main>
      <Routes>
        <Route path="/:date?" element={<Moonwatch />} />
      </Routes>
    </main>
  );
}
```

Edit the CSS and save: the components using it refresh in place. Plain `.css` files, Sass, Less, Tailwind and PostCSS work the same way; see [Stylesheets](guides/stylesheets.md).

## 11. Publish

Stop `nite watch` (Ctrl+C) and publish:

```bash
dotnet publish -c Release -o publish
cd publish
dotnet Moonwatch.dll
```

The Release build ran `nite build`: `publish/wwwroot/_nite` holds the minified, content-hashed bundles (with `.br` and `.gz` copies) and `index.html` pointing at them. `MapNiteSpa` serves that built page, and `MapStaticAssets` serves the bundles, compressed with Brotli for browsers that accept it, and the photo. The published app has no `node_modules`, no esbuild and no dev server.

## What you used

| Step | Feature | Read more |
|---|---|---|
| 1 | `nite init --empty-app` | [`nite init`](reference/cli.md#nite-init) |
| 2 | A restart for a structural C# change, handled by `nite watch` | [Hot reload](guides/hot-reload.md) |
| 4 | Static files from `wwwroot` | [Single-page apps](guides/single-page-apps.md) |
| 5, 6 | Fast Refresh and the module graph | [How NiteFx works](concepts/architecture.md) |
| 7 | `nite:server-update` | [Browser runtime](reference/browser-runtime.md) |
| 8 | `nite add`, `MapNiteSpa` fallback routing | [Packages](guides/packages.md), [Single-page apps](guides/single-page-apps.md) |
| 9 | `.env` and `envPrefix` | [Environment variables](guides/environment.md) |
| 10 | CSS modules | [Stylesheets](guides/stylesheets.md) |
| 11 | `nite build` and `MapStaticAssets` | [Deployment](guides/deployment.md) |
