# Changelog

All notable changes to Sailswift are documented here.

---

## v1.1.5 (Current)

*Signed, notarized, and settings-safe*

### Important Fix

- **Game Settings Preservation** - Sailswift no longer resets your Ship of Harkinian settings
  - Earlier versions unintentionally wiped everything but mod settings from `shipofharkinian.json` (controller bindings, enhancements, randomizer options, window/audio settings) whenever a mod was toggled, reordered, or deleted
  - Config writes now touch only the two mod-related keys and preserve everything else
  - You'll need to reconfigure your SoH settings once; they'll stick from now on

### Added

- **Signed & Notarized** - Releases carry an Apple Developer ID signature and Apple notarization; no Gatekeeper warnings or right-click-to-open
- **Partial Catalog Indicator** - Browse retries failed GameBanana pages and shows "Partial results" instead of silently displaying an incomplete list

### Fixed

- **Load Order Duplicates** - Duplicate entries (from `.otr`/`.o2r` siblings sharing a name) are cleaned up automatically and position numbers are correct
- **Honest Update Results** - Failed mod updates no longer report success or clear the update badge
- **Modpack Import Counts** - "N installed" now reflects what actually landed on disk
- **One-Click Install Coverage** - `shipofharkinian://` links now work for Texture, Model, Map, Spray, and Gui items, bringing supported types to all ten
- **Memory Use** - Checksum verification streams large downloads instead of loading them into memory

### Security

- **Pre-Extraction Validation** - Archive entries are checked for unsafe paths (traversal, absolute paths) before anything is written to disk

---

## v1.1.4

*Mod updates, pixel UI, and download fixes*

### Added

- **Mod Update Action** - Actually update mods that have the orange "Update" badge
  - Click the Update badge directly to trigger a re-download into the same folder
  - Right-click any folder for context menu with "Update Mod" and "Show in Finder"
  - Old mod files are removed and replaced with new version
  - Notification appears in ticker on successful update

- **Folder Context Menu** - Right-click folder rows for quick actions
  - "Update Mod" (only shown when update is available)
  - "Show in Finder" (always available)

- **Pixel Art UI** - Retro pixel icons for action bar buttons and pixel boat branding
  - Custom SVG pixel icons for all action bar buttons
  - PressStart2P font for retro text elements
  - Pixel boat view matching the website icon
  - AccentColor asset for consistent theming

### Fixed

- **Re-download Duplicates** - Re-downloading a mod that already has a folder no longer creates files with `_1` suffix; old mod files are replaced cleanly
- **Browse Thumbnail Sizing** - Mod cards in browse mode no longer stretch when images have extreme aspect ratios (e.g., health bars, UI textures)
- **Download Speed** - Downloads now match browser speeds (fixed CDN throttling from custom User-Agent)

---

## v1.1.3

*Icon update*

### Changed

- **App Icon** - Updated to pixel boat icon matching the website

---

## v1.1.2

### Added

- **Action Bar** - New bottom toolbar in mod list with quick access buttons
  - Multi-select toggle button to enter/exit selection mode
  - Toggle button for enabling/disabling selected mod/folder
  - Delete button for removing selected items
  - Open Mods Folder button to reveal mods directory in Finder
  - Refresh button to reload mod list
  - Selection count display when items are selected

- **Multi-Select Mode Toggle** - Enter selection mode without holding Command
  - Click checkmark button in action bar to toggle mode
  - Command+click still works (implicitly enters mode)
  - Enable/disable buttons disabled while in multi-select mode
  - Selection checkboxes appear on folder rows
  - Auto-exits mode after deletion or cancellation

- **Modpack to Profile Conversion** - Create profile from imported modpack
  - After importing a modpack, notification prompts to save as profile
  - Click notification ticker to see confirmation dialog
  - Creates profile with modpack name and current mod configuration

- **Load Order Auto-Sync** - All enabled mods now automatically appear in load order
  - On startup, enabled mods missing from load order are added
  - Stale entries (disabled/deleted mods) are automatically removed
  - Ensures load order numbers display consistently for all enabled mods

### Fixed

- **Click Registration** - Fixed folders not responding to clicks consistently
  - Removed empty tap gesture handler that was consuming click events
  - Selection checkbox now a proper button for reliable interaction

- **Modpack Per-File States** - Individual mod file states now preserved in modpacks
  - Previously only saved one state per folder, losing individual file states
  - Now stores `modStates` dictionary mapping each file's stableId to enabled state
  - Import applies individual states after downloading

- **Modpack Export Count** - Fixed misleading "mods without GameBanana IDs" warning
  - Now counts unique folders instead of individual files
  - Display shows "Mod folders to include" for clarity

- **Load Order Numbers** - Fixed inconsistent display of load order position
  - Previously only showed for mods toggled through Sailswift
  - Now all enabled mods show their load order number in the mod list

### Removed

- **Toolbar Buttons** - Removed Toggle, Delete, Refresh, and Open Mods Folder buttons from main toolbar (now in action bar)

---

## v1.1.1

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
- **Item Type Support** - Correctly fetch files for Sound, Skin, Texture, and other GameBanana item types via the API (one-click URL installs for Texture/Model/Map/Spray/Gui remained blocked until v1.1.5)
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
- **Homebrew Support** - Install via `brew install --cask sailswift` (see the Installation page for the current Homebrew 6 command)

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
| v1.1.5 | 2026-07-30 | Signed & notarized, SoH settings preservation, load order dedupe, one-click install coverage, partial catalog indicator, pre-extraction archive validation |
| v1.1.4 | 2026-01-24 | Mod update action, pixel UI, re-download fix, thumbnail fix, download speed fix |
| v1.1.3 | 2026-01-23 | Pixel boat app icon |
| v1.1.2 | 2026-01-21 | Action bar, multi-select mode toggle, modpack-to-profile, click fix |
| v1.1.1 | 2026-01-20 | Mod profiles, modpacks, update checker, notification ticker, batch deletion, dynamic categories, bug fixes |
| v1.0.5 | 2026-01-19 | App icon |
| v1.0.4 | 2026-01-19 | GameBanana integration icon |
| v1.0.3 | 2026-01-19 | Fast downloads, placeholder icons |
| v1.0.2 | 2026-01-19 | RAR support, item type handling |
| v1.0.1 | 2026-01-19 | Security hardening |
| v1.0.0 | 2026-01-19 | First stable release, auto-updates |
| v1.0.0-beta2 | 2026-01-19 | Load order, downloads, 7-Zip |
| v1.0.0-beta1 | 2026-01-18 | Initial release |
