# Install on Windows (10/11 x64)

1. Download `OpTermix-<version>-x64.msi` from the [latest release](https://github.com/iampmpksamy/OpTermix/releases/latest).
2. Check it (optional): compare its SHA-256 with `SHA256SUMS-windows.txt` from the same release.
   ```powershell
   Get-FileHash .\OpTermix-0.9.0-x64.msi -Algorithm SHA256
   ```
3. Double-click the MSI. It installs **for your user only** (no administrator rights) into `%LOCALAPPDATA%\Programs\OpTermix` and adds **OpTermix** to the Start menu. herdr-core is included.

The installer is **unsigned** (code signing is planned), so Windows SmartScreen may warn: choose *More info → Run anyway*.

A portable `OpTermix-<version>-x64.zip` with the same files is also in the release.

## Upgrading from Herdr REA 0.8.0

Just run the 0.9.0 MSI. It replaces the old install, moves your settings once and keeps your running terminals (no "close these applications" prompt, no reboot). Details: [[Upgrading from 0.8.0|Upgrading-from-0.8.0]].

## Uninstall

Settings → Apps → Installed apps → **OpTermix** → Uninstall. Quit OpTermix first. Your settings in `%USERPROFILE%\.config\optermix` are kept; delete that folder yourself to remove them.

If you turned on *Keep remote access after sign-in*, turn it off first in Settings → Ecosystem (or run `optermix-connector autostart disable`), then `optermix-connector stop`.

## Coding agents

Agents (Claude Code, Codex, Copilot, Antigravity, Pi, OpenCode, …) are not included. Install them yourself; OpTermix finds the ones on each machine (Settings → Agents) and starts them in a terminal.
