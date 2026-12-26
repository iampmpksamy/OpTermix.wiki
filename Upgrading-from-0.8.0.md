# Upgrading from Herdr REA 0.8.0 to OpTermix 0.9.0

> This page is about the rename in 0.9.0. For newer versions see [Upgrading](Upgrading).

0.9.0 is a **rename, not a new product**. An upgrade keeps your settings, layouts, mods, paired Hub, device keys, autostart choice, running terminals and the Hub's data. Nothing has to be paired, signed in or set up again.

## What changes

| | 0.8.0 | 0.9.0 |
|---|---|---|
| Name | Herdr REA | OpTermix |
| Settings folder | `~/.config/herdr-rea` | `~/.config/optermix` (moved once, on the first start) |
| Windows installer | `HerdrREA-<v>-x64.msi` | `OpTermix-<v>-x64.msi` (same upgrade code: replaces the old one) |
| Windows folder | `%LOCALAPPDATA%\Programs\Herdr REA` | `%LOCALAPPDATA%\Programs\OpTermix` |
| Linux package | `herdr-rea` | `optermix` |
| Connector | `herdr-rea-connector` | `optermix-connector` (autostart entry rewritten once) |
| Hub image / name | `herdr-rea-gateway` / "Herdr REA Hub" | `optermix-hub` / "OpTermix Hub" |
| GitHub | `iampmpksamy/Herdr-REA` | `iampmpksamy/OpTermix` (old links redirect) |

## What stays the same

Core sessions, key-store item names (no secret is read or rewritten), the Hub's id, key, database and sign-in, the `REA_*` / `HERDR_*` environment variables and the protocol.

## How

- **Windows:** run the 0.9.0 MSI. A running 0.8.0 core is moved aside to `%LOCALAPPDATA%\OpTermix\legacy-core` and keeps running, so your terminals survive. A later install removes that folder once the core has ended.
- **Linux:** `sudo apt install ./optermix_0.9.0_amd64.deb`.
- **Hub:** follow the Hub section of the migration guide (backup first; never a plain `docker compose up`).

Full steps and **rollback**: [MIGRATION-GUIDE.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/MIGRATION-GUIDE.md).
