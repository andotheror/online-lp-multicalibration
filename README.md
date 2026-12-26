# Optimal Online Multicalibration in Lp for All p

[Paper](main.pdf) | [Paper page](https://andotheror.github.io/p/optimal-online-multicalibration-in-lp-for-all-p.html) | [DOI](https://doi.org/10.5281/zenodo.25665904)

How fast can online forecasts become multicalibrated when rarely used but misleading predictions are penalized?

The Lp multicalibration error weights each forecast value by how often it is used and by the p-th power of its average bias, for the worst group. Against an adaptive adversary over T rounds, we show that the optimal normalized error is T^(-1/max(p,3)) up to logarithmic factors. For p > 2 this improves the previous upper bound T^(-1/(p+1)). One algorithm achieves the rate for all p at the same time with high probability. It avoids a fixed grid and opens a new forecast value only when the adversary leaves no choice, so few values are rarely used. The result extends to elicitable properties with monotone, Lipschitz identification functions. For outcomes in a fixed dimension d, such as class probabilities, the optimal rate is T^(-1/max(p,d+2)).

Keywords: multicalibration, online calibration, swap multicalibration, adversarial forecasting, adaptive discretization, elicitable properties, multiclass calibration
