# Data Workbench & SQL

Open local CSV, JSON, and Parquet files up to 2 GB in one workspace, join them with SQL, and export complete results.

**[Open Data Workbench & SQL on tivr.dev →](https://tivr.dev/data-workbench)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                               |
| ------------ | --------------------------------------------------------------------- |
| **Category** | Data                                                                  |
| **Runtime**  | DuckDB-WASM (Web Worker)                                              |
| **Limits**   | Up to 2 GB per file · 8 MiB pasted CSV/TSV · 512 MiB full COPY export |
| **Storage**  | Session-only (files, SQL, and import settings are never persisted)    |

## What you can do

- Import CSV, TSV, JSON, NDJSON, and Parquet files up to 2 GB into one workspace.
- Filter, aggregate, and join tables with read-only SQL.
- Inspect inferred columns and types, and paste CSV or TSV text when you have no file.
- Export a complete result or dataset as CSV, JSON, or Parquet.

## Under the hood

- Runs a self-hosted DuckDB-WASM engine inside a dedicated Web Worker so multi-file joins and aggregations keep the UI responsive.
- Enforces a local-only SQL boundary: external network access and extension auto-loading are disabled, and user queries run as single read-only analytical statements.
- Auto-previews delimiter, header, and inferred column types before import, with manual type overrides and per-column profiling.
- Exports either the visible page or the complete query result (bypassing the 50,000-row display cap) via DuckDB COPY to CSV, JSON, or Parquet.

## Try it in 30 seconds

Open [Data Workbench & SQL](https://tivr.dev/data-workbench), click the bundled sample dataset to load tables immediately, then run a multi-table `JOIN` or export the full result as Parquet or CSV.

## Format-specific guides

- **[Parquet Viewer & SQL](../parquet-viewer-sql/README.md)** — Browse Parquet files up to 2 GB, with SQL available when you need it ([Open on tivr.dev](https://tivr.dev/parquet-viewer-sql))
- **[CSV Viewer & SQL](../csv-viewer/README.md)** — Inspect CSV and TSV files up to 2 GB, then query them with SQL ([Open on tivr.dev](https://tivr.dev/csv-viewer))
- **[JSON Viewer & SQL](../json-viewer-sql/README.md)** — Query local JSON and NDJSON files up to 2 GB with SQL, nested values included ([Open on tivr.dev](https://tivr.dev/json-viewer-sql))

## Related tools

- **[PostgreSQL Workbench](../postgres-workbench/README.md)** — Run SQL, explore tables, and repair file imports in a local PostgreSQL database ([Open on tivr.dev](https://tivr.dev/postgres-workbench))
- **[Synthetic Data Generator](../synthetic-data-generator/README.md)** — Design reproducible test datasets and export CSV, NDJSON, Parquet, or SQL ([Open on tivr.dev](https://tivr.dev/synthetic-data-generator))
- **[JSON Formatter](../json-formatter/README.md)** — Format JSON, fix syntax errors, and explore nested data ([Open on tivr.dev](https://tivr.dev/json-formatter))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=Data+Workbench+%26+SQL), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=Data+Workbench+%26+SQL), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/data-workbench) and [tivr's privacy contract](https://tivr.dev/privacy).
