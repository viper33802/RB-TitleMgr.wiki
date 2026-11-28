# Maintenance

**Tools → Maintenance** holds repair and clean-up actions for both files. Most people need only two of them: **Sort inventory.data** (when the red banner says so) and **Clear stale thinning statuses** (once, on a file from Redbox). Everything else is for specific situations.

![Tools > Maintenance](images/tools-maintenance.png)

*(Screenshot from an earlier build. The current version also has **Sort inventory.data** at the top of the inventory.data section, a shorter one-line summary under each action, and an **ⓘ** next to each action name. Hover the ⓘ to see what the action does, when to use it, and what it writes; the same text is on this page.)*

Contents:
- [Count vs Apply](#count-vs-apply)
- inventory.data: [Sort inventory.data](#sort-inventorydata) · [Clear stale thinning statuses](#clear-stale-thinning-statuses) · [Reset rental counts](#reset-rental-counts)
- profile.data: [Clear the carousel](#clear-the-carousel) · [Clear do-not-rent dates](#clear-do-not-rent-dates) · [Remove a field](#remove-a-field)
- [Integrity check](#integrity-check)
- [The "inventory.data is out of order" banner](#the-inventorydata-is-out-of-order-banner)

---

## Count vs Apply

Every action has two buttons:

| Button | What it does |
|---|---|
| **Count** | Read-only. Shows how many records *would* change, with a few examples: "Would change N ...: ... Nothing has been changed yet; Apply writes it." |
| **Apply** | Available after a Count that found something. Asks you to confirm ("Change N ...?"), then writes. The result line says what was changed. |

Always Count first and read the examples.

**Backups:** before the **first change of each app session**, both files are backed up (if Backups are on in Settings). If you already made a change in this session (added a title, edited, finished...), that earlier backup is the one you'd restore; no extra backup is taken before each action. To get a fresh restore point right before a big action, use **Settings → Backups → Back up now** first. Restore from Settings → Backups ([how](Common-workflows#restoring-a-backup)).

**Pending barcodes:** *Clear stale thinning statuses* and *Reset rental counts* refuse to run while Add discs has barcode changes pending. Finish (or discard) first. *Sort inventory.data* and the profile.data actions work with pending barcodes.

---

## inventory.data

### Sort inventory.data

**What it does:** moves out-of-place records back into barcode order. The kiosk and Finish find barcodes by searching a sorted list, so a record out of place hides barcodes and makes Finish refuse to write. Records are only moved, never changed.

**Use it when:**
- the red **"inventory.data is out of order"** banner shows at the top of the app;
- the [Integrity check](#integrity-check) says **OUT OF ORDER**;
- Finish says the file "was already out of order before this change".

**Don't bother when:** none of the above. Count will say "Nothing to change: inventory.data is already in order."

**What it writes:** a new inventory.data, checked, then swapped in for the old one. Pending Add discs barcodes are kept; Finish writes them afterwards.

**Backup:** session backup (see above).

### Clear stale thinning statuses

**What it does:** sets every barcode with status **Thinned**, **Rebalancing** or **Redeployment** to **Known**, across the whole file. These are Redbox's old thin orders; the kiosk's thin job could pull discs that still carry them. **Damaged, WrongTitle, Fraud, PR1 and PR2 are kept**: they mark bad discs and are cleared only when you reuse that barcode in Add discs.

**Use it when:**
- **once**, on the inventory.data that came from Redbox, before putting discs back in the kiosk.

**Running it again** is harmless: Count will find nothing left to change.

**Don't use it to** "clean up" Damaged or WrongTitle discs. It doesn't touch them, by design.

**What it writes:** inventory.data (all barcodes with those three statuses).

**Backup:** session backup. Blocked while barcodes are pending in Add discs.

*Unverified:* whether the kiosk picks up the new status for a disc already in the machine, or only when the disc is scanned in again. That happens on the kiosk side, which hasn't been examined.

### Reset rental counts

**What it does:** sets rental counts to 0 for the barcodes in the **scope**:

| Scope field | Example | Empty means |
|---|---|---|
| **Title ID** | `317031` (all barcodes of that title) | any title |
| **Barcode starts** | `2000000` (all barcodes starting with these digits) | any barcode |
| **Status** | `Known` | any status |

All filled fields must match. With everything empty, **every** barcode in the file is reset.

Rental counts only decide which copy of a title the kiosk vends first (lowest count first). They are also the only wear indicator for original Redbox discs.

**Use it (rarely) when:**
- you replaced a worn disc but kept its barcode → scope: that barcode (type the full barcode in *Barcode starts*);
- you relabelled a batch of fresh discs with a barcode range you know → scope: that prefix.

**Don't use it** on the whole file "to start fresh": you lose the wear history for every original disc. Note: reusing a barcode in Add discs already resets that barcode's count to 0, so you don't need this action for that.

**What it writes:** inventory.data (rental counts within the scope).

**Backup:** session backup. Blocked while barcodes are pending in Add discs.

---

## profile.data

### Clear the carousel

**What it does:** removes the genres **Hit Movies** (1020) and **Top 20 Movies** (1093) from every title, and sets each of those titles' sort date back to its release date. Afterwards nothing is in the carousel.

**Use it when:**
- you want to rebuild the carousel from scratch, then pick titles in **Titles → Carousel** ([how](Common-workflows#managing-the-carousel)).

**Don't use it** to take out one title. Use **Remove** in Titles → Carousel (or in the title's panel) instead.

Note: if fewer than 9 titles qualify, the kiosk hides the carousel. Add new ones soon after clearing.

**What it writes:** profile.data (one journaled change).

**Backup:** session backup.

### Clear do-not-rent dates

**What it does:** removes the **do-not-rent date** from every title. The kiosk does not rent a title on or after that date.

**Use it when:**
- titles you still stock show as not rentable on the kiosk because Redbox had retired them.

**Alternatives:** to change one title only, use **Titles → Edit → Do not rent** ([how](Common-workflows#editing-a-title)). If Count finds 0 titles, your file has no such dates and there is nothing to do.

**What it writes:** profile.data.

**Backup:** session backup.

### Remove a field

**Advanced.** **What it does:** removes one field from every record of the chosen table.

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

**What it writes:** profile.data.

**Backup:** session backup. To undo, restore a backup.

---

## Integrity check

**What it does (read-only):** checks both files and reports:
- every profile.data page re-encodes identically (the file structure is intact);
- every table reads completely;
- every title passes the kiosk's parse rules (a title that fails would be silently skipped by the kiosk);
- inventory.data is in barcode order;
- duplicate barcodes and orphaned barcodes (for information).

**Use it:**
- before copying the files back to the kiosk;
- after a crash or power loss;
- whenever something looks wrong.

**What it writes:** nothing.

Click **Run**. It takes a little while on a full-size file.

### Reading the result

The first line is green "**No problems found.**" or red "**N problem(s)**", followed by the number of profile.data pages checked, the number of inventory.data records, and **in order** or **OUT OF ORDER**.

| Line | Meaning | What to do |
|---|---|---|
| **OUT OF ORDER** / "inventory.data is out of order at record N" | Some barcodes are out of place | [Sort inventory.data](#sort-inventorydata) |
| "ProductCatalog (id): the kiosk would skip this title (...)" | That title has a value the kiosk can't read; the reason is in brackets (up to 50 are listed) | Fix it via Titles → Edit, or report it |
| "(table): N rows read, N unreadable, header says N" or "pages do not re-encode identically" | profile.data is damaged | Don't copy it to the kiosk. Restore a backup and report it |
| "N duplicate barcode(s) from Redbox's export (harmless)" | The same barcode appears twice in Redbox's own file (a stock Redbox file has a couple of dozen) | Nothing. Shown for information |
| "N barcode(s) point to N title id(s) that profile.data has no entry for (left over from removed titles)" | **Orphaned barcodes**: their title no longer exists, so the kiosk can't rent them. New titles never reuse these IDs. | Usually nothing. To use such a disc again, add it in Add discs and reuse its barcode for the right title |

---

## The "inventory.data is out of order" banner

When inventory.data is opened, the app checks its sort order. If records are out of place, a red banner shows across the top:

> inventory.data is out of order: N record(s) out of place (e.g. barcode ...). Barcode lookups are unreliable and adding discs is blocked until it is sorted.

While it shows, the app **blocks**:
- giving barcodes to discs in Add discs (barcode checks say "can't check: inventory.data is out of order");
- **Next free** barcodes;
- **Finish**, and resolving Finish conflicts.

Why: on an unsorted file a lookup can miss a barcode that is really there, so the app could hand out a barcode that is already in use.

**Fix:** click the button in the banner (**Tools → Maintenance → Sort inventory.data**), then **Count** and **Apply** on *Sort inventory.data*. Pending barcodes are kept. What makes a file unsorted in the first place is not known yet (the old TitleManager or a manual edit are suspects, unconfirmed); if you see the banner, an issue report with how the file was last edited helps.

*No screenshot of the banner: the sample files used for screenshots are in order.*
