# Contributing

Walk the City is a Next.js app that draws a map with MapLibre GL and scores walking routes against pre-computed tree data. Read [AGENTS.md](../AGENTS.md) before you change code. Page copy, the data sources and the tech stack live in the [README](../README.md).

## Run it on your machine

```bash
npm install
npm run dev
```

Other scripts from package.json:

| Script | What it does |
|---|---|
| `npm run build` | Builds the app |
| `npm run start` | Serves the build |
| `npm run lint` | Runs ESLint |
| `npm run test` | Runs the Playwright tests in `tests/mobile` |
| `npm run test:ui` | Runs the Playwright tests in the UI runner |

Without a MapTiler key the map tiles do not load, so set the variables below first.

## Environment variables

```env
NEXT_PUBLIC_MAPTILER_KEY=           # Map tiles (required everywhere)
EXA_API_KEY=                        # Live outdoor events (server-side only)
```

## How the pieces fit

| Piece | Where | Role |
|---|---|---|
| Page and search | `app/page.tsx` | Holds the pins, the search box and the route state |
| Map | `components/Map.tsx`, `lib/mapStyle.ts` | Draws the map and the layers with MapLibre GL and MapTiler styles |
| Routing | `lib/graphhopper.ts`, `app/api/route/route.ts` | Fetches walking routes from the public OSRM server |
| Shade scoring | `lib/shadeScoring.ts` | Scores each route segment against `public/data/roads-shaded.geojson` |
| Live events | `app/api/events/route.ts` | Pulls outdoor events with Exa and geocodes venues with Nominatim |
| Static data | `public/data/*.geojson` | Parks, lakes, trees, bus stops, trails, shaded roads and curated events |
| Data scripts | `scripts/` | Python and Node scripts that export the data files from OpenStreetMap |
| Tests | `tests/mobile` | Playwright tests for the phone layout |

A route request goes from the page to OSRM. The scorer then rates each segment of every route against the shaded roads file, and the map draws the cool and the fast route side by side.

## Deploy

**GitHub Pages (static)** - routing and turn-by-turn navigation work; live events fall back to the curated static list.
Push to `master` and the included GitHub Actions workflow builds and deploys automatically.
Add `NEXT_PUBLIC_MAPTILER_KEY` as a repository secret.

**Vercel (recommended)** - all features including live events.
Connect the repo at vercel.com, add both env vars, done.

## Workflows

| File | Trigger | What it does |
|---|---|---|
| `.github/workflows/deploy.yml` | Push to `master`, manual | Builds a static export and deploys it to GitHub Pages |
| `.github/workflows/refresh-events.yml` | Every two days at 06:00 UTC, manual | Runs `scripts/refresh-events.mjs` and commits `public/data/events.geojson` when it changes |

The refresh workflow needs the `EXA_API_KEY` secret.
