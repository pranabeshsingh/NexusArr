# NexusArr — Development Roadmap & Phase-by-Phase Plan

This document breaks down the development of NexusArr into structured phases with specific, measurable tasks.

---

## Phase 1: Project Foundation & Core Infrastructure

### Goal
Set up the workspace, backend server framework, SQLite database persistence layer, authentication middleware, and baseline frontend design system.

- [ ] **Task 1.1: Project Scaffolding & Configuration**
  - Initialize `package.json`, `tsconfig.json`, `.gitignore`, `.env.example`.
  - Configure build scripts for backend and static asset serving.
- [ ] **Task 1.2: Database Engine & Schema Definition**
  - Implement SQLite connection with WAL mode enabled.
  - Create schema tables: `services`, `settings`, `metric_history`, `audit_logs`.
  - Create database migration runner and seed baseline config.
- [ ] **Task 1.3: Authentication & Security Guard**
  - Implement master password hashing (Argon2 / bcrypt) & session token generation.
  - Implement API key encryption/decryption helper using AES-256-GCM.
  - Implement CORS, Helmet, and rate limiting middleware.
- [ ] **Task 1.4: Frontend Foundation & Design Tokens**
  - Implement `index.html` structure with semantic HTML5 tags.
  - Create `style.css` with CSS variables for all 6 curated color themes.
  - Build responsive dashboard grid, header navbar, activity badges, and theme switcher.

---

## Phase 2: Hardware Telemetry, System Actions & Real-Time Engine

### Goal
Deliver real-time telemetry streaming, system service controllers, and quick administrative actions.

- [ ] **Task 2.1: Telemetry Collector Engine**
  - Implement multi-core CPU load calculation, RAM utilization, and disk partition stats.
  - Implement network interface throughput monitoring with 24h rolling sparklines.
  - Add mock fallback mode for development without live Linux host sensors.
- [ ] **Task 2.2: WebSocket Real-Time Gateway**
  - Implement WebSocket server (`ws`) with channel-based subscription system.
  - Broadcast live telemetry ticks every 2s to active dashboard subscribers.
- [ ] **Task 2.3: Service Lifecycle & Administrative Actions**
  - Implement Systemd & Docker service status detection and start/stop/restart handlers.
  - Build "Master Kill / Turbo Mode" controller to temporarily freeze background services.
  - Build SSD Temp/Cache Cleaner action.
  - Implement SQLite online database snapshot backup with integrity check.
- [ ] **Task 2.4: System Health & Diagnostics UI**
  - Build CPU per-core progress bars, RAM gauge, storage visual breakdown bars, and network sparkline canvas.
  - Build service grid cards with 1-click restart buttons and status beacons.

---

## Phase 3: *Arr Stack Integration (Sonarr, Radarr, Lidarr, Readarr, Prowlarr)

### Goal
Integrate the complete media automation stack with unified browsing, interactive calendar, activity queue, and release searching.

- [ ] **Task 3.1: Service Adapter Layer for *Arr APIs**
  - Build standardized HTTP client with timeout and automatic retry logic.
  - Implement adapters for Sonarr (v3/v4), Radarr (v3/v5), Lidarr, Readarr, and Prowlarr.
  - Support multi-instance profiles (e.g. 4K Movie Radarr + Standard Radarr).
- [ ] **Task 3.2: Unified Media Browser View**
  - Render media library grid with poster images, season progress bars, and resolution badges.
  - Build filter & sort controls (alphabetical, size on disk, release date, cutoff unmet).
- [ ] **Task 3.3: Interactive Multi-Service Calendar**
  - Build unified calendar component aggregating upcoming movie digital/physical releases, TV air dates, and book/album launches.
  - Support month grid view, week view, and upcoming list view.
- [ ] **Task 3.4: Unified Activity Queue & Interactive Import**
  - Build unified queue table showing live download progress, ETA, and import status.
  - Implement interactive manual import trigger for stuck/unmatched downloads.
- [ ] **Task 3.5: Manual Release Search & Grab**
  - Implement search modal across Prowlarr/Jackett indexers with quality score and peer count.
  - Implement 1-click grab to dispatch release to download client.

---

## Phase 4: Download Clients (qBittorrent, SABnzbd, NZBGet, Transmission)

### Goal
Provide full operational control over torrent and usenet download engines.

- [ ] **Task 4.1: Downloader Adapter Layer**
  - Implement qBittorrent Web API v2 client (login session, cookie management).
  - Implement SABnzbd JSON API client.
  - Implement Transmission JSON-RPC client.
- [ ] **Task 4.2: Downloader Dashboard & Controls**
  - Render download queue table with speeds, ETA, ratio, seeds/peers, and category tags.
  - Build action buttons for Pause, Resume, Force Recheck, Change Priority, and Delete (with/without files).
  - Build global and per-category speed limiting dials.
- [ ] **Task 4.3: Add Download Modal**
  - Support adding via Magnet Link, Torrent file upload, or NZB URL with category/save path selector.

---

## Phase 5: Media Servers, Discovery & Security Utilities

### Goal
Integrate streaming sessions, media discovery, security jail management, and terminal tools.

- [ ] **Task 5.1: Media Server Telemetry (Plex, Jellyfin, Emby)**
  - Implement active stream session polling (user, title, poster, direct play vs transcode, bitrate).
  - Add stream termination modal with custom ban/message reason.
- [ ] **Task 5.2: Discovery & Request Integration**
  - Implement trending & upcoming media carousel via TMDB / Overseerr API.
  - Build 1-click request dispatch to Sonarr/Radarr.
- [ ] **Task 5.3: Security, Mesh & Diagnostics UI**
  - Implement Fail2ban jail status table and 1-click IP unban action.
  - Implement Tailscale mesh network peer list and connection status.
  - Implement SSL certificate expiry checker widget.
- [ ] **Task 5.4: Live Logs Drawer & Embedded Web Terminal**
  - Build collapsible bottom drawer streaming live backend and service logs.
  - Integrate xterm.js / ttyd terminal connector for server command execution.

---

## Phase 6: Polish, Packaging & Self-Hosting Release

### Goal
Finalize containerization, PWA support, documentation, and automated verification.

- [ ] **Task 6.1: Command Palette & Global Search**
  - Implement `Ctrl+K` / `Cmd+K` command bar to jump across libraries, settings, and actions.
- [ ] **Task 6.2: Responsive PWA Polish**
  - Implement Service Worker and `manifest.json` for home-screen app installation.
  - Fine-tune touch gestures and mobile navigation layout.
- [ ] **Task 6.3: Docker & Compose Packaging**
  - Write multi-stage production `Dockerfile` (minimal Alpine Node.js image).
  - Write `docker-compose.yml` with healthchecks, environment variables, and volume bindings.
- [ ] **Task 6.4: End-to-End Verification & Documentation**
  - Validate all API endpoints and UI workflows.
  - Complete user setup documentation and walkthrough guide.
