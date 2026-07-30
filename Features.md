# Features

## Core Mod Management

- **Enable/Disable Mods** - Click to toggle mod state with visual indicators
- **Hierarchical Folders** - Organize mods in collapsible folder tree view
- **Folder Controls** - Toggle all mods within a folder at once
- **Delete Mods** - Remove mods via context menu or keyboard shortcuts
- **Batch Deletion** - Command+click to multi-select, Delete key with confirmation ticker
- **Action Bar** - Quick access buttons for toggle, delete, multi-select, open folder, and refresh
- **Multi-Select Mode** - Toggle button to enter selection mode without holding Command
- **File Type Support** - Handles `.otr`, `.o2r`, `.disabled`, and `.di2abled` files

## Load Order Management

Ship of Harkinian loads mods in a specific order, where later mods override earlier ones.

- **Visual Ordering** - See all enabled mods in their current priority
- **Inline Numbers** - Each enabled mod shows its load order position in the mod list
- **Auto-Sync** - Enabled mods are automatically added to load order on startup
- **Drag-and-Drop** - Reorder mods by dragging them
- **Up/Down Buttons** - Fine-tune order with precision controls
- **Real-Time Sync** - Changes automatically save to SoH config
- **Collapsible UI** - Expand/collapse the Load Order section

## Mod Profiles

Save and restore different mod configurations for different play styles.

- **Save Profiles** - Capture current mod states and load order
- **Load Profiles** - Restore exact configuration with one click
- **Auto-Download** - Missing mods are automatically downloaded from GameBanana
- **Progress Tracking** - Visual placeholders show download progress in mod list
- **GameBanana Integration** - Profiles store mod IDs for seamless downloads
- **Rename/Delete** - Manage profiles with context menu options

## Modpack Sharing

Share your mod collection with others via `.sailswiftpack` files.

### Export
- **Full Configuration** - Includes all mods, load order, and enabled states
- **Per-File States** - Preserves individual file enabled/disabled states within folders
- **GameBanana References** - Stores mod IDs for automatic downloads
- **Metadata** - Add pack name, author, and description
- **Compatibility Check** - Warns about folders without GameBanana IDs

### Import
- **Auto-Download** - Downloads available mods from GameBanana
- **Skip Existing** - Mods already installed are skipped
- **Progress Display** - Real-time download status
- **Manual Install List** - Shows mods that need manual installation
- **Save as Profile** - Option to create a profile from imported modpack

## Mod Updates

Check if installed mods have updates available on GameBanana, then install them in place.

- **Automatic Detection** - Compares download date with GameBanana's update timestamp
- **Visual Indicators** - Orange "Update" badge with a repeating shimmer on folders with available updates
- **One-Click Update** - Click the badge to re-download the mod in place
- **Context Menu** - Right-click a folder for "Update Mod" and "Show in Finder"
- **Clean Replacement** - Old mod files are removed before the new version is extracted
- **Honest Results** - Failed updates report the failure and keep the badge (v1.1.5)
- **Status Display** - Shows number of updates found after checking
- **Per-Mod Tracking** - Uses `.sailswift.json` metadata for accurate comparison

## Notification System

Non-intrusive notification ticker for status updates.

- **Scrolling Ticker** - Messages scroll like a news ticker above the mods section
- **Notification History** - Click ticker to see all notifications in a popover
- **Download Notifications** - Completed downloads appear in ticker instead of popups
- **Dismissal Options** - Clear individual notifications or "Clear All"
- **Confirmation Ticker** - Red ticker for destructive actions (batch delete)

## GameBanana Integration

Browse, search, and download mods without leaving the app.

### In-App Browser
- **Mod Cache** - Pre-loads all mods for instant local filtering
- **Search & Filter** - Fuzzy search by name or author
- **Category Filtering** - Dynamic categories with counts (e.g., "UI (45)")
- **Sort Options** - Newest, Updated, Most Views, Most Liked
- **Embedded WebView** - Click mods to view GameBanana page in-app
- **Mod Details** - View thumbnails, descriptions, and file options
- **Archived Files** - Shows archived versions separately in file picker
- **Download Files** - Select specific files from multi-file mods
- **Resilient Loading** - Failed catalog pages retry up to 3 times; if a page still fails you get a "Partial results (N mods)" indicator instead of a silently short list

