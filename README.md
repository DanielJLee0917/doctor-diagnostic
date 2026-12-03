<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="public/icons/glass-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="public/icons/glass-light.png">
  <img src="public/icons/glass-light.png" alt="Doctor Diagnostic App Icon" width="112" height="112" />
</picture>

# Doctor Diagnostic

**Your computer's checkup.**  
A calm, 100% local desktop health checkup, hardware self-test, and safe tune-up app — built with **Tauri v2**, **Rust**, **React**, and **TypeScript**.

**macOS 12+ (Apple Silicon & Intel)** · **Windows 10 / 11 (64-bit)** · **100% Local & Zero Telemetry**

</div>

---

## Download

Click the button for your computer to start downloading immediately:

<div align="center">

<a href="../../releases/latest/download/Doctor-Diagnostic-Mac-AppleSilicon.dmg">
  <img src="docs/badges/download-mac-arm64.svg" alt="Download for Mac (Apple Silicon M1-M4)" height="48" />
</a>
&nbsp;&nbsp;
<a href="../../releases/latest/download/Doctor-Diagnostic-Mac-Intel.dmg">
  <img src="docs/badges/download-mac-x64.svg" alt="Download for Mac (Intel x64)" height="48" />
</a>
&nbsp;&nbsp;
<a href="../../releases/latest/download/Doctor-Diagnostic-Windows-Setup.exe">
  <img src="docs/badges/download-windows-x64.svg" alt="Download for Windows 10/11 (64-bit)" height="48" />
</a>

</div>

<details>
<summary><strong>Not sure which Mac you have? (3-second check)</strong></summary>

1. Click the **Apple menu ()** in the top-left corner of your screen and choose **About This Mac**.
2. If you see **Chip: Apple M1 / M2 / M3 / M4**, click **Apple Silicon**.
3. If you see **Processor: Intel**, click **Intel**.

</details>

### Easy Install

#### macOS (First-Time Setup)
1. Click your green **Download for Mac** button above (**Apple Silicon** or **Intel**).
2. Open the downloaded `.dmg` file and drag **Doctor Diagnostic** into your **Applications** folder.
3. **One-time macOS unlock (takes 10 seconds):** Because Doctor Diagnostic is an independent release not yet signed with a paid Apple Developer ID, macOS may show a popup saying *"Doctor Diagnostic is damaged and can't be opened"* on first launch. The app is completely fine — clear the browser download tag once:
   - Press **⌘ + Space**, type **Terminal**, and press **Enter**.
   - Copy and paste this line into Terminal, then press **Enter**:
     ```bash
     xattr -cr "/Applications/Doctor Diagnostic.app"
     ```
   - Close Terminal and open **Doctor Diagnostic** from **Applications**. You only need to do this once — future updates install automatically inside the app.

#### Windows 10 / 11
1. Click **Download for Windows** above to download `Doctor-Diagnostic-Windows-Setup.exe`.
2. Double-click the installer and follow the quick setup prompts. *(If Windows SmartScreen prompts on first run, click **More info → Run anyway**.)*
3. Launch **Doctor Diagnostic** from the Start Menu.

---

## Screenshots

### Simple Checkup
![Simple Home](docs/screenshots/simple-home.png)

### Advanced Workbench
![Advanced Workbench](docs/screenshots/advanced-workbench.png)

<details>
<summary><strong>More screenshots (Hardware Self-Tests &amp; Apps Cleanup)</strong></summary>

### Interactive Hardware Self-Tests
![Hardware Tests](docs/screenshots/hardware-tests.png)

### Apps &amp; Leftover Cleanup
![Apps Cleanup](docs/screenshots/apps-cleanup.png)

</details>

## Why Doctor Diagnostic?

Most system utilities are either cluttered with scary warnings and upsells, or built strictly for command-line power users. Doctor Diagnostic bridges both worlds in a single native app:

- **Built for Everyday People (`Simple` Mode):** A single 0–100 health checkup score, plain-English explanations of Speed, Memory, Storage, and Internet, a read-only Protection checkup (Time Machine, XProtect, Firewall, FileVault, OS Updates, Screen Lock), and one-click safe fixes.
- **Built for Power Users (`Advanced` Mode):** Live CPU/RAM/Storage/Network/Power telemetry with real-time sparklines, interactive hardware self-tests, a local crash-log root-cause analyzer, startup service controls, DNS/jitter benchmarks, dry-run command previews, and a full SQLite change log.
- **100% Local & Privacy-First:** Zero accounts, zero telemetry, zero cloud uploads. Hardware checks stay in memory, cleanup moves files to Trash instead of deleting permanently, and exported reports automatically redact personal details.

