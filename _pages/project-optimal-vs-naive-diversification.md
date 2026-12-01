---
layout: single
title: "Optimal versus naive diversification: a replication, and the same question under an index mandate"
permalink: /projects/optimal-vs-naive-diversification/
author_profile: true
og_image: og-project-optimal-vs-naive.png?v=20261128
description: "Replicates DeMiguel, Garlappi and Uppal (2009), then asks the paper's question under an index mandate on Ken French's 49 US industries."
---

<p class="pback"><a href="/projects/">&larr; Investment research</a> &middot; Portfolio optimisation</p>

<p class="plinks"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/optimal-vs-naive-diversification/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/optimal-vs-naive-diversification/note/optimal-vs-naive-diversification_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/optimal-vs-naive-diversification" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>

This study asks whether an optimised portfolio does better than a naive portfolio, i.e., one whose weights follow a fixed formula with no estimate of returns or of how they move together, in two places. The first is the comparison of DeMiguel, Garlappi and Uppal (2009)<sup id="ref-1"><a href="#note-1">1</a></sup> between optimising strategies, i.e., strategies that estimate their inputs, e.g., minimum variance, and naive 1/N, the strategy that holds every asset at the same weight, also referred to as the equal-weights portfolio. They find that none of the optimising strategies they test is consistently better than naive 1/N on returns not used to estimate the strategies' inputs, because the error in the estimated inputs costs more than optimising gains. The study replicates their comparison on Ken French's data and runs it on the 261 months since their sample. The second is an index mandate on French's 49 US industries from July 1979 to August 2026. An index fund's mandate fixes most of the portfolio and needs no return forecast, so what the fund decides is where to put the weight the mandate moves away from its benchmark, the portfolio of the 49 industries each at its share of their total market value.

A covariance matrix is the table of the variances and covariances of the industries' returns. Under the mandate an optimiser, i.e., the routine that chooses the portfolio's weights each month from an estimated covariance matrix, places that weight, and a naive portfolio places it by a fixed formula with no estimate. The optimised portfolios come from the study Which risk model for an index mandate?<sup id="ref-2"><a href="#note-2">2</a></sup>, which compares covariance estimators, i.e., methods that build that table from past returns, under the same mandate: seven in each of the two settings below, one for each of six covariance estimators, and a robust portfolio built from five of them. Each naive portfolio is judged on what the optimiser is built to deliver in its setting.

**The replication.** A Sharpe ratio is the mean monthly return above the Treasury bill rate divided by its standard deviation, and turnover is the share of the portfolio traded each month. A figure matches the paper when it is within its tolerance, i.e., the largest distance from the published value accepted in the replication: 0.03 for a Sharpe ratio and 25 per cent for turnover. On the paper's sample, July 1963 to November 2004, 29 of the 30 Sharpe ratios tested are within 0.03 of the published values, and all 26 turnover figures of the strategies that trade are within 25 per cent. A strategy's Sharpe ratio is tested only where the paper's own turnover for that strategy is below 100 times 1/N's, and of all 36 Sharpe ratios out of sample, 31 are within 0.03. In the 261 months since the paper's sample, to August 2026, no optimising strategy's Sharpe ratio exceeds 1/N's by a margin that is statistically significant at the 5 per cent level on the two-sided Jobson-Korkie test, i.e., a test of whether two Sharpe ratios differ, on any of the four datasets: ten industry portfolios with the market, the three Fama-French factors, 20 portfolios sorted on size and book-to-market with the market, and the same 20 portfolios with four factors. To be statistically significant, a margin would have to be about 0.02 to 0.18, depending on the dataset and the strategy.

**The mandate.** Every portfolio is long-only, holds the bound, i.e., each industry other than Coal, Oil and Utilities within 2 percentage points of its benchmark weight, and holds the industry tilt, i.e., those three at no more than half their benchmark weight. The optimised portfolios also keep to the turnover limit, at most 2 per cent of the portfolio sold a month, except in 2 to 8 of the 566 months, in which the optimiser cannot meet it together with the other rules. The tracking error is the standard deviation of the active return, i.e., the portfolio's return less the benchmark's, as a figure for a year, and a basis point is one hundredth of a percentage point. In the first setting, the industry tilt alone, the optimiser holds the portfolio with the smallest forecast tracking error. In the second, the factor tilt, the mandate also excludes tobacco and weapons and holds the portfolio's beta, i.e., the sensitivity of its return to the benchmark's, at one, and the optimiser spends a risk budget of 100 basis points a year of forecast tracking error on exposure to four factors, value, profitability, investment and momentum.

