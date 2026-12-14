# NIBM Data Engineering — Lab 03 starter (classroom revision)

Lecture 04: incremental ingestion and change capture. Follow the separate LMS PDF.
Previous Lab 02 dbt models are supplied complete. Use a fresh `nyc_taxi_lab03` database.

All data are bundled synthetic CSV fixtures in `data/samples/` (three months, a zone lookup,
and corrected January). No TLC download or archive backfill is needed. `setup` copies
missing files into the ignored `data/raw/` cache and loads reference zones. `stage-correction`
replaces only the working January file. `restore-samples` restores working files but does
not change the database; use a fresh dedicated database for a complete replay.

From the root, copy `.env.example` to `.env`, configure credentials, create the database,
run `uv sync --project etl`, `uv sync --project dbt`, then:

```
uv run --project etl python etl/cli.py setup
```

Implement four TODOs using the PDF: decision policy, atomic write, bounded range loop,
CDC applier. Run `uv run --project etl python -m unittest discover -s tests -p "test_*.py"`.
The untouched starter deliberately fails four policy tests and the new pipeline TODOs.
The final expected sample totals after correction are 6 trips and 103.00 in fares.

Clear inherited DB_HOST, DB_PORT, DB_NAME, DB_USER, DB_PASSWORD before dbt; run
`dbt debug` with the root `.env` and verify the connection fields before `dbt build`.
For CDC, run `sql/cdc_demo/setup.sql`, then `reset.sql` before seeding. Customer IDs
are immutable. The demo assumes sequential source transactions and one consumer.

Track bundled synthetic fixtures and code; never commit the working cache, credentials,
virtual environments, or LMS materials. Dependency installation may require internet;
the lab data path does not. The separate optional integration script needs a fresh
`nyc_taxi_lab03_test` database. No real TLC data or full historical archive is required.


## Lab 03 Outcomes

- **TODOs 1–4:** Completed decision policy, atomic month load/overwrite (`apply_month`), bounded range loop (`run_range`), and CDC applier (`sql/cdc_demo/apply.sql`).
- **Unit tests:** `9/9` tests passing (`uv run --project etl python -m unittest discover -s tests -p "test_*.py"`).
- **Ingestion, rollback & idempotency:** Verified `LOAD`, `SKIP`, backfill, simulated failure rollback (`RuntimeError` logged in `meta.ingestion_failures` with state preserved), and `REPLACE` after staging the corrected January file.
- **dbt & reconciliation:** Built and tested models against `nyc_taxi_lab03`; reconciled `raw.yellow_taxi_trips`, `analytics_core.fct_trips`, and `analytics_marts.daily_taxi_report` to **6 trips / 103.00** total fares.
- **CDC demo:** Initialized and reset `cdc_demo` tables, seeded sample customers, and verified checkpoint progression (`6`), source-to-target matching, and rollback/replay behavior.