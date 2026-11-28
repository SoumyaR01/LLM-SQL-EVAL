# IPL Text-to-SQL Evaluation

A small benchmark for evaluating how well language models translate questions about IPL matches into SQLite queries. The project builds a database from IPL match and ball-by-ball data, asks models for SQL through OpenRouter, runs the SQL, and compares each result with a saved expected result.

## Project contents

- `db.py` - builds `ipl_2021_2024.db` from the source CSV files, filtering matches to 2021-2024.
- `schema.sql` - database schema included in the text-to-SQL prompt.
- `schema_extractor.py` - prints the database schema and sample rows, and refreshes `schema.sql`.
- `golden_dataset.csv` - questions, expected SQL, and expected results used by the main evaluation.
- `golden_dataset_generator.py` and `make_golden_dataset.py` - generate the hard-tier `golden_hard.csv` from the database.
- `main.py` - queries the configured OpenRouter models and writes detailed results to `eval_results.csv`.
- `first_test.py` - sends one question to one model and prints its SQL response.
- `evaluator.py` - compares generated query results with the expected results.
- `model_openrouter_slug.py` - model names and OpenRouter model IDs used by the evaluation.

## Requirements

- Python 3.10 or later
- An OpenRouter API key for `main.py` and `first_test.py`
- The IPL complete dataset CSV files for building the database

## Setup (Windows PowerShell)

Run commands from the project root:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install pandas langchain-openrouter python-dotenv
```

Create a `.env` file in the project root with your key:

```text
OPENROUTER_API_KEY=your_openrouter_api_key
```

`.env` is ignored by Git. Keep your real API key private; do not commit it.

## Prepare the database

The source data is not included in this repository. Obtain the Kaggle IPL complete dataset and place the CSVs at:

```text
data/
  matches.csv
  deliveries.csv
```

Then build the SQLite database:

```powershell
.\.venv\Scripts\python.exe db.py
```

This creates `ipl_2021_2024.db` in the project root with `matches` and `deliveries` tables. Deliveries are associated with matches through `deliveries.match_id` and `matches.id`. Re-running the script replaces those tables in the output database.

Optionally, inspect and regenerate the prompt schema:

```powershell
.\.venv\Scripts\python.exe schema_extractor.py
```

## Run

To send a single test question using the model configured in `first_test.py`:

```powershell
.\.venv\Scripts\python.exe first_test.py
```

To evaluate all models listed in `model_openrouter_slug.py` against `golden_dataset.csv`:

```powershell
.\.venv\Scripts\python.exe main.py
```

The evaluation prints a scoreboard and writes per-question outcomes and generated SQL to `eval_results.csv`. Model requests use your OpenRouter account and may incur charges.

To generate the separate hard-tier dataset after building the database:

```powershell
.\.venv\Scripts\python.exe make_golden_dataset.py
```

This writes `golden_hard.csv`; the main evaluation currently reads `golden_dataset.csv`.
