<h1 align="center">🚶 Walk the City Without Melting - Bengaluru</h1>

<p align="center"><b>Google Maps shows you the fastest route. This shows you the shadiest one.</b></p>

<p align="center"><img src="assets/readme/hero.png" width="900" alt="Walk the City map of Bengaluru with layer buttons and a search bar"></p>

<p align="center"><b><a href="https://walk-the-city.vercel.app">Open the live app</a></b></p>

<p align="center"><a href="https://github.com/03shraddha/parks-rec"><img alt="GitHub stars" src="https://img.shields.io/github/stars/03shraddha/parks-rec?logo=github&label=stars"></a> <a href="https://walk-the-city.vercel.app"><img alt="Live page status" src="https://img.shields.io/website?url=https%3A%2F%2Fwalk-the-city.vercel.app&label=live&logo=vercel"></a></p>

Drop two pins, get two routes side by side - one fast, one cool. Every segment is scored against real tree canopy data so you can actually see where you'll be baking vs. walking under leaves. Feels like navigating an anime movie.

## Features

- 🌳 **Cool Route** - walks you through the most tree-covered streets
- ⚡ **Fast Route** - gets you there quickest
- 👆 **Tap any segment** - see exact shade %, tree count, species, nearest park
- 🗺️ **Layer toggles** - Tree Canopy, Parks, Waterbodies, Bus Stops, Trails, Events
- 🌡️ **Heat Map legend** - floating colour scale (Scorching to Cool); tap any hexbin to see tree count and shade tier
- 🥾 **Trails** - toggle on to auto-zoom to all 8 Bangalore walking trails; tap a trail for name, surface and distance
- 🎉 **Events side panel** - 35+ curated free and low-cost Bengaluru events (Sunday Soul Santhe, Cubbon Park bird walks, open mics, heritage walks, farmers markets and more); each event has category, venue, time, a Learn More link, and a Get Directions button
- 🧭 **Turn-by-turn navigation** - tap Start Navigation on any route for step-by-step directions with live GPS tracking, compass heading, and auto-advance when you reach each waypoint
- 🔎 **Location search** - restricted to Bangalore; type any address or apartment name for relevant results
- 🎲 **Surprise Me** - flies you to a random unvisited park with a one-liner
- 📅 **Live events** - outdoor events pulled from the web with Exa (server mode only; falls back to curated static data on GitHub Pages)
- 🌗 **Light / Dark theme** - Ghibli watercolour paper vs. midnight neon

## What makes it different

| Every other map app | This app |
|---|---|
| Fastest route only | Fastest and shadiest, side by side |
| No tree data | Shade % scored from real canopy data |
| Static tiles | Toggle trees, parks, lakes, bus stops, trails, events live |
| No personality | Witty park descriptions + Surprise Me button |
| No navigation | Turn-by-turn walking directions with live position tracking |

## Where does the data come from?

| Feature | Data Source | Limitations |
|---|---|---|
| Map tiles (base map) | MapTiler (dataviz-light / dataviz-dark styles) | Requires a MapTiler API key; tile quota applies on the free plan |
| Parks | OpenStreetMap via pre-exported GeoJSON (`parks.geojson`) | Snapshot in time - new parks won't show until the file is re-exported |
| Waterbodies / Lakes | OpenStreetMap via pre-exported GeoJSON (`lakes.geojson`) | Same as parks - static snapshot, lake boundaries may not reflect recent changes |
| Tree canopy density | Pre-computed hexbin grid (`tree-density.geojson`) derived from OSM tree data | Sparse in areas with poor OSM coverage; does not reflect recent planting or felling |
| Bus stops | OpenStreetMap via pre-exported GeoJSON (`bus-stops.geojson`) | Only covers stops that volunteers have mapped in OSM; BMTC route numbers may be outdated |
| Walking trails | OpenStreetMap via pre-exported GeoJSON (`trails.geojson`) | Limited to 8 curated trails; informal paths not in OSM are missing |
| Road shade scoring | Pre-computed GeoJSON (`roads-shaded.geojson`) overlaying OSM roads with tree density | Pre-computed offline so shade scores do not update in real time |
| Routing and turn-by-turn directions | Public OSRM server (walking mode, alternative routes) | The public demo server has no service guarantee; routing quality depends on OSM road data |
| Location search | OpenStreetMap Nominatim | Accuracy drops for very new buildings or informal locality names |
| Events (live, server mode) | Exa search, venue addresses geocoded via Nominatim | Requires an Exa key and a server (not available on GitHub Pages) |
| Events (static, GitHub Pages) | Curated `events.geojson` with 35+ free and low-cost Bengaluru events | Manually maintained - new events won't appear until the file is updated |

## Tech stack

| What | Tool |
|---|---|
| Framework | Next.js (App Router) |
| Map | MapLibre GL + MapTiler tiles |
| Routing | OSRM public server |
| Shade scoring | Custom algorithm on pre-computed `roads-shaded.geojson` |
| Events (server) | Exa + Nominatim geocoding |
| Styling | Tailwind CSS v4 |
| Fonts | Zen Kaku Gothic New (display), M PLUS Rounded 1c (body), Space Mono (badges) |

## Fit

Use it when you walk in Bengaluru and want the route with the most tree cover.

Look elsewhere when:

- You need routes outside Bengaluru: search, data and map views cover the city only.
- You need bus timings: the app shows bus stops, not timetables.

Without a MapTiler key the map tiles do not load. Without an Exa key the events panel shows the curated list only. Open the live app, or follow [CONTRIBUTING](.github/CONTRIBUTING.md) to run it on your machine.

## How it compares

| | [03shraddha/parks-rec](https://github.com/03shraddha/parks-rec) | [HT224/shade-walk-nyc](https://github.com/HT224/shade-walk-nyc) | [Punicorn18/shadow-route](https://github.com/Punicorn18/shadow-route) |
|---|---|---|---|
| City | Bengaluru | New York City | Taipei |
| Form | Web | Web | iOS app |
| Shade source | Tree canopy | Buildings and trees | Buildings |
| API key | MapTiler | None | Mapbox and ShadeMap |
| Turn-by-turn | ✅ | ✅ | Apple Maps |

## Security and limits

The map needs one credential: a MapTiler key. It travels in the map tile requests from your browser. Live events need an Exa key, which stays on the server. Your start, your end and your search words go to the public OpenStreetMap Nominatim and OSRM servers.

- ❌ sends telemetry
- ❌ stores your route or search words on a server. Visited parks and flagged segments stay in your browser.
