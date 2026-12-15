# Bot report (generated 2026-12-15 14:00 UTC)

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
| Bitcoin 15m | 12-15 14:00 | 1438 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-15 14:00 | 1377 | 5 | 0 | 88 | 31 | -1.38 | yes |
| GBP/USD | 12-15 14:00 | 1377 | 2 | 0 | 83 | 36 | +0.37 |  |
| EUR/USD | 12-15 14:00 | 1377 | 3 | 0 | 82 | 35 | -0.47 |  |
| EUR/GBP | 12-15 14:00 | 1377 | 3 | 0 | 77 | 25 | -1.37 | yes |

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
- USD/JPY: long -0.02%
- USD/JPY: short -0.11%
- USD/JPY: short -0.05%
- USD/JPY: short -0.04%
- USD/JPY: short -0.03%
- USD/JPY totals: long 47 trades -0.70%, short 41 trades -0.68%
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
- EUR/GBP: long -0.03%
- EUR/GBP: long -0.05%
- EUR/GBP: long -0.06%
- EUR/GBP: long -0.03%
- EUR/GBP: long -0.06%
- EUR/GBP totals: long 45 trades -1.04%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-15 13:22 UTC AlpacaCrypto: balance 926.62, equity 972.19, free 926.62
- 2026-12-15 13:58 UTC Oanda: balance 605.0842, equity 605.2124, free 336.8474

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-15 09:16,USD/JPY,short,5164,161.826,161.818,-0.0049,1250.0,,1250,filled,conf 4
- 2026-12-15 09:22,EUR/USD,sell,broker,,1.07327,,,,,filled,closed by broker stop/TP; P/L -9.9000
- 2026-12-15 11:00,USD/JPY,cover,5172,161.879,161.888,0.0056,1250.0,1250.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-15 11:29,EUR/GBP,buy,5176,0.83709,0.8372,0.0131,5000.0,,5000,filled,conf 4
- 2026-12-15 12:05,GBP/USD,cover,broker,,1.28144,,,,,filled,closed by broker stop/TP; P/L 11.0000
- 2026-12-15 12:22,EUR/USD,short,5182,1.0727,1.0726,-0.0093,10000.0,,10000,filled,conf 5
- 2026-12-15 12:41,EUR/USD,cover,broker,,1.0737,,,,,filled,closed by broker stop/TP; P/L -11.0000
- 2026-12-15 14:00,USD/JPY,buy,5190,162.034,162.016,-0.0111,5000.0,,5000,filled,conf 4

## Recent Gemini decisions
- 2026-12-15 09:10,EUR/USD,buy,long,1.07389,0.00014,1.073735,1.073651,1.073918,53.8,0.000501,2,4,+0.14% (take profit) or -0.09% (stop loss); set from recent volatility,Fresh bullish crossover and favora
- 2026-12-15 09:16,USD/JPY,short,short,161.826,0.012,161.8267,161.8299,161.8229,49.7,0.0585,2,4,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Fresh EMA crossover and
- 2026-12-15 11:29,EUR/GBP,buy,long,0.83709,8e-05,0.83675,0.836566,0.836328,63.8,0.000344,3,4,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,Bullish alignment across EMAs and RSI
- 2026-12-15 12:22,EUR/USD,short,short,1.0727,0.00014,1.073465,1.07361,1.073787,36.4,0.000538,3,5,a 0.15% fall (take profit) or a 0.10% rise (stop loss); set from recent volatility,Strong downtrend; fre
- 2026-12-15 14:00,USD/JPY,buy,long,162.034,0.012,162.0106,161.9575,161.8989,61.3,0.0593,3,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Bullish EMA alignment but tight stops 

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-15 13:58 price 45773.95 no_trade 1Hour trend not up
- Bitcoin 15m 12-15 13:59 price 45778.71 no_trade 1Hour trend not up
- Bitcoin 15m 12-15 14:00 price 45767.75 no_trade 1Hour trend not up
- USD/JPY 12-15 13:58 price 162.046 no_trade re-entry cooldown
- USD/JPY 12-15 13:59 price 162.046 no_trade re-entry cooldown
- USD/JPY 12-15 14:00 price 162.034 buy conf 4: Bullish EMA alignment but tight stops near recent high | 5000 units (reduced for m
- GBP/USD 12-15 13:58 price 1.28189 no_trade re-entry cooldown
- GBP/USD 12-15 13:59 price 1.28189 no_trade re-entry cooldown
- GBP/USD 12-15 14:00 price 1.28211 no_trade re-entry cooldown
- EUR/USD 12-15 13:58 price 1.0735 no_trade re-entry cooldown
- EUR/USD 12-15 13:59 price 1.0735 no_trade re-entry cooldown
- EUR/USD 12-15 14:00 price 1.07355 no_trade re-entry cooldown
- EUR/GBP 12-15 13:58 price 0.83744 holding 0.0%
- EUR/GBP 12-15 13:59 price 0.83744 holding 0.0%
- EUR/GBP 12-15 14:00 price 0.83731 holding 0.0%
