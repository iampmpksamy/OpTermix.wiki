# Self-hosted Hub (OpTermix in a browser and on a phone)

The Hub is a small server you run yourself. It serves OpTermix as an installable web app:

- sign in, real terminals that keep running when the page closes;
- SSH machines, Files, Git changes and agent status;
- desktop, tablet and phone layouts;
- **paired desktops:** your Windows and Linux desktops link to the Hub through `optermix-connector`, which only dials out (nothing listens on the desktop);
- **paired phones and tablets:** see [Android app](Android-App).

It is **private by default** (127.0.0.1).

## Install

You need Docker with Compose, and this repository checked out at the release you want:

```sh
git clone --branch v0.16.0 https://github.com/iampmpksamy/OpTermix.git
cd OpTermix/deployment/self-host
cp .env.example .env     # review it
./install.sh             # builds the image, starts it, tells you where the setup token is
```

Open http://127.0.0.1:8787, enter the setup token and create the owner. Use `./install.sh --no-build` to apply later changes of `.env`; do not run a plain `docker compose up`.

On 6DAiNAS-OS / CasaOS it runs as one tile: [`deployment/casaos/`](https://github.com/iampmpksamy/OpTermix/tree/main/deployment/casaos).

## Turn on desktops and phones

Both are off at first. Each needs a setting in `.env` **and** the owner's switch in the web app, **Settings → Server connection**:

| | `.env` | Switch |
|---|---|---|
| Windows and Linux desktops | `OPTERMIX_HUB_CONNECTORS=1` | Allow desktop connections |
| Phones and tablets | `OPTERMIX_HUB_MOBILE=1` | Allow phones and tablets |

Then open **Pair a device** in the web app. On a desktop, pair from Settings → Ecosystem. Compare the fingerprint and approve on the Hub.

## HTTPS and reaching it from outside

Put HTTPS in front with the included Caddy profile, Tailscale, or Cloudflare Tunnel. Use Cloudflare Tunnel only together with Cloudflare Access. Set `OPTERMIX_HUB_ORIGINS` to the address in your browser and `OPTERMIX_HUB_COOKIE_SECURE=1`.

**Behind a proxy, use the proxy socket** (from 0.16.0): with `OPTERMIX_HUB_PROXY_SOCKET=/run/proxy/hub.sock` the proxy reaches the Hub over a Unix socket. Only the proxy's user is let in, and only there does a header name the visitor's address. With the older `OPTERMIX_HUB_TRUSTED_PROXIES`, any program on the Hub's host can choose the address used for the sign-in limit and the audit log. Steps: [the proxy socket](https://github.com/iampmpksamy/OpTermix/blob/main/docs/SELF-HOST-DEPLOYMENT.md#the-proxy-socket).

## Setting names

Settings are `OPTERMIX_*` since 0.14.0. The older `REA_*` names in a kept `.env` still work. If both names of one setting have different values, the Hub does not start and names both.

## Backup

`./backup.sh --workspace` saves the database, the Hub's key and the workspace folder; `./restore.sh` puts them back. Treat backups as secrets. A Hub on PostgreSQL has its own encrypted backups: [PostgreSQL and backups](PostgreSQL-and-Backups).

## Safety model

- Remote access from the Hub to a desktop is **off** until you turn it on; typing, starting terminals, files, Git and answering agents each have their own switch.
- Files are limited to the folders you share; no writes to dotfiles or `.git`; writing with Git needs its own permission. Git hooks never run from the Hub.
- Only one device controls a terminal at a time; others watch. Nothing typed is ever replayed after a reconnect.
- Wrong passwords are limited: five in ten minutes from one address.
- Revoke a device at any time; its terminals keep running.

Docs: [SELF-HOST-DEPLOYMENT.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/SELF-HOST-DEPLOYMENT.md) · [WEB-INSTALLATION.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/WEB-INSTALLATION.md) · [DEVICE-PAIRING.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/DEVICE-PAIRING.md) · [DESKTOP-CONNECTOR.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/DESKTOP-CONNECTOR.md)
