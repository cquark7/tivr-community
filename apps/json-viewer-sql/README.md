# JSON Viewer & SQL

Open JSON or NDJSON files up to 2 GB, keep nested values intact, and query records with SQL.

**[Open JSON Viewer & SQL on tivr.dev →](https://tivr.dev/json-viewer-sql)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                    |
| ------------ | ---------------------------------------------------------- |
| **Category** | Data                                                       |
| **Runtime**  | DuckDB-WASM (Web Worker)                                   |
| **Limits**   | Up to 2 GB per JSON/NDJSON file · 512 MiB full COPY export |
| **Storage**  | Session-only (files and queries stay in memory)            |

## What you can do

- JSON and NDJSON input up to 2 GB, with nested objects and arrays kept until you project them.
- Inspect inferred columns and profile rows before querying.
- Join JSON records with CSV or Parquet sources in one workspace.
- Export complete results as CSV, JSON, or Parquet.

## Under the hood

- Loads JSON arrays and newline-delimited JSON (NDJSON) up to 2 GB while keeping nested objects and arrays intact until you project or unnest them in SQL.
- Profiles columns and joins JSON records directly against CSV or Parquet datasets inside one local DuckDB-WASM workspace.
- Exports filtered or flattened query results to CSV, JSON, or Parquet without a server round-trip.

## Try it in 30 seconds

Open [JSON Viewer & SQL](https://tivr.dev/json-viewer-sql), load the sample JSON dataset, inspect nested columns, and extract fields with SQL.

## Related tools

- **[Data Workbench & SQL](../data-workbench/README.md)** — Open, join, and export local CSV, JSON, and Parquet files up to 2 GB with SQL ([Open on tivr.dev](https://tivr.dev/data-workbench))
- **[JSON Formatter](../json-formatter/README.md)** — Format JSON, fix syntax errors, and explore nested data ([Open on tivr.dev](https://tivr.dev/json-formatter))
- **[Parquet Viewer & SQL](../parquet-viewer-sql/README.md)** — Browse Parquet files up to 2 GB, with SQL available when you need it ([Open on tivr.dev](https://tivr.dev/parquet-viewer-sql))
- **[CSV Viewer & SQL](../csv-viewer/README.md)** — Inspect CSV and TSV files up to 2 GB, then query them with SQL ([Open on tivr.dev](https://tivr.dev/csv-viewer))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=JSON+Viewer+%26+SQL), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=JSON+Viewer+%26+SQL), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/json-viewer-sql) and [tivr's privacy contract](https://tivr.dev/privacy).
