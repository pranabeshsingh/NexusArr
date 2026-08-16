# NexusArr Master Development Checklist (Detailed Specification)

This document contains the granular, step-by-step developer checklist for building the NexusArr application from scratch. It defines exact file paths, expected dependencies, technical implementation patterns, and testing steps for each item.

---

## Phase 1: Project Foundation & Core Infrastructure

### [ ] Task 1.1: Project Scaffolding, Tooling & Dependency Configuration
* **Files to Create/Edit**:
  * `package.json`: Configure project metadata, dependency versions, and running scripts.
  * `tsconfig.json`: Setup compiler config targeting Node.js ES2022+ and enabling `sourceMap`, `resolveJsonModule`, and `esModuleInterop`.
  * `.env.example`: Template for local environments.
  * `.gitignore`: Exclude databases, lockfiles, node modules, build targets.
* **Key Dependencies to Include**:
  * Production: `express`, `better-sqlite3`, `jsonwebtoken`, `bcryptjs`, `dotenv`, `cors`, `helmet`, `express-rate-limit`, `ws`, `node-pty`, `systeminformation`, `uuid`.
  * Development: `typescript`, `@types/node`, `@types/express`, `@types/ws`, `@types/bcryptjs`, `@types/jsonwebtoken`, `@types/cors`, `nodemon`, `ts-node`.
* **Implementation Nuances**:
  * Use Node's standard module system (`"type": "module"` in `package.json` to leverage native ESM imports).
  * Lock strict TypeScript compiler options (`noImplicitAny: true`, `strictNullChecks: true`, `noUnusedLocals: true`).
* **Verification Checks**:
  * Run `npm install` and verify dependencies are locked in `package-lock.json`.
  * Verify running compilation check works: `npx tsc --noEmit`.

### [ ] Task 1.2: Persistent Database Layer & Schema Migrations
* **Files to Create/Edit**:
  * `server/db/database.ts`: Database initiation and helper exports.
  * `server/db/migrations.ts`: DDL statements and migration tracking mechanism.
  * `server/db/schema.sql`: Initial raw SQL queries.
* **Implementation Nuances**:
  * Open SQLite using `better-sqlite3` and run `PRAGMA journal_mode = WAL;` and `PRAGMA foreign_keys = ON;` immediately on connection.
  * Implement migration table `sys_migrations (version INTEGER PRIMARY KEY, run_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP)`.
  * Define table schema details:
    * `instances`: `id TEXT PRIMARY KEY`, `name TEXT NOT NULL`, `service_type TEXT NOT NULL` (sonarr, radarr, lidarr, readarr, prowlarr, qbittorrent, sabnzbd, plex, jellyfin, tailscale, fail2ban), `url TEXT NOT NULL`, `api_key TEXT`, `basic_auth_user TEXT`, `basic_auth_pass TEXT`, `tags TEXT`, `display_order INTEGER`.
    * `settings`: `key TEXT PRIMARY KEY`, `value TEXT NOT NULL` (JSON-stringified settings like active theme, telemetry refresh interval, dashboard layout configuration).
    * `audit_logs`: `id TEXT PRIMARY KEY`, `timestamp DATETIME DEFAULT CURRENT_TIMESTAMP`, `level TEXT NOT NULL`, `message TEXT NOT NULL`, `action_type TEXT`.
* **Verification Checks**:
  * Run a dry run script that instantiates the database, executes schema creations, checks schema version using `sqlite3`, and closes connection.
  * Verify that a `.db` file is correctly generated in the data folder and WAL files (`-wal`, `-shm`) are created.

### [ ] Task 1.3: Authentication & Security Engine
* **Files to Create/Edit**:
  * `server/utils/crypto.ts`: AES-256-GCM encryption utilities.
  * `server/utils/auth.ts`: Password validation, JWT signing/verifying functions.
  * `server/middleware/authGuard.ts`: Express middleware checking Authorization headers.
  * `server/middleware/security.ts`: CORS limits, Helmet settings, Rate-limiter settings.
* **Implementation Nuances**:
  * Encryption: Use Node's built-in `crypto` package. Use `crypto.randomBytes(12)` for initial vector (IV) and store IV alongside ciphertext and authentication tag (`iv.hex:authTag.hex:ciphertext.hex`). Use `ENCRYPTION_SECRET` key derived using PBKDF2 or SHA-256.
  * JWT: Set an expiration of 24h. Secure cookie settings: `httpOnly: true`, `secure: true`, `sameSite: 'strict'`.
  * Helmet: Adjust CSP configuration so it allows loading fonts from `fonts.googleapis.com` and icons/scripts from trusted local paths or CDNs (e.g., FontAwesome, jQuery).
