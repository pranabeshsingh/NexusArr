# NexusArr — API Specification Document

This document outlines the REST and WebSocket API architecture for NexusArr.

---

## 1. REST Endpoints Overview

All REST API endpoints are prefixed with `/api/v1`.

### 1.1 Authentication & Session
- `POST /api/v1/auth/login`: Authenticate with master credentials, returns session JWT or cookie.
- `POST /api/v1/auth/logout`: Invalidate current session.
- `GET /api/v1/auth/session`: Retrieve current user profile and permission level.

### 1.2 System & Hardware Telemetry
- `GET /api/v1/system/telemetry`: Hardware metrics snapshot.
  ```json
  {
    "cpu": {
      "overall": 14.5,
      "cores": [12.1, 15.3, 16.0, 14.8],
      "load_avg": [1.12, 1.45, 1.30],
      "temperature": 48.5
    },
    "memory": {
      "total_bytes": 34359738368,
      "used_bytes": 14817632256,
      "free_bytes": 19542106112,
      "percent": 43.12
    },
    "disks": [
      {
        "mount": "/",
        "filesystem": "/dev/nvme0n1p2",
        "total_bytes": 1000204886016,
        "used_bytes": 452194881536,
        "free_bytes": 548009996288,
        "percent": 45.21
      }
    ],
    "network": {
      "bytes_in_sec": 12582912,
      "bytes_out_sec": 4194304,
      "interfaces": ["eth0", "tailscale0"]
    },
    "uptime_seconds": 1284920
  }
  ```
- `GET /api/v1/system/network-history`: Rolling 24-hour historical network throughput data.
- `GET /api/v1/system/processes/top`: Top CPU/RAM consuming processes on host.

### 1.3 Service Manager & Actions
- `GET /api/v1/services`: List all registered services, status, latency, and endpoints.
- `POST /api/v1/services/control`: Start, stop, or restart a system service or container.
  ```json
  {
    "service_id": "radarr_4k",
    "action": "restart" // "start" | "stop" | "restart"
  }
  ```
- `POST /api/v1/services/action/master-kill`: Temporarily suspend heavy background tasks to free bandwidth/RAM (Turbo mode).
- `POST /api/v1/services/action/master-restore`: Restore suspended background tasks.
- `POST /api/v1/services/action/ssd-cleaner`: Run automated temp/cache cleaner.
- `POST /api/v1/services/action/db-backup`: Trigger SQLite online backup with integrity verification.

### 1.4 *Arr Media Endpoints (Unified Proxy)
- `GET /api/v1/arr/overview`: Aggregated status across all connected Sonarr, Radarr, Lidarr, and Readarr instances.
- `GET /api/v1/arr/calendar`: Unified release schedule across all media types with date range filtering (`?start=YYYY-MM-DD&end=YYYY-MM-DD`).
- `GET /api/v1/arr/queue`: Unified download and import queue across all *Arr instances.
- `DELETE /api/v1/arr/queue/:id`: Remove item from queue, with optional blacklist flag.
- `POST /api/v1/arr/queue/import`: Manually trigger interactive import for a stuck download.
- `GET /api/v1/arr/media/:type`: Paginated list of library items (`movies`, `series`, `albums`, `books`).
- `GET /api/v1/arr/media/:type/:id`: Detailed view including posters, file qualities, season packs, and history.
- `POST /api/v1/arr/media/search`: Manual release search across Prowlarr/Jackett indexers.
- `POST /api/v1/arr/media/grab`: Grab a specific release NZB/Torrent to send to downloader.

### 1.5 Download Client Management
- `GET /api/v1/downloaders/summary`: Combined download/upload rates, global speed limits, total active items.
- `GET /api/v1/downloaders/items`: Unified list of active, queued, seeding, and completed torrents/nzbs.
- `POST /api/v1/downloaders/control`: Batch action on items (`pause`, `resume`, `recheck`, `delete`, `set_speed_limit`).
- `POST /api/v1/downloaders/add`: Add download via Magnet URI, Torrent file upload, or NZB URL.

### 1.6 Media Servers & Streams (Plex, Jellyfin, Emby)
- `GET /api/v1/media-server/sessions`: Live stream telemetry (active users, player devices, transcode vs direct play, bitrates, ETA).
- `POST /api/v1/media-server/sessions/kill`: Terminate an active stream with custom message.

### 1.7 Security, Network & Diagnostics
- `GET /api/v1/security/fail2ban`: Status of active jails, total failures, and banned IP list.
- `POST /api/v1/security/fail2ban/unban`: Unban specific IP from specified jail.
- `GET /api/v1/security/tailscale`: Tailscale node status, MagicDNS address, and peer mesh overview.
- `GET /api/v1/security/ssl`: SSL certificate expiration date, issuer, days remaining.

---

## 2. WebSocket Protocol (`/ws`)

### 2.1 Message Channels & Subscriptions
Clients connect to `/ws` and send JSON subscription frames:
```json
{
  "type": "subscribe",
  "channels": ["telemetry", "downloads", "streams", "logs"]
}
```

### 2.2 Server Push Events
- `channel: telemetry`: Pushed every 2 seconds with CPU, RAM, Network speeds.
- `channel: downloads`: Pushed every 1 second when active downloads exist.
- `channel: streams`: Pushed on session start, pause, progress, stop.
- `channel: logs`: Streamed log lines from service outputs or system journal.
- `channel: terminal`: Bidirectional raw PTY stream for embedded terminal.
