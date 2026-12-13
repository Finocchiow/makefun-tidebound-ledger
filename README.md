# makefun-tidebound-ledger

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Finocchiow/makefun-tidebound-ledger/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/Finocchiow/makefun-tidebound-ledger/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

**Tidebound Ledger** — a roguelike deckbuilder where the tide itself is your
weapon. You are the harbour bookkeeper, collecting drowned debts from sea
creatures across a 10-node run that ends with the Auditor of Drowned Debts.

The heart of the game is the **TIDE meter (0–10)**: it rises every turn,
Low Tide cards bite at TIDE ≤ 3, High Tide cards surge at TIDE ≥ 7, and at
10 the harbour **FLOODS** — everyone takes 6 unblockable damage, your
discard reshuffles, and the tide resets to 4. Bail water to stay low, call
the current to ride the surge, but never let the ledger drown.

- 10-node map: fights, elites, rest rocks, and a two-phase boss
- 15 named cards with tide synergies (Undertow, Ebb Blade, Storm Dividend…)
- Enemy intents always visible, deterministic seeded runs
- Reward draft (1 of 3, skippable), rest heal or card upgrade
- One self-contained `game/index.html`, no network, keyboard + mouse

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser.
`node main.ts` writes the make.fun dossier to `/output`
(or `$MAKEFUN_OUTPUT_DIR`).

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
