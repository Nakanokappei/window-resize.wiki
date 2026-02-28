# About Window Resize

## Inspiration

Window Resize was inspired by [**Windowサイズ!**](https://www.vector.co.jp/soft/win95/util/se188835.html) ("Window Size!" — "サイズ" is the Japanese word for "size"), a classic Windows utility created by **MARiN** (佐藤 雅弘 / Masahiro Sato).

Back when the author of Window Resize worked as a PC magazine editor, capturing application screenshots at precise dimensions was a daily task. Windowサイズ! was the go-to tool for that — so essential, in fact, that the author once contacted MARiN directly to request a fix for an inconsistent tab order in the controls. MARiN graciously updated the software, and it continued to be a trusted part of the everyday workflow.

The name **Window Resize** is a deliberate nod to that lineage. The "Re" in "Resize" carries the meaning of revisiting and rebuilding the same idea — a precise window sizing tool — for a new platform and a new era.

This project exists out of respect and gratitude for the original Windowサイズ! and its creator.

## What is Window Resize?

Window Resize is a macOS menu bar utility that lets you resize any running application window to an exact pixel size — in just two clicks.

It lives in your menu bar, lists all open windows, and offers a set of preset sizes to choose from. No dragging edges, no guessing dimensions, no measuring.

## Who is it for?

- **Developers** testing responsive layouts at specific breakpoints
- **Designers** preparing screenshots at exact dimensions
- **Content creators** recording screencasts at consistent sizes
- **Anyone** who wants precise, repeatable window sizing

## How it works

1. Click the menu bar icon
2. Hover over a running application to see its windows
3. Select a preset size — the window resizes instantly

Optionally, Window Resize can capture a screenshot of the window immediately after resizing.

## Key Features

| Feature | Details |
|---------|---------|
| Built-in presets | 12 sizes covering MacBook, iMac, and standard resolutions (XGA, HD, 4K, etc.) |
| Custom presets | Define your own sizes with labels |
| Screenshot capture | Auto-capture after resize (file save + clipboard) |
| Multi-display | Works across all connected displays |
| Localization | 16 languages supported |
| Launch at login | Optional, via macOS login items |
| Lightweight | Pure Swift, no Electron, no background processes |

## System Requirements

- macOS 13.0 (Ventura) or later
- Accessibility permission (required for window resizing)
- Screen Recording permission (optional, for screenshot feature)

## Built-in Preset Sizes

| Label | Width | Height |
|-------|------:|-------:|
| MacBook Air 13" | 1470 | 956 |
| MacBook Air 15" | 1710 | 1112 |
| MacBook Pro 14" | 1512 | 982 |
| MacBook Pro 16" | 1728 | 1117 |
| iMac 24" | 2048 | 1329 |
| XGA | 1024 | 768 |
| WXGA | 1280 | 800 |
| HD (720p) | 1280 | 720 |
| Full HD (1080p) | 1920 | 1080 |
| WUXGA | 1920 | 1200 |
| QHD (1440p) | 2560 | 1440 |
| 4K UHD | 3840 | 2160 |

## Architecture

Window Resize is built with **Swift** (SwiftUI + AppKit) and compiled directly with `swiftc` — no Xcode project file. The entire source is approximately 1,200 lines across 10 files.

- Window enumeration: `CGWindowListCopyWindowInfo`
- Window resizing: `AXUIElement` API (Accessibility framework)
- Screenshot: `SCScreenshotManager` (macOS 14+) with `CGWindowListCreateImage` fallback
- Settings: `UserDefaults` + `SMAppService`
- Menu: `NSStatusItem` + `NSMenu` (AppKit)

## Distribution

| Channel | Signing | Status |
|---------|---------|--------|
| Direct download (GitHub) | Developer ID + Notarized | Available |
| Mac App Store | Apple Distribution + Sandbox | Under review |

## License

MIT License — free and open source.
