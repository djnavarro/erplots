# AGENTS.md

## What this package is

erplots provides a fluent mini-language for building exposure-response
plots: model curves/ribbons, a summary annotation, quantile-binned
response-rate/mean summaries, a raw-data layer, and grouped distribution
panels. It also provides a separate time-to-event mini-grammar
(`er_tte()`) for Kaplan-Meier/survival-over-time figures. It is
model-agnostic: erplots never fits a model itself. Any model
implementing `er_predict()` can be visualised; implementing
`er_simulate()` and `er_summary()` additionally enables uncertainty
spaghetti plots/VPCs and model-derived summary annotations; implementing
`er_predict_survival()` enables a parametric `S(t)` overlay on an
`er_tte()` plot (`er_tte_add_model()`). See `?er_model_interface`.

**Never call a model-fitting function from this package.** If a plot
component needs something from the model, add or extend a generic in
`R/er-generics.R` instead of reaching into model internals.

Companion packages implementing the model interface: `erglm` (GLM-based
exposure-response models; `Suggests`-only, `Remotes: djnavarro/erglm`
since it's GitHub-only), `emaxnls` (Emax/sigmoidal dose-response models
via nonlinear least squares; `Suggests: emaxnls (>= 0.1.1.9000)` -- this
version floor is load-bearing, see "Gotchas" below -- plus `Remotes:
djnavarro/emaxnls`), and `ertte` (time-to-event exposure-response
modelling; `Suggests`/`Remotes: djnavarro/ertte`, GitHub-only like the
other two). `ertte` implements the full contract:
`er_predict()`/`er_simulate()`/`er_summary()` methods for scalar
landmark-binary/RMST reductions (plugging into `er_plot()`/`er_vpc()`),
plus `er_predict_survival.ertte_model()` (wrapping its own
`ertte_predict()`) for the full `S(t)` curve overlay `er_tte_add_model()`
needs -- see `tests/testthat/test-tte-model-sync.R` for the dedicated,
`skip_if_not_installed("ertte")`-gated integration tests.

## Architecture reference (current state)

This section documents how the package works *today*. For the design
rationale behind these choices, rejected alternatives, and a record of
how the API got here, see [.agents/HISTORY.md](.agents/HISTORY.md).

### `stratify_by` is discrete-only, everywhere

`stratify_by` means the same thing in `er_plot()`/`er_tte()`/`er_vpc()`
-- a discrete/categorical variable used to split layers by colour/fill
(`er_plot()`) or facet panel (`er_tte()`/`er_vpc()`) -- and is validated
identically across all three via a single shared helper,
`.check_stratify_by_discrete()` (`R/utils-helpers.R`): a numeric column
errors, with a message pointing at `cut_quantile()`/
`cut_exposure_quantile()` as the fix (bin it yourself first, then pass
the resulting factor). None of the three auto-bins a numeric
`stratify_by` on the caller's behalf. This is a deliberate asymmetry
with `exposure`/`plot_by` (and `er_plot()`'s own quantile/groups
layers), which *do* get full quantile-binning support with `ties`/
`quantile_type`/`labeller` controls: binning is intrinsic to what those
layers are (you can't draw "rate per exposure bin" without deciding
bins), whereas `stratify_by` is a comparison/faceting axis where
deciding how to carve a continuous covariate into groups is a
substantive statistical choice, not a plotting one. A caller who wants
that convenience already has it, identically across all three grammars,
via one `dplyr::mutate(grp = cut_quantile(x, ...))` call before
plotting.

### The `er_plot` mini-language

`er_plot(data, exposure, response, response_type = c("auto", "binary",
"continuous", "count"), stratify_by = NULL)` constructs an object that
six `er_plot_add_*()` verbs attach layers to; nothing is drawn until
`er_plot_build()`/`print()`/`plot()`. `response_type` is auto-detected
when not given (logical or values entirely in `{0, 1}` -> `"binary"`,
else `"continuous"`; `"auto"` never resolves to `"count"`, that must be
declared explicitly), stored on `object$response$type`/`object$response$limits`.

Layers, each stored in its own `object$layer$*` slot so **pipe order
never affects the built plot**:

- **`er_plot_add_model()`** -- model curve/ribbon. Singleton (a second
  call replaces the first). Works for any response type.
- **`er_plot_add_summary()`** -- a corner-placed text/label annotation.
  Singleton. `model` is optional (`NULL` means no model-derived
  statistic, e.g. a plain observation-count annotation). Independent of
  the model layer -- doesn't require `er_plot_add_model()` to have been
  called.
- **`er_plot_add_quantiles()`** -- quantile-binned response-rate/mean
  summary with CI. Singleton. Generalised across all three response
  types (rate + Clopper-Pearson for `"binary"`; mean + t-interval for
  `"continuous"`; mean + exact Poisson interval for `"count"`). Bins the
  exposure variable via `cut_exposure_quantile()`; `bins`/`ties`/
  `quantile_type`/`labeller` control that call and are local to this
  layer; `include_placebo = FALSE` drops the placebo bin after the
  cutpoints are computed (`er_vpc()` has the same argument, applied to both
  observed and simulated layers) (see `er_plot_add_groups()`'s own note below).
- **`er_plot_add_data()`** -- raw-data layer. Singleton. Two mutually
  exclusive structural families selected by which builder is passed as
  `style` (see "Builder system" below): `"overlay"` (raw points/hexbins
  drawn directly on the model panel, stored in `object$layer$overlay`)
  or `"panel"` (one or more panels stacked below the base plot, stored
  in `object$layer$data`). Passing a builder from one family clears the
  other slot.
- **`er_plot_add_groups()`** -- one or more stacked panels showing the
  exposure distribution per group variable. The one layer that's
  additive rather than singleton (each call adds another panel). A
  continuous grouping variable is quantile-binned via
  `cut_exposure_quantile()` (when the variable is the plot's own
  exposure) or `cut_quantile()` (otherwise); this call's own
  `bins`/`ties`/`quantile_type`/`labeller` control that, applied
  identically to every grouping variable added by the call. These are
  deliberately *not* shared with `er_plot_add_quantiles()`, or across
  separate `er_plot_add_groups()` calls for different covariates --
  there's usually no reason for two different variables' binning to
  agree. The one exception: `er_plot_build()` warns (`.check_exposure_binning_consistency()`
  in `R/er-plot-layer.R`) if a group variable that resolves to the
  exposure variable itself ends up binned differently (`breaks`/`ties`)
  than `er_plot_add_quantiles()`'s own exposure-binning, since that's the
  one case where the two layers are describing the same variable and a
  silent mismatch would be confusing. This check runs at build time
  (rather than at either add-call) so it catches either add order.

`er_plot_build()` triggers a base panel when at least one of
model/summary/quantile/overlay is present, *or* when no layer at all has
been added (renders a blank axes-only panel rather than erroring).

**Stratification.** `stratify_by` (set in `er_plot()`) drives a
color/facet precedence rule documented in `vignettes/articles/design.Rmd`:
color/fill encodes strata wherever there's room for it (model
line/ribbon, data overlay's `color`), and facets are used only where
color is already spoken for by something else. `stratify_by` must name
a discrete/categorical variable -- validated (`.check_stratify_by_discrete()`
in `R/utils-helpers.R`, shared with `er_tte()`/`er_vpc()`), a numeric
column errors rather than being silently treated as a continuous colour
scale. A caller with a genuinely continuous covariate bins it themselves
first, via `cut_quantile()`/`cut_exposure_quantile()`, for full control
over bin count/tie-breaking/labels -- see "`stratify_by` is
discrete-only, everywhere" below for the rationale, which applies
identically to `er_tte()`/`er_vpc()`'s own `stratify_by`.

### The model interface (`er_predict()`/`er_simulate()`/`er_summary()`/`er_predict_survival()`)

Four generics, defined in `R/er-generics.R`. Full contract in
`?er_model_interface`. The first three power `er_plot()`/`er_vpc()`;
`er_predict_survival()` powers `er_tte()`'s model layer
(`er_tte_add_model()`) instead -- see "The `er_tte()` mini-grammar"
below.

A method may rely on caller-supplied extra arguments being forwarded:
`er_plot_add_model()`'s `predict_args` (a `newdata` element there replaces
the generated prediction grid wholesale: no strata crossing or
reference-covariate filling), `er_plot_add_summary()`'s
`summary_args`, and `er_vpc_add_simulated()`'s `simulate_args` are each
named lists spliced (via `rlang::exec()`) into the corresponding
generic call, for a model-specific argument with no slot in the fixed
`er_predict(model, newdata, conf_level)`/`er_summary(model,
conf_level)`/`er_simulate(model, newdata, nsim, seed)` contract -- e.g.
a landmark time for a time-to-event model's `er_predict()` method. Each
is deliberately a separate argument from that same `_add_*()`/`_add_*()`
function's own `...` (which reaches the `style` builder only, never the
generic) -- reusing one `...` for both would risk a silent name
collision between a style builder's argument and a model method's
argument. `er_plot_add_summary()` also now always forwards `conf_level`
to `er_summary()` (previously called with no arguments at all, despite
`conf_level` being part of the documented contract).

