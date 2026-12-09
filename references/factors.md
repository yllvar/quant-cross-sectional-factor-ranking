# The factors in this skill — formulas, defaults, failure modes

All six scores share one skeleton: compute a score from **past data only**,
rank the universe cross-sectionally, hold top/bottom quantile
(`rank_long_short`, gross = 2, dollar-neutral) or top slice only
(`rank_long_only`), rebalance, charge costs next-bar. What differs is the
score — and its failure mode. (Distilled from the factor literature; original
papers cited per factor below.)

## 1. 12-1 momentum (`momentum_cross_sectional.py`)

- **Score:** cumulative return from month *t*−12 to *t*−1 (skip the last month — short-term reversal contaminates it). Industry variant: same score on sector ETFs instead of stocks.
- **Defaults:** `--lookback 252 --skip 21 --top 0.2`, monthly.
- **Why it might work:** underreaction/late-arriving information; trends persist for months.
- **How it fails:** momentum crashes after sharp rebounds (the short leg of beaten-down names explodes); turnover ~12×/yr means costs decide net vs gross — always judge net.
- **Lit:** Jegadeesh & Titman (1993), *Returns to buying winners and selling losers*, J. Finance; Moskowitz, Ooi & Pedersen (2012), *Time series momentum*, JFE.

## 2. Short-term reversal (`short_term_reversal.py`)

- **Score:** last 5-day return (buy biggest losers, short biggest winners).
- **Defaults:** `--lookback 5`, weekly rebalance.
- **Why:** liquidity provision — last week's losers were oversold by impatient sellers.
- **How it fails:** **dies on costs** fastest of all factors here; weekly turnover at 10 bps can eat the entire gross edge. Demand 2×-cost survival before believing it.
- **Lit:** Lehmann (1990), *Fads, martingales, and market efficiency*, QJE.

## 3. Low volatility (`low_volatility.py`)

- **Score:** −(past ~252d volatility); hold the calmest 30% (`--window 252`, `rank_long_only(-vol, 0.3)`).
- **Why:** leverage-constrained investors overpay for lottery-like volatile names; benchmarked managers hug volatile stocks.
- **How it fails:** long-only equity beta disguised as alpha — check alpha/beta regression; low-vol can lag violently in melt-ups.
- **Lit:** Baker, Bradley & Wurgler (2011), *Benchmarks as limits to arbitrage*, JFE.

## 4. Betting against beta (`betting_against_beta.py`)

- **Score:** −(1y beta vs market); long low-beta, short high-beta, scaled toward zero net beta (`--window 252`).
- **Why:** the security market line is empirically flatter than CAPM predicts.
- **How it fails:** funding/leverage costs on a zero-beta book are real; beta estimated on ~30 names is noisy — widen the universe before trusting it.
- **Lit:** Frazzini & Pedersen (2014), *Betting against beta*, JFE.

## 5. 52-week-high proximity (guide-only — adapt the momentum script)

- **Score:** price ÷ 52-week high (near 1.0 = at highs). Rank descending; top quintile long.
- **Why:** anchoring underreaction — investors anchor on the high and adjust slowly.
- **How it fails:** overlaps heavily with 12-1 momentum (don't claim both edges separately); highs cluster in bubbles.
- **Lit:** George & Hwang (2004), *The 52-week high and momentum investing*, J. Finance.

## 6. Residual momentum (guide-only — needs a factor model first)

- **Score:** momentum computed on returns *residual* to a factor model (e.g. market/size/value), not raw returns.
- **Why:** strips systematic tilts out of plain momentum for a cleaner signal.
- **How it fails:** factor-model choice *is* a parameter — fit factors only on past data; if residuals still load on momentum of factors, you've renamed, not removed, exposure.
- **Lit:** Blitz, Huij & Martens (2011), *Residual momentum*, J. Empirical Finance.

## Worked numeric example (do this by hand once)

Five stocks, past-year returns: A +40%, B +25%, C +5%, D −10%, E −30%.
Top-40% long / bottom-40% short (`top=0.4`, 2 names per leg of 5):
long A, B; short D, E; dollar-neutral weights ≈ +0.5, +0.5, 0, −0.5, −0.5
(gross 2). If next month A +2%, B +1%, D −1%, E 0%: long-short return =
0.5·2% + 0.5·1% − 0.5·(−1%) − 0.5·0% = **+2.0% gross**, minus turnover costs
on the *changes* only. The arithmetic is trivial; the honesty is in the
score timing (past only) and the costs.

## Choosing between scores

| If your hypothesis is… | Use | Watch out |
|---|---|---|
| Information diffuses slowly | 12-1 momentum | crashes, turnover costs |
| Last week's moves overshoot | short-term reversal | dies on costs — check net first |
| Boring stocks are mispriced | low volatility | hidden beta; judge alpha, not return |
| CAPM overpays for beta | betting against beta | leverage/funding costs |
| Anchoring drives slow adjustment | 52-week high | overlaps momentum |
| Want momentum net of factors | residual momentum | factor-model leakage |

## Universal warnings

- Yahoo/default universes are **today's survivors** — disclose survivorship bias in every result, or use a point-in-time universe.
- Every variant tried must be counted; t-stat hurdle rises accordingly (≥3 after extensive search).
- Synthetic data has no factor structure: `--synthetic` net Sharpe materially ≠ 0 means leakage.
