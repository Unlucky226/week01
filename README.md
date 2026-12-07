# Project 1 — EDA on the Rotterdam Breast Cancer Dataset

Exploratory analysis of 2,982 women treated for primary breast cancer in Rotterdam, 1978–1993, asking whether a survival model built on this data would be worth having and what would go wrong if someone built one carelessly.

No model is built here and nothing is imputed. Problems are recorded with the action I would take.

## Files

| File | What it is |
|---|---|
| FINDINGS.md | 18 numbered findings across Dataset, Data Quality, Target, Relationships, Risks and Next Steps. **Start here.** |
| project1_eda.ipynb | The analysis. Runs top to bottom on a fresh kernel. |
| rotterdam_local_copy.csv | The exact file used, in case the upstream mirror moves. |

## The dataset

2,982 women who had primary breast cancer surgery at the Erasmus MC / Daniel den Hoed Cancer Center between 1978 and 1993, followed to a cut-off in the mid-1990s. Longest follow-up 7,043 days (19.3 years). One row per patient; pid is unique.

Published as a reference dataset for survival modelling by:

> Royston P, Altman DG (2013). *External validation of a Cox prognostic model: principles and methods.* BMC Medical Research Methodology 13:33. https://doi.org/10.1186/1471-2288-13-33

It ships as the rotterdam dataset in the R survival package (Therneau). The notebook reads the Rdatasets CSV mirror:

    https://raw.githubusercontent.com/vincentarelbundock/Rdatasets/master/csv/survival/rotterdam.csv

**Licence:** the R survival package is LGPL (≥ 2); the Rdatasets mirror is GPL-3. Both permit reuse with attribution, given above.

**Privacy:** de-identified. No name, date of birth or address — only a surrogate pid.

## Columns

Known at surgery, and the only legitimate features: year, age, meno, size, grade, nodes, pgr, er, hormon, chemo.

Recorded afterwards, and excluded from any feature set: rtime, recur, dtime, and death (the target).

Not data: rownames (an R export artefact) and pid.

That split is the central finding of the analysis — the three strongest apparent predictors of death all sit in the second group.

## How to run

Python 3.9+ and network access.

    pip install pandas numpy matplotlib seaborn jupyter
    jupyter notebook project1_eda.ipynb

Then Kernel → Restart & Run All. About 30 seconds, 12 figures.

Verified on Python 3.13.9, pandas 3.0.5, numpy 2.3.5, matplotlib 3.11.0, seaborn 0.13.2. The first cell prints the versions in use.

To run offline, point DATA_URL at rotterdam_local_copy.csv.

## Reproducibility

Runs clean top to bottom on a fresh kernel; no cell depends on anything defined later. SEED = 42 is set in the setup cell — the only stochastic operation is scatter jitter in §4.2. Data loads from a documented URL with the exact file committed as a fallback. The raw frame is never modified; derived columns go to separate frames and every subset states its filter.

## Known limitations of the data

Tumour size arrives pre-binned into three text bands, so diameter is unrecoverable. Grade is recorded as 2 or 3 only. HER2 status, now a primary treatment determinant, predates the data and is absent. Treatment protocols are those of 1978–1993, so nothing fitted here should reach a contemporary clinic without external validation.
