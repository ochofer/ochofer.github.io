---
layout: archive
title: "Investment research"
permalink: /projects/
author_profile: true
og_image: og-projects.png?v=20261111
og_title: "Investment research"
description: "Research on questions that portfolio managers meet in practice. Each project states its expectations and thresholds in its code, and the code behind every result is public."
---

{% include base_path %}

Each project answers a question that portfolio managers meet in practice, on public data or, where the question needs them, on licensed data. Its expectations and thresholds were written into its repository before the code that tests them ran. The note of each completed study gives the question, the data, the method and the result, null results included, with a link to the repository that holds the code behind every figure.

<div class="pcards">
<div class="pcard">
<a class="pcard__img" href="/projects/optimal-vs-naive-diversification/"><img src="/images/thumb-optimal-vs-naive.png?v=20261128" alt="Seven optimised portfolios under the industry tilt alone: each one's realised tracking error, filled, sits to the left of the naive industry tilt's, hollow" width="240" height="150"></a>
<div class="pcard__body">
<p class="pcard__kicker">Portfolio optimisation</p>
<p class="pcard__title"><a href="/projects/optimal-vs-naive-diversification/">Optimal versus naive diversification: a replication, and the same question under an index mandate</a></p>
<p class="pcard__text">Replicates DeMiguel, Garlappi and Uppal (2009): 29 of the 30 Sharpe ratios tested are within 0.03 of the published values, and all 26 turnover figures of the strategies that trade are within 25 per cent. It then asks the paper's question under an index mandate on Ken French's 49 US industries. Applying the mandate's industry tilt without an optimiser realises 105.6 basis points a year of tracking error, 14.7 to 25.9 more than the optimised portfolios with the same industry tilt, each difference statistically significant at the 5 per cent level after Holm's correction.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/optimal-vs-naive-diversification/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/optimal-vs-naive-diversification/note/optimal-vs-naive-diversification_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/optimal-vs-naive-diversification" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
<div class="pcard">
<a class="pcard__img" href="/projects/risk-models-for-index-tracking/"><img src="/images/thumb-risk-models-for-index-tracking.png?v=20261128" alt="Six covariance estimators by the tracking error each realises under the mandate: the factor and principal-component models, filled, sit to the right of the sample covariance, shrinkage and RiskMetrics, and the sample covariance of 120 monthly returns furthest right" width="240" height="150"></a>
<div class="pcard__body">
<p class="pcard__kicker">Risk models</p>
<p class="pcard__title"><a href="/projects/risk-models-for-index-tracking/">Which risk model for an index mandate? Covariance estimators and tracking error on 49 US industries</a></p>
<p class="pcard__text">Runs a long-only index-tracking mandate on Ken French's 49 US industries from 1979 to 2026 with six covariance estimators. The factor and principal-component models realise 7 to 9 basis points a year more tracking error than the sample covariance's 84.7, each difference statistically significant at the 5 per cent level after Holm's correction. On minimum-variance portfolios, by which Dom, Howard, Jansen and Lohre (2025) judge estimators, the same two models realise 0.95 to 1.58 percentage points a year more volatility when weights may be negative, and within 0.06 points of the sample covariance when they may not.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/risk-models-for-index-tracking/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/risk-models-for-index-tracking/note/risk-models-for-index-tracking_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/risk-models-for-index-tracking" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
<div class="pcard">
<a class="pcard__img" href="/projects/climate-risk-equity-signal/"><img src="/images/thumb-climate-risk.png" alt="Nineteen dots for the ownership changes checked by hand: twelve grey with no corporate event behind them, six dark that were real, one hollow that stayed unclear" width="240" height="150"></a>
<div class="pcard__body">
<p class="pcard__kicker">Ownership and prices</p>
<p class="pcard__title"><a href="/projects/climate-risk-equity-signal/">Climate risk as an equity signal</a></p>
<p class="pcard__text">An ownership graph linking 328 ownership entities in the US and developed Europe, 302 of them listed companies with a price series, to 5,115 asset holdings, built from Global Energy Monitor's free tracker. Of 19 apparent ownership changes drawn at random and checked by hand, 12 had no corporate event behind them.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://github.com/ochofer/paper1-hazard-exposure-data/releases/latest/download/what-a-vintage-difference-measures.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/paper1-hazard-exposure-data" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
<div class="pcard">
<a class="pcard__img" href="/projects/volatility-managed-portfolios/"><img src="/images/thumb-volatility-managed-portfolios.png" alt="Monthly realised variance of the market factor, 1926 to 2026" width="240" height="150"></a>
<div class="pcard__body">
<p class="pcard__kicker">Signal evaluation</p>
<p class="pcard__title"><a href="/projects/volatility-managed-portfolios/">Volatility-managed portfolios: a replication, the real-time critique, and the months after the sample</a></p>
<p class="pcard__text">Volatility estimation and position sizing on Ken French's six equity factors, replicating Moreira and Muir (2017) and the real-time critique of Cederburg, O'Doherty, Wang and Yan (2020). A volatility-managed factor is the factor scaled each month by the inverse of last month's realised variance. Its Sharpe ratio is higher than the original factor's by a margin that is statistically significant at the 5 per cent level for momentum alone when each of the six factors is tested on its own, and for no factor after Holm's correction for the six tests. In the 136 months after Moreira and Muir's sample no factor's difference is statistically significant, and for the six volatility-managed factors the confidence intervals are too wide to rule out the differences found on their sample.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/volatility-managed-portfolios/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/volatility-managed-portfolios/note/volatility-managed-portfolios_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/volatility-managed-portfolios" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
<div class="pcard">
<a class="pcard__img" href="/projects/stock-level-tracking/"><img src="/images/thumb-stock-level-tracking.png" alt="Tracking error of the rebuilt universe against CRSP's own return, by year, 1926 to 2024" width="240" height="150"></a>
<div class="pcard__body">
<p class="pcard__kicker">Stock-level index tracking</p>
<p class="pcard__title"><a href="/projects/stock-level-tracking/">A point-in-time benchmark, a long-only mandate, and its performance attribution by sector</a></p>
<p class="pcard__text">Rebuilds the S&amp;P 500 month by month from the list of members kept by the Center for Research in Security Prices (CRSP), at a tracking error of 11.5 basis points a year from 1926 to 2024 against CRSP's own return of the same list, and runs a long-only index-tracking mandate on it from 1999 to 2024, with its active return attributed by sector. Under the four covariance estimators the mandate realises 78.9 to 83.6 basis points a year of tracking error, and each estimator forecasts less: the realised active return is 48 to 85 per cent more volatile than forecast. Index changes require 11.4 per cent of the turnover under the Ledoit-Wolf estimator.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/stock-level-tracking/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/stock-level-tracking/note/stock-level-tracking_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/stock-level-tracking" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
<div class="pcard">
<a class="pcard__img" href="/projects/ml-return-prediction-backtest-overfitting/"><img src="/images/thumb-ml-return-prediction-backtest-overfitting.png" alt="The nineteen test years from 2006 to 2024, each with its training sample from 1991 and the five validation years before it" width="240" height="150"></a>
<div class="pcard__body">
<p class="pcard__kicker">Return prediction</p>
<p class="pcard__title"><a href="/projects/ml-return-prediction-backtest-overfitting/">Machine learning on the S&amp;P 500's members, corrected for overfitting</a></p>
<p class="pcard__text">Forecasts of each S&amp;P 500 member's return over the next month from twelve characteristics built from CRSP and Compustat, by six models from least squares to a neural network, out of sample from 2006 to 2024. The study follows the method of Gu, Kelly and Xiu (2020), reduced to the index's members, and corrects the highest Sharpe ratio among the portfolios built from these forecasts for overfitting, that is, for having tried many versions and kept the one with the highest. In build: its findings are stated when the study is complete.</p>
<p class="pcard__links"><a class="btn btn--inverse btn--small" href="https://github.com/ochofer/ml-return-prediction-backtest-overfitting" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
</div>
