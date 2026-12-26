# Install on Linux (Ubuntu 24.04 x86-64)

Other distributions and ARM64 are not built or tested yet.

Download from the [latest release](https://github.com/iampmpksamy/OpTermix/releases/latest) and check the files against `SHA256SUMS.txt`:

```sh
sha256sum -c SHA256SUMS.txt --ignore-missing
```

## .deb package

```sh
sudo apt install ./optermix_0.16.0_amd64.deb
```

Installs to `/opt/optermix` with a menu entry. herdr-core is included. No service or autostart entry is installed.

## Portable .tar.gz

```sh
tar -xzf OpTermix-0.16.0-linux-x86_64.tar.gz
cd OpTermix-0.16.0-linux-x86_64 && ./optermix-desktop
```

The archive does not install the libraries it needs; the list is in [LINUX-INSTALLATION.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/LINUX-INSTALLATION.md).

## Commands in a terminal

- `optermix-desktop` starts the app. The old name `optermix` works until 1.0.
- `opx` runs OpTermix commands: `opx ls`, `opx status`, `opx connector status`. `opx --help` lists them.

## Notes

- Works on X11 and Wayland. Settings live in `~/.config/optermix`.
- An official Herdr can stay installed beside it (separate settings and core session).
- Packages are **unsigned**: always check the checksums.
- Upgrade: install the newer package over the old one. See [Upgrading](Upgrading).
- Uninstall: `sudo apt remove optermix`. Settings in `~/.config/optermix` are kept.

More: [LINUX-INSTALLATION.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/LINUX-INSTALLATION.md) · [LINUX-TROUBLESHOOTING.md](https://github.com/iampmpksamy/OpTermix/blob/main/docs/LINUX-TROUBLESHOOTING.md)
