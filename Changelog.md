# Changelog

All notable changes to Sailswift are documented here.

---

## v1.1.1 (Current)

*Major feature release*

### Added

- **Mod Profiles** - Save and load different mod configurations
  - Save current mod states and load order as named profiles
  - Load profiles to restore exact configuration
  - Auto-download missing mods from GameBanana when loading profiles
  - Visual download progress with placeholders in mod list
  - GameBanana ID tracking for seamless downloads

- **Modpack Export/Import** - Share mod collections with others
  - Export all mods to `.sailswiftpack` file format
  - Includes load order, enabled states, and GameBanana references
  - Import modpacks and auto-download available mods
  - Warns about mods without GameBanana IDs (manual install required)

- **Mod Update Checker** - Check installed mods for GameBanana updates
  - Compares download timestamp with GameBanana's last update date
  - Visual "Update" badge on folders with updates
  - Status message shows number of updates found

- **Notification Ticker** - Non-intrusive notification system
  - Scrolling ticker bar above the mods section
  - Cycles through notifications automatically
  - Click to open popover with full notification history
  - Individual dismissal or "Clear All" option
  - Download completions now appear here instead of popup dialogs

- **Batch Deletion** - Delete multiple mod folders at once
  - Command+click to multi-select folders
  - Press Delete key to initiate batch deletion
  - Red confirmation ticker for destructive actions
  - Click ticker to confirm in popover dialog
  - Selected folders visually gray out pending confirmation

- **Separate Download Systems** - Independent UI for different download contexts
  - Profile downloads: Show as placeholders in left sidebar mod list
  - Browse downloads: Show in right popover, stay until manually cleared
  - Each system has its own progress tracking and dismissal behavior

- **Dynamic Category Filtering** - Enhanced category filtering in Browse tab
  - Categories now extracted dynamically from cached mods
  - Shows mod count per category (e.g., "UI (45)")
  - Sorted by popularity, then alphabetically

- **Additional Sort Options** - Two new sorting methods added
  - Most Views: Sort by view count
  - Most Liked: Sort by community likes

- **Archived Files Display** - Better handling of archived mod files
  - Archived files shown separately in download file picker
  - Visual distinction between current and archived versions

### Fixed

- **Profile: Mods not disabled** - Mods downloaded after profile creation now properly disable when applying
- **Profile: Per-folder saving** - Now saves all mods individually instead of one per folder
- **Profile: stableId collision** - .otr and .o2r files with same name no longer collide
- **Profile: Duplicate downloads** - Multiple mods sharing same GameBanana ID now only download once
- **Modpack: Duplicate downloads** - Same fix applied to modpack imports
- **Folder toggle: Load order** - Toggling folders now correctly updates load order
- **Folder toggle: Path matching** - Fixed to properly match nested folders
- **Load order: Pipe character** - Mod names containing `|` now sanitized to prevent corruption
- **Load order: Empty parsing** - Empty load order no longer returns `[""]`

### Improved

- **Download Performance** - Throttled progress updates to reduce UI lag with many downloads
- **Browse Download Popover** - Downloads stay visible until manually cleared with X button
- **About View** - Added Acknowledgments section (Sparkle, Marquee libraries)

### Dependencies

