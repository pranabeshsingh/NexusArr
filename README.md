# NexusArr

> **NexusArr** is a unified, self-hosted media management hub, server control center, and downloader orchestration dashboard.

---

## 🌟 Overview

NexusArr brings all your media automation tools, download clients, media servers, and server telemetry into a single, cohesive, and high-performance control center.

- **Unified Media Stack**: Control Sonarr, Radarr, Lidarr, Readarr, Prowlarr, Bazarr, and Whisparr from a single interface.
- **Downloader Hub**: Direct management of qBittorrent, SABnzbd, Transmission, and NZBGet with real-time transfer sparklines, speed limiters, and queue sorting.
- **Media Streams & Discovery**: Monitor active Plex / Jellyfin streams, transcode metrics, and discover trending releases with 1-click request dispatch.
- **Hardware Telemetry & Server Tools**: Live per-core CPU load, RAM usage, storage breakdown, 24h network throughput, Docker container controls, Systemd service actions, Fail2ban IP unban, and Tailscale mesh status.
- **Dynamic Theming**: 6 curated glassmorphic themes (Solar Amber, Emerald Glass, Amethyst Purple, Cyberpunk Cyan, Crimson Red, OLED Midnight).
- **Self-Hosted & Isolated**: 100% self-contained with embedded SQLite, zero external telemetry, and easy Docker deployment.

---

## 📚 Project Documentation

The complete technical design and implementation plans are organized in the [`docs/`](./docs/) directory:

1. **[Architecture & Technical Design](./docs/ARCHITECTURE.md)**: System design, data storage layer, provider model, security, and deployment models.
2. **[API Specification](./docs/API_SPECIFICATION.md)**: Complete REST API and WebSocket protocols for telemetry, services, and media proxies.
3. **[UI / UX Design & Aesthetics](./docs/UI_UX_DESIGN_SPEC.md)**: Glassmorphic styling rules, color themes, responsive layouts, and PWA specifications.
4. **[Service Integrations Guide](./docs/SERVICE_INTEGRATIONS.md)**: External API contracts for *Arr apps, downloaders, media servers, and OS services.
5. **[Development Roadmap & Phases](./docs/ROADMAP_AND_PHASES.md)**: Phase-by-phase task breakdown and milestones.

---

## 🚀 Development Roadmap Summary

- **Phase 1**: Project Foundation, SQLite Persistence & Design Tokens
- **Phase 2**: Telemetry Collector, Real-time WebSockets & System Service Actions
- **Phase 3**: *Arr Media Manager (Sonarr, Radarr, Calendar, Queue, Manual Grab)
- **Phase 4**: Downloader Hub (qBittorrent, SABnzbd, Speed Limits, Torrent Manager)
- **Phase 5**: Media Streams (Plex/Jellyfin), Fail2ban, Tailscale & Web Terminal
- **Phase 6**: Command Palette (`Ctrl+K`), PWA Polish & Docker Release
