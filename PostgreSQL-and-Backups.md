# PostgreSQL and backups

From 0.16.0 a Hub can keep its data in PostgreSQL. **It is optional.** A Hub stays on SQLite until you move it, and you can move back.

| | SQLite (default) | PostgreSQL |
|---|---|---|
| Two-factor sign-in (authenticator app, recovery codes) | no | yes, when you turn it on in Settings → Account |
| Backups | `./backup.sh`, when you run it | every day and every change after it, encrypted; restore to a chosen second |
| Audit log | yes | yes, and changes to it can be detected |
| Memory | | up to 1.3 GB more |

## Move to PostgreSQL

1. Make **two key pairs** on a computer that is **not** the Hub's: one for backups, one for recovery. `age-keygen` from [age](https://age-encryption.org) 1.3 or newer makes them.
2. Keep both **private** keys in a password manager and one more copy elsewhere. **Without them nobody can read a backup.** Put only the **public** keys into `.env` on the Hub, with `COMPOSE_PROFILES=postgres,backup`.
3. Run `./install.sh`. PostgreSQL and the backup job start; the Hub is still on SQLite.
4. If the Hub is behind a proxy, set up [the proxy socket](https://github.com/iampmpksamy/OpTermix/blob/main/docs/SELF-HOST-DEPLOYMENT.md#the-proxy-socket).
5. Run `./move-database.sh to-postgres`. The Hub stops for a minute or two, and terminals inside its container end. If the move fails, the Hub starts on SQLite again.

Devices, keys and signed-in browsers survive the move.

## Move back

`./move-database.sh to-sqlite` brings everything back with the changes made since. It is refused while two-factor sign-in is on, so turn that off first. Do this **before** you go back to 0.15.1 or older.

## Backups

- The backups are on the same host as the database. **Copy them to another place regularly.**
- The Hub's `workspace` and `home` folders are **not** in them.
- `./restore-postgres.sh` restores into a new volume and leaves the running database alone.
- A restore also undoes security changes made after that moment: a device you revoked since is valid again. Check **My devices** and **Signed-in browsers** afterwards.

## CasaOS tile

`deployment/casaos/move-tile.sh` does the same for the tile. It is tested on a copy of the tile, **not yet with CasaOS itself**. After a tile has moved, do not apply the plain `docker-compose.yml` to it.

Full guides: [PostgreSQL (optional)](https://github.com/iampmpksamy/OpTermix/blob/main/docs/SELF-HOST-DEPLOYMENT.md#postgresql-optional) · [POSTGRES-BACKUP.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/POSTGRES-BACKUP.md)
