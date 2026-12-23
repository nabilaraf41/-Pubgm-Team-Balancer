# PUBGM Team Balancer

**Live:** https://nabilaraf41.github.io/-Pubgm-Team-Balancer/

Every custom room night in our PUBG Mobile group started with the same fight: who goes on which team. This web app ends it. Mark who's online, press one button, and it splits everyone into two teams with the closest total rating it can find.

![Two balanced teams of 8 with a rating difference of 0.0](docs/teams.png)

*Demo players. The live app uses our group's real list.*

## Features

- **Balanced teams:** tries many splits and keeps the ones with the smallest rating gap. "Try another combo" shows the next best, so it's not the same teams every night.
- **Peer voting:** players rate each other from 1 to 10 (optionally aim, tactics and teamwork). A player's rating is the average of the votes they got, so nobody rates only themselves.
- **Manual swaps:** tap a player in team A, then one in team B, and the totals update.
- **Copy for WhatsApp / Discord:** one tap copies both teams as text.
- **Shared for the whole group:** players and votes are saved in a Firebase Realtime Database, so everyone sees the same list. An admin mode adds, edits and removes players.
- **Works on phones:** it's one page, built for a quick look in the middle of a lobby.

## How the balancing works

Each player's rating is the average of their votes. Someone with no votes yet counts as the group average, shown with a `~`, so a new player doesn't drag a team down. The app shuffles the online players many times, improves each split by swapping pairs whenever a swap makes the totals closer, and keeps the best distinct results.

## Run your own

It's a single `index.html` with no build step.

1. Fork this repo and turn on GitHub Pages (Settings → Pages → Deploy from branch → `main`).
2. Make a free Firebase project with a Realtime Database and paste its URL into `DB` near the top of `index.html`.
3. Change the `DEFAULTS` list to your own players.

## Built with

HTML · JavaScript · Tailwind CSS · Firebase Realtime Database · GitHub Pages
