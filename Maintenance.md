# Maintenance

**Tools → Maintenance** (fourth tab, then *Maintenance*) has repair and clean-up tools for the two kiosk files. Most people need only two of them:
- **Sort inventory.data**, when a red bar at the top of the app says the file is out of order;
- **Clear stale thinning statuses**, once, on a file that came from Redbox.

The others are for specific situations, described below.

![Tools > Maintenance](images/tools-maintenance-dark.png)

Each tool has a one-line summary under its name. Hover the **ⓘ** next to the name for what it does, when to use it, and what it changes; the same information is on this page.

Contents:
- [Count vs Apply](#count-vs-apply)
- inventory.data: [Sort inventory.data](#sort-inventorydata) · [Clear stale thinning statuses](#clear-stale-thinning-statuses) · [Reset rental counts](#reset-rental-counts)
- profile.data: [Clear the carousel](#clear-the-carousel) · [Clear do-not-rent dates](#clear-do-not-rent-dates) · [Remove a field](#remove-a-field)
- [Integrity check](#integrity-check)
- [The red "inventory.data is out of order" bar](#the-red-inventorydata-is-out-of-order-bar)

---

## Count vs Apply

Every tool has two buttons:

| Button | What it does |
|---|---|
| **Count** | Only looks. Shows how many records *would* change, with a few examples. Nothing is changed. |
| **Apply** | Can be clicked after a Count that found something. Asks you to confirm, then makes the change and says what it changed. |

Always click Count first and read the examples.

**Backups:** the app backs up both files the first time you change something after starting the app (if Backups are on in Settings). It does **not** make a new backup before each tool. So if you already changed something since starting the app (added a title, clicked Finish, ...), the backup you could go back to is from before that. For a fresh restore point right before a big change, click **Settings → Backups → Back up now** first. How to go back: [Restoring a backup](Common-workflows#restoring-a-backup).

**Waiting barcodes:** *Clear stale thinning statuses* and *Reset rental counts* won't run while Add discs has barcodes that haven't been saved yet. Click **Finish** (or **discard**) on Add discs first. *Sort inventory.data* and the profile.data tools work either way.

---

## inventory.data

### Sort inventory.data

**What it does:** puts the barcode list back into number order. The kiosk and the app look barcodes up assuming the list is in order, so a single record out of place can hide barcodes, and Finish refuses to save. Records are only moved, never changed.

**Use it when:**
- the red **"inventory.data is out of order"** bar shows at the top of the app;
- the [Integrity check](#integrity-check) says **OUT OF ORDER**;
- clicking **Finish** on Add discs says the file "was already out of order before this change".

**Don't bother when:** none of the above. Count will say "Nothing to change: inventory.data is already in order."

**What it changes:** `inventory.data`. The app writes a sorted copy, checks it, then replaces the old file. Barcodes waiting on Add discs are kept; Finish saves them afterwards.

**Backup:** see [Backups](#count-vs-apply) above.

### Clear stale thinning statuses

**What it does:** changes every barcode marked **Thinned**, **Rebalancing** or **Redeployment** to **Known** (a normal disc). Those three were Redbox's orders to pull discs out of a kiosk. They are out of date now, but the kiosk could still act on them and pull discs you just put in. Discs marked **Damaged, WrongTitle, Fraud, PR1 or PR2 are left alone**: those marks protect against renting a bad disc, and are only cleared when you reuse that barcode in Add discs.

**Use it when:**
- **once**, on the inventory.data that came from Redbox, before putting discs back in the kiosk.

**Running it again** is harmless: Count will find nothing left to change.

**Don't use it to** "clean up" Damaged or WrongTitle discs. It doesn't touch them, by design.

**What it changes:** `inventory.data` (every barcode with one of those three marks). The app writes a new copy, checks it, then replaces the old file.

**Backup:** see [Backups](#count-vs-apply) above. Won't run while Add discs has unsaved barcodes.

*Not yet known:* whether the kiosk notices the new status for a disc that is already inside it, or only when the disc is scanned in again.

### Reset rental counts

**What it does:** sets rental counts to 0 for the barcodes in the **scope**:

| Scope field | Example | Empty means |
|---|---|---|
| **Title ID** | `317031` (all barcodes of that title) | any title |
| **Barcode starts** | `2000000` (all barcodes starting with these digits) | any barcode |
| **Status** | `Known` | any status |

All filled fields must match. With everything empty, **every** barcode in the file is reset.

Rental counts only decide which copy of a title the kiosk hands out first (the one with the lowest count). They are also the only sign of how worn an original Redbox disc is.

**Use it (rarely) when:**
- you replaced a worn disc but kept its barcode → scope: that barcode (type the full barcode in *Barcode starts*);
- you relabelled a batch of fresh discs with a barcode range you know → scope: that prefix.

**Don't use it** on the whole file "to start fresh": you lose the wear history for every original disc. Note: reusing a barcode in Add discs already resets that barcode's count to 0, so you don't need this action for that.

**What it changes:** `inventory.data` (rental counts within the scope). The app writes a new copy, checks it, then replaces the old file.

**Backup:** see [Backups](#count-vs-apply) above. Won't run while Add discs has unsaved barcodes.

---

## profile.data

### Clear the carousel

**What it does:** takes every movie out of the carousel (it removes the genres **Hit Movies** and **Top 20 Movies** from every title and resets their sort dates to the release dates).

**Use it when:**
- you want to rebuild the carousel from scratch, then pick titles in **Titles → Carousel** ([how](Common-workflows#managing-the-carousel)).

**Don't use it** to take out one title. Use **Remove** in Titles → Carousel (or in the title's panel) instead.

Note: if fewer than 9 titles qualify, the kiosk hides the carousel. Add new ones soon after clearing.

**What it changes:** `profile.data`, saved in one crash-safe step.

**Backup:** see [Backups](#count-vs-apply) above.

### Clear do-not-rent dates

**What it does:** removes the **do-not-rent date** from every title. Redbox set this date to retire titles: from that date on, the kiosk won't rent the title.

**Use it when:**
- titles you still stock show as not rentable on the kiosk because Redbox had retired them.

**Alternatives:** to change one title only, use **Titles → Edit → Do not rent** ([how](Common-workflows#editing-a-title)). If Count finds 0 titles, your file has no such dates and there is nothing to do.

**What it changes:** `profile.data`.

**Backup:** see [Backups](#count-vs-apply) above.

### Remove a field

**Advanced.** **What it does:** deletes one stored value (a *field*, e.g. `sellthru_price`) from every entry of the chosen table. *ProductCatalog* is the table of titles.

Protected, so it can't be used on:
- the tables **Store, Market, Banner, Vendor, Version** (kiosk identity, tax and pricing): they aren't offered;
- fields the kiosk needs: anything ending in `_id`, `long_name`, `sort_name`, `product_id_list`.

**Use it only when:**
- troubleshooting a field the kiosk mishandles, e.g. a stale value Redbox left in every title.

**How:**
1. Pick the **Table** (usually ProductCatalog = titles).
2. Type the **Field** name exactly as it appears in the raw fields (Titles panel, or Tools → Tables), e.g. `sellthru_price`.
3. **Count**, and check the number and the example keys.
4. Apply only if that's what you expect.

**What it changes:** `profile.data`.

**Backup:** see [Backups](#count-vs-apply) above. To undo, restore a backup.

---

## Integrity check

**What it does (only looks, changes nothing):** checks both files and reports:
- whether `profile.data` is intact (every part of the file can be read and written back exactly);
- whether every table can be read completely;
- whether every title can be read by the kiosk (a title the kiosk can't read is silently skipped);
- whether `inventory.data` is in barcode order;
- duplicate barcodes and *orphaned* barcodes (barcodes whose title no longer exists), for information.

**Use it:**
- before copying the files back to the kiosk;
- after a crash or power loss;
- whenever something looks wrong.

**What it changes:** nothing.

It's at the bottom of the Maintenance page, under **Checks**. Click **Run**; it takes a little while on a full-size file.

### Reading the result

The first line is green "**No problems found.**" or red "**N problem(s)**", followed by how much was checked and whether `inventory.data` is **in order** or **OUT OF ORDER**.

| Line | Meaning | What to do |
|---|---|---|
| **OUT OF ORDER** / "inventory.data is out of order at record N" | Some barcodes are out of place | [Sort inventory.data](#sort-inventorydata) |
| "ProductCatalog (id): the kiosk would skip this title (...)" | That title has a value the kiosk can't read; the reason is in brackets (up to 50 are listed) | Fix it via Titles → Edit, or report it |
| "(table): N rows read, N unreadable, header says N" or "pages do not re-encode identically" | profile.data is damaged | Don't copy it to the kiosk. Restore a backup and report it |
| "N duplicate barcode(s) from Redbox's export (harmless)" | The same barcode appears twice in Redbox's own file (a stock Redbox file has a couple of dozen) | Nothing. Shown for information |
| "N barcode(s) point to N title id(s) that profile.data has no entry for (left over from removed titles)" | **Orphaned barcodes**: their title no longer exists, so the kiosk can't rent them. New titles never reuse these IDs. | Usually nothing. To use such a disc again, add it in Add discs and reuse its barcode for the right title |

---

## The red "inventory.data is out of order" bar

When `inventory.data` is opened, the app checks that the barcode list is in number order. If it isn't, a red bar appears across the top of the window:

> inventory.data is out of order: N record(s) out of place (e.g. barcode ...). Barcode lookups are unreliable and adding discs is blocked until it is sorted.

While it shows, the app **won't**:
- give barcodes to discs on Add discs (the barcode box says "can't check: inventory.data is out of order");
- suggest **Next free** barcodes;
- save barcodes with **Finish**.

Why: in a list that isn't in order, a lookup can miss a barcode that is really there, so the app could hand out a barcode that is already in use.

**Fix:** click the button in the red bar (it opens Tools → Maintenance), then **Count** and **Apply** next to *Sort inventory.data*. Barcodes waiting on Add discs are kept. What makes a file go out of order in the first place isn't known yet; if you see the red bar, a report saying how the file was last edited (e.g. with the old TitleManager) helps.