- **`er_predict(model, newdata, ...)`** -- point predictions + CI on the
  response scale, for the model curve/ribbon.
- **`er_simulate(model, newdata, nsim, seed, ...)`** -- optional. Returns
  a data frame with `fit_resp` (parameter-uncertainty-only draws, used by
  `er_style_model_spaghetti()`) and, optionally, `sim_resp` (a full
  response-scale draw including observation-level noise -- a 0/1 draw
  for binary, integer for count, includes residual variance for
  continuous). `sim_resp` powers `er_vpc_add_simulated(model = ...)`; if
  a method never populates it, that call errors informatively rather
  than treating `fit_resp` as if it were a noisy draw.
- **`er_summary(model, ...)`** -- optional. Returns `NULL` or a named
  list with any of three independently-optional, reserved keys
  (unrecognized keys are permitted and ignored by built-ins):
  - `p_value` (scalar or `NULL`): a single headline p-value, only when
    the model has one unambiguous candidate coefficient.
  - `p_value_test` (string or `NULL`): names the test behind `p_value`
    (e.g. `"Wald"`/`"LRT"`); `er_style_summary_pvalue()` appends it in
    parentheses. A method offering a choice of test takes it as a `test`
    argument, reached via `er_plot_add_summary()`'s `summary_args`.
  - `coefficients` (tibble/data frame or `NULL`): one row per model
    parameter, snake_case columns (`term`, optional `label`, `estimate`,
    optional `std_error`/`statistic`/`p_value`/`conf_low`/`conf_high`).
  - `glance` (single-row tibble/data frame or `NULL`): model-level
    goodness-of-fit, `broom::glance()`-style (`n`, `df_residual`,
    `logLik`, `aic`, `bic`, `deviance`, `r_squared`, `converged`).

### Builder system (`er_style_*()`)

Every `er_plot_add_*()` function takes a `style` argument (a function
matching `function(data, config, stratify, exposure, response, strata,
theme, ...)`) that defaults to a built-in `er_style_*()` builder and can
be swapped for another built-in or a fully custom one. `...` passed to
an `er_plot_add_*()` call is forwarded to the builder (arguments must be
named). See `?er_style` and `vignettes/articles/extending.Rmd` for the
full custom-builder walkthrough, including what `config` contains per
layer.

`er_style_tag()` is the shared self-declaration mechanism every built-in
builder across all three grammars carries, and it's grown into a de
facto (if informal) builder registry: not a lookup table a builder is
registered *into*, but a way of stamping a function with attributes that
the relevant `_add_*()` function later reads back off it. A builder
self-declares metadata via `er_style_tag(fn, layout = NULL, vpc_layout =
NULL, fill_role = NULL, y_role = NULL, layer = NULL, draw_order = NULL,
response_types = NULL, plot_by_types = NULL, marker_source = NULL)` --
nine independent, optional attributes (only `layout` is mandatory, and
only for a data-layer builder):

- **`layout`** (`"overlay"`/`"panel"`) -- which structural family a
  data-layer builder belongs to (see above). Mandatory for data-layer
  builders; `er_plot_add_data()` errors if missing.
- **`vpc_layout`** (`"categorical"`/`"continuous"`) -- the VPC analogue
  of `layout`, but optional, and checked between the observed/simulated
  builder pair rather than read for a structural decision: whether a VPC
  observed/simulated builder plots at discrete bin locations or at each
  bin's numeric midpoint. A deliberately separate argument from `layout`
  (unrelated value space), not a shared one.
- **`fill_role`** (e.g. `"density"`) -- tells `.polish_labels()`/
  `.polish_scales()` that a builder's `fill` means something other than
  strata (e.g. `er_style_data_hex()`'s bin density), so the legend is
  titled correctly and `er_plot_theme(fill_continuous = ...)` targets it
  instead of `fill_discrete`.
- **`y_role`** (e.g. `"count"`) -- tells `.polish_labels()` a group
  builder's y-axis is something other than the categorical group
  variable (e.g. `er_style_group_histogram()`'s facet-based layout puts
  counts on y).
- **`layer`** (one of `"plot_model"`, `"plot_summary"`, `"plot_quantile"`,
  `"plot_data"`, `"plot_group"`, `"vpc_observed"`, `"vpc_simulated"`,
  `"tte_curve"`, `"tte_censor"`, `"tte_risktable"`, `"tte_model"`,
  `"tte_summary"`) -- checked, not just stored: each
  `er_plot_add_*()`/`er_vpc_add_*()`/`er_tte_add_*()` function errors
  immediately if a builder tagged for a different layer is passed to it.
  Optional -- an untagged builder is simply never checked. Every value
  is prefixed with the grammar it belongs to (`plot_`/`vpc_`/`tte_`);
  see "Gotchas" below for why this convention matters even though the
  check itself is plain string equality.
- **`draw_order`** (`"foreground"` default, or `"background"`) -- only
  matters for an `"overlay"`-layout data builder. `"background"` draws
  the overlay's geoms *before* model/summary/quantile (so a
  full-panel-coverage builder like `er_style_data_hex()` doesn't bury
  them); `"foreground"` (the default) draws them after.
