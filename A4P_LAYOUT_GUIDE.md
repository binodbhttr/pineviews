# A4P Short-Term Trading & Backtesting Layout (TradingView)

A synchronized 4-pane Pine Script v5 trading layout combining **Smoothed Heikin Ashi**, **CMSub Momentum & Flow**, **ADX/DI Regime Filtering**, **ATR Trailing Stop (ATRS)**, **Volume Spread Analysis (VSA) + Accumulation/Distribution (A/D)**, **Bayesian Posterior Updating**, and **Game-Theory Expected Value (EV)** gating.

## 4-Pane Chart Layout

| Pane | Script | Role |
| :--- | :--- | :--- |
| **Pane 1 (Main Chart Overlay)** | `a4p_bayes_vsa_ev_strategy.pine` | Backtestable TradingView `strategy()` — plots Smoothed HA ribbon, ATRS line, active SL/T1/T2 levels, Long/Short entries, and a live Bayes/EV HUD. |
| **Pane 2 (Subchart)** | `a4p_cmsub_pane2.pine` | CMSub Momentum & Flow (`RSI 40% + Volatility-Scaled MACD 30% + MFI 30%`), Signal EMA, and Game-Theory crowding zones (65 / 35). |
| **Pane 3 (Subchart)** | `a4p_adx_di_pane3.pine` | Wilder `DI+`, `DI-`, `ADX`, Dynamic ADX threshold, and Weak-DI chop shading. |
| **Pane 4 (Lower Subchart)** | `a4p_bayes_vsa_ev_oscillator.pine` | Exact 1:1 mirror of the strategy's Bayesian Posterior (`post_bull` / `post_bear`), Effective Posterior (post-crowding/absorption penalty), Net EV histogram centered at 50, A/D strip, VSA thrust/absorption alerts, and compact HUD. |

## Improvements Over the Draft Snippet

1. **Histogram Baseline (`histbase=50.0`)**: Added `histbase=50.0` to the Net EV histogram so positive EV grows upward from 50 and negative EV grows downward from 50 (without `histbase`, TradingView draws from `0`).
2. **Pine v5 Color Compatibility**: Replaced invalid `color.amber` with hex `#ffbf00` so all scripts compile cleanly in TradingView.
3. **Zero-Volume Feed Neutrality**: Fixed `ad_bull` / `ad_bear` so instruments without volume (`not has_vol`) contribute `0.0` neutral Bayesian evidence instead of permanently biasing `ev_ad` to `+0.55`.
4. **Compiler-Clean Series Functions**: Moved `ta.mfi()` and `ta.ema()` outside ternary branches so TradingView produces zero consistency warnings.
5. **Blended Partial-TP EV Alignment**: When `Use Partial TP (T1 + T2)` is enabled, `reward_atr` uses the exact blended R-multiple `(t1_qty_pct * t1_r) + ((1 - t1_qty_pct) * t2_r)` so the EV model matches actual strategy execution.
6. **Live Penalty Visibility**: Added optional Effective Posterior step-lines (`p_eff_long`, `p_eff_short`) and an A/D midline strip in Pane 4 so you can see exactly when crowding or VSA absorption suppresses an entry.

## How to Set Up & Backtest in TradingView

1. **Add all 4 scripts** via TradingView's **Pine Editor** → **Add to chart** (Pane 1 will overlay price; Panes 2–4 automatically stack below).
2. **Keep parameters synced**: All 5 core input groups (`1. Smoothed HA` through `5. Bayesian & Game-Theory EV`) share identical names and defaults between `a4p_bayes_vsa_ev_strategy.pine` and `a4p_bayes_vsa_ev_oscillator.pine`. If you tune a core parameter during backtesting, mirror it into the matching subchart pane(s).
3. **Configure Strategy Tester (Pane 1)**:
   - Open **Strategy Tester** → **Settings** (gear icon on `A4P-BayesEV-Strat`).
   - Verify **Commission** (`0.05%` default — adjust to your broker/exchange fee) and **Slippage** (`1` tick default — increase to `2–4` ticks for thin/fast intraday markets).
   - Enable **Backtest Date Range** for clean in-sample vs. out-of-sample testing (e.g., tune on 60% of history, validate untouched on the most recent 40%).
   - For intraday equities/futures (5m–15m), enable **Intraday Session Filter** (e.g., `0930-1545`) and **Flatten Outside Session** to avoid overnight gaps.
4. **Non-Repainting Design**: The strategy uses `calc_on_every_tick=false` and `process_orders_on_close=false`, meaning signals are evaluated on confirmed bar closes and filled at the next bar's open.

## Suggested Short-Term Starting Presets

| Style / Timeframe | `stop_mult` | `t1_r` / `t2_r` | `min_post_prob` | `bayes_decay` | `cooldown_bars` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Scalping (3m–5m)** | `1.8` | `0.8` / `1.4` | `0.60` | `0.15` | `3` |
| **Intraday Swing (15m–30m)** *(Default)* | `2.5` | `1.0` / `1.5` | `0.58` | `0.12` | `3` |
| **Multi-Day Short-Term (1H–4H)** | `2.5` | `1.0` / `2.0` | `0.56` | `0.10` | `2` |
