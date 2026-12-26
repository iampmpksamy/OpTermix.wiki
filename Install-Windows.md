# Install on Windows (10/11 x64)

1. Download `OpTermix-<version>-x64.msi` from the [latest release](https://github.com/iampmpksamy/OpTermix/releases/latest).
2. Check it: compare its SHA-256 with `SHA256SUMS-windows.txt` from the same release.
   ```powershell
   Get-FileHash .\OpTermix-0.16.0-x64.msi -Algorithm SHA256
   ```
3. Double-click the MSI. It installs **for your user only** (no administrator rights) into `%LOCALAPPDATA%\Programs\OpTermix` and adds **OpTermix** to the Start menu. herdr-core is included.

The installer is **unsigned** (code signing is planned), so Windows SmartScreen may warn: choose *More info → Run anyway*.

A portable `OpTermix-<version>-x64.zip` with the same files is also in the release.

## Commands in a terminal

The installer adds its `bin` folder to the end of your user PATH. Open a new terminal, then:

- `opx` runs OpTermix commands: `opx ls`, `opx status`, `opx connector status`. `opx --help` lists them.
- `hc` runs the bundled herdr-core.

An `opx` or `hc` you installed earlier keeps its place on PATH. The program itself is `optermix-desktop.exe`; `optermix.exe` still starts it until 1.0.

## Upgrade

Run the newer MSI over the old one. From 0.15.0 the installer stops the connector and closes the window by itself. Your terminals keep running. Details: [Upgrading](Upgrading).

## Uninstall

Settings → Apps → Installed apps → **OpTermix** → Uninstall. Quit OpTermix first. Your settings in `%USERPROFILE%\.config\optermix` are kept; delete that folder yourself to remove them.

If you turned on *Keep remote access after sign-in*, turn it off first in Settings → Ecosystem (or run `optermix-connector autostart disable`), then `optermix-connector stop`.

## Coding agents

Agents (Claude Code, Codex, Copilot, Antigravity, Pi, OpenCode, …) are not included. Install them yourself; OpTermix finds the ones on each machine (Settings → Agents) and starts them in a terminal.
