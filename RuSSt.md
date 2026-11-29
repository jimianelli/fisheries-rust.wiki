Use RuSSt from R to reproduce supported Stock Synthesis calculations and fit specific assessment configurations. Model coverage matters even within a species. The Pacific cod and halibut examples fit parameters. The 2025 Pacific hake example starts with two parameter vectors supplied by SS3 and checks what RuSSt reproduces at each one. [Project overview](https://jimianelli.github.io/RuSSt/) · [Guide to adopting another SS3 case](https://github.com/jimianelli/RuSSt/blob/331b5c8/docs/adopt-russt.qmd)

| Case | What the comparison establishes | Where to look |
|---|---|---|
| Pacific halibut | Fit only, 559 active entries. Median 7.56 s in RuSSt and 67.93 s in SS3/ADMB. | [Matched full-fit benchmark](https://github.com/jimianelli/RuSSt/blob/e05fa01/docs/BENCHMARK-HALIBUT-FULL.md) |
| Pacific cod | Fit only, 178 active entries. Median 5.20 s in RuSSt and 17.15 s in SS3/ADMB. | [Workflow and timings](https://github.com/jimianelli/RuSSt/blob/e05fa01/docs/PACIFIC-COD-PERFORMANCE.md) |
| Pacific hake | Historical replay for 1966–2024 at the original starts and the SS3 fit, plus conditional survey calculations. Full native estimation, forecasts, and covariance remain open. | [Hake walkthrough](https://github.com/jimianelli/RuSSt/blob/e05fa01/docs/pacific-hake-vignette.qmd) |

The fit timings use three fresh processes per workflow. For cod, adding a Hessian brought the respective medians to 6.05 s and 48.06 s. RuSSt computes historical covariance in 177 independent directions. The SS3 workflow also differentiates eight derived quantities, which took about 15 s. Use the fit-only row when comparing optimization alone. [Timing definitions](https://github.com/jimianelli/RuSSt/blob/e05fa01/README.md)

### Try an example without assessment files

From the RuSSt checkout, run `sh scripts/check.sh` with R, testthat, Rust/Cargo, a C compiler, and Python 3 available. Then start R from the same directory.

```r
.libPaths(c(".local/library", .libPaths()))
library(RuSSt)
example <- synthetic_example()
fit <- fit_annual(example$data)
fit$estimates
```

For a new SS3 case, check initialization, recruitment, selectivity, and likelihood components against the new input files. The hake walkthrough identifies which historical quantities currently depend on SS3 output. [Coverage and verification](https://github.com/jimianelli/RuSSt/blob/e05fa01/docs/VERIFICATION.md)

**Reviewed November 29, 2026.** [Changes since the reviewed revision](https://github.com/jimianelli/RuSSt/compare/e05fa01765178eef4669287678cf0f3be4b03c73...main)
