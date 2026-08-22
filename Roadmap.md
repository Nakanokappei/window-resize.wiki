# Roadmap

Future plans and ideas for Window Resize. Items are roughly ordered by priority.

For what already shipped, see [[Status]].

## Planned

### Window Position Control
- Move windows to screen edges or center after resizing
- Combine resize + position into a single action (e.g., "1280x720, top-left")
- Snap currently preserves the window's position and changes only its size

### Multiple Windows at Once
- Apply a size to several windows in one action
- Useful for setting up multi-window layouts (e.g., side-by-side comparison)

### Preset Size Profiles
- Group presets into named profiles (e.g., "Web Development", "Video Editing")
- Quick-switch between profiles, so the active snap targets change with the task
- Partially addressed today by per-preset enable / disable in the Presets tab, but that is a single global set

## Under Consideration

### Window Layout Templates
- Predefined screen layouts (half-left, half-right, quarter grid, etc.)
- Similar to macOS Stage Manager / third-party tiling, but focused on exact pixel sizes

### Automation / Scripting
- AppleScript or Shortcuts support
- Automate resize operations from external workflows

### iCloud Sync for Custom Presets
- Sync custom presets and shortcut bindings across multiple Macs
- Complicated by the current distribution model: iCloud entitlements effectively require App Sandbox, which the app cannot adopt while it uses a `CGEvent` tap for keyboard shortcuts

## Not Planned

These are explicitly out of scope:

- **Window tiling / management** — This app focuses on precise pixel resizing, not general window management
- **Screenshot capture** — Present in v1.x, removed in v2.0, and not planned to return. Resize the window with Window Resize, then capture it with the macOS built-in `Command+Shift+4` (press Space to target a window). If you want resize and capture in one app, that is what the Windows version does
- **Move snap** — Dragging a window to a screen edge or corner is handled natively by macOS Sequoia and later, so the app deliberately ignores move drags
- **Mac App Store distribution** — Rejected twice under Guideline 2.4.5; see [[Status]]
- **Windows/Linux support** — A separate Windows version exists at [Window Resize and Capture](https://github.com/Nakanokappei/window-resize-and-capture)
- **Xcode project file** — The `swiftc` + shell script build is intentional for simplicity

## Suggest an Idea

Open an [issue on GitHub](https://github.com/Nakanokappei/window-resize/issues) with the label `enhancement`.
