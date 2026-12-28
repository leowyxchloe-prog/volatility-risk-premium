# Does selling volatility still pay after costs and crash risk?

Options on the S&P 500 are usually priced at a higher volatility than what the market later delivers. This gap, the **variance risk premium (VRP)**, is why academic studies find that selling volatility earns money on average.

This project tests whether that still holds once **transaction costs, slippage and crash risk** are included. It measures the premium, forecasts realised volatility, backtests monthly short-volatility rules out of sample, and builds an implied volatility surface to see where the premium and the risk sit.

**Short answer:** only modestly, it needs filters, and how well it works depends heavily on timing luck.

## Key findings

| | Result |
|---|---|
| **The premium is real but thin** | VIX exceeded next-month realised volatility on 92% of days, but settled the way a variance swap settles, the premium averages only 3.6 vol points |
| **Costs eat most of it** | Always selling volatility has a test-period Sharpe of 0.72 before costs and about zero (0.03) at 2 vol points per trade |
| **Forecasting helps a little** | HAR + implied volatility forecasts realised volatility with an out-of-sample R² of 0.43; LightGBM is significantly worse |
| **Filters are what work** | A VIX term-structure filter lifts Sharpe to 1.15 before costs and keeps it positive at 2 vol points; adding an HAR threshold helps further |
| **Crash risk is the real cost** | Every rule has a monthly start date that loses about 250 vol points in March 2020; the premium is concentrated in short-dated downside puts |

## Method

### 1. Measuring the premium

VRP = VIX − realised volatility over the next 21 trading days, the horizon VIX prices. Realised volatility is measured three ways:

| Estimator | Role |
|---|---|
| Close-to-close (squared returns, no demeaning) | **Settles P&L**, because variance swaps settle this way |
| Overnight gap² + Rogers-Satchell | **Forecasting**: less noisy, and gives the daily series HAR needs |
| Yang-Zhang | Robustness check |

| Estimator | Mean VRP (vol points) | % of days positive | Skew |
|---|---|---|---|
| Main (overnight + Rogers-Satchell) | 6.27 | 91.8% | −1.66 |
| Yang-Zhang | 5.96 | 91.4% | −1.84 |
| Close-to-close | 3.49 | 82.5% | −3.51 |
| Settlement (variance swap) | 3.55 | 83.3% | −3.67 |

The strong negative skew means small, frequent gains and rare, very large losses.

### 2. Forecasting realised volatility

HAR models regress next-month log variance on daily, weekly and monthly averages of past variance, with VIX, the term-structure slope (VIX3M − VIX) and recent negative returns as extra features. LightGBM tests for non-linear effects.

Models are refit every year on all earlier data (walk-forward, with a 21-day purge between training and test data) and evaluated out of sample from 2013 to 2026 on 3,487 days.

