# Developer Workflows & Recipes

**[Back to tivr overview](../README.md)** · **[Open tivr.dev →](https://tivr.dev)** · **[Architecture](architecture.md)** · **[Discussions](https://github.com/cquark7/tivr-community/discussions)**

Five concrete, reproducible workflows you can run locally in your browser right now—no installs, no Docker containers, no uploads.

---

## 1. Join Parquet, CSV, and JSON files up to 2 GB with DuckDB SQL

**Tools:** [Data Workbench & SQL](https://tivr.dev/data-workbench) · [Parquet Viewer & SQL](https://tivr.dev/parquet-viewer-sql) · [CSV Viewer & SQL](https://tivr.dev/csv-viewer) · [JSON Viewer & SQL](https://tivr.dev/json-viewer-sql)

When you receive mixed extracts (a Parquet fact table, a CSV lookup sheet, and an NDJSON event log) that are too large for spreadsheets and too sensitive for hosted converters:

1. Open [Data Workbench & SQL](https://tivr.dev/data-workbench) (or start from a format-specific view such as [Parquet Viewer & SQL](https://tivr.dev/parquet-viewer-sql) and click **Add data**).
2. Drop your local files (or click the built-in sample dataset to try it immediately). Review inferred delimiters, headers, and column types before confirming import.
3. Run read-only DuckDB SQL across all loaded tables—nested JSON objects and arrays stay intact until you project them:

```sql
SELECT
  c.country,
  COUNT(*) AS completed_orders,
  SUM(CAST(o.order_total AS DECIMAL(12, 2))) AS revenue_usd
FROM orders AS o
JOIN customers AS c USING (customer_id)
WHERE o.status = 'completed'
GROUP BY c.country
ORDER BY revenue_usd DESC, c.country;
```

4. Export either the visible grid page or the **complete query result** (bypassing the 50,000-row display limit, up to 512 MiB) as CSV, JSON, or Parquet.

---

## 2. Rehearse a PostgreSQL migration and inspect `EXPLAIN ANALYZE` safely

**Tool:** [PostgreSQL Workbench](https://tivr.dev/postgres-workbench) ([guide](../apps/postgres-workbench/README.md))

Test DDL changes, backfill queries, and index plans against real PostgreSQL in WebAssembly before touching staging or production:

1. Open [PostgreSQL Workbench](https://tivr.dev/postgres-workbench) and load the bundled **Storefront** database (or import your own plain `pg_dump` SQL file up to 32 MiB or CSV/TSV file up to 64 MiB).
2. Switch to **Migration Rehearsal** and try the guided **Try a migration** example (or paste your own DDL + backfill script).
3. Add named read-only boolean or before/after backfill assertions (for example, verifying zero `NULL` values remain in a newly backfilled column).
4. Click **Run all**: Workbench forks your committed baseline into a disposable worker, applies your migration in one transaction, computes the schema diff, and evaluates **Migration applied** and **Assertions passed** independently. Save a portable `.tivr-pg.case.json` file to share and replay the rehearsal later.
5. Switch to **Query Plan** (or click **Explain** from the SQL editor) to run `EXPLAIN (FORMAT JSON)` on baseline or `EXPLAIN (ANALYZE, FORMAT JSON)` on a disposable copy—or paste an `EXPLAIN (ANALYZE, BUFFERS, FORMAT JSON)` payload from another PostgreSQL instance—to inspect row-estimate mismatches, buffers, filters, and sort/hash spills.

---

## 3. Generate realistic test data from your PostgreSQL DDL (or stream 25M Parquet rows)

**Tools:** [Synthetic Data Generator](https://tivr.dev/synthetic-data-generator) → [PostgreSQL Workbench](https://tivr.dev/postgres-workbench) / [Data Workbench & SQL](https://tivr.dev/data-workbench)

Need deterministic test fixtures that actually trigger skew, late-arrival logic, or dirty-CSV parsers—without copying production PII?

1. Open [Synthetic Data Generator](https://tivr.dev/synthetic-data-generator) and choose a starting point:
   - Paste or upload a `pg_dump --schema-only --no-owner --no-privileges` file up to 8 MiB (or click **Try fleet schema**),
   - Infer columns from a sample CSV/TSV, or
   - Load **SaaS Late Events** (11 tenants with heavy skew on tenant 1 and exactly 20 events delayed past 24 hours) or **Parcel Deliveries** (Zipf/log-normal distributions, JSONB, multi-locale values).
2. Adjust distributions, date windows, and proportional dataset scale under **Seed & scale**, then open the **Profile** tab to verify quantiles, top values, and child-table row counts.
3. Optional: enable **Dirty-data mode** to inject deterministic Unicode normalization, multiline CSV quoting, `\N`/empty `NULL`s, duplicates, and DST boundary edge cases for CSV/NDJSON testing.
4. Save a versioned `.tivr-synth.json` recipe so teammates can reproduce the exact same rows later, then either:
   - Click **Open in PostgreSQL Workbench** to verify constraints and query the fixture live in [PostgreSQL Workbench](https://tivr.dev/postgres-workbench) (up to 32 MiB), or
   - Export up to **25 million typed Snappy Parquet rows** directly to disk and query them in [Data Workbench & SQL](https://tivr.dev/data-workbench).

---

## 4. Format, repair, and diff JSON with 64-bit IDs without silent corruption

**Tools:** [JSON Formatter](https://tivr.dev/json-formatter) → [Text Compare](https://tivr.dev/diff-checker)

Standard browser formatters run `JSON.parse()` followed by `JSON.stringify()`, which silently rounds 64-bit Snowflake/Stripe integer IDs past `Number.MAX_SAFE_INTEGER`, turns `-0` into `0`, and drops duplicate keys.

1. Open [JSON Formatter](https://tivr.dev/json-formatter) and paste a payload containing 64-bit integers, duplicate keys, or JSONC comments:

```json
{
  "event_id": 9007199254740993,
  "delta": -0,
  "role": "reader",
  "role": "admin"
}
```

2. Format or minify: the token-level scanner preserves `9007199254740993`, `-0`, and both `"role"` keys verbatim, and flags duplicate-key ambiguity in the searchable tree inspector.
3. If the payload has trailing commas, comments, or syntax errors, preview the automated repair diff before applying (with undo).
4. Click **Compare** to normalize the input and send it over a browser-local `BroadcastChannel` into an isolated temporary session in [Text Compare](https://tivr.dev/diff-checker), where you can diff line/word/character changes and download a `.patch` file.

---

## 5. Run reproducible Python 3.14 snippets with checkpoints and a frozen clock

**Tool:** [Monty Playground](https://tivr.dev/monty-playground) ([guide](../apps/monty-playground/README.md))

Debug data transformations, algorithms, or log-triage scripts in a zero-privilege Python sandbox with deterministic time and randomness:

1. Open [Monty Playground](https://tivr.dev/monty-playground) and load a gallery snippet or paste a short script (using Pydantic's Rust-based Monty 1.7.0 Python 3.14 subset, including `statistics`).
2. Pin a **frozen clock** and **random seed** in settings so timestamps and randomized outputs stay identical across runs.
3. Add **watch expressions** to track intermediate variables across stateful REPL turns, save a **named checkpoint**, branch to test an alternate formula, and **compare two saved runs** side by side.
4. Click **Share** to generate a self-contained link that carries the code and settings strictly in the URL `#` fragment (never transmitted to a server).

---

Have a favorite tivr workflow or a tricky file format you'd like supported? [Share it in Discussions](https://github.com/cquark7/tivr-community/discussions) or [open a request](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml).
