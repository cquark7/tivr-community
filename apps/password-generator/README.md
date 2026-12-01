# Password Generator

Create strong passwords and memorable passphrases in your browser, with no connection needed.

**[Open Password Generator on tivr.dev →](https://tivr.dev/password-generator)** · [All tools](../../README.md#find-your-next-tool) · [Workflows](../../docs/workflows.md) · [Architecture](../../docs/architecture.md)

| Spec         | Details                                                                 |
| ------------ | ----------------------------------------------------------------------- |
| **Category** | Security                                                                |
| **Runtime**  | Browser Web Crypto API (offline-capable)                                |
| **Limits**   | 4–100 character random passwords or multi-word Diceware passphrases     |
| **Storage**  | Passwords and session history stay strictly in memory (never persisted) |

## What you can do

- Random passwords or memorable Diceware passphrases.
- Misreadable characters (0/O, 1/l/I) are left out.
- Live strength meter with an entropy estimate.

## Under the hood

- Uses `crypto.getRandomValues` exclusively—never `Math.random()`—for both random character passwords and Diceware passphrases.
- Filters out visually ambiguous characters (`0`/`O`, `1`/`l`/`I`) in random mode and calculates live bit-entropy estimates.
- Lazy-loads the Diceware wordlist only when needed and works completely offline once visited.

## Try it in 30 seconds

Open [Password Generator](https://tivr.dev/password-generator), toggle between Random and Diceware Passphrase modes, adjust length or word count, and check the real-time entropy estimate.

## Related tools

- **[PDF Password Remover](../pdf-unlocker/README.md)** — Unlock a PDF with its password and save an unprotected copy ([Open on tivr.dev](https://tivr.dev/pdf-unlocker))

## Make it work better for you

Something getting in your way or missing an edge case? [Report a bug](https://github.com/cquark7/tivr-community/issues/new?template=bug_report.yml&tool=Password+Generator), [suggest an improvement](https://github.com/cquark7/tivr-community/issues/new?template=feature_request.yml&tool=Password+Generator), or [join Discussions](https://github.com/cquark7/tivr-community/discussions). A small, invented example helps us reproduce and refine the behavior quickly.

Files and text are processed on your device and never uploaded. For storage details and privacy controls, see [the tool's FAQ](https://tivr.dev/password-generator) and [tivr's privacy contract](https://tivr.dev/privacy).
