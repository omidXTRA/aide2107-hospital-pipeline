# AI use log

**Tool Used:** Google Gemini

**Scope:** Dataset selection, Tasks 1–4 implementation (Google Colab), explainability commentary, and presentation drafting.

---

## 1. Dataset Selection & Project Planning

* **Prompt:** "Review the AIDE2107 term project requirements and recommend Kaggle datasets that have at least 5,000 rows, 8+ columns, realistic data quality issues requiring cleaning, a clear classification or regression target, and sensitive attributes for fairness and k-anonymity analysis."

* **What the AI gave:** Suggested four candidate Kaggle datasets (including *Hospital Operations Dataset (Unclean)*), compared classification vs. regression targets (`Readmission_Within_30_Days` vs. `Length_of_Stay`), and outlined the required GitHub repository structure.

* **What I changed:** Selected *Hospital Operations Dataset (Unclean)* with binary classification on `Readmission_Within_30_Days`, and verified the dataset license and availability manually on Kaggle and Google Classroom.

* **How I checked it:** Opened the Kaggle page to confirm row count (5,075 raw rows), column count, academic license, and ensured no other group had registered it on the shared sheet.

---

## 2. Task 1 — Data Extraction & Profiling (Google Colab + Drive)

* **Prompt:** "Write Python code in Google Colab to mount Google Drive, create the `data/raw/`, `data/staging/`, and `data/curated/` folders, save an unchanged copy of `hospital_operations_dataset.csv` [corrected: the original prompt said `hospital_operations_unclean.csv`] to `data/raw/`, and generate a data profile (shape, data types, missing values, duplicates, and categorical value counts)."

* **What the AI gave:** Provided Drive mounting code, folder creation logic, and pandas profiling snippets (`shape`, `dtypes`, `isnull().sum()`, `duplicated().sum()`, and `value_counts()` for object columns).

* **What I changed:** Updated `raw_filepath` and `project_dir` to match my actual Google Drive directory path.

* **How I checked it:** Ran the notebook cells in Google Colab and inspected the printed outputs, confirming 5,075 raw rows, 75 duplicate `Patient_ID`s, whitespace/casing inconsistencies, and missing values in `Gender` and `Department`.

---

## 3. Task 2 — Data Cleaning, Validation Checks & Row-Tracking (ETL)

* **Prompt:** "Based on our profiling output (75 duplicate `Patient_ID`s, inconsistent casing/whitespace in `Gender`, `Severity`, `Admission_Type`, `Day_of_Week`, and `Readmission_Within_30_Days`, plus missing values in `Gender` and `Department`), write a Task 2 ETL script that cleans the data into `data/staging/`, builds a row-tracking table, runs at least three automated `assert` validation checks, and exports a model-ready `data/curated/` table."

* **What the AI gave:** Provided a cleaning script using `.str.strip()`, `.str.title()`, `pd.to_datetime()`, `drop_duplicates(subset=["Patient_ID"])`, age range filtering (0–120), `Unknown` imputation for missing categories, 4 `assert` statements, a row-tracking DataFrame, and curated feature preparation (encoding target to 0/1, extracting `Visit_Month`, dropping `Patient_ID` and `Visit_Date`).

* **What I changed:** Reviewed the line-by-line logic (including `Visit_Month` extraction and dropping `Patient_ID` for KVKK compliance) and verified that no unexpected columns remained null.

* **How I checked it:** Executed the cell in Colab, confirmed all 4 `assert` checks passed without error, and verified the generated `hospital_staging.csv`, `hospital_curated.csv`, and row-tracking table.

---

## 4. Task 3 — Model Training, Pipeline & Baseline Comparison

* **Prompt:** "Write a scikit-learn script for Task 3 that loads `data/curated/hospital_curated.csv`, performs a stratified 80/20 train/test split before any preprocessing to prevent data leakage, builds a `ColumnTransformer` pipeline (median imputation for numeric features, most-frequent imputation + OneHotEncoder for categorical features), and compares a `DummyClassifier` baseline against a balanced `RandomForestClassifier` using Accuracy, Precision, Recall, F1-Score, and ROC-AUC."

* **What the AI gave:** Provided the full modeling pipeline, evaluation helper function, and comparison table code, plus an explanation of `stratify=y`, `Pipeline` leakage prevention, and `class_weight="balanced"`.

