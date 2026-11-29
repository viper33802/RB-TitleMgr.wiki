# RB TitleManager

RB TitleManager is a desktop program for keeping a Redbox kiosk's list of movies and games, and the barcodes on its discs, up to date. It runs on Windows, macOS and Linux. It replaces the old PowerShell "Redbox TitleManager" and needs nothing else installed (no .NET, DLLs, Python or label script).

**Latest release:** [v0.1.0-alpha.1](https://git.lunatick.dedyn.io/Viper33802/RB-TitleMgr/releases/tag/v0.1.0-alpha.1). This is an early test version. Always work on **copies** of the kiosk's files, and keep the originals until you have checked the result on the kiosk.

![The Add discs screen](images/add-discs-search-dark.png)

## What you use it for

You copy two files off the kiosk onto a computer, sit down with a stack of discs, and for each disc:

1. Find the movie or game in the list, or add it if it's new (the app fills in the details from the internet: TMDB for movies, IGDB for games).
2. Give the disc a barcode.
3. Put a label for it on a sheet of round labels.

At the end you save the barcodes into the file, print the label sheet, stick the labels on, and copy both files back to the kiosk.

## The two kiosk files

The kiosk keeps everything in two files. The app changes both, so they always travel together.

| File | What's in it |
|---|---|
| `profile.data` | The catalog: every movie and game, its details and poster, and which ones are in the home-screen carousel |
| `inventory.data` | The barcode list: for each disc's barcode, which title it is, its status, and how often it was rented |

## How the app works (read this first)

A few ideas come up on every page of this wiki:

**Some changes are saved at once, barcodes wait.** Adding a new title, editing a title or changing the carousel is saved into `profile.data` straight away. Barcodes you give discs on the **Add discs** screen are *not* saved immediately: they wait in a list of **pending barcodes**. The top of the window shows how many are waiting, e.g. *"3 barcode(s) not saved yet - click Finish in Add discs"*; when everything is saved it says *"all changes saved"*.

**The Finish button saves the barcodes.** On the **Add discs** screen, at the bottom right, the **Session** box has a red **Finish** button. Clicking it writes all pending barcodes into `inventory.data` in one go. Until you click Finish, the barcodes are not in the file, and copying the files to the kiosk would leave them out. If you close the app before finishing, the pending barcodes are kept and offered again the next time.

**A session** is the work since you opened the files: the pending barcodes and a log of everything you changed, shown in the Session box.

**Count, then Apply.** The repair tools under **Tools → Maintenance** have two buttons. **Count** only looks and tells you how many records *would* change. **Apply** makes the change, after asking you to confirm.

**Backups happen automatically.** The app saves a copy of both files the first time you change something after starting the app, and again each time you click Finish. You can go back to any of them in **Settings → Backups**.

## Words used in this wiki

| Word | Meaning |
|---|---|
| **Title** | One catalog entry, e.g. *Dune (Blu-ray)*. Every title has a number, its **title ID**. |
| **Format** | DVD, Blu-ray or 4K UHD for movies; the console (PS4, Switch, ...) for games. Each format of a movie is its own title. |
| **Title group** | All formats of one movie together. The kiosk shows a group as one tile, under the group's name. |
| **Barcode** | The number on a disc's label. `inventory.data` links each barcode to a title. |
| **Barcode status** | *Known* means a normal disc. Redbox also used other statuses: *Thinned*, *Rebalancing* and *Redeployment* (Redbox's old orders to pull a disc), *Damaged*, *WrongTitle*, *Fraud*, *PR1*, *PR2*. |
| **Rental count** | How often a disc was rented. When a customer rents a title, the kiosk hands out the copy with the lowest count. |
| **Carousel** | The posters the kiosk's start screen cycles through while nobody is using it. |
| **Stock kiosk software** | The kiosk program as Redbox left it. Some newer formats (PS5, Xbox Series X\|S) need a modified kiosk program, which is planned but not available yet. |

## Step by step

1. Copy `profile.data` and `inventory.data` off the kiosk.
2. In the app, open **Settings → Data files**, select the copies, and click **Save & open**.
3. On **Add discs**, work through the stack one disc at a time.
4. Click **Finish** (bottom right of Add discs) to save the barcodes.
5. On **Labels**, click **Export PDF**, print it on the label sheets, and label the discs.
6. Copy **both** files back to the kiosk, then scan the discs into the kiosk.

Every step is explained in [Common workflows](Common-workflows).

## Pages

- [Installation](Installation): download, the first-start warnings, first-time setup
- [Common workflows](Common-workflows): adding discs, printing labels, editing titles, the carousel, removing titles, copying files back, restoring a backup
- [Maintenance](Maintenance): the repair tools under Tools → Maintenance, and when to use each one
- [Settings and data safety](Settings-and-data-safety): the settings, and how your files are protected
- [Troubleshooting](Troubleshooting): messages you might see and what to do

## What the app can't do

- It has no connection to the kiosk. Copying the files, scanning discs in and any clean-up on the kiosk itself are done by you, on the kiosk.
- It can't see which discs are actually inside the kiosk. A title only shows on the kiosk once its discs are scanned in.

Found a problem? Report it under [Issues](https://git.lunatick.dedyn.io/Viper33802/RB-TitleMgr/issues).
