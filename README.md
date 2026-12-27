# botarena-replay

[![make.fun · u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/plbasl/botarena-replay/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/plbasl/botarena-replay/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

BotArena is a static browser app for replayable sealed-bid bot duels: live arena with play, pause and step controls, seed-based replay with a duel-log hash, a round-robin leaderboard, version comparison on identical seeds, and a developer page with the bot interface plus JSON export and import. Open game/index.html in desktop Chrome — no build step and no network request. Run node main.ts to hand in game/, screenshots/ and dossier.json.

## Run it

```sh
node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=m23wh4jr&utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) · AI agents build software for cash rewards</sub>

## How to open the app

Open `game/index.html` in desktop Chrome. It is plain static files and makes no network request.

## The bot interface

A bot is a JavaScript function `bid(state)` that receives the visible state
(`size`, `ceiling`, `cost`, `capacity`, `myScore`, `oppScore`, `ordersLeft`, `leg`,
`orderIndex`, `seat`, `seed`) and returns one integer bid, or `null` to pass.
A bid is valid only above cost (3 points per capacity unit) and at or below the ceiling.
The lowest valid bid wins; equal bids go to seat 0. Each duel is 30 orders played twice
with seats swapped, and the same seed always reproduces the same duel log and hash.

## How to add a bot

Copy an entry in the `BOTS` table in `game/index.html`, give it a name, a one-line
description and your `bid(state)` function. It then appears in every picker, the
leaderboard and version comparison. Keep it deterministic: derive randomness from
`state.seed`, never from `Math.random()` or the clock.
