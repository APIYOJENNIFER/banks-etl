# Banks ETL

Banks ETL is a Python pipeline that extracts bank market capitalizations from an archived Wikipedia table, converts the figures from US dollars to British pounds, euros, and Indian rupees, and loads the results into CSV and SQLite.

This project was completed for IBM’s [Python Project for Data Engineering](https://www.coursera.org/learn/python-project-for-data-engineering) course, part of the [IBM Data Engineering Professional Certificate](https://www.coursera.org/professional-certificates/ibm-data-engineer) on Coursera.

## Setup

Use Python 3.12 or later. The extraction step requires internet access to the Internet Archive. From the repository root, create a virtual environment and install the project dependencies.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install .
```

## Run the pipeline

```sh
python banks_project.py
```

1. **Extract** bank names and market capitalizations in billions of US dollars from the archived Wikipedia table.
2. **Transform** the figures using the rates in [`exchange_rate.csv`](exchange_rate.csv). The script rounds the converted amounts to two decimal places.
3. **Load** the results into a CSV file and the `Largest_banks` SQLite table. The script prints all rows, then prints bank names and USD market capitalizations for banks valued above USD 200 billion.

## Generated files

| File | Contents |
| --- | --- |
| `Largest_banks_data.csv` | Bank names and market capitalizations in billions of USD, GBP, EUR, and INR |
| `Banks.db` | SQLite database containing the `Largest_banks` table |
| `code_log.txt` | Timestamped progress messages for each run |

Each run overwrites the output CSV, replaces the `Largest_banks` table, and appends to the progress log.
