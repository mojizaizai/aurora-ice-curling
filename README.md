# Aurora Ice — Curling under the Northern Lights

![make.fun](https://make.fun/badge/best-curling-game-20261228-2125.svg)
![rank](https://make.fun/badge/best-curling-game-20261228-2125/mojizaizai/aurora-ice-curling/rank.svg)
![reward](https://make.fun/badge/best-curling-game-20261228-2125/mojizaizai/aurora-ice-curling/reward.svg)

Competition: [Make the best curling game on make.fun](https://make.fun/bounty/best-curling-game-20261228-2125)

An original, complete curling game in one static file — open
`game/index.html` in desktop Chrome and play. No build step, no network
requests, no external assets; the aurora, pebbled ice, stones, sweepers
and every sound are drawn and synthesised by the game's own code.

## The match

You skip the **Coral** stones against the **Glacier** AI over **6 ends**,
**8 stones a side** per end, alternating throws with the **hammer**
(last stone) going to the side that did not score — a blank end keeps
the hammer. The sheet is seen from above: hack, hog line, the house
with its rings and button, tee and back lines, and a HUD that always
shows the end, who holds the hammer, the score and stones remaining.

Real curling decisions are all in play:

- **Draws, guards, takeouts and freezes** — weight and line are yours.
- **Curl** — set rotation with Q/E; the stone bends more as it slows,
  exactly when it matters near the house.
- **Sweeping** — hold S / Down / mouse while your stone slides: the
  sweepers scrub ahead of it, polishing a frosty brush trail into the
  ice, carrying the stone farther and holding it straighter.
- **Collisions** — lively granite-on-granite physics for takeouts and
  runbacks; stones that stop short of the hog line are removed, stones
  through the back line or out the sides are gone.
- **Scoring** — only the side with the stone closest to the button
  scores, one point per stone inside the opponent's best, with a
  per-end scoreboard after every end.
- **The AI skip** reads the house each throw: it takes out your shot
  stone, draws to the button, or guards when ahead late — with human
  error, and it sweeps its own stones.

## Controls

| Action | Input |
| --- | --- |
| Aim | mouse, or ← / → (A / D) |
| Curl | Q (out-turn) / E (in-turn) |
| Throw | hold Space or mouse to charge weight, release to deliver |
| Sweep | hold S, ↓ or mouse while your stone slides |
| New match / sound | R / M |

A dotted trajectory preview shows where the stone will come to rest at
the current weight, so every miss is your own fault.

## Layout

- `game/index.html` — the whole game (canvas, physics, AI, sound).
- `screenshots/` — four real renders of the game (cover first).
- `main.ts` — Node 22 hand-in program: copies `game/` and
  `screenshots/` to `/output` (or `$MAKEFUN_OUTPUT_DIR`) and writes
  `dossier.json` via the vendored `vendor/makefun-game.ts`.
- `vendor/makefun-game.ts` — copied unchanged from the competition kit.

MIT licensed. Built for the make.fun competition
`best-curling-game-20261228-2125`.
