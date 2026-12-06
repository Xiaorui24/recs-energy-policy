# Household Energy Affordability and the Clean Energy Transition

**Evidence from the 2020 U.S. Residential Energy Consumption Survey (RECS)**

A co-authored graduate research project by Xiaorui Shi and Ruiyang Zhang, revised for policy research and reproducibility. The independent repository preserves the original project's history; the original course report remains available at https://xiaorui24.github.io/adv_final/.

**Status:** Revised analysis successfully rendered locally on December 6, 2026 (R 4.5.2). Reported HTML tables and exported CSV summaries were cross-checked; independent raw-data replication remains outstanding. The existing index.html is an archived course report, not a rendering of the revised analysis. Its numerical estimates must not be presented as updated results.

## Key findings from the revised local run

- 18,496 unique household records; no missing expenditure.
- XGBoost test RMSE: $862.22, versus $1,104.23 for the training-mean baseline (21.9% lower).
- 645 matched solar/non-solar pairs; observed annual expenditure difference: -$645.94 (not a causal estimate).
- Illustrative $1,293 per-person threshold: $902.25 million annual cost, $66.05 million sampling SE, 2.84 million positive-credit recipient households. Assumes full take-up and valid policy inputs (18,286 records; 210 excluded).
- Lowering the threshold to $1,000 increases estimated cost to $1.691 billion and recipients to 4.84 million.

These are outputs from the revised local run, not the archived course HTML. The revised report has not yet been published to GitHub Pages.

## Policy questions

- How accurately can housing, climate and demographic characteristics predict annual household energy expenditure?
- How does expenditure differ between matched households with and without on-site solar generation?
- How would hypothetical targeted energy assistance be distributed, and what are its illustrative fiscal costs under alternative designs?

## Analysis and safeguards

The revised Quarto report uses codebook-verified variables, explicit sample exclusions, a mean prediction baseline, common held-out model evaluation, nearest-neighbor matching with a caliper, paired permutation diagnostics, and survey-weighted policy microsimulation with 60 jackknife replicate weights. Prediction and matching are unweighted sample analyses. Solar comparisons are observational, not causal effects. The static simulation assumes full take-up and fixed consumption and prices.

The original unmatched and matched expenditure differences ($468 and $625) and the original subsidy total are not updated estimates; model specifications and sample definitions have changed. Do not reuse those numbers without clearly labeling their provenance.

## Repository structure

| Path | Purpose |
|---|---|
| analysis/final_project.qmd | Revised analytical report and executable R code |
| data/RECS/ | EIA public-use v7 CSV and original Excel codebook |
| analysis/outputs/ | CSV summaries and session information generated during rendering |
| index.html | Archived course HTML until a successful revised render is published |

## Reproduce locally

From the root of this repository, install R and Quarto (https://quarto.org/), then run in R:

```r
install.packages(c("tidyverse", "tidymodels", "MatchIt", "cobalt",
                   "here", "janitor", "glmnet", "ranger", "xgboost", "knitr"))
```

From Terminal in the repository root:

```bash
quarto render analysis/final_project.qmd --to html
```

The report is expected at analysis/final_project.html. Inspect the rendered report, warnings, balance diagnostics and generated CSVs before replacing the archived root index.html. A successful render is necessary but not sufficient for substantive validation.

## Data and interpretation

[2020 RECS public-use microdata and documentation](https://www.eia.gov/consumption/residential/data/2020/index.php?view=microdata). All costs are nominal 2020 USD. Household income is grouped and household size top-coded. The hypothetical policy is not an existing government program. This project is not an official EIA evaluation.

## Validation before publication

- Confirm sample exclusions and codebook checks against the raw v7 file.
- Confirm replicate-weight variance calculation against official EIA documentation.
- Inspect cross-validation warnings, common hold-out metrics and matching overlap/balance.
- Review policy eligibility, benefit caps, missingness and uncertainty.
- Update the writing sample using only newly verified outputs; publish the revised HTML only after review.
