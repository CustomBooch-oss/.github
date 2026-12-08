<div align="center">

# Open Source Contributions

**Correctness fixes for the open-source tools behind quantitative finance and econometrics.**

</div>

---

### What this organization is

This organization holds the forks used to contribute to open-source projects in finance, economics, econometrics and data science. Every repository here is a fork of an upstream project. Each one exists to prepare a pull request for its maintainers, never to run a separate version.

Most of the work is on the parts users rarely look at but always depend on: standard errors that match the reference implementation, estimators that stay finite at extreme values, and edge cases where a library quietly returns the wrong number instead of raising an error.

### What we work on

| Area | Typical work |
| --- | --- |
| **Econometrics** | Fixed-effects and IV estimation, quantile regression, HAC and clustered covariance, wild bootstrap and randomization inference |
| **Numerical stability** | Overflow, cancellation and precision loss in rolling, exponentially weighted and cumulative statistics |
| **Time-series and feature tooling** | Look-ahead bias, bar sampling, encoders and feature selection |
| **Typing and API contracts** | Accurate type stubs and return types, consistent behaviour across library versions |
| **Market data and trading SDKs** | Correct defaults, typed interfaces and cross-platform test runs |

### Projects we contribute to

[pyfixest](https://github.com/py-econometrics/pyfixest) · [fixest](https://github.com/lrberge/fixest) · [linearmodels](https://github.com/bashtage/linearmodels) · [pandas-stubs](https://github.com/pandas-dev/pandas-stubs) · [featrs](https://github.com/featrs/featrs) · [polars-anta](https://github.com/huuan26/polars-anta) · [FinancePy](https://github.com/FinancePy-Org/FinancePy) · [LightGBM](https://github.com/lightgbm-org/LightGBM) · [alpaca-py](https://github.com/alpacahq/alpaca-py) · [ccxt](https://github.com/ccxt/ccxt) · [ofinTech-Desk](https://github.com/OfinTech/ofinTech-Desk)

### How we work

- **Fix the cause, not the symptom.** A pull request explains why the bug happens and corrects it where it starts, so callers do not need a workaround.
- **Prove it with a test.** Every fix comes with a test that fails before the change and passes after it. Where a reference implementation exists, such as R's `fixest` or `quantreg`, results are checked against it.
- **Keep changes small.** One fix per pull request, in the project's own style, conventions and commit format, with the full test suite, linters and type checks run before review.
- **Be honest about trade-offs.** Behaviour changes, compatibility risks and open questions are stated plainly in the pull request rather than left for reviewers to find.
- **Respect the maintainers' time.** We follow each project's contribution guide, avoid issues someone else has claimed, and defer to maintainers on design decisions.

### Our intentions

Open-source numerical libraries are used to publish research, price risk and make decisions with real money. A wrong standard error or a silent overflow can spread into every result built on it. We want to help make these tools more trustworthy, one well-tested fix at a time, and to give back to the projects our own work relies on.

### For maintainers

If a pull request from this organization does not fit your project's direction, or you would like a different approach, please say so in the review. We are glad to revise, split or close it. Contributions are made by [@CustomBooch](https://github.com/CustomBooch).

<div align="center">
<sub>Forks here track their upstream projects. Please open issues and discussions on the original repositories.</sub>
</div>
