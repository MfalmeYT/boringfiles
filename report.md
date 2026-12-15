# Bot report (generated 2026-12-15 15:05 UTC)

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
| Bitcoin 15m | 12-15 15:05 | 1438 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-15 15:05 | 1377 | 5 | 0 | 89 | 30 | -1.46 |  |
| GBP/USD | 12-15 15:05 | 1377 | 3 | 0 | 83 | 36 | +0.37 | yes |
| EUR/USD | 12-15 15:05 | 1377 | 3 | 0 | 82 | 35 | -0.47 |  |
| EUR/GBP | 12-15 15:05 | 1377 | 3 | 0 | 78 | 26 | -1.23 |  |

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
- GBP/USD: short -0.07%
- GBP/USD: short +0.19%
- GBP/USD: short +0.19%
- GBP/USD: short +0.25%
- GBP/USD: short +0.16%
- GBP/USD totals: long 38 trades -1.19%, short 45 trades +1.56%
- EUR/USD: short +0.13%
- EUR/USD: short -0.08%
- EUR/USD: short +0.21%
- EUR/USD: long -0.06%
- EUR/USD: short -0.09%
- EUR/USD totals: long 40 trades -0.99%, short 42 trades +0.53%
- EUR/GBP: long -0.05%
- EUR/GBP: long -0.06%
- EUR/GBP: long -0.03%
- EUR/GBP: long -0.06%
- EUR/GBP: long +0.13%
- EUR/GBP totals: long 46 trades -0.90%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-15 14:21 UTC AlpacaCrypto: balance 926.62, equity 971.84, free 926.62
- 2026-12-15 14:57 UTC Oanda: balance 607.7252, equity 607.7252, free 607.7252

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-15 11:29,EUR/GBP,buy,5176,0.83709,0.8372,0.0131,5000.0,,5000,filled,conf 4
- 2026-12-15 12:05,GBP/USD,cover,broker,,1.28144,,,,,filled,closed by broker stop/TP; P/L 11.0000
- 2026-12-15 12:22,EUR/USD,short,5182,1.0727,1.0726,-0.0093,10000.0,,10000,filled,conf 5
- 2026-12-15 12:41,EUR/USD,cover,broker,,1.0737,,,,,filled,closed by broker stop/TP; P/L -11.0000
- 2026-12-15 14:00,USD/JPY,buy,5190,162.034,162.016,-0.0111,5000.0,,5000,filled,conf 4
- 2026-12-15 14:50,EUR/GBP,sell,broker,,0.8382,,,,,filled,closed by broker stop/TP; P/L 6.3528
- 2026-12-15 14:51,USD/JPY,sell,broker,,161.897,,,,,filled,closed by broker stop/TP; P/L -3.7118
- 2026-12-15 15:05,GBP/USD,short,5200,1.28318,1.28272,-0.0358,5000.0,,5000,filled,conf 2

## Recent Gemini decisions
- 2026-12-15 09:16,USD/JPY,short,short,161.826,0.012,161.8267,161.8299,161.8229,49.7,0.0585,2,4,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Fresh EMA crossover and
- 2026-12-15 11:29,EUR/GBP,buy,long,0.83709,8e-05,0.83675,0.836566,0.836328,63.8,0.000344,3,4,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Bullish alignment across EMAs and RSI
- 2026-12-15 12:22,EUR/USD,short,short,1.0727,0.00014,1.073465,1.07361,1.073787,36.4,0.000538,3,5,a 0.15% fall (take profit) or a 0.10% rise (stop loss); set from recent volatility,Strong downtrend; fre
- 2026-12-15 14:00,USD/JPY,buy,long,162.034,0.012,162.0106,161.9575,161.8989,61.3,0.0593,3,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Bullish EMA alignment but tight stops 
- 2026-12-15 15:05,GBP/USD,short,short,1.28318,0.00015,1.282583,1.282716,1.283315,53.3,0.000778,3,2,a 0.18% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Price is rising wit

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-15 15:03 price 45075.39 no_trade score below 2
- Bitcoin 15m 12-15 15:04 price 44943.43 no_trade score below 2
- Bitcoin 15m 12-15 15:05 price 44901.56 no_trade score below 2
- USD/JPY 12-15 15:03 price 161.932 no_trade re-entry cooldown
- USD/JPY 12-15 15:04 price 161.932 no_trade re-entry cooldown
- USD/JPY 12-15 15:05 price 161.932 no_trade re-entry cooldown
- GBP/USD 12-15 15:03 price 1.28318 no_trade re-entry cooldown
- GBP/USD 12-15 15:04 price 1.28318 no_trade re-entry cooldown
- GBP/USD 12-15 15:05 price 1.28318 short conf 2: Price is rising with EMA9 crossing above EMA21; opposing short. | 5000 units (redu
- EUR/USD 12-15 15:03 price 1.07521 no_trade re-entry cooldown
- EUR/USD 12-15 15:04 price 1.07521 no_trade re-entry cooldown
- EUR/USD 12-15 15:05 price 1.07521 no_trade re-entry cooldown
- EUR/GBP 12-15 15:03 price 0.83794 no_trade re-entry cooldown
- EUR/GBP 12-15 15:04 price 0.83794 no_trade re-entry cooldown
- EUR/GBP 12-15 15:05 price 0.83794 no_trade re-entry cooldown
