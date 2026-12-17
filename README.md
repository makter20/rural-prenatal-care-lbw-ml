# Prenatal Care Timing and Low Birthweight Among Rural U.S. Births

A machine learning approach to targeting prenatal services in rural areas.

**Author:** Mahmuda Akter, M.S. Computer Science, The University of Texas at Austin<br>
**Course:** Case Study in Machine Learning, Fall 2026

## Overview

Rural mothers have fewer hospitals and providers nearby, which makes it harder to start prenatal care early. This project uses CDC birth data on almost 2 million rural U.S. births to study how the timing of prenatal care relates to low birthweight (LBW, under 2,500 g), and then uses machine learning to rank rural areas by their need for prenatal services.

## Research questions

1. **RQ1:** Is having no prenatal care, compared with first-trimester care, associated with low birthweight among rural U.S. births, after accounting for mother's age and payment source?
2. **RQ2:** Which rural areas most need mobile clinics, travel nurses, or telehealth?

## Key results

- Births with no prenatal care had **3.42 times the odds of LBW** compared with first-trimester care (95% CI 3.34 to 3.51), after adjusting for mother's age and payment source.
- The finding held under every way of handling privacy-suppressed counts (OR 3.11 to 3.64) and after adding region (OR 3.33).
- Gradient boosting performed slightly better than logistic regression (AUC .596 vs .594; PR-AUC .129 vs .126, chance = .085). Prenatal care timing was the most important birth-level feature.
- **7 of 18 rural areas** were high priority, and 5 stayed high priority at every cutoff. South Atlantic and West South Central areas had the most LBW births linked to no prenatal care.

![Adjusted odds ratios](figures/fig4_adjusted_odds_ratios.png)

![Priority level and suggested service by area](figures/fig8_priority_and_service.png)

## Data

| Source | Use |
|---|---|
| CDC WONDER Natality, expanded (2018, 2019, 2022, 2023) | Grouped counts of all births and LBW births |
| NCHS 2013 Urban-Rural Classification | Selects rural counties (Micropolitan and NonCore) |
| County Health Rankings 2024 | Physicians, uninsured, child poverty, income, broadband, population |
| HRSA primary care Health Professional Shortage Areas | Shortage scores and whole-county shortage areas |

COVID-19 years (2020 and 2021) were excluded. The final sample has 1,995,114 births in 2,641 groups across 18 rural areas (9 Census Divisions x 2 rural tiers). See [data/README.md](data/README.md) for file details.

## Methods

**RQ1: statistical analysis**
- Binomial GLM (logistic regression on grouped counts), each group weighted by its number of births
- Adjusted for mother's age group and payment source
- Sensitivity analysis for suppressed counts (CDC WONDER hides counts of 1 to 9): fill with 0, 5, or 9, or drop suppressed groups
- Region check adding Census Division and rural tier

**RQ2: machine learning and area ranking**
- Logistic regression baseline and gradient boosting (scikit-learn), with 4 birth-level and 7 area-level features
- Grouped, stratified 5-fold cross-validation; AUC, PR-AUC, precision, recall, F1, and permutation importance
- Estimated LBW births linked to no prenatal care in each area by comparing predicted risk with and without first-trimester care
- Built a 0 to 100 access index from 6 area measures and used simple rules to assign priority and a suggested service
- Robustness checks: rank-average index, leaving out one measure, and 40th and 60th percentile cutoffs

![Study design](figures/fig1_study_design.png)

## Repository structure

```
notebooks/   rural_prenatal_lbw_analysis.ipynb  (full analysis, sections 1 to 7)
paper/       final research paper (PDF)
figures/     Figures 1 to 9 from the paper
results/     output tables (descriptive stats, odds ratios, model performance, area ranking)
data/raw/    input data files (see data/README.md)
```

## How to run

1. Open `notebooks/rural_prenatal_lbw_analysis.ipynb` in Google Colab.
2. Put the input files from `data/raw/` (plus the HRSA file, see `data/README.md`) in one Google Drive folder.
3. Set `path` in cell 1.3 to that folder.
4. Run **Runtime > Run all**.

Package versions used: see `requirements.txt`.

## Limitations

- Results show association, not cause.
- LBW is common among births with no care, so the odds ratio overstates the relative risk (crude rate ratio 2.92).
- Suppressed counts and grouped data limit precision; the 18 areas are larger than counties.
- Model AUC is about .60, and service matches come from simple rules, not tested program results.

## Paper

[Prenatal Care Timing and Low Birthweight Among Rural U.S. Births (PDF)](paper/Akter_2026_Prenatal_Care_Timing_and_Low_Birthweight.pdf)
