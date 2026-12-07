# Bot report (generated 2026-12-07 11:44 UTC)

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
| Bitcoin 15m | 12-07 11:44 | 1439 | 2 | 0 | 9 | 33 | -6.88 | yes |
| USD/JPY | 12-07 11:44 | 765 | 3 | 2 | 66 | 29 | -1.53 | yes |
| GBP/USD | 12-07 11:44 | 765 | 2 | 2 | 61 | 34 | +0.10 |  |
| EUR/USD | 12-07 11:44 | 765 | 3 | 0 | 61 | 39 | +0.10 |  |
| EUR/GBP | 12-07 11:44 | 765 | 2 | 1 | 58 | 28 | -0.71 | yes |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x2 USD/JPY: OANDA candles 504: temporary gateway error (HTML page)
- x2 GBP/USD: OANDA candles 504: temporary gateway error (HTML page)
- x1 EUR/GBP: OANDA candles 504: temporary gateway error (HTML page)

## OANDA 401 errors, last 24h
- count: 0

## Latest closed trades
- Bitcoin 15m: long +2.73%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long -2.46%
- Bitcoin 15m: long -2.64%
- Bitcoin 15m: long +2.51%
- USD/JPY: short -0.08%
- USD/JPY: long -0.12%
- USD/JPY: short -0.03%
- USD/JPY: long -0.04%
- USD/JPY: long -0.08%
- USD/JPY totals: long 34 trades -0.91%, short 32 trades -0.62%
- GBP/USD: short +0.11%
- GBP/USD: short -0.14%
- GBP/USD: long -0.02%
- GBP/USD: short -0.02%
- GBP/USD: long -0.07%
- GBP/USD totals: long 29 trades -0.49%, short 32 trades +0.59%
- EUR/USD: short -0.25%
- EUR/USD: long -0.11%
- EUR/USD: short -0.07%
- EUR/USD: short -0.03%
- EUR/USD: long +0.16%
- EUR/USD totals: long 32 trades -0.43%, short 29 trades +0.53%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.08%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP: short -0.01%
- EUR/GBP totals: long 34 trades -0.54%, short 24 trades -0.17%

## Account (latest hourly snapshot)
- 2026-12-07 10:48 UTC AlpacaCrypto: balance 888.06, equity 977.74, free 888.06
- 2026-12-07 11:06 UTC Oanda: balance 704.9454, equity 715.9046, free 248.5626

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-07 07:12,Bitcoin 15m,buy,2edec4f4-5590-4138-a50d-8e3025261799,48207.602,48199.139,-0.0176,0.000915543,,45,filled,conf 4
- 2026-12-07 08:30,GBP/USD,buy,3974,1.30131,1.30148,0.0131,2500.0,,2500,filled,conf 2
- 2026-12-07 08:30,EUR/GBP,cover,3980,0.8337,0.83382,0.0144,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-07 09:21,EUR/USD,buy,3982,1.08587,1.08573,-0.0129,10000.0,,10000,filled,conf 2
- 2026-12-07 09:24,GBP/USD,sell,broker,,1.3004,,,,,filled,closed by broker stop/TP; P/L -2.7000
- 2026-12-07 09:44,USD/JPY,short,3990,160.502,160.513,0.0069,5000.0,,5000,filled,conf 5
- 2026-12-07 11:44,EUR/USD,sell,broker,,1.08756,,,,,filled,closed by broker stop/TP; P/L 18.3000
- 2026-12-07 11:44,EUR/GBP,buy,3998,0.83621,0.83629,0.0096,5000.0,,5000,filled,conf 2

## Recent Gemini decisions
- 2026-12-07 07:12,Bitcoin 15m,buy,long,48207.6,12.111,47940.635,47530.296,46946.895,70.5,331.434,2,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend supported by EMAs; though RSI is slightly 
- 2026-12-07 08:30,GBP/USD,buy,long,1.30131,0.0003,1.299854,1.299276,1.298766,77.1,0.000537,2,2,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,RSI overbought at 77.1 signals an e
- 2026-12-07 09:21,EUR/USD,buy,long,1.08587,0.00028,1.084485,1.083573,1.082948,74.3,0.000609,2,2,+0.17% (take profit) or -0.11% (stop loss); set from recent volatility,Overbought RSI 74.3 and price exte
- 2026-12-07 09:44,USD/JPY,short,short,160.502,0.025,160.5712,160.6645,160.7295,33.5,0.0888,3,5,a 0.17% fall (take profit) or a 0.11% rise (stop loss); set from recent volatility,Strong downtrend across
- 2026-12-07 11:44,EUR/GBP,buy,long,0.83621,0.00011,0.835428,0.834707,0.834154,85.9,0.000316,2,2,+0.11% (take profit) or -0.08% (stop loss); set from recent volatility,RSI at 85.9 indicates an overbough

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-07 11:42 price 47734.78 holding -1.0%
- Bitcoin 15m 12-07 11:43 price 47754.49 holding -0.9%
- Bitcoin 15m 12-07 11:44 price 47769.24 holding -0.9%
- USD/JPY 12-07 11:42 price 160.318 holding SHORT 0.1%
- USD/JPY 12-07 11:43 price 160.318 holding SHORT 0.1%
- USD/JPY 12-07 11:44 price 160.318 holding SHORT 0.1%
- GBP/USD 12-07 11:42 price 1.30044 no_trade re-entry cooldown
- GBP/USD 12-07 11:43 price 1.30044 no_trade re-entry cooldown
- GBP/USD 12-07 11:44 price 1.30044 no_trade re-entry cooldown
- EUR/USD 12-07 11:42 price 1.08745 holding 0.2%
- EUR/USD 12-07 11:43 price 1.08745 holding 0.2%
- EUR/USD 12-07 11:44 price 1.08756 sell closed by broker stop/TP; P/L 18.3000
- EUR/GBP 12-07 11:42 price 0.83621 no_trade max 3 open positions reached
- EUR/GBP 12-07 11:43 price 0.83621 no_trade max 3 open positions reached
- EUR/GBP 12-07 11:44 price 0.83621 buy conf 2: RSI at 85.9 indicates an overbought; exhausted price spike | 5000 units (reduced f