| Model | QLIKE | RMSE | R² | Bias |
|---|---|---|---|---|
| Naive (last month's RV) | 0.405 | 6.79 | 0.09 | −0.07 |
| VIX | 0.398 | 7.85 | −0.22 | +5.25 |
| HAR | 0.295 | 5.74 | 0.35 | +0.62 |
| HAR + VIX | 0.295 | 5.43 | 0.42 | −0.27 |
| **HAR + VIX + slope** | 0.292 | **5.39** | **0.43** | −0.26 |
| HAR + all | **0.291** | 5.42 | 0.42 | −0.21 |
| LightGBM | 0.333 | 5.50 | 0.40 | −0.37 |

Diebold-Mariano tests show that:
- **VIX adds information beyond past volatility**, significantly on squared error (p = 0.001) but not on QLIKE (p = 0.98), so it helps most in volatile periods.
- **The slope and negative returns add nothing significant** (p ≥ 0.5).
- **LightGBM is significantly worse** than the linear model on QLIKE (p = 0.002).

VIX on its own overpredicts by 5.2 vol points on average. That bias is the premium itself.

### 3. Backtesting short-volatility rules

Each month, the strategy sells 21-day variance at the VIX level and holds to expiry, a variance-swap proxy. P&L per unit of vega, in vol points:

```
P&L = (VIX² − RV_settle²) / (2 × VIX)
```

| Rule | Sells when |
|---|---|
| Always short | Every month |
| HAR-timed | VIX − HAR forecast > threshold |
| Contango only | VIX3M > VIX (market not in stress) |
| HAR + contango | Both |

The HAR threshold was chosen on 2013–2018 data only, then frozen. Everything below is from the **2019–2026 test period** (95 monthly trades).

**Sharpe ratio by transaction cost (vol points per trade):**

| Rule | 0 | 0.5 | 1.0 | 1.5 | 2.0 |
|---|---|---|---|---|---|
| Always short | 0.72 | 0.55 | 0.37 | 0.20 | 0.03 |
| HAR-timed | 1.06 | 0.87 | 0.69 | 0.50 | 0.31 |
| Contango only | 1.15 | 0.93 | 0.72 | 0.51 | 0.29 |
| HAR + contango | 2.49 | 2.19 | 1.87 | 1.54 | 1.19 |

**At 1 vol point of cost:**

| Rule | Trades | Worst trade | Max drawdown | Breakeven cost |
|---|---|---|---|---|
| Always short | 95 | −60.9 | −111.8 | 2.1 |
| HAR-timed | 79 | −50.7 | −50.9 | 2.8 |
| Contango only | 89 | −60.9 | −61.1 | 2.7 |
| HAR + contango | 73 | −11.6 | −17.8 | 3.6 |

### 4. Robustness

The results above use one monthly start date. Repeating the backtest for all 21 possible start dates gives a more honest picture:

| Rule (1 vol point of cost) | Mean Sharpe | Range | Mean worst trade |
|---|---|---|---|
| Always short | 0.17 | −0.10 to 0.49 | −146.8 |
| HAR-timed | 0.27 | −0.12 to 1.00 | −130.9 |
| Contango only | 0.76 | −0.15 to 2.37 | −104.2 |
| HAR + contango | 0.92 | −0.17 to 2.30 | −84.8 |

- **The ranking holds**: both filters help, and combining them helps most.
- **The main start date was lucky for most rules.** Always short and the HAR rules average about half the Sharpe shown in the main backtest.
- **The HAR threshold is fragile.** Training Sharpe was flat up to a threshold of 2.0, then jumped at 4.0, the highest value the rules allowed. That looks more like noise than a real signal.
- **No rule escapes the crash on every start date.** A filter checked once a month can't avoid a crash that starts within the month.

A block bootstrap gives the chance of a negative Sharpe after costs as 17% for always short, 3% for contango only, 2% for HAR-timed and 0% for HAR + contango, although it reuses the main start date's returns and so inherits its luck.

### 5. Implied volatility surface

The surface is built from a snapshot of 18,245 SPX option prices on 14 December 2026:

1. Mid prices where both bid and ask are quoted, otherwise same-day last trades.
2. A forward price for each expiry from put-call parity near the money, which handles dividends without assuming a yield.
3. Implied volatilities computed from out-of-the-money options with Black-76, rather than Yahoo's unreliable implied volatility field.
4. A cubic smile fitted for each expiry, then interpolated across maturities in total variance.

Findings:
- **Steep downside skew:** a 10% out-of-the-money 1-month put is priced 9.1 vol points above at-the-money.
- **Skew flattens with maturity**, so crash risk is priced most heavily at short horizons, where this strategy trades.
- **VIX (24.61) sits above 30-day at-the-money volatility (19.88).** VIX includes out-of-the-money puts, so part of the premium is really payment for crash protection.
- **Calendar-arbitrage check:** 78 of 1,952 checks fail (4%), mostly among thinly traded out-of-the-money calls, because the snapshot was taken after the close.

## Running it

```bash
git clone https://github.com/leowyxchloe-prog/volatility-risk-premium.git
cd volatility-risk-premium
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
jupyter lab notebooks/ivr.ipynb
```

The notebook runs offline in under a minute using the files in `data/`. Delete a price file to download it again from Yahoo Finance or FRED. Section 7 uses the saved 14 December 2026 option snapshot; set `SNAPSHOT = None` to download a fresh option chain.

## Project structure

```
├── notebooks/
│   └── ivr.ipynb                       full analysis
├── data/
│   ├── spx.parquet                     S&P 500 daily OHLC (Yahoo Finance)
│   ├── vix.parquet                     VIX (Yahoo Finance)
│   ├── vix3m.parquet                   VIX3M (Yahoo Finance)
│   ├── tbill_3m.parquet                3-month T-bill rate (FRED)
│   └── spx_options_YYYYMMDD.parquet    SPX option chain snapshots
└── requirements.txt
```

## Limitations

- A variance-swap proxy rather than real option trades, with VIX as the strike
- No margin or position sizing, so P&L is in vol points: Sharpe and drawdown are meaningful, but totals aren't returns
- Flat cost assumptions, plus one stress-cost scenario
- A stress filter checked only once a month
- An HAR threshold chosen at the edge of its allowed range
- A single-day volatility surface snapshot

## Next steps

- Daily rather than monthly stress checks
- A smoother way to choose the HAR threshold, or averaging over thresholds
- Using skew as a filter
- Historical option data, to backtest the trade with real options priced off the surface