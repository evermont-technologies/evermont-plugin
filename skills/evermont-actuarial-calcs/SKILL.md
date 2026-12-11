---
name: evermont-actuarial-calcs
description: "Route professional property and casualty actuarial work through current authority, then run versioned Evermont calculations for loss development, rate indications, credibility, trends, on-leveling, reserving, GLM relativities, and rate pages. Use for broad actuarial assignments and any ratemaking or reserving computation."
---

# Evermont Actuarial Calculations

Use Evermont's versioned deterministic modules as the primary calculation
engine. They return software quality checks with each result. Retain the work
needed for qualified review. The user may have no actuary on staff: explain
each step in one line, state the basis of every number, and keep the reviewer
packet in mind from the first calculation (evermont-reviewer-packet skill).

**What counts as a cross-check.** An independent cross-check reaches the
same quantity by a different route: a second development-factor selection
(different averaging window or tail), a second trend fit (different window or
basis), a bridge from the prior filing's indication, or an external benchmark.
Running the pure-premium indication beside the loss-ratio indication is NOT
independent — with consistent inputs they are the same indication written two
ways. Agreement between them proves the inputs were used consistently, which
is worth showing, but it is a consistency check and must be labelled as one.

## Start material actuarial work

The domain map below identifies what kind of work is in scope; it is
not controlling authority.

1. Record purpose and intended users; jurisdiction, entity, and line/product;
   valuation, review, effective, and reporting dates; accounting/regulatory
   basis; materiality; and required reviewer.
2. Choose the closest domain below, then retrieve current controlling material.
   Verify it against live official sources, pin reporting-year
   editions, and keep exposure drafts separate from adopted standards.
3. Preserve data lineage, settings, assumptions, selections, alternatives,
   limitations, citations, warnings, and reproducibility metadata.
4. Cross-check material results by an independent method (defined above).
   Automated checks are review support, not independent actuarial review. A
   human accepts assumptions, confirms qualifications, signs opinions, and
   approves filings. Evermont does not predict or guarantee what a regulator
   will accept.

### Professional domains

- `professionalism` — Professionalism and engagement scope: Define responsibility, qualification, applicable standards, reliance, communication, and review.
- `pricing` — Pricing and product: Develop, implement, monitor, and document prospective P/C rates and rating plans.
- `reserving` — Reserving and claims liabilities: Estimate and review unpaid claims, uncertainty, recoverables, cash flows, and opinion support.
- `reinsurance` — Reinsurance and alternative risk: Analyze treaty economics, ceded results, recoverables, risk transfer, and program effects.
- `catastrophe` — Catastrophe and exposure management: Analyze catastrophe losses, concentration, policy terms, model output, and reinsurance interaction.
- `financial-reporting` — Statutory, GAAP, and tax reporting: Reconcile actuarial estimates to the governing reporting basis and period.
- `capital-erm` — Capital, solvency, and ERM: Evaluate regulatory and economic capital, risk appetite, aggregation, stress, and solvency.
- `predictive-modeling` — Predictive analytics and AI: Develop, validate, implement, and monitor models used in pricing, underwriting, or claims.
- `regulatory-filings` — Regulatory filings and market conduct: Prepare and review state-specific rate, rule, form, and supporting filings.
- `planning-portfolio` — Planning, portfolio, and transactions: Connect rates, reserves, mix, expenses, capital, and market assumptions to decisions.

## How to run any calculation

1. `capabilities_list` (family: "actuarial") or use the catalog below.
2. `capabilities_list` with `capability_id` — read the input contract
   carefully; modules take structured `input_data` plus optional `settings`.
3. `calculation_run` with the exact inputs (or a `source` document, below).
   For work on a filing, pass its `filing_id` and a stable `idempotency_key`: the
   run (module and hashes, never the inputs) goes on the filing's activity, which
   its AI-use answer relies on, and a retry with that key is not a second run.
4. Read `result.quality_checks`. A **failed** check stops the chain: do not
   feed that result into the next module; fix the input or ask the user. A
   **warning** continues, but is carried verbatim into the reviewer packet —
   never summarized away.
5. Save material results to the filing: build the exhibit workbook or memo
   (and a PDF copy where the state wants one) with your own tools and check
   each in with `document_checkin`; the raw result JSON goes in as
   `content_text`.

## Data readiness from uploaded files

Rate data lives in the spreadsheets the user uploaded, not in your context.
Do not retype it.

