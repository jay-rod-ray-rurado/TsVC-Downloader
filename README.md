# TsVC Downloader
(The sh#tty, shoddy, subpar, sucky, shabby, and second-rate vibe coded downloader)

**TsVC Downloader** <sub>*(the sh\*ty, shoddy, subpar, sucky, shabby, and second-rate vibe coded downloader)*</sub> (`v1.0 alpha`) is a multi-creator download management workbench, live engine test harness, and complete **C# / .NET 10 LTS WPF MVVM** desktop application designed for high-reliability concurrent archiving across multiple creators and platforms (Coomer, CoomerFans, DeviantArt, SimpCity, Discord, Bunkr, Erome, and generic HTTP galleries).

---

## Screenshots

Click any thumbnail to view the full-resolution screenshot.

<table>
  <tr>
    <td align="center">
      <a href="docs/screenshots/dashboard.png">
        <img src="docs/screenshots/dashboard.png" alt="TsVC Downloader Dashboard — Live Bandwidth Meter, Transfer Activity History, KPI Summary, and Bandwidth by Site" width="360" />
      </a><br />
      <sub><strong>Dashboard &amp; Live Telemetry</strong></sub>
    </td>
    <td align="center">
      <a href="docs/screenshots/download-queue.png">
        <img src="docs/screenshots/download-queue.png" alt="TsVC Downloader Queue and Collapsible Active Downloads grouped by site" width="360" />
      </a><br />
      <sub><strong>Download Queue &amp; Active Downloads</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="docs/screenshots/job-creator.png">
        <img src="docs/screenshots/job-creator.png" alt="TsVC Downloader Job Creator with auto-detection, path templates, and live JSON preview" width="360" />
      </a><br />
      <sub><strong>Job Creator &amp; Live JSON Preview</strong></sub>
    </td>
    <td align="center">
      <a href="docs/screenshots/settings.png">
        <img src="docs/screenshots/settings.png" alt="TsVC Downloader Settings and 20-Category Error Classification Rules" width="360" />
      </a><br />
      <sub><strong>Settings &amp; 20-Category Error Rules</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center" colspan="2">
      <a href="docs/screenshots/blueprint-net10.png">
        <img src="docs/screenshots/blueprint-net10.png" alt="TsVC Downloader C# .NET 10 LTS WPF Solution Blueprint and ZIP Exporter" width="360" />
      </a><br />
      <sub><strong>.NET 10 LTS WPF Blueprint &amp; Exporter</strong></sub>
    </td>
  </tr>
</table>

---

## Features

### Dashboard & Live Telemetry
- **Transfer Activity History & Live Bandwidth Meter:** Positioned above the KPI summary at a matched height. Defaults to a live-updating **1-day** view and supports switching to **Realtime**, **Last X Hours**, **Last X Days**, **Last X Months**, and **All Time**, persisted across restarts in 5-minute buckets (auto-compacted to hourly beyond 14 days).
- **8-KPI Summary Grid:** Displays real-time Download Speed, DL Total Today, Average/Peak Speed, Active Workers, Estimated Finish, Completed, Retrying, and Failed counts.
- **Bandwidth by Site & Subdomain Location:** Rolls up per-host speeds, totals, active streams, and share percentages by parent site. Sites start collapsed by default with expandable carets (`▸` / `▾`) and an **Expand All / Collapse All** toggle.

### Job Creator & Queue Control
- **Flexible New Job Creation:** Includes **New** presets (**Clean Settings**, **Retain Current**, **Load Defaults**) with the last chosen mode remembered automatically for subsequent jobs.
- **Automatic Site-Aware Renaming:** Detects supported platforms from pasted URLs and selects a compatible rename scheme automatically when renaming is enabled.
- **Streaming Multi-Page Scraping & Timestamp Preservation:** Crawls all pagination pages and detail subpages across supported sites and begins downloading incrementally as soon as the first file is discovered, filtering out thumbnails, preserving original post/file dates when **Keep Dates** is enabled, and sanitizing invalid filesystem characters while preserving spaces (without inserting underscores).
- **Queue in Started or Paused Mode:** Add jobs directly to the queue running or paused.
- **Full Queue Management:** Multi-select rows, run per-job or batch actions via toolbar buttons, row action triggers, or right-click context menus (Start, Pause, Stop, Rerun, Retry Failed, Duplicate, Edit in Creator, Add Direct URLs, Open Folder, Reorder, Remove).
- **Integrated Collapsible Active Downloads:** Embedded directly beneath the Download Queue as a collapsible section with a caret (auto-opens while transfers run and stays accessible when idle), showing status-aware progress (**Scraping** → **Downloading**), **Downloaded**, **Size**, and live **Speed**.
- **Site-Grouped Views:** Active Downloads, Completed, Failed, and History entries are grouped by site with collapsible carets.

### Reliability, Concurrency & Anti-Bot Mitigations
- **Hybrid Fair Scheduling:** Enforces global active-job caps, global worker limits, per-job worker limits, and per-host concurrency caps with anti-starvation tick ageing and `Critical` / `High` / `Normal` / `Low` **Job Priority**.
- **Creator Session Uniqueness Guard:** Identifies creators by `platform + service + creatorId` and blocks duplicate active sessions to prevent conflicting writes.
- **Anti-Bot / HTTP 403 & 429 Throttling (.NET 10):** Strictly honors `Retry-After` headers, applies progressive exponential backoff with jitter, caps per-host concurrency, and surfaces HTTP `403` challenges directly to the Error Center.
- **Engine-Enforced Bandwidth Throttling & Global Proxy:** Async token-bucket rate limiters enforce global and per-job bytes/sec caps inside the stream reader, paired with centralized global proxy settings in **Settings**.
- **20-Category Error Center & Transparent Verification:** Configurable per-category actions (`Retry`, `Skip`, `PauseJob`, `StopJob`, `MoveToFailedQueue`, `RequireManualIntervention`) and honest **SHA-256 Verified** / **Size Verified** / **Verification Failed** reporting.
- **File Conflict Manager & Bulk Rename:** Configurable conflict handling plus bulk renaming with metadata matching, collision checks, live preview, and rollback.
- **Dual Light/Dark Themes & Native WPF Polish:** Consistent themed controls and dialogs (including copy/paste and disabled states), custom release-stage window title (`v1.0 alpha` via `AppReleaseInfo`), and full-page mouse-wheel forwarding when hovering over nested job lists and tables.
- **Atomic JSON Persistence (No Database):** Stores portable job definitions, runtime metrics, and execution state under `AppData/` using atomic `.tmp` → `.bak` → rename writes.

### Live Loopback Test Harness
The web workbench includes an Express loopback server (`/api/test-server/file/:fileId`) that streams real binary payloads with deterministic SHA-256 digests, HTTP `206 Partial Content` Range resume, configurable pacing, and fault injection (`400`–`504`, `429`/`503` with `Retry-After`, truncated streams, checksum mismatches) so scheduling, throttling, retries, and verification can be exercised safely offline without hitting external sites.

---

## Supported Sites, Renaming & Filtering

All scrapers support **streaming discovery** (downloads start as soon as the first file is found while remaining pages continue scraping).

| Site | Scraping Method | Renaming Support |
| :--- | :--- | :--- |
| **Coomer** (`coomer.*`) | REST JSON API (50 posts/page, profile, optional revisions/comments/inline images) | Full (7 feed styles / 5 single-post styles + custom) |
| **CoomerFans** (`coomerfans.*`) | Multi-page HTML + `/post/` detail subpage crawler | 2 presets (`post_title`, `date_post_title`) |
| **Erome** (`erome.*`) | Multi-page profile & `/a/` album HTML crawler | Original filename only |
| **Bunkr** (`bunkr.*`) | Multi-page album + item subpage (`/v/`, `/i/`, `/f/`, `/d/`, `/e/`) crawler | Original filename only |
| **SimpCity** (`simpcity.*`) | Multi-page forum thread crawler (supports session cookies) | Custom template only |
| **DeviantArt** (`deviantart.com`, `fav.me`) | Multi-page gallery crawler + oEmbed API for `/art/` subpages | Custom template only (`{suffix}` omitted) |
| **Discord** (`discord.com` / `.json`) | Discord API v10 (`before=` pagination via token) or offline `.json` exports | Original filename only |
| **nhentai** (`nhentai.net`) | Gallery JSON API with HTML fallback | Original filename only |
| **saint2.su / turbo.cr / cum.st** | Multi-page HTML + detail-subpage & iframe crawler | Original filename only |
| **External Lockers** | Auto-resolves **Pixeldrain** (`/u/`, `/l/`), **Dropbox** (`dl=1`), & **Google Drive**; logs **Gofile**/**Mega** to `external_links.txt` | Inherits job naming / original filename |
| **Other / Generic HTTP** | Direct media URLs + paginated HTML, detail-subpage, and iframe crawler | Full (7 feed styles / 5 single-post styles + custom) |

- **Renaming & Folder Tokens:** Filenames support `{id}`, `{user}`, `{creator_name}`, `{service}`, `{title}`, `{name}`, `{published}`, `{added}`, `{edited}`, `{content}`, and `{suffix}` (with HTTP `Last-Modified` date fallback, custom `DateFormat`, `SequencePadding`, `ExcludeRemoveWords`, space-preserving sanitization, and `MaxFilenameLength`). Subfolders support `{creator_name}`, `{service}`, `{platform}`, `{published}`, `{id}`, `{title}`, or a literal `CustomFolderName`.
- **Filters & Limits:** Media categories (`Images`, `Videos`, `Audio`, `Archives`, `Other`, `Skip ZIP`, optional `Download Thumbnails`), `AllowedExtensions` / `ExcludedExtensions`, **File Size Limits** (`MinFileSizeMb` / `MaxFileSizeMb` enforced on HTTP `Content-Length`), **Include/Exclude Keywords** (case sensitivity + `title`/`posts`/`files`/`comments`/`both` scopes), **Date Window** (`DateAfter` / `DateBefore`), **Page & Post Limits** (`StartPage`, `EndPage`, `MaxPosts`), **Export Modes** (`download`, `links_only`, `metadata_only`, sidecar metadata/comments), **Keep Dates**, per-job **Conflict Rules**, cookies/tokens, and global proxy/bandwidth caps.

---

## Project Structure

```text
├── server.ts                            # Express backend: atomic AppData JSON storage, logs, OS metrics, loopback test stream
├── index.html                           # HTML entry point & fonts
├── metadata.json                        # App metadata
├── src/
│   ├── App.tsx                          # Application shell, dual-theme sync, lifecycle/tray modal
│   ├── index.css                        # Tailwind v4 tokens & @custom-variant dark
│   ├── types/
│   │   └── downloader.ts                # Core TypeScript models mirroring the .NET 10 architecture
│   ├── data/
│   │   ├── defaultConfig.ts             # Default global settings, 20 error rules, loopback fixtures
│   │   ├── blueprintData.ts             # Platform matrix, risks, roadmap, .NET 10 solution manifest
│   │   ├── wpfCoreAndServices.ts        # Exported C# Core & WPF services (Engine, BandwidthTracker, AppData, Themes)
│   │   ├── wpfScraperService.ts         # Exported C# multi-platform creator content scraper
│   │   ├── wpfViewsAndViewModels.ts     # Exported C# WPF Views & ViewModels (MainWindow, JobCreator, Dialogs)
│   │   └── appIconData.ts               # Shared SVG/ICO brand asset generator
│   ├── engine/
│   │   └── DownloadEngine.ts            # UI-independent concurrent engine, activity bucket persistence & test suite
│   ├── hooks/
│   │   └── useDownloadEngine.ts         # React subscription hook & AppData persistence bridge
│   ├── utils/
│   │   ├── format.ts                    # Formatting, space-preserving sanitization, templates, SHA-256 helper
│   │   └── zipBuilder.ts                # Zero-dependency ZIP generator for .NET 10 export
│   └── components/                      # Dashboard, Job Creator, Queue, Active, Completed, Failed, History, Files, Blueprint, Settings
└── data/AppData/                        # Runtime atomic JSON storage & structured logs (auto-created)
    ├── Settings/                        # global.json, error-rules.json
    ├── Jobs/                            # Portable <jobId>.json definitions
    ├── Sessions/                        # active-state.json & runtime-metrics.json checkpoints
    ├── History/completed/               # Archived completed session JSON records
    └── Logs/                            # downloader.log
```

---

## Running the Web Workbench Locally

```bash
npm install
npm run dev
```

The Express + Vite server listens on `http://localhost:3000`.

### Lint & Build

```bash
npm run lint
npm run build
```

---

## Building the Native Windows .NET 10 WPF App

Open **Blueprint (.NET 10)** inside the app and click **Download Stage 1 .NET 10 ZIP** to export `TsVCDownloader-Stage1-Net10.zip`, containing:
- `TsVCDownloader.sln`
- `src/TsVCDownloader.Core` (`net10.0`) — UI-independent models, `AtomicJsonStore`, `TokenBucketRateLimiter`, and `IPlatformAdapter`
- `src/TsVCDownloader.Wpf` (`net10.0-windows`) — Complete WPF MVVM desktop application with Dark/Light themes, scraper, download engine, and system tray support
- `tests/TsVCDownloader.Tests` (`net10.0`) — xUnit test project

Extract on Windows 10/11 with the **.NET 10 SDK** installed and run:

```powershell
dotnet restore TsVCDownloader.sln
dotnet build TsVCDownloader.sln -c Release
dotnet test tests/TsVCDownloader.Tests/TsVCDownloader.Tests.csproj
```

To publish a single-file, self-contained Windows x64 executable (no separate .NET runtime required):

```powershell
dotnet publish .\src\TsVCDownloader.Wpf\TsVCDownloader.Wpf.csproj `
  -c Release `
  -r win-x64 `
  --self-contained true `
  -p:PublishSingleFile=true `
  -p:UseAppHost=true `
  -o ".\Published"
```

---

## Packaging the Web Workbench as a Windows Installer (Electron)

An Electron launcher (`electron/main.cjs`) and `electron-builder` configuration are pre-wired in `package.json`:

```powershell
npm install
npm install -D electron electron-builder
npm run desktop:build
```

Outputs are generated in `release/` (NSIS `.exe`, `.msi`, and portable `.exe`). On-demand builds are also available via **GitHub Actions → Build Windows Installers → Run workflow**.

---

## Automated Engine Tests

Open **Blueprint (.NET 10) → Automated Tests** and click **Run All Tests** to verify:
- Creator session uniqueness (`platform + service + creatorId`)
- Global concurrency cap enforcement across simultaneous jobs
- Retry delay strategies (`Fixed`, `Progressive`, `Custom`, and `Retry-After` precedence)
- Permanent vs. retryable error rule classification
- Real HTTP `SHA-256` checksum verification and `206 Partial Content` Range resume
- Token-bucket bandwidth throttling timing
- Atomic `AppData` JSON checkpoint roundtrip
- Windows filename template rendering and space-preserving sanitization
