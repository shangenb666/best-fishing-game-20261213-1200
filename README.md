# best-fishing-game-20261213-1200

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) [![rank](https://make.fun/badge/best-fishing-game-20261213-1200/shangenb666/best-fishing-game-20261213-1200/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200) [![reward](https://make.fun/badge/best-fishing-game-20261213-1200/shangenb666/best-fishing-game-20261213-1200/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

## 🎣 TIDELEDGER — the tide is your clock and your shop

One finite fishing day, **06:00 to the 20:00 dusk audit**. There is no
separate timer, weather system or market screen: a single tide gauge runs
the whole game. The tide floods some of the **12 named spots** across
**4 coves** (rarer fish, **+30% value**), dries others to unfishable mud,
and sets the dock price — at high water the buyer's boat can reach you and
pays **1.40×**, at low water she haggles at **0.80×**. Where to stand, when
to cast and when to sell are all the same decision: read the gauge.

![18:36, flooded Sunken Bell: a 2.9 kg Glassfin Pike surging on the line](screenshots/1-play.jpg)
![The atlas: 9 of 24 species discovered](screenshots/2-atlas.jpg)
![Ledger and dock shop: 14 catches, tide bonuses, 4 of 8 gear owned](screenshots/3-log.jpg)
![Dusk audit: 17 catches, 1390 coins against a 1250 par](screenshots/4-audit.jpg)

## Features

- **One mechanism, three jobs** — the tide is the clock (high water near
  09:00 and 15:00, dusk audit at 20:00), the map (each of the 12 spots has
  an elevation: flooded / open / dry mud as the water moves, and the
  waterline on screen rises and falls with it) and the shop (dock price
  0.80×–1.40× by tide height, with the tide bonus on every sale itemised
  in the ledger).
- **Finite, countable content** — 4 coves (Gull Cove, Bell Reach, Mudflat
  Bay, Cinder Cove) × 3 named spots (Bell Buoy, Sunken Bell, Wreck Ribs,
  Phoenix Vent…), **24 species** (6 per cove, common → legend, each with
  its own weight range and coins-per-kg, from a 0.1 kg Copper Sprat at
  22/kg to the 130/kg Phoenix Ray), **8 pieces of gear**, one day, one par
  of **1250 coins**. Nothing is endless; the audit grades the day D → S.
- **Cast timing** — hold to charge a sweeping power meter; release past
  70% into the deep zone and the rare end of the cove's pool bites far
  more often (a flooded spot and the Glow Squid tilt the odds further).
- **Tension fight** — hook on the **!**, then hold to reel and ease off
  when the fish surges (it breaks the surface in a spray of water).
  Tension in the **40–82 sweet spot** drains stamina twice as fast; past
  100 (130 with Braided Line) the line snaps and the fish is gone.
- **A ledger that interlocks** — every catch is a row: time, species,
  weight, spot, flooded ✦, base value, sold price and tide bonus. The
  creel holds 6 fish (10 with the Wide Creel), so *when* you sell is a
  real choice: the staged day in the screenshots sells 11 fish for 654
  coins (+156 of it tide bonus), holds 3 worth 204, and finishes at
  **1390 coins, 111% of par**.
- **Dock shop** — Carbon Rod (reels 1.45×), Braided Line, Glass Lure
  (bites 40% sooner), Glow Squid (rare fish ×2), Wide Creel, Tide Boots
  (fish the dry flats), Brass Reel (tension eases 60% faster). Gear
  persists into the next day; earnings are scored gross, so buying never
  punishes the audit.
- **Atlas** — all 24 species as cards: discovered in colour with weight
  range, price and today's catch count, the rest as silhouettes with a
  hint. Best-ever day is kept in `localStorage`.
- **Painted canvas scene** — sky that runs dawn → gold → dusk on the day
  clock, sun glitter on the water, headlands, a lighthouse whose beam
  comes on at dusk, gulls, jumping fish, exposed mudflats at low tide,
  a lantern-lit dock with your creel visibly filling, and procedural
  WebAudio (cast, splash, bite, catch arpeggio, line snap, coins; `M`
  mutes). One static `game/index.html`, zero network requests, no build.

## Controls

| Input | Action |
|---|---|
| Hold `Space` / mouse, release | Charge and cast (deep zone = rare fish) |
| `Space` / click on the **!** | Hook the fish |
| Hold / release `Space` or mouse | Reel / ease off during the fight |
| `←` `→` | Move between the cove's 3 spots (or click a buoy) |
| `↑` `↓` | Change cove (or click the cove tabs) |
| `S` / SELL AT DOCK button | Sell the creel at the current tide price |
| `A` | Species atlas |
| `L` | Ledger + dock shop |
| `R` | New day (gear kept) |
| `M` | Mute |

## How to run

Play it (any static server works; the game is `game/index.html`):

```sh
node serve.ts            # serves game/ at http://localhost:8080
```

Hand it in (clears the output dir's contents, copies `game/` +
`screenshots/` into it and writes `dossier.json` via the vendored make.fun
library):

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Screenshot scenes are staged by the game itself — `?shot=play|atlas|log|audit`
freezes one honest late-game day (18:36 rising tide, the same 14-catch
ledger in the first three frames; the audit is that day finished, 17
catches) so every total interlocks and each frame is the real renderer
(see `shots.json`).

## Layout

- `game/index.html` — the whole game (inline CSS/JS, no external requests)
- `main.ts` — entry program: copies deliverables, writes `dossier.json`
- `serve.ts` — tiny local static server for `game/`
- `vendor/makefun-game.ts` — vendored make.fun dossier library (unchanged)
- `screenshots/` — 4 real renders: the fight, the atlas, the ledger, the audit
- `shots.json` — the `?shot=` query behind each screenshot

No dependencies, no build step, no network: open the page and read the tide.
A full day takes about seven minutes; the best day's earnings are remembered
between visits. MIT licensed — see `LICENSE`.
