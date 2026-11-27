# Plinko Party: coin economy plan

**The problem:** the bet stays at 100 and the balance only goes up.

**The goal:** coins should drain at a controlled speed, so daily bonuses, rewarded videos and (later) coin packs actually matter.

## 1. What was wrong (measured)

I simulated 3,000 drops for every world, risk level and row count through the real game code.

| Cause | Effect |
|---|---|
| The bucket tables pay back **99%** of every bet before anything else is added (real-money crypto-casino level). | Almost no house edge. |
| Free physics spread the balls wider than true Plinko odds, so edge buckets (up to 170x) were hit too often. Frozen Peak's icy pegs sent about 10% of balls into each edge bucket. | Return to player (RTP) of **107% to 3,850%**, depending on the world. |
| World features stacked on top: Jungle split almost every ball for free, Haunted paid 5x the bet every 10 souls, Egypt scarabs stacked up to x9. | Features added up to +160% on top of the tables. |
| Level-up rewards (500 + 250 × level, doubled by video) were worth about **50%** of everything bet at level 1. | A second faucet on top of the wins. |
| The bet never changes, so with a growing balance each ball matters less and less. | The balance grows without limit. |

**Burn formula:** coins burned per minute = **bet × balls per minute × (1 − RTP)**

All three parts have to be tuned. With RTP fixed at 94% but the bet stuck at 100, a 20,000-coin balance takes about 22 minutes of nonstop auto-drop to empty. That burn is too slow, so the bet has to scale with the balance.

## 2. Phase 1: payout control (done, in the prototype now)

- **The result is decided first, then the ball is steered there.** At each peg the ball's left/right odds lean toward its chosen bucket. Paths still look random, and 95–98% of balls land exactly on target (Haunted 86–92%, because its pegs vanish).
- **One RTP setting for the whole game:** *Settings → Economy → Target RTP* (90 / **94** / 97 / 100%). To hit the target, the game shrinks the odds of the outer buckets. The multipliers shown on the buckets stay the same.
- **Every world calibrated to the same RTP:** each world's features were measured, and its bucket odds are lowered by that amount (`FEATURE_FACTOR` in the code). Features feel generous without making a world a coin printer.
- **Features toned down:** Jungle's split ball is now a half-bet mini ball, Haunted needs 20 souls for a 3x bonus, Egypt scarabs cap at x4, Candy's streak needs 4 wins.
- **XP and levels:** XP = bet ÷ 10, so bigger bets level up faster. The level-up reward is 3% of the coins bet during that level (6% with the video).
- **Live economy panel** in Settings: session bet, won, RTP and balls dropped, so the team can watch it while playing.

## 3. Phase 2: make the bet grow (done, in the prototype now)

| # | Feature | How it burns coins |
|---|---|---|
| 2.1 | **Smart bet.** Entering a world sets the bet to the highest step at or below 1% of the balance (`SMART_PCT`), inside the world's range. The **★ 1%** chip resets it, and a ★ shows when the bet is at the recommended value. | Burn speed scales with the balance automatically. |
| 2.2 | **Min/max bet per world** (`WORLD_BETS`): Candy 10–1K, Neon 20–2.5K, Pirate 50–5K, Volcano 100–10K, Ice 100–25K, Cosmic 250–50K, Jungle 250–100K, Egypt 500–250K, Haunted 1K–500K, Ocean 2.5K–1M. Shown on the lobby cards and in the world popup. A player below the minimum is offered free coins. | Can't sit at 100 forever. |
| 2.3 | **Max bet by level, raised on every level-up** (`levelCap`): one bet step per level: Lv1 2.5K, Lv2 5K, Lv3 10K, Lv4 25K, Lv5 50K, Lv6 100K, Lv7 250K, Lv8 500K, Lv9 1M. Tapping + at the cap shows "🔒 Bets up to X unlock at level N", and every level-up popup announces the new max bet. | Bigger bets unlock quickly, so the burn speeds up as the player progresses. |
| 2.4 | **Feature bet** (3rd value in `WORLD_BETS`, about 5× the world minimum). Below it, the special pegs, chest and wormholes are dimmed and inactive, and the bar shows "🔒 Feature at bet X"; tapping it raises the bet. The bucket odds use the world's feature factor only for balls that have the feature, so RTP stays at the target either way. | Players raise the bet by choice. |
| 2.5 | **DROP ×5 / ×10** buttons under DROP, showing the total cost. | More balls per minute. |
| 2.6 | **Bet-up nudge:** after a 5x+ win or 3 wins in a row, a "🔥 Hot streak! Try 500?" bubble shows for 5 s. It only appears if the balance is at least 50× the next bet, at most once every 25 s. | Turns wins back into higher bets. |

At smart bet 1% and RTP 94%, each ball costs on average 0.06% of the balance. The balance halves after about 1,150 balls, which is about 7 minutes of auto-drop or 20–30 minutes of manual play. That lines up well with daily bonus and video timings. 1% of the balance is the setting to tune.

## 4. Phase 3: coin sinks (not planned for now)

| Sink | Example | Notes |
|---|---|---|
| **Boosters** (bought with coins, time-limited) | Golden Balls ×20, +10% Multiplier for 5 min, Lucky Pegs | Price above their expected value (cost ≈ 120% of the extra win). |
| **Progressive jackpot** | 1% of every bet feeds a per-world jackpot shown on screen | Excitement plus a sink; the payout is rare. |
| **Coin-priced Premium Wheel** | Costs 20× the bet; prizes are boosters, coins and skins | Expected value about 80%. |
| **World unlock with coins** | Unlock early for coins, or wait for the level | Big one-off sink. |
| **Cosmetics** | Ball skins, peg trails, bucket themes | Pure sink with no gameplay effect. |
| **Tournaments** (later) | Entry fee, leaderboard prizes | Social plus a sink. |

## 5. Faucets (keep, but size them)

- **Daily bonus, spin and level rewards scale with level**, sized as a share of the expected daily burn. Example: the daily bonus ≈ 10 minutes of play at the recommended bet. Fixed 500–7,500 amounts become meaningless at high levels.
- **Rewarded-video doubles stay.** They're ad revenue. Cap the free-coins video at about 5 per day, with a cooldown.
- **Out of coins:** show an IAP coin pack first, with a video refill as the fallback.

## 6. Numbers to track (once live)

Coins in vs coins out per daily active user · average bet ÷ balance · balance distribution by level · minutes until "out of coins" · % of sessions ending at 0 coins · video views per user · IAP conversion after "out of coins".

## Recommended order

1. ✅ Phase 1: payout control.
2. ✅ Phase 2: smart bet, world bet ranges, level caps, feature bet, multi-drop, bet-up nudge.
4. Faucet scaling (section 5): daily / spin / level rewards sized to the level's typical bet.
