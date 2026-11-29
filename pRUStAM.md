pRUStAM implements the historical eastern Bering Sea pollock Model 26.0 in Rust. Start with the walkthrough to follow selectivity, fishing mortality, survival, survey catchability, and the objective back to the code. Its reference is the pinned Rceattle/TMB assessment. [Model 26.0 walkthrough](https://jimianelli.github.io/pRUStAM/model26-walkthrough.html) · [Source repository](https://github.com/jimianelli/pRUStAM)

### Which comparison answers your question?

| Question | Evidence in the walkthrough |
|---|---|
| Does the port evaluate the same model at a saved parameter vector? | At the selected reference vector, the objective is 751.9895784077122. All 1,266 gradient entries match Rceattle/TMB within 7.01 × 10⁻¹³. This checks the equations at that point. |
| What happens when recruitment deviations are integrated? | A reduced fit estimates 69 outer parameters and integrates 62 annual recruitment deviations. The walkthrough compares the marginal objective, gradients, inner modes, and resulting biomass and recruitment series across Rust, FIMS, and Rceattle. |
| Did a change make fitting faster? | The walkthrough distinguishes a single derivative call, a marginal Hessian, and a full fit. Use its matched full-fit trials when evaluating an optimizer or derivative change. |

The full-vector check and reduced fit answer different questions. A small difference between two engines' gradients measures agreement. Convergence also requires inspecting the magnitude of the gradient at the fitted solution. [Equations, checks, and timing methods](https://github.com/jimianelli/pRUStAM/blob/7e47bfb/model26-walkthrough.qmd)

### Reproduce the reference-vector check

Place the separate `laplace-prototype` crate beside the pRUStAM checkout. Run these commands from the pRUStAM repository root.

```sh
cargo test --locked --offline
cargo build --release --locked --offline
```

The historical comparison also needs the pinned assessment checkout and its local input files. Set `EBS_MODEL26_ROOT` to that checkout as described in the walkthrough, then run the reference check.

```sh
Rscript --vanilla export_model26.R
target/release/ebs_pollock_rust verify local-fixtures/base.tsv
```

The embedded HTML includes results and figures. Re-rendering its Quarto source also requires the archived result tables. For simulated spatial benchmarks, use sdmRust's report. [Build dependencies](https://github.com/jimianelli/pRUStAM/blob/7e47bfb/Cargo.toml) · [Simulation report](https://jimianelli.github.io/sdmRust/simulated-spde.html)

**Reviewed November 29, 2026.** [Changes since the reviewed revision](https://github.com/jimianelli/pRUStAM/compare/7e47bfbca6630a55f2d2f968c4fdde4766697c27...main)
