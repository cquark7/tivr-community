# Synthetic Data Generator

Design custom schemas, map PostgreSQL schemas to recipes, infer columns from CSV or TSV, or try the PostgreSQL fleet example.

**[Open Synthetic Data Generator on tivr.dev →](https://tivr.dev/synthetic-data-generator)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                                                       |
| ------------ | --------------------------------------------------------------------------------------------- |
| **Category** | Data                                                                                          |
| **Runtime**  | Web Worker + on-demand PGlite verification                                                    |
| **Limits**   | Up to 32 tables · 256 columns/table · 25M Parquet rows · 100k CSV/NDJSON/SQL rows · 8 MiB DDL |
| **Storage**  | Session-only; reproducible via versioned \`.tivr-synth.json\` recipes                         |

## What you can do

- Design tables beside a live preview or try SaaS Late Events to test tenant skew and exactly 20 late arrivals.
- Set date windows, scale related tables, and use Profile to inspect quantiles, popular values, and child counts.
- Save a versioned recipe to reproduce the same rows, or open a SQL fixture directly in PostgreSQL Workbench.
- Export up to 25 million rows as typed Parquet, or download up to 100,000 rows as CSV, NDJSON, or PostgreSQL SQL, within file size limits.

## Under the hood

- Deterministic, parent-first relational generation with seeded streams tied to stable field IDs so renaming or reordering columns does not shift generated values.
- Maps real `pg_dump --schema-only` PostgreSQL DDL (up to 8 MiB: PKs, UKs, composite/cyclic FKs, auto-satisfied numeric `CHECK` ranges, enums, 1D arrays, JSONB, exact decimals, and stored expressions) into editable recipes.
- Supports realistic workload distributions—Zipf and log-normal curves, seeded tenant skew, parent-relative timestamps, exact late-event quotas, reference-date windows, and a toggleable **Dirty-data mode** for CSV/NDJSON edge cases.
- Streams up to 25 million rows as typed Snappy Parquet via direct file save (up to 4 GiB), verifies SQL fixtures (up to 32 MiB) inside a fresh in-memory PostgreSQL worker, and hands fixtures straight to PostgreSQL Workbench over a local one-time channel.

## Try it in 30 seconds

Open [Synthetic Data Generator](https://tivr.dev/synthetic-data-generator) and load **SaaS Late Events** (11 tenants, skewed traffic, exactly 20 late arrivals) or click **Try fleet schema** to map PostgreSQL DDL and open the fixture directly in PostgreSQL Workbench.

## Related tools

- **[PostgreSQL Workbench](../postgres-workbench/README.md)** — Run SQL, explore tables, and repair file imports in a local PostgreSQL database ([Open on tivr.dev](https://tivr.dev/postgres-workbench))
- **[Data Workbench & SQL](../data-workbench/README.md)** — Open, join, and export local CSV, JSON, and Parquet files up to 2 GB with SQL ([Open on tivr.dev](https://tivr.dev/data-workbench))
- **[Parquet Viewer & SQL](../parquet-viewer-sql/README.md)** — Browse Parquet files up to 2 GB, with SQL available when you need it ([Open on tivr.dev](https://tivr.dev/parquet-viewer-sql))
- **[CSV Viewer & SQL](../csv-viewer/README.md)** — Inspect CSV and TSV files up to 2 GB, then query them with SQL ([Open on tivr.dev](https://tivr.dev/csv-viewer))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=Synthetic+Data+Generator), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=Synthetic+Data+Generator), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/synthetic-data-generator) and [tivr's privacy contract](https://tivr.dev/privacy).
