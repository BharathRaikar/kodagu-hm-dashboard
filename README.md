# Kodagu HM Training Dashboard

Mobile dashboard tracking the 12-week build to the **Kodagu Monsoon Half Marathon (Sep 6, 2026)** — runs, lifts, weekly mileage vs plan, long-run progression, body composition, and nutrition targets.

- `index.html` — the dashboard (static, single file, reads `data.json`)
- `data.json` — training data: plan definition + activities pulled from Strava
- `manifest.json` — PWA manifest so it installs to the iPhone home screen

## How data refresh works

Every Sunday evening a scheduled Claude Code task:
1. Pulls the week's activities from Strava (via the Strava MCP)
2. Appends them to `activities` in `data.json` (runs and weight training only; `t`: `run`/`lift`, `km`, `min` = moving minutes, `re` = relative effort)
3. Updates `generated`, commits, and pushes — GitHub Pages redeploys automatically

To refresh manually, ask Claude: *"update the fitness dashboard"*.

The plan itself (weeks, targets, template) is static in `data.json` — edit there if the plan changes.
