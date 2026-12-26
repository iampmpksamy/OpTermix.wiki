# Troubleshooting and FAQ

**Is OpTermix an official Herdr product?**
No. It is an independent product built from the Apache-2.0 herdr-app source. Do not use upstream Herdr's installer for it.

**Windows SmartScreen warns about the installer.**
The MSI is unsigned (signing is planned). Check its SHA-256 against `SHA256SUMS-windows.txt`, then *More info → Run anyway*.

**How do I check where a download was built?**
From 0.13.0 the Windows and Linux packages have a build attestation. With a recent GitHub CLI: `gh attestation verify <file> -R iampmpksamy/OpTermix`.

**I upgraded on Windows and see `%LOCALAPPDATA%\OpTermix\legacy-core`.**
That is the 0.8.0 core that was running during the upgrade, moved aside so your terminals kept running. It is removed by a later install once that core has ended. You can also stop it yourself (this ends those terminals).

**After the upgrade the app says "Close the old Herdr REA window to finish the move".**
An old 0.8.0 window was still open. 0.9.0 uses the old settings folder this time; close the old window and the next start finishes the move.

**Do I need to pair again after an upgrade?**
No. Device keys and pairing are kept.

**Will my running terminals survive closing the window?**
Yes. Closing the window leaves them running in herdr-core; closing a pane or tab ends them. A reboot ends them; OpTermix then tells you which programs ended and reopens a shell in the same folder (nothing is re-run).

**The Hub says "Too many failed sign-ins".**
Five wrong passwords in ten minutes from one address. Wait ten minutes. If this hits everyone at once behind a proxy, the Hub sees only the proxy's address: set up [the proxy socket](https://github.com/iampmpksamy/OpTermix/blob/main/docs/SELF-HOST-DEPLOYMENT.md#the-proxy-socket).

**"Request from an origin this gateway does not serve".**
The address in your browser is not in `OPTERMIX_HUB_ORIGINS`. It must match exactly, with `https://` and the port.

**I cannot pair a phone or a desktop.**
Each needs a setting on the Hub and a switch in the web app: see [Self-hosted Hub](Self-hosted-Hub).

**I cannot find two-factor sign-in.**
It exists only on a Hub that uses [PostgreSQL](PostgreSQL-and-Backups).

**`hc` in a terminal is an older version.**
Update to 0.15.0 or later, then log in again or reboot. A running core keeps the PATH it started with.

**The Hub warns "listening on 0.0.0.0 (not loopback)".**
Expected inside its container. Keep the published port on 127.0.0.1 and put HTTPS in front.

**Linux: where are logs and settings?**
`~/.config/optermix`. See [LINUX-TROUBLESHOOTING.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/LINUX-TROUBLESHOOTING.md).

More about the Hub: [WEB-TROUBLESHOOTING.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/WEB-TROUBLESHOOTING.md) (it still uses the older `REA_*` setting names).

Found a bug? Open an [issue](https://github.com/iampmpksamy/OpTermix/issues).
