# Troubleshooting

Messages you might see, and what to do. If a word is new to you (Finish, pending barcodes, Count/Apply), see [How the app works](Home#how-the-app-works-read-this-first) first.

- [Saving the barcodes fails with "out of order"](#saving-the-barcodes-fails-with-out-of-order)
- [Saving the barcodes stops with a list of barcodes that "changed"](#saving-the-barcodes-stops-with-a-list-of-barcodes-that-changed)
- [The barcode box says "belongs to" another title](#the-barcode-box-says-belongs-to-another-title)
- [Creating a title asks "Possible duplicate"](#creating-a-title-asks-possible-duplicate)
- [My PS5 or Xbox Series X|S game shows as a DVD on the kiosk](#my-ps5-or-xbox-series-xs-game-shows-as-a-dvd-on-the-kiosk)
- [I can't find a VR game when looking it up](#i-cant-find-a-vr-game-when-looking-it-up)
- [New titles don't show up on the kiosk](#new-titles-dont-show-up-on-the-kiosk)
- [Carousel changes don't show up on the kiosk](#carousel-changes-dont-show-up-on-the-kiosk)
- [The app won't save: a file was "changed by another program"](#the-app-wont-save-a-file-was-changed-by-another-program)
- [A Maintenance tool says Add discs has barcodes "not saved yet"](#a-maintenance-tool-says-add-discs-has-barcodes-not-saved-yet)
- [Reporting a problem](#reporting-a-problem)

---

## Saving the barcodes fails with "out of order"

**Where:** you clicked **Finish** (Add discs screen, Session box, bottom right) to save your barcodes, and a red message says *"inventory.data was not changed: inventory.data was already out of order ..."* or *"... so pending barcodes cannot be checked"*.

**What it means:** the barcode list in `inventory.data` is supposed to be in number order. Yours isn't, so the app can't look barcodes up reliably and refused to save. Nothing was written, and your barcodes are still waiting.

**What to do:**
1. Open **Tools → Maintenance**.
2. Next to **Sort inventory.data**, click **Count**, then **Apply** and confirm.
3. Go back to **Add discs** and click **Finish** again.

More: [Maintenance → Sort inventory.data](Maintenance#sort-inventorydata).

## Saving the barcodes stops with a list of barcodes that "changed"

**Where:** you clicked **Finish**, and instead of saving, the app lists one or more barcodes and says what `inventory.data` has for them now.

**What it means:** before saving, the app checks every waiting barcode against the file once more. Since you gave that disc its barcode, the file now says something different for it, for example because you opened a newer copy of the file in the meantime.

**What to do,** for each listed barcode:
- **Remove label:** take that disc off the sheet and out of the waiting list. You can give it a barcode again afterwards.
- **Reassign anyway:** keep your choice; saving will overwrite what the file has for that barcode.

Then click **Finish** again.

## The barcode box says "belongs to" another title

**Where:** on **Add discs**, under the **Barcode** box, it says e.g. *"belongs to 300047 The Enforcer (1976) (Known, 3 rentals); adding it reassigns the barcode"*.

**What it means:** the barcode you typed or picked is already used by a different title in `inventory.data`.

**What to do:**
- If you are deliberately relabelling an old disc as this title, click **Add to sheet** and confirm **Reassign**. When you click Finish, the barcode moves to this title, with status Known and 0 rentals.
- Otherwise, click **New barcode** to get an unused number.
- If it says *"title N, which has no catalog entry (left over from a removed title)"*, the old title no longer exists, so reassigning is safe.

On the **Labels** tab such a barcode shows *IN USE by title ...* and can't be added there. Labels made on the Labels tab never change `inventory.data`; use **Add discs** to give a disc a barcode.

## Creating a title asks "Possible duplicate"

**Where:** you clicked **Create title and continue**, and the app lists existing titles with the same name and year.

**What to do:**
- **You have a movie in another format** (e.g. the Blu-ray of a movie whose DVD is already there): click **Cancel**. Search for the movie again, open it, and click its dashed format button (e.g. *Blu-ray +*). That adds the format to the existing movie, which is how the kiosk expects it.
- **It really is a different title** that happens to share name and year: click **Create anyway**.

## My PS5 or Xbox Series X|S game shows as a DVD on the kiosk

The kiosk program as Redbox left it doesn't know these newer consoles. It shows **PS5, Xbox Series X|S and 3D Blu-ray** titles as DVD movies. That's why the new-title form warns you when you pick one. You can still create them, so they are ready when a modified kiosk program supports them (planned, not available yet).

The kiosk also never shows PS2, PSP, DS or PC games.

## I can't find a VR game when looking it up

VR games are sold on the console's normal discs, so the game lookup lists **PlayStation VR** games under **PS4** and **PlayStation VR2** games under **PS5**. Look for them there.

Games that only exist for PC VR headsets (SteamVR and similar) aren't listed: there are no discs for them. A "VR headset required" badge on the kiosk isn't available yet.

## New titles don't show up on the kiosk

A title appears on the kiosk only when **all** of these are true:
1. Its barcodes were saved: you clicked **Finish** on Add discs, and the top of the window says *"all changes saved"*.
2. **Both** files were copied to the kiosk ([how](Common-workflows#copying-the-files-back-to-the-kiosk)).
3. **The discs were scanned into the kiosk.** The kiosk only shows titles it has discs for. A title in the catalog with no discs in the machine stays hidden.
4. There is no leftover file named **`RapidStatus.active`** in the kiosk's data folder. It's an old Redbox file that overrides `inventory.data`.
5. For games: the console is switched on in the kiosk's settings.

After copying, give the kiosk about 2 minutes and let it return to its start screen. The app can't see inside the kiosk, so it can't check points 3 to 5 for you.

## Carousel changes don't show up on the kiosk

Carousel changes are saved to `profile.data` at once. But the kiosk only puts a title in the carousel if it has discs for it in the machine: barcodes saved with **Finish**, both files copied, discs scanned in. If fewer than 9 titles qualify, the kiosk hides the carousel. See [Managing the carousel](Common-workflows#managing-the-carousel).

## The app won't save: a file was "changed by another program"

**What it means:** the file on disk is no longer the one the app opened, for example because you copied a newer file over it, or another program changed it. The app refuses to save so it doesn't overwrite those changes.

**What to do:** open **Settings** and click **Save & open** to open the files again, then repeat what you were doing. Waiting barcodes are kept; when you click Finish they are checked against the newly opened file.

## A Maintenance tool says Add discs has barcodes "not saved yet"

**Where:** you clicked **Apply** on *Clear stale thinning statuses* or *Reset rental counts* (Tools → Maintenance).

**What it means:** Add discs has barcodes that haven't been saved yet. These two tools rewrite the barcode file, so they wait until those barcodes are saved or dropped.

**What to do:** go to **Add discs** and click **Finish** (or **discard** to drop the waiting barcodes), then run the tool again.

## Reporting a problem

Open an issue under [Issues](https://git.lunatick.dedyn.io/Viper33802/RB-TitleMgr/issues) and include:
- the app version and your system (Windows, macOS or Linux);
- what you did, and the exact message (a screenshot helps, but hide API keys and personal folder names);
- the lines from the Session log on Add discs, if they're relevant.

Please don't attach your kiosk's data files.