* **Verification Checks**:
  * Write a unit test script (`server/tests/crypto.test.ts`) that asserts: `decrypt(encrypt("test-api-key")) === "test-api-key"`.
  * Verify login endpoint `POST /api/v1/auth/login` returns a correct JWT cookie or token when master credentials match.

### [ ] Task 1.4: Frontend Foundation, Style System & CSS Themes
* **Files to Create/Edit**:
  * `client/index.html`: Base page container with semantic DOM sections.
  * `client/css/style.css`: Base design tokens, resets, layouts, utility helper classes.
  * `client/css/themes.css`: Specific color overrides matching the 6 curated themes.
  * `client/js/theme.js`: Local storage synchronizer and theme mapper.
* **Implementation Nuances**:
  * Define color tokens utilizing HSL values so glows and translucent cards can use alpha modifiers (e.g. `rgba(var(--accent-rgb), 0.25)`).
  * Make cards translucent: `background: var(--bg-card); backdrop-filter: blur(16px); -webkit-backdrop-filter: blur(16px); border: 1px solid var(--border-color);`.
  * Themes: Solar Amber, Emerald Glass, Amethyst Purple, Cyberpunk Cyan, Crimson Red, OLED Midnight. Switch themes by modifying the custom attributes: e.g. `document.body.setAttribute('data-theme', 'emerald')`.
  * Mobile Layout: Render dynamic views inside a single viewport utilizing absolute/fixed overlay drawers. Bottom navigation bar must trigger clean display toggling between sections.
* **Verification Checks**:
  * Open mock index page in browser. Change body class list manually and verify layout colors, cards borders, shadow effects, and font sizing update dynamically.
  * Verify theme state persists correctly upon page refresh.

---

## Phase 2: Hardware Telemetry, System Control & WebSocket Gateway

### [ ] Task 2.1: Hardware Telemetry Scraper Service
* **Files to Create/Edit**:
  * `server/services/telemetryService.ts`: System monitoring logic using `systeminformation` or native node execution.
* **Implementation Nuances**:
  * Scraper must fetch:
    * CPU utilization: overall percentage and core array.
    * CPU temp: retrieve temperature safely or return null if running inside virtualization.
    * RAM: total bytes, used bytes, cache bytes, free bytes.
    * Disks: filter systems to show physical drives (ext4, NTFS, APFS, ZFS) and omit pseudo filesystems.
    * Network interfaces: read active transmission/reception speeds in bytes/sec.
  * Fallback Provider: If operating system calls fail (e.g., non-Linux hosts or permission constraints), trigger helper producing randomized fluctuating simulation metrics to allow full front-end functional testing.
* **Verification Checks**:
  * Verify service outputs telemetry JSON structures: `curl -u master:PASS http://localhost:3000/api/v1/system/telemetry` and check keys.

### [ ] Task 2.2: WebSocket Real-Time Subscription Server
* **Files to Create/Edit**:
  * `server/ws/wsServer.ts`: WS wrapper, connection controller, channel coordinator.
* **Implementation Nuances**:
  * Server instantiates WebSocket listener on high port or hooks into existing Express instance using `http.createServer`.
  * Require token auth query parameter on connection (`ws://host:port/ws?token=JWT_STRING`). Close connection immediately on mismatch.
  * Keep connections alive by sending a periodic `ping` packet every 30 seconds. Listen for `pong` responses; terminate client socket if no pong returned within 10 seconds.
  * Channels:
    * `telemetry`: pushes CPU/RAM updates every 2 seconds.
    * `downloads`: pushes download transfer speeds every 1 second when files are active.
    * `logs`: pipes real-time Express terminal stdout.
* **Verification Checks**:
  * Test subscription pipeline with `wscat` CLI command tool: `wscat -c ws://localhost:3000/ws?token=JWT` and submit subscription JSON frames: `{"action": "subscribe", "channel": "telemetry"}`. Ensure JSON updates stream regularly.

### [ ] Task 2.3: Service Lifecycle Control & Admin Scripts
* **Files to Create/Edit**:
  * `server/routes/services.ts`: Routes handling service controls.
  * `server/utils/systemd.ts`: Child process scripts running systemctl.
  * `server/utils/docker.ts`: Unix socket API calls wrapper.
