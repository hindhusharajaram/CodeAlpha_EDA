# CodeAlpha Data Analytics — Task 2: Exploratory Data Analysis

Exploratory Data Analysis (EDA) on **2,182 Hacker News comments** (`data/comments.csv`) collected from 5 discussion threads about AI-assisted coding.

## Project Structure

- `data/comments.csv` — Raw dataset (2,182 rows, 7 columns)
- `eda.ipynb` — Executed Jupyter notebook with analysis, visualizations, hypothesis test, and plain-English findings
- `requirements.txt` — Python dependencies
- `.gitignore` — Excludes `.venv/` and Python/Jupyter artifacts (keeps `data/`)
- `README.md` — Project overview and setup instructions

## Analysis Scope

1. **Five Research Questions** guiding the EDA
2. **Schema & Datetime Conversion** — dataset shape, column types, and converting `posted_time` to `datetime64`
3. **Exploratory Analysis** — comments per thread, comment length (characters & words), reply depth, most active authors, days since the first comment in each thread, and top non-stopword terms
4. **Hypothesis Test** — one-sided Mann-Whitney U test evaluating whether top-level comments (`depth == 0`) are longer than replies (`depth > 0`), including $p$-value, rank-biserial effect size, and limitations
5. **Data Issues & Anomalies** — audit of URL truncation, tree vs. chronological row order, naive timestamps, omitted removed comments, and extreme outliers

## Setup & Execution

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace eda.ipynb
```
