# Common workflows

Step-by-step guides for the everyday jobs. New to the app? Read [How the app works](Home#how-the-app-works-read-this-first) first: it explains pending barcodes, the **Finish** button and backups. Words like *title group* or *barcode status* are explained in [Words used in this wiki](Home#words-used-in-this-wiki).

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

You run the app on a separate computer (the kiosk usually has no printer or internet), and it works on **copies** of the kiosk's two files.

1. On the kiosk, copy `profile.data` and `inventory.data` from its data folder to a USB stick or network share.
2. Put the copies on the computer running RB TitleManager. Keep an untouched set of the originals as well.
3. In the app: **Settings → Data files**, select the two copies, click **Save & open** (see [Installation](Installation#1-data-files)).
4. The bar at the very bottom of the window now shows how many tables and barcode records were loaded.
5. If a red **"inventory.data is out of order"** bar appears across the top, fix that first: [Maintenance → Sort inventory.data](Maintenance#sort-inventorydata).

Tips:
- Always take **both** files at the same time, and later put both back together. They belong together: the barcodes in `inventory.data` point to titles in `profile.data`.
- The app saves its changes into the copies you selected. It also keeps its own backups (see [Settings and data safety](Settings-and-data-safety)), but an untouched copy of the originals is the safest fallback.

---

## Adding discs

**Add discs** (the first tab) is the main screen. You handle one disc at a time. On the right you always see the label sheet and, below it, the **Session** box: a log of everything you changed since opening the files, and the **Finish** button that saves your barcodes.

### 1. Find the title

Type the title printed on the disc into the search box. Each row is one movie or game, with the formats it already has (DVD / Blu-ray / 4K UHD, or the console). Use ↑ ↓ and Enter, or click a row.

![Find a title](images/add-discs-search-dark.png)

### 2. Not listed? Create it from TMDB / IGDB

1. Below the list, click **Look up movie "..." on TMDB** or **Look up game on IGDB**. The search runs straight away.
2. Click the right match. The new-title form is filled in: title, date, rating, genres, runtime, cast, studio, box office, description and poster.
3. Check the form. For a movie, pick the **Format** of the disc in your hand. For a game, check the **Platform**.
4. Click **Create title and continue**. The new title is saved into `profile.data` right away, and you go on to step 3 with it.

| Matches | Pre-filled form |
|---|---|
| ![TMDB matches](images/add-discs-lookup-dark.png) | ![New title form](images/add-discs-new-title-dark.png) |

No match, or no internet? Click **fill it in by hand**.

Things the form checks:
- **Possible duplicate:** if a title with the same name and year already exists, the app asks before creating another one. For a movie, that usually means you should **add a format** to the existing movie instead (step 3 below).
- **Platform says "choose...":** the console IGDB reports isn't one of the formats your `profile.data` knows. Pick the right one from the list; the create button stays off until you do.
- **PS5 and Xbox Series X|S:** you can pick them, but the form warns that the kiosk program as Redbox left it **shows them as DVDs** (see [Troubleshooting](Troubleshooting#my-ps5-or-xbox-series-xs-game-shows-as-a-dvd-on-the-kiosk)).
- **VR games:** PlayStation VR games are listed under **PS4**, PlayStation VR2 games under **PS5**, because they are sold on the console's normal discs. Games only for PC VR headsets aren't listed: there are no discs for them.
- Every date is checked before saving, because the kiosk silently skips a whole title if one date is in the wrong form.

### 3. The disc: format and barcode

![Disc step](images/add-discs-disc-dark.png)

1. Under **This disc is**, click the disc's format.
   - A **dashed button with a +** (e.g. *4K UHD +*) means the movie doesn't have that format yet. Click it and confirm **Add ...** to add it. The app copies the movie's details into a new title for that format and saves it in `profile.data`.
   - The last format used stays selected for the next disc.
2. Check the **Barcode**. The app fills in the best choice:
   - **Reuse** (preferred): a barcode this title already has in `inventory.data` that is marked *Known* (a normal disc) and has the fewest rentals. Redbox's file has thousands of such numbers for popular titles. Open **Reuse one of this title's N barcode(s)** to pick a different one. Barcodes marked Damaged, WrongTitle, Fraud and so on are greyed out and can't be picked.
   - **New barcode**: the next unused number. A brand-new title always gets a new barcode.
   - You can also type a barcode yourself. The line under the box says what it is: *new barcode*, *this title's barcode*, or *belongs to (another title) ... adding it reassigns the barcode*.
3. Click **Add to sheet #N** (or press Enter). The label goes on the sheet at position N, and the search box clears for the next disc. To use a different position, click it on the sheet first.

What each choice does to `inventory.data` when you click **Finish**:

| You chose | The barcode list then has |
|---|---|
| New barcode | a new record: this title, status Known, 0 rentals |
| Reused barcode | the same record, set to this title, status **Known**, rentals **0**. This also clears old flags like Damaged or WrongTitle, which described the old disc. |
| Another title's barcode | after you confirm **Reassign**: the barcode moves to this title (as above) |

**The barcodes aren't saved yet.** They wait until you click **Finish**; the top of the window shows how many are waiting ("N barcode(s) not saved yet"). New titles and added formats, on the other hand, are already saved in `profile.data`.

Made a mistake? Click the label on the sheet (on Add discs) and click **Remove**. That also takes its barcode off the waiting list.

### 4. Finish

When the stack is done, save the barcodes:

1. On **Add discs**, bottom right, in the **Session** box, click the red **Finish** button and confirm.
2. The app first checks every waiting barcode against `inventory.data` once more. If the file has changed for one of them since you added its label, it lists it and lets you choose **Remove label** or **Reassign anyway** ([details](Troubleshooting#saving-the-barcodes-stops-with-a-list-of-barcodes-that-changed)).
3. It then writes all barcodes at once into a new copy of the file, checks that copy, and only then replaces the old file. If any check fails, `inventory.data` stays as it was and your barcodes keep waiting.
4. A green message says how many barcodes were saved and reminds you to copy both files back. The top of the window now says "all changes saved".

If Finish says inventory.data is out of order, see [Troubleshooting](Troubleshooting#saving-the-barcodes-fails-with-out-of-order).

**Closed the app before clicking Finish?** Nothing is lost: the waiting barcodes are kept. Next time, Add discs says "N barcode(s) from (date) were never saved". Click **Finish** to save them, or **discard** to drop them (labels on the sheet and titles you already added stay either way).

---

## Printing labels

Labels go on **SLS12** sheets: 20 round labels, 4 × 5. Positions are numbered left to right, top to bottom.

![Labels](images/labels-dark.png)

**Print the sheet:**
1. Open the **Labels** tab (or use **Export PDF** above the sheet in Add discs).
2. Click **Export PDF**. The PDF (`Barcodes_<date>-<time>.pdf`) is saved in the label export folder from Settings and opened.
3. Print it at **100 % / actual size** (no "fit to page").
4. Stick each label on the disc whose barcode it shows. The centre dot of each label is waste; the title code is printed there for tracking.
5. When the sheet is used up, click **Clear sheet**.

**Single labels and reprints:** the **New label** box on the Labels tab puts a label for any title and barcode on the sheet (search the title, type the barcode or click **Next free**, pick the format, **Add to sheet**). In **Titles**, *Make label* and *Reprint a label for one of them* do the same. **These labels only go on the sheet: they don't save any barcode into `inventory.data`.** To give a disc a barcode, use Add discs.

The preview on the left shows the selected position exactly as it will print. If the note under the barcode says **IN USE by title ...**, the barcode belongs to a different title in inventory.data and *Add to sheet* stays off (its tooltip says "Barcode belongs to another title").

### Adjust layout (printer alignment and colours)

On the **Labels** tab, click **Adjust layout...** (top right) to open the label settings:

![Label settings](images/labels-layout-dark.png)

| Section | What it does |
|---|---|
| Sheet | Margins, label size, spacing, and a whole-sheet nudge to line up with your printer |
| DataMatrix copies | Position of the four barcode symbols |
| **Security squares** | The four small squares on each label: X, Y, **Size** and **Fill** |
| Text | Position of the barcode digits and title code |
| Formats | Name and colour per format (DVD white, Blu-ray blue, 4K orange, Nintendo yellow, Xbox green, PlayStation dark blue) |
| Label colour per format | Which label colour each format (DVD, PS4, ...) gets |
| Barcodes | Where the *Next free* search starts (default 200000000) |

Security square **Fill** can be **Format colour**, **Black** or **None**. *None* (or Size 0) leaves that square off the label, for example to keep the barcode digits easier to read.

Click **Save** to keep the changes, **Reset to defaults** to go back to the original layout, or **Revert** to undo your changes since the last Save. Test with one sheet on plain paper held against an SLS12 sheet before printing a full stack.

---

## Editing a title

1. Open **Titles** and search for the title. Use *All / Movies / Games* to narrow the list.
2. Click the row. The panel on the right shows the poster, the details, one tab per format with its barcodes, and all stored fields.
3. Click **Edit**. You can change: title, sort name, group name, dates (released, sort date, street date, **do not rent**), rating, genres, runtime, cast, directors, studio, box office, flags (for sale, new for sale, CC), description and poster (**Replace image...**).
4. **Apply to every format of this title** is on by default (names keep their format suffix). Untick it to change only the selected format.
5. Click **Save**. The change is saved into `profile.data` right away.

![Titles](images/titles-dark.png)

Good to know:
- The **group name** is what the kiosk tile shows.
- A **Do not rent** date takes the title off rental from that date on. Clear it to make the title rentable again.
- **New for sale** keeps a title out of the carousel.
- A new poster gets a new file name automatically, because the kiosk never replaces a poster file it already has.

---

## Managing the carousel

The carousel is the row of posters the kiosk's start screen cycles through while nobody is using it. A movie is in it when it is tagged with the genre **Hit Movies** or **Top 20 Movies**; the app does that for you.

**One title:** in the Titles panel, next to *In the carousel / Not in the carousel*, click **Add** or **Remove**. This applies to every format of the title.

**The whole list:** open **Titles → Carousel**.

![Carousel](images/carousel-dark.png)

Hover the **ⓘ** next to "Carousel" for a short reminder of the rules below.

The list is in the kiosk's order:
1. Hit Movies first, then Top 20.
2. Within each: newest **sort date** first, then highest box office.
3. The kiosk shows the **first 11 that are in stock**. The rest are standby.
4. If fewer than 9 qualify, the kiosk hides the carousel.

Greyed rows are titles the kiosk would skip, with the reason (no poster, marked new for sale, do-not-rent date passed). Below the list are the New Releases titles the kiosk uses to top up.

Actions:
| Button | What it does |
|---|---|
| **Move to front** | Puts the movie first in its list (by setting its sort date to now) |
| **Remove** | Takes the movie out of the carousel, for every format (and resets its sort date to the release date) |
| **Add a movie...** (search box, top right) | Puts a movie into the carousel, at the front |

Carousel changes are saved to profile.data **right away**.

**Why doesn't my title show on the kiosk carousel?** The kiosk only shows titles it has **discs for in the machine**. That needs: the title's barcodes saved (Finish), both files copied to the kiosk, and the discs scanned in. The app can't see inside the kiosk, so its list shows what *can* show.

To empty the carousel completely, see [Maintenance → Clear the carousel](Maintenance#clear-the-carousel).

---

## Removing a format or a whole title

Use this for a title created by mistake, a duplicate, or a format you will never stock.

1. Open **Titles**, click the title, then click **Remove...** at the top of the panel on the right.
2. If the movie has more than one format, choose **only (format) (number)**, e.g. *only DVD 313302*, or **the whole title (N formats)**. A title with one format goes straight to the next step.
3. Read what the app is about to remove:
   - which titles;
   - whether the title group goes too;
   - posters that no other title uses (removed as well);
   - **how many barcodes in `inventory.data` still point to it**.
4. Click the red **Remove** to do it, or **Cancel remove** to stop.

![Remove a whole title](images/titles-remove-dark.png)

What happens to the discs: **`inventory.data` is not changed.** The barcodes of a removed title stay in the file, but those discs **no longer rent**. The removed title's number is never given to a new title, so the discs can't suddenly rent as something else. The [Integrity check](Maintenance#integrity-check) lists them as *orphaned barcodes*. To use such a disc for another title, add it in Add discs and reuse its barcode for the right title.

You can't remove a title while Add discs still has waiting barcodes for it: remove those labels, or click Finish first.

---

## Copying the files back to the kiosk

1. Make sure your barcodes are saved: the top of the window says **"all changes saved"**. If it says barcodes are not saved yet, click **Finish** on Add discs first. Optionally run the [Integrity check](Maintenance#integrity-check).
2. Copy **both** `profile.data` and `inventory.data` to the kiosk **together**. A new `profile.data` without the matching `inventory.data` (or the other way round) leaves barcodes pointing at wrong or missing titles.
3. Copy each file under a **temporary name** first, then **rename** it to the real name, replacing the old file. The kiosk checks for a new `profile.data` every 2 minutes and could otherwise read a half-copied file. (If your kiosk still runs Redbox's original data program, it ignores a replaced `profile.data`: copy the new file in under the name `profile.active` instead, and the kiosk swaps it in itself.)
4. Look in the kiosk's data folder for a leftover file named **`RapidStatus.active`**. It's an old Redbox file that **overrides `inventory.data`** for every barcode it lists. Removing it is done on the kiosk; the app can't do it.
5. Scan the new discs into the kiosk. New titles appear only once their discs are in the machine.

The kiosk shows the new catalog within about 2 minutes, the next time it is back on its start screen.

---

## Restoring a backup

With Backups on, the app saves a copy of both files the first time you change something after starting the app, and again every time you click Finish. To go back to one:

1. If Add discs has barcodes waiting, click **Finish** or **discard** first (waiting barcodes aren't part of a backup).
2. **Settings → Backups → Show backups.**
3. Find the backup by date and type (*Before changes*, *After finish*, *Manual*, *Before restore*).
4. Click **Restore** and confirm. Both files are replaced. The app backs up the current files first, so a restore can itself be undone.

Restore writes into the files selected in Settings. If you need the files somewhere else, restore them, then copy them.

More: [Settings and data safety](Settings-and-data-safety).
