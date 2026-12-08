# CS2-ESP Offsets and Web Radar Assets

This repository provides the maintained offset data and backup Web Radar assets used by [CS2-ESP](https://cs2-esp.xyz/). It is a public infrastructure repository, not the source code for the CS2-ESP launcher, desktop overlay, backend, or hosted radar service.

## What is maintained here

- Counter-Strike 2 offset data consumed by the desktop application
- Backup map and interface assets used by the browser-based radar
- Automated update output and resource status information
- Recovery resources used when a primary asset source is unavailable

The public files may change when Counter-Strike 2 updates or when the consuming applications require a different format. Consumers should treat the published resources as versioned operational data rather than a permanent third-party API.

## How the repository fits into CS2-ESP

```mermaid
flowchart LR
    A[Counter-Strike 2 update] --> B[Offset and asset maintenance]
    B --> C[This repository]
    C --> D[CS2-ESP launcher]
    C --> E[Web Radar asset fallback]
    D --> F[Desktop ESP overlay]
    E --> G[Browser-based Web Radar]
```

The desktop overlay and Web Radar can run together during the same session. The overlay keeps selected information on the Windows display, while the radar provides a separate browser view for another monitor, phone, or tablet.

- See the [CS2 Web Radar overview](https://cs2-esp.xyz/web-radar) for screenshots and an explanation of the browser view.
- Follow the [CS2-ESP setup documentation](https://cs2-esp.xyz/documentation) for installation, configuration, Web Radar setup, and troubleshooting.
- Visit the [official CS2-ESP website](https://cs2-esp.xyz/) for current product information and access options.

## Repository layout

| Path | Purpose |
| --- | --- |
| `offsets/` | Maintained game-offset output consumed by compatible CS2-ESP builds |
| `webradar/` | Backup map and interface resources for the Web Radar |
| `.github/` | Automated maintenance workflows and repository templates |
| `CHANGELOG.md` | Human-readable notes for meaningful resource or format changes |
| `SECURITY.md` | Private reporting instructions for security-sensitive problems |

Exact file names inside the resource directories may change. Check the current directory contents and update history before depending on a particular path.

## Update behavior

Offset updates may be published automatically after relevant Counter-Strike 2 changes. Web Radar assets are updated when maps or resource requirements change. An automated commit confirms that files changed; it does not, by itself, promise compatibility with every application or game build.

For meaningful format or integration changes, review [CHANGELOG.md](CHANGELOG.md) and the repository's Releases page.

## Issues and contributions

Use the issue templates for reproducible problems involving missing, stale, or malformed public resources. Do not post license keys, account details, private session links, executable files, or other sensitive information in a public issue.

See [CONTRIBUTING.md](CONTRIBUTING.md) before opening an issue or pull request. Security-sensitive reports should follow [SECURITY.md](SECURITY.md).

## Scope and affiliation

This repository intentionally does not publish the proprietary CS2-ESP application source. Public availability of the resource files does not grant access to the launcher, overlay, backend, or hosted services.

CS2-ESP is third-party software and is not affiliated with or endorsed by Valve Corporation. Counter-Strike and related marks belong to their respective owners. Use of third-party game software can carry account and enforcement risk; no account-safety or uninterrupted-compatibility guarantee is implied by these files.

