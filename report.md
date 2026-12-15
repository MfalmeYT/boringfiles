# Bot report (generated 2026-12-15 07:22 UTC)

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
| Bitcoin 15m | 12-15 07:22 | 1440 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-15 07:22 | 1379 | 4 | 0 | 87 | 31 | -1.35 |  |
| GBP/USD | 12-15 07:22 | 1379 | 3 | 0 | 82 | 35 | +0.21 |  |
| EUR/USD | 12-15 07:22 | 1379 | 3 | 0 | 80 | 36 | -0.32 |  |
| EUR/GBP | 12-15 07:22 | 1379 | 3 | 0 | 76 | 25 | -1.31 |  |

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
- USD/JPY: long +0.11%
- USD/JPY: long -0.02%
- USD/JPY: short -0.11%
- USD/JPY: short -0.05%
- USD/JPY: short -0.04%
- USD/JPY totals: long 47 trades -0.70%, short 40 trades -0.65%
- GBP/USD: long -0.06%
- GBP/USD: short -0.07%
- GBP/USD: short +0.19%
- GBP/USD: short +0.19%
- GBP/USD: short +0.25%
- GBP/USD totals: long 38 trades -1.19%, short 44 trades +1.40%
- EUR/USD: short +0.13%
- EUR/USD: short -0.06%
- EUR/USD: short +0.13%
- EUR/USD: short -0.08%
- EUR/USD: short +0.21%
- EUR/USD totals: long 39 trades -0.93%, short 41 trades +0.62%
- EUR/GBP: short +0.02%
- EUR/GBP: long -0.03%
- EUR/GBP: long -0.05%
- EUR/GBP: long -0.06%
- EUR/GBP: long -0.03%
- EUR/GBP totals: long 44 trades -0.97%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-15 06:29 UTC AlpacaCrypto: balance 926.62, equity 971.51, free 926.62
- 2026-12-15 07:05 UTC Oanda: balance 623.3151, equity 623.3151, free 623.3151

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-14 23:00,USD/JPY,short,5102,161.777,161.808,0.0192,1250.0,,1250,filled,conf 4
- 2026-12-15 00:30,USD/JPY,cover,5108,161.856,161.861,0.0031,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-15 00:31,EUR/GBP,buy,5116,0.83623,0.83623,0.0,1250.0,,1250,filled,conf 4
- 2026-12-15 04:45,EUR/GBP,sell,5122,0.83602,0.83597,-0.006,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-15 04:46,USD/JPY,short,5130,161.803,161.802,-0.0006,1250.0,,1250,filled,conf 3
- 2026-12-15 06:10,GBP/USD,cover,broker,,1.28348,,,,,filled,closed by broker stop/TP; P/L 13.1500
- 2026-12-15 06:10,EUR/USD,cover,broker,,1.07235,,,,,filled,closed by broker stop/TP; P/L 18.9000
- 2026-12-15 06:16,USD/JPY,cover,5140,161.864,161.877,0.008,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)

## Recent Gemini decisions
- 2026-12-14 15:50,EUR/USD,short,short,1.07456,0.00014,1.075116,1.075558,1.076395,33.9,0.000638,3,4,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Strong downtrend in
- 2026-12-14 17:32,USD/JPY,short,short,161.71,0.016,161.8005,161.8218,161.7621,38.3,0.0727,3,5,a 0.13% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Strong bearish alignment
- 2026-12-14 23:00,USD/JPY,short,short,161.777,0.012,161.7836,161.7938,161.7796,47.3,0.0467,3,4,a 0.09% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Solid indicator alignme
- 2026-12-15 00:31,EUR/GBP,buy,long,0.83623,0.0001,0.836143,0.836095,0.835867,57.5,0.000201,3,4,+0.07% (take profit) or -0.05% (stop loss); set from recent volatility,Slight bullish bias; but extremely 
- 2026-12-15 04:46,USD/JPY,short,short,161.803,0.012,161.7813,161.7945,161.7945,50.7,0.059,2,3,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Price above both slow EM

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-15 07:20 price 44190.69 no_trade score below 2
- Bitcoin 15m 12-15 07:21 price 44085.27 no_trade score below 2
- Bitcoin 15m 12-15 07:22 price 44103.55 no_trade score below 2
- USD/JPY 12-15 07:20 price 161.944 no_trade re-entry cooldown
- USD/JPY 12-15 07:21 price 161.944 no_trade re-entry cooldown
- USD/JPY 12-15 07:22 price 161.944 no_trade re-entry cooldown
- GBP/USD 12-15 07:20 price 1.28277 no_trade re-entry cooldown
- GBP/USD 12-15 07:21 price 1.28277 no_trade re-entry cooldown
- GBP/USD 12-15 07:22 price 1.28277 no_trade re-entry cooldown
- EUR/USD 12-15 07:20 price 1.07321 no_trade re-entry cooldown
- EUR/USD 12-15 07:21 price 1.07321 no_trade re-entry cooldown
- EUR/USD 12-15 07:22 price 1.07321 no_trade re-entry cooldown
- EUR/GBP 12-15 07:20 price 0.83665 no_trade no long or short setup
- EUR/GBP 12-15 07:21 price 0.83665 no_trade no long or short setup
- EUR/GBP 12-15 07:22 price 0.83665 no_trade no long or short setup
