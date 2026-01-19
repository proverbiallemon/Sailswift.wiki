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
| `itemType` | Mod, Sound, Skin, Texture, Model, Map, Tool, Spray, Gui, or Wip |
| `modId` | GameBanana mod ID (for mod details) |

### Item Type Handling

Different item types use different API endpoints:
- **Mod**: Uses `/Mod/{id}/Files` endpoint
- **Other types**: Uses `/{type}/{id}?_csvProperties=_aFiles`

Item types are validated against an allowlist to prevent URL injection:
```swift
private let validItemTypes: Set<String> = [
    "Mod", "Sound", "Skin", "Texture", "Model", "Map", "Tool", "Spray", "Gui", "Wip"
]
```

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

### Fast Downloads

Uses `URLSessionDownloadTask` with delegate callbacks for browser-equivalent speeds:

```swift
let delegate = DownloadDelegate()
let session = URLSession(configuration: config, delegate: delegate, delegateQueue: nil)

delegate.onProgress = { bytesWritten, totalBytes in
    // Update progress UI
}

delegate.onComplete = { location, error in
    session.finishTasksAndInvalidate()  // Prevent memory leak
    // Move file from temp location
}

let task = session.downloadTask(with: url)
task.resume()
```

### Display

- Format: `X.X MB / Y.Y MB`
- Uses `ByteCountFormatter`
- Real-time progress via delegate callbacks

### UI

- **Popover-based** (not sheet) - Click outside to dismiss
- **Stacked display** - Multiple downloads in scrollable list
- **Toggle visibility** - Toolbar download button
- **Placeholder icons** - SF Symbols based on item type when no image available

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

### RAR Files

Uses 7-Zip with unar fallback for RAR5 files with unsupported compression methods.

**unar detection paths:**
1. `/opt/homebrew/bin/unar` (Homebrew ARM)
2. `/usr/local/bin/unar` (Homebrew Intel)
3. `/opt/local/bin/unar` (MacPorts)

### Missing Tool Prompts

When extraction tools are missing, Sailswift shows an alert with a "Copy Command" button:
- **7-Zip**: `brew install 7zip`
- **unar**: `brew install unar`

---

## Security Measures

- **MD5 Checksum Verification** - Downloads verified against GameBanana's MD5 hash
- **Zip Slip Protection** - Extracted files validated to stay within target directory
- **Symlink Attack Prevention** - Symlinks resolved and checked during extraction
- **URL Path Sanitization** - Item types validated against allowlist before API calls
- **Folder Name Sanitization** - Allowlist-based character filtering with unicode normalization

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
| RAR Extraction | 7-Zip + unar fallback |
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
