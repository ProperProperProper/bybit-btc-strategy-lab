# Bybit BTC Strategy Lab

An end-to-end, local-first **Rust + Apple Silicon MLX** algorithmic trading & research ecosystem for **Bybit BTCUSDT Linear Perpetuals** — combining bidirectional **LONG + SHORT** strategy discovery, isolated-margin paper trading, safety-capped live Bybit v5 execution, Neural JEPA regime detection, and offline Apple Silicon MLX fine-tuning.

> **Disclaimer**: This project is for software engineering, quantitative research, and educational purposes only. Nothing in these repositories is financial advice. Live trading involves substantial risk of loss.

---

## System Architecture

```mermaid
flowchart LR
    BT["bybit-btc-backtester<br/>Backtester / Strategy Finder<br/>:8788 (Rust + NeuralJEPA)"]
    PT["bybit-btc-paper-trader<br/>Paper Trader (paper_bot)<br/>:8787 (Rust)"]
    LT["bybit-btc-paper-trader<br/>Live Trader (live_bot)<br/>:8789 (Rust · Bybit v5)"]
    MLX["trading-mlx<br/>Offline Apple-Silicon MLX<br/>:8765 (JEPA + Qwen LoRA)"]
    BYBIT[("Bybit v5 Mainnet<br/>BTCUSDT Linear Perp")]

    BYBIT -->|"30m Candles"| BT
    BT -->|"Combined LONG + SHORT<br/>(hot-load every 10 candles)"| PT
    BT -->|"Combined LONG + SHORT<br/>(hot-load every 10 candles)"| LT
    LT <-->|"Market Orders (reduceOnly)<br/>Wallet / Positions / Closed PnL"| BYBIT
    BT -.->|"Offline Artifacts &<br/>JEPA Latents"| MLX
    PT -.->|"Offline Fill History"| MLX
```

---

## Repositories

| Component | Repository | Default Port | What It Does |
|---|---|---|---|
| **Backtester / Strategy Finder** | [`ProperProperProper/bybit-btc-backtester`](https://github.com/ProperProperProper/bybit-btc-backtester) | `:8788` | Rolling 5-day (+ warmup) 30m bidirectional backtester in Rust. Generates, refines, and promotes **combined LONG + SHORT** strategies (`COMBINED_LS`) with isolated-margin liquidation & funding accounting, plus local PyTorch MPS/CPU 4-layer Causal Transformer NeuralJEPA training. |
| **Paper Trader & Live Trader** | [`ProperProperProper/bybit-btc-paper-trader`](https://github.com/ProperProperProper/bybit-btc-paper-trader) | `:8787` (PT)<br/>`:8789` (LT) | Contains two Rust binaries: **`paper_bot`** (real-time isolated-margin paper execution with interactive candlestick + indicator chart) and **`live_bot`** (Bybit v5 Mainnet Market order execution with `--arm-live` gate, notional cap, fail-closed daily loss circuit breaker, Emergency Flatten, 2-minute live equity chart, and persistent `live_audit.jsonl` logging). |
| **Offline MLX Training** | [`ProperProperProper/trading-mlx`](https://github.com/ProperProperProper/trading-mlx) | `:8765` | Offline Apple-Silicon MLX training & evaluation pipeline. Trains Neural JEPA encoders (1m–35m), builds risk-targeted datasets (`profit - λ * max_drawdown`), fine-tunes local Qwen LoRA adapters with strict chronological splits, and serves a read-only localhost status dashboard. |

---

## Core Design Principles

- **Combined LONG + SHORT Only**: Both long and short legs are always evaluated and promoted together (`COMBINED_LS`); single-leg long-only or short-only winners are never promoted.
- **Improvement-Only Strategy Hot-Loading**: Both `paper_bot` and `live_bot` check the backtester once every 10 new candle opens *after* signal evaluation, replacing the active strategy only when flat and only if a strictly higher-scoring combined strategy is available.
- **Fail-Closed Live Execution**: `live_bot` defaults to **DISARMED (dry-run)** unless `--arm-live` is explicitly passed, enforces `--max-notional-usd` and `--max-daily-loss-usd` caps, reads account-configured leverage directly from Bybit (never mutating it), uses `reduceOnly: true` on all exits, and logs every startup, tick, order, equity sample, and control action to `live_audit.jsonl`.
- **Zero Cloud Dependencies**: Runs 100% locally on Apple Silicon with localhost-only web dashboards (`:8788`, `:8787`, `:8789`, `:8765`) cross-linked with color-coded `BT` / `PT` / `LT` favicons.

---

## Quick Start

```bash
# 1. Backtester / Strategy Finder (:8788)
git clone https://github.com/ProperProperProper/bybit-btc-backtester.git
cd bybit-btc-backtester && cargo build --release --bin standalone_backtester
./target/release/standalone_backtester

# 2. Paper Trader (:8787) & Live Trader (:8789, dry-run by default)
git clone https://github.com/ProperProperProper/bybit-btc-paper-trader.git
cd bybit-btc-paper-trader && cargo build --release --bin paper_bot --bin live_bot
./target/release/paper_bot --tick-secs 60 --port 8787
./target/release/live_bot --tick-secs 60 --port 8789
# Add --arm-live --max-notional-usd 250 --max-daily-loss-usd 25 to enable real Mainnet orders

# 3. Offline Apple-Silicon MLX Training (:8765)
git clone https://github.com/ProperProperProper/trading-mlx.git
```

---

## Support / Sponsor

If you find this architecture useful for your own Rust trading or Apple Silicon MLX research, you can support ongoing development via **GitHub Sponsors**:

- Sponsor: [`@ProperProperProper`](https://github.com/sponsors/ProperProperProper)
