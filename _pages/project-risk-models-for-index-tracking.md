---
layout: single
title: "Which risk model for an index mandate? Covariance estimators and tracking error on 49 US industries"
permalink: /projects/risk-models-for-index-tracking/
author_profile: true
og_image: og-project-risk-models-for-index-tracking.png?v=20261128
description: "Runs a long-only index-tracking mandate on Ken French's 49 US industries from 1979 to 2026 with six covariance estimators."
---

<p class="pback"><a href="/projects/">&larr; Investment research</a> &middot; Risk models</p>

<p class="plinks"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/risk-models-for-index-tracking/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/risk-models-for-index-tracking/companion/industry_tilts_factor_exposures.html" target="_blank" rel="noopener"><i class="fas fa-calculator" aria-hidden="true"></i> Companion page</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/risk-models-for-index-tracking/note/risk-models-for-index-tracking_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/risk-models-for-index-tracking" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>

An index fund needs no return forecast, only a covariance matrix, i.e., an estimate of how the assets' returns move together. This study asks whether the choice of covariance estimator, i.e., the method that estimates that matrix from past returns, matters when a long-only portfolio must track its benchmark, the portfolio of Ken French's 49 US industries each at its share of their total market value, under a mandate, from July 1979 to August 2026. The outcome is the tracking error, i.e., the standard deviation of the active return, the portfolio's return less the benchmark's, as a figure for a year, and a basis point is one hundredth of a percentage point. Among the estimators built from three years of daily returns, the choice changes the realised tracking error by up to about 10 per cent: the six-factor and principal-component models, two of the six estimators compared below, realise 7 to 9 basis points a year more than the sample covariance's 84.7.

Dom, Howard, Jansen and Lohre (2025)<sup id="ref-1"><a href="#note-1">1</a></sup> ask this question of the minimum-variance portfolio, i.e., the fully invested portfolio with the lowest variance, of the 500 largest US stocks. They find that, when weights may be negative, shrinkage, alone or combined with weights that favour recent returns, realises a lower volatility than the sample covariance, while RiskMetrics, which favours recent returns without shrinkage, does not. Most of this advantage disappears once the portfolio is long-only with a cap on each stock's weight and a penalty on trading, although favouring recent returns still lowers volatility. A mandate constrains the portfolio in a different way, holding each position close to its benchmark weight and capping trading, and the variance minimised under it, that of the return relative to the benchmark, is more than a hundred times smaller than the market's. The study compares six covariance estimators: the sample covariance, Ledoit-Wolf shrinkage, a six-factor model and a principal-component model, each on three years of daily returns, RiskMetrics (an exponentially weighted covariance of five years of daily returns), and the sample covariance of 120 monthly returns. A robust portfolio, built from the four estimators on three years of daily returns and the sample covariance of 120 monthly returns, is the portfolio whose largest forecast of the five is as small as possible.

**The mandate.** Each month an optimiser, i.e., the routine that chooses the portfolio's weights from an estimated covariance matrix within the mandate's rules, holds the long-only portfolio with the smallest forecast tracking error under the mandate. The mandate holds the bound, i.e., each industry other than Coal, Oil and Utilities within 2 percentage points of its benchmark weight, and the industry tilt, i.e., those three at no more than half their benchmark weight. It also excludes tobacco and weapons, caps one-way turnover, i.e., the share of the portfolio sold, at 2 per cent a month, the turnover limit, and holds the portfolio's beta, i.e., the sensitivity of its return to the benchmark's, at one. The four estimators built from three years of daily returns realise 84.7 to 93.4 basis points a year of tracking error. On monthly returns the six-factor and principal-component models realise 7 to 9 basis points a year more than the sample covariance and than shrinkage. Each of these four differences is statistically significant at the 5 per cent level on the paired variance test of Ledoit and Wolf (2011)<sup id="ref-2"><a href="#note-2">2</a></sup> after Holm's correction, a correction that sets a stricter threshold for each test when more than one is run together. Measured on daily returns, the principal-component model realises 3.4 and the six-factor model 4.1 basis points a year more than the sample covariance, each statistically significant at the 5 per cent level after Holm's correction across the six comparisons. Against the sample covariance on the same five years of daily returns, the data rule out a gain from RiskMetrics, i.e., a lower tracking error, as large as the one Dom, Howard, Jansen and Lohre report.

