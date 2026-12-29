# Optimal Online Multicalibration in Lp for All p

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/optimal-online-multicalibration-in-lp-for-all-p.html) | [DOI](https://doi.org/10.5281/zenodo.25747254)

How can an online forecaster control large errors on rarely used predictions across many overlapping groups?

Online multicalibration asks whether forecast errors cancel within each group and at each prediction value. A forecaster that opens new predictions only when needed attains normalized Lp error of order T^(-1/max{p, 3}) up to logarithmic factors over T adversarial rounds, simultaneously for all finite p ≥ 1. This rate is optimal for polynomially many groups above a polylogarithmic threshold, and the cumulative p-th power stops growing polynomially at p = 3. The analysis extends to vector outcomes and to group families accessed through online learners. Pooling evidence across forecast values gives a different guarantee from learning separately at each value for swap multicalibration.

Keywords: multicalibration, online forecasting, calibration error, swap multicalibration, adversarial prediction

[Supplementary material](supplement.zip)

[First release](main_2026-12-26.pdf)
