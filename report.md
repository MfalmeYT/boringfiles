# Bot report (generated 2026-12-10 16:30 UTC)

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
| Bitcoin 15m | 12-10 16:30 | 1436 | 2 | 0 | 16 | 25 | -19.52 |  |
| USD/JPY | 12-10 16:30 | 1375 | 4 | 0 | 76 | 33 | -1.02 | yes |
| GBP/USD | 12-10 16:30 | 1375 | 4 | 0 | 73 | 34 | -0.34 | yes |
| EUR/USD | 12-10 16:30 | 1375 | 5 | 0 | 73 | 34 | -0.55 | yes |
| EUR/GBP | 12-10 16:30 | 1375 | 4 | 0 | 68 | 25 | -1.16 |  |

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
- Bitcoin 15m: long -2.41%
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- USD/JPY: long +0.12%
- USD/JPY: long -0.06%
- USD/JPY: long +0.12%
- USD/JPY: short -0.05%
- USD/JPY: long -0.09%
- USD/JPY totals: long 42 trades -0.51%, short 34 trades -0.51%
- GBP/USD: long -0.07%
- GBP/USD: long -0.10%
- GBP/USD: long -0.20%
- GBP/USD: short +0.17%
- GBP/USD: long -0.11%
- GBP/USD totals: long 36 trades -1.00%, short 37 trades +0.66%
- EUR/USD: long -0.09%
- EUR/USD: short -0.17%
- EUR/USD: long -0.05%
- EUR/USD: short +0.17%
- EUR/USD: short -0.14%
- EUR/USD totals: long 38 trades -0.79%, short 35 trades +0.24%
- EUR/GBP: short +0.09%
- EUR/GBP: short -0.07%
- EUR/GBP: long -0.04%
- EUR/GBP: short -0.07%
- EUR/GBP: short -0.06%
- EUR/GBP totals: long 38 trades -0.81%, short 30 trades -0.35%

## Account (latest hourly snapshot)
- 2026-12-10 15:50 UTC Oanda: balance 614.1896, equity 623.8896, free 300.4246
- 2026-12-10 16:29 UTC AlpacaCrypto: balance 926.55, equity 972.73, free 926.55

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-10 13:30,USD/JPY,sell,broker,,161.047,,,,,filled,closed by broker stop/TP; P/L -9.2788
- 2026-12-10 13:30,EUR/USD,cover,broker,,1.0876,,,,,filled,closed by broker stop/TP; P/L -7.3000
- 2026-12-10 13:41,EUR/GBP,short,4430,0.83393,0.83385,-0.0096,10000.0,,10000,filled,conf 5
- 2026-12-10 14:29,EUR/GBP,cover,broker,,0.83445,,,,,filled,closed by broker stop/TP; P/L -7.8681
- 2026-12-10 14:51,GBP/USD,short,4438,1.29608,1.29594,-0.0108,5000.0,,5000,filled,conf 2
- 2026-12-10 15:08,Bitcoin 15m,sell,d89e4433-3c39-4aba-9029-2f164d1c4f3f,47422.7775,47387.21,-0.075,0.000908774,0.000908774,,filled,STOP LOSS (-2.1%)
- 2026-12-10 16:30,USD/JPY,buy,4444,161.596,161.611,0.0093,5000.0,,5000,filled,conf 4
- 2026-12-10 16:30,EUR/USD,short,4454,1.07941,1.07911,-0.0278,1250.0,,1250,filled,conf 4

## Recent Gemini decisions
- 2026-12-10 13:05,Bitcoin 15m,buy,long,48489.5,15.302,48232.422,48212.858,48546.467,57.1,238.397,2,4,+3.00% (take profit) or -2.00% (stop loss),Fresh EMA crossover supports upside despite price remaini
- 2026-12-10 13:41,EUR/GBP,short,short,0.83393,0.00013,0.834203,0.834204,0.834254,42.7,0.000302,3,5,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Fresh bearish cross
- 2026-12-10 14:51,GBP/USD,short,short,1.29608,0.00018,1.299428,1.30094,1.302203,21.9,0.001323,2,2,a 0.31% fall (take profit) or a 0.20% rise (stop loss); set from recent volatility,RSI 21.9 indicates h
- 2026-12-10 16:30,USD/JPY,buy,long,161.596,0.014,161.5614,161.4192,161.2648,65.3,0.1137,3,4,+0.21% (take profit) or -0.14% (stop loss); set from recent volatility,Strong trend alignment offset by neutr
- 2026-12-10 16:30,EUR/USD,short,short,1.07941,0.00014,1.080381,1.082425,1.084665,30.6,0.001276,3,4,a 0.35% fall (take profit) or a 0.24% rise (stop loss); set from recent volatility,Strong downtrend al

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-10 16:28 price 47530.83 no_trade score below 2
- Bitcoin 15m 12-10 16:29 price 47553.19 no_trade score below 2
- Bitcoin 15m 12-10 16:30 price 47568.53 no_trade score below 2
- USD/JPY 12-10 16:28 price 161.629 no_trade re-entry cooldown
- USD/JPY 12-10 16:29 price 161.629 no_trade re-entry cooldown
- USD/JPY 12-10 16:30 price 161.596 buy conf 4: Strong trend alignment offset by neutral consolidation and high RSI | 5000 units (
- GBP/USD 12-10 16:28 price 1.29487 holding SHORT 0.1%
- GBP/USD 12-10 16:29 price 1.29487 holding SHORT 0.1%
- GBP/USD 12-10 16:30 price 1.29453 holding SHORT 0.1%
- EUR/USD 12-10 16:28 price 1.07947 no_trade re-entry cooldown
- EUR/USD 12-10 16:29 price 1.07947 no_trade re-entry cooldown
- EUR/USD 12-10 16:30 price 1.07941 short conf 4: Strong downtrend aligns with short; but RSI near oversold risks bounce | 1250 unit
- EUR/GBP 12-10 16:28 price 0.83364 no_trade re-entry cooldown
- EUR/GBP 12-10 16:29 price 0.83364 no_trade re-entry cooldown
- EUR/GBP 12-10 16:30 price 0.83381 no_trade re-entry cooldown
