# Technical Details

This page covers the architecture and implementation details for developers and power users.

## Architecture Overview

### Pattern: MVVM

```
Sailswift/
├── App/           # Entry point and global state
├── Models/        # Data models
├── Views/         # SwiftUI views
├── ViewModels/    # Business logic
├── Services/      # File and config operations
└── Utilities/     # Extensions and constants
```

### Key Principles

- **Singleton Services** - `GameBananaAPI.shared`, `GameBananaModCache.shared`, `FileService.shared`
- **Async/Await** - All I/O uses Swift concurrency
- **@MainActor** - Used for all published state (`AppState`, `GameBananaModCache`)
- **Single Window** - Uses `Window` (not `WindowGroup`) for proper single-instance behavior

---

## File Locations

| Purpose | Path |
|---------|------|
| Mods Directory | `~/Library/Application Support/com.shipofharkinian.soh/mods/` |
| Game Config | `~/Library/Application Support/com.shipofharkinian.soh/shipofharkinian.json` |
| Sailswift Profiles | `~/Library/Application Support/Sailswift/profiles.json` |
| Mod Metadata | `{mod_folder}/.sailswift.json` |

---

## File Extensions

| Extension | Type | State |
|-----------|------|-------|
| `.otr` | OTR mod | Enabled |
| `.o2r` | O2R mod | Enabled |
| `.disabled` | OTR mod | Disabled |
| `.di2abled` | O2R mod | Disabled |

---

## URL Scheme

### Format

```
shipofharkinian://https//gamebanana.com/mmdl/{fileId},{itemType},{modId}
```

Note: Double slash after `https` is intentional for URL parsing.

### Components

| Part | Description |
|------|-------------|
| `fileId` | GameBanana file ID (for download URL) |
| `itemType` | Usually "Mod" |
| `modId` | GameBanana mod ID (for mod details) |

### Example

```
shipofharkinian://https//gamebanana.com/mmdl/1513584,Mod,578470
```
- fileId = 1513584
- itemType = Mod
- modId = 578470

### Implementation

1. **Registration** - Defined in `Info.plist` under `CFBundleURLTypes`
2. **Single Instance** - `LSMultipleInstancesProhibited` ensures one window
3. **Handler** - `SailswiftApp.swift` using `.onOpenURL()`
4. **Parser** - Extracts components from URL
5. **Confirmation** - Shows `ImportConfirmationView` with mod preview
6. **Download** - Calls `GameBananaAPI.fetchFileInfo()` then `DownloadManager.downloadFile()`

---

## Load Order System

### Storage Format

Ship of Harkinian stores enabled mods in `shipofharkinian.json`:

```json
{
  "CVars": {
    "gSettings": {
      "EnabledMods": "ModA|ModB|ModC"
    }
  }
}
```

### Behavior

- **Pipe-separated** list of mod names (without extension or path)
- **Order matters** - Later mods override earlier ones
- **Sync** - `GameConfigService.get/setModLoadOrder()` reads/writes this value
- **State tracking** - `AppState.modLoadOrder` as `[String]`

### Operations

| Action | Effect on Load Order |
|--------|---------------------|
| Enable mod | Added to end (highest priority) |
| Disable mod | Removed from list |
| Delete mod | Removed from list |
| Reorder | List updated in place |

---

## Mod Metadata System

### Purpose

Preserves original mod name for accurate GameBanana lookups when folder names differ.

### File: `.sailswift.json`

Created in each mod folder on download:

```json
{
  "gameBananaName": "Actual Mod Name",
  "gameBananaModId": 578470,
  "downloadedAt": "2026-01-19T12:00:00Z"
}
```

### Lookup Chain

`Mod.searchableName(modsDirectory:)` checks:
1. Metadata file (`gameBananaName`)
2. Folder name
3. File name (fallback)

---

## GameBanana API

### Version

Uses GameBanana API v11.

### Mod Cache

`GameBananaModCache` pre-loads all mods for instant local filtering:

```swift
@MainActor
class GameBananaModCache: ObservableObject {
    static let shared = GameBananaModCache()
    @Published var mods: [GameBananaMod] = []

    func loadAllIfNeeded() async {
        // Loads all pages with 0.1s delay between requests
    }
}
```

