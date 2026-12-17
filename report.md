# Bot report (generated 2026-12-17 16:57 UTC)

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
| Bitcoin 15m | 12-17 16:57 | 1436 | 2 | 0 | 18 | 33 | -16.64 | yes |
| USD/JPY | 12-17 16:57 | 1375 | 4 | 0 | 95 | 31 | -1.53 | yes |
| GBP/USD | 12-17 16:57 | 1375 | 3 | 0 | 91 | 37 | +0.38 |  |
| EUR/USD | 12-17 16:57 | 1375 | 4 | 0 | 89 | 39 | +0.39 | yes |
| EUR/GBP | 12-17 16:57 | 1375 | 3 | 0 | 85 | 27 | -1.34 |  |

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
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- Bitcoin 15m: long +2.68%
- USD/JPY: long +0.08%
- USD/JPY: long -0.10%
- USD/JPY: long -0.02%
- USD/JPY: long -0.05%
- USD/JPY: short +0.12%
- USD/JPY totals: long 52 trades -0.87%, short 43 trades -0.65%
- GBP/USD: short +0.20%
- GBP/USD: short +0.20%
- GBP/USD: long +0.12%
- GBP/USD: long -0.34%
- GBP/USD: short -0.15%
- GBP/USD totals: long 41 trades -1.49%, short 50 trades +1.87%
- EUR/USD: short +0.12%
- EUR/USD: short +0.18%
- EUR/USD: short -0.11%
- EUR/USD: long +0.17%
- EUR/USD: long +0.19%
- EUR/USD totals: long 43 trades -0.45%, short 46 trades +0.84%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.08%
- EUR/GBP: long +0.11%
- EUR/GBP: long -0.15%
- EUR/GBP totals: long 52 trades -1.09%, short 33 trades -0.25%

## Account (latest hourly snapshot)
- 2026-12-17 16:07 UTC Oanda: balance 709.6781, equity 693.4039, free 51.2779
- 2026-12-17 16:30 UTC AlpacaCrypto: balance 927.62, equity 972.37, free 927.62

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-17 14:57,Bitcoin 15m,sell,28c79152-fc96-406c-bdbd-cc6215efd49e,46052.8785,45908.2,-0.3142,0.000985852,0.000985852,,filled,TAKE PROFIT (3.1%)
- 2026-12-17 15:00,EUR/GBP,buy,5596,0.83988,0.8401,0.0262,10000.0,,10000,filled,conf 5
- 2026-12-17 15:06,GBP/USD,short,5604,1.27304,1.27223,-0.0636,2500.0,,2500,filled,conf 4
- 2026-12-17 15:53,GBP/USD,cover,broker,,1.27492,,,,,filled,closed by broker stop/TP; P/L -6.7250
- 2026-12-17 15:58,EUR/USD,buy,5628,1.07016,1.07011,-0.0047,5000.0,,5000,filled,conf 4
- 2026-12-17 16:15,EUR/GBP,sell,broker,,0.83859,,,,,filled,closed by broker stop/TP; P/L -19.4685
- 2026-12-17 16:22,USD/JPY,short,5642,161.529,161.485,-0.0272,10000.0,,10000,filled,conf 4
- 2026-12-17 16:57,Bitcoin 15m,buy,307a0a7f-271c-4b9f-8f97-e0381ba97412,45655.375,45673.644296249,0.04,0.000965768,,45,filled,conf 4

## Recent Gemini decisions
- 2026-12-17 15:00,EUR/GBP,buy,long,0.83988,0.00012,0.839299,0.838571,0.837759,65.8,0.000726,3,5,+0.26% (take profit) or -0.17% (stop loss); set from recent volatility,Strong EMA alignment; solid moment
- 2026-12-17 15:06,GBP/USD,short,short,1.27304,0.00017,1.274689,1.27588,1.276454,33.7,0.001339,3,4,a 0.32% fall (take profit) or a 0.21% rise (stop loss); set from recent volatility,Strong downtrend int
- 2026-12-17 15:58,EUR/USD,buy,long,1.07016,0.00014,1.069996,1.069976,1.069461,52.2,0.000904,3,4,+0.25% (take profit) or -0.17% (stop loss); set from recent volatility,Fresh bullish crossover with suppo
- 2026-12-17 16:22,USD/JPY,short,short,161.529,0.012,161.4996,161.5725,161.7637,43.8,0.1152,3,4,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Favorable alignment and
- 2026-12-17 16:57,Bitcoin 15m,buy,long,45655.38,9.541,45557.867,45497.722,45237.743,56.3,272.961,3,4,+3.00% (take profit) or -2.00% (stop loss),Bullish EMA alignment and healthy RSI support mild upside

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-17 16:55 price 45743.96 no_trade re-entry cooldown
- Bitcoin 15m 12-17 16:56 price 45682.67 no_trade re-entry cooldown
- Bitcoin 15m 12-17 16:57 price 45655.38 buy conf 4: Bullish EMA alignment and healthy RSI support mild upside continuation
- USD/JPY 12-17 16:55 price 161.634 holding SHORT -0.1%
- USD/JPY 12-17 16:56 price 161.634 holding SHORT -0.1%
- USD/JPY 12-17 16:57 price 161.634 holding SHORT -0.1%
- GBP/USD 12-17 16:55 price 1.27799 no_trade re-entry cooldown
- GBP/USD 12-17 16:56 price 1.27799 no_trade re-entry cooldown
- GBP/USD 12-17 16:57 price 1.27799 no_trade re-entry cooldown
- EUR/USD 12-17 16:55 price 1.07125 holding 0.1%
- EUR/USD 12-17 16:56 price 1.07125 holding 0.1%
- EUR/USD 12-17 16:57 price 1.07125 holding 0.1%
- EUR/GBP 12-17 16:55 price 0.83823 no_trade re-entry cooldown
- EUR/GBP 12-17 16:56 price 0.83823 no_trade re-entry cooldown
- EUR/GBP 12-17 16:57 price 0.83823 no_trade re-entry cooldown
