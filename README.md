# Female LaLonde Dataset — NSW AFDC Women (1975–1979)

> **Companion website:** Coming soon

---

## Overview

This repository contains the **Female LaLonde dataset** (`NSW_AFDC_CS.csv`), derived from the **National Supported Work (NSW) Demonstration** for women receiving Aid to Families with Dependent Children (AFDC). It is a benchmark experimental dataset widely used in causal inference, program evaluation, and labour economics research.

The NSW program was a transitional, subsidised work experience programme targeting hard-to-employ individuals across eight U.S. cities (Atlanta, Chicago, Hartford, Jersey City, Newark, New York, Philadelphia, and Oakland/San Francisco). Participants were **randomly assigned** to treatment or control groups between 1975 and 1979.

The female AFDC sample is one of four NSW target groups and is the basis of the canonical **"Female LaLonde" dataset**, used to benchmark observational methods against experimental ground truth.

**Key reference:**
> Calonico, S. & Smith, J. (2017). *The Women of the National Supported Work Demonstration.* Journal of Labor Economics, 35(S1), S65–S97.

---

## File

| File | Description | Rows | Columns |
|------|-------------|------|---------|
| `data/NSW_AFDC_CS.csv` | Full cross-section dataset (Calonico–Smith build) | 2,250 | 25 |

---

## Variable Codebook

### Treatment & Sample Indicators

| Variable | Type | Description |
|----------|------|-------------|
| `treated` | Binary | 1 = NSW treatment group, 0 = control |
| `lalonde` | Binary | 1 = in the original LaLonde (1986) sample |
| `sample_dw` | Binary | 1 = Dehejia–Wahba sample (non-zero re74; assigned Jan–Dec 1976) |
| `sample_early` | Binary | 1 = Early RA sample (assigned anytime in 1976) |
| `psid1` | Binary | 1 = PSID-1 comparison group (female household heads, age 20–55, non-retired, 1975–79) |
| `psid2` | Binary | 1 = PSID-2 comparison group (PSID-1 subset receiving AFDC in 1975) |

### Demographics

| Variable | Type | Description |
|----------|------|-------------|
| `age` | Continuous | Age at baseline (years) |
| `educ` | Continuous | Years of education completed |
| `nodegree` | Binary | 1 = no high school degree (educ < 12) |
| `married` | Binary | 1 = married at baseline |
| `black` | Binary | 1 = Black |
| `hisp` | Binary | 1 = Hispanic |
| `nchildren75` | Continuous | Number of children in 1975 |
| `afdc75` | Binary | 1 = received AFDC in 1975 |
| `moa` | Continuous | Month of random assignment (coded relative to January 1978 = 0; negative = before) |

### Pre-Treatment Earnings (Real 1982 USD)

| Variable | Description |
|----------|-------------|
| `re74` | Earnings in "1974" period (months 13–24 before random assignment) |
| `re75` | Earnings in calendar year 1975 |
| `zero74` | 1 = zero earnings in the re74 period |
| `zero75` | 1 = zero earnings in 1975 |

### Post-Treatment Earnings (Real 1982 USD)

| Variable | Description |
|----------|-------------|
| `re76` | Earnings in calendar year 1976 |
| `re77` | Earnings in calendar year 1977 |
| `re78` | Earnings in calendar year 1978 |
| `re79` | Earnings in calendar year 1979 |
| `redif` | Earnings change: re79 − re75 |

---

## Analytical Samples

Three subsamples are defined within the dataset via indicator variables:

| Sample | Variable | N (total) | Treatment | Control |
|--------|----------|-----------|-----------|---------|
| LaLonde (1986) | `lalonde == 1` | 1,602 | 800 | 802 |
| Dehejia–Wahba | `sample_dw == 1` | 1,040 | 526 | 514 |
| Early RA | `sample_early == 1` | 564 | 285 | 279 |

### Benchmark Treatment Effects (OLS, outcome = re79)

| Sample | ATE Estimate | Std. Error |
|--------|-------------|------------|
| LaLonde | $821 | $308 |
| Dehejia–Wahba | $789 | $330 |
| Early RA | $1,247 | $465 |

---

## Quick Start

### R

```r
df <- read.csv("data/NSW_AFDC_CS.csv")

# LaLonde sample only
lalonde <- subset(df, lalonde == 1)

# Simple OLS treatment effect (outcome: re79)
lm(re79 ~ treated + age + educ + nodegree + married + black + hisp + re74 + re75,
   data = lalonde)
```

### Python

```python
import pandas as pd

df = pd.read_csv("data/NSW_AFDC_CS.csv")

# LaLonde sample only
lalonde = df[df["lalonde"] == 1]

print(lalonde["treated"].value_counts())
print(lalonde[["re74", "re75", "re78", "re79"]].describe())
```

### Stata

```stata
import delimited "data/NSW_AFDC_CS.csv", clear

keep if lalonde == 1

reg re79 treated age educ nodegree married black hisp re74 re75
```

---

## Citation

If you use this dataset, please cite the original source:

```
Calonico, S. & Smith, J. (2017). The Women of the National Supported Work Demonstration.
Journal of Labor Economics, 35(S1), S65–S97. https://doi.org/10.1086/694587
```

The NSW data were originally collected and analysed in:

```
LaLonde, R. J. (1986). Evaluating the Econometric Evaluations of Training Programs
with Experimental Data. American Economic Review, 76(4), 604–620.
```

---

## License

The dataset is derived from public research data. See the Calonico & Smith (2017) paper for provenance details. This repository is provided for academic and research use.

---

## Related Resources

- [Calonico & Smith (2017) — Journal of Labor Economics](https://doi.org/10.1086/694587)
- [LaLonde (1986) — American Economic Review](https://www.jstor.org/stable/1806062)
- Companion website: *Coming soon*
