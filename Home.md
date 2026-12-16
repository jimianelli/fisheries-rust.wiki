## Rust for fisheries models

**What changed since your last visit?** The [development tracker](https://github.com/jimianelli/fisheries-rust/wiki/Development-tracker) puts recent commits, open issues, pull requests, and releases for all four projects on one page. Each project guide also links to every change since its last scientific review.

| If you want to… | Open | Worked example |
|---|---|---|
| Turn spatial survey catches into annual biomass indices and standard errors | [sdmRust](https://github.com/jimianelli/fisheries-rust/wiki/sdmRust) | Eastern Bering Sea pollock, ages 1–3 and 4–15, compared with sdmTMB and tinyVAST |
| Fit a supported Stock Synthesis configuration or check a new SS3 case | [RuSSt](https://github.com/jimianelli/fisheries-rust/wiki/RuSSt) | Pacific halibut and Pacific cod fits, plus a Pacific hake historical replay |
| Trace the pollock assessment equations or compare ways of treating recruitment deviations | [pRUStAM](https://github.com/jimianelli/fisheries-rust/wiki/pRUStAM) | Historical EBS pollock Model 26.0, with Rceattle/TMB as a reference |
| Compare dense and sparse calculations in Bayesian spatial models | [rustan](https://github.com/jimianelli/fisheries-rust/wiki/rustan) | Simulated fish counts on a survey grid and juvenile scallop growth near adult patches |

### Where the projects meet

sdmRust estimates what the survey saw over an area. pRUStAM follows fish through the population and relates survey observations to that population. To try an sdmRust index in pRUStAM, first match the age group, survey years, units, and observation-error scale. The two published pollock examples are separate analyses.

RuSSt and pRUStAM both follow numbers at age, calculate catches, and fit survey catchability. Their reference models differ. For an optimization change that might help both, reproduce one Stock Synthesis case and one Rceattle case before drawing a conclusion across assessments.

rustan measures how much sampling time changes when the model visits only neighboring pairs. Its survey example can help you design a timing test for sdmRust. Measure the effect separately on your survey mesh and full index calculation.

For a first code change, see [Working in Rust](https://github.com/jimianelli/fisheries-rust/wiki/Working-in-Rust). It maps familiar assessment calculations to Rust source, package entry points, and the checks to record with a benchmark.
