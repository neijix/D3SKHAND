# D3SKHAND

One web desk for all your AI coding subscriptions — Claude Code, Cursor, Google Antigravity /
Gemini CLI, GitHub Copilot, Grok, OpenRouter models through OpenCode — on every machine you work
on. Each workstation runs its own hub, its own node and a tray icon; nothing is central. The hub
listens on `https://127.0.0.1:4390` and asks for a password you set at the first install.

## Install

Take the file for your system from the
[releases page](https://github.com/neijix/D3SKHAND/releases/latest).

| System | File |
|---|---|
| Windows (x64), setup | `d3skhand-<version>-windows-x86_64-setup.exe` |
| Linux (Ubuntu, x64) | `d3skhand-<version>-linux-x86_64.tar.gz` (holds `install.sh`) |

There is no macOS installer yet.

- **Windows setup**: run the `.exe`; it asks where the program goes and sets the hub password. It
  needs `git` on `PATH` (`winget install -e --id Git.Git`) and Internet access. The .NET runtime is
  included; nothing else needs to be installed.
- **Linux**: unpack the archive and run `./install.sh [folder]` (without a folder it asks, with a
  default under `~/.local/share`). It needs `git`, `curl`, `tar`, `sha256sum` and a systemd user
  session. `uninstall.sh` removes everything it added.

You also need a subscription to at least one of the supported AI coding tools.

## Update

The Update button in the desk (also checked at start unless `D3SKHAND_NO_UPDATE_CHECK=1`) looks for
a newer release here, downloads it and installs it in the folder the program already lives in,
keeping your settings. No GitHub account or sign-in is needed. Every release carries `SHA512SUMS`
and `SHA512SUMS.sig`, an ML-DSA-87 (FIPS 204) signature. The app verifies that signature against the
public key built into it before it installs anything. During the transition, one release also
carries the old `SHA256SUMS` and `SHA256SUMS.sig`, so that older installs can update.

## License and security

Free to use and redistribute unmodified. All rights reserved. This repository holds no source
code. See [LICENSE](LICENSE) and [SECURITY.md](SECURITY.md).
