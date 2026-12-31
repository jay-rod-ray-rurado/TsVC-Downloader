# <img src="public/assets/logo.png" alt="TsVC Downloader Logo" width="38" height="38" align="absmiddle" /> TsVC Downloader

> **The sh#tty, shoddy, subpar, second-rate vibe coded downloader**

**Releases:** https://github.com/jay-rod-ray-rurado/TsVC-Downloader/releases

**Support & Feature Requests:** [https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues)

---

## WTF is this?

This is a little project I started with Google AI Studio.

After years of trying to get various crowd coded or open source downloaders to do as I wish, I decided I'd give vibe coding a shot. I started with the free tier.

I only know some languages specific to systems management. I've never developed an app. I have zero education or experience in App Dev. I have worked on many project teams as a technical resource or advisor.  I'm using my job experience and intuition to create the prompts for coding. So, bare with me on this.

I'm looking for testers, bug finders and feature requests.  Please use the issues area.

---

## Key Features

- **Multi-Site Scrapers:** Built-in support for **DeviantArt**, **Discord**, **Pixeldrain**, **Dropbox**, **Google Drive**, **Generic HTTP / direct media URLs**, plus **10 additional creator and media sites**.
- **Job Creator & WhatIf Dry-Run:** Tokenized folder/filename templates (`{id}`, `{user}`, `{creator_name}`, `{title}`, `{published}`, etc.), keyword/extension/size/date filters, `Keep Dates`, and dry-run header probing.
- **Live Telemetry & Control:** Mbps token-bucket throttling, per-job worker limits, HTTP Range resume, 20 configurable error/retry rules, and parent-site bandwidth rollups.
- **Portable & Accessible:** Local atomic JSON storage (`%APPDATA%\TsVCDownloader`), one-click **Backup & Restore** `.json` bundles, and **System**, **Dark**, **Light**, **CVD Safe (Okabe-Ito)**, **High Contrast (ADA)**, and **Sepia Low-Glare (ADA)** themes.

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
</table>

## Changelog Summary

- **`v1.0 alpha3`** — Active Release Track: Development has moved to v1.0 alpha3
- **`v1.0 alpha2`** 
  - Added WhatIf dry-run mode,
  -  selectable/exportable diagnostic logs,
  -  3 new site scrapers (with single-stream worker locking and parent-site CDN rollup),
  -  UI - System/ADA/CVD themes, Mbps bandwidth controls, About tab, Dashboard Active Downloads card, collapsed history groups,
  -  Portable Backup & Restore,
  -  fixed size-limit skip false positives,
  -  and refreshed documentation/screenshots.
- **`v1.0 alpha1`** — Initial `.NET 10 LTS` WPF release with
  - Multi-site scraping (**DeviantArt**, **Discord**, **Pixeldrain**, **Dropbox**, **Google Drive**, **Generic HTTP**,
    - plus **7 additional creator/media sites**).
  - streaming discovery,
  - concurrent workers,
  - token-bucket throttling,
  - range resume,
  - SHA-256 verification,
  - atomic JSON checkpoints,
  

---

## Support & Feature Requests

Bug reports, site requests, and suggestions: **[https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues)**
