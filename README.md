# reds-2026-tracker

A retro NES / RBI Baseball-style dashboard for the Cincinnati Reds 2026 season.

**Status:** v0 placeholder — static dummy data. Real MLB Stats API integration lands in the execution phase.

## Stack

- [Astro](https://astro.build/) (static, islands architecture)
- [NES.css](https://nostalgic-css.github.io/NES.css/) (MIT)
- [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P) (SIL OFL)
- Deployed via Cloudflare Pages on push to `main`

## Run locally

```bash
pnpm install
pnpm dev        # http://localhost:4321
pnpm build      # → dist/
```

## Planned features

- Daily cron via GitHub Actions pulls from `statsapi.mlb.com`
- Scoreboard header: W-L / GB / RS / RA / RD / STRK
- Last-game retro boxscore with MLB.com deep-link
- NL Central standings grid
- Starting-9 lineup card + rotation card
- Next-3 games strip, streak dots, run-diff sparkline, player-of-the-game
- Edge-case branches for rainouts / doubleheaders / off-days / suspended / postseason
- Early-season mode (lower thresholds until 2026-05-15)

## Attribution

Data © MLBAM — individual fan use; not affiliated with MLB.

Aesthetic inspired by RBI Baseball (NES, 1988). No RBI Baseball or Namco / Tengen / Nintendo assets are used — all pixel art is original.
