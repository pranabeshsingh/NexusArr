# NexusArr — UI / UX Design & Aesthetics Specification

## 1. Aesthetic Identity

NexusArr is engineered with an ultra-modern, glassmorphic dark-mode design language tailored for homelab operators, media enthusiasts, and power users.

### 1.1 Core Visual Traits
- **Frosted Glass (Glassmorphism)**: Background cards with subtle semi-transparent dark fills, layered backdrops with `backdrop-filter: blur(16px)`, and thin micro-borders (`1px solid rgba(255, 255, 255, 0.08)`).
- **Vibrant Accent Glows**: Accent highlights with tailored HSL glow glows, soft shadows, and vibrant badge indicators.
- **Modern Typography**:
  - Primary UI: `Outfit`, `Inter`, or `system-ui` for crisp legibility.
  - Telemetry & Numbers: `JetBrains Mono` or `Fira Code` for tabular numeric data, speeds, and timestamps.
- **Dynamic Micro-Interactions**: Smooth hover elevations, pulsating status beacons, subtle progress animations, and ripple transitions.

---

## 2. Curated Theme System

NexusArr comes equipped with 6 pre-configured, instantly-switchable themes stored in `localStorage` and synchronized across sessions:

| Theme Name | Primary Accent | Accent Glow | Background Tone | Best For |
|---|---|---|---|---|
| **☀️ Solar Amber** (Default) | `#f59e0b` | `rgba(245, 158, 11, 0.25)` | Deep Obsidian (`#0a0a0c`) | Warm, high-contrast, technical HUD |
| **🟢 Emerald Glass** | `#10b981` | `rgba(16, 185, 129, 0.25)` | Slate Carbon (`#080e0c`) | Matrix / clean server monitoring |
| **🟣 Amethyst Purple** | `#a855f7` | `rgba(168, 85, 247, 0.25)` | Midnight Violet (`#0b0811`) | Elegant, modern media vibe |
| **⚡ Cyberpunk Cyan** | `#06b6d4` | `rgba(6, 182, 212, 0.25)` | Cyber Noir (`#060c12`) | High-tech sci-fi aesthetic |
| **🔴 Crimson Red** | `#ef4444` | `rgba(239, 68, 68, 0.25)` | Crimson Dark (`#120707`) | High-intensity / gaming style |
| **🌑 OLED Midnight** | `#ffffff` | `rgba(255, 255, 255, 0.15)` | True Pitch Black (`#000000`) | Battery saving & OLED displays |

---

## 3. Layout Hierarchy & Navigation

### 3.1 Primary Navigation Bar
- **Top Header**:
  - Logo & Brand Title: `NexusArr` with live status indicator.
  - Activity Badges: Current active download rate, CPU aggregate, and server uptime.
  - Quick Actions Dropdown: Turbo Mode toggle, Database Backup, SSD Cleaner, Restart Stack.
  - Global Search Bar / Command Palette trigger (`Ctrl+K` / `Cmd+K`).
  - Theme Selector & Settings trigger.

### 3.2 Responsive Main Views
1. **Dashboard (Control Center)**:
   - Hardware telemetry cards (CPU multi-core gauge, RAM utilization, Disk partitions, Network throughput sparklines).
   - Live download client mini-queue with pause/resume and rate control.
   - Now Playing media streams carousel with direct session termination.
   - System service status grid (Docker & Systemd).
2. **Media Manager (*Arr Stack)**:
   - Tabbed view for Movies (Radarr), TV Series (Sonarr), Music (Lidarr), Books (Readarr).
   - Grid poster view with resolution badges (4K HDR, 1080p, Missing, Monitored).
   - Unified Release Calendar (monthly and list views).
   - Interactive Download / Import Queue with manual resolution tools.
   - Manual release search modal with indexer score and grab buttons.
3. **Downloader Center**:
   - Tabbed view for active torrents, usenet items, completed, and error queues.
   - Speed throttling controls, category tagging, and file priority inspector.
4. **Discovery & Requests**:
   - Trending & upcoming media carousel.
   - Direct 1-click request to Sonarr/Radarr via Overseerr/Jellyseerr.
5. **System & Security Diagnostics**:
   - Fail2ban jail table with IP search and 1-click unban.
   - Tailscale mesh network peer list.
   - SSL certificate health widget.
   - Live log viewer drawer.
   - Embedded interactive Web Terminal (xterm.js).

---

## 4. Mobile & PWA Experience

- **Responsive Breakpoints**:
  - Desktop: Multi-column grid (3-4 columns for telemetry and cards).
  - Tablet: 2-column adaptive layout.
  - Mobile: Single column with sticky bottom action bar for quick access between Dashboard, Media, Downloads, and Search.
- **PWA Manifest & Service Worker**:
  - Installable to home screen on iOS and Android.
  - Offline cache for core assets and offline status indicator.