- **`response_types`** (subset of `"binary"`/`"continuous"`/`"count"`)
  and **`plot_by_types`** (subset of `"continuous"`/`"discrete"`) --
  VPC-specific; declare which `object$response$type`/`object$group$type`
  values a builder supports. Checked, not just stored:
  `er_vpc_add_observed()`/`er_vpc_add_simulated()` each error
  immediately (`.check_style_response_type()`/`.check_style_plot_by_type()`
  in `R/er-plot-style.R`) if `style` is tagged for a type the `er_vpc`
  object doesn't have -- e.g. `er_style_vpc_observed_quantile_line()` declares
  `response_types = c("continuous", "count")` (needs
  `config$percentiles`, never computed for a binary response) and
  `plot_by_types = "continuous"` (its `geom_line()` connects bins along
  a numeric midpoint, meaningless for an unordered categorical
  `plot_by`). Both optional -- an untagged builder is never checked
  against either, the same opt-in treatment `layer` gets; a custom
  builder that skips these tags is responsible for guarding against
  incompatible inputs itself, the way every built-in VPC builder still
  does internally as a fallback.
- **`marker_source`** (`"summary"`/`"percentiles"`) -- VPC-specific;
  names which of a VPC builder's two config tables it actually draws its
  marker(s) from, read by `.clip_vpc_config_to_limits()` (`er_vpc_theme()`'s
  `xlim`/`ylim` cropping) to decide which table to check. Optional -- an
  untagged builder has both tables checked, always safe but occasionally
  producing a spurious warning about a table the builder never draws
  from.

Built-in builders, by layer:

| Layer | Builders |
|---|---|
| model | `er_style_model_ribbonline()` (default), `er_style_model_line()`, `er_style_model_spaghetti()` |
| summary | `er_style_summary_pvalue()` (default), `er_style_summary_n()`, `er_style_summary_coefficients()`, `er_style_summary_gof()` |
| quantile | `er_style_quantile_errorbar()` (default), `er_style_quantile_pointrange()`, and each's `_vlines` variant (adds a labelled `geom_vline()` at every quantile-bin boundary, including the two outer edges) |
| data | `er_style_data_overlay()` (default, `"overlay"`), `er_style_data_hex()` (`"overlay"`, 2D density via `geom_hex()`, requires `hexbin`), `er_style_data_boxjitter()` (`"panel"`, binary-response only) |
| group | `er_style_group_boxplot()` (default), `er_style_group_violin()`, `er_style_group_histogram()`, `er_style_group_linerange()`, `er_style_group_boxjitter()`, `er_style_group_violinjitter()` |

### The VPC mini-grammar

`er_vpc(data, exposure, response, response_type, plot_by = NULL, n_bins
= 4, ties = "upward", quantile_type = 7, labeller = NULL, stratify_by =
NULL, conf_level = 0.95, probs = c(0.1, 0.5, 0.9), seed = NULL)` |>
`er_vpc_add_observed()` |> `er_vpc_add_simulated()` |>
`plot()` mirrors `er_plot()`'s object/layer/builder architecture, scoped
deliberately narrower in one respect that remains true even after
`stratify_by` (below): always a single `plot_by` axis/binning scheme, no
per-builder color/facet precedence rule to thread through (see
"Stratification via `stratify_by`" below for why). `plot_by`/`n_bins`/
`ties`/`quantile_type`/`labeller`/`conf_level`/`probs`/`seed` all live on
`er_vpc()` itself (stored on `object$group`), not on either add-verb,
since the observed and simulated layers must always agree on them --
unlike `er_plot_add_quantiles()`/`er_plot_add_groups()`'s own
`ties`/`quantile_type`/`labeller` (deliberately kept independent per
layer, since those two layers aren't required to bin the same variable
identically), `er_vpc()`'s observed/simulated layers *are* required to,
since `er_vpc_add_simulated()` reuses the observed layer's own cutpoints
rather than deriving fresh ones (see below) -- a mismatched `ties`
between the two would silently misrepresent the comparison the VPC exists
to make. `plot_by` defaults to the plot's exposure variable; numeric
`plot_by` is quantile-binned (`cut_exposure_quantile()`, placebo
separated when `plot_by` is the exposure variable itself), categorical is
used as-is. Whether `plot_by` is numeric or categorical is auto-detected
once in `er_vpc()` and stored as `object$group$type`
(`"continuous"`/`"discrete"`), mirroring `object$response$type`; both
`.layer_vpc_*()` functions copy it onto their `config$group_type` (with
`config$is_numeric_group` kept as a convenience boolean derived from it)
for builders to read. When `plot_by` is numeric, both `.layer_vpc_*()`
functions also compute `x_median` alongside `x_mid` on `config$summary`
(the per-bin median, vs. mean, of `plot_by`'s values) -- `x_mid` remains
what the percentile-band idiom plots at, while `x_median` is what the
default `_mean_errorbar()` pair plots at instead. `seed` seeds only the
observed layer's own `ties = "split-even"` tie-break (an eager draw, via
`.resolve_quantile_ties()`); `er_vpc_add_simulated()`'s own `seed`
argument independently seeds the simulated layer's `"split-even"`
tie-break over its own (typically larger, replicated) data.

