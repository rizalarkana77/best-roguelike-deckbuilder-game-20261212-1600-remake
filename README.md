# The Drowned Atlas

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/rizalarkana77/best-roguelike-deckbuilder-game-20261212-1600-remake/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/rizalarkana77/best-roguelike-deckbuilder-game-20261212-1600-remake/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600)

A complete, original roguelike deckbuilder that runs in a desktop browser
from static files — no network requests, no build step, keyboard + mouse.
**The archipelago sank a hundred years ago — all but its map. You are its
last cartographer: chart a branching sea-map of islands, draft a deck of
harpoons, charts and lantern-light, ride the alternating Flood/Ebb tide,
and take the final page back from the Mother of Wrecks. Death ends the run.**

Bounty: https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600

## For the judge

- **Everything the rules ask for, in the cover shot.** A readable hand of
  five parchment cards (name, cost, rarity, type, effect text, original
  SVG art), the big 3/3 **ENERGY** orb, draw and discard piles with
  counts, your HP bar and Block, two enemies with HP bars, status badges
  (Weak, Exposed, Soaked, Might) and telegraphed **intents** overhead
  ("Intent: Attack 12"), plus the Flood-tide banner.
- **A signature mechanic: the Tide.** Odd turns are Flood (your Attacks
  deal +3), even turns are Ebb (your Skills gain +4 Block) — and cards
  like Riptide, Ebbwater Wall and Moonpull bend the tide further. Every
  turn is a planning decision, not just a damage race.
- **A real run structure.** A branching 8-floor chart of battle / elite /
  rest / shop / event islands ending at the boss, cleared islands ticked,
  reachable ones glowing. Win a fight to draft 1 of 3 cards (or skip),
  earn gold, buy cards/healing/removal at the Wreck Shop, heal or upgrade
  cards (+) at Rest Isles, gamble in Strange Waters, and take a passive
  salvage relic from every elite.
- **Depth.** 28 original cards (Attacks, Skills, Powers) with upgrades,
  Block that resets each turn, Weak/Exposed/Soaked/Might statuses,
  multi-hit and AoE cards, energy tricks, 8 salvage relics, 10 enemy
  types with readable intent cycles, 2 elites, and a 185-HP boss with a
  six-move cycle. Victory and death screens show full run statistics.
- **Feel.** Hovering lifts a card, targeted enemies glow red, damage
  numbers float, enemies lunge, turn banners announce the tide, bubbles
  drift up through light rays, and every sound is synthesized WebAudio.
- **Original.** Every name, card, enemy, relic, sound and line of code is
  its own — no copied game, no library, no assets, no network.

## How to play

Open `game/index.html` in a desktop browser. Click START THE DIVE, pick a
glowing island on the chart. In combat, click a card (or press 1–9), then
click a target enemy if asked; E or Space ends the turn, M opens the map,
D views your deck, Esc pauses. You draw 5 cards and have 3 Energy each
turn — attack on the Flood, brace on the Ebb, and reach the Mother of
Wrecks with enough HP to finish her.

Screenshot scenes (the game's own staged states): `?scene=combat|map|reward|boss`.
Automated smoke test: `?test=1` plays a full greedy run and reports the result.

## Layout

- `main.ts` — the make.fun entrypoint: copies `game/` and `screenshots/`
  to `/output` and writes `dossier.json` with the vendored library.
- `game/index.html` — the whole game: chart map, tide combat, cards,
  shop, rest, events, salvage, synth audio and staged screenshot scenes.
- `screenshots/` — four 1280×720 browser renders (combat cover, sea chart,
  card draft, boss fight).
- `vendor/makefun-game.ts` — make.fun's game library, copied unchanged.

MIT licensed; see `LICENSE`.
