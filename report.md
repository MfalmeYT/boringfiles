# Bot report (generated 2026-12-02 21:47 UTC)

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
| Bitcoin 15m | 12-02 21:47 | 1438 | 0 | 0 | 8 | 25 | -9.39 |  |
| USD/JPY | 12-02 21:47 | 1377 | 3 | 0 | 57 | 30 | -1.15 | yes |
| GBP/USD | 12-02 21:47 | 1377 | 3 | 1 | 51 | 37 | +0.44 | yes |
| EUR/USD | 12-02 21:47 | 1377 | 2 | 0 | 53 | 40 | +0.28 | yes |
| EUR/GBP | 12-02 21:47 | 1377 | 2 | 0 | 51 | 25 | -0.79 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x1 GBP/USD: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long -2.45%
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- USD/JPY: short -0.03%
- USD/JPY: long -0.08%
- USD/JPY: short -0.06%
- USD/JPY: long +0.16%
- USD/JPY: long -0.17%
- USD/JPY totals: long 29 trades -0.73%, short 28 trades -0.42%
- GBP/USD: long +0.15%
- GBP/USD: long -0.11%
- GBP/USD: short +0.12%
- GBP/USD: long +0.11%
- GBP/USD: short +0.12%
- GBP/USD totals: long 25 trades -0.23%, short 26 trades +0.66%
- EUR/USD: long +0.13%
- EUR/USD: long -0.09%
- EUR/USD: short -0.14%
- EUR/USD: short -0.04%
- EUR/USD: long -0.04%
- EUR/USD totals: long 29 trades -0.37%, short 24 trades +0.65%
- EUR/GBP: short -0.01%
- EUR/GBP: long -0.02%
- EUR/GBP: long -0.07%
- EUR/GBP: long -0.05%
- EUR/GBP: short +0.13%
- EUR/GBP totals: long 30 trades -0.71%, short 21 trades -0.08%

## Account (latest hourly snapshot)
- 2026-12-02 20:58 UTC Oanda: balance 717.0399, equity 713.8332, free 247.0752
- 2026-12-02 21:34 UTC AlpacaCrypto: balance 888.18, equity 976.59, free 888.18

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-02 14:40,USD/JPY,sell,broker,,160.925,,,,,filled,closed by broker stop/TP; P/L -4.0794
- 2026-12-02 14:40,GBP/USD,short,3267,1.30196,1.3024,0.0338,1250.0,,1250,filled,conf 4
- 2026-12-02 16:47,EUR/USD,short,3273,1.08406,1.08362,-0.0406,10000.0,,10000,filled,conf 4
- 2026-12-02 16:47,EUR/GBP,cover,broker,,0.83296,,,,,filled,closed by broker stop/TP; P/L 12.7519
- 2026-12-02 16:56,GBP/USD,cover,broker,,1.30042,,,,,filled,closed by broker stop/TP; P/L 2.4750
- 2026-12-02 17:40,USD/JPY,short,3281,160.92,160.837,-0.0516,5000.0,,5000,filled,conf 4
- 2026-12-02 21:46,Bitcoin 15m,sell,6c9aa77f-5771-45fd-9b87-af9d0ac4451b,58965.339,58936.62,-0.0487,0.000730454,0.000730454,,filled,STOP LOSS (-2.2%)
- 2026-12-02 21:47,GBP/USD,short,3289,1.30125,1.30116,-0.0069,2500.0,,2500,filled,conf 4

## Recent Gemini decisions
- 2026-12-02 13:31,USD/JPY,buy,long,161.198,0.017,161.2738,161.2235,161.0317,50.9,0.1317,3,2,+0.25% (take profit) or -0.16% (stop loss); set from recent volatility,Sharp price drop below EMA9 and EMA21 
- 2026-12-02 14:40,GBP/USD,short,short,1.30196,0.00018,1.302021,1.302135,1.302052,48.1,0.000659,3,4,a 0.15% fall (take profit) or a 0.10% rise (stop loss); set from recent volatility,Fresh crossover and
- 2026-12-02 16:47,EUR/USD,short,short,1.08406,0.00015,1.084969,1.085422,1.085777,36.2,0.000815,3,4,a 0.23% fall (take profit) or a 0.15% rise (stop loss); set from recent volatility,Full bearish indica
- 2026-12-02 17:40,USD/JPY,short,short,160.92,0.016,160.924,161.0,161.0053,44.2,0.1281,3,4,a 0.24% fall (take profit) or a 0.16% rise (stop loss); set from recent volatility,Trend indicators align short
- 2026-12-02 21:47,GBP/USD,short,short,1.30125,0.0002,1.301369,1.301479,1.301662,46.1,0.000492,3,4,a 0.11% fall (take profit) or a 0.08% rise (stop loss); set from recent volatility,Full indicator align

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-02 21:45 price 59128.37 holding -1.9%
- Bitcoin 15m 12-02 21:46 price 58965.34 sell STOP LOSS (-2.2%)
- Bitcoin 15m 12-02 21:47 price 59026.21 no_trade score below 2
- USD/JPY 12-02 21:45 price 160.826 holding SHORT 0.0%
- USD/JPY 12-02 21:46 price 160.826 holding SHORT 0.0%
- USD/JPY 12-02 21:47 price 160.826 holding SHORT 0.0%
- GBP/USD 12-02 21:45 price 1.30125 no_trade max 3 open positions reached
- GBP/USD 12-02 21:46 price 1.30125 no_trade max 3 open positions reached
- GBP/USD 12-02 21:47 price 1.30125 short conf 4: Full indicator alignment supports short; but tight consolidated price action limit
- EUR/USD 12-02 21:45 price 1.08376 holding SHORT -0.0%
- EUR/USD 12-02 21:46 price 1.08376 holding SHORT -0.0%
- EUR/USD 12-02 21:47 price 1.08376 holding SHORT -0.0%
- EUR/GBP 12-02 21:45 price 0.83289 no_trade max 3 open positions reached
- EUR/GBP 12-02 21:46 price 0.83289 no_trade max 3 open positions reached
- EUR/GBP 12-02 21:47 price 0.83289 no_trade max 3 open positions reached
