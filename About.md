# About Window Resize

## Inspiration

Window Resize was inspired by [**Windowサイズ!**](https://www.vector.co.jp/soft/win95/util/se188835.html) ("Window Size!" — "サイズ" is the Japanese word for "size"), a classic Windows utility created by **MARiN** (佐藤 雅弘 / Masahiro Sato).

Back when the author of Window Resize worked as a PC magazine editor, capturing application screenshots at precise dimensions was a daily task. Windowサイズ! was the go-to tool for that — so essential, in fact, that the author once contacted MARiN directly to request a fix for an inconsistent tab order in the controls. MARiN graciously updated the software, and it continued to be a trusted part of the everyday workflow.

The name **Window Resize** is a deliberate nod to that lineage. The "Re" in "Resize" carries the meaning of revisiting and rebuilding the same idea — a precise window sizing tool — for a new platform and a new era.

This project exists out of respect and gratitude for the original Windowサイズ! and its creator.

## What is Window Resize?

Window Resize is a macOS menu bar utility that sizes any application window to an exact pixel size — either by dragging or entirely from the keyboard.

It runs quietly in the menu bar with no window of its own. While you drag a window edge, it watches the size and, when you get close to one of your preset sizes, shows an overlay border marking the target. Release the mouse and the window snaps to that exact size. For keyboard-driven work, Quick Presets and incremental resize shortcuts apply sizes without touching the mouse at all.

## Who is it for?

- **Developers** testing responsive layouts at specific breakpoints
- **Designers** preparing screenshots at exact dimensions
- **Content creators** recording screencasts at consistent sizes
- **Anyone** who wants precise, repeatable window sizing

## How it works

### Snap resize (drag)

1. Drag any window's edge or corner to resize it
2. As the size approaches a preset, an overlay border and size label appear
3. Release the mouse — the window snaps to the preset size

The snap threshold is 50pt: both width and height must independently fall within that distance of a preset. The window's position is preserved; only its size changes. Hold **Shift** while dragging to lock the original aspect ratio.

Move drags (position-only changes) are deliberately ignored — macOS Sequoia and later provide native edge and corner snapping for that.

### Keyboard

| Shortcut | Action |
|---|---|
| `Control+Option+1`–`9` | Apply Quick Preset 1–9 to the frontmost window |
| `Control+Option+Arrows` | Grow / shrink by 10px, center-anchored |
| `Control+Option+Shift+Arrows` | Precision mode — grow / shrink by 1px |
| `Control+Option+Z` | Undo (per-window resize history) |
| `Control+Option+Shift+Z` | Redo |

Every binding is customizable in Settings, with conflict detection against macOS system shortcuts and against other actions in the app. Keyboard operations show a brief centered HUD on the target window confirming the applied size.

Shortcuts are intercepted with a `CGEvent` tap and consumed before the foreground app sees them, so there is no system beep.

## Key Features

| Feature | Details |
|---------|---------|
| Snap-to-preset resize | Drag to resize; snaps to the nearest enabled preset within 50pt |
| Overlay preview | Configurable border — 9 colors, solid / dashed / animated ("marching ants") |
| Aspect ratio display | Live ratio shown during resize (16:9, 4:3, golden ratio, etc.) |
| Shift to lock ratio | Hold Shift while resizing to constrain proportions |
| Quick Presets | Up to 9 named sizes on `Control+Option+1`–`9`, editable labels and dimensions |
| Incremental resize | ±10px, or ±1px in precision mode, center-anchored |
| Undo / Redo | Per-window frame history |
| Built-in presets | 18 sizes from VGA to 4K UHD, individually enabled or disabled |
| Custom presets | Define your own sizes with labels |
| Multi-display | Works across all connected displays |
| Localization | 16 languages, following the macOS system language |
| Launch at login | Optional, via `SMAppService` |
| Lightweight | Pure Swift, no Electron, no helper processes |

## Settings

The settings window has four tabs:

- **General** — Quick Presets (label, size, shortcut), Launch at Login, Shift-to-lock-ratio
- **Appearance** — overlay border color, line style and animation, set independently for plain resize and for snap; aspect ratio label toggle
- **Shortcuts** — every keyboard binding in a two-column grid, with conflict alerts
- **Presets** — the 18 built-in presets with enable / disable toggles

## System Requirements

- macOS 13.0 (Ventura) or later
- Apple Silicon or Intel
- Accessibility permission (required — the app cannot resize any window without it)

No Screen Recording permission is needed.

## Built-in Preset Sizes

18 presets, sorted by pixel area. Six Mac-specific sizes are disabled by default because they match particular Mac displays and make poor general-purpose snap targets — enable them in the Presets tab if you want them.

| Size | Label | Default |
|------|-------|---------|
| 640 × 480 | VGA | On |
| 800 × 600 | SVGA | On |
| 1024 × 768 | XGA | On |
| 1280 × 720 | HD | On |
| 1280 × 800 | WXGA | On |
| 1080 × 1080 | Instagram | On |
| 1280 × 1024 | SXGA | On |
| 1440 × 900 | MacBook Air 13" | Off |
| 1024 × 1366 | iPad | On |
| 1470 × 956 | MacBook Air 13" M3 | Off |
| 1512 × 982 | MacBook Air 15" | Off |
| 1680 × 1050 | WSXGA+ | On |
| 1728 × 1117 | MacBook Pro 14" | Off |
| 1920 × 1080 | Full HD | On |
| 1920 × 1200 | WUXGA | On |
| 2560 × 1440 | QHD / iMac | Off |
| 2560 × 1600 | MacBook Pro 16" | Off |
| 3840 × 2160 | 4K UHD | On |

## Quick Preset Defaults

| Shortcut | Label | Size | Shape |
|----------|-------|------|-------|
| `Control+Option+1` | Writing | 1280 × 800 | Landscape 16:10 |
| `Control+Option+2` | Reading | 900 × 1200 | Portrait 3:4 |
| `Control+Option+3` | Browsing | 1440 × 900 | Wide 16:10 |
| `Control+Option+4` | Sidebar | 720 × 900 | Narrow 4:5 |
| `Control+Option+5` | Preview | 1920 × 1080 | Full wide 16:9 |

## Architecture

Window Resize is built with **Swift** (SwiftUI + AppKit) and compiled directly with `swiftc` — there is no Xcode project file. The source is approximately 4,000 lines across 17 files.

- Window enumeration: `CGWindowListCopyWindowInfo`
- Window resizing: `AXUIElement` API (Accessibility framework)
- Drag tracking: `NSEvent` global monitors plus `CGWindowList` polling, throttled to 50ms
- Shortcut interception: `CGEvent.tapCreate` at the session event tap, so matched keys are consumed
- Overlay: borderless `NSWindow` at floating level, ignoring mouse events
- Settings: `UserDefaults` + `SMAppService`, SwiftUI views hosted in an `NSHostingController`
- Menu bar: `NSStatusItem` + `NSMenu` (AppKit)

The `CGEvent` tap is why the app is not sandboxed — event taps are unavailable inside App Sandbox.

## Distribution

| Channel | Signing | Status |
|---------|---------|--------|
| Direct download (GitHub) | Developer ID + Notarized | Available |
| Mac App Store | — | Abandoned (see [[Status]]) |

Two formats are published: a ZIP containing the app, and a `.pkg` installer that can optionally install the user manuals.

## License

MIT License — free and open source.
