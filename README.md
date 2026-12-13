# Bloomforge Atelier

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/petersontec101-pixel/bloomforge-atelier/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/petersontec101-pixel/bloomforge-atelier/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)'s "Make the best roguelike deckbuilder game" bounty.

An original single-player roguelike deckbuilder. The clockwork pests have
overrun the sky-garden: build an elemental deck, chain combos, and prune
the Clockwork Gardener himself.

## Signature mechanic: element combos

Every card belongs to one of four elements. Play **3 cards of one element
in a single turn** to trigger its bonus (once per element per turn):

- 🔥 Ember — 8 damage to ALL enemies
- ❄️ Frost — gain 10 Block
- 🌿 Thorn — apply 4 Blight (poison) to ALL enemies
- ⭐ Star — draw 2 cards and gain 1 Energy

Drafting is therefore about element density, not just raw card power.
The Prism Lens relic lowers the combo threshold to 2.

## Play

Open `game/index.html` in a desktop browser. No build step, no server, no
network: markup, styles, logic, inline-SVG art and procedural music are
all in that one file. Add `?seed=12345`, or type a seed on the title
screen, for a deterministic run.

- Mouse: click map nodes, enemies (to target) and cards.
- Keyboard: `1`–`9` play a card, `E` end turn, `Tab` switch target,
  `R` Bloom Surge, `D` deck, `H` help, `M` music on/off, `Esc` close overlay.

## Hero skills

- **Graft passive** — choose 1 of 3 at the start of each run (from a pool
  of 6): stronger combos, block retention, extra draw, damage reflection,
  a once-per-run second chance at 10 HP, or bonus gold.
- **Bloom Surge ultimate** — charges +1 per card played, +2 per combo;
  at 12, press `R` for draw 2, +2 Energy, +8 Block and heal 6.
- **Potions** — 2 slots, usable any time in combat (heal, energy/draw,
  area damage, block). Elites drop them; shops sell them.

## Contents

- 44 distinct cards across 4 elements (starter/common/uncommon/rare),
  each upgradeable; area-of-effect cards for multi-enemy fights
- Multi-enemy combat (up to 3 foes) with target selection and a
  telegraphed intent on every enemy
- 12 relics, 12 enemy types plus a boss that enrages below half health
- 25-node branching map over 9 floors: battles, elites, rest trees,
  shops, events, treasure, boss
- Statuses: Weak, Vulnerable, Blight, Strength
- Deck manipulation: draft, buy, remove, upgrade
- Start screen, help overlay, deck viewer with element counts,
  win/lose run summaries, restart with new or same seed
- Procedural background music (combat intensity) plus sound effects
- A full run takes about 10–15 minutes

All names, text, art and mechanics are original.
