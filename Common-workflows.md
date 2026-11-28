# Common workflows

Step-by-step guides for the everyday jobs. Terms (title, format, title group, barcode status, carousel) are explained on [Home](Home#words-used-in-this-wiki).

Contents:
- [Preparing: copy the files off the kiosk](#preparing-copy-the-files-off-the-kiosk)
- [Adding discs](#adding-discs)
- [Printing labels](#printing-labels)
- [Editing a title](#editing-a-title)
- [Managing the carousel](#managing-the-carousel)
- [Removing a format or a whole title](#removing-a-format-or-a-whole-title)
- [Copying the files back to the kiosk](#copying-the-files-back-to-the-kiosk)
- [Restoring a backup](#restoring-a-backup)

---

## Preparing: copy the files off the kiosk

The app runs on a second computer (the kiosk may have no printer or internet) and works on **copies** of the kiosk's files.

1. On the kiosk, copy `profile.data` and `inventory.data` from its data folder to a USB stick or network share.
2. Put the copies on the computer running RB TitleManager. Keep an untouched set of the originals as well.
3. In the app: **Settings → Data files**, select the two copies, click **Save & open** (see [Installation](Installation#1-data-files)).
4. If a red **"inventory.data is out of order"** banner appears, fix that first: [Maintenance → Sort inventory.data](Maintenance#sort-inventorydata).

Tips:
- Always take **both** files from the same moment, and later put both back together. They belong together: inventory.data points to titles in profile.data.
- The app writes into the selected copies. It also keeps its own backups (see [Settings and data safety](Settings-and-data-safety)), but your own copy of the originals is the safest fallback.

---

## Adding discs

**Add discs** is the main screen. It handles one disc at a time. The label sheet and the session log are always on the right.

### 1. Find the title

Type the title printed on the disc. Each row is one title group with the formats it has (DVD / Blu-ray / 4K UHD, or the game platform). Use ↑ ↓ and Enter, or click a row.

![Find a title](images/add-discs-search.png)

### 2. Not listed? Create it from TMDB / IGDB

1. Below the list, click **Look up movie "..." on TMDB** or **Look up game on IGDB**. The search runs straight away.
2. Click the right match. The new-title form is filled in: title, date, rating, genres, runtime, cast, studio, box office, description and poster.
3. Check the form. For a movie, pick the **Format** of the disc in your hand. For a game, check the **Platform**.
4. Click **Create title and continue**. The title is written to profile.data right away.

| Matches | Pre-filled form |
|---|---|
| ![TMDB matches](images/add-discs-lookup.png) | ![New title form](images/add-discs-new-title.png) |

No match, or no internet? Click **fill it in by hand**.

Things the form checks:
- **Possible duplicate:** if a title with the same name and year exists, the app asks before creating another. For a movie that is usually a sign you should **add a format** to the existing title instead (next section).
- **Platform shows "choose...":** IGDB's platform has no matching product type in this profile.data. Pick the platform yourself; *Create* stays off until you do.
- **PS5 and Xbox Series X|S:** you can pick them, but the form warns that the **stock kiosk shows them as DVD** (see [Troubleshooting](Troubleshooting#ps5--xbox-series-xs-titles-show-as-dvd)).
- **VR games:** PlayStation VR games are listed as **PS4**, PS VR2 games as **PS5** (VR games ship on the console's discs). PC-only VR games are not listed: they have no discs.
- Every date the app writes is checked, because the kiosk silently skips a whole title over one bad value.

### 3. The disc: format and barcode

![Disc step](images/add-discs-disc.png)

1. Under **This disc is**, click the disc's format.
   - A **dashed button with a +** (e.g. *4K UHD +*) means the title has no entry in that format yet. Click it and confirm **Add ...** to add that format to the title group. It copies the title's details into a new catalog entry in profile.data.
   - The last format used stays selected for the next disc.
2. Check the **Barcode**. The app fills in the best choice:
   - **Reuse** (preferred): one of this title's existing barcodes with status **Known** and the fewest rentals. Open **Reuse one of this title's N barcode(s)** to pick another. Barcodes with other statuses (Damaged, WrongTitle, Fraud, ...) are shown greyed and can't be picked.
   - **New barcode**: the next free number. New titles always get a new barcode.
   - You can also type a barcode. The line under the box tells you what it is: *new barcode*, *this title's barcode*, or *belongs to (another title) ... adding it reassigns the barcode*.
3. Click **Add to sheet #N** (or press Enter). The label goes on the sheet at position N and the search box is empty again for the next disc. To use another position, click it on the sheet first.

What happens to a barcode:
| | At Finish, inventory.data gets |
|---|---|
| New barcode | a new record: this title, status Known, 0 rentals |
| Reused barcode | the same record, set to this title, status **Known**, rentals **0**. This also clears old flags like Damaged or WrongTitle, which described the old disc. |
| Another title's barcode | after you confirm **Reassign**, the record moves to this title (as above) |

Nothing is written to inventory.data yet: the barcodes wait in the **session** (the header shows "N barcode change(s) pending"). New titles and added formats, on the other hand, are already in profile.data.

Made a mistake? Click the label on the sheet in Add discs and **Remove** it; that also drops its pending barcode.

### 4. Finish

When the stack is done:

1. In the **Session** panel, click **Finish** and confirm.
2. Finish first re-checks every pending barcode against inventory.data. If one changed since its label was added, it lists it with **Remove label** or **Reassign anyway**.
3. It then writes all barcodes in one pass to a new file, checks it, and swaps it in. If any check fails, inventory.data is left untouched and your pending changes are kept.
4. The green message says how many barcodes were written and reminds you to copy both files back.

If Finish says inventory.data is out of order, see [Troubleshooting](Troubleshooting#finish-says-inventorydata-is-out-of-order).

**Unfinished session:** if the app was closed before Finish, the pending barcodes are kept. Next time, Add discs shows "Unfinished session from ...": **Finish** writes them, **discard** drops them (labels on the sheet and titles already added stay).

---

## Printing labels

Labels go on **SLS12** sheets: 20 round labels, 4 × 5. Positions are numbered left to right, top to bottom.

![Labels](images/labels.png)

**Print the sheet:**
1. Open the **Labels** tab (or use **Export PDF** above the sheet in Add discs).
2. Click **Export PDF**. The PDF (`Barcodes_<date>-<time>.pdf`) is saved in the label export folder from Settings and opened.
3. Print it at **100 % / actual size** (no "fit to page").
4. Stick each label on the disc whose barcode it shows. The centre dot of each label is waste; the title code is printed there for tracking.
5. When the sheet is used up, click **Clear sheet**.

**Single labels and reprints:** the **New label** panel on the Labels tab puts a label for any title and barcode on the sheet (search the title, enter the barcode or click **Next free**, pick the format, **Add to sheet**). From **Titles**, *Make label* and *Reprint a label for one of them* do the same. Note: labels made here only go on the sheet. **They don't write anything to inventory.data**; give discs their barcodes in Add discs.

The preview on the left shows the selected position exactly as it will print. If the note under the barcode says **IN USE by title ...**, the barcode belongs to a different title in inventory.data and *Add to sheet* stays off (its tooltip says "Barcode belongs to another title").

### Adjust layout (printer alignment and colours)

**Labels → Label settings → Adjust layout...** opens the label settings:

| Section | What it does |
|---|---|
| Sheet | Margins, label size, spacing, and a whole-sheet nudge to line up with your printer |
| DataMatrix copies | Position of the four barcode symbols |
| **Security squares** | The four small squares on each label: X, Y, **Size** and **Fill** |
| Text | Position of the barcode digits and title code |
| Formats | Name and colour per format (DVD white, Blu-ray blue, 4K orange, Nintendo yellow, Xbox green, PlayStation dark blue) |
| Product type → format | Which label colour each product type gets |
| Barcodes | Where the *Next free* search starts (default 200000000) |

Security square **Fill** can be **Format colour**, **Black** or **None**. *None* (or Size 0) leaves that square off the label.

Click **Save** to keep the changes, or **Reset to script defaults** to go back to the original layout. Test with one sheet on plain paper held against an SLS12 sheet before printing a full stack.

---

## Editing a title

1. Open **Titles** and search for the title. Use *All / Movies / Games* to narrow the list.
2. Click the row. The panel on the right shows the poster, details, a tab per format with its barcodes, and the raw fields.
3. Click **Edit**. You can change: title, sort name, group name, dates (released, sort date, street date, **do not rent**), rating, genres, runtime, cast, directors, studio, box office, flags (for sale, new for sale, CC), description and poster (**Replace image...**).
4. **Apply to every format of this title** is on by default (names keep their format suffix). Untick it to change only the selected format.
5. Click **Save**. The change is written to profile.data right away.

![Titles](images/titles.png)

Good to know:
- The **group name** is what the kiosk tile shows.
- A **Do not rent** date takes the title off rental from that date on. Clear it to make the title rentable again.
- **New for sale** keeps a title out of the carousel.
- A new poster gets a new file name automatically; the kiosk never overwrites a poster file it already has.

---

## Managing the carousel

The carousel is the row of posters the kiosk home screen cycles through while idle. Movies are in it when they have the genre **Hit Movies** (1020) or **Top 20 Movies** (1093).

**One title:** in the Titles panel, next to *In the carousel / Not in the carousel*, click **Add** or **Remove**. This applies to every format of the title.

**The whole list:** open **Titles → Carousel**.

![Carousel](images/carousel.png)

*(This screenshot is from an earlier build: the explanation above the list is now in the ⓘ tooltip next to "Carousel".)*

The list is in the kiosk's order:
1. Hit Movies first, then Top 20.
2. Within each: newest **sort date** first, then highest box office.
3. The kiosk shows the **first 11 that are in stock**. The rest are standby.
4. If fewer than 9 qualify, the kiosk hides the carousel.

Greyed rows are titles the kiosk would skip, with the reason (no poster, marked new for sale, do-not-rent date passed). Below the list are the New Releases titles the kiosk uses to top up.

Actions:
| Button | What it does |
|---|---|
| **Move to front** | Sets the sort date to now, which puts it first in its list |
| **Remove** | Removes Hit Movies / Top 20 from every format and puts the sort date back to the release date |
| **Add a movie...** (search box) | Adds Hit Movies to every format and sets the sort date to now |

Carousel changes are saved to profile.data **right away**.

**Why doesn't my title show on the kiosk carousel?** The kiosk only shows titles that are **in stock in the machine**. That needs: the title's barcodes written (Finish), inventory.data and profile.data copied to the kiosk, and the discs scanned in. The app can't see what is in the machine, so its list shows what *can* show.

To empty the carousel completely, see [Maintenance → Clear the carousel](Maintenance#clear-the-carousel).

---

## Removing a format or a whole title

Use this for a title that was created by mistake, a duplicate, or a format you will never stock.

1. **Titles** → click the title → **Remove...** (top of the panel).
2. If the title has more than one format, choose **only (format) (id)**, e.g. *only Blu-ray 7996*, or **the whole title (N formats)**. A title with one format goes straight to the preview.
3. Read the preview:
   - which catalog entries are removed;
   - whether the title group is deleted too;
   - posters that no other title uses (removed as well);
   - **how many barcodes in inventory.data still point to it**.
4. Click **Remove** to do it, or **Cancel remove**.

What happens to the barcodes: **inventory.data is not changed.** Barcodes of a removed title stay in the file but those discs **no longer rent**. Their title ID is never given to a new title, so they can't suddenly rent as something else. The [Integrity check](Maintenance#integrity-check) lists them as orphaned barcodes. To use such a disc for another title, add it in Add discs and reuse (reassign) its barcode.

Remove is blocked while Add discs has pending barcodes for that title: remove those labels or Finish first.

*No screenshot yet of the Remove... box; it appears as a red box at the top of the Titles panel.*

---

## Copying the files back to the kiosk

1. Make sure **Finish** has run (the header says "no pending changes"). Optionally run the [Integrity check](Maintenance#integrity-check).
2. Copy **both** `profile.data` and `inventory.data` to the kiosk **together**. A new profile.data without the matching inventory.data (or the other way round) leaves barcodes pointing at the wrong or missing titles.
3. Copy each file under a **temporary name** first, then **rename** it over the old file. With the community kiosk build, the kiosk re-reads profile.data every 120 seconds and could read a half-copied file. (With the stock kiosk build, copy the new profile.data in as `profile.active` instead; the kiosk swaps it in.)
4. Check the kiosk's data folder for a leftover **`RapidStatus.active`**. It is an old Redbox overlay that **overrides inventory.data** for every barcode it contains. Removing it is a manual step on the kiosk; the app can't do it.
5. Scan the new discs into the kiosk. New titles appear only once their discs are in the machine.

The kiosk picks up the new profile.data within about 2 minutes, at the next idle start screen.

---

## Restoring a backup

The app snapshots both files once per app session before the first change, and again at Finish (if Backups are on). To go back:

1. If Add discs has pending barcodes, Finish or discard them first (pending barcodes live in the session, not in the backup).
2. **Settings → Backups → Show backups.**
3. Find the backup by date and type (*Before changes*, *After finish*, *Manual*, *Before restore*).
4. Click **Restore** and confirm. Both files are replaced. The current files are backed up first, so a restore can itself be undone.

Restore writes into the files selected in Settings. If you need the files somewhere else, restore, then copy them.

More: [Settings and data safety](Settings-and-data-safety).
