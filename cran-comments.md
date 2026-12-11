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

* Local: Ubuntu 24.04, R 4.6.1 (`R CMD check --as-cran`) -- 0 errors, 0
  warnings, 0 notes.
* GitHub Actions (`R-CMD-check.yaml`, run on 2026-12-11,
  <https://github.com/djnavarro/erplots/actions/runs/48708950900>):
  ubuntu-latest (R-devel/release/oldrel-1), windows-latest (R-release),
  macos-latest/arm64 (R-release): all pass.
* R-hub (`R-hub` workflow, run on 2026-12-11,
  <https://github.com/djnavarro/erplots/actions/runs/48707622219>):
  * `windows` (R-devel), `macos-arm64` (R-devel), `ubuntu-clang`
    (Ubuntu 22.04 + clang), `ubuntu-next` (R-patched/R-next), `donttest`
    (`\donttest{}` examples run): all pass, no errors, warnings or notes.
  * `nosuggests` (none of `Suggests` installed): 0 test failures, but
    `R CMD check` reports `1 error` because re-building the package's
    `rmarkdown` vignette requires `rmarkdown` regardless of the "no
    suggests" condition -- expected for any package with a
    `VignetteBuilder`, not an `erplots` bug (same result, same
    explanation, as the 0.2.0 submission's R-hub run).
* win-builder (submitted 2026-12-11 via `devtools::check_win_devel()`/
  `check_win_release()`): R-devel (2026-12-10 r91053) and R-release
  (4.6.2) both `Status: OK`, 0 errors, 0 warnings, 0 notes
  (<https://win-builder.r-project.org/gx9N4cr64G8y/00check.log>,
  <https://win-builder.r-project.org/XaUqtJvySwcQ/00check.log>).

## R CMD check results

0 errors | 0 warnings | 0 notes across every environment above except
the one expected, non-package `nosuggests` exception on R-hub.

## Downstream dependencies

`erglm`, `emaxnls` and `ertte` depend on `erplots` via `Suggests`.
`revdepcheck::revdep_check()` against this submission's source: 0 new
problems for all three.

Thank you for your consideration.

Kind regards,
Danielle Navarro
