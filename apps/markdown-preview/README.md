# Markdown Editor

Write Markdown and see a formatted preview update as you type.

**[Open Markdown Editor on tivr.dev →](https://tivr.dev/markdown-preview)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                                             |
| ------------ | ----------------------------------------------------------------------------------- |
| **Category** | Text & Code                                                                         |
| **Runtime**  | Client-side GFM, Highlight.js & Mermaid                                             |
| **Limits**   | External images blocked by default; \`#\` fragment share links never hit the server |
| **Storage**  | Optional browser-local draft; preferences stored locally                            |

## What you can do

- Mermaid diagrams, tables, and task lists render live.
- Keyboard shortcuts for bold, italic, code, and strikethrough.
- Share a draft as a link, with the text carried in the URL alone.
- Live word and character counts.

## Under the hood

- Renders GitHub-flavored Markdown, tables, interactive task checklists, heading outline jump navigation, syntax-highlighted code blocks, and lazy-loaded Mermaid SVG diagrams live as you type.
- Sanitizes user HTML strictly before syntax highlighting and runs Mermaid in strict security mode so embedded scripts and unsafe URLs cannot execute.
- Blocks remote images until you explicitly allow one or opt in via Privacy settings, and compresses shareable drafts solely into the URL `#` fragment.

## Try it in 30 seconds

Open [Markdown Editor](https://tivr.dev/markdown-preview), paste a README or write a `mermaid` flowchart block, toggle tasks directly in the preview, and test printing or creating a `#` share link.

## Related tools

- **[Text Compare](../diff-checker/README.md)** — Compare two texts and see exactly what changed ([Open on tivr.dev](https://tivr.dev/diff-checker))
- **[JSON Formatter](../json-formatter/README.md)** — Format JSON, fix syntax errors, and explore nested data ([Open on tivr.dev](https://tivr.dev/json-formatter))
- **[Monty Playground](../monty-playground/README.md)** — Run Python snippets in your browser with Pydantic’s Monty sandbox ([Open on tivr.dev](https://tivr.dev/monty-playground))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=Markdown+Editor), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=Markdown+Editor), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/markdown-preview) and [tivr's privacy contract](https://tivr.dev/privacy).
