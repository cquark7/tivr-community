# Text Compare

Compare two versions of text and see exactly what changed.

**[Open Text Compare on tivr.dev →](https://tivr.dev/diff-checker)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                                            |
| ------------ | ---------------------------------------------------------------------------------- |
| **Category** | Text & Code                                                                        |
| **Runtime**  | Main thread + Web Worker offload for large diffs                                   |
| **Limits**   | Large text offloaded to worker · 64 MiB JSON Compare handoff cap                   |
| **Storage**  | Optional browser-local drafts; temporary handoff sessions never touch saved drafts |

## What you can do

- Long runs of unchanged lines collapse automatically.
- Compare by line, word, or character.
- Ignore whitespace-only changes and letter case.
- Copy or download the result as a .patch file.

## Under the hood

- Offers side-by-side and unified views across three precision levels—Smart (line-paired with intra-line word highlights), Words, and Characters—plus ignore-whitespace and ignore-case toggles.
- Automatically collapses long unchanged sections and supports keyboard change navigation (`Alt+↑` / `Alt+↓`).
- Generates clean unified `.patch` files for copy or download, and acts as an isolated temporary comparison tab for normalized JSON handoffs from JSON Formatter.

## Try it in 30 seconds

Open [Text Compare](https://tivr.dev/diff-checker), paste two config or code revisions, switch between Smart and Character precision, and download the unified `.patch`.

## Related tools

- **[JSON Formatter](../json-formatter/README.md)** — Format JSON, fix syntax errors, and explore nested data ([Open on tivr.dev](https://tivr.dev/json-formatter))
- **[Markdown Editor](../markdown-preview/README.md)** — Write Markdown and see the formatted result as you type ([Open on tivr.dev](https://tivr.dev/markdown-preview))
- **[Monty Playground](../monty-playground/README.md)** — Run Python snippets in your browser with Pydantic’s Monty sandbox ([Open on tivr.dev](https://tivr.dev/monty-playground))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=Text+Compare), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=Text+Compare), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/diff-checker) and [tivr's privacy contract](https://tivr.dev/privacy).
