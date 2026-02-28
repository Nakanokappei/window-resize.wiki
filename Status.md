# Status

Current development and release status for Window Resize.

## Current Release

| | |
|---|---|
| **Version** | 1.0 |
| **Build** | 3 |
| **Date** | February 2026 |
| **Min OS** | macOS 13.0 (Ventura) |
| **Architecture** | Universal (Apple Silicon + Intel) |

## Distribution Status

| Channel | Status | Link |
|---------|--------|------|
| GitHub (Direct Download) | **Available** | [Releases](https://github.com/Nakanokappei/window-resize/releases) |
| Mac App Store | **Under Review** | Submitted February 2026 |

The direct download version is signed with Developer ID and notarized by Apple. The Mac App Store version runs in App Sandbox.

## Recent Changes (v1.0)

- 12 built-in preset sizes (MacBook, iMac, standard resolutions)
- Custom user-defined presets with labels
- Screenshot capture after resize (ScreenCaptureKit on macOS 14+)
- Screenshot save to user-selected folder + clipboard copy
- Settings window with auto-sizing height
- Launch at login support
- 16 languages: English, Japanese, Chinese (Simplified/Traditional), Spanish, French, German, Italian, Portuguese, Russian, Arabic, Hindi, Indonesian, Korean, Vietnamese, Thai
- Menu bar icon with app icons per window entry
- Multi-display support with per-screen size validation
- macOS 26 Liquid Glass icon support (.icon format)

## Development Log

| Date | Milestone |
|------|-----------|
| Feb 2026 | App Store build submitted (v1.0 build 3) |
| Feb 2026 | Privacy policy published |
| Feb 2026 | App Sandbox support added |
| Feb 2026 | Settings window auto-resize implemented |
| Feb 2026 | App icon redesigned (Icon Composer, Liquid Glass layers) |
| Feb 2026 | ScreenCaptureKit integration (macOS 14+) |
| Feb 2026 | Retina screenshot support |
| Feb 2026 | 16-language localization complete |
| Feb 2026 | Initial release (Developer ID, GitHub) |

## Known Limitations

- **Accessibility permission required** — macOS requires the user to grant Accessibility access in System Settings before the app can resize windows
- **Some apps resist resizing** — A few applications (e.g., Apple Maps, some games) enforce their own minimum/maximum window sizes
- **Stale Accessibility permission** — After app rebuild, macOS may cache a stale trust state; the app detects this and guides the user to re-authorize
