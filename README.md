# <img src="public/assets/logo.png" alt="TsVC Downloader Logo" width="38" height="38" align="absmiddle" /> TsVC Downloader

> **(The sh#tty, shoddy, subpar, second-rate vibe coded downloader)**

**Repository:** [https://github.com/jay-rod-ray-rurado/TsVC-Downloader](https://github.com/jay-rod-ray-rurado/TsVC-Downloader)  
**Releases:** [https://github.com/jay-rod-ray-rurado/TsVC-Downloader/releases](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/releases)  
**Support & Feature Requests:** [https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues)

---

## WTF is this?

This is a little project I started with Google AI Studio.

After years of trying to get various crowd coded or open source downloaders to do as I wish, I decided I'd give vibe coding a shot.

I know some languages specific to systems management. I've never developed an app. I have zero education or experience in App Dev. I have worked on many project teams as a technical resource or advisor. I'm using my job experience and intuition to create the prompts for coding. So, bare with me on this.

I'm looking for testers, bug finders and feature requests. Please use the [issues area](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues).

---

## Key Features

### Supported Sites & Discovery
- **Broad Site Support:** Works with **DeviantArt**, **Discord**, **Pixeldrain**, **Dropbox**, **Google Drive**, direct file links, plus **10 additional creator and media sites**.
- **Preview Before Downloading (WhatIf):** Check what files will be found, skipped, or renamed before downloading a single byte.
- **Smart Duplicate & Limit Handling:** Skip files you already have or that fall outside your chosen size limits without cluttering your error list.

### Organizing & Filtering
- **Custom Folder & File Naming:** Use built-in presets or simple naming templates (creator, title, date, ID, and more) to keep downloads tidy.
- **Flexible Filters:** Filter by file type, file size, date range, keywords, or page range so you only grab what you want.
- **Original File Dates & Bulk Rename:** Keep original publish dates on saved files and rename existing folders safely with one-click undo.

### Speed, Control & Reliability
- **Live Dashboard & Queue Control:** Watch active speeds, pause or resume individual jobs, and manage everything from one clean screen.
- **Built-In Speed Limits:** Cap your download speed in Mbps and limit simultaneous connections per site to stay polite and keep your network responsive.
- **Automatic Resume & Retries:** Pick up interrupted downloads where they left off and handle temporary connection hiccups automatically.
- **Easy Diagnostics:** Select and export clean per-file or per-site logs whenever you need to troubleshoot or report a bug.

### Accessibility, Privacy & Portability
- **Eye-Friendly & ADA Themes:** Choose from **System**, **Dark**, soft low-glare **Light**, **Color-Vision Safe**, **High Contrast (ADA)**, and **Sepia Low-Glare** themes.
- **Local-First & Private:** Everything stays on your computer with crash-safe local saves—no accounts, no cloud lock-in, and no tracking.
- **One-Click Backup & Restore:** Export your settings and history into a single backup file to restore effortlessly on a fresh install.

---

## Screenshots

Click any thumbnail to view the full-resolution screenshot.

<table>
  <tr>
    <td align="center">
      <a href="docs/screenshots/dashboard.png">
        <img src="docs/screenshots/dashboard.png" alt="Dashboard &amp; Live Telemetry" width="260" />
      </a><br />
      <sub><strong>Dashboard &amp; Live Telemetry</strong></sub>
    </td>
    <td align="center">
      <a href="docs/screenshots/download-queue.png">
        <img src="docs/screenshots/download-queue.png" alt="Download Queue &amp; Active Downloads" width="260" />
      </a><br />
      <sub><strong>Download Queue &amp; Active Downloads</strong></sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="docs/screenshots/job-creator.png">
        <img src="docs/screenshots/job-creator.png" alt="Job Creator &amp; Live JSON Preview" width="260" />
      </a><br />
      <sub><strong>Job Creator &amp; Live JSON Preview</strong></sub>
    </td>
    <td align="center">
      <a href="docs/screenshots/settings.png">
        <img src="docs/screenshots/settings.png" alt="Settings &amp; Controls" width="260" />
      </a><br />
      <sub><strong>Settings &amp; Controls</strong></sub>
    </td>
  </tr>
</table>

---

## Changelog Summary

- **`v1.0 alpha3`** — Active Release Track: Development has moved to v1.0 alpha3
- **`v1.0 alpha2`**
  - Added WhatIf dry-run mode,
  - selectable/exportable diagnostic logs,
  - 3 new site scrapers (with single-stream worker locking and parent-site CDN rollup),
  - UI - System/ADA/CVD themes, Mbps bandwidth controls, About tab, Dashboard Active Downloads card, collapsed history groups,
  - Portable Backup & Restore,
  - fixed size-limit skip false positives,
  - and refreshed documentation/screenshots.
- **`v1.0 alpha1`** — Initial `.NET 10 LTS` WPF release with
  - Multi-site scraping (**DeviantArt**, **Discord**, **Pixeldrain**, **Dropbox**, **Google Drive**, **Generic HTTP**,
    - plus **7 additional creator/media sites**).
  - streaming discovery,
  - concurrent workers,
  - token-bucket throttling,
  - range resume,
  - SHA-256 verification,
  - atomic JSON checkpoints,

See [`CHANGELOG.md`](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/blob/main/CHANGELOG.md) and [`Releases`](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/releases) for full details.

---

## Solution Structure

```text
TsVCDownloader/
├── TsVCDownloader.sln
├── src/
│   ├── TsVCDownloader.Core/
│   │   ├── TsVCDownloader.Core.csproj
│   │   ├── DownloadEngine/
│   │   │   └── TokenBucketRateLimiter.cs
│   │   ├── Models/
│   │   │   └── JobDefinition.cs
│   │   ├── PlatformIntegrations/
│   │   │   └── IPlatformAdapter.cs
│   │   └── Storage/
│   │       └── AtomicJsonStore.cs
│   └── TsVCDownloader.Wpf/
│       ├── TsVCDownloader.Wpf.csproj
│       ├── App.xaml / App.xaml.cs
│       ├── MainWindow.xaml / MainWindow.xaml.cs
│       ├── Assets/
│       │   ├── app.ico
│       │   └── logo.png
│       ├── Converters/
│       │   └── ValueConverters.cs
│       ├── Models/
│       │   └── WpfModels.cs
│       ├── Resources/
│       │   └── Themes/
│       │       ├── Dark.xaml
│       │       ├── Light.xaml
│       │       ├── CvdSafe.xaml
│       │       ├── HighContrastDark.xaml
│       │       ├── HighContrastLight.xaml
│       │       └── SepiaAda.xaml
│       ├── Services/
│       │   ├── AppDataService.cs
│       │   ├── BandwidthTracker.cs
│       │   ├── DialogAndTrayService.cs
│       │   ├── DownloadCoordinatorService.cs
│       │   ├── JobCreatorService.cs
│       │   └── SiteScraperService.cs
│       ├── ViewModels/
│       │   ├── JobCreatorViewModel.cs
│       │   ├── MainViewModel.cs
│       │   ├── RelayCommand.cs
│       │   └── ViewModelBase.cs
│       └── Views/
│           ├── AddDirectDialog.xaml / .cs
│           ├── CloseConfirmationDialog.xaml / .cs
│           ├── DiagnosticReportDialog.xaml / .cs
│           ├── JobCreatorView.xaml / .cs
│           └── ThemedMessageDialog.xaml / .cs
└── tests/
    └── TsVCDownloader.Tests/
        └── TsVCDownloader.Tests.csproj
```

---

## Governance, Licensing & Support

- **Project Principles & Governance:** Read how this project approaches open-source licensing, privacy, accessibility, and respectful downloading in **[GOVERNANCE.md](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/blob/main/GOVERNANCE.md)**.
- **Open-Source License:** Released under the **[MIT License](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/blob/main/LICENSE)** using permissive open-source libraries only (see **[THIRD_PARTY_NOTICES.md](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/blob/main/THIRD_PARTY_NOTICES.md)**).
- **Security Reporting:** See **[SECURITY.md](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/blob/main/SECURITY.md)** to report security concerns safely.
- **Support & Feature Requests:** Bug reports, site requests, and suggestions belong in the **[Issues area](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues)**.
- **Disclaimer:** TsVC Downloader is a general-purpose, user-directed download manager. Users are solely responsible for following applicable laws and the Terms of Service of any website they use.


