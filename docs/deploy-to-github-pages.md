# Deploy to GitHub Pages

The workflow `.github/workflows/deploy.yml` builds a static export and publishes it. See the [README](../README.md) for what the app does.

| Step | Detail |
|---|---|
| Trigger | A push to `master`, or a manual run |
| Build | Sets `EXPORT=true` and `NEXT_PUBLIC_BASE_PATH=/parks-rec`, removes `app/api`, then runs `npm run build` |
| Secret | `NEXT_PUBLIC_MAPTILER_KEY` |
| Publish | Uploads `./out` and deploys it with the Pages action |

The static build has no API routes. Routing runs in the browser, and live events fall back to the curated `public/data/events.geojson`.
