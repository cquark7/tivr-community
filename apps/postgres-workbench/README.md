# PostgreSQL Workbench

Run PostgreSQL in your browser with a sample database, local SQL or CSV imports, migration rehearsal, and query plans.

**[Open PostgreSQL Workbench on tivr.dev →](https://tivr.dev/postgres-workbench)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                                  |
| ------------ | ------------------------------------------------------------------------ |
| **Category** | Data                                                                     |
| **Runtime**  | PostgreSQL in WebAssembly (PGlite Web Worker)                            |
| **Limits**   | 128 KiB SQL script · 1 MiB CSV/TSV or SQL import · 48 MiB data directory |
| **Storage**  | Session-only in worker memory with one compressed recovery checkpoint    |

## What you can do

- Explore Storefront or start empty with schema-aware SQL completion, resizable panes, formatted JSONB inspection, and paged results.
- Review CSV or TSV column mappings and fix errors before retrying an import.
- Rehearse migrations on a disposable fork with schema diffs, named boolean or backfill assertions, and independent verdicts.
- Inspect EXPLAIN or disposable ANALYZE query plans with buffers, estimation errors, filters, and pasted EXPLAIN JSON.

## Under the hood

- Runs real PostgreSQL inside a dedicated Web Worker with schema-aware CodeMirror completion, resizable panes, formatted JSONB inspection, and forward-paged results.
- Migration Rehearsal forks your committed baseline database into a disposable worker, runs migration SQL in a single transaction, diffs schemas, and evaluates named boolean and before/after backfill assertions with independent verdicts.
- Query Plan inspector runs `EXPLAIN (FORMAT JSON)` on baseline or `EXPLAIN (ANALYZE, FORMAT JSON)` on a disposable copy—and accepts pasted local `EXPLAIN` JSON—highlighting buffers, row-estimate mismatches, filters, and sort/hash spills.
- CSV/TSV imports use PostgreSQL `COPY` with an 8-row mapping preview and atomic rollback on foreign-key or type errors, and a one-time same-origin message port connects directly to Synthetic Data Generator.

## Try it in 30 seconds

Open [PostgreSQL Workbench](https://tivr.dev/postgres-workbench) and load the bundled **Storefront** database (30 customers, 25 products, 60 orders, 100 order items), then open **Migration Rehearsal** and click **Try a migration** or run **Explain** on the starter join.

## Related tools

- **[Synthetic Data Generator](../synthetic-data-generator/README.md)** — Design reproducible test datasets and export CSV, NDJSON, Parquet, or SQL ([Open on tivr.dev](https://tivr.dev/synthetic-data-generator))
- **[Data Workbench & SQL](../data-workbench/README.md)** — Open, join, and export local CSV, JSON, and Parquet files up to 2 GB with SQL ([Open on tivr.dev](https://tivr.dev/data-workbench))
- **[JSON Formatter](../json-formatter/README.md)** — Format JSON, fix syntax errors, and explore nested data ([Open on tivr.dev](https://tivr.dev/json-formatter))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=PostgreSQL+Workbench), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=PostgreSQL+Workbench), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/postgres-workbench) and [tivr's privacy contract](https://tivr.dev/privacy).