- Added [Marquee](https://github.com/SwiftUIKit/Marquee) library for smooth scrolling text

---

## v1.0.5

### Added

- **App Icon** - Custom sailboat icon with warm sunset gradient
  - Displays in Dock, Finder, and About window
  - Retro 16-bit style matching GameBanana integration icon
  - 1024x1024 source in Asset Catalog, auto-scaled by Xcode

---

## v1.0.4

### Added

- **GameBanana Integration Icon** - 32x32 icon for GameBanana's 1-click mod manager feature
  - Bundled in app Resources folder

---

## v1.0.3

### Added

- **Fast Downloads** - Browser-equivalent download speeds using URLSessionDownloadTask
- **Placeholder Icons** - Context-aware SF Symbols for mods without images (based on item type)

### Fixed

- **Memory Leak** - URLSession now properly invalidated after downloads complete
- **User-Agent Header** - Restored proper API identification

---

## v1.0.2

### Added

- **RAR Support** - Extract `.rar` archives using 7-Zip with unar fallback for RAR5
- **Item Type Support** - Correctly fetch files for Sound, Skin, Texture, and other GameBanana item types
- **unar Fallback** - Automatic fallback to unar when 7-Zip can't handle RAR5 compression

### Security

- **Item Type Sanitization** - API item types validated against allowlist to prevent URL injection

---

## v1.0.1

### Security

- **MD5 Verification** - Downloaded files are now verified against GameBanana checksums
- **URL Scheme Validation** - Input parameters validated (numeric IDs, allowlist item types)
- **Zip Slip Protection** - Archive extraction validates file paths to prevent directory traversal
- **Path Sanitization** - Folder names use allowlist approach with unicode normalization

---

## v1.0.0

*First stable release*

### Added

- **Auto-Updates** - Automatic update checking via Sparkle framework with EdDSA signing
- **Check for Updates** - Manual update check via Sailswift menu
- **DMG Installer** - Official DMG download in addition to ZIP
- **Homebrew Support** - Install via `brew install --cask sailswift`

---

## v1.0.0-beta2

### Added
- **Load Order Management** - Drag-and-drop reordering synced with Ship of Harkinian config
- **Download Progress** - Real-time tracking showing MB downloaded / total MB
- **7-Zip Support** - Extract `.7z` archives with auto-detection of 7-Zip binary
- **7-Zip Install Prompt** - Automatic prompt to install via Homebrew when needed
- **Import Confirmation** - Popover showing mod details before downloading
- **Multiple Downloads** - Download several mods simultaneously with stacked progress display
- **Mod Metadata** - Saves `.sailswift.json` with original mod name for accurate GameBanana lookups

### Improved
- **Download UI** - Changed from sheet to popover (click outside to dismiss)
- **Single Window** - URL scheme now properly reuses existing window
- **Documentation** - Updated App Sandbox section wording

---

## v1.0.0-beta1

*Initial public release*

### Features
- **Core Mod Management** - Enable, disable, and delete mods
- **Hierarchical Folders** - Collapsible tree view for organized mods
- **GameBanana Integration** - Browse and search mods in-app
- **Mod Cache** - Pre-loaded mod list for instant local filtering
- **URL Scheme** - One-click install via `shipofharkinian://` links
- **ZIP Extraction** - Automatic extraction using macOS ditto
- **Game Launcher** - Launch Ship of Harkinian with AltAssets config
- **Settings** - Game path configuration and preferences
- **Dark/Light Mode** - Follows system appearance
- **Profile Data Models** - Foundation for mod profiles (UI coming later)

---

## Planned Features

Features under consideration for future releases:

- **Drag & Drop Install** - Drop mod files directly into Sailswift
- **Quick Look Preview** - Preview mod contents before installing

---

## Version History

| Version | Date | Notes |
|---------|------|-------|
| v1.1.1 | 2026-01-20 | Mod profiles, modpacks, update checker, notification ticker, batch deletion, dynamic categories, bug fixes |
| v1.0.5 | 2026-01-19 | App icon |
| v1.0.4 | 2026-01-19 | GameBanana integration icon |
| v1.0.3 | 2026-01-19 | Fast downloads, placeholder icons |
| v1.0.2 | 2026-01-19 | RAR support, item type handling |
| v1.0.1 | 2026-01-19 | Security hardening |
| v1.0.0 | 2026-01-19 | First stable release, auto-updates |
| v1.0.0-beta2 | 2026-01-19 | Load order, downloads, 7-Zip |
| v1.0.0-beta1 | 2026-01-18 | Initial release |