1. `filing_document_get` (list) — find the data file's `document_id`.
2. `calculation_run` with `source: {"document_id": "<id>", "sheet": "<name
   or index>", "header_row": 1}` and no `input_data` (or a partial
   `input_data` for the scalar inputs). Evermont reads the `.xlsx` / `.csv`
   from the filing, parses the table, and places it where the module expects
   it — pass `target` when the contract's `invocation.source_alternative`
   says the module has no default. The result's `source_used` records the
   document, sheet, row count and `content_sha256` for lineage.
3. Summarize and reconcile before you calculate. `experience-summary` turns a
   loss run or bordereaux into premium, losses, counts, loss ratio, frequency
   and severity by period (its `trend_points` feed `loss-trend`; its rows are
   the exhibit's years). Then `data-reconciliation`: tie those totals to the
   company's own financials (annual statement / Schedule P, general ledger, or
   the bordereaux summary the user names) with `control_source` stated; put
   the tie-out and any difference in the packet, together with the data
   limitations the reviewer must know: as-of date, what is excluded, how LAE is
   included, whether losses are paid or incurred. This is the first thing a
   reviewing actuary checks (ASOP 23). `trend-dates` then derives the
   experience and projected average dates from the effective date, policy
   term and rates-in-effect period — never estimate those by hand.
4. Treat profiling, mapping, cleaning, and dataset classification as one data
   readiness workflow. For a wide loss triangle, the sheet header must be the
   origin column (`accident_year`) followed by the development ages (`12`,
   `24`, `36`, …). Run `data-profiler`, confirm the proposed mapping, then
   run `data-cleaner` and pass the cleaned rows forward, collecting every
   `cleaned_rows` page by `next_cursor` first.
5. Confirm the carrier's field mapping and table purpose with the user before calculating.
6. Ask the user only for what the file does not contain: the valuation date
   of the claim data, the large-loss threshold, the catastrophe provision and
   its source, the reinsurance program, benefit or law changes in the period,
   the complement of credibility and its source, the premium trend basis, the
   target return and expense basis, effective dates.

## Typical rate-indication sequence

data-profiler → data-cleaner → experience-summary → data-reconciliation → triangle-builder (from the claim file) → trend-dates → premium-on-level → benefit-level-adjustment (if benefits or coverage changed) → premium-trend → catastrophe-load (cap large losses) → berquist-sherman (if case adequacy or settlement rates changed) → loss-development → loss-trend → catastrophe-load (excess and catastrophe loads) → reinsurance-net-cost (if reinsurance is a provision) → underwriting-profit-provision → expense-provision → credibility-complement → credibility-blending → rate-indication-exhibit → indication-sensitivity → overall-rate-indication → loss-cost-indication (consistency check) → class-relativities / minimum-bias-relativities / glm-relativities (if relativities change) → territory-relativities (if territories change) → severity-distribution → ilf-deductible (if limits or deductibles change) → off-balance → rate-page-builder → rating-algorithm → policy-rerating.

Every selection below is a judgment the reviewer will examine: record the
setting used, the alternatives considered and the reason, at the moment you
make it — the packet is built from these records, not reconstructed later.

- `premium-on-level` brings historical premium to the current rate level
  (`on_level_method`: parallelogram or extension of exposures; the policy
  term matters). Say what the premium is: `period_basis` `calendar_year`
  (the default; labels such as 2022 or CY2022) or `policy_year` (PY2022,
  which uses the rectangle geometry) — a label that does not match the basis
  is refused rather than guessed. A change that applied to every policy in
  force on its date (a mandated change) is `applies_to: all_in_force` on
  that rate change; the default is new and renewal business. Then
  `premium-trend`: where the exposure base is
  inflation-sensitive (amount of insurance, payroll, receipts) the average
  on-level premium drifts, so fit its trend and trend each period's on-level
  premium to the projected period. Set
  `exposure_base_inflation_sensitive` true or false — false records a zero
  trend on purpose; unstated is flagged for review. Its per-period
  `premium_trend_factor` feeds `rate-indication-exhibit`.
- `catastrophe-load`, first pass: cap each large loss at the selected
  `large_loss_threshold` **before** development and trending, so a shock loss
  does not distort the factors or the fit. The threshold comes from the user
  or the reinsurance program, never from you; the capped and excess amounts it
  returns are what you carry forward.