* **Implementation Nuances**:
  * Systemd control: execute command lists using child processes `spawn` or `execFile` securely (e.g., `execFile('/bin/systemctl', [action, serviceName])`). Restrict `serviceName` to predefined allowlisted service targets to prevent arbitrary argument command injection.
  * Docker control: utilize `http` client connecting to path `http://localhost/v1.43/containers/json` over standard unix socket path `/var/run/docker.sock`.
  * Master Kill / Turbo Mode: reads database list of background instances, runs batch freeze/stop API calls, and records current status before shutting down. Restoring reads status logs and restarts instances in order.
  * Database Backup: uses SQLite's built-in vacuum/backup API call: `db.backup('config/backup_timestamp.db')` without blocking query handlers.
* **Verification Checks**:
  * Run database backup command API: `POST /api/v1/services/action/db-backup` and confirm the snapshot file exists, contains the correct schemas, and loads properly.
  * Check that container list returns valid values matching output of shell `docker ps`.

### [ ] Task 2.4: Dashboard Telemetry Canvas & UI components
* **Files to Create/Edit**:
  * `client/js/components/dashboard.js`: Hardware widgets layout.
  * `client/js/utils/charts.js`: HTML5 canvas rendering functions.
* **Implementation Nuances**:
  * Create smooth animators updating gauges and progress lines.
  * SVG Sparkline: render network history inside canvas. Utilize quadratic bezier curves (`ctx.bezierCurveTo`) for smooth wave renderings, and assign gradient fills (`ctx.createLinearGradient`) underneath charts.
  * Service control grid: render list of services showing statuses, host addresses, container CPU metrics, and a quick restart button.
* **Verification Checks**:
  * Open application dashboard. Observe hardware indicators, RAM progress gauges, and real-time network sparklines update dynamically via WebSocket data streams.

---

## Phase 3: Media Stack Integration (Sonarr, Radarr, Lidarr, Readarr, Prowlarr)

### [ ] Task 3.1: generic HTTP Client proxy & Service Adapters
* **Files to Create/Edit**:
  * `server/utils/httpClient.ts`: Request wrappers and retry middleware.
  * `server/routes/arrProxy.ts`: Standardized endpoints mapping.
  * `server/services/arrAdapters.ts`: Service adapters files.
* **Implementation Nuances**:
  * Proxy Endpoint: incoming requests containing query param `?instance_id=xxx` look up stored connection info, decrypt API keys, rewrite path headers (`X-Api-Key`), proxy payload to target client, and return response back to front-end client. This prevents direct client-side cross-origin resource sharing (CORS) exceptions.
  * Implement adapter models formatting Sonarr/Radarr calendar dates, queue listings, search results, and database entities to match a single layout structure.
* **Verification Checks**:
  * Run test queries through proxies: `GET /api/v1/arr/overview?instance_id=sonarr_1` and verify endpoint fetches upstream payloads, parses lists correctly, and returns JSON.

### [ ] Task 3.2: Unified Library Grid UI
* **Files to Create/Edit**:
  * `client/js/components/mediaArr.js`: Library items renderer.
  * `client/css/components.css`: Layout configurations for cards and grids.
* **Implementation Nuances**:
  * Render items in CSS grid layout using `grid-template-columns: repeat(auto-fill, minmax(140px, 1fr));`.
  * Cache poster image requests behind backend proxying to avoid leaking direct HTTP references.
  * Badges: display tags indicating monitoring state (monitored/unmonitored), downloaded flag (green beacon), resolution quality (4K, 1080p, SD), and missing tracks.
* **Verification Checks**:
  * Click Library view. Grid must render poster images list, status flags, and update items lists when toggling filters.

### [ ] Task 3.3: Dynamic Release Calendar UI
* **Files to Create/Edit**:
  * `client/js/components/calendar.js`: Monthly calendar view.
* **Implementation Nuances**:
  * Generate monthly grids dynamically using client JS date calculations.
  * Fetch upcoming calendar items using range: `?start=YYYY-MM-DD&end=YYYY-MM-DD`.
  * Render details directly on calendar cells: poster icons, show name, season count, air details.
  * Grid cells must show glowing neon indicators if media release date matches today's local date.
* **Verification Checks**:
  * Click Calendar view. Verify current month loads correct layout, showing days matching exact weeks grid and rendering events.

### [ ] Task 3.4: Unified Queue Tracker & Interactive Importer
* **Files to Create/Edit**:
  * `client/js/components/queue.js`: Download progress lists and controls.
