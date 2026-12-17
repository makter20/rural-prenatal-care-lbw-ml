# Data

All data are public. Files in `raw/` are the exact inputs the notebook reads.

| File | Source | Notes |
|---|---|---|
| `Natality-bw-expanded.csv` | CDC WONDER Natality, expanded ([wonder.cdc.gov](https://wonder.cdc.gov/natality-expanded-current.html)) | All births, grouped by Census Division, 2013 urbanization code (5 and 6), trimester prenatal care began, payment source, and mother's age (9 groups); years 2018, 2019, 2022, 2023 |
| `Natality-lbw-expanded.csv` | CDC WONDER Natality, expanded | Same grouping, births under 2,500 g only |
| `NCHSURCodes2013.txt` | NCHS 2013 Urban-Rural Classification Scheme for Counties | Fixed-width county file |
| `analytic_data2024.csv` | County Health Rankings & Roadmaps 2024 | County-level measures |
| `BCD_HPSA_FCT_DET_PC.csv` | HRSA Health Professional Shortage Areas, primary care | **Not included** (about 49 MB). Download the primary care HPSA detail file from data.hrsa.gov and save it with this name. |

CDC WONDER suppresses counts of 1 to 9 to protect privacy. The notebook fills them with 5 in the main analysis and tests 0 and 9 in the sensitivity analysis.
