---
layout: single
title: "S&P 500 index tracking and performance attribution: a point-in-time benchmark, a long-only mandate, and its active return by sector"
permalink: /projects/stock-level-tracking/
author_profile: true
og_image: og-project-stock-level-tracking.png?v=20261203b
description: "Rebuilds the S&P 500 month by month from the list of members kept by the Center for Research in Security Prices (CRSP), at a tracking error of 11.5 basis points a year from 1926 to 2024 against CRSP's own return of the same list, and runs a long-only index-tracking mandate on it from 1999 to 2024, with its active return attributed by sector. Under the four covariance estimators the mandate realises 78.9 to 83.6 basis points a year of tracking error, and each estimator forecasts less: the realised active return is 48 to 85 per cent more volatile than forecast. Index changes require 11.4 per cent of the turnover under the Ledoit-Wolf estimator."
---

<p class="pback"><a href="/projects/">&larr; Investment research</a> &middot; S&amp;P 500 index tracking and performance attribution</p>

<p class="plinks"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/stock-level-tracking/dashboard/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/stock-level-tracking/note/stock-level-tracking_note_2026-11.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/stock-level-tracking" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>

This study rebuilds the S&P 500 month by month from CRSP's list of members and runs a long-only index-tracking mandate on it from July 1999 to December 2024. The active return is the portfolio's return less the benchmark's, the index it must match, and the tracking error is its standard deviation, as a figure for a year. A covariance estimator, i.e., a method of estimating how the stocks' returns move together, gives the forecast of tracking error, and each of the four tested forecasts less tracking error than its portfolio realises: the realised active return is 48 to 85 per cent more volatile than forecast.

An index fund that holds single stocks follows a benchmark whose members change, whose weights follow market capitalisation, i.e., each company's share price times its shares outstanding, and whose delisted stocks still have a last return. The study has four parts, the *benchmark*, the *tracking error*, the *turnover* and what it is made of, and the *performance attribution*, i.e., the split of the active return by sector.

**The benchmark.** A basis point is one hundredth of a percentage point. Rebuilt from CRSP's list of index members, month by month from 1926 to 2024 and weighted by market capitalisation, the benchmark tracks CRSP's own return of the same list, weighted the same way, within 11.5 basis points a year. Its momentum and variance spreads, i.e., the return of the top fifth of its members less the bottom fifth, each weighted by market capitalisation, when they are sorted each month on past return or on the variance of their daily returns, have correlations of 0.888 from 1927 and 0.954 from April 1990 with Kenneth R. French's spreads within his largest size quintile.

**The tracking error.** From July 1999 to December 2024 an optimiser holds the long-only portfolio with the smallest forecast tracking error under a mandate: bounds on each stock's and each sector's active weight, i.e., its weight in the portfolio less its weight in the benchmark, a turnover cap, i.e., a limit on the share of the portfolio traded, of 2 per cent a month, Energy and Utilities stocks at no more than half their benchmark weight, two GICS sub-industries, Tobacco and Aerospace and Defense, excluded, and a beta, i.e., the sensitivity of the portfolio's return to the benchmark's, of one. A factor is the return of a long-short portfolio sorted on a company characteristic. Each of the four covariance estimators works on three years of daily returns: the sample covariance and three structured estimators, Ledoit-Wolf shrinkage, a factor model and a principal-component model. A path is one estimator run month by month under the mandate.

The portfolios realise 78.9 to 83.6 basis points a year of tracking error, and every forecast is below the realised figure. On each estimator the bias statistic, i.e., the standard deviation of each month's active return divided by that month's forecast, lies above 1.25 by a margin that is statistically significant at the 5 per cent level on the study's interval, where 1.25 is the upper end of the tolerance, i.e., the range of accurate forecasts fixed in advance. For Ledoit-Wolf the margin is narrow: on a studentised interval at blocks of 24 months, its lower end is 1.22, so there its excess over 1.25 is not statistically significant.

**The turnover.** Index changes require 2.99 per cent a year of the Ledoit-Wolf path's 26.26 per cent of one-way turnover, i.e., 11.4 per cent of it. Loosening the turnover cap from 0.5 per cent a month to none raises the turnover the optimiser chooses from 6.3 to 59.4 per cent a year on Ledoit-Wolf. The realised tracking error changes by +3.1 basis points a year (−3.6 to +9.8), which is not statistically significant at the 5 per cent level.

