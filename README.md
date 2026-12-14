# AIDE2107 Term Project: 30-day readmission pipeline

| Student | Number |
| :---- | :---- |
| OMID SHOJAEI | 5003250027 |
| AHMET RASİM TAŞKIR | 5003250028 |

Data: [Hospital Operations Dataset (Unclean)](https://www.kaggle.com/datasets/diyashrivastava12/hospital-operations-dataset-unclean), CC0, **synthetic**.

## Run

**Colab:** put this folder at `MyDrive/AIDE_Project`, open `notebooks/Untitled0.ipynb` (Tasks 1–4) and then `notebooks/Task5_Ethics_Privacy_Security.ipynb`. First run `%pip install -r /content/drive/MyDrive/AIDE_Project/requirements.txt` in a new cell, restart the session, then Run all in each notebook.

**Local:** `pip install -r requirements.txt`, then run both notebooks from `notebooks/` (replace the Google Drive paths in `Untitled0.ipynb` with local ones).

Use the pinned scikit-learn version: newer versions give different Random Forest results.

## Structure

- `data/raw/` original file  
- `data/staging/` cleaned data  
- `data/curated/` model table and anonymised version  
- `notebooks/` Tasks 1–4 and Task 5  
- `docs/` datasheet, model card, threat map, result tables, figures  
- `prompts.md` AI use log