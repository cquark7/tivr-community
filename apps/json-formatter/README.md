# JSON Formatter

Format JSON, find errors, and explore nested data without changing your numbers or losing duplicate keys.

**[Open JSON Formatter on tivr.dev →](https://tivr.dev/json-formatter)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                                        |
| ------------ | ------------------------------------------------------------------------------ |
| **Category** | Data                                                                           |
| **Runtime**  | Token-level scanner & tree index (Web Worker)                                  |
| **Limits**   | 20 MiB files · 64 MiB workspace text · 512 nesting depth · 600,000 tree values |
| **Storage**  | Optional browser-local draft (up to 256 KiB); toggleable in Privacy settings   |

## What you can do

- Large numbers, string escapes, and duplicate keys stay intact.
- Search the tree, copy a path, or extract a subtree.
- Preview repairs before applying them, with undo for every change.
- JSON, JSON with comments, and JSON Lines are supported.

## Under the hood

- Formats and minifies directly from scanned tokens instead of `JSON.parse` / `JSON.stringify`, preserving 64-bit integers, `-0`, string escapes, key order, and duplicate keys verbatim.
- Indexes up to 600,000 values in a Web Worker for instant tree search, subtree extraction, and RFC 6901 JSON Pointer copy (flagging ambiguous duplicate-key pointers instead of silently guessing).
- Previews syntax repairs and JSONC / JSON Lines conversions before applying them, with full undo history.
- Hands off normalized JSON directly into Text Compare over a local `BroadcastChannel` session without placing document text in URLs or overwriting saved diffs.

## Try it in 30 seconds

Open [JSON Formatter](https://tivr.dev/json-formatter), paste a payload with 64-bit IDs or comments (JSONC), inspect the searchable tree, or use **Compare** to diff it in Text Compare.

## Related tools

- **[Text Compare](../diff-checker/README.md)** — Compare two texts and see exactly what changed ([Open on tivr.dev](https://tivr.dev/diff-checker))
- **[JSON Viewer & SQL](../json-viewer-sql/README.md)** — Query local JSON and NDJSON files up to 2 GB with SQL, nested values included ([Open on tivr.dev](https://tivr.dev/json-viewer-sql))
- **[Data Workbench & SQL](../data-workbench/README.md)** — Open, join, and export local CSV, JSON, and Parquet files up to 2 GB with SQL ([Open on tivr.dev](https://tivr.dev/data-workbench))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=JSON+Formatter), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=JSON+Formatter), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/json-formatter) and [tivr's privacy contract](https://tivr.dev/privacy).