**Why the structured models realise more.** The six-factor and the principal-component model, the two structured models, set the covariance between the residuals of different industries, i.e., the parts of their returns the models do not explain, to zero. With half of that covariance included, their excess over the sample covariance is 1.6 to 2.1 basis points a year on monthly returns, neither statistically significant at the 5 per cent level after Holm's correction, and on daily returns they realise 74.41 and 74.37 basis points a year against the sample covariance's 74.46. When the four estimators built from daily returns use only the last three months of them, the two models realise 2.2 to 2.3 basis points a year less than the sample covariance of the same three months on daily returns, each difference statistically significant at that level after Holm's correction.

**The forecasts.** Every estimator's forecast of the tracking error is too low. Over 1979 to 2026 the realised active return is 22 to 39 per cent more volatile than forecast for the five estimators built from daily returns, and 61 per cent for the sample covariance of 120 monthly returns. The shortfall is statistically significant at the 5 per cent level on a block bootstrap before 2000 for every estimator, and from 2000 only for the sample covariance of 120 monthly returns, and the data rule out a bias statistic, i.e., the standard deviation of the realised active return divided by its forecast, above 1.24 from 2000 for the five estimators built from daily returns.

**The minimum-variance portfolios.** Dom, Howard, Jansen and Lohre judge estimators by the volatility of the minimum-variance portfolio built from each. Judged that way, the two structured models realise 0.95 to 1.58 percentage points a year more volatility than the sample covariance when weights may be negative, on monthly and on daily returns, each difference statistically significant at the 5 per cent level after Holm's correction. When weights may not be negative, the same two models realise within 0.06 points of the sample covariance, and on monthly returns none of the five differences from the sample covariance is statistically significant at that level, and the data rule out a difference of more than about 0.4 percentage points a year for the four estimators built from daily returns and about 1.0 for the sample covariance of 120 monthly returns. On daily returns, RiskMetrics realises 0.20 percentage points a year less than the sample covariance, as in the paper, and the sample covariance of 120 monthly returns 1.28 more, both statistically significant at the 5 per cent level after Holm's correction.

**The industry tilt and the four factors.** Under the industry tilt alone, i.e., the mandate without its exclusions and its beta of one, the active return is +1.8 to +6.9 basis points a year, which is not statistically significant at the 5 per cent level, and the data rule out a cost of more than about 21 basis points a year. The factor tilt is the sum of the portfolio's active exposures to value, profitability, investment and momentum, four factors, i.e., returns of long-short portfolios sorted on a company characteristic. When the optimiser makes it as large as it can within a risk budget of 100 basis points a year of forecast tracking error, the optimised portfolios' forecast exposure, computed with each industry's betas from the three years before the month, is 0.095 to 0.140 in beta units, i.e., the portfolio's beta to a factor less the benchmark's, summed over the four, and their realised exposure, measured on the returns, is 0.40 to 0.56 of it. Their realised tracking error is 115.6 to 150.1 basis points a year, 16 to 50 per cent above the risk budget, and no optimised portfolio's active return, +2.3 to +15.5 basis points a year, is statistically significant at the 5 per cent level. At the realised tracking errors, an active return would have to be about 33 to 43 basis points a year to be statistically significant.

The sample boundaries and every setting are in the repository, each with its source, and the expectations of the mandate and of the factor tilt were written before the code that tests them ran. A companion page, linked at the top of this page, works through how holding some industries below their benchmark weight creates exposures to the factors. The study Optimal versus naive diversification<sup id="ref-3"><a href="#note-3">3</a></sup> sets the optimised portfolios beside naive portfolios that meet the same rules without a covariance estimate. French's data are downloaded at run time and never committed, and the code is public on GitHub<sup id="ref-4"><a href="#note-4">4</a></sup>.

## Terms

