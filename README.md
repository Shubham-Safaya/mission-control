# Mission Control

A personal next-step advisor for Shubham Safaya. **Live:** https://shubham-safaya.github.io/mission-control/

One self-contained `index.html` (no build, no backend, no API key, free to run):

**Roadmap** — every track that matters (top AI PM role, LinkedIn → 20K, *The Identity Layer* book, EB1A, build-in-public, content/reels, health, learning AI depth). Each shows the **one thing to do now** plus the next steps. Edit the `TRACKS` data block to keep it current.

## Site checks (free, GitHub Actions)

These live here because this repo gets a commit every day, so GitHub never switches its scheduled jobs off for inactivity.

- `site-healthcheck.yml` — nightly check that every public site answers; opens or updates one `healthcheck` issue in this repo on failure.
- `evenout-keepalive.yml` — pings the EvenOut database twice a week so Supabase's free plan doesn't pause it.

Built by [Shubham Safaya](https://shubham-safaya.github.io).
