# PDF Password Remover

Choose a password-protected PDF, enter the password you use to open it, and save an unlocked copy.

**[Open PDF Password Remover on tivr.dev →](https://tivr.dev/pdf-unlocker)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                                             |
| ------------ | ----------------------------------------------------------------------------------- |
| **Category** | Security                                                                            |
| **Runtime**  | @cantoo/pdf-lib (Web Worker)                                                        |
| **Limits**   | PDFs up to 500 MB (requires the known opening password)                             |
| **Storage**  | Strictly session-only; unlocked preview uses a local \`blob:\` URL revoked on reset |

## What you can do

- Unlocks PDFs up to 500 MB.
- Preview the document before you save it.

## Under the hood

- Transfers the `File` reference directly into a dedicated Web Worker so decryption stays off the main thread without uploading the PDF or password.
- Probes encryption status locally, strips the password protection cleanly (including cross-reference stream cleanup), and previews the unlocked document inline before you save.
- Requires the known opening password—designed for removing friction from your own statements, receipts, and encrypted PDFs, not cracking.

## Try it in 30 seconds

Open [PDF Password Remover](https://tivr.dev/pdf-unlocker) and click the bundled sample PDF (password: `tivr`) to verify the local unlock and inline preview workflow.

## Related tools

- **[Password Generator](../password-generator/README.md)** — Generate strong passwords or memorable passphrases ([Open on tivr.dev](https://tivr.dev/password-generator))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=PDF+Password+Remover), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=PDF+Password+Remover), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/pdf-unlocker) and [tivr's privacy contract](https://tivr.dev/privacy).