- **Covariance matrix**: the table of the variances and covariances of the 49 industries' returns, 1,225 different numbers.
- **Covariance estimator**: a method for estimating the covariance matrix from a window of past returns. An estimator is said to realise the tracking error of the optimised portfolio built with it.
- **Shrinkage**: pulling an estimate part of the way towards a simpler target.
- **Active return**: the portfolio's return less the benchmark's.
- **Tracking error**: the standard deviation of the active return, as a figure for a year. It is forecast before the month and realised after it.
- **Basis point**: one hundredth of a percentage point.
- **Benchmark**: the portfolio of the 49 industries each at its share of their total market value.
- **Optimiser**: the routine that chooses the portfolio's weights each month from an estimated covariance matrix, within the mandate's rules, starting from the previous month's weights.
- **Robust portfolio**: the portfolio whose largest forecast across five of the estimators is as small as possible.
- **Industry tilt**: holding Coal, Oil and Utilities at no more than half their benchmark weight.
- **Bound**: each industry other than Coal, Oil and Utilities held within 2 percentage points of its benchmark weight.
- **Turnover limit**: at most 2 per cent of the portfolio sold each month, i.e., one-way turnover of 2 per cent.
- **Industry tilt alone**: the mandate without its exclusions and its beta of one, i.e., long-only with the bound, the turnover limit and the industry tilt.
- **Structured model**: the six-factor model, which builds the covariance from the six factors, or the principal-component model, which builds it from the benchmark and the four largest principal components of the part of the returns the benchmark does not explain, each with each industry's own variance.
- **Residual**: the part of a return a model does not explain.
- **Holm's correction**: a rule that sets a stricter threshold for each test when more than one is run together, so that the chance of any false rejection across them stays at or below 5 per cent.
- **Minimum-variance portfolio**: the fully invested portfolio with the lowest variance under a covariance estimate.
- **Factor**: the return of a long-short portfolio sorted on a company characteristic, e.g., profitability. The six used here are the market, size, value, profitability, investment and momentum.
- **Factor tilt**: the sum of the portfolio's active exposures to value, profitability, investment and momentum, which the optimiser makes as large as it can within the risk budget.
- **Risk budget**: the limit on the forecast tracking error under the factor tilt.
- **Bias statistic**: the standard deviation of the realised active return divided by its forecast, 1 for an accurate forecast and above 1 when the forecast is too low.
- **Forecast exposure**: the sum of the portfolio's active exposures to the four factors, computed with each industry's betas from the three years before the month.
- **Realised exposure**: the sum of the slopes on the four factors when the portfolio's monthly active returns are regressed on the monthly returns of the six factors.

## Notes

<ol class="notes">
<li id="note-1">Dom, M. S., Howard, C., Jansen, M. and Lohre, H. (2025). Beyond GMV: the relevance of covariance matrix estimation for risk-based portfolio construction. <i>Quantitative Finance</i> 25(3), 403 to 419. <a href="https://doi.org/10.1080/14697688.2025.2468268">https://doi.org/10.1080/14697688.2025.2468268</a></li>
<li id="note-2">Ledoit, O. and Wolf, M. (2011). Robust performance hypothesis testing with the variance. <i>Wilmott</i> 2011(55), 86 to 89. <a href="https://doi.org/10.1002/wilm.10036">https://doi.org/10.1002/wilm.10036</a></li>
<li id="note-3"><a href="https://www.carlohofer.com/projects/optimal-vs-naive-diversification/">Optimal versus naive diversification</a>, the project page.</li>
<li id="note-4"><a href="https://github.com/ochofer/risk-models-for-index-tracking">risk-models-for-index-tracking</a>, the repository on GitHub.</li>
</ol>

## Other projects

