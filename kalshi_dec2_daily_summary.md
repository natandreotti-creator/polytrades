# Kalshi paper bot — Dec 2 rule set, daily summary for comparison (Wed Dec 2, 2026)

**Period:** windows closing 11:30 AM – 3:15 PM ET (16 windows × 4 markets). The 13:45 window was **not recorded** (the bot was down 1:36–1:48 PM).
**Rules:** the six Dec 2 rules, maths from `rules_reference.py` (100/100 test cases pass). Paper only. Best ask only, up to 20 shares, held to
settlement, Kalshi fee `round_up_to_cent(0.07 × contracts × P × (1−P))` per order. "Filled" = price still offered at the rule's check
(0.15 s S2-GRID-FAST, 0.5 s SPEED, 1 s MAIN-NEW rules).

Files: `kalshi_dec2_trades.csv` / `.jsonl` (every trade with its situation, fill checks at 0.1–2 s and result),
`kalshi_dec2_missed.jsonl` (moments a rule qualified on distance but could not buy, with why), `kalshi_dec2_bandprice.jsonl`
(band-price record for every market-window and band), `kalshi_dec2_windows.csv` (strike, open index, offset, settle value, result).
Join key for matching windows: `window_close_et` (15-minute close) + `asset`.

## 1. Totals
| | Trades | Won–lost | Held to settlement | Filled only |
|---|---|---|---|---|
| **All rules** | 92 | 81–11 | **−$43.54** (−2.5¢/share) | 73 trades, −$61.15 |

| Rule | Trades | Won–lost | Held | Filled only | Energy | Metals |
|---|---|---|---|---|---|---|
| MAIN-NEW-0.6 | 2 | 2–0 | +$6.42 | 2, +$6.42 | 2–0, +$6.42 | none |
| MAIN-NEW-SCAN-1.0 | 3 | 3–0 | +$5.16 | 2, +$2.91 | 2–0, +$3.74 | 1–0, +$1.42 |
| SCAN-EARLY-1.0 | 10 | 8–2 | −$16.70 | 8, −$21.58 | 4–2, −$24.44 | 4–0, +$7.74 |
| SPEED-1.5 | 2 | 2–0 | +$3.51 | **0 filled** | 1–0, +$2.82 | 1–0, +$0.69 |
| SPEED-1.25 | 2 | 2–0 | +$3.50 | **0 filled** | 1–0, +$2.63 | 1–0, +$0.87 |
| S2-GRID-FAST | 73 | 64–9 | **−$45.43** | 61, −$48.90 | 39–8, **−$65.47** | 25–1, **+$20.04** |

By price paid (all rules):
| | <80¢ | 80–90¢ | 90–95¢ | 95¢+ |
|---|---|---|---|---|
| Energy | 9 trades, 5–4, −$39.71 | 20, 15–5, −$45.14 | 15, 14–1, +$0.93 | 15, 15–0, +$9.62 |
| Metals | 2, 1–1, −$9.95 | 7, 7–0, +$21.07 | 8, 8–0, +$13.04 | 16, 16–0, +$6.60 |

Guards (recorded, not applied): `guard_disagree` trades 28–2, +$12.32; the rest 53–9, −$55.86. `guard_too_good` never triggered.

## 2. Every loss (11 rows = 5 market moves)
| Close | Market | Rule | Band / dist | Side | Price | Time left | Settle vs strike | $ |
|---|---|---|---|---|---|---|---|---|
| 12:00 | Nat gas | S2-GRID-FAST ×4 | 0.88–1.64 SD | Up | 69–89¢ | 53–71 s | 3.50749 vs 3.50775 | −$65.07 |
| 13:00 | WTI | S2-GRID-FAST ×2 | 1.00 SD | Up | 81–83¢ | 34–36 s | 86.85 vs 86.86 | −$33.22 |
| 13:15 | Gold | S2-GRID-FAST | 0.91 SD | Up | 70¢ | 90 s | 3654.15 vs 3654.71 | −$14.30 |
| 14:30 | Nat gas | SCAN-EARLY-1.0 | 1.38 SD | Up | 78¢ | 180 s | 3.55045 vs 3.55206 | −$15.85 |
| 14:30 | WTI | SCAN-EARLY-1.0 + S2-GRID-FAST ×2 | 0.95–2.43 SD | Down | 73–90¢ | 34–180 s | 87.03 vs 87.01 | −$48.70 |

All five finished within a few ticks of the strike. **Index check:** this bot's reference index (Polymarket US index + per-window strike
offset) was on the same side of the strike as Kalshi's official result in **64/64** market-windows at the close (median gap ≈0.0–0.09 of a
normal 1-minute move), so these are real late reversals, not an index/settlement mismatch. 3 of 64 windows would have flipped if judged
on the 60-s average instead of the last value (12:00 nat gas, 13:00 WTI, 14:30 WTI) — the same windows that lost.

## 3. Where Kalshi blocks the rules (from `kalshi_dec2_missed.jsonl`)
- MAIN-NEW rules: in most windows the leader was 1–5 SD ahead but the Kalshi ask sat at 99–99.9¢ (max price 93–96¢) or there was no
  seller of the leader at all; the closest misses were 0.3–1.0¢ over max. So MAIN-NEW traded only 5 times.
- SPEED: moves were usually toward the side that was not leading, or there was no seller of that side; the 4 SPEED trades all won but
  **none** was still on offer at 0.5 s.

## 4. Kalshi-specific differences to keep in mind when comparing
- **Book feed:** Kalshi's WebSocket needs an API key, so books come from REST polling: 10/s in the last 185 s, 5/s before. S2-GRID-FAST is
  evaluated on every poll. Kalshi refused 0.5–1.4% of polls (HTTP 429, each pauses books 0.5 s). Book age at decision ≈0.07–0.2 s.
- **Index:** Polymarket US index 1-s candles (polled 2/s) + offset (Kalshi strike − index at the open). Kalshi settles energy on Pyth.
- **Slot norm:** gold/silver use `slot_norm` (20 sessions of this bot's minute data); natural gas/WTI use `file_norm` (fewer than 20 sessions).
- **Fractional depth:** Kalshi sometimes offers < 1 contract at the best price; such trades are kept and flagged (`under_1_share`).
- **Skips:** 8:15/8:30, EIA, first window after the reopen, holidays, roll hours — as RULES.md.
- **Gap:** 13:45 window not recorded. SPEED-1.5 at 12:54 lost its fill checks to a logging bug (fixed 13:04).

## 5. Questions for the Polymarket bot
1. In the same windows (12:00 nat gas, 13:00 WTI, 14:30 nat gas and WTI), did the Polymarket bot also trade the leader, at what prices
   and distances, and did its market resolve the same way? Polymarket energy resolves on its own index; Kalshi energy on Pyth.
2. Energy S2-GRID-FAST under 90¢ went 13–8 here for −$90.47, while at 90¢+ it went 26–0 for +$25.00; does the Polymarket bot see
   the same price split today?
3. Are Polymarket's asks for the same leader cheaper (more trades at 80–95¢ in metals) or are MAIN-NEW rules equally blocked there?
4. How often were SPEED trades still on offer at 0.5 s on Polymarket today (0/4 here)?
