# OpTermix

**One Terminal. Infinite Agents. Anywhere.**

OpTermix is a desktop app for terminals and coding agents on **Windows** and **Linux**. A self-hosted **Hub** brings the same terminals to a browser and to **Android** phones and tablets.

- Keep work in **spaces**, split **tabs** into **panes**.
- See which coding agents (Claude Code, Codex, Copilot, OpenCode, …) need you.
- Open your other machines over **SSH**: files, editor, Git and search work there too.
- Close the window and your terminals **keep running**.
- Pair your desktops, phones and tablets with your own **Hub**. There is no account and no service in between.

> **Latest release: [OpTermix 0.16.0](https://github.com/iampmpksamy/OpTermix/releases/latest)** (2026-12-24): PostgreSQL for the Hub, if you want it. If you run a Hub older than 0.15.1, update it: 0.15.1 fixed the limit on wrong passwords. See [Upgrading](Upgrading).

## Start here

| | |
|---|---|
| Install on Windows 10/11 | [Install on Windows](Install-Windows) |
| Install on Linux (Ubuntu 24.04) | [Install on Linux](Install-Linux) |
| Install on Android 10 or later | [Android app](Android-App) |
| Run the Hub (browser and phone access) | [Self-hosted Hub](Self-hosted-Hub) |
| Two-factor sign-in and encrypted backups | [PostgreSQL and backups](PostgreSQL-and-Backups) |
| Everyday use and shortcuts | [Using OpTermix](Using-OpTermix) |
| Move to a newer version, or back | [Upgrading](Upgrading) |
| Problems | [Troubleshooting and FAQ](Troubleshooting-FAQ) |
| What's next | [Releases and roadmap](Releases-and-Roadmap) |
| Developers | [Build from source](Build-from-source) |

## About

OpTermix was called **Herdr REA** until 0.8.0. It is built from the Apache-2.0 [herdr-app](https://github.com/herdrdev/herdr-app) source (native Rust + GPUI, Ghostty terminal emulation) and runs its terminals in [herdr-core](https://github.com/herdrdev/herdr-core). **It is not an official Herdr release.** What it is built from and what was changed: [NOTICE.md](https://github.com/iampmpksamy/OpTermix/blob/main/NOTICE.md). License: Apache-2.0.
