# roguelike-game-01

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/gc-cheng/roguelike-game-01/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/gc-cheng/roguelike-game-01/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**The Lantern Archive** — a complete roguelike deckbuilder. The great library is
flooding shelf by shelf; you are its last night archivist. Descend fifteen floors
of branching rooms with a deck of living pages, keep your lantern lit, and face
the Drowned Librarian before the water takes the last book.

- Branching 15-floor map: combat, elites, rests, a bindery shop, events, caches, boss
- Intent-driven combat: energy (lantern oil), hand, draw/discard/exhaust piles, block,
  Burn / Vulnerable / Weak, thorns, strength, powers
- 33 cards across three archetypes — ink & burn, guard & thorns, draw & combo —
  with upgrades, card rewards, removal, and a gold economy
- 13 enemy types with distinct intent patterns, 3 elites, a two-phase boss, 8 relics
- Seeded runs (daily seed by default), keyboard + mouse, fully offline, one static file

## Run it

```sh
# play: open game/index.html in a desktop browser
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/dossier.json
```

Requires Node.js 22.18+ for `main.ts`; the game itself is plain static files
with no network requests and no build step.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
