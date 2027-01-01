# Security Policy

## Supported Versions

Security fixes are applied to the active development release track and the latest published pre-release / production release on the public distribution repository:

- **Public Distribution Repository:** `https://github.com/jay-rod-ray-rurado/TsVC-Downloader`
- **Releases:** `https://github.com/jay-rod-ray-rurado/TsVC-Downloader/releases`

| Version | Supported |
| --- | --- |
| `v1.0 alpha3` (Active Track) | Yes |
| `v1.0 alpha2` (Frozen Fallback) | Critical security fixes only |
| `< v1.0 alpha2` | No |

---

## Reporting a Vulnerability

Please **do not** disclose unpatched security vulnerabilities in public GitHub issues.

1. Use GitHub's **Private Vulnerability Reporting** ("Report a vulnerability") under the **Security** tab of the public distribution repository (`https://github.com/jay-rod-ray-rurado/TsVC-Downloader/security`).
2. If private vulnerability reporting is not enabled yet, open a minimal issue titled `[Security] Private contact requested` **without** posting exploit payloads, credentials, or sensitive URLs so we can coordinate safely.
3. Include affected version, OS/runtime, reproduction steps, and potential impact.

---

## Security & Privacy Principles

TsVC Downloader is built to stay private and safe by default:

- **Local-First & Zero Telemetry:** Settings, jobs, history, and logs are saved locally on your computer. The app does not track you or send usage analytics.
- **Credential Safety:** Passwords, cookies, and auth tokens are kept out of diagnostic exports and backup files.
- **Safe Downloads & Filenames:** Download links are checked for standard web addresses (`http://` / `https://`) and filenames are cleaned automatically to prevent unsafe folder paths.
- **Download Verification:** Compiled Windows `.exe` releases on the public repository should include a `SHA256SUMS.txt` file so you can verify file integrity before running.

For broader project principles (licensing, accessibility, and responsible use), see **[GOVERNANCE.md](https://github.com/jay-rod-ray-rurado/TsVC-Downloader/blob/main/GOVERNANCE.md)**.
