# Installation

## System Requirements

| Requirement | Details |
|-------------|---------|
| **macOS** | 13.0 (Ventura) or later |
| **Game** | [Ship of Harkinian](https://www.shipofharkinian.com/) installed |
| **Optional** | [7-Zip](https://www.7-zip.org/) for `.7z` and `.rar` archives |
| **Optional** | [unar](https://theunarchiver.com/command-line) for RAR5 files |

## Download & Install

### Homebrew (Recommended)

The easiest way to install Sailswift is via [Homebrew](https://brew.sh/):

```bash
brew trust --cask pocketbeardev/sailswift/sailswift
brew install --cask pocketbeardev/sailswift/sailswift
```

> **Note**: Homebrew 6.0+ requires third-party casks to be trusted before installing. The `brew trust` line approves just the Sailswift cask. On Homebrew 5 or earlier, use `brew tap PocketBearDev/sailswift && brew install --cask sailswift` instead.

To update:
```bash
brew upgrade --cask pocketbeardev/sailswift/sailswift
```

To uninstall:
```bash
brew uninstall --cask pocketbeardev/sailswift/sailswift
brew untap PocketBearDev/sailswift  # only if you tapped manually on Homebrew 5 or earlier
```

### From Release

1. Download the latest release from the [Releases page](https://github.com/proverbiallemon/Sailswift/releases)
2. Open the DMG or extract the ZIP
3. Drag `Sailswift.app` to your Applications folder
4. **First launch**: Just double-click - it opens like any other app

> **Note**: As of v1.1.5, Sailswift is signed with an Apple Developer ID and notarized by Apple, so there are no Gatekeeper warnings. If you're installing v1.1.4 or older, see [Bypassing Gatekeeper](#bypassing-gatekeeper) below.

### Installing 7-Zip (Optional)

7-Zip is needed for `.7z` and `.rar` archives. ZIP files work without any additional software.

If you try to download a `.7z` or `.rar` mod without 7-Zip installed, Sailswift will prompt you to install it:

```bash
brew install 7zip
```

Or install manually from [7-zip.org](https://www.7-zip.org/).

Sailswift detects 7-Zip from these locations:
- Bundled in app (future releases)
- `/opt/homebrew/bin/7z` or `7zz` (Homebrew ARM)
- `/usr/local/bin/7z` or `7zz` (Homebrew Intel)
- `/opt/local/bin/7z` or `7zz` (MacPorts)

### Installing unar (Optional)

Some RAR5 files use compression methods that 7-Zip can't handle. In these cases, Sailswift falls back to unar:

```bash
brew install unar
```

Sailswift detects unar from these locations:
- `/opt/homebrew/bin/unar` (Homebrew ARM)
- `/usr/local/bin/unar` (Homebrew Intel)
- `/opt/local/bin/unar` (MacPorts)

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

This is created automatically when you first run Ship of Harkinian. The current path is shown under Settings → General → Mods Folder, and the "Open Mods Folder" quick action there reveals it in Finder.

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

### Bypassing Gatekeeper

> **Only needed for v1.1.4 and older.** Releases from v1.1.5 onward are signed and notarized and open without any warnings.

Older Sailswift versions weren't signed with an Apple Developer certificate, so macOS blocks them on first launch.

#### macOS Sequoia (15.0+) / Tahoe (26.0+)

1. Double-click `Sailswift.app` — you'll see **"Sailswift" Not Opened**
2. Click **Done** (not "Move to Trash")
3. Open **System Settings** → **Privacy & Security**
4. Scroll down to **Security**
5. Find "Sailswift was blocked to protect your Mac"
6. Click **Open Anyway**
7. A confirmation dialog appears — click **Open Anyway** again
8. Sailswift will now launch normally

#### macOS Ventura (13.0) – Sonoma (14.x)

1. Right-click `Sailswift.app` and select **Open**
2. Click **Open** in the dialog that appears
3. Sailswift will now launch normally

> **Why did this happen?** Signing requires a paid Apple Developer Program membership, which Sailswift didn't have until v1.1.5. Releases from v1.1.5 onward are signed with a Developer ID (PBWeb LLC) and notarized by Apple, so this section no longer applies to current versions.

### Game path not detected

**Solution**: Manually set the path in Settings to your `soh.app` file.

### Mods directory doesn't exist

**Solution**: Run Ship of Harkinian at least once to create the directory structure.

### Permission denied errors

Sailswift requires access to `~/Library/Application Support/`. This should work automatically since the App Sandbox is disabled.

If issues persist, check System Settings > Privacy & Security > Files and Folders.
