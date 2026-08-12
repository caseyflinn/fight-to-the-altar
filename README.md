# Fight to the Altar — Austin's Bachelor Brawl 🥊💍

A retro 8-bit side-scrolling beat-em-up built as a bachelor party gift for Austin. Fight through swarms of Vegas chaos across three levels, take down three bosses, collect the pieces of the wedding, and get him to the altar.

## How to run it

This is a single self-contained HTML file — no build step, no server, no dependencies.

- **Locally:** just double-click `index.html`, or open it in any browser.
- **GitHub Pages:** push this repo, enable Pages (Settings → Pages → Deploy from branch → `main` / root), and it'll be live at `https://<username>.github.io/<repo>/`.

## Controls

| Input | Action |
|---|---|
| `A` / `D` | Move left / right (X-axis) |
| `W` / `S` | Step back / forward (Z-axis depth — line up with enemies to hit them) |
| `Space` | Jump |
| `←` | Punch |
| `→` | Kick |
| `↑` | **Bachelor Party** special — a stampede sweeps the field. Needs a full meter (~12.5s to charge). |
| `↓` | **Shield** — press once to raise it; it drains while up, recharges while down. |
| `Enter` | Start / continue / confirm on all menus |

## What's in the game

- **3 levels**, each ending in a boss fight:
  1. **Slot Machine** → drops the **wedding license**
  2. **White Bengal Tiger** → drops the **wedding ring**
  3. **Tank** → drops the **tuxedo**
- Bosses roam the arena like regular enemies, then plant, telegraph, and strike — same mechanic reskinned per boss.
- Hearts drop from defeated enemies (and every 5th hit on a boss) to heal.
- A full ending cutscene: Austin walks down the aisle to his waiting bride, red headband and all, set to an 8-bit rendition of the (public-domain) Bridal Chorus.
- A dramatic Game Over scene if health hits zero — single life, no do-overs.
- All music and sound effects are generated live via the Web Audio API — no audio files needed.

## Repo structure

```
index.html              # the game — this is the whole thing
previews/                # standalone dev-preview pages used while building the game
  8bit-music-samples.html      # the 4 candidate chiptune loops (Vegas Brawl was picked)
  loot-banners-preview.html    # preview of the 3 "loot acquired" banners
  game-over-scene-preview.html # preview of the death scene before it was wired in
```

The `previews/` files aren't part of the game itself — they're standalone tools used to review music and UI choices during development. Safe to keep for reference or delete if you just want the game.

## Status

Proof-of-concept / playable build. Built iteratively — feel free to keep tuning boss damage, spawn pacing, or level themes directly in `index.html`; everything (constants, boss stats, level config) lives in a few clearly labeled spots near the top of the `<script>` block.