- `loss-development` on the capped losses. Its selections are what a reviewer
  verifies most: `factor_selection_method`, `last_n` (averaging window),
  `exclude_diagonals`, and the tail. Always decide the tail: `tail_factor`
  (an explicit selection) or `tail_method` (`inverse_power`, `exponential`
  or `bondy`, fitted on the selected factors; `tail_fit_from_age` fits only
  the settled part of the curve). Leaving both unset applies no tail, and the
  module warns when the oldest factor shows development is not finished. A
  tail factor is a judgment, not an output: the result's `tail_fit` and
  `tail_alternatives` (every method on the same factors) are what you show
  the reviewer beside the one used. A requested fit that cannot be produced
  is a failed `tail_fit_accepted` check — select a tail or another window,
  never carry those ultimates forward. Develop paid and incurred separately
  when both exist (`reserve-estimate` compares methods on the same factors
  and tail — give it the paid triangle for case outstanding development and
  the count triangles with a severity trend for frequency-severity, and set
  `claims_basis: claims_made` for report-year triangles so the result is
  labelled development on reported claims, not IBNR; `reserve-variability`
  ranges them on the same tail; `triangle-diagnostics` tests the triangle)
  and explain any difference. Say whether the losses include ALAE.
- `loss-trend` fits frequency and severity separately and reconciles them to
  the pure-premium trend; use several `fit_windows` and record `selected_trend`
  with the alternatives. Trend runs from each experience year's own average
  accident date to the projected policy period's average accident date —
  pass the whole `trend-dates` result as `period_dates` and the module
  returns `trend_factors_by_period`, one factor per year; `premium-trend`
  returns the same block for premium. State the dates and how the effective
  date and policy term produced them. Never compound per-year factors by
  hand: a result without `trend_factors_by_period` is flagged for review
  because the exhibit needs a factor per year.

- `catastrophe-load`, second pass: add the excess (non-modeled large-loss)
  load and the modeled catastrophe provision to the developed, trended capped
  losses (`capped_losses` / `excess_losses` from the first pass, `cat_provision`
  or `cat_load_ratio` from the cat-model or reinsurance support; the source
  is recorded, never assumed).
- LAE basis, stated once and applied consistently: `overall-rate-indication`,
  `loss-cost-indication` and `rate-indication-exhibit` all take the same four
  fields — `alae_included_in_losses`, `alae_ratio`, `ulae_treatment`
  (`loss_load` or `in_permissible_loss_ratio`) and `ulae_ratio` — and report
  a `lae_treatment` block showing what was applied where. Always pass them:
  left unstated, the modules assume ALAE is in the losses and ULAE is in the
  permissible loss ratio and flag the assumption for review. Never count ULAE
  both as a loss load and inside `expense-provision`.

- `underwriting-profit-provision` derives the profit and contingency load
  from the target return on equity, the premium-to-surplus ratio and the
  anticipated investment income, and reports the computed provision beside
  the one the company selected. Run it before `expense-provision` and feed
  its result in as the profit load. Where the state prescribes the
  derivation, the requirement row's `authority` says what must be shown;
  the difference between computed and selected is what you must explain.
- `credibility-complement` computes the complement with its formula on the
  record: `trended_present_rates` (the prior review's indicated and
  implemented changes, the loss and premium trends, the years between
  reviews) or `larger_group` (a related body's indication with its
  description). Its `credibility_blending_input` goes straight into
  `credibility-blending` together with a `full_credibility_standard`; record
  the `credibility_method`, the weight assigned and why that complement fits
  this book. The complement is a selection, not a default.
- `expense-provision` states the fixed expense ratio against the premium it
  was measured on (`fixed_expense_premium_basis`: `on_level` or
  `historical`) and trends it to the projected period: pass `expense_trend`
  with its source and either `expense_trend_years` or the expense data's
  average date and the projection date, plus `premium_trend` when the ratio
  was measured on untrended premium. The result's `fixed_expense_ratio` is
  then the trended ratio (`fixed_expense_ratio_untrended` is kept beside it);
  an unstated trend or basis is flagged for review.
- `rate-indication-exhibit` assembles the per-year exhibit the reviewer reads
  first from the chain's outputs — on-level premium and the premium trend
  factors by year, developed capped losses and the loss trend factors by
  year (pass the two modules' `trend_factors_by_period` blocks as
  `loss_trend_factors_by_period` and `premium_trend_factors_by_period`; each
  row records where its factor came from), the large-loss and cat loads, the
  LAE treatment, V / F / Q (`fixed_expense_ratio_trended` from
  expense-provision), credibility and complement — and returns the weighted
  loss ratio, indicated, credibility-weighted and selected change with the
  bridge and every step's formula. Put this exhibit in the packet; it is the
  deterministic version of what used to be assembled by hand in a workbook.