### Request Details

- **User-Agent**: `Sailswift/1.0`
- **Rate Limiting**: 0.1s delay between page requests
- **Filtering**: Local fuzzy search on cached data

---

## Download System

### Progress Tracking

Uses `URLSession.bytes()` for byte-level progress:

```swift
let (bytes, response) = try await session.bytes(from: url)
let totalBytes = response.expectedContentLength

for try await byte in bytes {
    data.append(byte)
    downloadedBytes += 1
    // Update progress every 64KB
}
```

### Display

- Format: `X.X MB / Y.Y MB`
- Uses `ByteCountFormatter`
- Updates every 64KB

### UI

- **Popover-based** (not sheet) - Click outside to dismiss
- **Stacked display** - Multiple downloads in scrollable list
- **Toggle visibility** - Toolbar download button

---

## Archive Extraction

### ZIP Files

Uses built-in macOS tool:
```bash
/usr/bin/ditto -xk archive.zip destination/
```

### 7z Files

Requires 7-Zip binary. Detection paths (in order):

1. Bundled in app (`Bundle.main.path(forResource: "7zz")`)
2. `/opt/homebrew/bin/7z` or `7zz` (Homebrew ARM)
3. `/usr/local/bin/7z` or `7zz` (Homebrew Intel)
4. `/opt/local/bin/7z` or `7zz` (MacPorts)

### Missing 7-Zip Prompt

When 7-Zip is missing, Sailswift prompts to install via Homebrew using AppleScript:

```applescript
tell application "Terminal"
    activate
    do script "brew install 7zip"
end tell
```

---

## Key Source Files

| File | Purpose |
|------|---------|
| `App/SailswiftApp.swift` | Entry point, URL scheme handler |
| `App/AppState.swift` | Global state, import handling, load order |
| `ViewModels/GameBananaAPI.swift` | API client + mod cache |
| `ViewModels/DownloadManager.swift` | Download + extraction |
| `ViewModels/ModManager.swift` | Mod CRUD operations |
| `Services/GameConfigService.swift` | Config read/write |
| `Services/FileService.swift` | File system operations |
| `Models/Mod.swift` | Mod data model + metadata |
| `Models/GameBananaMod.swift` | API response models |

---

## Single Window Behavior

Uses `Window` instead of `WindowGroup` to ensure:
- URL scheme handler reuses existing window
- No duplicate instances from external links
- Combined with `LSMultipleInstancesProhibited` in Info.plist

```swift
var body: some Scene {
    Window("Sailswift", id: "main") {
        MainView()
            .onOpenURL { url in handleIncomingURL(url) }
    }
}
```

---

## App Sandbox

**Disabled** (`com.apple.security.app-sandbox = false`)

### Why?

Required for direct access to:
```
~/Library/Application Support/com.shipofharkinian.soh/mods/
```

Without sandbox disabled, every file operation would require user file selection.

### Implications

- Not distributed via Mac App Store
- Users must trust the app
- Direct file system access

---

## Technology Stack

| Component | Technology |
|-----------|------------|
| UI Framework | SwiftUI |
| Networking | URLSession + async/await |
| Data Persistence | UserDefaults + JSON files |
| ZIP Extraction | `/usr/bin/ditto` |
| 7z Extraction | 7-Zip binary |
| Config Management | JSON encoder/decoder |
| File Operations | FileManager + FileService |
| API Integration | GameBanana API v11 |

---

## Testing

### Test URL Scheme

```bash
open "shipofharkinian://https//gamebanana.com/mmdl/1513584,Mod,578470"
```

### Build Commands

```bash
# Debug build
xcodebuild -project Sailswift.xcodeproj -scheme Sailswift build

# Release build
xcodebuild -project Sailswift.xcodeproj -scheme Sailswift -configuration Release build
```

### Packaging

```bash
# Create DMG
hdiutil create -volname "Sailswift" -srcfolder build/Release/Sailswift.app -ov -format UDZO Sailswift.dmg

# Create ZIP
cd build/Release && zip -r ../../Sailswift.zip Sailswift.app
```
