# Self-hosted Hub (OpTermix in a browser)

The Hub is a small server you run yourself (one container). It serves OpTermix as an installable web app:

- sign in, real terminals that keep running when the page closes;
- SSH machines, Files, Git changes and agent status;
- desktop, tablet and phone layouts;
- **paired desktops:** your Windows and Linux desktops link to the Hub through `optermix-connector`, which only dials out (nothing listens on the desktop). Pair from Settings → Ecosystem, compare the fingerprint, and approve on the Hub.

It is **private by default** (127.0.0.1). Put HTTPS in front with your own reverse proxy, Tailscale or Cloudflare Tunnel.

## Install

```sh
cd deployment/self-host
cp .env.example .env     # review it
./install.sh
```

On 6DAiNAS-OS / CasaOS it runs as one tile: `deployment/casaos/`.

## Safety model

- Remote access from the Hub to a desktop is **off** until you turn it on; typing, starting terminals, files, Git and answering agents each have their own switch.
- Files are limited to the folders you share; no writes to dotfiles or `.git`; Git is read-only unless enabled.
- Only one device controls a terminal at a time; others watch. Nothing typed is ever replayed after a reconnect.
- Revoke a device at any time; its terminals keep running.

Docs: [SELF-HOST-DEPLOYMENT.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/SELF-HOST-DEPLOYMENT.md) · [WEB-INSTALLATION.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/WEB-INSTALLATION.md) · [DEVICE-PAIRING.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/DEVICE-PAIRING.md) · [DESKTOP-CONNECTOR.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/DESKTOP-CONNECTOR.md)