- `indication-sensitivity` re-runs the exhibit over the alternatives you
  considered — trend a point either way, the alternative tail or development
  selection, a different threshold, the other complement, full credibility —
  and reports the range. Put the table beside the selected change; a
  selection that moves the indication by more than five points needs its own
  support.
- `overall-rate-indication` (loss-ratio method, on the aggregates) must land
  on the same indicated change as the exhibit; then `loss-cost-indication`
  as the consistency check: with the same inputs they must agree, and a
  difference means an input was used inconsistently, not that one method is
  right. Label it a consistency check. The independent cross-checks are the
  alternative factor, tail and trend selections above (now as numbers from
  `indication-sensitivity`) and, when available, a bridge from the prior
  filing's indication.
- Class plans: `class-relativities` is one-way and needs each level's
  current relativity and claim count (credibility is in claims unless you say
  otherwise); `glm-relativities` needs the exposure or claim-count column
  (`weight_field`), returns every relativity with its confidence interval
  (`relativity_intervals`, `confidence_level`), reports dispersion and warns
  when a Poisson fit is overdispersed (`dispersion: pearson` rescales the
  standard errors), can hold the current plan fixed (`fixed_relativities` or
  an `offset_field` of prior relativities) so a single variable is refit
  against it, takes `continuous_factors` (or bands a numeric variable with
  `banding`, or fits a log or polynomial curve with `continuous_curve` and
  tabulates it at the deciles for a factor page), and with
  `holdout_fraction` gives the lift table a model reviewer asks for. `ilf-deductible` builds limit and
  deductible factors; state the ALAE treatment, any risk load, the policy
  limit for deductible credits, the severity trend and the censoring point —
  its `loadings_applied` check lists what was and was not applied.
- When relativities change, `off-balance` computes the off-balance factor
  from the in-force distribution and the current vs proposed relativity
  tables, so the overall change stays what the indication said, and hands
  `rate-page-builder` its `off_balance_factor` and the unrounded base rate.
  Give `rate-page-builder` and `policy-rerating` the in-force policies with
  their current relativities (or the `current_relativities` table) and a
  `segment` per policy: with a `cap_rule` they return the dislocation exhibit
  the reviewer asks for — policies and premium by change band before and
  after capping, `achieved_change` against `selected_change` with the
  shortfall in points and the premium given up, and the same by segment.
  Put that exhibit beside the selected change whenever a cap applies.
- **Adopting an advisory organization's loss costs instead of doing an
  indication?** That filing does not run this chain. Run
  `loss-cost-multiplier`: it derives the expected loss ratio from the expense
  and profit provisions, divides the loss cost modification factor by it to
  get the multiplier, reports the selected multiplier against the computed
  one, and handles the expense constant supplement. A modification factor
  other than 1.000 needs its own actuarial support.
- Raw claim data: when the upload is a claim listing rather than a finished
  triangle, `triangle-builder` builds the cumulative paid, incurred and count
  triangles by accident, policy or report period at the valuation date you
  state, and reports the partial age of the newest period; pass its
  `latest_diagonal_age_by_origin` to `loss-development` so a nine-month
  diagonal is interpolated, not treated as twelve. When paid and incurred
  development disagree, run `berquist-sherman` first (case-reserve adequacy
  and settlement-rate adjustments, with the severity trend you select) and
  develop the adjusted triangles.
- Benefit, coverage or law changes in the experience period:
  `benefit-level-adjustment` restates losses (or premium) to the current
  benefit level from the dated changes and their impacts, the way
  `premium-on-level` does for rate changes. State each change's source.
- Reinsurance as a provision: `reinsurance-net-cost` derives the net cost of
  reinsurance per layer (ceded premium less expected recoveries and ceding
  commission) as the ratio the indication takes; never type that ratio in.
- Limits and deductibles: `severity-distribution` fits and selects a severity
  curve from the ground-up losses (with truncation and censoring stated) and
  hands `ilf-deductible` its `distribution_for_ilf`, so factors above the
  observed losses rest on a fitted curve rather than on nothing; its
  threshold candidates support the large-loss threshold selection.
