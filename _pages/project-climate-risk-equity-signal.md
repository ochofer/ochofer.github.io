---
layout: single
title: "Climate risk as an equity signal"
permalink: /projects/climate-risk-equity-signal/
author_profile: true
og_image: og-project-climate-risk.png?v=20261111c
description: "An ownership graph linking 328 ownership entities in the US and developed Europe, 302 of them listed companies with a price series, to 5,115 asset holdings, built from Global Energy Monitor's free tracker. Of 19 apparent ownership changes drawn at random and checked by hand, 12 had no corporate event behind them."
---

<p class="pback"><a href="/projects/">&larr; Investment research</a> &middot; Ownership and prices</p>

<p class="pstatus">The data and the measurement note are public. Not peer-reviewed.</p>

<p class="plinks"><a class="btn btn--info btn--small" href="https://github.com/ochofer/paper1-hazard-exposure-data/releases/latest/download/what-a-vintage-difference-measures.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Note (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/paper1-hazard-exposure-data" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>

Companies own physical assets, e.g., power stations, pipelines, mines and cement works, and those assets sit in places whose weather varies. The question these data are built for is whether investors price the risk that weather damages those assets or interrupts what they produce, i.e., whether companies holding more exposed assets earn different returns once the known drivers of returns are controlled for. This project builds and audits the data for that question in two parts, the *ownership graph* and the *note*. Of 19 restatements, i.e., ownership links removed or shares revised between two releases of the data, drawn at random and checked by hand, 12 had no corporate event behind them.

The project tests no hypothesis that this risk is priced. A power calculation set the planned return test, a cross-sectional Fama-MacBeth design, aside. One return comparison was run, under a rule set in its script before the run: the spread between the fifths of the panel with the most and the least attributable fossil capacity, computed on each of two releases with ownership data from late in or after the return window, to measure whether the spread moves with the release. The note reports its result with the smallest effect the data could detect.

**The ownership graph.** Which company owns which asset and what that company's shares did are recorded in different sources under different identifiers, and neither holds the other's key. Built from Global Energy Monitor's free tracker, the graph links 328 ownership entities in the US and developed Europe, 302 of them listed and priceable, to 5,115 asset holdings. An ownership entity is an owner as Global Energy Monitor records it, before any matching, priceable means that its shares resolve to a tradeable listing in the price panel, and an asset owned by two of the 328 counts as two holdings. The price panel of the 302 companies and two reference series passes 16 of 16 integrity checks.

**The note.** In the note, *What a vintage difference measures*, the changes between two releases, i.e., two dated files, of the ownership database are checked by hand. The two releases differ on 12,717 ownership edges, i.e., links between an owner and an asset, and 2,543 of them are classed as restatements. Of 19 restatements drawn at random, in proportion to their three kinds, and checked against exchange filings, company statements and press releases, 12 had no corporate event behind them. How an empty ownership share is read, a choice the data do not document, moves the rank correlation of firms' attributable coal and gas capacity between the two releases from 0.91 to 0.98 on the 171 panel firms, either side of the 0.95 the note takes as its line.

The hazard study itself is closed: the hazard measure is not built and not scheduled, and nothing in the repository depends on it. The ownership data are Global Energy Monitor's, under CC BY 4.0. The share prices are licensed and not redistributed, and the repository publishes the code that fetches them with a manifest of every file's hash. The code is public on GitHub<sup id="ref-1"><a href="#note-1">1</a></sup>.

## Terms

- **Restatement**: an edge removed or a share revised between two releases.
- **Release**: one dated file of the ownership tracker, identified by its file name and hash.
- **Ownership entity**: an owner as Global Energy Monitor records it, before any matching.
- **Priceable**: resolved to a tradeable listing in the price panel.
- **Asset holding**: one owner's stake in one asset, so an asset with two owners counts twice.
- **Ownership edge**: a link between an owner and an asset in one release of the database.
- **Rank correlation**: the correlation of two rankings of the same firms, 1 when they agree exactly.

## Notes

<ol class="notes">
<li id="note-1"><a href="https://github.com/ochofer/paper1-hazard-exposure-data">paper1-hazard-exposure-data</a>, the repository on GitHub.</li>
</ol>

## Other projects

<div class="pcards">
{% include research-cards.html except="climate-risk-equity-signal" %}<div class="pcard">
<div class="pcard__body">
<p class="pcard__kicker">Asset allocation</p>
<p class="pcard__title"><a href="/projects/rules-based-portfolio/">Rules-based portfolio</a></p>
<p class="pcard__text">Runs a real-money portfolio under rules published before the first trade, with every later change dated in the repository: two UCITS ETFs at 70/30, a monthly cycle with each rule checked before the trades, and a public dashboard with the look-through of both ETFs and the estimated risk.</p>
<p class="pcard__links"><a class="btn btn--info btn--small" href="https://www.carlohofer.com/rules-based-portfolio/" target="_blank" rel="noopener"><i class="fas fa-chart-line" aria-hidden="true"></i> Dashboard</a> <a class="btn btn--info btn--small" href="https://www.carlohofer.com/rules-based-portfolio/guide/guide.pdf" target="_blank" rel="noopener"><i class="fas fa-file-pdf" aria-hidden="true"></i> Guide to the dashboard (PDF)</a> <a class="btn btn--inverse btn--small" href="https://github.com/ochofer/rules-based-portfolio" target="_blank" rel="noopener"><i class="fab fa-github" aria-hidden="true"></i> Code on GitHub</a></p>
</div>
</div>
</div>