* **What I changed:** Kept the core pipeline and ran it on our curated dataset (4,000 train / 1,000 test rows), then reviewed the classification report to understand the class imbalance impact.

* **How I checked it:** Verified train/test shapes (`(4000, 20)` and `(1000, 20)`) and checked that the Random Forest (F1 = 0.0736, ROC-AUC = 0.5237) outperformed the baseline (F1 = 0.0000, ROC-AUC = 0.5000) on imbalanced-data metrics.

---

## 5. Task 4 — Explainability (Permutation Importance, SHAP & Commentary)

* **Prompt:** "Write Task 4 explainability code using Permutation Importance (ROC-AUC scoring) for global feature importance and `shap.TreeExplainer` for three individual test-set predictions (one True Negative, one True Positive, and one False Negative). Then help draft a concise commentary evaluating whether the explanations make clinical sense and what they cannot tell us."

* **What the AI gave:** Provided the permutation importance plot code, SHAP local explanation extraction for the three selected test cases, and a structured draft commentary tailored to our exact model outputs.

* **What I changed:** Replaced placeholder values with our actual Colab outputs (e.g., `Severity` +0.0279, `Disease` +0.0188, `Day_of_Week` +0.0114, and the three SHAP case probabilities: 0.312, 0.578, and 0.381) and edited the commentary for clarity and report length.

* **How I checked it:** Cross-checked every feature name, probability, and SHAP value in the commentary directly against the Colab notebook output.

---

## 6. Presentation Transcript (Tasks 1–4)

* **Prompt:** "Draft a concise ~5.5-minute spoken presentation transcript covering Tasks 1 through 4 using our exact dataset statistics, ETL steps, model comparison metrics, and XAI findings, leaving time for my partner to present Task 5."

* **What the AI gave:** Generated a slide-by-slide spoken script covering Tasks 1–4 with transitions to Task 5.

* **What I changed:** Adjusted phrasing to match my speaking style and aligned the slide cues with our group's presentation deck.

* **How I checked it:** Timed a read-through to ensure it fits within the 10-minute total group presentation limit and verified all numbers against our Colab outputs.

---

## 7. Task 5 — Ethics, Privacy and Security

**Tool Used:** Perplexity Computer (Claude model)

* **Prompt:** "Analyse the code and dataset in the zip in detail and compare them with what the instructor asks for in the PDF." Then: "Without touching my teammate's work, do Task 5 and fill in what is required."

* **What the AI gave:** A new notebook `notebooks/Task5_Ethics_Privacy_Security.ipynb` that (1) rebuilds the Task 3 Random Forest with the same settings, (2) computes fairness tables by `Gender` and age group, (3) computes *k* for `Age` + `Gender` + `Department`, generalises the data in four steps until *k* = 6 and retrains the model, (4) stores a SHA-256 fingerprint of the raw file, (5) lists the removed columns for KVKK. It also drafted `docs/threat_map.md`, `docs/datasheet.md`, `docs/model_card.md`, the comment cells in the notebook and a draft paragraph for the report.

* **What I changed:** TODO

* **How I checked it:** TODO

---

## 8. Fixes to Tasks 1–3 and Task 5

**Tool Used:** Claude (Anthropic)

* **Prompt:** "task 1-2-3 de buludğun hatarı düzeltip aynı dosyayı bana geri ver" and "attığım task 5 i debuna göre düzeltip bana geri ver" (after an earlier review request; paste that prompt too). Claude also wrote the Task 4 comment cell and assembled the final folder.
* **What the AI gave:** Corrected `Untitled0.ipynb` (raw copy, cleaning, checks, CV tuning). Task 5 adapted to the new data and model: file paths, missing ages, `Month` column, raw-file fingerprint, comments and docs updated with new numbers.
* **What I changed:** TODO
* **How I checked it:** TODO

---

## 9. Presentation script update

**Tool Used:** Claude (Anthropic)

* **Prompt:** "transcript te 5 yok galiba"
* **What the AI gave:** Added a Task 5 section to `Transcript.docx` and updated the Task 1–4 numbers to match the corrected pipeline.
* **What I changed:** TODO
* **How I checked it:** TODO
