# Bot report (generated 2026-12-15 23:00 UTC)

## Settings (read from trader.py)
- trading enabled: True; shorting enabled: True; max open positions: 3
- entry needs 2 of 3 checks (EMA 9/21/50, RSI 45-70; short = mirror) plus Gemini confidence 1-6; model gemini-3.6-flash
- Bitcoin 15m (on): alpaca, 15Min candles, stop 2.0% / target 3.0%, size $45, min confidence 3, min hold 30 min, re-entry pause 120 min, signal exit OFF, time stop 48h, 1Hour trend filter, pause 12h after 3 losses, long only
- USD/JPY (on): oanda, M15 candles, ATR stop 2.0x / target 3.0x, size 10000 units, min confidence 2, min hold 90 min, re-entry pause 180 min, signal exit on, long and short
- GBP/USD (on): oanda, M15 candles, ATR stop 2.0x / target 3.0x, size 10000 units, min confidence 2, min hold 90 min, re-entry pause 180 min, signal exit on, long and short
- EUR/USD (on): oanda, M15 candles, ATR stop 2.0x / target 3.0x, size 10000 units, min confidence 2, min hold 90 min, re-entry pause 180 min, signal exit on, long and short
- EUR/GBP (on): oanda, M15 candles, ATR stop 2.0x / target 3.0x, size 10000 units, min confidence 2, min hold 90 min, re-entry pause 180 min, signal exit on, long and short

## Markets (last 24h unless noted)

| market | last run UTC | runs | entries | errors | closed trades (all time) | win % | total % after fees | open |
|---|---|---|---|---|---|---|---|---|
| Bitcoin 15m | 12-15 23:00 | 1436 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-15 23:00 | 1377 | 4 | 0 | 89 | 30 | -1.46 | yes |
| GBP/USD | 12-15 23:00 | 1377 | 3 | 0 | 84 | 36 | +0.28 | yes |
| EUR/USD | 12-15 23:00 | 1377 | 4 | 0 | 83 | 36 | -0.28 | yes |
| EUR/GBP | 12-15 23:00 | 1377 | 4 | 0 | 79 | 25 | -1.35 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- none

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- USD/JPY: short -0.11%
- USD/JPY: short -0.05%
- USD/JPY: short -0.04%
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY totals: long 48 trades -0.78%, short 41 trades -0.68%
- GBP/USD: short +0.19%
- GBP/USD: short +0.19%
- GBP/USD: short +0.25%
- GBP/USD: short +0.16%
- GBP/USD: short -0.09%
- GBP/USD totals: long 38 trades -1.19%, short 46 trades +1.47%
- EUR/USD: short -0.08%
- EUR/USD: short +0.21%
- EUR/USD: long -0.06%
- EUR/USD: short -0.09%
- EUR/USD: long +0.19%
- EUR/USD totals: long 41 trades -0.81%, short 42 trades +0.53%
- EUR/GBP: long -0.06%
- EUR/GBP: long -0.03%
- EUR/GBP: long -0.06%
- EUR/GBP: long +0.13%
- EUR/GBP: long -0.11%
- EUR/GBP totals: long 47 trades -1.02%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-15 22:13 UTC AlpacaCrypto: balance 926.62, equity 972.17, free 926.62
- 2026-12-15 22:49 UTC Oanda: balance 605.2806, equity 604.7782, free 542.2782

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-15 15:41,EUR/USD,buy,5204,1.0747,1.07477,0.0065,10000.0,,10000,filled,conf 4
- 2026-12-15 15:57,GBP/USD,cover,broker,,1.28434,,,,,filled,closed by broker stop/TP; P/L -8.1000
- 2026-12-15 17:11,EUR/USD,sell,broker,,1.0767,,,,,filled,closed by broker stop/TP; P/L 19.3000
- 2026-12-15 17:50,EUR/GBP,buy,5212,0.838,0.83802,0.0024,10000.0,,10000,filled,conf 4
- 2026-12-15 17:51,USD/JPY,short,5222,161.742,161.773,0.0192,1250.0,,1250,filled,conf 4
- 2026-12-15 23:00,GBP/USD,buy,5399,1.28484,1.28483,-0.0008,5000.0,,5000,filled,conf 4
- 2026-12-15 23:00,EUR/USD,short,5403,1.07636,1.07629,-0.0065,10000.0,,10000,filled,conf 4
- 2026-12-15 23:00,EUR/GBP,sell,broker,,0.83704,,,,,filled,closed by broker stop/TP; P/L -12.7144

## Recent Gemini decisions
- 2026-12-15 15:41,EUR/USD,buy,long,1.0747,0.00014,1.074446,1.074056,1.073902,59.9,0.000647,3,4,+0.18% (take profit) or -0.12% (stop loss); set from recent volatility,Price pulled back above key EMAs wi
- 2026-12-15 17:50,EUR/GBP,buy,long,0.838,0.0001,0.837722,0.837493,0.837083,61.5,0.000371,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Bullish alignment and momentum; but p
- 2026-12-15 17:51,USD/JPY,short,short,161.742,0.012,161.878,161.9209,161.9099,30.1,0.0746,3,4,a 0.14% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Strong downtrend intact;
- 2026-12-15 23:00,GBP/USD,buy,long,1.28484,0.00027,1.284728,1.284686,1.284343,53.3,0.000533,3,4,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Weak momentum and flat EMAs offset
- 2026-12-15 23:00,EUR/USD,short,short,1.07636,0.00014,1.07651,1.076514,1.075826,49.7,0.000426,2,4,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Fresh EMA crossover 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-15 22:58 price 45030.18 no_trade score below 2
- Bitcoin 15m 12-15 22:59 price 45037.67 no_trade score below 2
- Bitcoin 15m 12-15 23:00 price 45012.72 no_trade score below 2
- USD/JPY 12-15 21:57 price 161.81 holding SHORT -0.0%
- USD/JPY 12-15 21:58 price 161.81 holding SHORT -0.0%
- USD/JPY 12-15 23:00 price 161.767 holding SHORT 0.0%
- GBP/USD 12-15 21:57 price 1.28442 no_trade no margin for a trade (balance 619; free margin 13)
- GBP/USD 12-15 21:58 price 1.28442 no_trade Gemini cooldown
- GBP/USD 12-15 23:00 price 1.28484 buy conf 4: Weak momentum and flat EMAs offset positive trend alignment. | 5000 units (reduced
- EUR/USD 12-15 21:57 price 1.0764 no_trade Gemini cooldown
- EUR/USD 12-15 21:58 price 1.0764 no_trade Gemini cooldown
- EUR/USD 12-15 23:00 price 1.07636 short conf 4: Fresh EMA crossover supports short; but price remains above EMA50.
- EUR/GBP 12-15 21:57 price 0.83804 holding 0.0%
- EUR/GBP 12-15 21:58 price 0.83804 holding 0.0%
- EUR/GBP 12-15 23:00 price 0.83704 sell closed by broker stop/TP; P/L -12.7144
