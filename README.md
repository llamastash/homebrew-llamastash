# homebrew-llamastash

Backup Homebrew tap for [llamastash](https://github.com/llamastash/llamastash) — Zero-overhead, terminal-native local-LLM orchestrator. Run any engine, any model via the same proxy.

![Logo](https://raw.githubusercontent.com/llamastash/llamastash/main/assets/logo-h.jpg)

**Zero-overhead, terminal-native local-LLM orchestrator. Run any engine, any model via the same proxy.**

A fast TUI **and** CLI with init wizard for running local LLMs. One Rust binary that's a TUI, a CLI, a daemon, and an OpenAI-compatible proxy. [llama.cpp](https://github.com/ggml-org/llama.cpp) is the direct, zero-overhead backend (vs raw `llama-server`), behind a pluggable backend seam so other engines can plug in.

## Install

The main formula is in homebrew-core. Use it first:

```sh
brew install llamastash
```

This tap is a backup. Use it if the homebrew-core formula is behind the latest release, or on an Intel Mac, where homebrew-core has no bottle and builds from source. The tap installs the prebuilt release binary. Use the full name, because a bare `brew install llamastash` installs the homebrew-core formula:

```sh
brew install llamastash/llamastash/llamastash
```

## Build from source (pre-release)

To install the latest `main` from source instead of the pinned release:

```sh
brew install --HEAD llamastash/llamastash/llamastash
```

`--HEAD` uses cargo under the hood and adds ~90s to install time on a cold Rust cache.

## Upgrade

```sh
brew upgrade llamastash/llamastash/llamastash
```

## Uninstall

```sh
brew uninstall llamastash
brew untap llamastash/llamastash
```

## Reporting issues

Issues with the binary itself belong in [llamastash/llamastash](https://github.com/llamastash/llamastash/issues). Issues that are tap-specific (e.g., the formula fails `brew style`, the bump workflow drifts) belong here.

## How the formula stays up to date

`.github/workflows/bump.yml` listens for `repository_dispatch` events fired by the main repo's release workflow on every tagged release. The dispatch carries the new version + the four per-target SHA-256s of the release tarballs; the workflow rewrites `Formula/llamastash.rb`, lints with `brew style`, and pushes. No manual maintenance.
