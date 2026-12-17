# INJIVA Pandas Sales Intelligence
# INJIVA Pandas Sales Intelligence
 
**Assessment reference:** INJIVA-DS-DA-PANDAS-001 - Advanced Retail Sales Intelligence, Data Quality Engineering, Financial Analytics and Git/GitHub Version Control
**Author:** Enos Tafa
 
## Purpose
ZimTech Retail Holdings (a fictional Zimbabwean electronics retailer) keeps its sales in a Python dictionary.
This project turns that dictionary into a validated, cleaned, tested and documented Pandas pipeline and answers one
management question: *which city, product category and salesperson should be prioritised for investment?*
No charts or visualisation libraries are used; results are Pandas tables, CSV files and a written report.
 
## Project structure
```
injiva-pandas-sales-intelligence/
|-- data/          generated CSV outputs (cleaned_sales, rejected_records, data_quality_report, summaries ...)
|-- notebooks/     sales_analysis.ipynb  (Stages 1-11 with outputs)
|-- src/           source_data.py, validation.py, cleaning.py, analytics.py, pipeline.py
|-- tests/         test_sales_pipeline.py (39 automated tests)
|-- reports/       management_report.md
|-- pytest.ini, requirements.txt, .gitignore, README.md
```
 
## Installation
Requires Python 3.10 or newer and Git.
```bash
git clone https://github.com/enostafa/injiva-pandas-sales-intelligence1.git
cd injiva-pandas-sales-intelligence1
python -m venv .venv
# Windows (PowerShell):  .venv\Scripts\Activate.ps1
# macOS / Linux:         source .venv/bin/activate
pip install -r requirements.txt
```
 
## How to run
| Task | Command |
|---|---|
| Run the full pipeline and regenerate every CSV | `python -m src.pipeline` |
| Run the automated tests | `python -m pytest -v` |
| Open the notebook | open `notebooks/sales_analysis.ipynb` in VS Code or JupyterLab and Run All |
 
## Key design decisions
* The original dictionary (`src/source_data.py`) is never modified; cleaning works on a copy and originals are kept in `Original_*` columns.
* Invalid records are rejected with a reason (never silently dropped) and saved in `rejected_records.csv`.
* Missing unit prices are **not** imputed. Negative and zero quantities are excluded pending manual review.
* Non-ISO dates are read as DD/MM/YYYY using explicit formats.
* Overall margin = total gross profit / total net revenue (not an average of margins).
* Masvingo has no sample rows; this is treated as missing data, not zero sales.
 
## Limitations
Only 20 transactions (17 valid) in January 2026; each salesperson works in one city only; margins are gross margins.
See `reports/management_report.md` for the full discussion.
 
## Version control
Managed with Git/GitHub. Cleaning work was developed on `feature/data-cleaning` and merged through a Pull Request.
