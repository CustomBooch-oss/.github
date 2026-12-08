<div align="center">

# Open Source Contributions

> Correctness fixes for the open-source tools behind quantitative finance and econometrics.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![R](https://img.shields.io/badge/R-276DC3?style=flat-square&logo=r&logoColor=white)

</div>

### What we do

The repositories here are forks of upstream projects in finance, economics, econometrics and data science. Each one exists to prepare a pull request for its maintainers, never to run a separate version.

We focus on the details users depend on but rarely check: standard errors that match the reference implementation, statistics that stay finite at extreme values, time-series code free of look-ahead bias, and edge cases where a library quietly returns the wrong number instead of raising an error.

### How we work

- **Fix the cause.** Each pull request explains why the bug happens and corrects it where it starts.
- **Prove it.** Every fix ships with a test that fails before the change and passes after it, checked against a reference implementation where one exists.
- **Keep it small.** One fix per pull request, in the project's own style, with its full test suite and linters run first.
- **Be upfront.** Behaviour changes and compatibility risks are stated in the pull request, not left for reviewers to find.

### Why

Open-source numerical libraries are used to publish research, measure risk and move real money. One wrong number spreads into every result built on it. We want these tools to be more trustworthy, one well-tested fix at a time.

<div align="center">
<sub>Maintainers: if a pull request from us doesn't fit your project, say so in the review and we'll revise or close it. Please open issues on the upstream repositories.</sub>
</div>
