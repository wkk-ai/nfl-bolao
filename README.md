# Bolão NFL 2026 — Will vs Sara

A two-person NFL pool for the 2026 season. Will and Sara pick a winner and a winning margin (5 / 10 / 15 / 20) for every game. The site asks for the house PIN once per browser, then remembers it. Use **I’m Will** or **I’m Sara** after that. Each person’s card is separate. Every save counts immediately. Games lock at kickoff.

This is not a money site. It is the house board for one bolão.

**Live site:** https://wkk-ai.github.io/nfl-bolao/

Every push to `main` publishes that page (GitHub Pages, static export). You can also run a copy by hand from the Actions tab.

## How to run it locally

1. Install Node.js 20+.
2. In this folder: `npm install`
3. `npm run dev`
4. Open http://127.0.0.1:43147

To preview the same static files GitHub Pages serves: `npm run build` then `npm start`, and open http://127.0.0.1:43147/nfl-bolao/

The app loads the 2026 ESPN regular-season slate (weeks 1–18). Will and Sara both start at 100 because they missed the early weeks. Missed weeks do not move the score. The live site uses a shared board, so a pick made as Will shows for Sara on another phone. Local copies without env keys stay on this browser and show a **Demo data** tag.

## Scoring (also on the Rules page)

- Right winner: 3 points
- Exact margin bucket: +2
- One bucket off: +1
- Wrong winner: 0
- Every winner right after the whole week is final: +10 bonus
- A tied NFL game has no winner: both chairs get 0 for that game

Buckets: **5** = win by 1–7, **10** = 8–12, **15** = 13–17, **20** = 18+. Games lock at kickoff.

## Shared board (Supabase)

The GitHub Pages build reads `SUPABASE_URL` and `SUPABASE_ANON_KEY` from repository secrets. `SUPABASE_ANON_KEY` is the browser publishable key. The built site may include that key. It must not include the database password.

For a local shared copy, put the same two values in `.env.local` as:

- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

Apply `supabase/migrations/*.sql`, then `python3 scripts/seed-supabase.py` with a Postgres env (`PGHOST`, `PGPORT`, `PGUSER`, `PGPASSWORD`, `PGDATABASE`, `sslmode=require`). That loads Will and Sara, the full 2026 slate, and the real scores. It does not invent missed-week picks.

## Keep a free Supabase project awake

GitHub Action `.github/workflows/supabase-keepalive.yml` pings the database once a day (and when you run it by hand).

Add these two **repository secrets** (GitHub → Settings → Secrets):

- `SUPABASE_URL` — the same project URL
- `SUPABASE_ANON_KEY` — the same anon key

A static note lives at `/nfl-bolao/health/`. That is not a live database check.

## Daily score pull

GitHub Action `.github/workflows/espn-scores.yml` reads ESPN once a day, every hour during Sunday games (Brasília time), and when you run it by hand. It updates **games only**. The public site cannot change scores. That job needs the `SUPABASE_DB_PASSWORD` repository secret. Do not put that password in the built site.

## What is in the app

Home, season weeks, matchups, pick (winner then margin), my card, leaderboard, week reveal, Will and Sara pages, history, rules, badges. Head-to-head meter, season chart, streaks, weekly awards, trash-talk chips, unpicked reminders, kickoff locks, team logos/colors.

Inspired by Superbru, ESPN Pigskin Pick’em, Yahoo Pick’em, office-pool boards, and Brazilian bolão culture — built as one working two-player board, not a generic dashboard.