---

## Feature Highlights

| Area | What It Does |
| --- | --- |
| **Dual Mode (`Simple` \| `Advanced`)** | Switch seamlessly between a calm plain-English checkup and a full-width engineering workbench with consistent Classic & Glass themes (Light & Dark). |
| **Live Telemetry & Sensors** | Real-time CPU load, memory pressure, disk capacity, router-vs-internet latency, thermal state, battery health/cycles, and uptime. |
| **Interactive Hardware Self-Tests** | Stereo L/R speaker test, live microphone level & local 3-second playback check, 16:9 HD webcam preview, keyboard repeat-history & stuck-key detector, fullscreen display dead-pixel test, USB port inventory, and liquid-damage triage guide. |
| **Crash Log Analyzer** | Parses local macOS `.ips` and `.crash` files to surface likely root causes and actionable plain-English fixes. |
| **Startup Services Manager** | Inspects LaunchAgents with flicker-free enable/disable controls and automatic change logging. |
| **Parallel App Uninstaller** | Multi-threaded app inventory with `plutil` metadata parsing, background pre-warming, leftover file detection, and Trash-only removal. |
| **Performance Modes & Troubleshooter** | Adaptive, Everyday, Heavy Work, and Calls & Focus modes with Battery Saver blending, plus a guided *"Something's not working"* symptom helper. |
| **Defense-in-Depth Safety** | Rust-enforced path denylist, Trash-only cleanup, polite app termination, dry-run previews, and a local SQLite rollback ledger. |

---

## Tech Stack & Architecture

| Layer | Technology |
| --- | --- |
| **Desktop Shell** | Tauri v2 (native WebView, strict CSP, lightweight binary) |
| **Backend & OS Collectors** | Rust (`std::thread::scope`, `rusqlite`, `serde`, native macOS APIs/CLI) |
| **Frontend UI** | React 19, TypeScript, Tailwind CSS v4, Lucide icons |
| **Design System** | Clinic Mint (`Classic` & `Glass` themes, offline bundled fonts, WCAG contrast) |
| **Persistence** | Local SQLite change log & settings (`src-tauri/src/db.rs`) |
| **CI & Releases** | GitHub Actions (`ci.yml` for tests/builds, `release.yml` for Apple Silicon & Intel DMGs) |

For a deep dive into the IPC boundary, cross-platform `platform/` abstraction (`macos/` + `windows/`), safety denylist, and repository layout, see **[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)**.

---

## Source Code & Technical Interviews

Doctor Diagnostic's source code is kept in a private repository to protect commercial distribution while official macOS (and upcoming Windows) releases remain publicly downloadable here.

For technical interviews and engineering reviews:
- Review the full system design, IPC boundary, safety denylist, and cross-platform layout in **[`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md)**.
- Live code walkthroughs or temporary read-only access to the source repository are available upon request.

---

## Roadmap

- [x] **Phase 1 — macOS Native App (`v0.1.0`):** Simple & Advanced modes, Classic & Glass themes, live telemetry, hardware self-tests, crash log analyzer, parallel app uninstaller, and safety/rollback core.
- [x] **Phase 2 — Windows Support & Update Checks (`v0.2.0`):** Native Windows 10/11 collectors and remediations in `src-tauri/src/platform/windows/` (ACPI CPU/fan sensors, Registry app cleanup, Event Viewer crash analyzer, startup manager, Defender/Firewall/BitLocker checkup, `.exe`/`.msi` installers) plus opt-in in-app update checking.
- [ ] **Phase 3 — Distribution Polish:** Apple Developer code signing & notarization, Windows Authenticode signing, and optional automatic updates.

---

## Security, Privacy & Legal Notice

- **Privacy & Security:** Read **[`SECURITY.md`](SECURITY.md)** for full details on our zero-telemetry architecture, Rust path denylist, and vulnerability reporting.
- **Disclaimer & Limitation of Liability:** Doctor Diagnostic is provided **"AS IS"** without warranty of any kind and is intended solely for informational diagnostics and authorized maintenance on devices you own or administer. Always keep current backups before modifying system settings or removing applications. See **[`DISCLAIMER.md`](DISCLAIMER.md)** for the full terms.
- **License:** See **[`LICENSE`](LICENSE)** for copyright and usage terms.

---

<div align="center">
Built by Daniel Lee
</div>
