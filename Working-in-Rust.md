### Find a familiar calculation

If you know age-structured assessment models, start with the annual population step in RuSSt. In its continuous-mortality branch, each age and group starts the year with abundance `n[k]`. Rust evaluates survival as `n[k] * (-z).exp()`, where `z` is total mortality. It then adds those survivors to the next age. At the terminal age it adds them to the plus group. You can follow one cohort through this function before reading the optimizer. [Annual step in Rust](https://github.com/jimianelli/RuSSt/blob/e05fa01/src/rust/src/step.rs)

| To work on… | Start in Rust | Check from the user's entry point |
|---|---|---|
| Spatial survey fits | The Laplace code estimates the spatial field and accounts for its uncertainty. The AR(1) gradient code differentiates the resulting objective. [Laplace engine](https://github.com/jimianelli/sdmRust/blob/4ada310/src/rust/laplace.rs) · [AR(1) gradient](https://github.com/jimianelli/sdmRust/blob/4ada310/src/rust/ar1_gradient.rs) | Fit with `sdmRust()` in R, then compare annual indices and SEs with `sdmrust_index()`. |
| Stock Synthesis calculations | Trace one annual step, then follow the cod objective and its gradient. [Population step](https://github.com/jimianelli/RuSSt/blob/e05fa01/src/rust/src/step.rs) · [Cod objective](https://github.com/jimianelli/RuSSt/blob/e05fa01/src/rust/src/cod_objective.rs) | Run the synthetic example with `fit_annual()`. For an assessment change, repeat its matched SS3 comparison. |
| Pollock assessment derivatives | The command-line driver selects the calculation. The automatic differentiation code propagates derivatives through the assessment equations. [Command-line driver](https://github.com/jimianelli/pRUStAM/blob/7e47bfb/src/main.rs) · [Derivative code](https://github.com/jimianelli/pRUStAM/blob/7e47bfb/src/ad.rs) | Run `verify` against the saved Rceattle fixture, then compare a reduced fit and its annual biomass series. |

### Build and test the crate you changed

`Cargo.toml` identifies a Rust crate and its dependencies. `Cargo.lock` records dependency versions. From a project's checkout, these commands exercise the Rust code directly. The project pages describe the additional R or assessment inputs. [Cargo guide](https://doc.rust-lang.org/cargo/guide/)

| Checkout | Rust unit tests | Next check |
|---|---|---|
| sdmRust | `cargo test --locked --offline` | Install the R package against the pinned sdmTMB revision and run the [Pacific cod example](https://github.com/jimianelli/fisheries-rust/wiki/sdmRust). |
| RuSSt | `cargo test --manifest-path src/rust/Cargo.toml --locked --offline` | Run `sh scripts/check.sh` to exercise the installed package. [RuSSt guide](https://github.com/jimianelli/fisheries-rust/wiki/RuSSt) |
| pRUStAM | `cargo test --locked --offline` | Put the sibling `laplace-prototype` crate in place before building. The historical check also needs the local assessment inputs. [pRUStAM guide](https://github.com/jimianelli/fisheries-rust/wiki/pRUStAM) |

Use an optimized release build for wall-time comparisons. Record `rustc --version`, `cargo --version`, the commit, and the machine. For workloads called from R, also record the installed package versions, thread settings, and the solver. [Cargo build profiles](https://doc.rust-lang.org/cargo/reference/profiles.html)

### Record a development that another project can use

1. **State the workload.** Identify the survey, assessment configuration, or simulation. Give the years, age groups, mesh or parameter count, and reference implementation.
2. **Check the scientific result.** At shared parameter values, compare objectives and gradients. For a fit, record the maximum absolute gradient and whether the Hessian is positive definite on its independent estimable directions. Inspect the output a user will carry forward, such as annual survey biomass and its SE, spawning biomass, or recruitment.
3. **Time the same work.** Use matched inputs, starts, bounds, and thread settings. Record fitting, uncertainty and reporting, and the elapsed time for the complete workflow. Report the median and number of trials. The sdmRust pollock example shows why fitting and index reporting need separate columns. [Worked timing comparison](https://github.com/jimianelli/fisheries-rust/wiki/sdmRust)
4. **Leave a trail.** Add the date, tested commit, measured change, and benchmark link to the relevant project page. If a second project might benefit, name a specific case and reference output to test there. Track a change spanning multiple projects in the [coordination repository](https://github.com/jimianelli/fisheries-rust/issues).
