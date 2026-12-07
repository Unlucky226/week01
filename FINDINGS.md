# FINDINGS — Rotterdam Breast Cancer Dataset

**Dataset:** rotterdam, 2,982 patients × 16 columns, Rotterdam tumour bank, surgeries 1978–1993.
**Notebook:** project1_eda.ipynb · **Source and licence:** README.md

**Question:** would it be worth building a model that predicts survival after breast cancer surgery, using only what is known on the day of surgery?

**Answer:** yes, but a careless attempt would score well and be worthless. The file reports zero missing values while hiding 981 un-run assays as zeros; its three strongest apparent predictors are post-surgery outcomes; and its most striking trend — fifteen years of improving survival — is an artefact of follow-up length.

Each finding: **what is true** → why it matters → what I would do.

---

## Dataset

**1. Only 11 of the 16 columns are known when a prediction would be made.** One row is one patient at surgery plus her entire later follow-up: rtime, recur, dtime and death are all recorded afterwards, and nothing in the file marks them as such. I would split the schema in code into baseline and post-surgery lists and never let the second group reach a feature matrix.

**2. The column rownames is an export artefact, not data.** It runs 1–2,982 but is out of order, so it indexes an earlier sort of the same table; left in, it is a unique identifier a tree model will memorise. Drop it at load time, and treat it as a warning to check provenance on every column.

**3. The cohort is narrower than "breast cancer": one Dutch centre, 1978–1993, and only two differentiation grades.** Grade is recorded as 2 or 3 only — the dataset documentation defines no wider scale — so the data cannot speak to well-differentiated tumours at all. State the applicable domain on any model and refuse to score outside it.

## Data quality

**4. Zero missing values across all 47,712 cells, which is misleading rather than reassuring.** No NaN, no blanks, no "?" or "NA" strings. A 1978–93 hospital cohort with a complete receptor assay on every patient is not plausible, so an analyst who runs isna().sum() and moves on carries hundreds of fabricated measurements into the model. Treat "no missing values" in clinical data as a prompt to hunt for sentinels.

**5. The 588 pgr = 0 and 393 er = 0 readings are un-run assays recorded as measurements.** The assay plainly reports low values — 1, 2 and 3 fmol/l all occur — yet the zero bar stands 14× (pgr) and 11× (er) above the density immediately above it, and the two zeros co-occur in 258 patients against 78 expected by chance, 3.3×. Recode them to missing with a "receptor measured" flag and treat receptor status as positive / negative / not assessed. Do not impute a concentration: a patient whose assay was never run is not the average patient.

**6. The 1,436 nodes = 0 readings look identical and are genuinely real — telling these apart from finding 5 is the core of this audit.** Node-negative is a common surgical finding and the most prognostic value in the column. A blanket "zeros are missing" rule would destroy the dataset's best feature. Leave nodes untouched.

**7. Tumour size arrives pre-binned as three unequal text bands (≤20, 20–50, >50 mm), so diameter is unrecoverable.** Size is among the strongest prognostic variables in breast cancer and the gap between a 21 mm and a 49 mm tumour is now invisible. Encode as an ordered categorical — the ordering is real information — and record the loss as a limitation.

**8. 43 patients have recur = 0 while their recurrence clock stops a median of 521 days before their survival clock, and all 43 died.** Survival can be confirmed from a registry long after a patient stops attending clinic, which is what happened; the dataset documentation notes this same group. So recur = 0 means "not observed to recur", not "did not recur". Flag these rows and model survival instead, which is reliably ascertained.

## Target

**9. The label death is unusable without a time window: the same cohort reports 42.7% or 26.5% mortality depending only on the definition.** death = 0 means "had not died when the study stopped looking", and that window runs from 36 days to 19.3 years. Define the target as 5-year mortality on the 2,837 patients observable that long, reporting the 145 (4.9%) exclusions — or better, model the (death, dtime) pair with a survival model.

**10. Pooled dtime looks near-symmetric (skew 0.16) because it is two different quantities averaged together.** For the 1,272 who died it is a survival time (median 1,538 days, skew 0.91); for the 1,710 censored it is an administrative date difference (median 3,219 days, skew 0.13). The medians sit 1,681 days apart and the pooled shape describes nobody. Never transform or model pooled dtime; keep event and time separate.

