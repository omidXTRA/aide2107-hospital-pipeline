# Report text: "Ethics, privacy and security"

**Fairness.** We compared test-set results across `Gender` and four age groups. Recall is 45.6% for Female and 39.0% for Male patients, although Male patients are flagged more often (36.0% vs 31.3%). Across age groups recall ranges from 35.7% to 45.7%. Other and Unknown gender (17 test rows each) are too small to judge. The model is weak for every group, so small gaps are not proof of fairness.

**Re-identification.** With `Age` + `Gender` + `Department`, *k* = 1 (494 unique patients). Age groups alone were not enough. With three age groups and merged small gender and department groups, *k* = 6 with no rows removed. ROC-AUC changed from 0.560 to 0.574 and F1 from 0.245 to 0.246, which is within noise. If the visit month is also known, *k* is 1 again.

**Security.** `docs/threat_map.md` lists a privacy risk, a security risk and a counter-measure for seven pipeline steps. A SHA-256 fingerprint detects changes to the raw file.

**KVKK.** The data is synthetic, so it holds no real personal data; a real version would contain health data (special category, Article 6). We removed `Patient_ID` and `Visit_Date`.

**Documentation.** `docs/datasheet.md` and `docs/model_card.md`.
