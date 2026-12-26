# Releases and roadmap

## Releases

| Version | Date | Highlights |
|---|---|---|
| **0.16.0** | 2026-12-24 | Hub: optional **PostgreSQL** with two-factor sign-in, encrypted backups and an audit log that shows tampering; a socket for the reverse proxy |
| 0.15.1 | 2026-12-24 | **Security:** the Hub's limit on wrong passwords also holds for attempts sent at the same moment |
| 0.15.0 | 2026-12-17 | `opx` command line; `hc` works in every Windows terminal; Windows upgrades with the app open |
| 0.14.1 | 2026-12-15 | Hub terminals start in bash |
| 0.14.0 | 2026-12-15 | The program is `optermix-desktop`; the Hub's settings are `OPTERMIX_*` |
| 0.13.0 | 2026-12-15 | herdr-core checked by checksum; Git safe mode; software bill of materials and build attestations |
| 0.12.0 | 2026-12-10 | Android 10 and 32-bit phones; web pages scroll in small windows |
| 0.11.0 | 2026-12-09 | Pair a phone by QR code; Get the apps |
| 0.10.0 | 2026-12-09 | **OpTermix for Android** |
| 0.9.1 | 2026-12-08 | New main layout; run your terminals in WSL |
| 0.9.0 | 2026-12-08 | Renamed to **OpTermix**; the upgrade keeps everything |
| 0.8.0 | 2026-11-28 | Unified ecosystem **Hub**: device pairing, desktop connector, workspace sync, Needs You |
| 0.7.0 | 2026-11-28 | Secure web app and self-hosted gateway (no packages published) |
| 0.6.0 | 2026-11-24 | Native Linux desktop (Ubuntu 24.04) |
| 0.5.0 | 2026-11-24 | Reliability: reports programs ended by a restart |
| 0.4.0 | 2026-11-24 | Coding agents: status, first message, delegate |
| 0.3.0 | 2026-11-24 | SSH and multiple machines |

Dates are those of the changelog. Downloads: [Releases](https://github.com/iampmpksamy/OpTermix/releases) · Changes: [CHANGELOG.md](https://github.com/iampmpksamy/OpTermix/blob/main/CHANGELOG.md)

## Roadmap to 1.0

| Milestones | What | Status |
|---|---|---|
| M01–M10 | Windows, Linux, SSH, agents, web, Hub, rename, Android | released |
| M11 | Architecture and plan for 1.0 | done |
| M12 | Pinned runtime, supply chain, new names | mostly released (0.13.0–0.15.0) |
| M13 | PostgreSQL, identity, tenant data | in progress; first part in 0.16.0 |
| M14–M17 | Authorization, SSH credential vault, connector relay, several users | planned |
| M18–M20 | Activity and security audit, session recording, NAS monitoring | planned |
| M21–M23 | Agent providers and usage, tasks and workflows, approvals | planned |
| M24–M27 | Web and desktop screens, iOS and macOS, memory and search, Wear OS | planned |
| M28–M30 | Hardening, acceptance tests, signed 1.0 release | planned |

Details: [ROADMAP-v2.md](https://github.com/iampmpksamy/OpTermix/blob/main/design/ROADMAP-v2.md) · [milestones on GitHub](https://github.com/iampmpksamy/OpTermix/milestones)
