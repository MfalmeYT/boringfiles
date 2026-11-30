# Bot report (generated 2026-11-30 19:00 UTC)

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
| Bitcoin 15m | 11-30 19:00 | 1440 | 0 | 0 | 7 | 29 | -6.75 |  |
| USD/JPY | 11-30 19:00 | 1201 | 4 | 0 | 51 | 31 | -0.89 | yes |
| GBP/USD | 11-30 19:00 | 1201 | 4 | 0 | 46 | 33 | +0.05 |  |
| EUR/USD | 11-30 19:00 | 1201 | 4 | 1 | 48 | 42 | +0.46 |  |
| EUR/GBP | 11-30 19:00 | 1201 | 4 | 0 | 46 | 26 | -0.78 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 EUR/USD: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.51%
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- USD/JPY: long -0.06%
- USD/JPY: long +0.01%
- USD/JPY: short -0.04%
- USD/JPY: short -0.09%
- USD/JPY: long -0.08%
- USD/JPY totals: long 25 trades -0.56%, short 26 trades -0.33%
- GBP/USD: short +0.12%
- GBP/USD: long -0.06%
- GBP/USD: short +0.14%
- GBP/USD: short +0.17%
- GBP/USD: short -0.07%
- GBP/USD totals: long 22 trades -0.38%, short 24 trades +0.43%
- EUR/USD: short +0.05%
- EUR/USD: short +0.08%
- EUR/USD: short -0.04%
- EUR/USD: short +0.14%
- EUR/USD: short -0.12%
- EUR/USD totals: long 26 trades -0.38%, short 22 trades +0.84%
- EUR/GBP: short +0.07%
- EUR/GBP: short +0.01%
- EUR/GBP: short +0.10%
- EUR/GBP: long -0.04%
- EUR/GBP: long -0.06%
- EUR/GBP totals: long 27 trades -0.58%, short 19 trades -0.20%

## Account (latest hourly snapshot)
- 2026-11-30 18:26 UTC AlpacaCrypto: balance 932.32, equity 977.1, free 932.32
- 2026-11-30 18:49 UTC Oanda: balance 691.7103, equity 685.8365, free 158.6307

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-11-30 15:31,Bitcoin 15m,sell,3303bd77-1ac2-48a6-aafa-a3f282a1831c,58502.9,58426.2,-0.1311,0.000737071,0.000737071,,filled,STOP LOSS (-2.1%)
- 2026-11-30 15:59,EUR/GBP,sell,broker,,0.8348,,,,,filled,closed by broker stop/TP; P/L -4.0786
- 2026-11-30 16:18,USD/JPY,buy,2867,159.706,159.696,-0.0063,10000.0,,10000,filled,conf 4
- 2026-11-30 16:38,GBP/USD,short,2875,1.30272,1.30179,-0.0714,2500.0,,2500,filled,conf 4
- 2026-11-30 18:01,EUR/USD,short,2885,1.08757,1.08748,-0.0083,1250.0,,1250,filled,conf 4
- 2026-11-30 18:20,GBP/USD,cover,broker,,1.30368,,,,,filled,closed by broker stop/TP; P/L -4.7250
- 2026-11-30 18:58,EUR/USD,cover,broker,,1.08883,,,,,filled,closed by broker stop/TP; P/L -1.6875
- 2026-11-30 18:59,EUR/GBP,short,2897,0.83486,0.83492,0.0072,2500.0,,2500,filled,conf 2

## Recent Gemini decisions
- 2026-11-30 13:38,EUR/GBP,buy,long,0.83532,0.00013,0.834985,0.834848,0.834762,63.1,0.000293,3,4,+0.11% (take profit) or -0.07% (stop loss); set from recent volatility,Uptrend and clear indicators; but 
- 2026-11-30 16:18,USD/JPY,buy,long,159.706,0.016,159.6325,159.6274,159.6181,57.0,0.0789,3,4,+0.15% (take profit) or -0.10% (stop loss); set from recent volatility,Bullish alignment and crossover; but p
- 2026-11-30 16:38,GBP/USD,short,short,1.30272,0.0002,1.303098,1.304052,1.3057,33.8,0.000925,3,4,a 0.21% fall (take profit) or a 0.14% rise (stop loss); set from recent volatility,Full bearish EMA align
- 2026-11-30 18:01,EUR/USD,short,short,1.08757,0.00016,1.08749,1.088248,1.089573,36.6,0.000672,3,4,a 0.19% fall (take profit) or a 0.12% rise (stop loss); set from recent volatility,Downtrend intact and
- 2026-11-30 18:59,EUR/GBP,short,short,0.83486,0.00013,0.834753,0.834869,0.834885,49.2,0.000321,3,2,a 0.12% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Price is rebounding

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 11-30 18:58 price 58270.84 no_trade score below 2
- Bitcoin 15m 11-30 18:59 price 58238.18 no_trade score below 2
- Bitcoin 15m 11-30 19:00 price 58208.69 no_trade score below 2
- USD/JPY 11-30 18:58 price 159.64 holding -0.0%
- USD/JPY 11-30 18:59 price 159.64 holding -0.0%
- USD/JPY 11-30 19:00 price 159.606 holding -0.1%
- GBP/USD 11-30 18:58 price 1.30342 no_trade re-entry cooldown
- GBP/USD 11-30 18:59 price 1.30342 no_trade re-entry cooldown
- GBP/USD 11-30 19:00 price 1.30404 no_trade re-entry cooldown
- EUR/USD 11-30 18:58 price 1.08883 cover closed by broker stop/TP; P/L -1.6875
- EUR/USD 11-30 18:59 price 1.08816 no_trade re-entry cooldown
- EUR/USD 11-30 19:00 price 1.08884 no_trade re-entry cooldown
- EUR/GBP 11-30 18:58 price 0.83486 no_trade re-entry cooldown
- EUR/GBP 11-30 18:59 price 0.83486 short conf 2: Price is rebounding from recent low; showing upwards momentum. | 2500 units (reduc
- EUR/GBP 11-30 19:00 price 0.83498 holding SHORT -0.0%
