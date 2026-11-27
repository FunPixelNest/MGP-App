# Plinko Party — HTML prototype

Single-file prototype: open `index.html` in any browser (best at phone size or in mobile emulation).
State is saved in `localStorage`; video ads are simulated (5 s). **Settings → Prototype tools** lets you
replay the welcome bonus, make the daily bonus or free spin ready again, force a level-up, or reset everything.

- **Bonuses:** Welcome, Daily (7-day streak) and Lucky Wheel. All in one popup: COLLECT → coins fly to the wallet →
  only COLLECT shows at first; after it's tapped, WATCH VIDEO x2 and the close button appear together in the same popup
  (the close button unlocks after 3 s).
- **Music:** procedural background music (Web Audio, no files): one track for the lobby and one per world.
  Starts on the first tap, fades between screens, dips during video ads. Toggle in Settings.
- **Banner ad space:** a 60 px strip at the bottom (320×50 placeholder) is reserved on every screen.
- **Locks:** the game starts on 9 rows / Easy. Medium, Hard and 10/11/12 rows are locked; tap one and watch a video to
  unlock it for good. (Settings → Prototype tools → Re-lock to test again.)
- **HUD:** home, level star + XP bar, coin wallet (+ = free coins by video), settings.
- **Gameplay:** rows 9–12 (starts at 9), Easy / Medium / Hard risk (bucket multipliers change), bet −/+ with MIN / ½ / x2 / MAX,
  DROP, AUTO (10 / 25 / 50 / 100 / 250 / ∞), TURBO, last-results strip, a meter for each world's feature, and an info button.
- **10 worlds**, each with its own feature, explained in a popup when you enter:
  Candy Land (golden ball, sugar streak) · Neon City (glow pegs +0.2x) · Pirate Cove (moving treasure bucket x3) ·
  Volcano Rush (eruption meter, lava pegs) · Frozen Peak (frost shield refund, icy pegs) · Cosmic Void (low gravity, wormholes) ·
  Jungle Vines (split balls) · Pharaoh's Tomb (x2 / x3 scarab pegs) · Haunted Manor (ghost pegs, soul collector) ·
  Deep Ocean (bubble lift, pearl hunt).

## Economy

See [ECONOMY.md](ECONOMY.md) for the coin-burn plan. In the prototype, each ball's bucket is chosen first, using odds tuned to a
target RTP (default 94%, changeable in Settings → Economy), and the ball is steered there. Each world's features are measured and
compensated, so every world pays back about the same.
