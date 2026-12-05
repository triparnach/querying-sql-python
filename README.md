# Querying with SQL & Python: Chinook Music Store

A beginner data-analysis project using Python, SQLite, SQL, and Pandas to explore sales from the Chinook sample music store. The notebook inspects the database schema, answers three business questions, and visualizes invoice revenue by country.

## Questions explored

- Which 10 tracks have the highest units sold?
- Which billing country has the highest invoice revenue?
- Which sales representative has the highest associated invoice revenue?

## Project files

- notebooks/chinook_analysis.ipynb — executed notebook with SQL, DataFrames, explanations, results, and chart
- data/Chinook_Sqlite.sqlite — local sample database (not included in Git)
- requirements.txt — Python packages used by the notebook

## Setup on Windows

Open PowerShell in this project folder and run these commands one at a time:

    python -m venv .venv
    .\.venv\Scripts\Activate.ps1
    python -m pip install -r requirements.txt

Download the [Chinook SQLite database](https://github.com/lerocha/chinook-database/blob/master/ChinookDatabase/DataSources/Chinook_Sqlite.sqlite) and save it as data/Chinook_Sqlite.sqlite. Then start Jupyter from the project folder:

    python -m notebook

In the browser, open notebooks/chinook_analysis.ipynb and run the notebook cells from top to bottom. Python's built-in sqlite3 module connects to the database; no separate SQLite server is needed.

## Roadmap project

[roadmap.sh: Querying with SQL & Python](https://roadmap.sh/projects/querying-sql-python)
