# Bybit BTC Strategy Lab — Architecture Map

```text
                       Bybit v5 (BTCUSDT 30m Candles)
                                     ┃
                                     ▼
               ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
               ┃  1. Backtester / Strategy Finder (:8788)  ┃
               ┃  ▪ Strict 5-day + 256 warmup (496 bars)   ┃
               ┃  ▪ Only promotes combined LONG + SHORT    ┃
               ┃  ▪ Pure-Rust Path-Signature + NeuralJEPA  ┃
               ┗━━━━━━━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━━━━━━━┛
                                     ┃
            Hot-loads every 10 candle opens (after signal check,
                 only when flat & strictly improved score)
                      ┏━━━━━━━━━━━━━━┻━━━━━━━━━━━━━━┓
                      ▼                             ▼
       ┏━━━━━━━━━━━━━━━━━━━━━━━━━━┓   ┏━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━┓
       ┃  2. Paper Trader (:8787) ┃   ┃  3. Live Trader (:8789)       ┃
       ┃  ▪ Same Rust math engine ┃   ┃  ▪ Same Rust math engine      ┃
       ┃  ▪ Isolated-margin sim   ┃   ┃  ▪ Dry-run unless --arm-live  ┃
       ┃  ▪ Live chart + ROE %    ┃   ┃  ▪ Notional & daily loss caps ┃
       ┗━━━━━━━━━━━━━┳━━━━━━━━━━━━┛   ┃  ▪ Account leverage + JSONL   ┃
                     ┃                ┗━━━━━━━━━━━━━━━┳━━━━━━━━━━━━━━━┛
                     ┃ Offline artifacts              ┃ Market orders
                     ┃ & fill history                 ┃ (reduceOnly exits)
                     ▼                                ▼
       ┏━━━━━━━━━━━━━━━━━━━━━━━━━━┓          Bybit v5 Mainnet
       ┃  4. Offline MLX (:8765)  ┃        (BTCUSDT Linear Perp)
       ┃  ▪ Apple Silicon MLX     ┃
       ┃  ▪ JEPA + Qwen LoRA      ┃
       ┃  ▪ Zero live/exchange IO ┃
       ┗━━━━━━━━━━━━━━━━━━━━━━━━━━┛
```
