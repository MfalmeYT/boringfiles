# Bot report (generated 2026-12-04 09:39 UTC)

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
| Bitcoin 15m | 12-04 09:39 | 1398 | 0 | 0 | 8 | 25 | -9.39 |  |
| USD/JPY | 12-04 09:39 | 1337 | 4 | 0 | 62 | 31 | -1.25 | yes |
| GBP/USD | 12-04 09:39 | 1337 | 4 | 0 | 57 | 37 | +0.35 |  |
| EUR/USD | 12-04 09:39 | 1337 | 2 | 0 | 55 | 40 | +0.24 | yes |
| EUR/GBP | 12-04 09:39 | 1337 | 3 | 1 | 55 | 27 | -0.71 | yes |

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
- USD/JPY: short +0.02%
- USD/JPY: long -0.08%
- USD/JPY: short -0.11%
- USD/JPY: long +0.15%
- USD/JPY: short -0.08%
- USD/JPY totals: long 31 trades -0.66%, short 31 trades -0.59%
- GBP/USD: short -0.08%
- GBP/USD: short -0.06%
- GBP/USD: long -0.10%
- GBP/USD: long -0.07%
- GBP/USD: short +0.11%
- GBP/USD totals: long 27 trades -0.40%, short 30 trades +0.75%
- EUR/USD: short -0.14%
- EUR/USD: short -0.04%
- EUR/USD: long -0.04%
- EUR/USD: short +0.07%
- EUR/USD: long -0.11%
- EUR/USD totals: long 30 trades -0.48%, short 25 trades +0.72%
- EUR/GBP: short +0.13%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.06%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.08%
- EUR/GBP totals: long 33 trades -0.63%, short 22 trades -0.08%

## Account (latest hourly snapshot)
- 2026-12-04 09:03 UTC AlpacaCrypto: balance 931.12, equity 975.8, free 931.12
- 2026-12-04 09:21 UTC Oanda: balance 707.4996, equity 716.9283, free 68.4943

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-04 01:57,USD/JPY,sell,broker,,161.104,,,,,filled,closed by broker stop/TP; P/L 14.1332
- 2026-12-04 03:17,GBP/USD,short,3731,1.29604,1.29612,0.0062,5000.0,,5000,filled,conf 4
- 2026-12-04 05:35,USD/JPY,short,3739,160.746,160.723,-0.0143,5000.0,,5000,filled,conf 4
- 2026-12-04 05:35,EUR/GBP,sell,broker,,0.83461,,,,,filled,closed by broker stop/TP; P/L 0.9458
- 2026-12-04 05:37,GBP/USD,cover,broker,,1.29467,,,,,filled,closed by broker stop/TP; P/L 7.2500
- 2026-12-04 06:39,USD/JPY,cover,broker,,160.87,,,,,filled,closed by broker stop/TP; P/L -4.6148
- 2026-12-04 08:35,EUR/GBP,buy,3747,0.83508,0.83506,-0.0024,10000.0,,10000,filled,conf 4
- 2026-12-04 09:39,USD/JPY,buy,3797,161.056,161.064,0.005,1250.0,,1250,filled,conf 4

## Recent Gemini decisions
- 2026-12-04 00:30,EUR/GBP,buy,long,0.83398,0.00013,0.833947,0.83392,0.833931,52.6,0.000198,3,3,+0.07% (take profit) or -0.05% (stop loss); set from recent volatility,Price is flat with zero momentum; m
- 2026-12-04 03:17,GBP/USD,short,short,1.29604,0.00018,1.296262,1.296465,1.296797,41.9,0.000468,3,4,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Downtrend intact wi
- 2026-12-04 05:35,USD/JPY,short,short,160.746,0.016,160.8162,160.8474,160.8303,40.2,0.0731,3,4,a 0.14% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Downtrend intact with h
- 2026-12-04 08:35,EUR/GBP,buy,long,0.83508,0.00014,0.83497,0.834733,0.834427,63.2,0.000253,3,4,+0.09% (take profit) or -0.06% (stop loss); set from recent volatility,Uptrend intact with good alignment;
- 2026-12-04 09:39,USD/JPY,buy,long,161.056,0.015,160.9967,160.9311,160.8725,61.1,0.0812,3,4,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Strong uptrend with all EMAs aligned; 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-04 09:37 price 50847.74 no_trade score below 2
- Bitcoin 15m 12-04 09:38 price 50936.05 no_trade score below 2
- Bitcoin 15m 12-04 09:39 price 51011.07 no_trade score below 2
- USD/JPY 12-04 09:37 price 161.056 no_trade re-entry cooldown
- USD/JPY 12-04 09:38 price 161.056 no_trade re-entry cooldown
- USD/JPY 12-04 09:39 price 161.056 buy conf 4: Strong uptrend with all EMAs aligned; but lack of fresh momentum. | 1250 units (re
- GBP/USD 12-04 09:37 price 1.29264 no_trade no margin for a trade (balance 707; free margin 71)
- GBP/USD 12-04 09:38 price 1.29264 no_trade Gemini cooldown
- GBP/USD 12-04 09:39 price 1.29264 no_trade max 3 open positions reached
- EUR/USD 12-04 09:37 price 1.08018 holding SHORT 0.1%
- EUR/USD 12-04 09:38 price 1.08018 holding SHORT 0.1%
- EUR/USD 12-04 09:39 price 1.08018 holding SHORT 0.1%
- EUR/GBP 12-04 09:37 price 0.83565 holding 0.1%
- EUR/GBP 12-04 09:38 price 0.83565 holding 0.1%
- EUR/GBP 12-04 09:39 price 0.83565 holding 0.1%
