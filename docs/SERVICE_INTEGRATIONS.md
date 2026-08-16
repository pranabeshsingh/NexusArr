# NexusArr — Service Integrations & Protocol Guide

This document details how NexusArr interfaces with third-party media applications, downloaders, media servers, and operating system services.

---

## 1. Media Automation (*Arr Ecosystem)

### 1.1 Sonarr (TV Shows) & Radarr (Movies)
- **Protocols**: REST API v3 / v5
- **Authentication**: `X-Api-Key: <API_KEY>` header or query param.
- **Key Endpoints Integrated**:
  - Library: `GET /api/v3/series` / `GET /api/v3/movie`
  - Calendar: `GET /api/v3/calendar?start=...&end=...`
  - Queue: `GET /api/v3/queue`
  - Release Search: `GET /api/v3/release?seriesId=...` / `GET /api/v3/release?movieId=...`
  - Manual Grab: `POST /api/v3/release`
  - Commands: `POST /api/v3/command` (Rescan, Refresh, Backup, CutoffUnmet)

### 1.2 Lidarr (Music) & Readarr (Books)
- **Protocols**: REST API v1
- **Authentication**: `X-Api-Key: <API_KEY>` header.
- **Key Endpoints Integrated**:
  - Library: `GET /api/v1/artist` / `GET /api/v1/author`
  - Albums / Books: `GET /api/v1/album` / `GET /api/v1/book`
  - Queue: `GET /api/v1/queue`

### 1.3 Prowlarr & Jackett (Indexers)
- **Protocols**: REST API v1
- **Authentication**: `X-Api-Key: <API_KEY>` header.
- **Capabilities**:
  - Real-time multi-indexer searching across Torznab and Newznab feeds.
  - Indexer health & rate limit monitoring.

### 1.4 Bazarr (Subtitles) & Whisparr
- **Protocols**: REST API v1
- **Capabilities**:
  - Subtitle status, missing subtitles sync, and wanted items search.

---

## 2. Download Clients

### 2.1 qBittorrent
- **Protocol**: Web API v2 (`/api/v2/...`)
- **Authentication**: Cookie-based session (`POST /api/v2/auth/login`) with automatic session keepalive.
- **Capabilities**:
  - Torrents listing with status, ratio, ETA, seeds, peers, progress (`GET /api/v2/torrents/info`).
  - Speed metrics & transfer stats (`GET /api/v2/transfer/info`).
  - Controls: Pause, Resume, Delete, Recheck, Set Category, Set Speed Limits.
  - Add Torrents: URL, Magnet URI, or Multipart file payload.

### 2.2 SABnzbd
- **Protocol**: JSON REST API (`/api?mode=...&apikey=...&output=json`)
- **Capabilities**:
  - Queue status, download rates, time remaining (`mode=queue`).
  - History & completed NZBs (`mode=history`).
  - Pause / Resume global queue or individual slots.
  - Add NZB by URL or file upload.

### 2.3 Transmission & NZBGet
- **Transmission**: JSON-RPC over HTTP (`/transmission/rpc` with `X-Transmission-Session-Id`).
- **NZBGet**: JSON-RPC over HTTP (`/jsonrpc` with HTTP Basic Auth).

---

## 3. Media Streaming Servers

### 3.1 Plex Media Server
- **Protocol**: Plex XML/JSON API (`/status/sessions` with `X-Plex-Token`).
- **Capabilities**:
  - Real-time active streams inspection (user title, device name, transcode state, video/audio codec, playback progress).
  - Stream termination (`/status/sessions/terminate?sessionId=...&reason=...`).

### 3.2 Jellyfin & Emby
- **Protocol**: REST API (`/Sessions` with `X-Emby-Token` or `MediaBrowser Token`).
- **Capabilities**:
  - Active playback sessions, client app, device, transcode reason.
  - Session stop message dispatch.

---

## 4. System & Security Services

### 4.1 Fail2ban Security Guard
- **Protocol**: Direct socket connection (`/var/run/fail2ban/fail2ban.sock`) or CLI wrapper.
- **Capabilities**:
  - List active jails (e.g. `sshd`, `nginx-http-auth`, `nginx-botsearch`).
  - List currently banned IPs with failure counts.
  - 1-click IP unban dispatch (`fail2ban-client set <jail> unbanip <ip>`).

### 4.2 Tailscale Mesh Network
- **Protocol**: Local Tailscale Daemon API (`/localapi/v0/status` via unix socket `/var/run/tailscale/tailscaled.sock` or `tailscale status --json`).
- **Capabilities**:
  - Node online status, MagicDNS name, Tailscale 100.x IP.
  - Mesh peers list with OS, active connection type (Direct vs DERP relay), and latency.

### 4.3 Systemd & Docker
- **Systemd**: `systemctl status/start/stop/restart` wrapper via secure child process execution or D-Bus.
- **Docker**: Docker Engine API via `/var/run/docker.sock` to inspect container health, memory usage, and restart status.
