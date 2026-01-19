# Changelog

All notable changes to Sailswift are documented here.

---

## v1.0.0-beta2 (Current)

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

- **Mod Profile UI** - Save and load different mod configurations
- **Drag & Drop Install** - Drop mod files directly into Sailswift
- **Quick Look Preview** - Preview mod contents before installing
- **Update Checking** - Notify when new Sailswift versions are available
- **Modpack Export/Import** - Share mod collections with others
- **MD5 Verification** - Verify download integrity

---

## Version History

| Version | Date | Notes |
|---------|------|-------|
| v1.0.0-beta2 | 2024 | Load order, downloads, 7-Zip |
| v1.0.0-beta1 | 2024 | Initial release |