**Stratification via `stratify_by`.** Optional, defaults to `NULL` (no
faceting, a single panel -- prior behaviour unchanged). When supplied,
`er_vpc()` splits the VPC into one `ggplot2::facet_wrap()` panel per
level, stored as `object$strata` (`var`/`label`, mirroring
`object$group`'s own `var`/`label`). Must be discrete -- a numeric
`stratify_by` errors, same as `er_plot()`/`er_tte()`; see "`stratify_by`
is discrete-only, everywhere" below for why this is scoped to
`stratify_by` and not `plot_by`. `er_vpc()` errors if `stratify_by`
resolves to the same variable as `plot_by` -- faceting by the exact
variable already driving the x-axis binning would give each panel a
single bin. Unlike `er_plot()`'s stratification, this is facet-only (no
color precedence rule to reconcile), and no `er_style_vpc_*()` builder
needs to know it exists: `.layer_vpc_observed()` computes a
`.vpc_stratum` column (`dat[[strata_var]]` directly, or a constant `1L`
when `stratify_by` is unset, so every `.by = ` grouping can
unconditionally include it rather than branching), `.layer_vpc_simulated()`
reuses the same `stratify_by` column directly (no binning to keep in
sync, since it's already discrete), and `.build_vpc_plot()` adds a
single `facet_wrap(vars(.vpc_stratum))` when `object$strata` is
non-`NULL` -- every builder's `config$summary`/`config$percentiles`
already carries the `.vpc_stratum` column needed for that facet to work.

- **`er_vpc_add_observed(object, style = ...)`** -- bins the observed
  data (using `object$group`/`object$strata`) and computes its response
  summary. Beyond the numeric `breaks` cutpoints for `plot_by`, also
  captures the resolved `ties` rule and final bin `labels` (read back off
  `cut_exposure_quantile()`'s own attributes/levels) onto `config`, for
  `er_vpc_add_simulated()` to reuse verbatim.
- **`er_vpc_add_simulated(object, model = NULL, sim = NULL, nsim = 100,
  seed = NULL, style = ...)`** -- must be called after
  `er_vpc_add_observed()`; bins simulated rows against the *observed*
  layer's own stored cutpoints/ties/labels for `plot_by`
  (`obs_config$breaks`/`ties`/`labels`, via `.apply_exposure_breaks()`),
  guaranteeing both sides share identical `plot_by` bin boundaries,
  tie-break rule, and display labels. `model`/`sim` are mutually
  exclusive; exactly one is required. When `model` is supplied, calls
  `er_simulate()` internally and requires a
  `sim_resp` column. `seed` seeds both `er_simulate()`'s own draws (when
  `model` is used) and this layer's `ties = "split-even"` tie-break
  (regardless of whether `sim`/`model` was used).

Three visual idioms, chosen by `style`:

- **Adaptive mean/errorbar idiom** (default): `er_style_vpc_observed_mean_errorbar()`
  / `er_style_vpc_simulated_mean_errorbar()` -- point/errorbar of the
  mean/rate + CI, with an x-position that adapts to `object$group$type`
  at build time rather than declaring one `vpc_layout` statically:
  equally-spaced at each bin's discrete `.vpc_bin` location when
  `plot_by` is categorical, or at each bin's numeric *median*
  (`x_median`, computed alongside `x_mid` in both `.layer_vpc_*()`
  functions) on `plot_by`'s own numeric scale when `plot_by` is
  numeric -- distinct from the exposure scale whenever `plot_by` isn't
  the exposure variable itself; see `config$group_limits` below. Both
  support every response type and both `plot_by` types
  (`response_types = c("binary", "continuous", "count")`,
  `plot_by_types = c("continuous", "discrete")`), and neither carries a
  `vpc_layout` tag -- since the x-position family is chosen dynamically from
  the data rather than fixed per builder, `.check_vpc_layout_match()`
  can't meaningfully check it statically, so it's skipped (the same
  opt-in treatment an untagged custom builder gets). Pair the two
  together; pairing either with a builder from one of the two idioms
  below risks an x-position mismatch that `.check_vpc_layout_match()`
  won't catch.
- **Continuous-x percentile-band idiom** (`vpc_layout = "continuous"`):
  `er_style_vpc_observed_quantile_line()` / `er_style_vpc_simulated_quantile_ribbon()` --
  one line/ribbon per requested percentile against a continuous exposure
  x-axis (bin midpoint, `x_mid`). Continuous/count responses only (a
  binary response's distribution is fully described by its rate
  already) and a numeric `plot_by` only -- tagged
  `response_types = c("continuous", "count")`, `plot_by_types =
  "continuous"`, so `er_vpc_add_observed()`/`er_vpc_add_simulated()`
  reject an incompatible object up front; each also keeps its own
  internal `config$percentiles`-unavailable guard as a fallback for an
  untagged custom builder.
- **Adaptive quantile-errorbar idiom**: `er_style_vpc_observed_quantile_errorbar()`
  / `er_style_vpc_simulated_quantile_errorbar()` -- a point/errorbar per
  requested percentile (see [er_vpc()]'s `probs` argument), with the
  same adaptive x-position as the mean/errorbar default (`.vpc_bin` for
  a categorical `plot_by`, `x_median` -- computed alongside `x_mid` in
  `config$percentiles` -- for a numeric one); like the mean/errorbar
  pair, neither carries a `vpc_layout` tag. When more than one percentile is
  requested they currently overplot at the same x-position within a bin
  rather than being dodged apart -- dodging support is deferred to a
  future PR. Unlike the percentile-band idiom above, `config$percentiles`
  (and so this idiom) supports a categorical `plot_by` as well as a
  numeric one -- tagged `response_types = c("continuous", "count")`,
  `plot_by_types = c("continuous", "discrete")`; each builder still
  errors informatively without `config$percentiles` (continuous/count
  response only) as a fallback.

`er_vpc_add_simulated()` checks the observed and simulated builders'
`vpc_layout` tags against each other (`.check_vpc_layout_match()` in
`R/er-plot-style.R`) and errors if they disagree -- e.g. pairing a
builder that always plots at discrete bin locations with
`er_style_vpc_simulated_quantile_ribbon()`'s numeric midpoints would
otherwise silently plot the two layers at inconsistent x-positions for
the same bin. An untagged builder on either side skips this check --
the same opt-in treatment the `layer` tag gets -- which is why both the
mean/errorbar and quantile-errorbar idioms above are untagged: their
x-position family is chosen from the data at build time, not declared
statically. `probs` can't diverge between the two layers the way
`vpc_layout` still can, since it's set once on `er_vpc()` and read from
`object$group` by both `.layer_vpc_*()` functions.

The simulated layer's geoms are always added before the observed layer's,
so a simulated ribbon never buries the observed points/line.

### `er_vpc_theme()`

Mirrors `er_plot_theme()`'s "every argument defaults to `NULL`, leave
unchanged" accumulation design, scoped narrower to what a VPC actually
renders: `xlab`/`ylab`/`strata_lab` (`xlab` deliberately labels
`plot_by`, i.e. `object$group$label`, not `exposure` -- see the
"Gotchas" section), `title`/`subtitle`/`caption` and `xlim`/`ylim` (both
newly plumbed into `.build_vpc_plot()`'s single `ggplot2::labs()` call
and a `ggplot2::coord_cartesian()` call respectively -- a VPC is always
exactly one ggplot2 object, so unlike `er_plot_theme()` there's no
`patchwork::plot_annotation()` indirection needed), `theme_base`/
`theme_extra`, and `format_percent`/`format_number`. No
`color_discrete`/`fill_discrete`/`draw_key` equivalent exists: the
observed-vs-simulated colour/fill distinction uses the fixed, shared
`.vpc_source_levels` scale (see "Gotchas"), and no built-in VPC builder
wires up `draw_key` -- `+ ggplot2::scale_colour_manual(...)`/`+
theme()` on the built/returned ggplot2 object remains the escape hatch
for both.

### The `er_tte()` mini-grammar

`er_tte(data, time, event, stratify_by = NULL, conf_level = 0.95)` is a
third, separate mini-grammar (distinct from `er_plot()`/`er_vpc()`'s
exposure-vs-response coordinate system): a time x-axis,
survival-probability y-axis, built for Kaplan-Meier/survival-over-time
figures. Unlike `exposure`/`response` elsewhere in the package,
`time`/`event` accept arbitrary tidy-eval expressions (e.g. `status ==
2`), not just bare column names; `stratify_by` stays a bare column name,
matching every other stratification argument, and must be discrete --
same as `er_plot()`/`er_vpc()`'s own `stratify_by` (see "`stratify_by`
is discrete-only, everywhere"). `er_tte()` computes a
`survival::survfit()` Kaplan-Meier fit once (single-arm, or `~ strata`
when `stratify_by` is set), storing the raw fit and a tidy
per-event-time table (`time`, `n_risk`, `n_event`, `n_censor`, `surv`,
`lower`, `upper`, plus `strata` when stratified) on `object$km` for
every layer to read from, rather than recomputing it. `object$strata`
(`var`/`label`) mirrors `er_vpc()`'s own `object$strata`.

Five `er_tte_add_*()` layers, all singleton (a second call replaces the
first), each drawn via a builder matching the shared `function(data,
config, stratify, time, strata, theme, ...)` signature (the TTE-grammar
analogue of `er_style()`'s interface):

- **`er_tte_add_curve()`** -- the KM step curve + confidence band
  (`er_style_tte_curve_km()`, the default). A step-shaped ribbon has no
  built-in ggplot2 geom, so it's built from one `geom_rect()` per
  inter-event interval.
- **`er_tte_add_censor()`** -- censoring tick marks
  (`er_style_tte_censor_ticks()`), read straight off the KM table's
  `n_censor > 0` rows (a censoring-only row's `surv` value is already
  the curve's current step height).
- **`er_tte_add_risktable()`** -- a number-at-risk panel
  (`er_style_tte_risktable_text()`), stacked below the curve via
  `patchwork::wrap_plots(..., axes = "collect_x")` -- the one layer that
  changes `er_tte_build()`'s output from a plain ggplot2 object to a
  patchwork. Its own time breaks double as the curve panel's x-axis
  ticks so the two panels' shared x-axis lines up exactly.
- **`er_tte_add_summary()`** -- a corner-placed text/label annotation,
  mirroring `er_plot_add_summary()`'s design (including an independent
  `model`/`conf_level`/`summary_args`, unrelated to whatever model, if
  any, was passed to `er_tte_add_model()`). Its default style,
  `er_style_tte_summary_logrank()`, computes a log-rank test
  (`survival::survdiff()`) comparing survival across `stratify_by`'s
  levels; it draws nothing (rather than erroring) on an unstratified
  object, or one with fewer than 2 strata levels present in the data.
  Three further builders: `er_style_tte_summary_n()` (subject/event
  counts, model- and stratification-agnostic),
  `er_style_tte_summary_coefficients()`/`er_style_tte_summary_gof()`
  (read from `model`'s own [er_summary()] result -- both draw nothing
  when the layer is stratified, same restriction as their `er_plot()`
  counterparts). All four are tagged `er_style_tag(fn, layer =
  "tte_summary")` -- namespaced separately from `er_plot_add_summary()`'s
  own `"plot_summary"` tag, so a builder written for one grammar can't
  silently pass the tag check for the other (see "Gotchas").
- **`er_tte_add_model()`** -- a fitted parametric `S(t)` curve/ribbon
  overlay (`er_style_tte_model_line()`, the default -- tagged
  `er_style_tag(fn, layer = "tte_model")`, namespaced separately from
  `er_plot_add_model()`'s own `"plot_model"` tag; see "Gotchas"), via the
  [er_predict_survival()] generic (see "The model interface" above) --
  the one TTE layer that calls out to a caller-supplied model, mirroring
  `er_plot_add_model()`'s `keep_strata`/`predict_args` design. `model`
  may reference covariates beyond the strata variable; erplots fills any
  other covariate from the plot data with a reference value, reusing
  `R/er-plot-layer.R`'s own `.fill_reference_covariates()`/
  `.reference_value()` helpers. Strata membership is carried on
  `newdata` (a column named after `object$strata$var`), never implicit
  in `model` -- the values used are `stratify_by`'s own discrete levels
  (`stratify_by` is required to be discrete; see "`stratify_by` is
  discrete-only, everywhere" above).

`er_tte_build()` assembles a blank axes-only survival panel (time on x
from `object$time$limits`, survival probability on y from
`object$theme$ylim`, defaulting to `[0, 1]`) plus every present layer's
geoms, then `.polish_tte_labels()` retitles a stratified colour/fill
legend with `strata$label` (every builder's own colour/fill mapping uses
the stratum *level* label, not the original variable name, so this step
is what actually names the legend).

### `er_tte_theme()`

Mirrors `er_plot_theme()`/`er_vpc_theme()`'s "every argument defaults to
`NULL`, leave unchanged" accumulation design, scoped to what `er_tte()`
actually renders: `xlab`/`ylab`/`strata_lab`, `title`/`subtitle`/
`caption` (applied via a single `ggplot2::labs()` call on the curve
panel -- always the top-most panel even when the risktable panel is
stacked below it via `patchwork::wrap_plots()`, so no
`patchwork::plot_annotation()` indirection is needed the way
`er_plot_theme()` requires), `theme_base`/`theme_extra`,
`format_p`/`format_percent`, `draw_key`, and `height_curve`/
`height_risktable` (merged via `utils::modifyList()`, mirroring
`er_plot_theme()`'s `height_*` arguments).

`xlim` is the one argument that isn't purely cosmetic: it overwrites
`object$time$limits` directly (mirroring `er_plot_theme()`'s own `xlim`,
not `er_vpc_theme()`'s display-only version), since that field also
drives `er_tte_add_model()`'s default `time_grid` and
`er_tte_add_risktable()`'s default `times` -- both computed at
add-layer time, not lazily at build time, so `er_tte_theme(xlim = ...)`
must be called *before* those layers to affect their defaults. `ylim`,
by contrast, is purely cosmetic (a survival probability is always
modelled on `[0, 1]`; this only changes the display), stored on
`object$theme$ylim` (defaulting to `c(0, 1)`, set in `er_tte()`) rather
than touching any structural field.

### `er_plot_theme()`

Styles the plot without remapping which variable drives which aesthetic
(that's the builder's job). All arguments default to `NULL` ("leave
unchanged"), so repeated calls accumulate, each only touching the
arguments it supplies:

- `xlab`/`ylab`/`strata_lab` -- axis/legend labels (`strata_lab` errors
  if `stratify_by` wasn't set).
- `title`/`subtitle`/`caption` -- plot-level annotation.
- `xlim`/`ylim` -- exposure/response axis limits.
- `theme_base`/`theme_extra` -- plain ggplot2 theme objects (not
  functions); `theme_extra` fully replaces the default (panel border +
  bottom legend) rather than merging.
- `color_discrete`/`fill_discrete` -- discrete ggplot2 scale objects,
  applied wherever `colour`/`fill` means strata.
- `color_continuous`/`fill_continuous` -- continuous ggplot2 scale
  objects (validated against `"ScaleContinuous"`), applied wherever
  `colour`/`fill` means density (`fill_role = "density"`) or response
  value (`config$color_role == "response"`, a hook only a custom
  builder currently uses).
- `format_p`/`format_percent`/`format_number` -- label formatters.
- `draw_key` -- legend key glyph.
- `height_base`/`height_data`/`height_group` -- relative panel heights,
  merged via `utils::modifyList()`.
- `dodge_width` -- fraction of the exposure range used to separate
  strata within a dodged quantile layer (default `0.05`).

### Bundled example dataset: `erplots_data`

4,000 simulated subjects, one row each, generated by
`data-raw/erplots_data.R` (excluded from the build via `.Rbuildignore`),
documented in `R/data.R`. Columns:

- **Arms**: `dose_mg`/`dose_group` -- placebo + 4 active doses, ~800/arm.
- **Covariates**: `bodyweight_kg`, `age_years`, `sex`, `renal_function`.
- **Exposure** (three columns, from a simplified PK-flavored
  simulation): `auc_ss`, `cmax_ss`, `cmin_ss`.
- **Response** (five columns, each paired with the exposure column and
  modelling scenario it was built to exercise):
  - `biomarker_change` -- continuous, Emax on `auc_ss`.
  - `responder` -- binary, Emax on the logit scale on `cmax_ss`.
  - `adverse_event` -- binary, log-linear logistic regression on `auc_ss`.
  - `symptom_score` -- continuous, linear on `cmin_ss`.
  - `n_events` -- count, log-linear Poisson on `auc_ss`.
- **`study_id`** (`"Study 1"`-`"Study 4"`, 400/800/1200/1600 subjects) --
  administrative label, independent of dose/exposure/response, useful
  for subsetting to a smaller N that still spans the full dose range.

## Gotchas worth remembering

A handful of non-obvious implementation details that would bite a future
edit if forgotten:

- **`er_style_tag()`'s `layer` value is a flat namespace, checked by
  string equality only (`.check_style_layer()` in `R/er-plot-style.R`)
  -- a `er_tte_add_*()`/`er_plot_add_*()`/`er_vpc_add_*()` function
  never knows which grammar a tag "belongs to", only whether the string
  matches.** Every value is grammar-prefixed by convention (`plot_`/
  `vpc_`/`tte_`) precisely because the check itself can't tell grammars
  apart: `"tte_curve"`/`"tte_censor"`/`"tte_risktable"` are unique to
  `er_tte()`, and `"vpc_observed"`/`"vpc_simulated"` to `er_vpc()`, so no
  collision is possible there. `er_tte_add_model()`/`er_tte_add_summary()`
  mint their own `"tte_model"`/`"tte_summary"` values rather than reusing
  `er_plot_add_model()`/`er_plot_add_summary()`'s `"plot_model"`/
  `"plot_summary"` -- an earlier version shared the bare `"model"`/
  `"summary"` strings across both grammars (before either the `plot_`/
  `tte_` prefix convention or the `tte_model`/`tte_summary` split
  existed), which meant an `er_plot()` builder passed to
  `er_tte_add_summary()` (or vice versa) silently passed the tag check;
  for a builder whose body returns early before touching a formal
  argument the other grammar doesn't supply (e.g.
  `er_style_summary_pvalue()`'s `is.null(config$p_value)` guard), this
  produced a silent no-op instead of an error. Any new grammar-specific
  builder family should mint its own grammar-prefixed `layer` string
  rather than reusing one from a different grammar, unless the two
  genuinely share a signature and `config` shape.
- **`.build_vpc_plot()` gives the colour and fill scales identical, fixed
  `limits` (`.vpc_source_levels <- c("Observed", "Simulated")`, defined
  in `R/er-vpc-layer.R`).** Without this, a builder pair that mixes
  colour (e.g. `er_style_vpc_observed_quantile_line()`) and fill (e.g.
  `er_style_vpc_simulated_quantile_ribbon()`) for the observed/simulated
  distinction would have each scale train independently on the single
  level its own layer supplies, and both would independently assign the
  *first* hue in the default palette -- making observed and simulated
  render as the same colour despite being on different aesthetics. Any
  new VPC builder that maps a constant `"Observed"`/`"Simulated"` string
  to colour or fill should reuse `.vpc_source_levels` rather than typing
  the strings directly, so it stays in sync with this fix.
- **In VPC code, never reach for `exposure$label`/`exposure$limits`
  when the intent is "the plot's x-axis variable."** `plot_by` (not
  `exposure`) drives the VPC's x-axis, and the two only coincide when
  the caller didn't override `plot_by`. Use `object$group$label` for
  the axis label and `config$group_limits` (set in
  `.layer_vpc_observed()`, copied onto the simulated config the same
  way `config$breaks` already is) for anything that needs `plot_by`'s
  own numeric range, e.g. sizing a continuous-x error bar.

- **Any builder that draws its own randomness (e.g. jitter) must seed
  opt-in only, never automatically.** CRAN policy forbids a package
  managing the RNG seed without the user's consent -- no hard-coded
  literal (`set.seed(1234)`) and no auto-generated fallback either (an
  earlier fix for this drew a fresh `sample.int()` seed whenever the
  user didn't supply one, which was itself a form of always-on seed
  management nobody asked for; this was simplified away). The
  established pattern, used identically by
  `er_style_data_overlay()`/`er_style_data_boxjitter()`
  (`R/er-plot-style-data.R`), `er_style_group_boxjitter()`/
  `er_style_group_violinjitter()` (`R/er-plot-style-group.R`), and
  `er_style_model_spaghetti()` (`R/er-plot-style-model.R`): read a
  `seed` out of the builder's own `...` (`dots <- rlang::list2(...);
  seed <- dots$seed`, falling back to `config$seed` where a `.layer_*()`
  function also has an opinion, which today only happens for the
  data layer's overlay/panel jitter), default `NULL`, and only manage
  the seed when it's non-`NULL`. *How* to apply it splits into two
  cases: for a **lazily-evaluated** draw (e.g. `ggplot2::geom_jitter()`'s
  actual jitter happens at `ggplot_build()` time, not when the geom
  object is constructed), pass `seed` straight through to
  `ggplot2::position_jitter()`'s own `seed` argument -- wrapping the
  *construction* call in `withr::with_seed()` has no effect, since the
  random draw it would be scoping hasn't happened yet. For an
  **eagerly-evaluated** draw (e.g. `stats::runif()` called directly
  inside the builder body, as `.dodge_group_jitter()`/
  `er_style_group_boxjitter()`/`er_style_group_violinjitter()` do),
  `withr::with_seed(seed, ...)` around the draw itself works correctly,
  since the random values are produced immediately, not deferred.
  `withr` is a runtime `Imports` dependency (not `Suggests`) because of
  this second case.
- **Rotated-label `vjust`/`hjust` are swapped.** For `geom_label(angle =
  90)` text, `vjust` controls the *horizontal* offset relative to the
  anchor (0 = left, 1 = right) and `hjust` controls the offset *along*
  the now-vertical text. Used in the quantile `_vlines` builders'
  boundary labels (`R/er-plot-style-quantile.R`).
- **`position_jitterdodge()` has no `orientation` argument.** The group
  layer puts the discrete grouping variable on y and exposure on x (the
  opposite of what `position_jitterdodge()` assumes), so
  `er_style_group_boxjitter()`/`er_style_group_violinjitter()` compute
  their own dodge+jitter offsets via `.dodge_group_jitter()`
  (`R/er-plot-style-group.R`) rather than using it. Converting a `lvl`
  column to a factor before `as.numeric()` matters here -- calling
  `as.numeric()` on a plain character column coerces label text to `NA`.
- **A roxygen `@name`-only doc page (a conceptual topic with no function
  attached, e.g. `?er_style`) must not use `@param`.** `@param` makes
  roxygen2 emit a formal `\arguments` section; R-devel now NOTEs any Rd
  file that has `\arguments` without a matching `\usage` (caught on
  CRAN's Debian pretest, 2026-08-20, one submission after the version
  that passed win-builder/R-hub cleanly -- a newer R-devel build than
  either had checked against). Every other `@name`-only page in the
  package (`er_style_group`, `er_style_summary`, `er_style_data`,
  `er_style_quantile`, `er_style_model`, `er_style_vpc_observed`,
  `er_style_vpc_simulated`, `er_vpc`, `er_plot`, `er_model_interface`,
  `cut_quantile`) is fine because a real function immediately follows
  with `@rdname` pointing back at it, so roxygen2 generates a genuine
  `\usage` from that function's formals. `?er_style` alone documents a
  shared signature with no such function, so its argument list lives in
  a plain `@section Arguments:` (a markdown bullet list) instead.
- **A new `R/er-plot-style-*.R` file that calls `er_style_tag()` at its
  own top level needs `#' @include er-plot-style.R`.** `er_style_tag()`
  lives in `R/er-plot-style.R`; without the `@include` tag,
  `devtools::document()` won't guarantee it loads before a style file
  that calls it at load time (R sources `R/*.R` alphabetically by
  default, and `-` sorts before `.`).
- **`covr::package_coverage()` breaks `identical()` comparisons against
  a function object stashed in `.er_style_registry`
  (`R/er-style-registry.R`), even though the same comparisons pass under
  `devtools::test()`/`R CMD check`.** `.register_style_label()` captures
  a direct reference to a builder function as a side effect of the
  top-level `er_style_tag(fn, ..., label = ...)` call that runs once
  when the package loads. `covr` doesn't just source the whole package
  once with instrumentation baked in -- it loads the package normally
  first, then walks the namespace afterwards and reassigns each
  function's `body()` in place to an instrumented copy (inserting
  `covr:::count(...)` calls). That reassignment produces a *new*
  function object bound to the same name in the namespace, but doesn't
  touch objects elsewhere that already captured a reference to the old,
  pre-instrumented function -- and the registry is exactly such an
  object, since it grabbed its copy before covr's later swap. Any test
  doing `expect_identical(<resolved-from-registry>, some_builder)` (the
  "accepts a registered label string in place of style" tests, plus
  `er_style_labels()`'s own listing test) then fails under coverage,
  comparing a stale uninstrumented function against a freshly
  instrumented one looked up straight from the namespace -- 14 failures
  of exactly this shape were traced back to this on 2026-09-26. Every
  *other* `expect_identical(config$style, some_builder)` test in the
  suite is unaffected, because those resolve `style` through an ordinary
  default-argument expression (re-evaluated fresh from the namespace at
  call time), not a value captured early into a mutable registry. Fixed
  on 2026-09-26 via `.resolve_style_binding()` (`R/er-style-registry.R`),
  called from both `.lookup_style_label()` and `er_style_labels()`: a
  plain `getFromNamespace(name, "erplots")`-by-name re-resolution turned
  out not to work, since a built-in style is tagged via the
  self-reassignment pattern `x <- er_style_tag(x, ..., label = ...)`
  (correctly re-resolvable by name, once tagging completes) but the
  `?er_style_tag` docs' own worked example -- `build_data_density <-
  er_style_tag(function(...) {...}, ...)` -- tags an anonymous function
  assigned to an unrelated name, which no by-name lookup can recover.
  `.resolve_style_binding()` instead re-scans `environment(style)` (the
  namespace, for a built-in; the caller's own environment, for a custom
  builder) for whichever *currently* bound object still carries matching
  `er_style_layer`/`er_style_label` attributes, returning that instead of
  the possibly-stale stored reference. This works because covr's
  in-place swap copies `attributes(target_value)` onto the instrumented
  replacement, so the attribute pair survives even though function
  identity doesn't -- confirmed by reading `covr:::replacement()`'s
  source directly.
- **`er_plot()`/`er_vpc()` call `dplyr::ungroup()` on `data` (and, for
  `er_vpc()`, `sim`) internally.** A grouped or rowwise input tibble
  would otherwise break `.by = `-based `summarise()` calls and silently
  corrupt `.compute_corner_distance()`'s output. Don't remove this.
- **`Suggests: emaxnls (>= 0.1.1.9000)` is load-bearing on r-universe.**
  CRAN's `emaxnls` release doesn't register the `er_predict`/
  `er_simulate`/`er_summary` S3 methods; the version floor forces
  r-universe's resolver to fall through to `Remotes: djnavarro/emaxnls`
  instead of the CRAN release. Revisit this floor once a CRAN release of
  emaxnls actually registers those methods.
- **No deprecation shims.** erplots is GitHub-only/pre-CRAN, so renames
  are done as straight renames across `R/`, `tests/`, and vignettes, not
  soft-deprecated.

## Structure

- `R/er-generics.R` -- the model interface: `er_predict()`,
  `er_simulate()`, `er_summary()`, `er_predict_survival()` generics and
  their default methods.
- `R/er-plot-api.R` -- the `er_plot` object's core lifecycle only:
  `er_plot()`, `er_plot_build()`, and `print`/`plot` methods for the
  `er_plot` S3 class.
- `R/er-plot-add.R` -- the five pipeline verbs, `er_plot_add_model()`,
  `er_plot_add_summary()`, `er_plot_add_quantiles()`,
  `er_plot_add_data()`, `er_plot_add_groups()`.
- `R/er-plot-theme.R` -- `er_plot_theme()` and its `.check_theme_*()`
  validation helpers.
- `R/er-plot-layer.R` -- internal `.layer_*()` functions that assemble
  the configuration for each plot layer (this is where
  `er_predict()`/`er_simulate()`/`er_summary()` get called on the
  user-supplied model).
- `R/er-plot-build.R`, `R/er-plot-compose.R` -- internal
  plotting/layout machinery that turns layers into ggplot2 objects and
  composes them with patchwork.
- `R/er-plot-style-*.R` -- the pluggable `er_style_*()` partial builders
  (one file per component), plus `R/er-plot-style.R` (the
  shared-interface doc page, `?er_style`, which also holds
  `er_style_tag()` and its internal attribute readers/checker). See
  `?er_style` for the interface these builders share.
- `R/er-vpc-api.R`, `R/er-vpc-add.R`, `R/er-vpc-layer.R`,
  `R/er-vpc-build.R`, `R/er-vpc-style-observed.R`,
  `R/er-vpc-style-simulated.R`, `R/er-vpc-theme.R` -- the VPC
  mini-grammar, mirroring `er_plot()`'s own file split.
- `R/er-tte-api.R`, `R/er-tte-add.R`, `R/er-tte-layer.R`,
  `R/er-tte-style-{curve,censor,risktable,summary,model}.R`,
  `R/er-tte-theme.R` -- the `er_tte()` mini-grammar (see "The `er_tte()`
  mini-grammar" above). No `-build.R` split yet -- `er_tte_build()`
  still lives in `er-tte-api.R`.
- `R/utils-helpers.R` -- small internal helpers (including the
  binary-response-only `ci_clopper_pearson()`, `ci_t()`, `ci_poisson()`,
  `cut_quantile()`, `cut_exposure_quantile()`, the response-type
  detector `.detect_response_type()`) and the `globalVariables()`
  declarations for NSE.
- `R/data.R` -- roxygen documentation for the bundled `erplots_data`
  dataset (object lives in `data/erplots_data.rda`, generated by
  `data-raw/erplots_data.R`).

## Vignette structure

`vignettes/articles/` (pkgdown-only, not shipped -- see `.Rbuildignore`)
holds ten articles:

- `plot-binary.Rmd`, `plot-continuous.Rmd`, `plot-count.Rmd` -- worked
  examples of each layer, one per response type. Binary is the most
  detailed; the other two link back to it for response-type-agnostic
  content (model/summary/group layers).
- `plot-vpc.Rmd` -- the `er_vpc()` mini-grammar: observed/simulated
  layers, `plot_by`/`stratify_by`, the three visual idioms, theming, and
  troubleshooting plot legibility.
- `plot-tte.Rmd` -- the `er_tte()` mini-grammar: curve/censor/risktable
  layers, stratified curves (a discrete `stratify_by`, and binning a
  continuous covariate yourself via `cut_quantile()` first), the
  log-rank p-value annotation, the `er_tte_add_model()` overlay (using
  `ertte`), and `er_tte_theme()` (including the `xlim` call-order
  caveat).
- `design.Rmd` -- "The exposure-response plotting grammar": singleton/additive
  layer distinction, the stratification color/facet precedence rule, the
  response-type dispatch table, for the `er_plot()` grammar specifically
  (the title change from "Understanding the erplots grammar" makes this
  scope explicit -- `er_vpc()`/`er_tte()` have no equivalent conceptual
  overview article, since their own grammars are simple enough to cover
  in a couple of framing paragraphs at the top of `plot-vpc.Rmd`/
  `plot-tte.Rmd` instead). Short pointer sections into `theming.Rmd` and
  `extending.Rmd`.
- `theming.Rmd` -- "Theming exposure-response plots": one section per
  `er_plot_theme()` argument group. Scoped to `er_plot_theme()`
  specifically, matching `design.Rmd`'s scope -- `er_vpc_theme()`/
  `er_tte_theme()` are each covered by an inline "Theming" section
  within `plot-vpc.Rmd`/`plot-tte.Rmd` instead, proportionate to their
  smaller argument surface.
- `extending.Rmd` -- "Extending erplots: writing your own builder": what
  each `.layer_*()` function's `config` contains, a worked custom
  quantile builder, and a walkthrough of all five `er_style_tag()`
  arguments for `er_plot()` builders, plus two further sections covering
  `er_vpc()`/`er_tte()` builders specifically -- their own shared
  signatures (`function(data, config, exposure, response, theme, ...)`
  for VPC, notably missing `stratify`/`strata` since VPC stratification
  is facet-only; `function(data, config, stratify, time, strata, theme,
  ...)` for TTE), a worked custom builder for each (a diamond-marker VPC
  observed builder; a TTE curve builder adding a median-survival
  reference line), and the VPC-specific `er_style_tag()` arguments
  (`response_types`, `plot_by_types`, `vpc_layout`
  (`"categorical"`/`"continuous"`) -- a separate argument from the data
  layer's own `layout` (`"overlay"`/`"panel"`) -- and `marker_source`).
- `model-interface.Rmd` -- "Implementing the model interface", aimed at
  maintainers of *other* modelling packages (distinct audience from
  `extending.Rmd`): three self-contained toy model classes built from
  scratch (`toy_model`: single-coefficient GLM; `toy_emax`: multi-
  parameter `nls()` fit; `toy_survival`: exponential `survival::survreg()`
  fit, for `er_predict_survival()` and the `er_tte()` grammar's model
  overlay specifically) demonstrating each generic.
- `internals.Rmd` -- "The built plot object (internal structure)":
  documents `object$plot`/`object$output`'s shape (unexported, no
  stability guarantee) for the rare case where a hand patch on the built
  ggplot2/patchwork object is the only way to reach something a custom
  `style` builder can't. Opens with an explicit disclaimer that this is
  an implementation detail, not a public interface.

Keep `design.Rmd` and `extending.Rmd` in sync when the grammar changes
in a way that affects builders (e.g. a new `er_style_tag()` argument, or
a change to what a `.layer_*()` function puts in `config`) -- that kind
of detail belongs in `extending.Rmd`, `design.Rmd` should only point to
it.

## Conventions

- Use the base R pipe (`|>`), not the magrittr pipe.
- Follow the existing tidyverse-style conventions (dplyr/tibble/rlang/
  ggplot2/patchwork) already used throughout.
- Naming families: pipeline layer-adders are `er_plot_add_*()` (verbs);
  partial builders are `er_style_*()` (noun phrases naming the visual
  idiom, with the layer name as the second token), selected via each
  layer-adder's `style` argument; confidence-interval helpers are
  `ci_*()` (noun phrases naming the statistical method); internal
  helpers are prefixed with `.`. "Builder" remains fine as ordinary
  English prose for "a function you write to build geoms" -- only the
  actual API symbols use the `style` vocabulary.
- Never call a model-fitting function from this package. If a plot
  component needs something from the model, add or extend a generic in
  `R/er-generics.R` instead of reaching into model internals.

## Development workflow

- Document with roxygen2 (`devtools::document()`); Markdown roxygen is
  enabled (`Roxygen: list(markdown = TRUE)`).
- Run tests with `devtools::test()`; full checks with `devtools::check()`.
  The package should check cleanly (0 errors/warnings/notes).
- Tests live in `tests/testthat/`. Shared test fixtures (including a
  test-only `er_test_toy_model()` `lm`/`glm` wrapper, used so most tests
  don't depend on `erglm` being installed) live in
  `tests/testthat/helper-data.R`/`helper-toy-model.R`. A handful of
  genuinely erglm-specific tests (the Poisson fixture, and a dedicated
  sync-check file comparing `er_test_toy_model()`'s output against a
  real `erglm` fit) remain gated with `skip_if_not_installed("erglm")`.
  Builder-specific tests live in
  `tests/testthat/test-er-plot-style-{model,summary,quantile,data,group}.R`.
- Vignettes/articles live in `vignettes/articles/` and are built for the
  pkgdown site, not shipped with the package (see `.Rbuildignore`).
- Two skills in `.agents/skills/` (also excluded from the built package
  via `.Rbuildignore`) carry detailed, checklist-driven guidance for
  specific recurring tasks -- load the matching one before doing that
  task rather than relying on the summary here:
  - **`.agents/skills/write-roxygen-docs/`** -- what goes in a title vs.
    description vs. `@details`, how to calibrate documentation density,
    and how to keep roxygen comments user-facing (no agent/contributor
    material, no internal `.`-prefixed helpers, square-bracket
    cross-references). Use before adding a new exported function or
    editing an existing `@param`/`@returns`/`@details`/`@examples` block.
  - **`.agents/skills/write-news-entries/`** -- how to size and place a
    `NEWS.md` bullet, and the same-development-cycle carve-out for
    `## Bug fixes` entries. Use whenever adding or reviewing a `NEWS.md`
    entry.

## Keeping this documentation current

This file (`AGENTS.md`) should stay a lean, current-state reference --
if a change makes something above inaccurate, update it in place rather
than appending a note about the change.

Two companion files in `.agents/` (also excluded from the built package
via `.Rbuildignore`) carry the parts that don't belong here:

- **[.agents/HISTORY.md](.agents/HISTORY.md)** -- a condensed record of
  completed design decisions and their rationale (what was tried,
  rejected, and why), for context in future sessions. When you finish a
  piece of nontrivial design work, add an entry here rather than
  growing this file with "used to be X, now Y" narrative.
- **[.agents/PLAN.md](.agents/PLAN.md)** -- scoped-out future work and
  deferred/open items. When you finish something listed there, move its
  write-up into `HISTORY.md` and remove it from `PLAN.md` rather than
  marking it "done" in place.

`.agents/skills/` (see "Development workflow" above) holds task-specific
guidance rather than package-state facts, and doesn't need updating just
because the package's architecture changes -- only when the *task itself*
(how to write a NEWS entry, how to structure a roxygen block) changes.
