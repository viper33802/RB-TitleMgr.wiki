# Settings and data safety

**Settings** is the last tab. This page explains what's there, and how the app protects your files.

![Settings](images/settings.png)

## Settings

| Section | What's there |
|---|---|
| **Appearance** | Theme (match system / light / dark) and text size (100-150 %, also Ctrl/Cmd with + − 0) |
| **Data files** | The copies of `profile.data` and `inventory.data` the app works on, and the label export folder. **Save & open** opens them. |
| **Backups** | Automatic backups on/off, how many to keep, and the backup list (see below) |
| **Movie and game lookups** | TMDB bearer token, IGDB client ID and secret ([where to get them](Installation#2-movie-and-game-lookups-for-new-titles)) |

Label layout and colours are on the **Labels** tab (*Adjust layout...*), not here.

## How your files are protected

### Backups

When **Backups** are on (the default), the app saves a copy of **both files together**:

| When | Shown as |
|---|---|
| The **first time you change something after starting the app** (creating a title, an edit, a carousel change, a maintenance tool, or Finish) | Before changes |
| Each time you click **Finish** on Add discs (the exact pair you then copy to the kiosk) | After finish |
| When you click **Back up now** | Manual |
| Before a **restore**, so the restore can be undone | Before restore |

Important: there is **not** a backup before every change. Everything you do after your first change is covered by that one "Before changes" backup (and the next "After finish" one). Want a restore point right before something risky? Click **Back up now** first. Closing and reopening the app also means the next change gets a new "Before changes" backup.

Details:
- Backups are stored in the app's data folder (**Open folder** in Settings):
  - Windows: `%APPDATA%\com.viper33802.rbtitlemgr\backups`
  - macOS: `~/Library/Application Support/com.viper33802.rbtitlemgr/backups`
  - Linux: `~/.local/share/com.viper33802.rbtitlemgr/backups`
- They take little space: each backup only stores what changed since the previous one, typically about a megabyte. The very first backup stores the full files (a few hundred MB for a full-size kiosk) plus one compressed full copy as a fallback.
- **Keep** 50 backups and/or up to 2 GB, whichever limit is hit first. The oldest are removed first; the very first one (the baseline) is never removed automatically.
- **Verify** checks every stored backup. **Show backups** lists them with date, type and size, with **Restore** and **Delete**.
- Turning backups off stops new backups. Crash safety (below) stays on, and existing backups can still be restored.

How to restore: [Common workflows → Restoring a backup](Common-workflows#restoring-a-backup).

### Crash safety (always on)

- **`profile.data`:** before a change is written, the parts about to change are saved to a small file next to it (`profile.data.rbtm-journal`). If the app or computer stops in the middle of writing, the next start puts the old contents back, and the bar at the bottom of the window says the interrupted change was undone. After every change, the app reads the result back to check it.
- **`inventory.data`** is never changed directly. Finish and the inventory tools write a **new file** next to it (`inventory.data.rbtm-new`), check it (number of records, order, and that every change is there), and only then replace the old file. If any check fails, the old file stays as it was.
- **Waiting barcodes** (given to discs on Add discs but not saved with Finish yet) are kept in the app's own folder, so they survive closing the app or a crash. The Session log on Add discs records every change you make.

### External-change guard

The app remembers what each file looked like when it opened it. If something else changes the file afterwards (another program, or you copy a newer file over it), the app **refuses to save** and asks you to open the files again in Settings. Finish also refuses if `inventory.data` was changed by something else after you gave the first disc its barcode.

### Kiosk safety checks

- Every date is checked before saving, because the kiosk skips a whole title if one date is in the wrong form.
- The tables holding the kiosk's identity, tax and pricing (Store, Market, Banner, Vendor, Version) are never edited.
- A new title never gets a number that barcodes in `inventory.data` still point to (otherwise old discs would rent as the new title).