**Under the industry tilt alone.** The naive industry tilt halves Coal, Oil and Utilities and spreads the removed weight over the other 46 industries in proportion to their benchmark weights. It realises 105.6 basis points a year of tracking error, 14.7 to 25.9 more than each of the seven optimised portfolios, which realise 79.7 to 90.9. Each difference is statistically significant at the 5 per cent level on the paired variance test of Ledoit and Wolf (2011)<sup id="ref-3"><a href="#note-3">3</a></sup> after Holm's correction for the seven comparisons, a correction that sets a stricter threshold for each test when more than one is run together.

**Under the factor tilt.** The factor-tilted index moves each of the other 44 industries' weights up or down with its exposure to the four factors, within the bound. Per basis point of realised tracking error, the optimised portfolios' forecast exposure to the four factors, the exposure their own estimated factor betas give, is 4.5 to 5.3 times the factor-tilted index's, at tracking errors of the same size. Each difference is statistically significant at the 5 per cent level on a paired bootstrap that resamples blocks of 12 months, after Holm's correction. Measured on the returns, their realised exposure per basis point is 1.06 to 1.48 times the factor-tilted index's, and no difference is statistically significant at that level. The denominator of the multiple, the factor-tilted index's own realised exposure per basis point, is not statistically significant at the 5 per cent level, so the data put no useful bound on the multiple.

**The active returns.** Both naive portfolios earned more active return over the sample than the optimised portfolios they are compared with, before and after costs. Before costs the naive industry tilt earned +13.5 basis points a year against +1.8 to +6.9, and the factor-tilted index +16.4 against +2.3 to +15.5. On a paired test of the information ratios, i.e., the active return divided by the tracking error, no difference between a naive portfolio and an optimised portfolio is statistically significant at the 5 per cent level after Holm's correction. These figures therefore do not show that a naive portfolio earns more than an optimised portfolio, or that it earns less. Month by month, the naive industry tilt's active return is the weight removed from Coal, Oil and Utilities times the spread between the other industries' return and theirs, which averaged +1.22 per cent a year, with a standard deviation of 15.28 per cent a year, a mean small against its variation. The optimised portfolios hedge part of that spread away, and how much it earned in this sample is a property of the period. The naive portfolios also trade less, which widens the gap after costs.

The tolerances of the replication were fixed before the code ran, except the limit on which Sharpe ratios are tested, and notebooks 01 to 07 open with the expectations they test, written before their code ran. French's data are downloaded at run time and never committed, and the code is public on GitHub<sup id="ref-4"><a href="#note-4">4</a></sup>.

## Terms

