# Architecture Overview

Doctor Diagnostic is built as a local-first desktop application using **Tauri v2** (Rust backend + React/TypeScript frontend). All OS inspection, remediation, and safety enforcement execute in native Rust; the React UI is strictly a presentation and confirmation layer communicating over typed Tauri IPC commands.

---

## High-Level System Boundaries

```
┌─────────────────────────────────────────────────────────────────────────┐
│                       React 19 + TypeScript UI                          │
│  SimpleHome  │  AdvancedView  │  AdvancedTools  │  AppsView  │ Settings │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │  Typed Tauri v2 IPC (src/lib/tauri.ts)
┌───────────────────────────────────▼─────────────────────────────────────┐
│                      Rust Command & Safety Layer                        │
│  commands.rs  │  denylist.rs (Hard Path Guard)  │  db.rs (SQLite Log)   │
└───────────────────────────────────┬─────────────────────────────────────┘
                                    │  Platform Abstraction (platform/mod.rs)
         ┌──────────────────────────┴──────────────────────────┐
         ▼                                                     ▼
┌─────────────────────────────────┐          ┌────────────────────────────┐
│    macOS Collector & Fixers     │          │   Windows Backend (Stub)   │
│  platform/macos/                │          │  platform/windows/mod.rs   │
│  • hardware.rs  • system.rs     │          │  (Phase 2 native Windows   │
│  • storage.rs   • network.rs    │          │   collectors & fixers)     │
│  • power.rs     • performance.rs│          └────────────────────────────┘
│  • apps.rs      • advanced.rs   │
│  • fixers.rs                    │
└─────────────────────────────────┘
```

---

## Key Engineering Decisions

### 1. Cross-Platform Platform Abstraction (`src-tauri/src/platform/`)
All data structures returned to the frontend live in OS-agnostic Rust structs (`src-tauri/src/models.rs`) mirrored in TypeScript (`src/types/diagnostics.ts`). Platform-specific system queries and fixers sit behind `src-tauri/src/platform/mod.rs` using conditional compilation (`#[cfg(target_os = "macos")]` / `#[cfg(target_os = "windows")]`), allowing the Phase 2 Windows backend to drop into `platform/windows/` without altering the UI or IPC contract.

### 2. Defense-in-Depth Safety (`denylist.rs` & `db.rs`)
- **Hard-Coded Path Denylist**: Every file cleanup or leftover-removal operation validates target paths in Rust against `denylist.rs` before touching the filesystem, rejecting OS directories, user documents, credentials, and browser data.
- **Trash-Only & Reversible Actions**: Deletions move files to the OS Trash (`trash` crate / Finder-safe APIs). Every remediation is recorded in a local SQLite database (`db.rs`) with undo metadata so users can audit or roll back changes from the **Change log**.
- **Privacy-Redacted Reporting (`report.rs`)**: Exported diagnostic summaries scrub usernames, home paths, IP addresses, and hardware serial numbers before writing to disk.

### 3. Universal `.app` Bundle Process Classifier (`platform/macos/fixers.rs`)
Instead of relying on a hardcoded list of known apps, the process monitor inspects each running process's parent `.app` bundle `Info.plist` (`LSApplicationCategoryType`, `CFBundleDisplayName`, `CFBundleURLTypes`), groups helper processes under their parent application, and explicitly protects core macOS/shared services (`WebKit`, `Spotlight`, `iCloud`, `/System/`, `/usr/libexec/`).

### 4. Multi-Threaded App Inventory & Pre-Warming (`platform/macos/apps.rs`)
Scanning `/Applications` and `~/Applications` with leftover detection is parallelized across up to 8 CPU cores using `std::thread::scope`. Shared `~/Library/Group Containers` and `~/Library/LaunchAgents` directories are indexed once upfront, and each app's `Info.plist` is parsed in a single `plutil -convert json` pass. On the frontend, `App.tsx` silently pre-warms the app inventory right after the initial checkup completes so opening the **Apps** tab feels instant.

### 5. Design System & Accessibility
The UI enforces a shared 4-tier color scale (`Urgent` → `Poor` → `Good` → `Excellent`), switchable **Classic** and **Glass** themes in Light and Dark modes, bundled offline fonts (Bricolage Grotesque, Plus Jakarta Sans, JetBrains Mono), and automatic CSS fallbacks for `prefers-reduced-transparency`, `prefers-contrast`, and `prefers-reduced-motion`.

---

## Repository Layout

```
doctor-diagnostic/
├── .github/
│   ├── ISSUE_TEMPLATE/          # Bug report & feature request templates
│   └── workflows/               # CI test/build & macOS DMG release workflows
├── docs/
│   ├── ARCHITECTURE.md          # System design & safety architecture
│   └── screenshots/             # Product screenshots for README
├── public/icons/                # Ring Pulse icons (Classic, Glass Light/Dark)
├── src/
│   ├── components/              # SimpleHome, AdvancedView, AdvancedTools, AppsView, etc.
│   │   └── charts/              # HealthRing, VitalsRing, Sparkline, LatencyChart, EcgMark
│   ├── lib/                     # Formatting helpers, Tauri IPC wrapper, unit tests
│   ├── styles/theme.css         # Clinic Mint Classic & Glass theme tokens
│   └── types/diagnostics.ts     # Shared TypeScript IPC contracts
├── src-tauri/
│   ├── src/
│   │   ├── platform/macos/      # macOS telemetry, hardware, network, apps, fixers
│   │   ├── platform/windows/    # Windows Phase 2 stub
│   │   ├── commands.rs          # Tauri IPC command handlers
│   │   ├── db.rs                # SQLite change log & rollback ledger
│   │   ├── denylist.rs          # Rust-enforced path protection guard
│   │   ├── models.rs            # Shared serializable structs
│   │   └── report.rs            # Privacy-redacted report exporter
│   ├── Info.plist               # macOS microphone & camera permission strings
│   └── tauri.conf.json          # Window, CSP, and bundle configuration
├── CHANGELOG.md                 # Release history
├── DISCLAIMER.md                # Warranty, liability & acceptable use terms
├── LICENSE                      # Copyright & licensing terms
├── README.md                    # Public overview, downloads & quickstart
└── SECURITY.md                  # Privacy guarantees & vulnerability reporting
```
