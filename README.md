# Claude Play Arcade

A monorepo of single-file browser games. Play them at **https://jchandra74.github.io/claude_play/**.

## Games

| Game | Folder | Description |
|---|---|---|
| [Iron Comet](https://jchandra74.github.io/claude_play/games/iron-comet/) | `games/iron-comet/` | 8-bit rooftop brawler on a runaway train, inspired by the ZX Spectrum classic Stop the Express. Procedural pixel sprites, chiptune soundtrack, four stages and a boss. Landscape with an on-screen d-pad on phones; keyboard on desktop. |
| [The Lantern Keeper](https://jchandra74.github.io/claude_play/games/lantern-keeper/hd2d/) | `games/lantern-keeper/hd2d/` | Comedic HD-2D JRPG demo (three.js diorama, pixel-art sprites), turn-based Break & Boost battles and a drag d-pad. Best in landscape on a phone; keyboard on desktop. The original 2D canvas version is still at [`games/lantern-keeper/`](https://jchandra74.github.io/claude_play/games/lantern-keeper/). |
| [Swash](https://jchandra74.github.io/claude_play/games/swash/) | `games/swash/` | Pixel-art beach arcade game: a hooded plover leads three chicks down to the waterline for food and back before the next wave, as a storm builds over five tides. Simulated surf, wet sand and footprints, all synthesised audio. Keyboard on desktop; touch stick and two buttons on phones, upright or sideways. |
| [Neon Breaker](https://jchandra74.github.io/claude_play/games/neon-breaker/) | `games/neon-breaker/` | Synthwave brick-breaker with bosses, power-ups, combos and a live-synthesised soundtrack. Mouse, keyboard or touch. |

## Layout

```
index.html                 # catalogue page linking to every game
games/<slug>/index.html    # the game: one self-contained HTML file
games/<slug>/cover.jpg     # 16:9 cover image shown in the catalogue (1280x720)
```

## Adding a game

1. Create `games/<slug>/index.html` (keep it a single self-contained file).
2. Add a 1280x720 `games/<slug>/cover.jpg`.
3. Add an entry to the `GAMES` array in the root `index.html` (slug, title, tagline, tags).
4. Add a row to the table above.

## Publishing

GitHub Pages serves the `main` branch as-is (catalogue at the root, games under `games/`; `.nojekyll` keeps it a plain static site). Merging to `main` publishes.
