# CSV Viewer & SQL

Open CSV and TSV files up to 2 GB, check delimiter, header, and inferred types, then filter, join, and export with SQL.

**[Open CSV Viewer & SQL on tivr.dev →](https://tivr.dev/csv-viewer)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                         |
| ------------ | ----------------------------------------------- |
| **Category** | Data                                            |
| **Runtime**  | DuckDB-WASM (Web Worker)                        |
| **Limits**   | Up to 2 GB per CSV/TSV file · 8 MiB pasted text |
| **Storage**  | Session-only (files and queries stay in memory) |

## What you can do

- Delimiter, header, and column-type controls before import.
- Browse and profile rows, then filter or join in SQL.
- Paste CSV or TSV text, or start with an empty SQL workspace.
- Export complete results as CSV, JSON, or Parquet.

## Under the hood

- Detects delimiters, header rows, and column types automatically, with explicit overrides before committing the import.
- Supports both dropped files and pasted CSV/TSV snippets, plus multi-file joins against Parquet or JSON tables in the same session.
- Profiles column distributions and exports complete SQL results as CSV, JSON, or typed Parquet.

## Try it in 30 seconds

Open [CSV Viewer & SQL](https://tivr.dev/csv-viewer), load the bundled CSV sample or paste TSV text, review inferred types, and filter or aggregate with SQL.

## Related tools

- **[Data Workbench & SQL](../data-workbench/README.md)** — Open, join, and export local CSV, JSON, and Parquet files up to 2 GB with SQL ([Open on tivr.dev](https://tivr.dev/data-workbench))
- **[Parquet Viewer & SQL](../parquet-viewer-sql/README.md)** — Browse Parquet files up to 2 GB, with SQL available when you need it ([Open on tivr.dev](https://tivr.dev/parquet-viewer-sql))
- **[JSON Viewer & SQL](../json-viewer-sql/README.md)** — Query local JSON and NDJSON files up to 2 GB with SQL, nested values included ([Open on tivr.dev](https://tivr.dev/json-viewer-sql))
- **[Synthetic Data Generator](../synthetic-data-generator/README.md)** — Design reproducible test datasets and export CSV, NDJSON, Parquet, or SQL ([Open on tivr.dev](https://tivr.dev/synthetic-data-generator))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=CSV+Viewer+%26+SQL), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=CSV+Viewer+%26+SQL), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/csv-viewer) and [tivr's privacy contract](https://tivr.dev/privacy).
