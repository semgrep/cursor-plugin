---
name: setup-semgrep-plugin
description: Set up the Semgrep plugin by installing Semgrep, authenticating, and verifying compatibility
---
# Setup Semgrep Plugin

Follow these steps to set up the Semgrep plugin:

## 1. Install Semgrep

Check if Semgrep is installed, and install it with [uv](https://docs.astral.sh/uv/) if not:

```bash
which semgrep || uv tool install semgrep
```

If `uv` isn't installed, use [pipx](https://pipx.pypa.io/) instead:

```bash
which semgrep || pipx install semgrep
```

If neither `uv` nor `pipx` is installed, ask the user to install one of them ([uv installation](https://docs.astral.sh/uv/getting-started/installation/), [pipx installation](https://pipx.pypa.io/stable/installation/)) and use the matching command above.

If they can't, fall back to Homebrew (macOS only). This is a best-effort option: the Homebrew formula is maintained on a best-effort basis and often lags behind the latest release, so prefer `uv` or `pipx` when possible.

```bash
which semgrep || brew install semgrep
```

If `semgrep` isn't found after installing with `uv` or `pipx`, add their tool directory to PATH with `uv tool update-shell` or `pipx ensurepath`, then restart the shell (and Cursor).

## 2. Authenticate with Semgrep

Log in to Semgrep (this will open a browser window):

```bash
semgrep login --force
```

## 3. Install Semgrep Pro Engine

Install the Pro engine for enhanced scanning capabilities:

```bash
semgrep install-semgrep-pro || true
```

## 4. Verify Installation

Confirm everything is working:

```bash
semgrep --pro --version
```

## 5. Check Version Compatibility

Verify your Semgrep version is >= 1.146.0:

```bash
semgrep --version
```

If your version is older than 1.146.0, please update:
```bash
uv tool upgrade semgrep  # or: pipx upgrade semgrep, or (best-effort) brew upgrade semgrep
```
