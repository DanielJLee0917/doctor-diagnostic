# Changelog

All notable changes to **Doctor Diagnostic** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned
- Windows native collector and remediation backend (`src-tauri/src/platform/windows/`)
- Signed and notarized macOS & Windows release builds with optional auto-updates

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
