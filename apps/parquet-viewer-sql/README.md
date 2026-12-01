# Parquet Viewer & SQL

Open Parquet files and page through their rows right away, with real SQL on tap when you need to filter or join.

**[Open Parquet Viewer & SQL on tivr.dev →](https://tivr.dev/parquet-viewer-sql)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                |
| ------------ | ------------------------------------------------------ |
| **Category** | Data                                                   |
| **Runtime**  | DuckDB-WASM (Web Worker)                               |
| **Limits**   | Up to 2 GB per Parquet file · 512 MiB full COPY export |
| **Storage**  | Session-only (files and queries stay in memory)        |

## What you can do

- Rows appear as soon as a file is dropped - paging and sorting need no query.
- Run SQL joins, filters, and aggregations across several dropped files.
- Inspect schemas alongside SQL, pin columns, and adjust text size.
- Download the current page or complete result as CSV, JSON, or Parquet.

## Under the hood

- Opens directly into a paged, sortable table browser as soon as you drop a Parquet file—no starter query required.
- Uses the shared local DuckDB-WASM engine to read Parquet metadata and row groups locally without uploading the file.
- Inspects inferred column types alongside a schema-aware SQL panel, with column pinning, text-size presets, and full CSV/JSON/Parquet exports.

## Try it in 30 seconds

Open [Parquet Viewer & SQL](https://tivr.dev/parquet-viewer-sql) and try the built-in guided walkthroughs to inspect a schema, join bundled customer and order tables, and export CSV.

## Related tools

- **[Data Workbench & SQL](../data-workbench/README.md)** — Open, join, and export local CSV, JSON, and Parquet files up to 2 GB with SQL ([Open on tivr.dev](https://tivr.dev/data-workbench))
- **[CSV Viewer & SQL](../csv-viewer/README.md)** — Inspect CSV and TSV files up to 2 GB, then query them with SQL ([Open on tivr.dev](https://tivr.dev/csv-viewer))
- **[JSON Viewer & SQL](../json-viewer-sql/README.md)** — Query local JSON and NDJSON files up to 2 GB with SQL, nested values included ([Open on tivr.dev](https://tivr.dev/json-viewer-sql))
- **[Synthetic Data Generator](../synthetic-data-generator/README.md)** — Design reproducible test datasets and export CSV, NDJSON, Parquet, or SQL ([Open on tivr.dev](https://tivr.dev/synthetic-data-generator))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=Parquet+Viewer+%26+SQL), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=Parquet+Viewer+%26+SQL), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/parquet-viewer-sql) and [tivr's privacy contract](https://tivr.dev/privacy).
