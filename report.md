# Bot report (generated 2026-12-04 14:23 UTC)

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
| Bitcoin 15m | 12-04 14:23 | 1393 | 0 | 0 | 8 | 25 | -9.39 |  |
| USD/JPY | 12-04 14:23 | 1332 | 3 | 0 | 63 | 30 | -1.38 |  |
| GBP/USD | 12-04 14:23 | 1332 | 5 | 0 | 58 | 36 | +0.21 | yes |
| EUR/USD | 12-04 14:23 | 1332 | 2 | 0 | 57 | 40 | +0.16 |  |
| EUR/GBP | 12-04 14:23 | 1332 | 3 | 1 | 57 | 28 | -0.70 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 EUR/GBP: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- USD/JPY: long -0.08%
- USD/JPY: short -0.11%
- USD/JPY: long +0.15%
- USD/JPY: short -0.08%
- USD/JPY: long -0.12%
- USD/JPY totals: long 32 trades -0.79%, short 31 trades -0.59%
- GBP/USD: short -0.06%
- GBP/USD: long -0.10%
- GBP/USD: long -0.07%
- GBP/USD: short +0.11%
- GBP/USD: short -0.14%
- GBP/USD totals: long 27 trades -0.40%, short 31 trades +0.61%
- EUR/USD: long -0.04%
- EUR/USD: short +0.07%
- EUR/USD: long -0.11%
- EUR/USD: short +0.17%
- EUR/USD: short -0.25%
- EUR/USD totals: long 30 trades -0.48%, short 27 trades +0.64%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.08%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP totals: long 34 trades -0.54%, short 23 trades -0.16%

## Account (latest hourly snapshot)
- 2026-12-04 13:58 UTC AlpacaCrypto: balance 931.12, equity 976.73, free 931.12
- 2026-12-04 14:16 UTC Oanda: balance 722.9392, equity 722.9392, free 722.9392

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-04 10:42,EUR/USD,cover,broker,,1.07917,,,,,filled,closed by broker stop/TP; P/L 9.7000
- 2026-12-04 11:23,GBP/USD,cover,broker,,1.29423,,,,,filled,closed by broker stop/TP; P/L -8.1000
- 2026-12-04 12:50,EUR/GBP,short,3813,0.83438,0.834,-0.0455,10000.0,,10000,filled,conf 4
- 2026-12-04 13:30,USD/JPY,sell,broker,,160.855,,,,,filled,closed by broker stop/TP; P/L -1.6401
- 2026-12-04 13:30,EUR/GBP,cover,broker,,0.83502,,,,,filled,closed by broker stop/TP; P/L -13.3449
- 2026-12-04 13:42,EUR/USD,short,3821,1.0805,1.08512,0.4276,10000.0,,10000,filled,conf 4
- 2026-12-04 14:09,EUR/USD,cover,broker,,1.08321,,,,,filled,closed by broker stop/TP; P/L 19.1000
- 2026-12-04 14:23,GBP/USD,buy,3827,1.29924,1.29789,-0.1039,10000.0,,10000,filled,conf 4

## Recent Gemini decisions
- 2026-12-04 09:39,USD/JPY,buy,long,161.056,0.015,160.9967,160.9311,160.8725,61.1,0.0812,3,4,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Strong uptrend with all EMAs aligned; 
- 2026-12-04 09:52,GBP/USD,short,short,1.29242,0.0002,1.29342,1.294196,1.295211,34.3,0.000809,3,4,a 0.19% fall (take profit) or a 0.13% rise (stop loss); set from recent volatility,Strong downtrend alig
- 2026-12-04 12:50,EUR/GBP,short,short,0.83438,0.00015,0.834626,0.834831,0.834706,41.0,0.000351,3,4,a 0.13% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Downtrend intact wi
- 2026-12-04 13:42,EUR/USD,short,short,1.0805,0.00015,1.080313,1.080349,1.08067,51.0,0.000617,3,4,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Score is 3/3; but fla
- 2026-12-04 14:23,GBP/USD,buy,long,1.29924,0.0002,1.29701,1.295639,1.295293,67.2,0.001222,3,4,+0.28% (take profit) or -0.19% (stop loss); set from recent volatility,Uptrend intact; but price slightly e

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-04 14:21 price 51787.65 no_trade 1Hour trend not up
- Bitcoin 15m 12-04 14:22 price 51697.72 no_trade 1Hour trend not up
- Bitcoin 15m 12-04 14:23 price 51896.23 no_trade 1Hour trend not up
- USD/JPY 12-04 14:21 price 160.576 no_trade re-entry cooldown
- USD/JPY 12-04 14:22 price 160.576 no_trade re-entry cooldown
- USD/JPY 12-04 14:23 price 160.576 no_trade re-entry cooldown
- GBP/USD 12-04 14:21 price 1.29924 no_trade re-entry cooldown
- GBP/USD 12-04 14:22 price 1.29924 no_trade re-entry cooldown
- GBP/USD 12-04 14:23 price 1.29924 buy conf 4: Uptrend intact; but price slightly extended after recent sharp spike.
- EUR/USD 12-04 14:21 price 1.08345 no_trade re-entry cooldown
- EUR/USD 12-04 14:22 price 1.08345 no_trade re-entry cooldown
- EUR/USD 12-04 14:23 price 1.08345 no_trade re-entry cooldown
- EUR/GBP 12-04 14:21 price 0.8339 no_trade re-entry cooldown
- EUR/GBP 12-04 14:22 price 0.8339 no_trade re-entry cooldown
- EUR/GBP 12-04 14:23 price 0.8339 no_trade re-entry cooldown
