# The Relationship Between Female Labour Force Participation and Fertility in Ghana: A Time-Series Analysis, 2000–2024

**Author:** Gloria Nyamekye Nsoh
**Date:** 22 December 2026

## Question
How is female labour force participation associated with total fertility in Ghana over 2000–2024?

## Data
Annual World Bank indicators, 25 observations. See [data/README.md](data/README.md).

## Method
1. Data checks and descriptive statistics
2. Time-trend plots and scatter plot
3. Dickey–Fuller unit-root tests (levels, first and second differences)
4. Pearson and Spearman correlations (levels and first differences)
5. Simple OLS regressions with Newey–West standard errors and Durbin–Watson statistic

The results describe association, not causation.

## Structure
- `notebooks/analysis.ipynb` – the full analysis
- `data/` – raw data and documentation
- `outputs/` – figures and tables created by the notebook
- `.github/workflows/analysis.yml` – runs the notebook on GitHub

## How to run
**On GitHub:** open the **Actions** tab → **Run analysis** → **Run workflow**. Download `results` from the finished run.

**On your computer (Python 3.12):**
```
pip install -r requirements.txt
jupyter notebook notebooks/analysis.ipynb
```
Then choose *Restart and Run All*.

## Use of AI (LLM) assistance
Claude (Anthropic) drafted the Python notebook, the GitHub Actions workflow, `requirements.txt`, and the technical README files.
How I checked the code: _[to be completed by the author]_
