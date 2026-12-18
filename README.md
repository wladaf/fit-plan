# Fit Plan

A Russian-language installable PWA for planning and tracking bodyweight workouts.

- Recurring schedules and workout templates
- Adjustable rest timer and adaptive progression
- Local workout history, statistics and JSON backups

## Run locally

Serve the repository root over HTTP, for example:

```sh
python3 -m http.server 8000
```

Open http://localhost:8000. No build step or dependencies are required. Service workers need HTTPS or localhost.

## Deploy

GitHub Pages: use the main branch and the repository root as the publishing source. Open the HTTPS site in Safari and add it to the Home Screen.

Data is saved in local browser storage. Export a backup before changing domains or devices. The progression algorithm is a custom heuristic, not a validated training protocol.
