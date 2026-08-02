# Homebrew Hoplite

Official Homebrew tap for [Hoplite](https://github.com/greenways-ai/hoplite),
the Hara application server built into nginx.

## Install

```shell
brew tap greenways-ai/hoplite
brew install hoplite
```

The formula will become available with Hoplite's first tagged binary release.
Hoplite publishes standalone arm64 and Intel macOS executables; the formula is
generated from the release assets and their SHA-256 checksums.

## Upgrade

```shell
brew update
brew upgrade hoplite
```

## Development releases

Release automation is maintained in the main Hoplite repository under
`packaging/homebrew` and `.github/workflows/release.yml`. Do not edit generated
formula checksums manually.
