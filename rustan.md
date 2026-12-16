Use rustan to see how much time a spatial model saves by checking only pairs that can interact. Two simulated fisheries examples use the same Rust No-U-Turn Sampler (NUTS) for dense and sparse calculations. CmdStan provides an independent check of the model equations and posterior estimates. [Worked examples](https://jimianelli.github.io/rustan/) · [Source repository](https://github.com/jimianelli/rustan)

### What changed when Rust skipped distant pairs?

| Simulated example | Pairs used by sparse Rust | Dense Rust | Sparse Rust | Speedup |
|---|---|---:|---:|---:|
| [Fish counts across 225 survey cells](https://jimianelli.github.io/rustan/#car) | 420 pairs sharing a cell boundary | 3.038 s | 0.651 s | 4.67× |
| [Growth of 500 juvenile scallops near 96 adult patches](https://jimianelli.github.io/rustan/#neighbor) | 2,581 of 48,000 pairs within 14 m | 1.690 s | 0.640 s | 2.64× |

**Every saved draw matched** between dense and sparse Rust for each paired chain. In the survey model, neighboring cells share information about fish counts. In the growth model, only adults within 14 m influence a juvenile. Both calculations use the same biological assumptions. The sparse calculation stores the relevant pairs once and reuses them at every step.

Each time sums four chains run in sequence on an Apple M4 Max, including initialization, warm-up and writing the draws. Each chain used 1,000 warm-up iterations and retained 1,500 draws. We paired the seeds and starting values and set the target acceptance probability to 0.90. These speedups compare two ways of running the same Rust sampler. [Sampler diagnostics and CmdStan comparison](https://jimianelli.github.io/rustan/#diagnostics)

### Check the speedups

Run the following R code from the rustan repository root. Divide the total dense time by the total sparse time for each model.

```r
runs <- read.csv("results/runs.csv")
paired <- subset(runs, method %in% c("dense", "sparse"))
stopifnot(nrow(paired) == 16, all(xtabs(~ model + method + chain, paired) == 1))
times <- xtabs(seconds ~ model + method, paired)
round(times[, "dense"] / times[, "sparse"], 2)
```

[Chain times](https://github.com/jimianelli/rustan/blob/76312cc2b821e94418a1b83ddb149a93754d00fe/results/runs.csv) · [Survey model](https://github.com/jimianelli/rustan/blob/76312cc2b821e94418a1b83ddb149a93754d00fe/src/car.rs) · [Scallop model](https://github.com/jimianelli/rustan/blob/76312cc2b821e94418a1b83ddb149a93754d00fe/src/neighbor.rs) · [Reproduce the study](https://jimianelli.github.io/rustan/#reproduce)

**Benchmark checked December 16, 2026.** [Changes since the checked revision](https://github.com/jimianelli/rustan/compare/76312cc2b821e94418a1b83ddb149a93754d00fe...main)
