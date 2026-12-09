# cross-sectional-factor-ranking

Rank a universe by a score (12-1 momentum, short-term reversal, low volatility, beta, 52-week-high proximity, residual momentum) and hold the top/bottom quantile — long-only or dollar-neutral long-short — rebalanced and charged costs on the qtlib engine.

![license](https://img.shields.io/badge/license-MIT%20code%20·%20CC%20BY%204.0-blue) ![skill](https://img.shields.io/badge/Claude%20Code-skill-191919) ![version](https://img.shields.io/badge/version-0.2.0-D97757)

One skeleton, six scores: compute each ticker's score from past data only,
rank cross-sectionally, hold the extreme quantile, rebalance monthly (weekly
for reversal), costs on every trade, next-bar execution. The differences that
matter — formula, defaults, failure mode — are tabulated in
`references/factors.md`.

## What this skill does

Given a universe and a hypothesis ("winners keep winning", "last week's losers
bounce", "calm stocks are mispriced"…), Claude using this skill will pick the
matching score, run the bundled script `--synthetic` first (must look like
noise), then on real data, and report net/gross × full/hold-out with turnover
and t-stat — including the 2×-cost check that kills most reversal claims.

## When to use it — and when not

**Use it when:** the signal is a *relative ranking across many tickers at one
date* — momentum/reversal/low-vol/BAB/52-week-high/residual scores.

**Use a different skill when:** each asset's own trend decides its position
([`quant-trend-following-gtaa`](https://github.com/yllvar/quant-trend-following-gtaa));
one pair's spread is the trade
([`quant-pairs-statistical-arbitrage`](https://github.com/yllvar/quant-pairs-statistical-arbitrage));
you only want the concept explained
([`quant-strategy-explainer`](https://github.com/yllvar/quant-strategy-explainer)).

## Install

```bash
git clone https://github.com/yllvar/quant-cross-sectional-factor-ranking.git ~/.claude/skills/cross-sectional-factor-ranking
```

Per-project: clone into `.claude/skills/cross-sectional-factor-ranking/`
instead. Or unzip the release asset from
[Releases](https://github.com/yllvar/quant-cross-sectional-factor-ranking/releases).

### Requirements

- Python 3.10+
- `pip install -r scripts/requirements.txt` (pandas, numpy, yfinance, matplotlib)
- Real-data runs need internet (Yahoo via yfinance); `--synthetic` runs fully offline.

## Try it

- "Rank these 30 stocks by 12-1 momentum, buy top quintile, short bottom"
- "Backtest buying last week's losers and shorting the winners weekly"
- "Hold the calmest 30% of this universe by volatility"

Or in Claude Code: `/cross-sectional-factor-ranking`

## Worked example

Ranking arithmetic (the whole method in miniature): five stocks with
past-year returns A +40%, B +25%, C +5%, D −10%, E −30%. Top-40%/bottom-40%
long-short → long A, B (+0.5 each), short D, E (−0.5 each). Next month
A +2%, B +1%, D −1%, E 0% → **+2.0% gross**, minus costs on weight *changes*.
Full per-factor formulas and the choosing table: `references/factors.md`.

Captured real run (`--synthetic`, random data — near-zero gross is correct,
net < 0 is costs at 12.7× turnover):

```
XS momentum 12-1 (net, full)    20.7y  CAGR -1.30%  Sharpe -0.00  t -0.02
XS momentum 12-1 (gross, full)  20.7y  CAGR -0.03%  Sharpe  0.08  t  0.35
```

A clearly positive net Sharpe on synthetic data would prove leakage.

## How it works

`load_prices` (Yahoo adjusted daily, or synthetic) → score from past data
only → `rank_long_short`/`rank_long_only` quantile weights →
`rebalance_monthly` → `backtest(lag=1, cost_bps)` → `report()` prints
net/gross × full + untouched last-30% hold-out. Claude reads
`references/factors.md` for the chosen score and `references/running-scripts.md`
for flags/setup.

## Failure modes (read before trusting it)

- **Momentum crashes** after sharp rebounds (short leg explodes).
- **Cost death**, especially reversal at weekly turnover — demand the 2×-cost run.
- **Survivorship bias** in default universes — disclose it or go point-in-time.
- **Hidden beta** in long-only low-vol (judge alpha, not return).

## Troubleshooting

- **`ModuleNotFoundError: qtlib`** — run from this repo's `scripts/` dir.
- **`No data downloaded`** — check tickers/internet, or use `--synthetic`.
- **NaN/empty early rows** — expected: 252d lookbacks need a burn-in year.
- **`--plot` output** — PNG written to your current directory.

## Repository layout

```
cross-sectional-factor-ranking/
├── SKILL.md            # trigger + workflow + score menu
├── references/
│   ├── factors.md          # six scores: formulas, defaults, failure modes
│   ├── running-scripts.md  # setup, flags with rationale, captured output
│   └── glossary.md         # shared terms (vendored, pinned)
├── scripts/
│   ├── qtlib.py            # vendored engine (pinned)
│   ├── momentum_cross_sectional.py
│   ├── low_volatility.py
│   ├── betting_against_beta.py
│   ├── short_term_reversal.py
│   └── requirements.txt
├── evals/trigger-cases.yml
└── .factory.lock.json
```

## Scripts

| Script | Own flags (defaults) | Why |
|---|---|---|
| `momentum_cross_sectional.py` | `--lookback 252 --skip 21 --top 0.2` | classic 12-1; skip-month avoids reversal contamination |
| `low_volatility.py` | `--window 252`, calmest 30% | 1y vol; defensive-sleeve convention |
| `betting_against_beta.py` | `--window 252` | 1y beta, scaled to ~0 net beta |
| `short_term_reversal.py` | `--lookback 5` | one-week liquidity overshoot horizon |

Common flags: `--tickers --start --end --cost-bps --synthetic --plot`.
Full guide: `references/running-scripts.md`.

## Related skills

- [`quant-trend-following-gtaa`](https://github.com/yllvar/quant-trend-following-gtaa) — absolute per-asset trend
- [`quant-volatility-targeting-risk-parity`](https://github.com/yllvar/quant-volatility-targeting-risk-parity) — vol scaling only
- [`quant-honest-backtest`](https://github.com/yllvar/quant-honest-backtest) — audit the result
- [`quant-backtest-engine`](https://github.com/yllvar/quant-backtest-engine) — the shared engine

## Versioning & provenance

Version `0.2.0` (see `CHANGELOG.md`). Built by a skill factory from an
open-source course repository — see `NOTICE`. Vendored engine pinned in
`.factory.lock.json`; fixes land via factory syncs (`CONTRIBUTING.md`).

## Licence

Dual licence: **code MIT** (`LICENSE`), **prose CC BY 4.0**
(`LICENSE-CC-BY.md`), attribution in `NOTICE`. Educational only, not
financial advice.
