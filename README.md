# FundLens Luxembourg

**A data pipeline that collects, validates and indexes the official Key Information Documents
(KIDs) of Luxembourg investment funds, as the foundation for comparing their costs and risk.**

> Information only, not investment advice.

## Why

Every investment fund sold to ordinary investors in the EU must publish a **Key Information
Document (KID)**: a standard 3-page PDF with the fund's risk score (1–7), costs and possible
returns, in a format fixed by the EU PRIIPs Regulation.

Luxembourg is Europe's largest fund centre, with thousands of these documents. Comparing them
means opening PDFs one by one. FundLens Luxembourg turns them into structured, queryable data.

## What it does

- **Collects KIDs:** about 200 English PRIIPs KIDs from 5 management companies, from the public
  [Fundsquare](https://www.fundsquare.net) document library, organised per company.
- **Builds a document index** (`data/index.csv`) with one row per KID: ISIN, document date,
  language, company and source file.
- **Reads metadata from file names first**, using the Fundsquare naming pattern
  `KIDDOC-<date>-<lang>-<country>-<date>-<ISIN>.pdf`, and **falls back to the PDF text** when a
  file name doesn't follow it.
- **Validates ISINs** with the ISO 6166 check digit (Luhn algorithm), so look-alike codes in the
  text are rejected.
- **Removes duplicate files by content hash:** each document's ID is derived from its SHA-256
  hash, so identical files are stored once, whatever their name.
- **Logs every run** with a timestamped log file.
- **Analyses the index with SQL** (DuckDB): newest KID per fund, ranking companies by number of
  funds, running totals and other window-function queries.
- **Stores the raw documents in the cloud:** Azure Blob Storage (West Europe, private, encrypted
  at rest and in transit) and a Databricks Unity Catalog volume.

## How it works

```
Fundsquare KIDs (PDF)
        │
        ▼
data/kids/<company>/*.pdf ──► src/ingest.py ──► data/index.csv ──► SQL analysis (DuckDB)
        │                      • file-name parsing
        │                      • PDF-text fallback
        │                      • ISIN validation
        │                      • SHA-256 de-duplication
        ▼
Azure Blob Storage · Databricks volume
```

## Quickstart

Requires Python 3.11+ and Git Bash (Windows) or a terminal (Mac/Linux).

```bash
git clone https://github.com/<your-username>/fundlens-luxembourg.git
cd fundlens-luxembourg
python -m venv .venv
source .venv/Scripts/activate        # Mac/Linux: source .venv/bin/activate
pip install pypdf duckdb
```

**Get the data.** In the Fundsquare document library, choose Luxembourg → a fund company → a
fund, set the document type to the PRIIPs KID, and download the English KIDs. Save each
company's PDFs in its own folder, e.g. `data/kids/blackrock/`.

**Build the index:**

```bash
bash scripts/build_index.sh
```

**Run the SQL analysis:**

```bash
python scripts/run_sql.py sql/all_sql_queries.sql
```

## Project structure

```
fundlens-luxembourg/
├── src/
│   └── ingest.py              # PDFs -> data/index.csv
├── scripts/
│   ├── build_index.sh         # runs the indexer with a timestamped log
│   └── run_sql.py             # runs every query in a .sql file
├── sql/
│   └── all_sql_queries.sql    # SQL analysis queries
├── data/                      # not in git: PDFs and generated files
│   ├── kids/<company>/*.pdf
│   └── index.csv
└── logs/                      # not in git
```

## Data

- **Source:** public KIDs from the Fundsquare document library.
- **Sample:** about 200 English PRIIPs KIDs from 5 management companies, 1–2 share classes per
  sub-fund, mostly accumulating share classes.
- **No personal data:** KIDs describe funds, not people.
- The PDFs are not stored in this repository. See the Quickstart to download them.

## Tech stack

Python · pypdf · regular expressions · SHA-256 hashing · DuckDB · SQL window functions · Bash ·
Azure Blob Storage · Databricks Unity Catalog · Git/GitHub