<div class="pcards">
<div class="pcard">
<div class="pcard__body">
<p class="pcard__kicker">Portfolio optimisation</p>
<p class="pcard__title"><a href="/projects/optimal-vs-naive-diversification/">Optimal versus naive diversification: a replication, and the same question under an index mandate</a></p>
<p class="pcard__text">Replicates DeMiguel, Garlappi and Uppal (2009): 29 of the 30 Sharpe ratios tested are within 0.03 of the published values, and all 26 turnover figures of the portfolios that trade are within 25 per cent. It then asks the paper's question under an index mandate on Ken French's 49 US industries. Applying the mandate's industry tilt without an optimiser realises 105.6 basis points a year of tracking error, 14.7 to 25.9 more than the optimised portfolios with the same industry tilt, each difference statistically significant at the 5 per cent level after Holm's correction.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/optimal-vs-naive-diversification/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/optimal-vs-naive-diversification/note/optimal-vs-naive-diversification_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/optimal-vs-naive-diversification" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
<div class="pcard">
<div class="pcard__body">
<p class="pcard__kicker">Ownership and prices</p>
<p class="pcard__title"><a href="/projects/climate-risk-equity-signal/">Climate risk as an equity signal</a></p>
<p class="pcard__text">An ownership graph linking 328 ownership entities in the US and developed Europe, 302 of them listed companies with a price series, to 5,115 asset holdings, built from Global Energy Monitor's free tracker. Of 19 apparent ownership changes drawn at random and checked by hand, 12 had no corporate event behind them.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://github.com/ochofer/paper1-hazard-exposure-data/releases/latest/download/what-a-vintage-difference-measures.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/paper1-hazard-exposure-data" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
<div class="pcard">
<div class="pcard__body">
<p class="pcard__kicker">Signal evaluation</p>
<p class="pcard__title"><a href="/projects/volatility-managed-portfolios/">Volatility-managed portfolios: a replication, the real-time critique, and the months after the sample</a></p>
<p class="pcard__text">Volatility estimation and position sizing on Ken French's six equity factors, replicating Moreira and Muir (2017) and the real-time critique of Cederburg, O'Doherty, Wang and Yan (2020). A volatility-managed factor is the factor scaled each month by the inverse of last month's realised variance. Its Sharpe ratio is higher than the original factor's by a margin that is statistically significant at the 5 per cent level for momentum alone when each of the six factors is tested on its own, and for no factor after Holm's correction for the six tests. In the 136 months after Moreira and Muir's sample no factor's difference is statistically significant, and for the six volatility-managed factors the confidence intervals are too wide to rule out the differences found on their sample.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/volatility-managed-portfolios/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/volatility-managed-portfolios/note/volatility-managed-portfolios_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/volatility-managed-portfolios" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
<div class="pcard">
<div class="pcard__body">
<p class="pcard__kicker">Stock-level index tracking</p>
<p class="pcard__title"><a href="/projects/stock-level-tracking/">A point-in-time benchmark, a long-only mandate, and its performance attribution by sector</a></p>
<p class="pcard__text">Rebuilds the S&amp;P 500 month by month from the list of members kept by the Center for Research in Security Prices (CRSP), at a tracking error of 11.5 basis points a year from 1926 to 2024 against CRSP's own return of the same list, and runs a long-only index-tracking mandate on it from 1999 to 2024, with its active return attributed by sector. Under the four covariance estimators the mandate realises 78.9 to 83.6 basis points a year of tracking error, and each estimator forecasts less: the realised active return is 48 to 85 per cent more volatile than forecast. Index changes require 11.4 per cent of the turnover under the Ledoit-Wolf estimator.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/stock-level-tracking/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/stock-level-tracking/note/stock-level-tracking_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/stock-level-tracking" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
<div class="pcard">
<div class="pcard__body">
<p class="pcard__kicker">Return prediction</p>
<p class="pcard__title"><a href="/projects/ml-return-prediction-backtest-overfitting/">Machine learning on the S&amp;P 500's members, corrected for overfitting</a></p>
<p class="pcard__text">Forecasts of each S&amp;P 500 member's return over the next month from twelve characteristics built from CRSP and Compustat, by six models from least squares to a neural network, out of sample from 2006 to 2024. The study follows the method of Gu, Kelly and Xiu (2020), reduced to the index's members, and corrects the highest Sharpe ratio among the portfolios built from these forecasts for overfitting, that is, for having tried many versions and kept the one with the highest. In build: its findings are stated when the study is complete.</p>
<p class="pcard__links"><a class="btn btn--inverse btn--small" href="https://github.com/ochofer/ml-return-prediction-backtest-overfitting" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
<div class="pcard">
<div class="pcard__body">
<p class="pcard__kicker">Asset allocation</p>
<p class="pcard__title"><a href="/projects/rules-based-portfolio/">Rules-based portfolio</a></p>
<p class="pcard__text">Runs a real-money portfolio under rules published before the first trade, with every later change dated in the repository: two UCITS ETFs at 70/30, a monthly cycle with each rule checked before the trades, and a public dashboard with the look-through of both ETFs and the estimated risk.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/rules-based-portfolio/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/rules-based-portfolio/guide/guide.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Guide to the dashboard (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/rules-based-portfolio" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
</div>
