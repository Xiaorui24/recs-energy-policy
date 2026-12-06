# Household Energy Affordability and the Clean Energy Transition

**Evidence from the 2020 U.S. Residential Energy Consumption Survey (RECS)**

A co-authored graduate research project by Xiaorui Shi and Ruiyang Zhang, revised for policy research and reproducibility. The independent repository preserves the original project's history; the original course report remains available at https://xiaorui24.github.io/adv_final/.

**Status:** Revised source committed on the methodology-review branch; full R/Quarto execution and validation pending. The existing index.html is an archived course report, not a rendering of the revised analysis. Its numerical estimates must not be presented as updated results.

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
