# Running the bundled scripts

## Setup (once)

```bash
cd <this-skill>/scripts
python3 -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Always run `--synthetic` **first** (offline, random data): the strategy must
look like noise there. A brilliant synthetic result = leakage. Then run real
data (needs internet; Yahoo via yfinance).

## Per-script reference

Common flags on every script (from the shared engine): `--tickers`,
`--start`, `--end`, `--cost-bps` (default 10), `--synthetic`, `--plot`
(writes `<name>.png` to the current directory).

| Script | Own flags (defaults) | Why these defaults |
|---|---|---|
| `momentum_cross_sectional.py` | `--lookback 252 --skip 21 --top 0.2` | 12-1 momentum is the classic formation; skip-month avoids reversal contamination; top/bottom quintile is the literature default |
| `low_volatility.py` | `--window 252 -vol, top 30%` | 1y vol estimate balances stability vs responsiveness; calmest 30% ≈ defensive portfolios in the literature |
| `betting_against_beta.py` | `--window 252` | 1y daily beta vs market; scaling targets ~0 net beta |
| `short_term_reversal.py` | `--lookback 5` | one trading week — the horizon where liquidity-overshoot reversal lives |

## Example commands

```bash
# offline sanity (must be ~0 Sharpe net of costs)
python momentum_cross_sectional.py --synthetic
# real data, custom universe/period/costs, with plot
python momentum_cross_sectional.py --tickers SPY QQQ DIA GLD --start 2015-01-01 --cost-bps 15 --plot
python short_term_reversal.py --lookback 5 --synthetic
python low_volatility.py --help
```

## Captured real output (`--synthetic`, momentum — random data)

```
==============================================================================
 XS momentum 12-1   |   avg annual turnover: 12.7x   |   hold-out starts 2020-01-01
==============================================================================
XS momentum 12-1 (net, full)       20.7   -1.30  15.73   -0.00   -0.02   -53.25        51.0
XS momentum 12-1 (gross, full)     20.7   -0.03  15.72    0.08    0.35   -45.97        51.1
```

Read it as the engine does: gross ≈ 0 on noise (correct), net < 0 at 12.7×
turnover (costs are real), t-stat ≈ 0. **If your change makes the synthetic
net Sharpe clearly positive, you introduced leakage — revert and find it.**

## Limits (on purpose)

Daily bars, close-to-close fills, next-bar execution, a simple proportional
cost model, free Yahoo data with survivorship bias. This is a teaching
engine: honest about its simplifications, not a production backtester.
