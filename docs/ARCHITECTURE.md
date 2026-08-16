# NexusArr — Architecture & Technical Design Document

## 1. Executive Summary

**NexusArr** is a unified, self-hosted media management hub, server control center, and downloader orchestration platform. It provides a single consolidated web and mobile-responsive interface to monitor, manage, and automate the entire personal media stack.

---

## 2. Core Design Principles

1. **Zero Cloud Dependencies**: 100% self-hosted, offline-capable, with zero telemetry or third-party phone-home requirements.
2. **High-Performance & Low Overhead**: Minimal CPU/RAM footprint on host servers (runs efficiently on low-power NAS devices, VPSs, and high-end homelabs).
3. **Resilient Multi-Instance Management**: Native support for multiple instances per service type (e.g., 4K Movie Radarr + 1080p Radarr, Anime Sonarr + TV Sonarr, multiple qBittorrent download nodes).
4. **Unified Control & Direct Action**: Not just a read-only monitoring dashboard, but an actionable control plane capable of interactive imports, manual release searches, speed limiting, database backups, security unbans, and remote commands.
5. **Aesthetic & Responsive Excellence**: Modern glassmorphic dark-mode UI with dynamic theming, micro-animations, real-time telemetry streaming, and PWA mobile compatibility.

---

## 3. High-Level System Architecture

```mermaid
graph TB
    subgraph "Clients"
        Browser[Desktop Browser]
        Mobile[Mobile / Tablet PWA]
    end

    subgraph "NexusArr Self-Hosted Core"
        ReverseProxy[Nginx / Built-in Reverse Proxy]
        
        subgraph "NexusArr Server"
            HTTP[HTTP / REST API Gateway]
            WS[WebSocket Real-time Engine]
            Auth[Session & API Key Auth Guard]
            TaskManager[Background Task Scheduler]
            MetricsEngine[Telemetry Collector]
            DB[(SQLite Database\nWAL Mode)]
        end
    end

    subgraph "Automated Media Stack"
        Sonarr[Sonarr v3/v4]
        Radarr[Radarr v3/v5]
        Lidarr[Lidarr]
        Readarr[Readarr]
        Prowlarr[Prowlarr / Jackett]
        Bazarr[Bazarr]
        Whisparr[Whisparr]
    end

    subgraph "Download Clients"
        qBit[qBittorrent]
        SAB[SABnzbd]
        Trans[Transmission]
        NZBGet[NZBGet]
        Deluge[Deluge]
    end

    subgraph "Media Servers & Requests"
        Plex[Plex Media Server]
        Jellyfin[Jellyfin / Emby]
        Overseerr[Overseerr / Jellyseerr]
    end

    subgraph "System & Security"
        DockerSocket[/var/run/docker.sock]
        SystemdDbus[Systemd D-Bus / CLI]
        F2B[Fail2ban Log / Socket]
        Tailscale[Tailscale Local API]
        TerminalPTY[node-pty Shell / ttyd]
    end

    Browser <--> ReverseProxy
    Mobile <--> ReverseProxy
    ReverseProxy <--> HTTP
    ReverseProxy <--> WS

    HTTP <--> Auth
    WS <--> Auth
    Auth <--> DB
    TaskManager <--> DB
    MetricsEngine <--> DB

    HTTP <--> Sonarr
    HTTP <--> Radarr
    HTTP <--> Lidarr
    HTTP <--> Readarr
    HTTP <--> Prowlarr
    HTTP <--> Bazarr
    HTTP <--> Whisparr

    HTTP <--> qBit
    HTTP <--> SAB
    HTTP <--> Trans
    HTTP <--> NZBGet
    HTTP <--> Deluge

    HTTP <--> Plex
    HTTP <--> Jellyfin
    HTTP <--> Overseerr

    MetricsEngine <--> DockerSocket
    MetricsEngine <--> SystemdDbus
    MetricsEngine <--> F2B
    MetricsEngine <--> Tailscale
    WS <--> TerminalPTY
```

---

## 4. Component Breakdown

### 4.1 Backend Engine (Node.js + TypeScript)
- **Runtime**: Node.js (v20+ LTS) using TypeScript for strict type-safety.
- **Web Framework**: Express.js with async routing and custom middleware for request logging, error handling, and rate limiting.
- **Real-Time Gateway**: `ws` (WebSockets) for pushing live hardware metrics, download progress ticks, log streaming, and PTY terminal interactions.
- **Task Runner / Cron**: Native asynchronous interval runners for periodic service health checks, metrics history rolling, and automated backup schedules.

### 4.2 Data Storage Layer (SQLite + WAL)
- **Engine**: SQLite 3 with Write-Ahead Logging (`WAL`) enabled for concurrent reads and writes.
- **ORM / Query Builder**: Lightweight query abstraction layer with schema migrations.
- **Data Persistence**:
  - `instances`: Registered service instances, host URLs, encrypted API keys, tags, and display order.
  - `user_preferences`: Active theme, refresh intervals, visible dashboard widgets, notification preferences.
  - `metric_snapshots`: Rolling 24-hour time-series data for CPU, memory, network I/O, and disk throughput sparklines.
  - `activity_audit`: Log of actions triggered from NexusArr (e.g. backup executed, service restarted, download paused).

### 4.3 Service Integration Provider Model
All external services follow a standardized `ServiceAdapter` interface:
```typescript
export interface ServiceAdapter {
  id: string;
  name: string;
  type: ServiceType;
  testConnection(): Promise<ConnectionStatus>;
  getOverview(): Promise<ServiceOverview>;
  getQueue?(): Promise<QueueItem[]>;
  getCalendar?(start: Date, end: Date): Promise<CalendarItem[]>;
  executeAction?(action: string, payload?: any): Promise<ActionResult>;
}
```

---

## 5. Security & Isolation Architecture

1. **Credential Encryption**: All external API keys, tokens, and basic auth credentials stored in SQLite are encrypted at rest using AES-256-GCM with a server master secret.
2. **Local Socket & System Access**:
   - Docker socket access is read-only by default for telemetry, with explicit configuration required for container restarts.
   - Shell/Terminal features require master administrator authentication and can be entirely disabled via environment variable (`ENABLE_WEB_TERMINAL=false`).
3. **CORS & CSRF Protection**: Strict origin verification for WebSocket connections and REST endpoints.
4. **Proxy Pass-Through**: All external requests to *Arr apps and downloaders are brokered through the backend, avoiding CORS issues and hiding local network topology from client browsers.

---

## 6. Deployment Models

- **Docker Container**: Single container packaging the Node.js backend and pre-built frontend with volume mount for `/config`.
- **Docker Compose**: Pre-configured compose stack ready for homelab integration with existing media networks.
- **Bare Metal / Systemd**: Direct Node.js deployment running as a dedicated `nexusarr` system service.
