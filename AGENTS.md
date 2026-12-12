# AGENTS.md

tuiauto runs an interactive terminal program, shows what is on its screen, and types into it, from a script or an AI agent, without touching the desktop, keyboard or mouse. This repository holds only the public documentation and release notes. The source code is not published here (README.md).

## Layout

- `README.md`: install instructions, platform table, quick start and the command table.
- `THIRD_PARTY_NOTICES.md`: Terminus Font notice (used by `tuiauto screenshot`).
- `LICENSE`: MIT.

## Build and test

Nothing to build or test here; the repo has no code. Binaries are published as release archives (Linux x64/arm64, macOS arm64, Windows x64) with `SHA256SUMS`.

## Rules for agents

- Edit documentation only. Keep the README command table and the quick start accurate; do not invent flags that the README does not list.
- Keep the stated platform requirements (for example Linux glibc 2.28 or newer) in step with what the README already says.
- Never commit secrets or tokens. No force-push. Docs-only commits should carry `[skip ci]`.

## Where to start

Read `README.md`.
