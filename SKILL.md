---
name: cross-sectional-factor-ranking
description: Rank a universe of tickers by a score (12-1 momentum, short-term reversal, low volatility, beta, 52-week-high proximity, residual momentum) and hold the top/bottom quantile, long-only via rank_long_only or dollar-neutral long-short via rank_long_short, rebalanced monthly or weekly on the qtlib engine. Use when the strategy is "rank stocks/ETFs by X, buy the top, short the bottom" or comparing factor scores on one universe.
license: MIT (code) / CC BY 4.0 (prose) — see LICENSE
---

# Cross-sectional factor ranking

## When to use / when not

- Use when: the signal is a **relative ranking across many tickers at one date** (cross-sectional), then quantile weights.
- Do not use for: per-asset absolute trend rules (use `trend-following-gtaa`); one pair's spread (use `pairs-statistical-arbitrage`); single-asset volatility scaling (use `volatility-targeting-risk-parity`).

## Score menu (script → guide)

| Score | Script (`scripts/`) | Guide (`references/`) | Notes |
|---|---|---|---|
| 12-1 momentum (sector ETFs) | `momentum_cross_sectional.py` | `factors.md` §1 | `--lookback 252 --skip 21 --top 0.2`, monthly, long-short |
| Low volatility | `low_volatility.py` | `factors.md` §3 | `--window 252`, hold calmest 30%, long-only |
| Betting against beta | `betting_against_beta.py` | `factors.md` §4 | beta vs market ~0, `--window 252` |
| Short-term reversal | `short_term_reversal.py` | `factors.md` §2 | `--lookback 5`, weekly; watch costs kill it |
| 52-week-high proximity | (adapt momentum script) | `factors.md` §5 | guide-only: score = price / 52w high |
| Residual momentum | (adapt momentum script) | `factors.md` §6 | guide-only: rank factor-residual returns; needs a factor model first |

## Workflow

1. **Pick the score and universe; disclose survivorship bias.** Yahoo universes are today's survivors — say so in the output. Prefer a point-in-time universe when available.
2. **Compute the score from past data only** (rolling windows, skip-month for 12-1 momentum), rank cross-sectionally (`rank_long_short(score, top)` gross=2 dollar-neutral, or `rank_long_only(score, top)`).
3. **Rebalance** (`rebalance_monthly` unless the strategy is weekly like reversal); costs on every trade via `backtest(..., lag=1)` — reversal especially dies on costs, always show net.
4. **Run `--synthetic` first** (must not look brilliant on noise), then real data: `python scripts/<script>.py --help` lists flags; `--tickers/--start/--end/--cost-bps/--plot` are common.
5. **Interpret**: net vs gross, full vs last-30% hold-out, t-stat, turnover. A factor that only works gross is a cost story, not an edge.

## Worked example

Ranking arithmetic (by hand, once): five stocks with past-year returns
A +40%, B +25%, C +5%, D −10%, E −30%. Top-40% / bottom-40%
(`rank_long_short(score, 0.4)`) → long A, B (+0.5 each), short D, E (−0.5
each), gross 2. Next month A +2%, B +1%, D −1%, E 0% → 0.5·2 + 0.5·1 −
0.5·(−1) − 0.5·0 = **+2.0% gross**, minus costs on weight *changes* only.
The code path is identical at universe scale — the honesty is in score
timing (past data only) and charging those costs.

Captured `--synthetic` run (random data — near-zero gross is correct):

```
XS momentum 12-1 (net, full)    20.7y  CAGR -1.30%  Sharpe -0.00  t -0.02  turnover 12.7x
XS momentum 12-1 (gross, full)  20.7y  CAGR -0.03%  Sharpe  0.08  t  0.35
```

Net < 0 on noise is the cost line working as designed; a clearly positive
net Sharpe there means leakage.

## Decision table

| Situation | Action |
|---|---|
| Score is *relative across tickers at one date* | This skill |
| Each asset's own trend decides its position | `trend-following-gtaa` |
| Synthetic net Sharpe clearly > 0 | Leakage hunt: lag, universes, full-sample stats |
| Gross edge dies at 2× costs (esp. reversal) | Reject or redesign turnover down |
| Hold-out t < 2 (or < 3 after many variants) | Unproven — state years-to-trust, don't claim edge |

## Failure modes

- **Momentum crashes**: after sharp rebounds the short leg (beaten-down names) explodes upward — worst drawdowns cluster there.
- **Survivorship**: default universes are today's survivors; disclose or use point-in-time constituents.
- **Cost death**: reversal and 12-1 at high turnover live/die on the cost assumption — always show the 2×-cost run.
- **Factor overlap**: 52-week-high ≈ momentum; low-vol long-only is partly beta — check alpha/beta before claiming distinct edges.

## Troubleshooting

- **`ModuleNotFoundError: qtlib`** — run from this skill's `scripts/` dir (`python scripts/<name>.py ...`); qtlib is vendored there.
- **`No data downloaded`** — check tickers/internet, or use `--synthetic` offline.
- **Empty/NaN early rows** — expected: 252d lookbacks need a burn-in year; the engine drops/scalps those weights.
- **Slow first run** — yfinance downloads once per ticker set; `--synthetic` is instant.

## References (read only the section for your score)

- `references/factors.md` — all six scores: formulas, defaults and why, failure modes, worked ranking example, choosing table.
- `references/running-scripts.md` — setup, per-script flags with rationale, example commands, captured synthetic output, engine limits.
- `references/glossary.md` — plain-English terms, when present.

## Scripts

Vendored qtlib engine (`scripts/qtlib.py`, pinned in `.factory.lock.json`) plus the four CLIs in the table above. Install: `pip install -r scripts/requirements.txt`.
