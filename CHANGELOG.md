# <img src="public/assets/logo.png" alt="TsVC Downloader Logo" width="32" height="32" align="absmiddle" /> TsVC Downloader — Changelog

> **(The sh#tty, shoddy, subpar, sucky, shabby, and second-rate vibe coded downloader)**

**Support & Feature Requests:** [https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues)

---

## `v1.0 alpha3`

Active Release Track: Development has moved to v1.0 alpha3

---

## `v1.0 alpha2` (`2026-12-31`)

- **WhatIf Dry-Run Mode:** Full scrape, filter, filename, and header check without downloading media, integrated into the Job Creator `Queue & Start` dropdown.
- **Diagnostics & Selectable Logs:** Copyable error text, URLs, and paths across views, plus per-file and per-site **Log ▾** menus (View, Copy, Export `.txt`).
- **Expanded Scrapers:** Added **3 new site scrapers** with single-video decoding, parent-site CDN bandwidth rollup, cookie forwarding, cleaned titles, and automatic 1-worker locking for single-stream hosts.
- **Dashboard & Sidebar Polish:** Swapped Live Bandwidth Meter and Transfer Activity History, added the collapsible **Active Downloads** card to Dashboard, renamed `Library` → `History` and `History` → `Logs`, moved **File Management** beneath **Download Queue**, collapsed Completed/Failed/Logs site groups by default, and added the sidebar Support link.
- **Themes & Mbps Controls:** Added **System**, **CVD Safe (Okabe-Ito)**, **High Contrast Dark/Light (ADA)**, and **Sepia Low-Glare (ADA)** themes; switched bandwidth limits and gauge scaling to **Mbps**.
- **Backup & Restore + About Tab:** Portable `.json` export/restore for settings, error rules, templates, queue, and history; added **About** tab and removed unused Mirrors tab and header Auto-Schedule toggle.
- **Accuracy Fixes:** Size-limit and duplicate skips no longer appear as **Failed & Errors**; running/stopped jobs stay out of completed history until finished.
- **Documentation Refresh:** Rewritten README, concise changelog, `v1.0 alpha2` release notes, and updated UI screenshots.

---

## `v1.0 alpha1` (`2026-12-30`)

- Initial `.NET 10 LTS` WPF desktop release with streaming discovery, concurrent workers, Mbps token-bucket throttling, range resume, and SHA-256 verification.
- Multi-page scraper engine supporting **DeviantArt**, **Discord**, **Pixeldrain**, **Dropbox**, **Google Drive**, **Generic HTTP**, plus **7 additional creator/media sites**.
- Job Creator with token filename templates, media/size/date/keyword filters, live JSON preview, atomic JSON checkpointing, 1-day Transfer Activity History, and collapsed Site Bandwidth rollups.
