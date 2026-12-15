# Bot report (generated 2026-12-15 17:51 UTC)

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
| Bitcoin 15m | 12-15 17:51 | 1438 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-15 17:51 | 1377 | 5 | 0 | 89 | 30 | -1.46 | yes |
| GBP/USD | 12-15 17:51 | 1377 | 2 | 0 | 84 | 36 | +0.28 |  |
| EUR/USD | 12-15 17:51 | 1377 | 3 | 0 | 83 | 36 | -0.28 |  |
| EUR/GBP | 12-15 17:51 | 1377 | 4 | 0 | 78 | 26 | -1.23 | yes |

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
- EUR/GBP: long -0.05%
- EUR/GBP: long -0.06%
- EUR/GBP: long -0.03%
- EUR/GBP: long -0.06%
- EUR/GBP: long +0.13%
- EUR/GBP totals: long 46 trades -0.90%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-15 16:55 UTC Oanda: balance 599.6252, equity 612.3252, free 397.0892
- 2026-12-15 17:18 UTC AlpacaCrypto: balance 926.62, equity 972.16, free 926.62

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-15 14:50,EUR/GBP,sell,broker,,0.8382,,,,,filled,closed by broker stop/TP; P/L 6.3528
- 2026-12-15 14:51,USD/JPY,sell,broker,,161.897,,,,,filled,closed by broker stop/TP; P/L -3.7118
- 2026-12-15 15:05,GBP/USD,short,5200,1.28318,1.28272,-0.0358,5000.0,,5000,filled,conf 2
- 2026-12-15 15:41,EUR/USD,buy,5204,1.0747,1.07477,0.0065,10000.0,,10000,filled,conf 4
- 2026-12-15 15:57,GBP/USD,cover,broker,,1.28434,,,,,filled,closed by broker stop/TP; P/L -8.1000
- 2026-12-15 17:11,EUR/USD,sell,broker,,1.0767,,,,,filled,closed by broker stop/TP; P/L 19.3000
- 2026-12-15 17:50,EUR/GBP,buy,5212,0.838,0.83802,0.0024,10000.0,,10000,filled,conf 4
- 2026-12-15 17:51,USD/JPY,short,5222,161.742,161.773,0.0192,1250.0,,1250,filled,conf 4

## Recent Gemini decisions
- 2026-12-15 14:00,USD/JPY,buy,long,162.034,0.012,162.0106,161.9575,161.8989,61.3,0.0593,3,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Bullish EMA alignment but tight stops 
- 2026-12-15 15:05,GBP/USD,short,short,1.28318,0.00015,1.282583,1.282716,1.283315,53.3,0.000778,3,2,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Price is rising wit
- 2026-12-15 15:41,EUR/USD,buy,long,1.0747,0.00014,1.074446,1.074056,1.073902,59.9,0.000647,3,4,+0.18% (take profit) or -0.12% (stop loss); set from recent volatility,Price pulled back above key EMAs wi
- 2026-12-15 17:50,EUR/GBP,buy,long,0.838,0.0001,0.837722,0.837493,0.837083,61.5,0.000371,3,4,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Bullish alignment and momentum; but p
- 2026-12-15 17:51,USD/JPY,short,short,161.742,0.012,161.878,161.9209,161.9099,30.1,0.0746,3,4,a 0.14% fall (take profit) or a 0.09% rise (stop loss); set from recent volatility,Strong downtrend intact;

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-15 17:49 price 45092.48 no_trade score below 2
- Bitcoin 15m 12-15 17:50 price 45114.24 no_trade score below 2
- Bitcoin 15m 12-15 17:51 price 45067.88 no_trade score below 2
- USD/JPY 12-15 17:49 price 161.742 no_trade re-entry cooldown
- USD/JPY 12-15 17:50 price 161.742 no_trade re-entry cooldown
- USD/JPY 12-15 17:51 price 161.742 short conf 4: Strong downtrend intact; but RSI near 30 suggests potential oversold bounce | 1250
- GBP/USD 12-15 17:49 price 1.285 no_trade re-entry cooldown
- GBP/USD 12-15 17:50 price 1.285 no_trade re-entry cooldown
- GBP/USD 12-15 17:51 price 1.285 no_trade re-entry cooldown
- EUR/USD 12-15 17:49 price 1.07686 no_trade re-entry cooldown
- EUR/USD 12-15 17:50 price 1.07686 no_trade re-entry cooldown
- EUR/USD 12-15 17:51 price 1.07686 no_trade re-entry cooldown
- EUR/GBP 12-15 17:49 price 0.838 no_trade re-entry cooldown
- EUR/GBP 12-15 17:50 price 0.838 buy conf 4: Bullish alignment and momentum; but price is consolidation-bound without recent cr
- EUR/GBP 12-15 17:51 price 0.838 holding -0.0%
