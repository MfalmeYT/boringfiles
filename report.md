# Bot report (generated 2026-12-07 08:30 UTC)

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
| Bitcoin 15m | 12-07 08:30 | 1439 | 2 | 0 | 9 | 33 | -6.88 | yes |
| USD/JPY | 12-07 08:30 | 571 | 2 | 2 | 66 | 29 | -1.53 |  |
| GBP/USD | 12-07 08:30 | 571 | 2 | 1 | 60 | 35 | +0.17 | yes |
| EUR/USD | 12-07 08:30 | 571 | 2 | 0 | 60 | 38 | -0.05 |  |
| EUR/GBP | 12-07 08:30 | 571 | 1 | 0 | 58 | 28 | -0.71 |  |

## Raw log files (full history, one row per run)
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_btc15.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_usdjpy.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_gbpusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurusd.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/bot_log_eurgbp.csv

## Errors in the last 24h (grouped)
- x2 USD/JPY: OANDA candles 504: temporary gateway error (HTML page)
- x1 GBP/USD: OANDA candles 504: temporary gateway error (HTML page)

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
- GBP/USD: long -0.07%
- GBP/USD: short +0.11%
- GBP/USD: short -0.14%
- GBP/USD: long -0.02%
- GBP/USD: short -0.02%
- GBP/USD totals: long 28 trades -0.42%, short 32 trades +0.59%
- EUR/USD: short +0.17%
- EUR/USD: short -0.25%
- EUR/USD: long -0.11%
- EUR/USD: short -0.07%
- EUR/USD: short -0.03%
- EUR/USD totals: long 31 trades -0.58%, short 29 trades +0.53%
- EUR/GBP: short -0.00%
- EUR/GBP: long +0.08%
- EUR/GBP: long +0.09%
- EUR/GBP: short -0.08%
- EUR/GBP: short -0.01%
- EUR/GBP totals: long 34 trades -0.54%, short 24 trades -0.17%

## Account (latest hourly snapshot)
- 2026-12-07 07:51 UTC AlpacaCrypto: balance 888.06, equity 977.47, free 888.06
- 2026-12-07 08:09 UTC Oanda: balance 709.2226, equity 711.1732, free 169.2582

## Recent fills (decision price vs real fill; columns: time_utc,market,action,order_id,decision_price,fill_price,move_pct,fill_qty,position_qty,requested,status,reason)
- 2026-12-07 05:30,GBP/USD,cover,3946,1.29888,1.29895,0.0054,2500.0,2500.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)
- 2026-12-07 05:43,USD/JPY,buy,3952,160.806,160.823,0.0106,2500.0,,2500,filled,conf 2
- 2026-12-07 05:43,EUR/USD,short,3962,1.08254,1.0821,-0.0406,1250.0,,1250,filled,conf 2
- 2026-12-07 06:21,EUR/USD,cover,broker,,1.08288,,,,,filled,closed by broker stop/TP; P/L -0.9750
- 2026-12-07 06:44,USD/JPY,sell,broker,,160.685,,,,,filled,closed by broker stop/TP; P/L -2.1684
- 2026-12-07 07:12,Bitcoin 15m,buy,2edec4f4-5590-4138-a50d-8e3025261799,48207.602,48199.139,-0.0176,0.000915543,,45,filled,conf 4
- 2026-12-07 08:30,GBP/USD,buy,3974,1.30131,1.30148,0.0131,2500.0,,2500,filled,conf 2
- 2026-12-07 08:30,EUR/GBP,cover,3980,0.8337,0.83382,0.0144,10000.0,10000.0,,filled,SIGNAL EXIT; score 0/3 (-0.0%)

## Recent Gemini decisions
- 2026-12-07 01:07,EUR/GBP,short,short,0.8336,0.00017,0.833533,0.833535,0.833714,51.3,0.000264,3,3,a 0.10% fall (take profit) or a 0.06% rise (stop loss); set from recent volatility,Flat EMAs and neutra
- 2026-12-07 05:43,USD/JPY,buy,long,160.806,0.025,160.8631,160.8446,160.8005,47.5,0.069,3,2,+0.13% (take profit) or -0.09% (stop loss); set from recent volatility,Downtrend intact with price falling bel
- 2026-12-07 05:43,EUR/USD,short,short,1.08254,0.00028,1.082191,1.082235,1.0823,54.5,0.000391,2,2,a 0.11% fall (take profit) or a 0.07% rise (stop loss); set from recent volatility,Price rose above EMAs
- 2026-12-07 07:12,Bitcoin 15m,buy,long,48207.6,12.111,47940.635,47530.296,46946.895,70.5,331.434,2,4,+3.00% (take profit) or -2.00% (stop loss),Strong uptrend supported by EMAs; though RSI is slightly 
- 2026-12-07 08:30,GBP/USD,buy,long,1.30131,0.0003,1.299854,1.299276,1.298766,77.1,0.000537,2,2,+0.12% (take profit) or -0.08% (stop loss); set from recent volatility,RSI overbought at 77.1 signals an e

## Data files
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/fills.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/decisions.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/data/account.csv
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/status.md
- https://raw.githubusercontent.com/MfalmeYT/boringfiles/main/report.json

## Latest log rows
- Bitcoin 15m 12-07 08:28 price 48157.05 holding -0.1%
- Bitcoin 15m 12-07 08:29 price 48206.75 holding 0.0%
- Bitcoin 15m 12-07 08:30 price 48277.95 holding 0.2%
- USD/JPY 12-07 08:28 price 160.616 no_trade re-entry cooldown
- USD/JPY 12-07 08:29 price 160.616 no_trade re-entry cooldown
- USD/JPY 12-07 08:30 price 160.601 no_trade re-entry cooldown
- GBP/USD 12-07 08:28 price 1.30079 no_trade re-entry cooldown
- GBP/USD 12-07 08:29 price 1.30079 no_trade re-entry cooldown
- GBP/USD 12-07 08:30 price 1.30131 buy conf 2: RSI overbought at 77.1 signals an exhausted upward spike | 2500 units (reduced for
- EUR/USD 12-07 08:28 price 1.08423 no_trade re-entry cooldown
- EUR/USD 12-07 08:29 price 1.08423 no_trade re-entry cooldown
- EUR/USD 12-07 08:30 price 1.08493 no_trade re-entry cooldown
- EUR/GBP 12-07 08:28 price 0.83351 holding SHORT 0.0%
- EUR/GBP 12-07 08:29 price 0.83351 holding SHORT 0.0%
- EUR/GBP 12-07 08:30 price 0.8337 cover SIGNAL EXIT; score 0/3 (-0.0%)
