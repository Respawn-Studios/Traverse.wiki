# Themes and Customization

Traverse includes a native AppKit + SwiftUI Theme Engine and **Live Theme Studio** so you can tune Solid and Liquid Glass surfaces across the entire workspace while keeping text readable in both Light and Dark appearances.

![Traverse Dual-Pane Workspace](images/dual-pane-dark.png)

## Live Theme Studio

Open **Settings -> Appearance -> Open Theme Studio…** (or pick a starter theme during Initial Setup).

- **8 Built-in Presets:** Switch between native macOS Glass, Graphite Solid, Midnight Indigo, Nord Frost, Forest Slate, Amber Warmth, Rose Quartz, and High Contrast presets.
- **Palette-Preserving Preset Switching:** Clicking a preset updates your color tones and accent color while remembering your current **Solid vs. Liquid Glass** choice, transparency sliders, and per-section overrides. Use **Full Preset Reset** whenever you want a preset's default material layout too.
- **Per-Section Overrides:** Customize colors, tint strength, and transparency globally or individually for 7 workspace regions:
  1. **Title & Tabs** (window title bar and folder tab strip)
  2. **Navigation Bar** (Back/Forward/Refresh, address bar, and search field)
  3. **Sidebar** (Places, Locations, Network, Tags, and custom categories)
  4. **File Canvas** (Details, List, Icons, Miller Columns, and This Mac)
  5. **Status Bar** (bottom item counts, view switcher, and progress indicators)
  6. **Editor Chrome** (built-in text editor sidebars, headers, and tool chrome)
  7. **Cards & Popovers** (hover summaries, address suggestions, drive cards, and wizards)
- **Independent Liquid Glass Transparency:** Adjust glass translucency continuously per section outside of macOS system settings. When macOS **Reduce Transparency** or **Increase Contrast** is enabled in System Settings, Traverse automatically falls back to high-contrast opaque surfaces.
- **WCAG AA Readability Guard:** Traverse evaluates background/foreground contrast live and automatically adjusts tint strength or text polarity when **Enforce Readability** is enabled.

## Finder vs. Explorer Starting Presets

In **Initial Setup** or **Settings -> Appearance**, choose **Finder** or **Explorer** as a starting point, then customize any individual toggle freely to build a hybrid:

| Option | Finder Preset | Explorer Preset |
| --- | --- | --- |
| Address Bar Position | Bottom Path Bar | Top Address Bar |
| Sidebar Color Tags | Shown by default | Hidden by default |
| File Row Tag Dots | Shown by default | Hidden by default |
| New Tab Destination | Home | This Mac |
| Keyboard Profile | Mac (`⌘` shortcuts) | Explorer (`Ctrl` + `⌘` aliases) |

## Sidebar Customization & Custom Icons

Right-click any empty area in the sidebar and choose **Customize Sidebar…** (or open it from **Settings -> Appearance -> File List**):

- **Drag and Drop Everything:** Reorder categories and items, move items across categories, or create custom categories.
- **Custom Icons:** Pick any SF Symbol or upload a custom image file (PNG, JPEG, TIFF, WebP, HEIC, or ICNS) for any sidebar item or category. Unreferenced custom icon files are cleaned up automatically.
- **Background & Selection Style:** Choose Glass, Vibrant, Solid, or Tinted sidebar surfaces, and pick **Passive Monochrome** selection when focus leaves the sidebar so the active file pane stays visually clear.
- **Glassy Overlay Scrollbar:** When the sidebar overflows vertically, a slim semi-transparent overlay scrollbar keeps full horizontal room for folder names.
