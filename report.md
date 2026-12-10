# Bot report (generated 2026-12-10 12:00 UTC)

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
| Bitcoin 15m | 12-10 12:00 | 1438 | 2 | 0 | 15 | 27 | -16.82 |  |
| USD/JPY | 12-10 12:00 | 1377 | 3 | 0 | 75 | 33 | -0.93 | yes |
| GBP/USD | 12-10 12:00 | 1377 | 4 | 0 | 73 | 34 | -0.34 |  |
| EUR/USD | 12-10 12:00 | 1377 | 5 | 0 | 72 | 35 | -0.41 | yes |
| EUR/GBP | 12-10 12:00 | 1377 | 3 | 0 | 67 | 25 | -1.10 |  |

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
- Bitcoin 15m: long -2.55%
- Bitcoin 15m: long -2.41%
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- USD/JPY: long +0.13%
- USD/JPY: long +0.12%
- USD/JPY: long -0.06%
- USD/JPY: long +0.12%
- USD/JPY: short -0.05%
- USD/JPY totals: long 41 trades -0.42%, short 34 trades -0.51%
- GBP/USD: long -0.07%
- GBP/USD: long -0.10%
- GBP/USD: long -0.20%
- GBP/USD: short +0.17%
- GBP/USD: long -0.11%
- GBP/USD totals: long 36 trades -1.00%, short 37 trades +0.66%
- EUR/USD: short -0.06%
- EUR/USD: long -0.09%
- EUR/USD: short -0.17%
- EUR/USD: long -0.05%
- EUR/USD: short +0.17%
- EUR/USD totals: long 38 trades -0.79%, short 34 trades +0.38%
- EUR/GBP: short -0.01%
- EUR/GBP: short +0.09%
- EUR/GBP: short -0.07%
- EUR/GBP: long -0.04%
- EUR/GBP: short -0.07%
- EUR/GBP totals: long 38 trades -0.81%, short 29 trades -0.29%

## Account (latest hourly snapshot)
- 2026-12-10 11:34 UTC AlpacaCrypto: balance 927.73, equity 973.76, free 927.73
- 2026-12-10 11:52 UTC Oanda: balance 638.6365, equity 638.6365, free 638.6365

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-10 08:16,EUR/USD,cover,broker,,1.08531,,,,,filled,closed by broker stop/TP; P/L 18.4000
- 2026-12-10 08:30,USD/JPY,cover,4370,161.124,161.148,0.0149,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-10 10:15,EUR/GBP,short,4372,0.83354,0.83352,-0.0024,10000.0,,10000,filled,conf 4
- 2026-12-10 10:40,EUR/GBP,cover,broker,,0.83409,,,,,filled,closed by broker stop/TP; P/L -7.5040
- 2026-12-10 11:13,GBP/USD,buy,4378,1.30343,1.30347,0.0031,10000.0,,10000,filled,conf 4
- 2026-12-10 11:51,GBP/USD,sell,broker,,1.30202,,,,,filled,closed by broker stop/TP; P/L -14.5000
- 2026-12-10 12:00,USD/JPY,buy,4416,161.195,161.195,0.0,10000.0,,10000,filled,conf 4
- 2026-12-10 12:00,EUR/USD,short,4422,1.08611,1.08614,0.0028,5000.0,,5000,filled,conf 4

## Recent Gemini decisions
- 2026-12-10 07:30,EUR/USD,short,short,1.08721,0.00014,1.08788,1.088026,1.087987,40.6,0.00061,3,5,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Fresh EMA crossover a
- 2026-12-10 10:15,EUR/GBP,short,short,0.83354,0.00011,0.833784,0.83406,0.834254,35.1,0.00028,3,4,a 0.10% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Strong trend alignmen
- 2026-12-10 11:13,GBP/USD,buy,long,1.30343,0.00015,1.303236,1.303151,1.303369,52.8,0.000723,3,4,+0.17% (take profit) or -0.11% (stop loss); set from recent volatility,Crossover is fresh and RSI is bala
- 2026-12-10 12:00,USD/JPY,buy,long,161.195,0.014,161.1403,161.1045,161.0878,61.8,0.0705,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Bullish alignment and momentum; but pr
- 2026-12-10 12:00,EUR/USD,short,short,1.08611,0.00014,1.086727,1.086849,1.087226,41.5,0.000721,3,4,a 0.20% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Downtrend intact wi

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-10 11:58 price 48234.43 no_trade score below 2
- Bitcoin 15m 12-10 11:59 price 48250.41 no_trade score below 2
- Bitcoin 15m 12-10 12:00 price 48228.01 no_trade score below 2
- USD/JPY 12-10 11:58 price 161.142 no_trade Gemini cooldown
- USD/JPY 12-10 11:59 price 161.142 no_trade Gemini cooldown
- USD/JPY 12-10 12:00 price 161.195 buy conf 4: Bullish alignment and momentum; but price is near recent resistance.
- GBP/USD 12-10 11:58 price 1.30271 no_trade re-entry cooldown
- GBP/USD 12-10 11:59 price 1.30271 no_trade re-entry cooldown
- GBP/USD 12-10 12:00 price 1.30167 no_trade re-entry cooldown
- EUR/USD 12-10 11:58 price 1.08688 no_trade Gemini cooldown
- EUR/USD 12-10 11:59 price 1.08688 no_trade Gemini cooldown
- EUR/USD 12-10 12:00 price 1.08611 short conf 4: Downtrend intact with favorable EMAs and RSI; though recent momentum stalled | 500
- EUR/GBP 12-10 11:58 price 0.83432 no_trade re-entry cooldown
- EUR/GBP 12-10 11:59 price 0.83432 no_trade re-entry cooldown
- EUR/GBP 12-10 12:00 price 0.8344 no_trade re-entry cooldown
