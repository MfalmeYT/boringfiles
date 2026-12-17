# Bot report (generated 2026-12-17 15:00 UTC)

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
| Bitcoin 15m | 12-17 15:00 | 1436 | 1 | 0 | 18 | 33 | -16.64 |  |
| USD/JPY | 12-17 15:00 | 1375 | 3 | 0 | 95 | 31 | -1.53 |  |
| GBP/USD | 12-17 15:00 | 1375 | 2 | 0 | 90 | 38 | +0.52 |  |
| EUR/USD | 12-17 15:00 | 1376 | 3 | 0 | 89 | 39 | +0.39 |  |
| EUR/GBP | 12-17 15:00 | 1376 | 3 | 1 | 84 | 27 | -1.19 | yes |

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
- GBP/USD: short +0.14%
- GBP/USD: short +0.20%
- GBP/USD: short +0.20%
- GBP/USD: long +0.12%
- GBP/USD: long -0.34%
- GBP/USD totals: long 41 trades -1.49%, short 49 trades +2.01%
- EUR/USD: short +0.12%
- EUR/USD: short +0.18%
- EUR/USD: short -0.11%
- EUR/USD: long +0.17%
- EUR/USD: long +0.19%
- EUR/USD totals: long 43 trades -0.45%, short 46 trades +0.84%
- EUR/GBP: long -0.05%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.08%
- EUR/GBP: long +0.11%
- EUR/GBP totals: long 51 trades -0.94%, short 33 trades -0.25%

## Account (latest hourly snapshot)
- 2026-12-17 14:09 UTC Oanda: balance 716.4031, equity 716.4031, free 716.4031
- 2026-12-17 14:32 UTC AlpacaCrypto: balance 882.48, equity 971.74, free 882.48

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-17 12:00,GBP/USD,buy,5582,1.27852,1.27217,-0.4967,5000.0,,5000,filled,conf 4
- 2026-12-17 12:00,EUR/GBP,sell,broker,,0.83805,,,,,filled,closed by broker stop/TP; P/L 11.4983
- 2026-12-17 12:06,GBP/USD,sell,broker,,1.2742,,,,,filled,closed by broker stop/TP; P/L 10.1500
- 2026-12-17 12:20,EUR/USD,buy,5588,1.06976,1.0699,0.0131,10000.0,,10000,filled,conf 4
- 2026-12-17 12:37,USD/JPY,cover,broker,,161.731,,,,,filled,closed by broker stop/TP; P/L 2.6782
- 2026-12-17 12:58,EUR/USD,sell,broker,,1.07177,,,,,filled,closed by broker stop/TP; P/L 18.7000
- 2026-12-17 14:57,Bitcoin 15m,sell,28c79152-fc96-406c-bdbd-cc6215efd49e,46052.8785,45908.2,-0.3142,0.000985852,0.000985852,,filled,TAKE PROFIT (3.1%)
- 2026-12-17 15:00,EUR/GBP,buy,5596,0.83988,0.8401,0.0262,10000.0,,10000,filled,conf 5

## Recent Gemini decisions
- 2026-12-17 11:00,EUR/GBP,buy,long,0.83717,8e-05,0.837133,0.836898,0.836796,60.3,0.00029,3,4,+0.10% (take profit) or -0.07% (stop loss); set from recent volatility,Bullish alignment and RSI support; bu
- 2026-12-17 11:19,USD/JPY,short,short,161.92,0.014,161.9609,162.0167,162.0697,35.3,0.0575,3,4,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Strong trend alignment o
- 2026-12-17 12:00,GBP/USD,buy,long,1.27852,0.00022,1.278379,1.278002,1.2773,57.7,0.000727,3,4,+0.17% (take profit) or -0.11% (stop loss); set from recent volatility,Bullish EMA alignment and RSI suppor
- 2026-12-17 12:20,EUR/USD,buy,long,1.06976,0.00015,1.070047,1.069637,1.068923,54.0,0.000616,3,4,+0.17% (take profit) or -0.12% (stop loss); set from recent volatility,Bullish EMA alignment intact despi
- 2026-12-17 15:00,EUR/GBP,buy,long,0.83988,0.00012,0.839299,0.838571,0.837759,65.8,0.000726,3,5,+0.26% (take profit) or -0.17% (stop loss); set from recent volatility,Strong EMA alignment; solid moment

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-17 14:58 price 45937.0 no_trade re-entry cooldown
- Bitcoin 15m 12-17 14:59 price 45897.77 no_trade re-entry cooldown
- Bitcoin 15m 12-17 15:00 price 45948.89 no_trade re-entry cooldown
- USD/JPY 12-17 14:58 price 161.466 no_trade re-entry cooldown
- USD/JPY 12-17 14:59 price 161.466 no_trade re-entry cooldown
- USD/JPY 12-17 15:00 price 161.47 no_trade re-entry cooldown
- GBP/USD 12-17 14:58 price 1.27282 no_trade re-entry cooldown
- GBP/USD 12-17 14:59 price 1.27282 no_trade re-entry cooldown
- GBP/USD 12-17 15:00 price 1.27304 no_trade re-entry cooldown
- EUR/USD 12-17 14:58 price 1.06936 no_trade re-entry cooldown
- EUR/USD 12-17 14:59 price 1.06936 no_trade re-entry cooldown
- EUR/USD 12-17 15:00 price 1.06918 no_trade re-entry cooldown
- EUR/GBP 12-17 14:58 price 0.84014 no_trade re-entry cooldown
- EUR/GBP 12-17 14:59 price 0.84014 no_trade re-entry cooldown
- EUR/GBP 12-17 15:00 price 0.83988 buy conf 5: Strong EMA alignment; solid momentum; and RSI in healthy zone.
