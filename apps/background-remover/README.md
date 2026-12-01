# Background Remover

Remove the background from a photo, refine the cutout, and download a transparent PNG.

**[Open Background Remover on tivr.dev →](https://tivr.dev/background-remover)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                                  |
| ------------ | ------------------------------------------------------------------------ |
| **Category** | Images                                                                   |
| **Runtime**  | LiteRT WebGPU + WASM CPU fallback (Web Worker)                           |
| **Limits**   | PNG, JPEG, or WebP up to 25 MB · output clamped to 4,096 px longest edge |
| **Storage**  | Strictly session-only (self-hosted model cached by browser HTTP cache)   |

## What you can do

- Cuts out people, products, and animals.
- Download a transparent PNG with no watermark.
- Compare the original and the cutout side by side.
- Refine the edges with restore and erase brushes.

## Under the hood

- Runs the self-hosted DIS-ISNet float16 segmentation model via `@litertjs/core` inside a Web Worker, verifying SHA-256 checksums across split model parts before execution.
- Uses WebGPU when available for fast inference and automatically falls back to LiteRT WASM CPU without losing your session.
- Includes a full canvas **Refine mode** with restore/erase brushes, zoom and pan, hole fill, mask grow/shrink, edge feathering, and clean transparent PNG export with no watermark.

## Try it in 30 seconds

Open [Background Remover](https://tivr.dev/background-remover), load the bundled sample photo, inspect the cutout side by side, and test the restore/erase brushes in Refine mode.

## Related tools

- **[AI Image Upscaler](../image-upscaler/README.md)** — Enlarge images up to 4× and compare before and after ([Open on tivr.dev](https://tivr.dev/image-upscaler))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=Background+Remover), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=Background+Remover), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/background-remover) and [tivr's privacy contract](https://tivr.dev/privacy).
