# Status

Current development and release status for Window Resize.

## Current Release

| | |
|---|---|
| **Version** | 2.0.2 |
| **Build** | 10 |
| **Date** | August 2026 |
| **Min OS** | macOS 13.0 (Ventura) |
| **Architecture** | Apple Silicon (arm64) / Intel (x86_64) |

## Distribution Status

| Channel | Status | Link |
|---------|--------|------|
| GitHub (Direct Download) | **Available** | [Releases](https://github.com/Nakanokappei/window-resize/releases) |
| Mac App Store | **Abandoned** | — |

The distributed app is signed with Developer ID, notarized by Apple, and stapled. It does **not** run in App Sandbox — the `CGEvent` tap used to consume keyboard shortcuts is unavailable to sandboxed apps.

### Why the Mac App Store was abandoned

Window Resize was rejected twice under **Guideline 2.4.5** (v1.5 build 6 and v2.0 build 8). App Review's position was that using the `AXUIElement` API to resize and reposition windows does not constitute an "accessibility purpose". The same API underlies comparable apps already on the App Store, but review outcomes proved inconsistent, and pursuing it further was not worth the cost. Distribution is now Developer ID only, via GitHub releases.

A side benefit: without the sandbox constraint, keyboard shortcuts can be intercepted with a `CGEvent` tap, which eliminated the system beep that v1.x produced on every shortcut.

## Recent Changes

### v2.0.2 (August 2026)

- **Aspect ratio names now localized** — the overlay showed the named ratios (golden, silver, plastic, bronze) in Japanese to every user regardless of system language. They are now translated across all 16 languages
- Documentation fix: "Move snap" was still listed as a feature in the README although it was removed in v2.0

### v2.0.1 (July 2026)

- Snap threshold widened from 30pt to 50pt, making snaps easier to trigger
- Windows version link updated to the renamed `window-resize-and-capture` repository

### v2.0 (March 2026)

v2.0 was a rewrite rather than an increment. The menu-based "pick a window, pick a size" flow was removed entirely; the menu bar menu now contains only Settings and Quit.

- **Snap-to-preset resize** — drag any window edge and it snaps to the nearest preset on release
- **Overlay preview** — 9 border colors, solid / dashed / animated, styled independently for plain resize and for snap
- **Aspect ratio display** during resize, and Shift to lock the original ratio
- **Quick Presets** — up to 9 named sizes on `Control+Option+1`–`9`
- **Incremental and precision resize** — `Control+Option+Arrows` for ±10px, add Shift for ±1px
- **Undo / Redo** with per-window frame history
- **Fully customizable shortcuts** with conflict detection against system and in-app bindings
- **`CGEvent` tap** replaces the global `NSEvent` monitor — no more system beep
- **Centered HUD** confirming keyboard-driven resizes
- **Settings rebuilt** as four tabs: General, Appearance, Shortcuts, Presets
- **18 built-in presets** (VGA to 4K UHD) with per-preset enable / disable
- **Screenshot capture removed** — see below
- **In-app language picker removed** — the app now follows the macOS system language
- **Move snap removed** — macOS Sequoia and later provide native edge and corner snapping

### Removed in v2.0: screenshot capture

v1.x could capture a screenshot of a window immediately after resizing it, via `SCScreenshotManager` on macOS 14+ with a `CGWindowListCreateImage` fallback. That feature and its `ScreenshotHelper` source file were removed in the v2.0 rewrite, along with the Screen Recording permission requirement. The app no longer captures anything.

The Windows sibling project, [Window Resize and Capture](https://github.com/Nakanokappei/window-resize-and-capture), does still include capture — the two apps are not feature-identical.

## Development Log

| Date | Milestone |
|------|-----------|
| Aug 2026 | v2.0.2 (build 10) — aspect ratio names localized across all 16 languages |
| Jul 2026 | v2.0.1 (build 9) — snap threshold 30pt → 50pt |
| Mar 2026 | Mac App Store abandoned after second Guideline 2.4.5 rejection |
| Mar 2026 | `CGEvent` tap replaces `NSEvent` monitor — keyboard beep eliminated |
| Mar 2026 | Presets tab — 18 built-in presets with enable/disable toggles |
| Mar 2026 | Settings overhaul — 4 tabs, editable shortcuts, 9 overlay colors, animated dash |
| Mar 2026 | v2.0 (build 7) — snap-to-preset rewrite, legacy menu resize removed |
| Mar 2026 | `.pkg` installer with optional user-manual component |
| Feb 2026 | v1.0 (build 3) — initial release, Developer ID, GitHub |
| Feb 2026 | 16-language localization complete |

## Known Limitations

- **Accessibility permission required** — macOS requires the user to grant Accessibility access in System Settings before the app can resize any window
- **Some apps resist resizing** — a few applications (e.g., Apple Maps, some games) enforce their own minimum or maximum window sizes
- **Stale Accessibility permission** — after an app rebuild, macOS may cache a stale trust state; the app probes a live `AXUIElement` operation to detect this and guides the user to re-authorize
- **`.pkg` blocked by Gatekeeper on macOS 26 Tahoe** — see below

### Gatekeeper and the `.pkg` installer

On macOS 26 (Tahoe), a correctly signed, notarized, and stapled `.pkg` is nonetheless rejected by Gatekeeper: a downloaded installer offers only "Move to Trash" with no "Open" option. `spctl -a --type install` fails even though `notarytool` reports Accepted and `stapler validate` succeeds. The issue has been filed on the Apple Developer Forums and is under investigation.

The ZIP distribution is unaffected and passes Gatekeeper normally — **prefer the ZIP**. If you need the `.pkg`, clear the quarantine attribute first:

```
xattr -d com.apple.quarantine ~/Downloads/Window.Resize.pkg
```
