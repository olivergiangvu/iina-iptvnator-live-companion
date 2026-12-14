# IPTVnator Live Companion for IINA

Watch Live TV and Catch-up from IPTVnator in IINA, with programme titles, original broadcast hours and channel logos in IINA and supported macOS Now Playing views.

[![Stable](https://img.shields.io/badge/Stable-v0.1.2-blue)](https://github.com/olivergiangvu/iina-iptvnator-live-companion/releases/tag/v0.1.2)

[Download](https://github.com/olivergiangvu/iina-iptvnator-live-companion/releases/tag/v0.1.2) · [Installation](docs/INSTALLATION.md) · [Updates and help](docs/OPERATIONS.md)

## What it does

- Live programme updates and Catch-up original broadcast times.
- Channel artwork and readable playback titles.
- Native IINA playback, with no change to video or separate VOD plugins.

```mermaid
flowchart LR
  A[IPTVnator] --> B[Launcher] --> I[IINA]
  A --> M[Local metadata companion]
  M --> P[IINA Live Companion plugin] --> I
```

## Install

**Requirements:** macOS, IINA 1.5.0 in Applications, IPTVnator 0.25 nightly with an Xtream playlist and Remote Control on localhost:8765, Python 3.10+.

Three separate components are required:

| Component | Version | Install |
| --- | --- | --- |
| [Playback launcher](docs/LAUNCHER.md) | 1.1 | Install once and select as IPTVnator's VLC-style external player |
| [Metadata service](docs/METADATA_COMPANION.md) | 0.1.2 | Install once as a macOS LaunchAgent |
| IINA plugin | 0.1.2 | Install .iinaplgz in IINA Settings → Plugins |

Download the three assets from the release and follow [Installation](docs/INSTALLATION.md), or use its Git-based installation method. The .iinaplgz alone does not install the launcher or metadata service. Use a permanent folder for the service.

After setup, open a channel from IPTVnator and check IINA playback, programme details and logo. Test Catch-up separately. Check the local metadata service:

```bash
curl -fsS http://127.0.0.1:8766/health
```

## Update and troubleshoot

Existing users should follow [Operations](docs/OPERATIONS.md), not reinstall the service. Keep the working launcher unless its version is intentionally changed; update the plugin separately and restart IINA.

Programme data and artwork depend on the provider. The companion does not invent missing times or guarantee native macOS artwork refresh. It is a localhost service, never a public API.

[Architecture](docs/ARCHITECTURE.md) · [Verification](docs/TESTING.md) · [Security](SECURITY.md) · [Changelog](CHANGELOG.md) · MIT license.
