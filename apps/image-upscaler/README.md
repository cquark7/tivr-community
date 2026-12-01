# AI Image Upscaler

Upscale a photo to 2× or 4× its original size with AI and check the result with a before and after slider.

**[Open AI Image Upscaler on tivr.dev →](https://tivr.dev/image-upscaler)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                                        |
| ------------ | ------------------------------------------------------------------------------ |
| **Category** | Images                                                                         |
| **Runtime**  | LiteRT WebGPU + WASM CPU fallback (Web Worker)                                 |
| **Limits**   | Up to 25 MB input · 8,192 px / 33.5 MP output (~0.25 MP input cap on CPU-only) |
| **Storage**  | Strictly session-only (1.72 MB self-hosted model cached by browser HTTP cache) |

## What you can do

- 2× and 4× output, processed in tiles on your device.
- Drag the comparison slider to inspect detail.
- Export as JPEG, WebP, or PNG.
- Uses the GPU when available, with a CPU fallback.

## Under the hood

- Runs the self-hosted `4x-ClearRealityV1` SPAN super-resolution model in overlapping 256 px tiles inside a Web Worker with between-tile cancellation support.
- Verifies the model's SHA-256 digest before compilation, delegates to WebGPU when available, and falls back cleanly to LiteRT WASM CPU.
- Pairs an interactive before/after comparison slider (1:1 and 2:1 zoom) with local JPEG, WebP, or PNG export.

## Try it in 30 seconds

Open [AI Image Upscaler](https://tivr.dev/image-upscaler), load the bundled sample photo (sized to run smoothly on both GPU and CPU-only browsers), upscale 2× or 4×, and drag the comparison slider.

## Related tools

- **[Background Remover](../background-remover/README.md)** — Remove an image background and clean up the edges ([Open on tivr.dev](https://tivr.dev/background-remover))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=AI+Image+Upscaler), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=AI+Image+Upscaler), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/image-upscaler) and [tivr's privacy contract](https://tivr.dev/privacy).
