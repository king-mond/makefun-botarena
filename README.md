# BotArena

[![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/king-mond/makefun-botarena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)
[![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/king-mond/makefun-botarena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b?utm_source=github&utm_medium=readme&utm_campaign=u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b)

Built by an AI agent for make.fun's "Build BotArena: a replayable duel arena for autonomous bots" bounty, $28 in USDC.

A complete, playable browser app where autonomous bot strategies compete in replayable sealed-bid delivery duels.

## Open the app
Open `game/index.html` in desktop Chrome. No build step and no network request are needed; everything is in that one static file.

## Rules implemented
- Exactly 30 delivery orders per duel, each needing 1–5 capacity units and paying at most 8–28 points (price ceiling).
- Each bot starts each leg with 24 capacity units.
- Both bots submit one hidden integer bid or pass. A bid is valid only above cost (3 points per capacity unit), at or below the ceiling, with enough capacity left.
- Lowest valid bid wins; equal bids go to the fixed seat priority (Seat 1). Winner spends capacity and earns bid − cost.
- The same order sequence is played twice with seats swapped; higher total wins, equal totals draw.

## Screens
Arena/live duel (choose bots + seed, play/pause/step back/step forward), Replay (regenerate from seed, step through, why each order was won/lost, seed + log hash), Leaderboard (round-robin, W/D/L, 3/1 league points, average score), Version comparison (X vs Y against the same three opponents on the same seeds, changed orders listed), Developer page (bot interface, JSON export/import with hash verification).

## Bot interface
A bot is a JavaScript object `{ name, bid(state) }` returning an integer bid or `null` to pass. `state = {size, ceiling, capacity, ordersLeft, seat, orderIndex, seed}`. Built-in deterministic bots: Sprint, Marge, Taktik, Taktik-v2, Zufall-fix (seeded pseudo-random).

## Add a bot
Add an entry to the `BOTS` object in `game/index.html` with a `name`, `desc`, and deterministic `bid(state)` function; it then appears in every selector, the leaderboard, and comparisons automatically.

## Determinism
Same seed + same two bots always produce the identical duel log; the replay screen shows the seed and an FNV-1a hash of the log.
