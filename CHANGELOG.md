# <img src="public/assets/logo.png" alt="TsVC Downloader Logo" width="32" height="32" align="absmiddle" /> TsVC Downloader — Changelog

> **(The sh#tty, shoddy, subpar, second-rate vibe coded downloader)**

**Repository:** [https://github.com/jay-rod-ray-rurado/TsVC-Downloader](https://github.com/jay-rod-ray-rurado/TsVC-Downloader)  
**Releases:** [https://github.com/jay-rod-ray-rurado/TsVC-Downloader/releases](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/releases)  
**Support & Feature Requests:** [https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/issues)

---

## `v1.0 alpha3`

Active Release Track: Development has moved to v1.0 alpha3

---

## `v1.0 alpha2` (`2026-12-31`)

- Added WhatIf dry-run mode,
- selectable/exportable diagnostic logs,
- 3 new site scrapers (with single-stream worker locking and parent-site CDN rollup),
- UI - System/ADA/CVD themes, Mbps bandwidth controls, About tab, Dashboard Active Downloads card, collapsed history groups,
- Portable Backup & Restore,
- fixed size-limit skip false positives,
- and refreshed documentation/screenshots.

---

## `v1.0 alpha1` (`2026-12-30`)

Initial `.NET 10 LTS` WPF release with:
- Multi-site scraping (**DeviantArt**, **Discord**, **Pixeldrain**, **Dropbox**, **Google Drive**, **Generic HTTP**,
  - plus **7 additional creator/media sites**).
- streaming discovery,
- concurrent workers,
- token-bucket throttling,
- range resume,
- SHA-256 verification,
- atomic JSON checkpoints.