* **Implementation Nuances**:
  * Consolidate queue endpoints across all *Arr instances.
  * Render status progress: speed, estimated remaining download duration, tracker logs.
  * Queue actions: remove file and block item to prevent downloader auto-retries.
  * Manual Import: modal showing files inside downloader folders. Allow users to search library matching title, override quality parser, and click to move files to correct folder paths.
* **Verification Checks**:
  * Simulate active download import step: click import on stuck item in queue UI, select target library mapping, and verify the backend triggers manual imports.

### [ ] Task 3.5: Indexer Search & Grab Modal
* **Files to Create/Edit**:
  * `client/js/components/releaseSearch.js`: Indexer search manager.
* **Implementation Nuances**:
  * Trigger manual title queries over Prowlarr/Jackett API endpoints.
  * Sort result list on client side: calculate score metrics based on seeders, size restrictions, preferred audio profiles, and release groups.
  * Clicking "Grab" must call target *Arr API endpoints with GUID payload variables.
* **Verification Checks**:
  * Search for show/movie item, review search releases list, click "Grab", and confirm item transitions to Queue download list.

---

## Phase 4: Download Clients (qBittorrent, SABnzbd, Transmission, NZBGet)

### [ ] Task 4.1: Downloader Clients API Adapters
* **Files to Create/Edit**:
  * `server/services/downloaderAdapters.ts`: Service adapters files.
  * `server/routes/downloaders.ts`: Routes handling downloader requests.
* **Implementation Nuances**:
  * qBittorrent: handle login requests. Manage session cookies using request cookies collections wrapper. Use `POST /api/v2/auth/login` and parse `SID` cookie value.
  * SABnzbd: parse API responses using basic URL query builders. Query stats using parameters: `mode=queue`, `mode=history`.
  * Map response schemas to standardized JSON representation: ID, title, progress, download speed (B/s), upload speed (B/s), ETA, status, category, size.
* **Verification Checks**:
  * Request active items payload: `GET /api/v1/downloaders/items?instance_id=qbit_1` and verify list structure parsing holds correct speeds.

### [ ] Task 4.2: Downloader Queue & Throttling UI
* **Files to Create/Edit**:
  * `client/js/components/downloads.js`: Downloader controller.
* **Implementation Nuances**:
  * Render downloads list inside compact layouts. Highlight speed gauges, ETAs, active connections.
  * Category badges: filter items by category (radarr, sonarr, default).
  * Control toggles: single-button global pause/resume triggers. Speed dial: slider updating download bandwidth limits dynamically in real-time.
* **Verification Checks**:
  * Click global Pause button in UI; verify torrent download clients transition file states to paused.
  * Alter speed limit slider, check actual download limits on target downloader instance.

### [ ] Task 4.3: Add Magnet / NZB Modal Dialog
* **Files to Create/Edit**:
  * `client/js/components/addDownloadModal.js`: Modal adding files.
* **Implementation Nuances**:
  * Form inputs: Magnet link URL/NZB URL field, file upload drag-and-drop boundary box, target instance drop-down, categories drop-down, and location folder text input.
  * Handle multipart file uploads on backend routing securely. Send stream inputs directly to clients to minimize local storage usage.
* **Verification Checks**:
  * Paste magnet link URL or drop small torrent file, select category, click submit, and verify item begins download on destination client.

---

## Phase 5: Media Servers, Discovery & Security Utilities

### [ ] Task 5.1: Media Server Telemetry (Plex, Jellyfin, Emby)
* **Files to Create/Edit**:
  * `server/services/mediaServerService.ts`: Stream monitoring logic.
  * `client/js/components/mediaStreams.js`: Now Playing streams HUD.
* **Implementation Nuances**:
  * Plex: query endpoint `/status/sessions` with header `Accept: application/json`.
  * Jellyfin: query API endpoint `/Sessions` with custom security headers.
  * Stream Termination: execute `POST` requests to server ending session IDs. Include custom feedback warning dialog text message parameters to display on target screen.
* **Verification Checks**:
  * Play file on local Plex player, check dashboard telemetry displays user profile, media info, transcode metrics, and progress timers.
  * Click "Kill Stream" from telemetry card; verify local player stops playing media and outputs custom warnings.

### [ ] Task 5.2: Discover Feed & Overseerr requests
* **Files to Create/Edit**:
  * `server/services/discoverService.ts`: TMDB and Overseerr interface adapters.
  * `client/js/components/discovery.js`: Discovery carousel and request layout.
* **Implementation Nuances**:
  * Discovery: query TMDB listings for trending movies and TV series.
  * Overseerr: proxy search request parameters. Render request buttons allowing quality profiles selectors. Handle approval routing states based on configuration settings.
