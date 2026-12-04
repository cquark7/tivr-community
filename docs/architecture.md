# Local-First Browser Architecture

**[Back to tivr overview](../README.md)** · **[Open tivr.dev →](https://tivr.dev)** · **[Developer workflows](workflows.md)** · **[Privacy contract](https://tivr.dev/privacy)**

Every tool on [tivr.dev](https://tivr.dev) follows one architectural rule: **the tool comes to you**. Instead of uploading files or snippets to a backend API, your browser downloads static pages, Web Workers, self-hosted WebAssembly engines, and AI weights once from `tivr.dev`, then executes all processing on your own device.

## Execution & isolation model

```mermaid
flowchart TB
    Edge["tivr.dev Static Edge<br/>Prebuilt HTML/CSS/JS · Self-hosted WASM · Verified AI weights"]
    Edge -->|"GET only · zero third-party CDNs"| Main

    subgraph Browser["Your Browser (Cross-Origin Isolated Origin)"]
        Main["Main Thread<br/>Responsive UI · CodeMirror editors · Privacy controls"]
        subgraph Workers["Dedicated Web Workers"]
            Duck["DuckDB-WASM<br/>Parquet · CSV/TSV · JSON/NDJSON"]
            PG["PostgreSQL WASM (PGlite)<br/>SQL · Disposable forks · EXPLAIN"]
            Synth["Synthetic Generator Worker<br/>Deterministic streams · Snappy Parquet"]
            JSONW["Lossless JSON Worker<br/>Token scanner · 600k-node tree"]
            Monty["Monty 1.7.0 WASM<br/>Rust Python 3.14 subset sandbox"]
            AI["LiteRT Workers<br/>WebGPU with WASM CPU fallback"]
            PDF["PDF Worker<br/>@cantoo/pdf-lib decryption"]
        end
        Main <-->|"Structured clone / zero-copy buffers"| Workers
        Channel["One-time Local Handoff<br/>Same-origin MessageChannel / BroadcastChannel (60 s expiry)"]
        Main -.->|"Cross-tab transfer (no server, no URL payload)"| Channel
    end

    Local[("Your Device<br/>Local files up to 2 GB · Clipboard · Downloads")]
    Local <-->|"Read & export directly"| Workers
```

## Engines under the hood

All processing engines and model weights are self-hosted on `tivr.dev` and loaded lazily only when you open a tool that needs them.

| Engine / Runtime                                        | Tools                                                                                                                                                                                                                        | Why this design                                                                                                                                                                                                                                                                                                                      |
| ------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **DuckDB-WASM (single-threaded `eh` build)**            | [Data Workbench & SQL](https://tivr.dev/data-workbench), [Parquet Viewer & SQL](https://tivr.dev/parquet-viewer-sql), [CSV Viewer & SQL](https://tivr.dev/csv-viewer), [JSON Viewer & SQL](https://tivr.dev/json-viewer-sql) | Runs multi-file joins and column profiling on files up to 2 GB in a Web Worker (using the single-threaded `eh` build for reliable cross-browser CSV/JSON/Parquet `COPY` and joins). External network access and extension auto-install are disabled and config-locked; user SQL executes as a single read-only analytical statement. |
| **PostgreSQL in WebAssembly (PGlite)**                  | [PostgreSQL Workbench](https://tivr.dev/postgres-workbench), [Synthetic Data Generator](https://tivr.dev/synthetic-data-generator)                                                                                           | Provides real PostgreSQL syntax, `COPY`, `EXPLAIN (FORMAT JSON)`, and `pg_dump`. Migration Rehearsal and `EXPLAIN ANALYZE` fork committed baseline state into a disposable worker so experiments never corrupt your active database.                                                                                                 |
| **Deterministic relational generator + Snappy Parquet** | [Synthetic Data Generator](https://tivr.dev/synthetic-data-generator)                                                                                                                                                        | Generates parent tables before children using stable field-ID seeded streams, maps `pg_dump --schema-only` DDL, and streams up to 25 million typed Parquet rows directly to disk in bounded 32,768-row groups.                                                                                                                       |
| **Lossless token-level JSON scanner**                   | [JSON Formatter](https://tivr.dev/json-formatter)                                                                                                                                                                            | Avoids destructive `JSON.parse` / `JSON.stringify` round-trips so 64-bit integers, `-0`, string escapes, key order, and duplicate keys survive untouched, while a worker tree index handles up to 600,000 values.                                                                                                                    |
| **Pydantic Monty 1.7.0 (Rust → WASM)**                  | [Monty Playground](https://tivr.dev/monty-playground)                                                                                                                                                                        | Executes a Python 3.14 subset in a strict sandbox with no filesystem, network, or environment access, supporting stateful checkpoints, run branching, watch expressions, frozen clock, and seeded randomness.                                                                                                                        |
| **LiteRT (`@litertjs/core`) WebGPU + WASM**             | [Background Remover](https://tivr.dev/background-remover), [AI Image Upscaler](https://tivr.dev/image-upscaler)                                                                                                              | Verifies SHA-256 checksums on self-hosted DIS-ISNet and `4x-ClearRealityV1` SPAN weights before compilation, delegates to WebGPU when available, and falls back to LiteRT WASM CPU automatically.                                                                                                                                    |
| **Web Crypto & `@cantoo/pdf-lib`**                      | [Password Generator](https://tivr.dev/password-generator), [PDF Password Remover](https://tivr.dev/pdf-unlocker)                                                                                                             | Password generation relies exclusively on `crypto.getRandomValues` and works offline. PDF unlocking streams the `File` reference directly into a Web Worker for files up to 500 MB.                                                                                                                                                  |

## Browser-local cross-tab handoffs

When two tivr tools collaborate across tabs, data still never touches a server or appears in URL query strings:

- **[Synthetic Data Generator](https://tivr.dev/synthetic-data-generator) ↔ [PostgreSQL Workbench](https://tivr.dev/postgres-workbench):** Uses a one-time, same-origin message port with a 60-second expiry to send table metadata (schema only, no rows) to the generator or stage a generated SQL fixture (up to 32 MiB) in a new Workbench tab.
- **[JSON Formatter](https://tivr.dev/json-formatter) → [Text Compare](https://tivr.dev/diff-checker):** Transfers normalized JSON (up to 64 MiB combined) over a local `BroadcastChannel` into an isolated temporary diff tab (`#temporary=1`) that never reads or overwrites your saved Text Compare drafts.
- **Share links ([Markdown Editor](https://tivr.dev/markdown-preview), [Monty Playground](https://tivr.dev/monty-playground)):** Encode content strictly in the URL `#` fragment, which browsers do not transmit to the web server.

## Memory & safety budgets

Running databases and AI models inside a browser tab requires explicit guardrails so heavy inputs degrade predictably instead of crashing tabs:

- **Worker isolation & cancellation:** Heavy parsing, SQL queries, tiled upscaling, and dataset generation run off the main thread with cooperative cancellation and recovery controls (for example, PostgreSQL Workbench keeps a compressed in-memory checkpoint so **Stop** restores your last clean state without losing your editor).
- **Explicit caps:** Up to 2 GB per file in Data Workbench (512 MiB full `COPY` export), 500 MB in PDF Password Remover, 25M Parquet rows in Synthetic Data Generator, 32 MiB SQL restore / 64 MiB CSV import / 128 MiB full CSV export in PostgreSQL Workbench, 64 MiB workspace text / 600k tree nodes in JSON Formatter, and 25 MB image inputs in AI tools.
- **Strict browser policies:** Production responses on `tivr.dev` enforce `Content-Security-Policy`, `Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Embedder-Policy: require-corp`, `X-Frame-Options: DENY`, `Referrer-Policy: strict-origin-when-cross-origin`, `Permissions-Policy`, and `Strict-Transport-Security`.

## Verify it yourself

You do not need to take any of this on faith:

1. **Inspect live security headers:**

   ```bash
   curl -sI https://tivr.dev/privacy \
     | grep -iE 'content-security|x-frame|cross-origin|referrer|permissions|strict-transport'
   ```

2. **Watch the Network tab in DevTools:** Open any tool on [tivr.dev](https://tivr.dev), clear the Network log after initial page/engine download, run a workflow with invented sample data, and confirm no request carries your file or text payload.
3. **Inspect local storage:** Check Application → Storage in DevTools to see preferences and optional drafts, or manage them directly in [Privacy settings](https://tivr.dev/settings).

For full hosting disclosures (including static host request logs and Cloudflare network-error reporting headers), see [tivr's privacy contract](https://tivr.dev/privacy).
