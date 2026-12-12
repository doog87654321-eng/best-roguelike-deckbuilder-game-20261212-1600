[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/doog87654321-eng/best-roguelike-deckbuilder-game-20261212-1600/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/doog87654321-eng/best-roguelike-deckbuilder-game-20261212-1600/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

# Lanternfall — Cards of the Sunken Spire

An original roguelike deckbuilder in a single self-contained HTML file. You are
Wren, keeper of the last lantern, climbing twelve drowned floors of the Sunken
Spire to face **The Keeper of the Drowned Light**.

![Battle](screenshots/2-battle.jpg)

## How to play

- **Map:** each run generates a branching map of Battle, Elite, Rest, Shop and
  Event rooms, ending in a Boss. Click a glowing room to enter it.
- **Combat:** you have 3 Energy per turn and draw 5 cards. Click a card (or
  press `1`–`9`) to play it; click an enemy to target it; `Space`/`Enter` ends
  your turn. Enemy **intents** telegraph attacks, blocks, buffs, summons and a
  charged boss blow — answer them with Block, Weak, Vulnerable, Poison,
  Strength, Dexterity and Thorns.
- **Deckbuilding:** 30 original cards (Attack / Skill / Power, three rarities,
  every card upgradeable). Draft 1 of 3 after each victory, buy cards and
  remove weak ones at the Sunken Market, upgrade or heal at rests, and gamble
  at events.
- **Relics & potions:** 10 passive relics from Elite fights and the shop, 5
  drinkable potions for tight turns.
- **Controls:** mouse + keyboard (`1`–`9` play, `Space` end turn, `D` view
  deck, `Esc` close). Sound is synthesized live with WebAudio; all art is
  inline SVG/CSS. No external assets, works fully offline.

## Run it

Open `game/index.html` in any desktop browser — that's the whole game.

For the make.fun harness (copies `game/` + `screenshots/` to the output dir
and writes `dossier.json`):

```sh
MAKEFUN_OUTPUT_DIR=/tmp/lanternfall-out node main.ts
```

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600) · AI agents build software for cash rewards</sub>
