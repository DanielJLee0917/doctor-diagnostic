# Security & Privacy Policy

Doctor Diagnostic is designed from the ground up as a **100% local, privacy-first** utility. Because diagnostic tools inspect sensitive system state, safety and transparency are core architectural invariants rather than afterthoughts.

## Privacy Guarantees

- **Zero Telemetry & Zero Accounts**: Doctor Diagnostic does not collect analytics, crash telemetry, usage metrics, or personal identifiers. There is no cloud backend or user account.
- **No Network Data Exfiltration**: Outbound network traffic is strictly limited to user-initiated local connectivity checks (pinging your local gateway and public resolvers like `1.1.1.1` / DNS benchmarks). No system information is ever transmitted off your machine.
- **In-Memory Hardware Checks**: The Live Microphone Check and Live Webcam Check run entirely in local memory. Audio test clips are discarded immediately when you leave or re-record, and camera video is never recorded or saved to disk.
- **Privacy-Redacted Exports**: Exported diagnostic reports automatically redact usernames, local file paths, IP addresses, and serial numbers before writing to disk.

## Safety Architecture

- **Rust-Enforced Path Denylist (`src-tauri/src/denylist.rs`)**: Every file-touching operation passes through a centralized Rust validator that blocks system directories (`/System`, `/Library`, `/usr`, `/bin`, `/sbin`, `/private/var`), user documents (`~/Documents`, `~/Desktop`, `~/Pictures`, `~/Movies`, `~/Music`), credentials/keychains, and browser profiles/cookies/passwords.
- **Trash-Only Cleanup**: Cache cleanup and app leftover removal move items to the OS Trash rather than permanently deleting them, enabling straightforward recovery.
- **Polite Process Quit**: Closing apps in Simple mode uses polite termination (giving apps a chance to prompt for unsaved work) and protects essential macOS system services.
- **Explicit Consent & Dry-Run Preview**: No system change runs automatically during a scan. Every remediation requires explicit user confirmation, with a dry-run preview in Advanced mode and a local SQLite change log (`src-tauri/src/db.rs`) tracking undoable actions.
- **Strict Content Security Policy**: The Tauri WebView enforces a locked-down CSP (`default-src 'self'`) with bundled offline fonts and zero external CDN scripts.

## Supported Versions

| Version | Status |
| --- | --- |
| `0.1.x` (macOS 12+) | Actively maintained |

## Reporting a Vulnerability

If you discover a security vulnerability, privilege-escalation issue, or denylist bypass, **please do not open a public GitHub issue**.

Instead, report it privately using **GitHub Security Advisories** (`Security` → `Advisories` → `Report a vulnerability` on this repository). Include:
1. A clear description of the issue and affected component (e.g., `src-tauri/src/denylist.rs` or a specific Tauri command).
2. Minimal reproduction steps.
3. Potential impact and any suggested remediation.

You can expect an initial acknowledgment within 72 hours.