* **Verification Checks**:
  * Open discovery page: check trending movie grid displays images, click Request, check request is registered on Overseerr dashboard.

### [ ] Task 5.3: Security Logs, Fail2ban IP ban controller & Tailscale Status
* **Files to Create/Edit**:
  * `server/services/securityService.ts`: System security controls.
  * `client/js/components/security.js`: Security administration layout.
* **Implementation Nuances**:
  * Fail2ban: read log files or run `fail2ban-client` command queries securely. Parse jail lists to show blocked IPs and timestamps.
  * IP unban: run `fail2ban-client set <jail_name> unbanip <ip_address>` securely validating arguments.
  * Tailscale: read unix socket endpoint `/var/run/tailscale/tailscaled.sock` or parse `tailscale status --json` stream. Render list containing remote device OS, IP addresses, and relay status.
* **Verification Checks**:
  * Verify IP ban list details match command output: `fail2ban-client status`.
  * Trigger Tailscale query API and verify peer list maps device hostnames correctly.

### [ ] Task 5.4: Live Log Streamer & Interactive PTY terminal
* **Files to Create/Edit**:
  * `server/ws/terminalHandler.ts`: Websocket PTY broker logic.
  * `client/js/components/logDrawer.js`: Collapsible logs UI drawer.
  * `client/js/components/webTerminal.js`: xterm.js interface handler.
* **Implementation Nuances**:
  * backend PTY: import `node-pty`. Spawn process targeting `/bin/bash` or `/bin/sh` matching current workspace settings.
  * WebSocket bridge: forward keystrokes directly from terminal client into running PTY input stream. Pipe stdout/stderr buffers back to client using WebSocket text frames.
  * Log Drawer: read file streams with tailing mechanics (e.g. `fs.watch` or simple file offset read updates) and push notifications back to UI.
* **Verification Checks**:
  * Open log drawer: check logs update live.
  * Open web terminal modal: verify console prompt is loaded, run shell command (e.g., `ls` or `uname`), check input/output rendering updates instantly.

---

## Phase 6: Polish, Packaging & Production Release

### [ ] Task 6.1: Global Command Palette (`Ctrl+K` / `Cmd+K`)
* **Files to Create/Edit**:
  * `client/js/components/commandPalette.js`: Search modal and keyboard interceptor.
* **Implementation Nuances**:
  * Register keyboard listener: `window.addEventListener('keydown', ...)` capturing key codes.
  * Fuzzy search logic: rank items across system settings, downloads list, calendar items, and stack restart actions using a simple scoring lookup.
* **Verification Checks**:
  * Press `Cmd+K` on page: confirm command input modal opens, search for "Restart qBittorrent" or movie title, click list item, and verify correct actions execute.

### [ ] Task 6.2: Service Worker & PWA manifest setup
* **Files to Create/Edit**:
  * `client/manifest.json`: Web app settings configuration.
  * `client/sw.js`: Service worker logic.
* **Implementation Nuances**:
  * Sw.js: cache core CSS and JavaScript bundles, icons, and layout graphics. Implement cache-first strategies for styles, network-first strategies for telemetry APIs.
* **Verification Checks**:
  * Open Chrome DevTools, click Application tab, check service worker registration is active, offline mode check works.

### [ ] Task 6.3: Production container building & Compose scripts
* **Files to Create/Edit**:
  * `Dockerfile`: Multi-stage compilation files.
  * `docker-compose.yml`: Local setup deployment configuration templates.
* **Implementation Nuances**:
  * Dockerfile: Stage 1 uses Node Alpine to compile TypeScript. Stage 2 copies built bundle `/dist` and `/client` resources, installs production dependencies only, runs as dedicated user `node` for security, and opens port 3000.
* **Verification Checks**:
  * Run build command: `docker build -t nexusarr .`.
  * Start stack with Compose: `docker-compose up -d`. Verify web app opens and maps environment settings.

### [ ] Task 6.4: Final End-to-End Walkthrough & Verification
* **Files to Create/Edit**:
  * `walkthrough.md`: Final walkthrough demonstration report.
* **Implementation Nuances**:
  * Build the production bundle (`npm run build`). Run lint tests (`npm run lint`).
  * Verify zero occurrences of forbidden keyword targets across all files.
  * Run complete visual audit across simulated mobile profiles.
* **Verification Checks**:
  * Create `walkthrough.md` compiling proof of checks, shell inputs, and verification logs.