- Class plans without a GLM: `minimum-bias-relativities` balances several
  rating variables at once (Bailey's method) and shows the one-way
  relativities beside it; `territory-relativities` credibility-weights each
  territory toward its neighbours or region with the off-balance recorded.
- Proving the manual: `rating-algorithm` applies the filed algorithm (base
  rates, tables, order of operations, rounding, fees, minimum premium) to the
  in-force policies with a step trace; feed its `rerating_input` to
  `policy-rerating` and its result to `rate-page-builder` as `rated_policies`
  so the pages are checked against the engine instead of the user's premiums.
- Skip stages the user's data has already passed; chain outputs of one
  module into the next.


## Available modules

- `data-profiler` — Profile messy actuarial tabular data, infer field mappings, and flag QA issues.
- `data-cleaner` — Normalize tabular values and return the complete cleaned rows, a preview, transformation counts and data-quality checks for downstream calculations.
- `overall-rate-indication` — Calculate selected rate indication and selected-change bridge from premium, loss, expense, and PLR selections.
- `loss-development` — Select age-to-age factors, fit or select a tail factor, and develop cumulative loss triangles to ultimate with the tail and its alternatives disclosed.
- `credibility-blending` — Calculate credibility weights and blend company experience with complement indications.
- `policy-rerating` — Summarize current and proposed policy premiums (typed in or taken from a rating-algorithm result), aggregate change, impact distribution, and the capping dislocation exhibit (change bands before and after capping, per-segment leakage) in the same shape rate-page-builder reports.
- `premium-on-level` — Bring historical calendar-year (parallelogram) or policy-year (rectangle) earned premium to current rate level, or use extension of exposures, with per-period on-level factors and rate-level shares; rate changes may apply at renewal or to all in-force policies.
- `loss-cost-indication` — Calculate the indicated rate/loss cost by the pure premium method and reconcile it against the loss ratio method side by side.
- `loss-trend` — Fit frequency, severity, pure premium and ALAE trends (exponential/linear, multiple windows), credibility-weight the company fit with an industry trend, and project one-step or two-step (historical trend to the current cost level date, projected trend beyond) to a future average accident date with goodness-of-fit diagnostics.
- `expense-provision` — Derive the permissible loss ratio and expense provisions from variable expense, fixed expense, profit, contingency, and investment income inputs.
- `underwriting-profit-provision` — Derive the underwriting profit and contingency provision from the target after-tax rate of return, the premium-to-surplus ratio and the anticipated investment income, and report the computed provision beside the company selected one (the North Carolina FC-074/FC-112 Exhibit 4 chain).
- `loss-cost-multiplier` — Derive the expected loss ratio from the selected expense and profit provisions and divide the loss cost modification factor by it to produce the company loss cost multiplier, with the selected multiplier, the expense constant supplement and the implied rate level change (the North Carolina FC-112 Exhibit 2 derivation).
- `minimum-bias-relativities` — Fit relativities for two or more rating variables at once by Bailey's minimum bias iteration (balance, least squares or chi-square; multiplicative or additive) on a pure-premium or loss-ratio target, rebased to the base levels with the one-way relativities beside them, per-level balance ratios, fit statistics and optional credibility.
- `territory-relativities` — Credibility-weight each territory's indicated relativity toward a statewide, regional, neighbour or distance-weighted complement (inverse distance, exposure-weighted inverse distance or a Gaussian kernel; square-root credibility on claims, optional repeated smoothing), cap the change against current relativities, rebase to the base territory, and report the off-balance factor, every contributor's weight and a Moran's I spatial-autocorrelation diagnostic.
- `severity-distribution` — Fit lognormal, Pareto, exponential, gamma, Weibull and log-logistic severity curves to ground-up losses by maximum likelihood (truncated and censored likelihoods when a deductible or cap is stated), select by AIC, BIC or KS, and from the selected curve give limited expected values, excess ratios, ILFs, percentiles, large-loss threshold candidates and the distribution block the increased-limits module consumes.
- `class-relativities` — Compute one-way loss-ratio / pure-premium relativities by class, territory, or segment and rebalance them off-balance so the class plan stays revenue-neutral to the overall indication.
- `glm-relativities` — Fit a generalized linear model (Poisson frequency, Gamma severity, or Tweedie pure premium) to record-level data and return multiplicative rating relativities with confidence intervals, fit diagnostics and model-review outputs (dispersion-scaled errors, prior-relativity offsets or fixed factors, continuous variables linear, banded or as polynomial / log curves, a holdout lift table).
- `ilf-deductible` — Build increased limits factors from limited average severities (empirical from ground-up losses, a supplied LAS table, or analytic from a fitted severity distribution so limits above the data are priced), apply ALAE/ULAE and risk loadings step by step with severity-trend leverage and a censoring check, show fitted against empirical values where the data reach, and derive straight, franchise and disappearing deductible relativities (loss elimination ratios, unlimited or at a policy limit).
- `rating-algorithm` — Apply a filed rating algorithm (base rates, factor tables with interpolation, dollar steps, rounding where the manual rounds, expense fee, minimum premium) to one policy or a book with a step-by-step trace, book change and a block that feeds policy-rerating and rate-page-builder.
- `rate-page-builder` — Calculate proposed base rates and factor-table values, rounding drift, minimum premiums and capping/dislocation impacts; compare against supplied rating-algorithm premiums. Returns structured calculations for document creation, not formatted filing pages.
- `triangle-builder` — Build cumulative paid, incurred, claim-count and case-reserve development triangles from claim transactions or snapshots, with the valuation date, partial-period ages and every excluded record disclosed.
- `berquist-sherman` — Adjust reported and paid triangles for changing case-reserve adequacy and changing claim settlement rates (Berquist-Sherman) before development, with the average case outstanding, disposal ratios and every interpolation disclosed.
- `reserve-estimate` — Estimate ultimate claims and IBNR via chain ladder, Bornhuetter-Ferguson, Cape Cod, Benktander, expected-loss-ratio, case outstanding development and frequency-severity methods on reported, paid and count triangles, on an occurrence or claims-made basis, with a method comparison.
- `reserve-variability` — Quantify reserve uncertainty with the Mack closed-form standard error and an over-dispersed Poisson bootstrap, on the same factors and tail as reserve-estimate, producing reserve distributions and percentile ranges.
- `triangle-diagnostics` — Audit a loss triangle for development stability, calendar-year (diagonal) effects, paid-to-incurred consistency, and age-to-age volatility before relying on it.
- `catastrophe-load` — Cap large losses above a threshold, redistribute the excess as a non-modeled large-loss load, and blend in a modeled catastrophe provision to produce a loaded loss cost.
- `benefit-level-adjustment` — Restate historical losses or premium at the current benefit, coverage or law level: cumulative benefit index from each change's loss impact, the average index each period saw by occurrence, policy or in-force geometry, and the adjustment factor per period.
- `reinsurance-net-cost` — Price each excess layer and quota share by one premium route and one expected-loss route, net expected recoveries and ceding commission against the premium paid, and express the total as the net cost of reinsurance provision for the rate indication.
- `premium-trend` — Fit the trend in average premium at current rate level and trend each period's on-level premium to the projected policy period, for inflation-sensitive exposure bases.
- `credibility-complement` — Compute the complement of credibility — trended present rates or a larger related group — with the formula and inputs on the record, ready for credibility-blending.
- `rate-indication-exhibit` — Assemble the per-year overall indication exhibit: trended on-level premium, trended developed losses with large-loss, catastrophe and LAE loads, weighted loss ratio, expense and profit provisions, indicated, credibility-weighted and selected change with the bridge.
- `trend-dates` — Derive the average accident dates of the experience periods and the projected policy period from the effective date, policy term and rates-in-effect period, and the trend period between them.
- `experience-summary` — Aggregate a loss run, bordereaux or policy extract into earned premium, exposures, counts, paid and incurred losses, loss ratio, frequency and severity by period (and optional segment), with trend points ready for loss-trend.
- `data-reconciliation` — Reconcile one record per period against company control totals by field and tolerance; block incomplete comparisons, unmatched periods and differences beyond tolerance, and reject duplicate periods.
- `indication-sensitivity` — Re-run the rate indication exhibit over alternative selections (trend, development, loads, complement, credibility) and report each result beside the base with the range, so alternatives considered are numbers.
- `off-balance` — Compute the off-balance factor from current and proposed relativities across the in-force distribution so the overall change stays what the indication said, and the resulting unrounded base rate for rate-page-builder.

## Ground rules

- Inputs must come from real data (uploaded sources, user-provided figures) —
  state the basis for every number.
- Results are calculation evidence, not actuarial opinions; selections and
  judgment belong to a credentialed reviewer.
- A module's `quality_checks` are software checks on its own inputs and
  arithmetic. They are not a review of whether the method, data or selections
  suit this book; say so wherever they are quoted.
- The CAS Capability Model is a coverage taxonomy, not production authority.
- Do not use exam-prep notes as authority for professional work.
- Distinguish facts, calculations, assumptions, and professional judgment;
  also distinguish estimated, selected, booked, carried, opined, filed, and
  regulator-accepted values.
