# Changelog

All notable changes to **Doctor Diagnostic** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned
- Signed and notarized macOS & Windows release builds

## [0.2.5] — 2026-12-29

### Added
- **Full Windows Diagnostic & Fix Parity**: Expanded Windows checkups to all 6 diagnostic categories (Registry Run + `shell:startup` folder startup items, memory pressure with polite close, Temp + browser/Discord cache cleanup, low disk space, all network verdicts, Power Saver on AC), native UAC elevation for Windows Audio/Bluetooth/Print Spooler fixes, real Windows Energy Saver threshold blending, live Windows Update reboot & OneDrive/File History backup detection, and 120ms CPU delta sampling.
- **Battery Care Guardrails & Unified Scoring**: Health Score now factors Protection findings and laptop battery wear (`<80%`, `<65%`, `<50%`), aligns HealthRing color bands, and surfaces a Battery Care Guardrail in Performance Modes with 1-click Battery Saver blending and longevity tips when battery health drops below 80%.
- **System File Integrity Check**: Added a 1-click **Check system files** tool in Advanced Quick Diagnostic Tools (runs elevated `DISM /Online /Cleanup-Image /RestoreHealth` + `sfc /scannow` on Windows, or read-only `diskutil verifyVolume /` on macOS).
- **App Updates Workbench (`winget` / Homebrew)**: Added an **App updates** tab in Advanced mode that checks outdated apps and upgrades them individually with strict package-ID validation.
- **Battery Health & Thermal History**: Extended local SQLite checkup history to track battery capacity % and thermal state alongside Health Score and free space.
- **Proactive Weekly Checkup Reminder**: Wired the Weekly checkup reminder setting to surface a calm, dismissible reminder banner (and optional local notification) if over 7 days have passed, free space drops below 15%, or high-priority issues appear.

### Improved
- **Computer Vitals Rating Legend**: Redesigned the rating scale inside expanded Computer Vitals with a cleaner 4-segment visual spectrum bar and softer active tier card.

## [0.2.4] — 2026-12-29

### Fixed
- **Accurate Device Names on All Macs & Windows PCs**: Expanded `mac_models.json` to 107 Intel and Apple Silicon Macs (including `MacBookAir8,2` → `MacBook Air (Retina, 13-inch, 2019)`), added a 5-layer OS fallback chain (`ioreg`, System Information cache, `SIMachineAttributes.plist`, `system_profiler`, and clean family/backup labels like `This Mac`), filtered OEM placeholders and Lenovo SKUs on Windows (falling back to `Windows PC`), and widened the header device badge.

## [0.2.3] — 2026-12-29

### Added
- **Selective Fix Application**: The safe fix confirmation modal now lets you choose which fixes to apply—all fixes start checked by default, with individual checkboxes, **Select all** / **Unselect all** controls, a live selection count, and deferred macOS administrator prompts that only appear if a selected fix requires permission.

## [0.2.2] — 2026-12-02

### Added
- **Persistent macOS App Icon Sync**: Switching between Classic, Glass Light, and Glass Dark now updates the `.app` bundle icon via `NSWorkspace` so **Applications, Finder, and Spotlight** stay in sync with the Dock icon even after quitting.

## [0.2.1] — 2026-12-02

### Added
- **Signed Automatic Updates on Launch**: Integrated `tauri-plugin-updater` and `tauri-plugin-process` with minisign cryptographic verification and automated `latest.json` publishing in GitHub Releases.
- **True 1-Click Direct Downloads**: Stable, version-free installer URLs (`Doctor-Diagnostic-Mac-AppleSilicon.dmg`, `Doctor-Diagnostic-Mac-Intel.dmg`, and `Doctor-Diagnostic-Windows-Setup.exe`) linked directly from the README download buttons.

## [0.2.0] — 2026-12-02

### Added
- **Windows 10 / 11 Native Support**: Full Windows backend (`src-tauri/src/platform/windows/`) with WMI hardware/SMART/battery/ACPI thermal & fan sensors, Registry app inventory and Recycle Bin leftover cleanup, Windows Event Viewer crash analyzer, reversible `HKCU\...\Run` startup manager, Windows Defender/Firewall/BitLocker protection checkup, 8-tile Windows Troubleshooter, and `.exe` (NSIS) / `.msi` installers.
- **Privacy-First In-App Update Checker**: Opt-in *"Check for app updates on launch"* toggle and manual **Check for updates** button in Settings with a dismissible **Update available** banner pointing directly to GitHub Releases.
- **Dynamic macOS Dock Icon**: Automatically switches the macOS Dock icon between Classic, Glass Light, and Glass Dark based on your in-app theme and macOS appearance.
- **OS-Aware Interface**: Automatically adapts device terminology, modifier keys (`⌘` vs. `Ctrl+`), Trash/Recycle Bin labels, and System Settings deep links between macOS and Windows.

## [0.1.0] — 2026-12-01

### Added
- **Dual-Mode Interface (`Simple` | `Advanced`)**: Plain-English health checkup with one-click safe fixes alongside a full-width Advanced diagnostic workbench.
- **Clinic Mint Design System (`Classic` & `Glass` Themes)**: Light and dark modes, health-tinted ambient backdrops, independent top/bottom navigation bar placement, bundled offline fonts, and accessibility fallbacks (`prefers-reduced-transparency`, `prefers-contrast`, `prefers-reduced-motion`).
- **Live Telemetry & Sensors**: Real-time CPU, Memory, Storage, Network, and Power & Cooling tiles with live sparklines, 2-column detail drawers, and router-vs-internet latency monitoring.
- **Interactive Hardware Self-Tests**: Stereo L/R speaker test, live microphone level & local playback check, 16:9 HD webcam preview, keyboard repeat-history & stuck-key detector, fullscreen display dead-pixel & backlight test, USB port inventory, and liquid-damage triage guide.
- **Crash Log Analyzer**: Parses local macOS `.ips` and `.crash` reports to identify root causes and suggest plain-English fixes.
- **Startup Services Manager**: Lists user and system LaunchAgents with flicker-free enable/disable controls and change logging.
- **Deep Network Diagnostics**: Packet loss, jitter, and multi-provider DNS latency benchmarks.
- **Parallel App Uninstaller & Leftover Cleanup**: Multi-threaded macOS app scanner with `plutil` metadata parsing, background pre-warming, leftover detection, and Trash-only removal.
- **Protection Checkup & Symptom Troubleshooter**: Read-only audit of Time Machine, XProtect, Firewall, FileVault, OS Updates, and Screen Lock, plus a guided "Something's not working" helper.
- **Safety & Privacy Core**: Rust-enforced path denylist, SQLite rollback/change log, polite app quit, and privacy-redacted report export.
