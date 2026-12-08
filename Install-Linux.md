# Install on Linux (Ubuntu 24.04 x86-64)

Download from the [latest release](https://github.com/iampmpksamy/OpTermix/releases/latest) and check the files against `SHA256SUMS.txt`:

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## .deb package

```sh
sudo apt install ./optermix_0.9.0_amd64.deb
```

Installs to `/opt/optermix` with an `optermix` launcher and a menu entry. herdr-core is included. No service, autostart entry or maintainer script is installed. It replaces the old `herdr-rea` package; the old command names stay as links for one release.

## Portable .tar.gz

```sh
tar -xzf OpTermix-0.9.0-linux-x86_64.tar.gz
cd OpTermix-0.9.0-linux-x86_64 && ./optermix
```

## Notes

- Works on X11 and Wayland. Settings live in `~/.config/optermix`.
- An official Herdr can stay installed beside it (separate settings and core session).
- Packages are **unsigned**: always check the checksums.
- Uninstall: `sudo apt remove optermix`. Settings in `~/.config/optermix` are kept.

More: [LINUX-INSTALLATION.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/LINUX-INSTALLATION.md) · [LINUX-TROUBLESHOOTING.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/LINUX-TROUBLESHOOTING.md)
