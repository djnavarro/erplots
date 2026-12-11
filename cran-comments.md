# CRAN submission comments

## Summary

This is a small patch release (0.2.2), following 0.2.1. It adds three backwards-compatible features, with no
breaking changes:

* `er_style_summary_pvalue()` can label which test its p-value comes from,
  so a model's `er_summary()` method can offer a likelihood ratio test in
  addition to a Wald test.
* `er_plot_add_quantiles()` and `er_vpc()` gain an `include_placebo`
  argument.
* `er_plot_add_model()` accepts a user-supplied `newdata` in `predict_args`.

## Test environments

* Local: Ubuntu 24.04, R 4.6.1 (`R CMD check --as-cran`)
* GitHub Actions: ubuntu-latest (R-devel/release/oldrel-1),
  windows-latest (R-release), macos-latest/arm64 (R-release) -- TO CONFIRM
* win-builder (R-devel, R-release) -- TO RUN

## R CMD check results

0 errors | 0 warnings | 0 notes.

## Downstream dependencies

`erglm`, `emaxnls` and `ertte` depend on `erplots` via `Suggests`.
`revdepcheck::revdep_check()` against this submission's source: 0 new
problems for all three.

Thank you for your consideration.

Kind regards,
Danielle Navarro
