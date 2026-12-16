# Bot report (generated 2026-12-16 17:15 UTC)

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
| Bitcoin 15m | 12-16 17:15 | 1438 | 0 | 0 | 17 | 29 | -19.32 |  |
| USD/JPY | 12-16 17:15 | 1379 | 3 | 0 | 92 | 30 | -1.57 |  |
| GBP/USD | 12-16 17:15 | 1379 | 4 | 0 | 88 | 38 | +0.74 |  |
| EUR/USD | 12-16 17:15 | 1379 | 3 | 0 | 86 | 38 | +0.14 |  |
| EUR/GBP | 12-16 17:15 | 1379 | 5 | 1 | 82 | 26 | -1.38 | yes |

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
- Bitcoin 15m: long +2.67%
- Bitcoin 15m: long -2.53%
- Bitcoin 15m: long -2.52%
- Bitcoin 15m: long -2.70%
- Bitcoin 15m: long +0.20%
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY: short -0.09%
- USD/JPY: long +0.08%
- USD/JPY: long -0.10%
- USD/JPY totals: long 50 trades -0.80%, short 42 trades -0.77%
- GBP/USD: short -0.09%
- GBP/USD: long -0.08%
- GBP/USD: short +0.14%
- GBP/USD: short +0.20%
- GBP/USD: short +0.20%
- GBP/USD totals: long 39 trades -1.28%, short 49 trades +2.01%
- EUR/USD: short -0.09%
- EUR/USD: long +0.19%
- EUR/USD: short +0.13%
- EUR/USD: short +0.12%
- EUR/USD: short +0.18%
- EUR/USD totals: long 41 trades -0.81%, short 45 trades +0.95%
- EUR/GBP: long +0.13%
- EUR/GBP: long -0.11%
- EUR/GBP: long -0.05%
- EUR/GBP: long +0.07%
- EUR/GBP: long -0.05%
- EUR/GBP totals: long 50 trades -1.05%, short 32 trades -0.33%

## Account (latest hourly snapshot)
- 2026-12-16 16:31 UTC Oanda: balance 659.1287, equity 659.1287, free 659.1287
- 2026-12-16 16:54 UTC AlpacaCrypto: balance 926.62, equity 970.76, free 926.62

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-16 11:52,USD/JPY,buy,5489,162.048,162.011,-0.0228,5000.0,,5000,filled,conf 2
- 2026-12-16 11:52,GBP/USD,cover,broker,,1.27563,,,,,filled,closed by broker stop/TP; P/L 12.7000
- 2026-12-16 14:15,EUR/GBP,sell,5495,0.8384,0.83842,0.0024,5000.0,5000.0,,filled,SIGNAL EXIT; score 0/3 (-0.1%)
- 2026-12-16 14:28,USD/JPY,sell,broker,,161.89,,,,,filled,closed by broker stop/TP; P/L -3.7743
- 2026-12-16 14:52,GBP/USD,short,5501,1.27644,1.27675,0.0243,5000.0,,5000,filled,conf 4
- 2026-12-16 15:58,EUR/USD,cover,broker,,1.06854,,,,,filled,closed by broker stop/TP; P/L 4.4500
- 2026-12-16 16:20,GBP/USD,cover,broker,,1.27384,,,,,filled,closed by broker stop/TP; P/L 14.5500
- 2026-12-16 17:15,EUR/GBP,short,5509,0.83737,0.83734,-0.0036,10000.0,,10000,filled,conf 4

## Recent Gemini decisions
- 2026-12-16 10:00,EUR/GBP,buy,long,0.83878,0.00011,0.839019,0.83888,0.838478,50.0,0.000497,3,2,+0.18% (take profit) or -0.12% (stop loss); set from recent volatility,Downtrend in recent closes with pri
- 2026-12-16 11:16,EUR/USD,short,short,1.07046,0.00014,1.071513,1.072383,1.073559,23.3,0.000589,2,2,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,RSI at 23.3 indicat
- 2026-12-16 11:52,USD/JPY,buy,long,162.048,0.014,162.0817,162.066,162.0015,49.5,0.0615,3,2,+0.11% (take profit) or -0.08% (stop loss); set from recent volatility,Price dropped below EMA9 and EMA21 with
- 2026-12-16 14:52,GBP/USD,short,short,1.27644,0.00015,1.276485,1.276777,1.278448,45.0,0.000969,3,4,a 0.23% fall (take profit) or a 0.15% rise (stop loss); set from recent volatility,Favorable indicator
- 2026-12-16 17:15,EUR/GBP,short,short,0.83737,0.00011,0.838051,0.838339,0.838486,36.4,0.000472,3,4,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Strong downtrend al

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-16 17:13 price 42922.75 no_trade score below 2
- Bitcoin 15m 12-16 17:14 price 42903.55 no_trade score below 2
- Bitcoin 15m 12-16 17:15 price 42931.14 no_trade score below 2
- USD/JPY 12-16 17:13 price 162.179 no_trade re-entry cooldown
- USD/JPY 12-16 17:14 price 162.179 no_trade re-entry cooldown
- USD/JPY 12-16 17:15 price 162.165 no_trade re-entry cooldown
- GBP/USD 12-16 17:13 price 1.27422 no_trade re-entry cooldown
- GBP/USD 12-16 17:14 price 1.27422 no_trade re-entry cooldown
- GBP/USD 12-16 17:15 price 1.2752 no_trade re-entry cooldown
- EUR/USD 12-16 17:13 price 1.06741 no_trade re-entry cooldown
- EUR/USD 12-16 17:14 price 1.06741 no_trade re-entry cooldown
- EUR/USD 12-16 17:15 price 1.06781 no_trade re-entry cooldown
- EUR/GBP 12-16 17:13 price 0.8377 no_trade re-entry cooldown
- EUR/GBP 12-16 17:14 price 0.8377 no_trade re-entry cooldown
- EUR/GBP 12-16 17:15 price 0.83737 short conf 4: Strong downtrend aligns with position; though RSI is nearing oversold territory.
