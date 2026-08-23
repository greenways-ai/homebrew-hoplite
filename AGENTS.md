# Repository guidance

## Responsibility and authority

This repository is the official Homebrew tap entry point for Hoplite. Its
current `main` branch contains only the consumer-facing
[README](README.md); no formula, test harness, package manifest, or GitHub
Actions workflow exists here.

The formula and checksum source of truth is the Hoplite repository's
[`packaging/homebrew`](https://github.com/greenways-ai/hoplite/tree/main/packaging/homebrew)
and its
[release workflow](https://github.com/greenways-ai/hoplite/blob/main/.github/workflows/release.yml).
Do not copy generated formula content into this repository or edit release
checksums manually.

## Prerequisites and validation

There is no repository-local focused or normal build/test command to run.
Do not invent one. The documented consumer commands are:

```sh
brew tap greenways-ai/hoplite
brew install hoplite
brew update
brew upgrade hoplite
```

They are release smoke checks only and are not expected to succeed until
Hoplite publishes its first tagged binary release and the formula is
generated. For documentation changes, run:

```sh
git diff --check
```

## Generated output and release

This repository does not currently own generated files. Hoplite release
automation owns the formula, binary asset selection, and SHA-256 checksums.
The tap has no deployment or CI job of its own; Homebrew consumes the published
tap after the upstream release process completes.

## Limits and cleanup

Do not claim that `brew install hoplite` is available while the formula is
absent. This repository does not build Hoplite, sign binaries, or define the
server contract. A future formula must be reviewed against the exact upstream
release assets and checksums.

For rollout work, follow the connector-first guidance in
[greenways-ai/.github](https://github.com/greenways-ai/.github/blob/main/docs/connector-first-delivery.md),
use `https://github.com/greenways-ai/workspace/issues/30` as the sole Primary
issue, and record partial progress as `Advances` to workspace issue #26.
