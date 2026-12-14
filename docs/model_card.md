# Model Card — 30-Day Readmission Classifier

## Model details

- **Type:** Random Forest (scikit-learn `RandomForestClassifier`), 200 trees, `min_samples_leaf=100`, `class_weight="balanced"`, `random_state=42`. Settings chosen by 5-fold cross-validated F1 on the training set (0.238); leaf size 100 is the largest value searched.
- **Preprocessing (inside one `Pipeline`):** median imputation for numeric columns; most-frequent imputation and one-hot encoding for categorical columns.
- **Built by:** AIDE2107 term project group, Istanbul University, 2026–2027 Fall Term.
- **Code:** `notebooks/Untitled0.ipynb` (Tasks 1–4) and `notebooks/Task5_Ethics_Privacy_Security.ipynb`.
- **Versions used for the reported numbers:** Python 3.12, pandas 2.2.2, scikit-learn 1.6.1. Other scikit-learn versions can give slightly different numbers.

## Intended use

- **Intended:** a course exercise showing an end-to-end pipeline — cleaning, training, explaining and auditing a model.
- **Not intended:** clinical decisions, discharge planning, insurance or any decision about a real person. The model is trained on synthetic data and performs only slightly better than random guessing.

## Data

- **Source:** Hospital Operations Dataset (Unclean), Kaggle, CC0 licence, fully synthetic. See `datasheet.md`.
- **Input:** 18 features from `data/curated/hospital_curated.csv` (demographics, disease, severity, admission type, resource use, hospital capacity, month and weekday).
- **Target:** `Readmission_Within_30_Days` (1 = Yes, 0 = No); 13.8% positive.
- **Split:** 80% train (4,000 rows) and 20% test (1,000 rows), stratified on the target, done before any preprocessing.

## Performance (test set, 1,000 rows, 138 real readmissions)

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| Baseline (always "No") | 0.862 | 0.000 | 0.000 | 0.000 | 0.500 |
| Reference (always "Yes") | 0.138 | 0.138 | 1.000 | 0.243 | 0.500 |
| Random Forest | 0.643 | 0.173 | 0.420 | 0.245 | 0.560 |

The Random Forest flags 335 patients and finds 58 of the 138 readmissions. Its F1 is practically the same as answering "Yes" for everyone.

## Fairness (test set)

| Group | N | Real readmissions | Flagged | Recall | ROC-AUC |
|---|---|---|---|---|---|
| Female | 466 | 57 | 146 | 0.456 | 0.598 |
| Male | 500 | 77 | 180 | 0.390 | 0.517 |
| Other | 17 | 2 | 4 | 0.500 | 0.700 |
| Unknown | 17 | 2 | 5 | 0.500 | 0.633 |
| Age 0–17 | 88 | 11 | 29 | 0.455 | 0.590 |
| Age 18–39 | 265 | 42 | 89 | 0.357 | 0.514 |
| Age 40–64 | 331 | 35 | 101 | 0.457 | 0.596 |
| Age 65+ | 316 | 50 | 116 | 0.440 | 0.559 |

Male patients are flagged more often but found less often than Female patients. Other and Unknown are too small to judge. No significance test was done.

## Explanations (Task 4)

Permutation importance ranks `Severity` (0.018 ± 0.015), `Length_of_Stay` (0.009 ± 0.011) and `ICU_Required` (0.005 ± 0.008) highest. The spread is as large as the values or larger, so the ranking is uncertain.

## Privacy

- `Patient_ID` and `Visit_Date` are not model inputs.
- `Age` + `Gender` + `Department` give *k* = 1. On the generalised table (*k* = 6) the model scores F1 0.246 and ROC-AUC 0.574.
- Without `Age` and `Gender` it scores F1 0.239 and ROC-AUC 0.564.

## Limitations and risks

- **Very weak predictive power:** ROC-AUC 0.56; it misses 80 of 138 readmissions and most of its alarms are false.
- **Synthetic data:** nothing transfers to a real hospital.
- **Missing causes:** no comorbidities, medication, discharge conditions or social factors.
- **Test set seen before:** earlier versions of the project were evaluated on the same test rows.
- **Single split** for test scores; no confidence intervals.
- **Small groups:** fairness cannot be judged for Other and Unknown gender.

## Recommendation

Do not deploy. Use only as a teaching example.
