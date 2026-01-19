# Installation

## System Requirements

| Requirement | Details |
|-------------|---------|
| **macOS** | 13.0 (Ventura) or later |
| **Game** | [Ship of Harkinian](https://www.shipofharkinian.com/) installed |
| **Optional** | [7-Zip](https://www.7-zip.org/) for `.7z` archives |

## Download & Install

### Homebrew (Recommended)

The easiest way to install Sailswift is via [Homebrew](https://brew.sh/):

```bash
brew tap PocketBearDev/sailswift
brew install --cask sailswift
```

To update:
```bash
brew upgrade --cask sailswift
```

To uninstall:
```bash
brew uninstall --cask sailswift
brew untap PocketBearDev/sailswift
```

### From Release

1. Download the latest release from the [Releases page](https://github.com/proverbiallemon/Sailswift/releases)
2. Open the DMG or extract the ZIP
3. Drag `Sailswift.app` to your Applications folder
4. **First launch**: Right-click the app and select "Open" to bypass Gatekeeper

> **Note**: Since Sailswift isn't signed with an Apple Developer certificate, macOS will show a warning on first launch. Right-click and select "Open" to allow it.

### Installing 7-Zip (Optional)

7-Zip is only needed if you download mods packaged as `.7z` archives. ZIP files work without any additional software.

If you try to download a `.7z` mod without 7-Zip installed, Sailswift will prompt you to install it:

```bash
brew install 7zip
```

Or install manually from [7-zip.org](https://www.7-zip.org/).

Sailswift detects 7-Zip from these locations:
- Bundled in app (future releases)
- `/opt/homebrew/bin/7z` or `7zz` (Homebrew ARM)
- `/usr/local/bin/7z` or `7zz` (Homebrew Intel)
- `/opt/local/bin/7z` or `7zz` (MacPorts)

---

## Initial Setup

### 1. Set Game Path

On first launch, Sailswift will try to auto-detect your Ship of Harkinian installation.

If not found automatically:
1. Open **Settings** (Cmd+,)
2. Click "Browse" next to Game Path
3. Navigate to your `soh.app` file

### 2. Verify Mods Directory

Sailswift uses the standard SoH mods directory:
```
~/Library/Application Support/com.shipofharkinian.soh/mods/
```

This is created automatically when you first run Ship of Harkinian.

### 3. Test with a Mod

1. Click the **Browse** tab
2. Search for any mod
3. Click **Download** on a file
4. Verify it appears in your mod list

---

## Build from Source

### Prerequisites

- Xcode 14 or later
- macOS 13.0 or later

### Steps

1. Clone the repository:
   ```bash
   git clone https://github.com/proverbiallemon/Sailswift.git
   cd Sailswift
   ```

2. Open in Xcode:
   ```bash
   open Sailswift.xcodeproj
   ```

3. Build and run: Press **Cmd+R**

### Release Build

```bash
xcodebuild -project Sailswift.xcodeproj -scheme Sailswift -configuration Release build
```

The built app will be at `./build/Release/Sailswift.app`

### Creating a DMG

```bash
hdiutil create -volname "Sailswift" -srcfolder build/Release/Sailswift.app -ov -format UDZO Sailswift.dmg
```

### Creating a ZIP

```bash
cd build/Release && zip -r ../../Sailswift.zip Sailswift.app
```

---

## Troubleshooting

### "Sailswift can't be opened because it is from an unidentified developer"

This is macOS Gatekeeper protecting you from unsigned apps.

**Solution**: Right-click the app and select "Open", then click "Open" in the dialog.

### Game path not detected

**Solution**: Manually set the path in Settings to your `soh.app` file.

### Mods directory doesn't exist

**Solution**: Run Ship of Harkinian at least once to create the directory structure.

### Permission denied errors

Sailswift requires access to `~/Library/Application Support/`. This should work automatically since the App Sandbox is disabled.

If issues persist, check System Preferences > Privacy & Security > Files and Folders.
