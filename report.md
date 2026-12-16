# Bot report (generated 2026-12-16 05:11 UTC)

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
| Bitcoin 15m | 12-16 05:11 | 1436 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-16 05:11 | 1377 | 3 | 0 | 90 | 30 | -1.55 |  |
| GBP/USD | 12-16 05:11 | 1377 | 4 | 0 | 85 | 35 | +0.19 | yes |
| EUR/USD | 12-16 05:11 | 1377 | 5 | 0 | 84 | 37 | -0.15 | yes |
| EUR/GBP | 12-16 05:11 | 1377 | 4 | 0 | 80 | 25 | -1.40 |  |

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
- USD/JPY: short -0.05%
- USD/JPY: short -0.04%
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY: short -0.09%
- USD/JPY totals: long 48 trades -0.78%, short 42 trades -0.77%
- GBP/USD: short +0.19%
- GBP/USD: short +0.25%
- GBP/USD: short +0.16%
- GBP/USD: short -0.09%
- GBP/USD: long -0.08%
- GBP/USD totals: long 39 trades -1.28%, short 46 trades +1.47%
- EUR/USD: short +0.21%
- EUR/USD: long -0.06%
- EUR/USD: short -0.09%
- EUR/USD: long +0.19%
- EUR/USD: short +0.13%
- EUR/USD totals: long 41 trades -0.81%, short 43 trades +0.65%
- EUR/GBP: long -0.03%
- EUR/GBP: long -0.06%
- EUR/GBP: long +0.13%
- EUR/GBP: long -0.11%
- EUR/GBP: long -0.05%
- EUR/GBP totals: long 48 trades -1.07%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-16 04:43 UTC Oanda: balance 609.0520, equity 611.8020, free 291.3845
- 2026-12-16 05:06 UTC AlpacaCrypto: balance 926.62, equity 971.86, free 926.62

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-15 23:00,EUR/GBP,sell,broker,,0.83704,,,,,filled,closed by broker stop/TP; P/L -12.7144
- 2026-12-16 00:00,GBP/USD,sell,broker,,1.28376,,,,,filled,closed by broker stop/TP; P/L -5.3500
- 2026-12-16 02:00,EUR/GBP,buy,5411,0.83821,0.83826,0.006,5000.0,,5000,filled,conf 4
- 2026-12-16 02:11,EUR/USD,cover,broker,,1.07497,,,,,filled,closed by broker stop/TP; P/L 13.2000
- 2026-12-16 02:37,EUR/GBP,sell,broker,,0.83777,,,,,filled,closed by broker stop/TP; P/L -3.1739
- 2026-12-16 02:45,USD/JPY,cover,5421,161.886,161.889,0.0019,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-16 03:00,GBP/USD,short,5425,1.28256,1.28239,-0.0133,5000.0,,5000,filled,conf 4
- 2026-12-16 05:11,EUR/USD,short,5429,1.07422,1.07409,-0.0121,10000.0,,10000,filled,conf 4

## Recent Gemini decisions
- 2026-12-15 23:00,GBP/USD,buy,long,1.28484,0.00027,1.284728,1.284686,1.284343,53.3,0.000533,3,4,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Weak momentum and flat EMAs offset
- 2026-12-15 23:00,EUR/USD,short,short,1.07636,0.00014,1.07651,1.076514,1.075826,49.7,0.000426,2,4,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Fresh EMA crossover 
- 2026-12-16 02:00,EUR/GBP,buy,long,0.83821,0.00012,0.838183,0.838098,0.837842,54.9,0.000245,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Bullish alignment and score 3; but
- 2026-12-16 03:00,GBP/USD,short,short,1.28256,0.00017,1.282995,1.283573,1.283899,32.4,0.000507,3,4,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Downtrend intact bu
- 2026-12-16 05:11,EUR/USD,short,short,1.07422,0.00015,1.074351,1.074885,1.075295,33.4,0.000369,3,4,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Bearish trend align

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-16 05:09 price 45105.41 no_trade 1Hour trend not up
- Bitcoin 15m 12-16 05:10 price 45058.15 no_trade 1Hour trend not up
- Bitcoin 15m 12-16 05:11 price 45043.41 no_trade 1Hour trend not up
- USD/JPY 12-16 05:09 price 162.003 no_trade re-entry cooldown
- USD/JPY 12-16 05:10 price 162.003 no_trade re-entry cooldown
- USD/JPY 12-16 05:11 price 162.003 no_trade re-entry cooldown
- GBP/USD 12-16 05:09 price 1.28176 holding SHORT 0.0%
- GBP/USD 12-16 05:10 price 1.28176 holding SHORT 0.0%
- GBP/USD 12-16 05:11 price 1.28176 holding SHORT 0.0%
- EUR/USD 12-16 05:09 price 1.07422 no_trade re-entry cooldown
- EUR/USD 12-16 05:10 price 1.07422 no_trade re-entry cooldown
- EUR/USD 12-16 05:11 price 1.07422 short conf 4: Bearish trend alignment supported by indicators; though low RSI suggests potential
- EUR/GBP 12-16 05:09 price 0.83808 no_trade no long or short setup
- EUR/GBP 12-16 05:10 price 0.83808 no_trade no long or short setup
- EUR/GBP 12-16 05:11 price 0.83808 no_trade no long or short setup
