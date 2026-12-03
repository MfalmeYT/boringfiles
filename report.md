# Bot report (generated 2026-12-03 21:35 UTC)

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
| Bitcoin 15m | 12-03 21:35 | 1438 | 0 | 0 | 8 | 25 | -9.39 |  |
| USD/JPY | 12-03 21:35 | 1377 | 3 | 0 | 60 | 30 | -1.32 | yes |
| GBP/USD | 12-03 21:35 | 1377 | 4 | 0 | 55 | 36 | +0.31 |  |
| EUR/USD | 12-03 21:35 | 1377 | 2 | 0 | 55 | 40 | +0.24 | yes |
| EUR/GBP | 12-03 21:35 | 1377 | 3 | 0 | 54 | 26 | -0.78 |  |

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
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- USD/JPY: long +0.16%
- USD/JPY: long -0.17%
- USD/JPY: short +0.02%
- USD/JPY: long -0.08%
- USD/JPY: short -0.11%
- USD/JPY totals: long 30 trades -0.81%, short 30 trades -0.51%
- GBP/USD: short +0.12%
- GBP/USD: short +0.12%
- GBP/USD: short -0.08%
- GBP/USD: short -0.06%
- GBP/USD: long -0.10%
- GBP/USD totals: long 26 trades -0.33%, short 29 trades +0.64%
- EUR/USD: short -0.14%
- EUR/USD: short -0.04%
- EUR/USD: long -0.04%
- EUR/USD: short +0.07%
- EUR/USD: long -0.11%
- EUR/USD totals: long 30 trades -0.48%, short 25 trades +0.72%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.13%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.00%
- EUR/GBP totals: long 32 trades -0.70%, short 22 trades -0.08%

## Account (latest hourly snapshot)
- 2026-12-03 21:10 UTC AlpacaCrypto: balance 931.12, equity 976.64, free 931.12
- 2026-12-03 21:33 UTC Oanda: balance 690.2763, equity 686.4763, free 578.3053

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-03 13:00,EUR/USD,buy,3446,1.083,1.08308,0.0074,2500.0,,2500,filled,conf 4
- 2026-12-03 13:19,EUR/USD,sell,broker,,1.08182,,,,,filled,closed by broker stop/TP; P/L -3.1500
- 2026-12-03 14:35,USD/JPY,cover,broker,,160.565,,,,,filled,closed by broker stop/TP; P/L -1.8321
- 2026-12-03 15:45,GBP/USD,buy,3458,1.29776,1.29803,0.0208,2500.0,,2500,filled,conf 4
- 2026-12-03 17:45,GBP/USD,sell,3520,1.29642,1.29643,0.0008,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-03 17:49,EUR/USD,short,3524,1.08102,1.08111,0.0083,5000.0,,5000,filled,conf 4
- 2026-12-03 21:30,EUR/GBP,cover,3682,0.83422,0.83429,0.0084,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-03 21:35,USD/JPY,buy,3684,160.866,160.874,0.005,10000.0,,10000,filled,conf 4

## Recent Gemini decisions
- 2026-12-03 12:55,EUR/GBP,short,short,0.83418,0.00014,0.834431,0.834437,0.834192,45.4,0.000315,3,4,a 0.11% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Fresh EMA crossover
- 2026-12-03 13:00,EUR/USD,buy,long,1.083,0.00016,1.083102,1.082904,1.082914,51.8,0.000629,3,4,+0.17% (take profit) or -0.12% (stop loss); set from recent volatility,RSI balanced; price sandwiched betwe
- 2026-12-03 15:45,GBP/USD,buy,long,1.29776,0.00017,1.297576,1.297558,1.29789,51.5,0.000912,2,4,+0.21% (take profit) or -0.14% (stop loss); set from recent volatility,Fresh bullish crossover with neutra
- 2026-12-03 17:49,EUR/USD,short,short,1.08102,0.00015,1.081666,1.081892,1.082223,38.6,0.000642,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Strong trend alignm
- 2026-12-03 21:35,USD/JPY,buy,long,160.866,0.013,160.8223,160.7757,160.7233,61.2,0.076,3,4,+0.14% (take profit) or -0.09% (stop loss); set from recent volatility,Strong EMA alignment and trend; but mom

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-03 21:33 price 53843.56 no_trade 1Hour trend not up
- Bitcoin 15m 12-03 21:34 price 53839.42 no_trade 1Hour trend not up
- Bitcoin 15m 12-03 21:35 price 53832.46 no_trade 1Hour trend not up
- USD/JPY 12-03 21:33 price 160.866 no_trade Gemini cooldown
- USD/JPY 12-03 21:34 price 160.866 no_trade Gemini cooldown
- USD/JPY 12-03 21:35 price 160.866 buy conf 4: Strong EMA alignment and trend; but momentum is slowing near highs
- GBP/USD 12-03 21:33 price 1.2968 no_trade Gemini cooldown
- GBP/USD 12-03 21:34 price 1.2968 no_trade Gemini cooldown
- GBP/USD 12-03 21:35 price 1.2968 no_trade Gemini cooldown
- EUR/USD 12-03 21:33 price 1.08182 holding SHORT -0.1%
- EUR/USD 12-03 21:34 price 1.08182 holding SHORT -0.1%
- EUR/USD 12-03 21:35 price 1.08182 holding SHORT -0.1%
- EUR/GBP 12-03 21:33 price 0.83422 no_trade re-entry cooldown
- EUR/GBP 12-03 21:34 price 0.83422 no_trade re-entry cooldown
- EUR/GBP 12-03 21:35 price 0.83422 no_trade re-entry cooldown
