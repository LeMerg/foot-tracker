# 🏆 FanLog

A website for me and my friends to keep track of every game we watch: football, NBA and F1.
Everyone has their own username, ticks off what they watched, and we compare on the leaderboard.

👉 **Live: https://foot-tracker.pages.dev**

![Monthly calendar](screenshots/month.png)
![Weekly view](screenshots/week.png)

## Competitions

- **Football**: Premier League, La Liga, Bundesliga, Ligue 1, Serie A, Champions League, Europa League, Conference League, Eredivisie, Jupiler Pro League, Liga Portugal
- **NBA**
- **Formula 1** (full race weekends)

## Features

- Calendar by week or month (grid view), with league filters
- Live game status (upcoming, live, finished, postponed, cancelled)
- Game details on click: half-time score and referee for football, quarters for NBA, full results for F1
- Leaderboard between friends, filterable by sport
- Profile with personal stats: most watched team, day streak
- Add a missing game manually
- Same profile across multiple devices
- Automatic Discord recaps after each night of games, one channel per sport
- Mobile version with a bottom navigation bar

## Tech stack

React, Vite, Tailwind CSS, Supabase (database, Edge Functions, cron), Cloudflare Pages.
Data: football-data.org, Highlightly, balldontlie, OpenF1.

---

© 2026 LeMerg. All rights reserved. Source available for viewing only, see [LICENSE](LICENSE).
