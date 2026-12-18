# Refresh events data

The workflow `.github/workflows/refresh-events.yml` keeps `public/data/events.geojson` current. See the [README](../README.md) for the events panel.

| Step | Detail |
|---|---|
| Trigger | Every two days at 06:00 UTC, or a manual run from the Actions tab |
| Script | `scripts/refresh-events.mjs` |
| Secret | `EXA_API_KEY` |
| Result | Commits `public/data/events.geojson` as "chore: refresh Bengaluru events data [skip ci]" when the file changes |

To run the script yourself, set `EXA_API_KEY` and run `node scripts/refresh-events.mjs` from the repository root.
