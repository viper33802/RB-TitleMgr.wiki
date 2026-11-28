# Settings and data safety

![Settings](images/settings.png)

## Settings

| Section | What's there |
|---|---|
| **Appearance** | Theme (match system / light / dark) and text size (100-150 %, also Ctrl/Cmd with + − 0) |
| **Data files** | The copies of `profile.data` and `inventory.data` the app works on, and the label export folder. **Save & open** opens them. |
| **Backups** | Automatic backups on/off, how many to keep, and the backup list (see below) |
| **Metadata services** | TMDB bearer token, IGDB client ID and secret ([where to get them](Installation#2-metadata-services-for-new-titles)) |

Label layout and colours are on the **Labels** tab (*Adjust layout...*), not here.

## How your files are protected

### Backups

When **Backups** are on (the default), the app takes a snapshot of **both files together**:

| When | Shown as |
|---|---|
| Before the **first change of each app session** (first title created, edit, carousel change, maintenance action or Finish after starting the app) | Before changes |
| At **Finish** (the exact pair you copy back to the kiosk) | After finish |
| When you click **Back up now** | Manual |
| Before a **restore**, so the restore can be undone | Before restore |

Important: it is **not** a backup before every change. Everything you do after the first change of a session is covered by that one "Before changes" snapshot (and the next Finish). If you want a restore point right before something risky, click **Back up now** first. Restarting the app also starts a new session, so the next change gets a new "Before changes" backup.

Details:
- Backups are stored in the app's data folder (**Open folder** in Settings):
  - Windows: `%APPDATA%\com.viper33802.rbtitlemgr\backups`
  - macOS: `~/Library/Application Support/com.viper33802.rbtitlemgr/backups`
  - Linux: `~/.local/share/com.viper33802.rbtitlemgr/backups`
- They are deduplicated: each snapshot only stores what changed, so a session typically adds about a megabyte. The very first backup stores the full files (a few hundred MB for a full-size kiosk) plus one compressed full copy as a fallback.
- **Keep** 50 backups and/or up to 2 GB, whichever limit is hit first. The oldest are removed first; the very first one (the baseline) is never removed automatically.
- **Verify** checks every stored backup. **Show backups** lists them with date, type and size, with **Restore** and **Delete**.
- Turning backups off stops new backups. Crash safety (below) stays on, and existing backups can still be restored.

How to restore: [Common workflows → Restoring a backup](Common-workflows#restoring-a-backup).

### Crash safety (always on)

- **profile.data** changes are journaled. Before a change is written, the old contents go to a journal file next to profile.data (`profile.data.rbtm-journal`). If the app or computer stops mid-write, the next start puts the old contents back, and the status bar says an interrupted change was rolled back. Every written row is read back to check it.
- **inventory.data** is never edited in place. Finish (and the inventory maintenance actions) write a **new file** next to it (`inventory.data.rbtm-new`), check the record count, the sort order and that every change reads back, and only then swap it in. If any check fails, the old file is untouched.
- **Pending barcodes** (added in Add discs, not yet Finished) are stored in the app's data folder and survive a restart or crash. The session log records every change.

### External-change guard

The app remembers each file as it was when opened. If something else changes the file afterwards (another program, a copy from the kiosk), the app **refuses to write** and asks you to re-open it in Settings. Finish also refuses if inventory.data changed outside the app since the first barcode was queued.

### Kiosk safety checks

- Every date the app writes is checked against the kiosk's format; the kiosk skips a whole title over one bad value.
- The tables holding the kiosk's identity, tax and pricing (Store, Market, Banner, Vendor, Version) are never edited.
- New titles never get an ID that inventory.data still uses (otherwise old discs would rent as the new title).
