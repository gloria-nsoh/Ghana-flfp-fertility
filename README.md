# The Relationship Between Female Labour Force Participation and Fertility in Ghana: A Time-Series Analysis, 2000–2024

**Student:** Gloria Nyamekye Nsoh
**Date:** 22 December 2026

## Question
How is female labour force participation associated with total fertility in Ghana over the years of 2000–2024?

## Data used
Annual World Bank indicators, 25 observations. See [data/README.md](data/README.md).

## Method
Descriptive statistics and graphs, Dickey-Fuller tests, Pearson and Spearman correlations, and simple regressions (levels and first differences) with Newey-West standard errors and Durbin-Watson. The results show association, not causation.

## Structure
- notebooks/ : analysis code
- data/ : raw data and sources
- outputs/ : figures and tables
- .github/workflows/ : runs the notebook on GitHub
- paper.pdf : final paper

## How to run
On GitHub: Actions > Run analysis > Run workflow.
On a computer: pip install -r requirements.txt, then open notebooks/analysis.ipynb and run all cells.

## Use of AI

 Claude suggested the statistical methods, drafted the Python notebook, the GitHub Actions workflow, `requirements.txt` and the technical README files, and helped me troubleshoot the GitHub upload. Relevant files: `notebooks/analysis.ipynb`, `.github/workflows/analysis.yml`, `requirements.txt`, `README.md`, `data/README.md`.

How I checked the code: I ran the notebook with GitHub Actions and the run completed successfully. I compared the 2000 and 2024 values in the output table with the World Bank data. I read through the notebook's steps and also conducted on the checks on the files output/tables if it matches my tables in my work.
After my paper work I uploaded it on cloud to point out gramatical errors for me so that i could rectify them.
