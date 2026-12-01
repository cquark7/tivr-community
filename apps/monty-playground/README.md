# Monty Playground

Calculate summary statistics or transform text and JSON with Monty 1.7.0. It runs a subset of Python 3.14, and variables stay available between runs.

**[Open Monty Playground on tivr.dev →](https://tivr.dev/monty-playground)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                                        |
| ------------ | ------------------------------------------------------------------------------ |
| **Category** | Text & Code                                                                    |
| **Runtime**  | Pydantic Monty 1.7.0 (Rust → WebAssembly)                                      |
| **Limits**   | 256 KiB \`.py\` open/download · strict sandbox (no FS, network, or env)        |
| **Storage**  | Optional browser-local script & watch drafts; shareable via \`#\` URL fragment |

## What you can do

- Open and download .py files on your device.
- Rewind or branch from earlier runs, compare results, and watch expressions.
- Share code with its settings, including a frozen clock and seeded randomness.

## Under the hood

- Runs Pydantic's Rust-based Monty 1.7.0 interpreter locally in WebAssembly, executing a Python 3.14 subset (including user-defined class inheritance and `statistics`) with zero filesystem, network, or environment access.
- Maintains a stateful REPL timeline where you can rewind or branch from earlier runs, save named checkpoints, watch expressions across turns, and diff outputs between saved runs.
- Supports deterministic execution with a frozen clock and seeded randomness, and encodes shareable snippets plus settings purely in the `#` URL fragment so code is never sent to a server.

## Try it in 30 seconds

Open [Monty Playground](https://tivr.dev/monty-playground) and pick one of the built-in gallery snippets (backtracking, log triage, or reproducible sessions), create a checkpoint, modify a variable, and diff the two runs.

## Related tools

- **[JSON Formatter](../json-formatter/README.md)** — Format JSON, fix syntax errors, and explore nested data ([Open on tivr.dev](https://tivr.dev/json-formatter))
- **[Text Compare](../diff-checker/README.md)** — Compare two texts and see exactly what changed ([Open on tivr.dev](https://tivr.dev/diff-checker))
- **[Markdown Editor](../markdown-preview/README.md)** — Write Markdown and see the formatted result as you type ([Open on tivr.dev](https://tivr.dev/markdown-preview))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=Monty+Playground), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=Monty+Playground), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/monty-playground) and [tivr's privacy contract](https://tivr.dev/privacy).
