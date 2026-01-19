# Features

## Core Mod Management

- **Enable/Disable Mods** - Click to toggle mod state with visual indicators
- **Hierarchical Folders** - Organize mods in collapsible folder tree view
- **Folder Controls** - Toggle all mods within a folder at once
- **Delete Mods** - Remove mods via context menu or keyboard shortcuts
- **File Type Support** - Handles `.otr`, `.o2r`, `.disabled`, and `.di2abled` files

## Load Order Management

Ship of Harkinian loads mods in a specific order, where later mods override earlier ones.

- **Visual Ordering** - See all enabled mods in their current priority
- **Drag-and-Drop** - Reorder mods by dragging them
- **Up/Down Buttons** - Fine-tune order with precision controls
- **Real-Time Sync** - Changes automatically save to SoH config
- **Collapsible UI** - Expand/collapse the Load Order section

## GameBanana Integration

Browse, search, and download mods without leaving the app.

### In-App Browser
- **Mod Cache** - Pre-loads all mods for instant local filtering
- **Search & Filter** - Find mods by name or author
- **Mod Details** - View thumbnails, descriptions, and file options
- **Download Files** - Select specific files from multi-file mods

### One-Click Install
- **URL Scheme** - `shipofharkinian://` protocol for seamless installation
- **Import Confirmation** - Preview mod details before downloading
- **Single Window** - Links open in existing Sailswift window

### Download System
- **Fast Downloads** - Browser-equivalent speeds using system-level optimization
- **Progress Tracking** - Real-time display (MB downloaded / total MB)
- **Multiple Downloads** - Download several mods simultaneously
- **Stacked Display** - Downloads appear in a scrollable popover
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
- **Keyboard Navigation** - Full keyboard support
- **macOS 13.0+** - Modern Swift concurrency features

---

## Development Status

### Implemented

- Core mod management (enable/disable/delete)
- Hierarchical folder tree view
- Load order management with drag-and-drop
- GameBanana API integration
- Mod cache with local filtering
- URL scheme handler with import confirmation
- Single-window behavior
- Game launcher with AltAssets
- ZIP, 7z, and RAR extraction with progress
- Popover-based download UI
- 7-Zip and unar installation prompts
- Mod metadata preservation
- Auto-updates via Sparkle framework
- MD5 verification during downloads
- URL scheme input validation
- Zip slip protection for archives
- Path sanitization with allowlist
- GameBanana item type support (Mod, Sound, Skin, etc.)
- Fast downloads using URLSessionDownloadTask
- Context-aware placeholder icons (SF Symbols)

### Planned

- Mod profile UI (data layer exists)
- Drag & drop file installation
- Quick Look preview integration
- Modpack export/import UI