### One-Click Install
- **URL Scheme** - `shipofharkinian://` protocol for seamless installation
- **All Item Types** - Mod, Sound, Skin, Texture, Model, Map, Tool, Spray, Gui, and Wip
- **Import Confirmation** - Preview mod details before downloading
- **Single Window** - Links open in existing Sailswift window

### Download System
- **Fast Downloads** - Browser-equivalent speeds using system-level optimization
- **Progress Tracking** - Real-time display (MB downloaded / total MB)
- **Multiple Downloads** - Download several mods simultaneously
- **Separate Contexts** - Profile downloads show in sidebar, Browse downloads in popover
- **Persistent Popover** - Browse downloads stay visible until manually cleared
- **Background Downloads** - Click outside popover without canceling

### Archive Support
| Format | Support |
|--------|---------|
| ZIP | Built-in (uses macOS ditto) |
| 7z | Requires 7-Zip (auto-prompt to install) |
| RAR | Uses 7-Zip, falls back to unar for RAR5 |

## Game Integration

- **One-Click Launch** - Start Ship of Harkinian from Sailswift
- **AltAssets Config** - Automatically configured when launching
- **Path Auto-Detection** - Finds your SoH installation
- **Clean Exit** - App closes after launching the game

## Mod Metadata

When downloading from GameBanana, Sailswift saves metadata for accurate lookups:

- Original mod name (folder names may differ)
- GameBanana mod ID
- Download timestamp

This ensures the "View on GameBanana" feature works even when folder names don't match.

## Native Mac Experience

- **SwiftUI Interface** - Native look and feel
- **Light/Dark Mode** - Follows system appearance
- **Placeholder Icons** - Context-aware SF Symbols for mods without images
- **Instant Startup** - No interpreter overhead
- **Keyboard Shortcuts** - Delete key removes the selection; Cmd+, opens Settings; Return/Esc confirm or cancel dialogs
- **macOS 13.0+** - Modern Swift concurrency features

## Distribution

- **Developer ID Signed** - Releases are signed with an Apple Developer ID (PBWeb LLC)
- **Notarized** - Notarized and stapled by Apple, so there are no Gatekeeper warnings
- **Secure Auto-Updates** - Sparkle updates are EdDSA-signed

---

## Development Status

### Implemented

- Core mod management (enable/disable/delete)
- Action bar with multi-select toggle, toggle, delete, open mods folder, and refresh buttons
- Batch deletion with multi-select and confirmation
- Hierarchical folder tree view
- Load order management with drag-and-drop
- Mod profiles (save/load configurations)
- Modpack export/import (.sailswiftpack files)
- Mod update checker with shimmering badges
- Notification ticker system
- GameBanana API integration
- Mod cache with local filtering
- Dynamic category filtering with counts
- URL scheme handler with import confirmation
- Single-window behavior
- Game launcher with AltAssets
- ZIP, 7z, and RAR extraction with progress
- Separate download UIs (sidebar placeholders vs popover)
- 7-Zip and unar installation prompts
- Mod metadata preservation
- Auto-updates via Sparkle framework
- MD5 verification during downloads (streamed in 1 MB chunks, no memory spike on multi-GB archives)
- URL scheme input validation
- Zip slip protection for archives (archive listing validated before extraction, plus a post-extraction symlink check)
- Path sanitization with allowlist
- GameBanana item type support (all ten: Mod, Sound, Skin, Texture, Model, Map, Tool, Spray, Gui, Wip)
- Fast downloads using URLSessionDownloadTask
- Context-aware placeholder icons (SF Symbols)
- Developer ID signing + notarization (v1.1.5)
- SoH settings preservation (only mod keys are ever written, v1.1.5)
- Pre-extraction archive validation
- Load-order dedupe on load
- Partial-catalog indicator
- Pixel-art UI
- Folder context menu
- Modpack-to-profile conversion
- Per-file modpack state preservation
- Unit test suite

### Planned

- Drag & drop file installation
- Quick Look preview integration
