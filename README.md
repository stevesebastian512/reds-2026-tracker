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

## Adding team logos

Drop pixel-art PNGs into `public/logos/` named by MLB team abbreviation (uppercase):

```
public/logos/CIN.png    # Reds
public/logos/STL.png    # Cardinals
public/logos/CHC.png    # Cubs
public/logos/MIL.png    # Brewers
public/logos/PIT.png    # Pirates
public/logos/LAD.png    # Dodgers
...
```

**Format spec:**
- **File type:** PNG with transparent background
- **Native size:** 32×32 px recommended (16×16 or 48×48 also fine — stays crisp with `image-rendering: pixelated`)
- **Naming:** 2–3 letter MLB team code, uppercase, matching the codes the MLB Stats API returns (e.g. `CIN`, `STL`, `SF`, `WSH`)
- **Style:** original pixel art — no derivative MLB logos

As soon as a file exists at `/logos/{CODE}.png`, the badge component picks it up automatically. If a code has no logo yet, it falls back to a colored chip with the team code — so the page stays useful during the art pass.

Rebuilding and pushing is the full deploy step — no config changes needed per new logo.

## Attribution

Data © MLBAM — individual fan use; not affiliated with MLB.

Aesthetic inspired by RBI Baseball (NES, 1988). No RBI Baseball or Namco / Tengen / Nintendo assets are used — all pixel art is original.
