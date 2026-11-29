Use sdmRust from R to fit supported spatial models and estimate survey indices. R handles the formula and mesh. Rust evaluates the likelihood, fits the unobserved spatial field, and calculates the derivatives used by the optimizer. The stationary Tweedie AR(1) model lets adjacent years share spatial information. [Package and installation](https://github.com/jimianelli/sdmRust) · [Worked examples](https://jimianelli.github.io/sdmRust/)

### What changed for EBS pollock?

Version 0.2.4 computes the gradient of the fitted model with a sparse adjoint calculation. On the same survey data and mesh, the time saved was mostly in fitting. These are medians of three trials. Each total covers one fresh fit and all 42 annual indices with epsilon bias correction and generalized delta standard errors. [Trial data](https://github.com/jimianelli/sdmRust/blob/0efb84b/results/bering-pollock-fit-speed/fits.csv)

| Ages | 0.2.3 total | 0.2.4 fit | 0.2.4 corrected indices + SE | 0.2.4 total | Fitted annual correlation |
|---|---:|---:|---:|---:|---:|
| 1–3 | 39.52 s | 19.72 s | 0.23 s | 19.95 s | 0.571 |
| 4–15 | 51.83 s | 29.75 s | 0.22 s | 29.97 s | 0.743 |

Each column uses its own median. The earlier roughly 12-fold gain measured the corrected-index calculation **after fitting** against sdmTMB and tinyVAST. The totals above compare two versions of sdmRust. For both age groups, the fits had maximum absolute gradients below 0.0001 and positive minimum Hessian eigenvalues. [Three-package index timings](https://github.com/jimianelli/sdmRust/blob/83ea4bd/results/bering-pollock-index/timings.csv) · [Annual estimates and SEs](https://github.com/jimianelli/sdmRust/blob/83ea4bd/results/bering-pollock-index/annual.csv)

### Try a spatial fit

After installing the package and the pinned sdmTMB version, run this Pacific cod example in R.

```r
library(sdmRust)
data(pcod_2011, package = "sdmRust")
mesh <- make_mesh(pcod_2011, c("X", "Y"), cutoff = 20)
fit <- sdmRust(density ~ s(depth), data = pcod_2011, mesh = mesh,
               family = tweedie(link = "log"))
head(predict(fit))
```

For the time-series comparison, the pollock benchmark fits each age group from scratch and calls `sdmrust_index()` on its common prediction grid. It requires two installed sdmRust versions and identifies the baseline R library through `SDMRUST_BASELINE_LIB`. Use the stand-alone simulated spatial examples when investigating factorization costs under controlled mesh sizes. [Pollock benchmark script](https://github.com/jimianelli/sdmRust/blob/0efb84b/scripts/benchmark-pollock-fit-speed.R) · [Simulated spatial benchmarks](https://jimianelli.github.io/sdmRust/simulated-spde.html)

**Reviewed November 29, 2026.** [Changes since the reviewed revision](https://github.com/jimianelli/sdmRust/compare/4ada310ef9e9ac048fb70aa98a5a06511970441c...main)
