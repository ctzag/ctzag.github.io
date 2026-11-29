---
title: 'Native versus Interpolated Training Data under Conformal Calibration: Probabilistic Time Series Forecasting after a Change in Temporal Resolution'
authors:
  - me
  - S. van Est
  - R. Dekker
date: '2026-11-18T00:00:00Z'
publishDate: '2026-11-18T00:00:00Z'
publication_types: ['paper-conference']
publication: 'Under review at *35th European Symposium on Artificial Neural Networks, Computational Intelligence and Machine Learning (ESANN ''27)*'
publication_short: ''
abstract: 'Forecasting a time series at a finer resolution than its history relies on an interpolation of coarse data, with or without the native data that arrive at the new resolution. We measure how much of the native data’s value a conformal calibration layer recovers, using electricity prices after a market moved from hourly to 15-minute trading. Linear and tree-based quantile models are calibrated by conformalized quantile regression (CQR) with adaptive conformal inference (ACI), and a score decomposition separates miscalibration from discrimination. Conformal corrections per quarter-of-hour position restore nominal coverage, but native training keeps a significant advantage, which lies in discrimination. Corrections that also depend on the time of day narrow it substantially, improving the forecasts of interpolated training and worsening those of native training. Diagnostic layers that only shift or only resize the intervals attribute this effect to shifting: interpolated training misses more of a within-hour price pattern that rises at some times of day and falls at others.'
summary: ''
tags: []
featured: false
links:
  - type: custom
    name: Preprint
    url: preprint_ctzag_ESANN2027.pdf
  - type: code
    url: https://github.com/ctzag/esann2027-natVSinterp
image:
  caption: ''
  focal_point: ''
  preview_only: false
projects: []
slides: ''
---
