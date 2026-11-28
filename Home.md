# RB TitleManager

RB TitleManager keeps a Redbox kiosk's title catalog and disc barcodes up to date. It runs on Windows, macOS and Linux, and replaces the old PowerShell "Redbox TitleManager" (no .NET, DLLs, Python or label script needed).

**Latest release:** [v0.1.0-alpha.1](https://git.lunatick.dedyn.io/Viper33802/RB-TitleMgr/releases/tag/v0.1.0-alpha.1) (alpha, for testers). Always work on **copies** of the kiosk files and keep the originals until you have checked the result on the kiosk.

![Add discs](images/add-discs-search.png)

## What it does

You take copies of the kiosk's two data files and a stack of discs to a second computer. For each disc you:

1. Find its title, or create the title from **TMDB** (movies) or **IGDB** (games).
2. Give the disc a barcode: reuse one of the title's barcodes, or take a new one.
3. Place its label on a 20-up round-label sheet (SLS12).

Then you press **Finish** to write the barcodes, print the label sheet, and copy **both** files back to the kiosk.

## The two kiosk files

| File | What it is | What the app changes |
|---|---|---|
| `profile.data` | The kiosk's catalog database (VistaDB 3.5) | Titles, title groups, posters, carousel |
| `inventory.data` | Barcode list: barcode → title, status, rental count | New and reused barcodes (at Finish), maintenance actions |

## Words used in this wiki

| Term | Meaning |
|---|---|
| **Title** | One catalog entry, e.g. *Dune (Blu-ray)*. Each has a number (the title ID). |
| **Format** | DVD, Blu-ray or 4K UHD for movies; the platform (PS4, Switch, ...) for games. Each format is its own title. |
| **Title group** | All formats of one movie, shown on the kiosk as one tile. The group name is what customers see. |
| **Barcode** | The number on a disc's label. inventory.data maps it to a title. |
| **Barcode status** | Known (normal), or a Redbox flag: Thinned, Rebalancing, Redeployment, Damaged, WrongTitle, Fraud, PR1, PR2. |
| **Rental count** | How often a disc was rented. The kiosk vends the copy with the lowest count first. |
| **Carousel** | The posters the kiosk home screen cycles through while idle. |

## The basic loop

1. Copy `profile.data` and `inventory.data` off the kiosk.
2. In the app: **Settings → Data files**, select the copies, **Save & open**.
3. **Add discs**: work through the stack, one disc at a time.
4. **Finish** (in Add discs) writes the barcodes to inventory.data.
5. **Labels → Export PDF**, print on SLS12 sheets, label the discs.
6. Copy **both** files back to the kiosk together, then scan the discs in.

Details: [Common workflows](Common-workflows).

## Pages

- [Installation](Installation): downloads, first-start warnings, first-run setup
- [Common workflows](Common-workflows): adding discs, printing labels, editing titles, the carousel, removing titles, copying files back, restoring a backup
- [Maintenance](Maintenance): every Tools → Maintenance action, when to use it, and the integrity check
- [Settings and data safety](Settings-and-data-safety): settings, backups, crash safety
- [Troubleshooting](Troubleshooting): common messages and questions

## Things the app can't do

- It has no access to the kiosk. Copying files, scanning discs in and removing a leftover `RapidStatus.active` are done on the kiosk.
- It can't see which discs are actually in the kiosk. A title only shows on the kiosk once its discs are scanned in.

Report problems at [Issues](https://git.lunatick.dedyn.io/Viper33802/RB-TitleMgr/issues).
