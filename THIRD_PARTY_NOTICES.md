# Third-Party Notices & Open-Source License Inventory

TsVC Downloader is licensed under the **MIT License** (see `LICENSE`).

This project enforces a **permissive-only open-source dependency policy**. All third-party dependencies must use an approved permissive SPDX license (`MIT`, `Apache-2.0`, `BSD-2-Clause`, `BSD-3-Clause`, `ISC`, `0BSD`, `CC0-1.0`, or `Zlib`). Copyleft (`GPL-*`, `LGPL-*`, `AGPL-*`), source-available (`BSL`, `SSPL`), and proprietary/unlicensed packages are prohibited unless explicitly reviewed and approved by the maintainer.

---

## 1. Native Windows Desktop Application (`.NET 10 LTS` WPF)

### Runtime Dependencies (`TsVCDownloader.Core`, `TsVCDownloader.Engine`, `TsVCDownloader.Wpf`)
- **Third-Party NuGet Packages:** **None (0)** — The compiled `.NET 10` WPF application depends solely on the Microsoft `.NET 10` Base Class Library and Windows Presentation Foundation (`MIT` — Microsoft Corporation).

### Unit Test Dependencies (`TsVCDownloader.Tests` — development/test only, not shipped in `.exe`)
| Package | Version | SPDX License | Attribution |
| --- | --- | --- | --- |
| `Microsoft.NET.Test.Sdk` | `17.12.0` | `MIT` | Microsoft Corporation |
| `xunit` | `2.9.2` | `Apache-2.0` | .NET Foundation and Contributors |
| `xunit.runner.visualstudio` | `3.0.0` | `Apache-2.0` | .NET Foundation and Contributors |

---

## 2. Development & Web Workbench Dependencies (Private Dev Harness)

The React / Vite / Express workbench is used for interactive prototyping and source packaging. All direct dependencies use approved permissive licenses:

### Runtime Dependencies
| Package | Version Range | SPDX License | Attribution |
| --- | --- | --- | --- |
| `react` | `^19.0.1` | `MIT` | Meta Platforms, Inc. and affiliates |
| `react-dom` | `^19.0.1` | `MIT` | Meta Platforms, Inc. and affiliates |
| `lucide-react` | `^0.546.0` | `ISC` | Lucide Contributors |
| `express` | `^4.21.2` | `MIT` | TJ Holowaychuk and Express Contributors |
| `dotenv` | `^17.2.3` | `BSD-2-Clause` | Scott Motte |
| `tailwindcss` / `@tailwindcss/vite` | `^4.3.3` | `MIT` | Tailwind Labs, Inc. |
| `vite` / `@vitejs/plugin-react` | `^8.3.0` / `^6.1.1` | `MIT` | Evan You and Vite Contributors |
| `@google/genai` *(audited — unused; queued for pruning in Backlog)* | `^2.4.0` | `Apache-2.0` | Google LLC |

### Build & TypeScript Tooling (`devDependencies`)
| Package | Version Range | SPDX License | Attribution |
| --- | --- | --- | --- |
| `typescript` | `^7.0.2` | `Apache-2.0` | Microsoft Corporation |
| `esbuild` | `^0.25.0` | `MIT` | Evan Wallace |
| `tsx` | `^4.21.0` | `MIT` | Hiroki Osame |
| `autoprefixer` | `^10.4.21` | `MIT` | Andrey Sitnik |
| `@types/react`, `@types/react-dom`, `@types/express`, `@types/node` | Latest | `MIT` | DefinitelyTyped Contributors |

---

## 3. Compliance Notes
- Full license texts for transitive packages are retained in their respective package registries and build artifacts.
- Whenever a dependency is added, upgraded, or removed, this notice file must be updated prior to release as part of the Release Readiness Checklist (`docs/RELEASE_CHECKLIST.md`).
