# Troubleshooting and FAQ

**Is OpTermix an official Herdr product?**
No. It is an independent product built from the Apache-2.0 herdr-app source. Do not use upstream Herdr's installer for it.

**Windows SmartScreen warns about the installer.**
The MSI is unsigned (signing is planned). Check its SHA-256 against `SHA256SUMS-windows.txt`, then *More info → Run anyway*.

**I upgraded on Windows and see `%LOCALAPPDATA%\OpTermix\legacy-core`.**
That is the 0.8.0 core that was running during the upgrade, moved aside so your terminals kept running. It is removed by a later install once that core has ended. You can also stop it yourself (this ends those terminals).

**After the upgrade the app says "Close the old Herdr REA window to finish the move".**
An old 0.8.0 window was still open. 0.9.0 uses the old settings folder this time; close the old window and the next start finishes the move.

**Do I need to pair my desktop with the Hub again after 0.9.0?**
No. Device keys and pairing are kept.

**Will my running terminals survive closing the window?**
Yes. Closing the window leaves them running in herdr-core; closing a pane or tab ends them. A reboot ends them; OpTermix then tells you which programs ended and reopens a shell in the same folder (nothing is re-run).

**The Hub warns "listening on 0.0.0.0 (not loopback)".**
Expected inside its container. Keep the published port on 127.0.0.1 and put HTTPS in front.

**Linux: where are logs and settings?**
`~/.config/optermix`. See [LINUX-TROUBLESHOOTING.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/LINUX-TROUBLESHOOTING.md).

Found a bug? Open an [issue](https://github.com/iampmpksamy/OpTermix/issues).
