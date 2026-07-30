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
- Confirmation dialog prevents accidental deletion

---

## Action Bar

The action bar sits at the bottom of the mod list, providing quick access to common operations.

| Button | Icon | Function |
|--------|------|----------|
| Multi-select | ○ / ● | Toggle multi-select mode on/off |
| Toggle | ⏻ | Enable/disable selected mod/folder |
| Delete | 🗑 | Delete selected item(s) |
| Refresh | ↻ | Reload mod list |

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

Sailswift registers the `shipofharkinian://` URL scheme for seamless installation from websites.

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

Updates every 64KB for responsive feedback.

### Archive Extraction

After download completes:

| Format | Extraction |
|--------|------------|
| `.zip` | Automatic (uses macOS ditto) |
| `.7z` | Requires 7-Zip |

If 7-Zip is missing, Sailswift prompts to install via Homebrew.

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
| **Game Path** | Path to your `soh.app` file |
| **AltAssets** | Enable/disable AltAssets on launch |
| **Confirm Delete** | Show confirmation before deleting mods |

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| Cmd+, | Open Settings |
| Delete | Delete selected mod |
| Space | Toggle selected mod |
| Arrow keys | Navigate mod list |

---

## Tips

- **Organize with folders** - Create subfolders in the mods directory to group related mods
- **Load order matters** - Put your most important mods at the end (highest priority)
- **Use the URL scheme** - Install the [GameBanana integration](https://gamebanana.com/) for one-click downloads
- **Use profiles** - Save different mod configurations for different playthroughs
- **Use multi-select mode** - Toggle it on to select multiple folders without holding Command
