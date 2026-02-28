# Roadmap

Future plans and ideas for Window Resize. Items are roughly ordered by priority.

## Planned

### Keyboard Shortcuts
- Global hotkey to resize the frontmost window to a preset size
- Enables power-user workflow without touching the menu bar

### Window Position Control
- Move windows to screen edges or center after resizing
- Combine resize + position into a single action (e.g., "1280x720, top-left")

### Multiple Windows at Once
- Select and resize several windows simultaneously
- Useful for setting up multi-window layouts (e.g., side-by-side comparison)

### Preset Size Profiles
- Group presets into named profiles (e.g., "Web Development", "Video Editing")
- Quick-switch between profiles from the menu

### Menu Bar Quick Actions
- One-click resize for favorite/pinned sizes
- Skip the submenu hierarchy for commonly used sizes

## Under Consideration

### Window Layout Templates
- Predefined screen layouts (half-left, half-right, quarter grid, etc.)
- Similar to macOS Stage Manager / third-party tiling, but focused on exact pixel sizes

### Automation / Scripting
- AppleScript or Shortcuts support
- Automate resize operations from external workflows

### iCloud Sync for Custom Presets
- Sync custom presets across multiple Macs via iCloud
- Requires App Sandbox + iCloud entitlement

### Before/After Screenshot Comparison
- Capture screenshots at two different sizes
- Side-by-side or overlay comparison view

## Not Planned

These are explicitly out of scope:

- **Window tiling / management** — This app focuses on precise pixel resizing, not general window management
- **Windows/Linux support** — A separate Windows version exists at [window-resize-windows](https://github.com/Nakanokappei/window-resize-windows)
- **Xcode project file** — The `swiftc` + shell script build is intentional for simplicity

## Suggest an Idea

Open an [issue on GitHub](https://github.com/Nakanokappei/window-resize/issues) with the label `enhancement`.