## Relationships

**11. Only two baseline features carry real signal: nodes (r = 0.32) and size (r = 0.27).** Mortality runs 27.5% → 44.6% → 64.7% → 76.0% across the standard nodal bands, and 29.8% → 50.0% → 69.7% across the size bands. Everything else is weak — age 0.14, meno 0.13, grade 0.12, pgr −0.07, er 0.04, chemo 0.02 — so a model here is largely a nodal-and-size model. Note that size is dropped silently from any correlation matrix because it is stored as text; encode it before trusting such a matrix. Engineering log1p(nodes) lifts the nodal correlation to 0.362, confirming the effect is multiplicative.

**12. Age has r = 0.137 with death and is strongly U-shaped: 46.4% mortality at 20–35, 34.9% at 45–55, 68.8% at 75+.** Young breast cancer is aggressive and the elderly die of competing causes, so a single linear coefficient averages a falling and a rising branch into nothing — a correlation filter would discard a real predictor. Keep age as a spline or binned term, and do not select features on linear correlation in this dataset.

**13. Both treatment flags appear to increase mortality, which is confounding by indication.** Hormonal therapy 42.1% → 46.9%, chemotherapy 42.2% → 44.5%; but treated patients arrived with a mean of 5.7 and 4.2 positive nodes against 2.3 and 2.4. Therapy was given because prognosis was poor. Keep both as prognostic features — a clinician's decision encodes real information — but never report an unadjusted treatment effect from this cohort.

## Risks

**14. Leakage: the three strongest correlates of death are post-surgery columns.** rtime (−0.63), recur (+0.58) and dtime (−0.55) all beat every baseline feature, and recur alone splits mortality 13.3% versus 70.9% — but it happens years after the prediction would be made. *Mitigation:* hard-code the baseline feature list and add a test that fails if any follow-up column reaches the feature matrix.

**15. The target is defined in terms of a feature.** death records whether dtime is a death date or a censoring date, and rtime equals dtime exactly for 1,421 of the 1,464 patients who never recurred. *Mitigation:* dtime may enter only as the time component of a survival target; rtime is excluded entirely.

**16. There is a timestamp, so a random split both wastes it and leaks.** Year of surgery correlates −0.96 with available follow-up, so random folds share follow-up-length information across train and test. The naive r(year, death) of −0.249 collapses to −0.036 once a fixed 5-year horizon is imposed: the apparent era effect is administrative censoring, not better medicine. *Mitigation:* split chronologically — train pre-1988, validate 1988–90, test 1991–93 — and never use year as a feature.

**17. Rare strata will be stranded by a careless split.** The N3 nodal band holds 267 patients, hormon = 1 only 339, chemo = 1 580, and 1978–80 just 23 between them. Performance on the highest-risk group — the one that matters most clinically — would rest on a handful of cases. *Mitigation:* stratify on nodal stage and the treatment flags; pool pre-1984 into one era; report per-stratum metrics with intervals.

**18. Transportability: nothing fitted here should be used on patients today.** The protocols predate trastuzumab, aromatase inhibitors and modern taxane regimens, and HER2 status — now a primary treatment determinant — is not a column in this file. *Mitigation:* present any model as a historical-cohort benchmark, state the absent variables, and require external validation before any clinical claim.

## Next steps

1. Build the baseline-only feature matrix; drop rownames; add the leakage test from risk 14.
2. Recode pgr = 0 and er = 0 to missing with a measured flag; leave nodes alone.
3. Define the target as 5-year mortality on the 2,837 observable patients, with a Cox model on the full cohort as comparison.
4. Set up chronological validation, stratified on nodal stage and treatment flags.
5. Establish the benchmark to beat: nodal stage and size alone. Finding 11 suggests this will be hard to improve on, and knowing that before training stops a complicated model being mistaken for a good one.

## What this dataset is not

It is not boring — the structural problems above are substantial. But nor does it hold a large untapped signal: nodal involvement, size and grade do most of the work, which is what the published literature on this cohort reports. The main contribution of this EDA is identifying the four ways a model could *appear* to beat that ceiling without doing so — leakage from follow-up columns, an unwindowed target, administrative censoring read as a treatment trend, and un-run assays read as measurements.
