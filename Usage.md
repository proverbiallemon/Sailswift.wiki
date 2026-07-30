# Usage

## Managing Your Mods

### The Mod List

The main view shows all mods in your mods directory:
```
~/Library/Application Support/com.shipofharkinian.soh/mods/
```

- **Folders** appear with a disclosure triangle to expand/collapse
- **Mods** show their enabled/disabled state with visual indicators
- **Nested folders** are fully supported

### Enable/Disable Mods

- **Click** a mod to toggle its enabled state
- **Folder controls** toggle all mods within that folder
- Enabled mods use `.otr` or `.o2r` extensions
- Disabled mods use `.disabled` or `.di2abled` extensions

### Delete Mods

- **Right-click** a mod and select "Delete"
- Or select a mod and press **Delete** key
- Or click the **trash icon** in the action bar
- A confirmation step guards deletion - a dialog for single mods, a red confirmation ticker for batch deletes. You can turn this off in Settings.

---

## Action Bar

The action bar sits at the bottom of the mod list, providing quick access to common operations.

| Button | Icon | Function |
|--------|------|----------|
| Multi-select | ○ / ● | Toggle multi-select mode on/off |
| Toggle | ⏻ | Enable/disable selected mod/folder |
| Delete | 🗑 | Delete selected item(s) |
| Open Mods Folder | 📁 | Reveal the mods directory in Finder |
| Refresh | ↻ | Reload mod list |

As of v1.1.4, the action bar buttons use custom pixel-art icons.

### Multi-Select Mode

Multi-select mode allows you to select multiple folders for batch operations without holding Command.

**Entering Multi-Select Mode:**
- Click the **checkmark circle** button in the action bar
- Or **Command+click** any folder (automatically enters mode)

