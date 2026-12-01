<h1 align="center">
  <a href="https://tivr.dev">
    <img src="assets/tivr-logo.svg" alt="tivr" width="320">
  </a>
</h1>

<p align="center"><strong>From my workbench to yours.</strong></p>
<p align="center">Free, local-first browser tools for SQL, PostgreSQL, synthetic data, JSON, Python, security, and images — processed on your device.</p>

<p align="center">
  <a href="https://tivr.dev"><strong>Open tivr.dev →</strong></a>
  · <a href="#find-your-next-tool">Tools (14)</a>
  · <a href="docs/workflows.md">Workflows</a>
  · <a href="docs/architecture.md">Architecture</a>
  · <a href="#privacy-by-design">Privacy</a>
  · <a href="https://github.com/cquark7/tivr-community/discussions">Discussions</a>
</p>

---

**[tivr](https://tivr.dev) is a local-first developer workbench in your browser.** Query 2 GB Parquet, CSV, and JSON files with DuckDB-WASM, rehearse migrations and `EXPLAIN ANALYZE` plans in real PostgreSQL (WebAssembly), generate reproducible 10M-row synthetic datasets, format JSON with 64-bit integers losslessly, run Pydantic's Rust Python sandbox, or unlock 500 MB PDFs—all without uploading a single byte of your inputs.

**Free to use · Zero uploads · No signup · No ads · No tracking**

This repository is the community home for [tivr.dev](https://tivr.dev): explore every tool's technical guide, browse end-to-end workflows, inspect the local-first architecture, report edge cases, or shape what comes next.

## Find your next tool

Pick a task and jump straight in. Every tool runs on your device and works across phones, tablets, and desktops in light and dark mode.

### Data

_Inspect and query local files up to 2 GB_

| Tool                                                                      | What it does                                                                    | Highlights                                   | App guide                                        |
| ------------------------------------------------------------------------- | ------------------------------------------------------------------------------- | -------------------------------------------- | ------------------------------------------------ |
| **[Data Workbench & SQL](https://tivr.dev/data-workbench)**               | Open, join, and export local CSV, JSON, and Parquet files up to 2 GB with SQL   | DuckDB-WASM · up to 2 GB                     | [Guide](apps/data-workbench/README.md)           |
| **[JSON Formatter](https://tivr.dev/json-formatter)**                     | Format JSON, fix syntax errors, and explore nested data                         | Lossless · 64-bit IDs, JSONC & 600k nodes    | [Guide](apps/json-formatter/README.md)           |
| **[PostgreSQL Workbench](https://tivr.dev/postgres-workbench)**           | Run SQL, explore tables, and repair file imports in a local PostgreSQL database | Real PostgreSQL WASM · Migrations & EXPLAIN  | [Guide](apps/postgres-workbench/README.md)       |
| **[Synthetic Data Generator](https://tivr.dev/synthetic-data-generator)** | Design reproducible test datasets and export CSV, NDJSON, Parquet, or SQL       | Up to 10M rows · Parquet, SQL & Postgres DDL | [Guide](apps/synthetic-data-generator/README.md) |

### Security

_Secrets and documents, handled on-device_

| Tool                                                          | What it does                                                | Highlights                            | App guide                                  |
| ------------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------- | ------------------------------------------ |
| **[Password Generator](https://tivr.dev/password-generator)** | Generate strong passwords or memorable passphrases          | Web Crypto · Diceware · works offline | [Guide](apps/password-generator/README.md) |
| **[PDF Password Remover](https://tivr.dev/pdf-unlocker)**     | Unlock a PDF with its password and save an unprotected copy | Local PDF decryption · up to 500 MB   | [Guide](apps/pdf-unlocker/README.md)       |

### Text & Code

_Write, preview, and compare without a server_

| Tool                                                      | What it does                                                      | Highlights                                 | App guide                                |
| --------------------------------------------------------- | ----------------------------------------------------------------- | ------------------------------------------ | ---------------------------------------- |
| **[Markdown Editor](https://tivr.dev/markdown-preview)**  | Write Markdown and see the formatted result as you type           | GFM · Mermaid diagrams · \`#\` share links | [Guide](apps/markdown-preview/README.md) |
| **[Text Compare](https://tivr.dev/diff-checker)**         | Compare two texts and see exactly what changed                    | Line, word & char diff · \`.patch\` export | [Guide](apps/diff-checker/README.md)     |
| **[Monty Playground](https://tivr.dev/monty-playground)** | Run Python snippets in your browser with Pydantic’s Monty sandbox | Rust Python 3.14 subset · Checkpoints      | [Guide](apps/monty-playground/README.md) |

### Images

_Edit and convert images without uploads_

| Tool                                                          | What it does                                         | Highlights                                 | App guide                                  |
| ------------------------------------------------------------- | ---------------------------------------------------- | ------------------------------------------ | ------------------------------------------ |
| **[Background Remover](https://tivr.dev/background-remover)** | Remove an image background and clean up the edges    | On-device AI · Brush refine · No watermark | [Guide](apps/background-remover/README.md) |
| **[AI Image Upscaler](https://tivr.dev/image-upscaler)**      | Enlarge images up to 4× and compare before and after | On-device 2× / 4× AI · Tiled inference     | [Guide](apps/image-upscaler/README.md)     |

> **Format-specific SQL entry points:** Jump directly into [Parquet Viewer & SQL](https://tivr.dev/parquet-viewer-sql) ([guide](apps/parquet-viewer-sql/README.md)), [CSV Viewer & SQL](https://tivr.dev/csv-viewer) ([guide](apps/csv-viewer/README.md)), or [JSON Viewer & SQL](https://tivr.dev/json-viewer-sql) ([guide](apps/json-viewer-sql/README.md))—all backed by the same local DuckDB-WASM workspace.

## Connected local workflows

Several tivr tools hand data off to each other **strictly inside your browser** (via one-time same-origin `MessageChannel` / `BroadcastChannel` sessions or local files—never via a server):

- **Postgres DDL → Realistic test data → Live PostgreSQL:** Import a `pg_dump --schema-only` schema into [Synthetic Data Generator](https://tivr.dev/synthetic-data-generator), configure skewed distributions or exact late-event quotas, verify constraints in-memory, and click **Open in PostgreSQL Workbench** to query and rehearse migrations in [PostgreSQL Workbench](https://tivr.dev/postgres-workbench).
- **10M-row Parquet generation → SQL analytics:** Stream up to 10 million typed Snappy Parquet rows straight to disk from [Synthetic Data Generator](https://tivr.dev/synthetic-data-generator), then drop the file into [Data Workbench & SQL](https://tivr.dev/data-workbench) to profile and join with DuckDB-WASM.
- **Lossless JSON formatting → Isolated diff:** Normalize large JSON payloads (preserving 64-bit IDs, `-0`, and duplicate keys) in [JSON Formatter](https://tivr.dev/json-formatter), then open a temporary diff session in [Text Compare](https://tivr.dev/diff-checker) without putting document text in URLs or overwriting saved drafts.

**[Read the 5 step-by-step developer workflows →](docs/workflows.md)**

## Under the hood: why it feels different

Instead of sending files to a remote backend, tivr ships self-hosted WebAssembly engines and Web Workers straight to your browser:

```mermaid
flowchart LR
    Edge["tivr.dev (Static Edge)<br/>HTML, JS, self-hosted WASM & AI weights"] -->|"Download once (GET only)"| Browser
    subgraph Browser["Your Browser (Isolated Origin)"]
        UI["Responsive UI & CodeMirror Editors"]
        Workers["Dedicated Web Workers<br/>DuckDB-WASM · PGlite · Monty · LiteRT · Token Scanner"]
        UI <-->|"Structured messages & local channels"| Workers
    end
    Files[("Your Local Files & Text<br/>Up to 2 GB datasets, PDFs, images")] <-->|"Read & export on device"| Workers
```

| Capability                      | Engine & engineering detail                                                                                                                               | Tool                                                                                     |
| ------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| **Multi-format SQL up to 2 GB** | Self-hosted DuckDB-WASM in a Web Worker with external access disabled, import type overrides, and full `COPY` exports up to 512 MiB.                      | [Data Workbench & SQL](https://tivr.dev/data-workbench)                                  |
| **Real PostgreSQL & labs**      | Self-hosted PostgreSQL WASM (PGlite) with disposable-fork Migration Rehearsal, schema diffs, named assertions, and `EXPLAIN ANALYZE` plan diagnostics.    | [PostgreSQL Workbench](https://tivr.dev/postgres-workbench)                              |
| **Reproducible synthetic data** | Deterministic parent-first generator with Postgres DDL mapping, Zipf/log-normal skew, dirty-data mode, and streaming Snappy Parquet up to 10M rows.       | [Synthetic Data Generator](https://tivr.dev/synthetic-data-generator)                    |
| **Lossless JSON inspection**    | Custom token-level scanner (no `JSON.parse` round-trip) preserving 64-bit integers and duplicate keys, plus a 600k-value worker tree index.               | [JSON Formatter](https://tivr.dev/json-formatter)                                        |
| **Sandboxed Python 3.14**       | Pydantic's Rust-based Monty 1.7.0 in WebAssembly with stateful checkpoints, run branching/diffs, watch expressions, frozen clock, and zero FS/net access. | [Monty Playground](https://tivr.dev/monty-playground)                                    |
| **On-device AI & security**     | SHA-256 verified LiteRT models with WebGPU → WASM CPU fallback, Web Crypto Diceware (offline), and worker-isolated 500 MB PDF decryption.                 | [Background Remover](https://tivr.dev/background-remover) · [More](#find-your-next-tool) |

**[Explore the full technical architecture →](docs/architecture.md)**

## Privacy by design

You should know what happens to your work before you open it in a tool.

- **Processing stays on your device.** Files, text, SQL, and passwords are handled locally. Tools contain no upload path for these inputs and use no server-side processing service.
- **No application tracking.** No tracking cookies, browser analytics scripts, or visitor identifiers are added by tivr.
- **You control saved drafts.** Supported editors save drafts in this browser by default. [Privacy settings](https://tivr.dev/settings) let you stop new saves and delete existing drafts. Turning saving off does not delete drafts already stored. Preferences also stay in your browser.
- **External images need permission.** Images hosted elsewhere are blocked until you load one or allow external content in settings. Loading an image shares your IP address and the image URL with its host; that URL can itself contain private information.
- **Sharing is an explicit choice.** A tool's share link carries its document text only in the URL `#` fragment (not sent to the host). Anyone with the link can read it, and browser history may retain it. Feedback and support services handle what you submit under their own policies; tool content is not attached automatically.

**Local processing does not mean no network traffic.** Pages, fonts, code, engines, and models download from `tivr.dev`. The hosting provider handles request information such as IP addresses, requested URLs, and timestamps. Cloudflare currently also supplies headers that can ask your browser to send network-error diagnostics, including requested URLs and error details. Avoid putting private text in URL query parameters.

| Safeguard                        | What it does                                                                                                                                                     |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **HTTPS and transport security** | Encrypt delivery of the site and tell supporting browsers to use HTTPS on later visits (`Strict-Transport-Security`).                                            |
| **Self-hosted assets**           | Fonts, scripts, WebAssembly engines, and AI models come from `tivr.dev`, with no third-party runtime CDNs.                                                       |
| **Browser security policies**    | Strict `Content-Security-Policy`, `COOP`/`COEP`, `X-Frame-Options: DENY`, and `Permissions-Policy` disable framing, form submissions, camera, mic, and location. |
| **Sanitized Markdown previews**  | Filter scripts, event handlers, and unsafe URLs out of user-provided HTML before rendering and run Mermaid in strict mode.                                       |
| **Automated release checks**     | Flag upload-capable APIs and unreviewed external URLs in application source before release.                                                                      |

**[Read the full privacy contract →](https://tivr.dev/privacy)** · **[Manage privacy settings →](https://tivr.dev/settings)**

<details>
<summary><strong>Verify a workflow yourself</strong></summary>

1. **Watch the network.** Open your browser's developer tools, choose Network, and try a tool with invented data. Inspect request URLs, query parameters, and payloads for that data. Page and engine downloads, approved external images, and hosting diagnostics are described above.
2. **Inspect the response headers.** Select the page request and look for `Content-Security-Policy`, `Cross-Origin-Opener-Policy`, `Cross-Origin-Embedder-Policy`, `Strict-Transport-Security`, and `Permissions-Policy`. Or check from a terminal:

   ```bash
   curl -sI https://tivr.dev/privacy \
     | grep -iE 'content-security|x-frame|cross-origin|referrer|permissions|strict-transport'
   ```

3. **Check local storage.** Open Application → Storage (or your browser's site-data settings). Compare saved drafts before and after changing the draft setting or deleting a draft. Clearing site data removes saved drafts, preferences, and cached site assets.

For the complete explanation, visit [privacy at tivr](https://tivr.dev/privacy). Network inspection checks the workflow you try, rather than every possible tool interaction.

</details>

## Help shape the workbench

You don't need a big proposal to make a difference. A weird CSV edge case, a PostgreSQL migration scenario, a confusing button, or a tiny task you repeat every week—those are the best places to start.

- **[Start a Discussion](https://github.com/cquark7/tivr-community/discussions)** to share workflows, ask questions, or brainstorm new tools.
- **[Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml)** with the tool, what happened, and a small invented example we can reproduce.
- **[Suggest a feature or a new tool](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml)** by describing the task you're trying to finish.
- **[Browse existing requests](https://github.com/cquark7/tivr-community/issues)** and add a 👍 when someone has already described your need.

Use invented examples and leave sensitive information out of public posts. Read the [participation guide](CONTRIBUTING.md) and [code of conduct](CODE_OF_CONDUCT.md) before posting. For direct feedback, email **[contact@tivr.dev](mailto:contact@tivr.dev)**.

### Report a security concern privately

Email **[contact@tivr.dev](mailto:contact@tivr.dev)** with the affected tool or page, what you observed, and steps to reproduce using invented data. Keep exploitable details out of public issues and leave credentials and private documents out of the report. There is no guaranteed response time or paid bounty program.

## Keep a good tool within reach

> “I wanted tools I could trust.” — **[Read the story behind tivr →](https://tivr.dev/about)**

**If tivr earns a place in your bookmarks, give this repo a ⭐.** It helps other developers discover the workbench and lets me know it's making someone's day a little easier.

New tools and improvements are posted on the [updates page](https://tivr.dev/updates), with a tracking-free [RSS feed](https://tivr.dev/updates.xml) for your reader. If you'd like to help with hosting and running costs, you can also [support tivr](https://tivr.dev/support).

---

**[Try one small task on tivr.dev →](https://tivr.dev)**
