# Welcome to Sailswift

<p align="center">
  <img src="https://raw.githubusercontent.com/proverbiallemon/Sailswift/main/docs/icon.png" alt="Sailswift Icon" width="128" height="128">
</p>

**Native macOS mod manager for [Ship of Harkinian](https://www.shipofharkinian.com/)** - built with Swift and SwiftUI.

Sailswift is the actively maintained native Swift version of [Saildeck](https://github.com/proverbiallemon/Saildeck-macOS), offering better performance, a more polished UI, and faster updates.

---

## Quick Links

| | |
|---|---|
| **[[Features]]** | Full feature list and comparison |
| **[[Installation]]** | Download, setup, and build instructions |
| **[[Usage]]** | How to manage mods, load order, and more |
| **[[Technical Details]]** | Architecture, file formats, and API docs |
| **[[Changelog]]** | Version history and release notes |

---

## Highlights

- **Mod Profiles** - Save and load different mod configurations with auto-download
- **Modpack Sharing** - Export/import `.sailswiftpack` files to share with others
- **Mod Updates** - Detect available GameBanana updates and install them in place with one click
- **GameBanana integration** - Browse, search, and download mods directly in-app
- **One-click install** - `shipofharkinian://` URL scheme for seamless mod installation
- **Load order management** - Drag-and-drop reordering synced with SoH config
- **Signed & Notarized** - Developer ID signed and notarized by Apple since v1.1.5; opens with no Gatekeeper warnings
- **Action Bar & Multi-Select** - Batch toggle, delete, and select without holding Command
- **Native performance** - Swift and SwiftUI for instant startup

---

## Requirements

- macOS 13.0 (Ventura) or later
- [Ship of Harkinian](https://www.shipofharkinian.com/) installed
- Optional: [7-Zip](https://www.7-zip.org/) for `.7z` and `.rar` archives (`brew install 7zip`)
- Optional: [unar](https://theunarchiver.com/command-line) for RAR5 files (`brew install unar`)

---

## Getting Started

1. **[Download the latest release](https://github.com/proverbiallemon/Sailswift/releases)**
2. Move `Sailswift.app` to your Applications folder
3. Open Sailswift and set your Ship of Harkinian path in Settings (Sailswift is signed and notarized as of v1.1.5, so it opens normally on first launch.)
4. Start managing your mods!

See the **[[Installation]]** page for detailed setup instructions.

---

## Related Projects

- [Saildeck-macOS](https://github.com/proverbiallemon/Saildeck-macOS) - Python/tkinter version (cross-platform compatible)
- [Ship of Harkinian](https://www.shipofharkinian.com/) - The game itself
- [GameBanana SoH Mods](https://gamebanana.com/games/16121) - Community mod repository