**While in Multi-Select Mode:**
- Selection checkboxes appear on folder rows
- Enable/disable buttons are **grayed out** (can't toggle mods while selecting)
- Click checkboxes to select/deselect folders
- Selection count appears in the action bar

**Exiting Multi-Select Mode:**
- Click the multi-select toggle button again
- Delete selected items (auto-exits after deletion)
- Cancel a pending deletion

---

## Load Order Management

Ship of Harkinian loads mods in order, where **later mods override earlier ones**.

### Accessing Load Order

The Load Order section appears at the bottom of the mod list. Click the header to expand/collapse.

### Understanding Priority

```
Low Priority    →    High Priority
ModA | ModB | ModC
```

- Mods at the **end** of the list have **higher priority**
- Higher priority mods override conflicting files from lower priority mods
- Example: If both ModA and ModC modify the same texture, ModC's version is used

### Reordering Mods

**Drag and Drop:**
- Drag a mod to a new position in the list

**Up/Down Buttons:**
- Select a mod and use the arrow buttons for precise control

### Automatic Sync

Load order changes are immediately saved to:
```
~/Library/Application Support/com.shipofharkinian.soh/shipofharkinian.json
```

The `EnabledMods` field stores the order as a pipe-separated list.

---

## Installing Mods from GameBanana

### Method 1: In-App Browser

1. Click the **Browse** tab
2. **Search** by typing in the search field
   - Filtering is instant (searches pre-loaded cache)
   - Matches mod names and author names
3. **Click a mod** to view details
4. **Select a file** from the available downloads
5. Click **Download**
6. Monitor progress in the download popover

### Method 2: One-Click Install (URL Scheme)

Sailswift registers the `shipofharkinian://` URL scheme for seamless installation from websites. Works for all ten GameBanana item types: Mod, Sound, Skin, Texture, Model, Map, Tool, Spray, Gui, and Wip.

**How it works:**

1. Click a compatible link on GameBanana or other sites
2. Sailswift opens (or comes to front if already running)
3. Import confirmation shows:
   - Mod thumbnail
   - Mod name and author
   - File name and size
4. Click **Install** to download
5. Progress appears in the download popover

**URL Format:**
```
shipofharkinian://https//gamebanana.com/mmdl/{fileId},{itemType},{modId}
```

**Example:**
```
shipofharkinian://https//gamebanana.com/mmdl/1513584,Mod,578470
```

**Test the URL scheme:**
```bash
open "shipofharkinian://https//gamebanana.com/mmdl/1513584,Mod,578470"
```

---

## Download Management

### Download Popover

- Click the **download icon** in the toolbar to show/hide
- Click **outside** the popover to dismiss without canceling
- Downloads continue in the background

### Multiple Downloads

- Start multiple downloads simultaneously
- Downloads stack in the popover
- Each shows individual progress

### Progress Display

Progress shows as: `X.X MB / Y.Y MB`

Progress refreshes at most every 100 ms, or whenever it advances by 1%, whichever comes first.

### Archive Extraction

After download completes:

| Format | Extraction |
|--------|------------|
| `.zip` | Automatic (uses macOS ditto) |
| `.7z` | Requires 7-Zip |
| `.rar` | Uses 7-Zip, falls back to unar for RAR5 |

If 7-Zip is missing, Sailswift prompts to install via Homebrew.

---

## Mod Profiles

Profiles let you save and switch between different mod configurations - one for vanilla-plus, one for a randomizer run, and so on.

**Saving a profile:**

1. Set up your mods the way you want (enabled states and load order)
2. Save the current state as a named profile
3. The profile stores every mod file's state individually, plus the load order and GameBanana IDs

**Applying a profile:**

1. Load the profile with one click
2. Mods are enabled/disabled to match the saved state, and the load order is restored
3. Mods missing from your library are automatically downloaded from GameBanana - placeholder rows in the mod list show download progress
4. Right-click a profile to rename or delete it

Profiles are stored in `~/Library/Application Support/Sailswift/profiles.json`.

---

## Sharing Modpacks

Modpacks package your whole setup into a single `.sailswiftpack` file you can send to anyone.

**Exporting:**

1. Choose Export Modpack and give it a name, author, and description
2. The pack includes every mod folder's GameBanana reference, the load order, and per-file enabled/disabled states
3. Sailswift warns about folders without GameBanana IDs - those can't be auto-downloaded on the other end

**Importing:**

1. Open a `.sailswiftpack` file
2. Sailswift downloads the mods from GameBanana (mods you already have are skipped) and applies the saved states, including individual file states within folders
3. Mods that need manual installation are listed
4. After a successful import, a ticker notification offers to save the modpack as a profile - click it and choose "Create Profile"

---

## Updating Mods

When an installed mod has a newer version on GameBanana, its folder shows an orange **Update** badge with a shimmer effect.

**To update:**

- **Click the Update badge** directly, or
- **Right-click** the folder and choose **Update Mod** (the context menu also has "Show in Finder")

Sailswift removes the old mod files from the folder, downloads the latest version, and extracts it in place. Your `.sailswift.json` metadata is refreshed so the badge clears. If an update fails, Sailswift reports the failure and keeps the badge so you can retry.

---

## Notifications

Status messages appear in a scrolling marquee ticker above the mod list instead of popup dialogs.

- **Ticker** - Download completions, updates, and other status messages scroll by automatically
- **History** - Click the ticker to open a popover with the full notification history; dismiss items individually or "Clear All"
- **Confirmation ticker** - Batch deletes show a static red ticker; click it to confirm or cancel the deletion

---

## Launching the Game

### Setup

1. Open **Settings** (Cmd+,)
2. Set your Ship of Harkinian path
3. Configure AltAssets if needed

### Launch

1. Enable/disable your desired mods
2. Adjust load order if needed
3. Click **Launch Game**
4. Sailswift closes after launch

### AltAssets

The AltAssets setting in Ship of Harkinian affects how certain mods load. Sailswift can automatically configure this when launching.

---

## Settings

Access via **Cmd+,** or the menu bar.

| Setting | Description |
|---------|-------------|
| **Game Location** | Path to your `soh.app` file (Browse to set it) |
| **Mods Folder** | Shows the mods directory path, with quick actions to open it in Finder |
| **Check for updates automatically** | Let Sparkle check for Sailswift updates daily |
| **Auto-enable AltAssets when mods are active** | Turn on AltAssets in the SoH config when mods are enabled |
| **Confirm before deleting mods** | Show a confirmation step before deleting mods |

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Cmd+, | Open Settings |
| Delete | Delete selected mod |
| Return | Confirm dialog |
| Esc | Cancel dialog |

---

## Tips

- **Organize with folders** - Create subfolders in the mods directory to group related mods
- **Load order matters** - Put your most important mods at the end (highest priority)
- **Use the URL scheme** - Install the [GameBanana integration](https://gamebanana.com/tools/21731) for one-click downloads
- **Use profiles** - Save different mod configurations for different playthroughs
- **Use multi-select mode** - Toggle it on to select multiple folders without holding Command