**The performance attribution.** By the method of Brinson and Fachler (1985)<sup id="ref-1"><a href="#note-1">1</a></sup>, each month's active return is split by sector into allocation, i.e., the effect of the sector weights, selection, i.e., the effect of the stocks held within each sector, and interaction, i.e., the sector's active weight times the difference between the portfolio's and the benchmark's return within that sector. In mean absolute monthly terms, sector weights move the active return more than the stocks held within sectors, by a margin that is statistically significant at the 5 per cent level on each of the four paths: allocation averages 16.4 to 16.7 basis points a month in absolute value on the three structured estimators, against 10.6 to 13.8 for selection. Over the 306 months no path's mean active return is statistically significant at the 5 per cent level, which would take about 35 basis points a year, and none of its three sector terms is. The five factors of Fama and French (2015)<sup id="ref-2"><a href="#note-2">2</a></sup> and momentum explain 2 to 13 per cent of the active return's variance.

The levels of the gates and expectations were written before the code that judges them ran. The stock data are CRSP and Compustat, via Wharton Research Data Services, accessed through Queen Mary University of London, from an extraction of 28 September 2026 and, for the GICS history that gives the sectors, of 10 November 2026. They are licensed, so the repository holds code, tests and aggregate results and none of the data. The code is public on GitHub<sup id="ref-3"><a href="#note-3">3</a></sup>.

## Terms

- **Active return**: the portfolio's return less the benchmark's.
- **Benchmark**: the S&P 500 rebuilt from CRSP's list of members, each stock at its market capitalisation.
- **Tracking error**: the standard deviation of the active return, as a figure for a year.
- **Covariance estimator**: the method that estimates how the stocks' returns move together, from which the forecast tracking error is computed.
- **Market capitalisation**: a company's share price times its shares outstanding.
- **Basis point**: one hundredth of a percentage point.
- **Path**: one covariance estimator run month by month under the mandate.
- **Bias statistic**: the standard deviation of each month's active return divided by that month's forecast, 1 for an accurate forecast and above 1 when the forecast is too low.
- **Allocation, selection and interaction**: the three parts into which the method of Brinson and Fachler (1985) splits the active return by sector.
- **Gate**: a test of the data, at a level fixed before the code ran, that stops the study if it is not met.
- **Standard error**: the standard deviation of an estimate.
- **Studentised interval**: a bootstrap interval built from each resample's distance to the full-sample statistic, divided by that resample's own standard error.

## Notes

<ol class="notes">
<li id="note-1">Brinson, G. P. and Fachler, N. (1985). Measuring non-U.S. equity portfolio performance. <i>Journal of Portfolio Management</i> 11(3), 73 to 76. <a href="https://doi.org/10.3905/jpm.1985.409005">https://doi.org/10.3905/jpm.1985.409005</a></li>
<li id="note-2">Fama, E. F. and French, K. R. (2015). A five-factor asset pricing model. <i>Journal of Financial Economics</i> 116(1), 1 to 22. <a href="https://doi.org/10.1016/j.jfineco.2014.10.010">https://doi.org/10.1016/j.jfineco.2014.10.010</a></li>
<li id="note-3"><a href="https://github.com/ochofer/stock-level-tracking">stock-level-tracking</a>, the repository on GitHub.</li>
</ol>

## Other projects

<div class="pcards">
{% include research-cards.html except="stock-level-tracking" %}<div class="pcard">
<div class="pcard__body">
<p class="pcard__kicker">Asset allocation</p>
<p class="pcard__title"><a href="/projects/rules-based-portfolio/">Rules-based portfolio</a></p>
<p class="pcard__text">Runs a real-money portfolio under rules published before the first trade, with every later change dated in the repository: two UCITS ETFs at 70/30, a monthly cycle with each rule checked before the trades, and a public dashboard with the look-through of both ETFs and the estimated risk.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/rules-based-portfolio/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/rules-based-portfolio/guide/guide.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Guide to the dashboard (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/rules-based-portfolio" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
</div>
