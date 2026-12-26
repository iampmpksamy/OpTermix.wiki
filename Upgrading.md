# Upgrading

Upgrades keep your settings, pairing, device keys and running terminals. Read the section for your version in the [migration guide](https://github.com/iampmpksamy/OpTermix/blob/main/docs/MIGRATION-GUIDE.md) first; it also has the way back.

## Desktop and Android

| | How |
|---|---|
| Windows | Run the newer MSI. To go back, uninstall first: the installer does not downgrade. |
| Linux | `sudo apt install ./optermix_<version>_amd64.deb` |
| Android | Open the newer APK. The pairing stays. |

## Hub

From `deployment/self-host/` of the newer release:

```sh
./backup.sh                 # SQLite; a Hub on PostgreSQL has its own backups
# set OPTERMIX_VERSION in .env to the new version (an old .env may say REA_VERSION)
./install.sh
./healthcheck.sh
```

CasaOS tile: apply `deployment/casaos/docker-compose.yml` of the newer release. A tile that moved to PostgreSQL uses `move-tile.sh` instead.

## What to know, by version

| Coming from | Note |
|---|---|
| 0.15.1 | 0.16.0 stays on SQLite. [PostgreSQL](PostgreSQL-and-Backups) is a separate step. |
| 0.15.0 or older | **Security:** 0.15.1 fixed the Hub's limit on wrong passwords. Update every Hub. |
| 0.14.x or older | A core that is already running keeps its old PATH, so `hc` may be the older one until you log in again or reboot. |
| 0.13.x or older | The program is `optermix-desktop`, and the Hub's settings are `OPTERMIX_*`. The old names still work. |
| 0.9.x or older | The Hub's database changes on the first start. The Hub saves a copy first; going back to 0.9.x means restoring it. |
| 0.8.0 (Herdr REA) | The rename. See [Upgrading from 0.8.0](Upgrading-from-0.8.0). |

## Going back from PostgreSQL

0.15.1 and older cannot read PostgreSQL. Run `./move-database.sh to-sqlite` before you go back to them.