- **Naive portfolio**: a portfolio whose weights follow a fixed formula, with no estimate of returns or of how they move together.
- **Strategy**: one of the ways of setting a portfolio's weights that DeMiguel, Garlappi and Uppal (2009) compare, e.g., 1/N or minimum variance.
- **1/N**: the strategy that holds every asset at the same weight and rebalances to it each month, also referred to as the equal-weights portfolio.
- **Optimiser**: the routine that chooses the portfolio's weights each month from an estimated covariance matrix, within the mandate's rules.
- **Covariance matrix**: the table of the variances and covariances of the industries' returns, from which the optimiser forecasts tracking error.
- **Optimised portfolio**: the portfolio an optimiser holds month by month with one of six covariance estimators, or the robust portfolio built from five of them.
- **Robust portfolio**: the portfolio whose largest forecast across five of the estimators is as small as possible.
- **Optimising strategy**: a strategy that estimates its inputs, e.g., minimum variance.
- **Sharpe ratio**: the mean monthly return above the Treasury bill rate divided by its standard deviation.
- **Turnover**: the share of the portfolio traded each month, counting purchases and sales.
- **Tolerance**: the largest distance from a published value accepted in the replication, 0.03 for a Sharpe ratio and 25 per cent for turnover.
- **Benchmark**: the portfolio of the 49 industries each at its share of their total market value.
- **Industry tilt**: holding Coal, Oil and Utilities at no more than half their benchmark weight.
- **Industry tilt alone**: the first setting, in which the mandate holds the industry tilt without the two rules the factor tilt adds.
- **Bound**: each industry other than Coal, Oil and Utilities held within 2 percentage points of its benchmark weight.
- **Turnover limit**: at most 2 per cent of the portfolio sold each month, i.e., one-way turnover of 2 per cent.
- **Active return**: the portfolio's return less the benchmark's.
- **Tracking error**: the standard deviation of the active return, as a figure for a year. It is forecast before the month and realised after it.
- **Factor**: the return of a long-short portfolio sorted on a company characteristic, e.g., profitability. The six used here are the market, size, value, profitability, investment and momentum.
- **Factor tilt**: the second setting, in which the mandate also excludes tobacco and weapons and holds the portfolio's beta at one, and the optimiser makes the forecast exposure as large as it can within the risk budget.
- **Risk budget**: the limit on the forecast tracking error under the factor tilt.
- **Basis point**: one hundredth of a percentage point.
- **Naive industry tilt**: the benchmark with Coal, Oil and Utilities held at half their benchmark weight and the removed weight spread over the other 46 industries in proportion to their benchmark weights, rebalanced every month.
- **Factor-tilted index**: the benchmark under the industry tilt and the exclusions of the factor tilt, with each of the other 44 industries' weights moved up or down with its exposure to the four factors, within the bound, rebalanced every month.
- **Forecast exposure**: the sum of the portfolio's active exposures to the four factors, computed with each industry's betas from the three years before the month.
- **Realised exposure**: the sum of the slopes on the four factors when the portfolio's monthly active returns are regressed on the monthly returns of the six factors.
- **Holm's correction**: a rule that sets a stricter threshold for each test when more than one is run together, so that the chance of any false rejection across them stays at or below 5 per cent.
- **Information ratio**: the active return per year divided by the realised tracking error.

## Notes

<ol class="notes">
<li id="note-1">DeMiguel, V., Garlappi, L. and Uppal, R. (2009). Optimal versus naive diversification: how inefficient is the 1/N portfolio strategy? <i>Review of Financial Studies</i> 22(5), 1915 to 1953. <a href="https://doi.org/10.1093/rfs/hhm075">https://doi.org/10.1093/rfs/hhm075</a></li>
<li id="note-2"><a href="https://www.carlohofer.com/projects/risk-models-for-index-tracking/">Which risk model for an index mandate?</a>, the project page.</li>
<li id="note-3">Ledoit, O. and Wolf, M. (2011). Robust performance hypothesis testing with the variance. <i>Wilmott</i> 2011(55), 86 to 89. <a href="https://doi.org/10.1002/wilm.10036">https://doi.org/10.1002/wilm.10036</a></li>
<li id="note-4"><a href="https://github.com/ochofer/optimal-vs-naive-diversification">optimal-vs-naive-diversification</a>, the repository on GitHub.</li>
</ol>

## Other projects

<div class="pcards">
<div class="pcard">
<div class="pcard__body">
<p class="pcard__kicker">Risk models</p>
<p class="pcard__title"><a href="/projects/risk-models-for-index-tracking/">Which risk model for an index mandate? Covariance estimators and tracking error on 49 US industries</a></p>
<p class="pcard__text">Runs a long-only index-tracking mandate on Ken French's 49 US industries from 1979 to 2026 with six covariance estimators. The factor and principal-component models realise 7 to 9 basis points a year more tracking error than the sample covariance's 84.7, each difference statistically significant at the 5 per cent level after Holm's correction. On minimum-variance portfolios, by which Dom, Howard, Jansen and Lohre (2025) judge estimators, the same two models realise 0.95 to 1.58 percentage points a year more volatility when weights may be negative, and within 0.06 points of the sample covariance when they may not.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/risk-models-for-index-tracking/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/risk-models-for-index-tracking/note/risk-models-for-index-tracking_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/risk-models-for-index-tracking" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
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
