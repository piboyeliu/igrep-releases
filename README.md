# igrep Releases

Prebuilt standalone native binaries for **igrep** (macOS arm64 / x64, Linux x64 / arm64).

No Bun, Node.js, or git required.

## Install

```bash
curl -fsSL https://github.com/piboyeliu/igrep-releases/releases/latest/download/install.sh | sh
```

Custom options:

```bash
# Install a specific version
curl -fsSL https://github.com/piboyeliu/igrep-releases/releases/latest/download/install.sh | IGREP_VERSION=vX.Y.Z sh

# Custom install directory (default: ~/.local/bin)
curl -fsSL https://github.com/piboyeliu/igrep-releases/releases/latest/download/install.sh | IGREP_BIN_DIR="$HOME/.local/bin" sh
```

## Quick Start

```bash
igrep setup                          # check dependencies and write ~/.igreprc/.env
igrep search "<question>" [path]     # search local code and documents
igrep doctor                         # verify configured capabilities
igrep setup claude-code              # connect Claude Code (also: codex, cursor, gemini, opencode, copilot, openclaw, hermes, pi, agy, obsidian)
```

## Upgrade

```bash
igrep upgrade                        # download latest release, verify SHA-256, swap binary, refresh agent hosts
igrep upgrade --check                # check for updates without modifying anything
igrep upgrade --version X.Y.Z        # install a specific version
```

## Uninstall

```bash
curl -fsSL https://github.com/piboyeliu/igrep-releases/releases/latest/download/install.sh | sh -s -- --uninstall
```
