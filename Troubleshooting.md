# Troubleshooting / FAQ

Contents:
- [Finish says inventory.data is out of order](#finish-says-inventorydata-is-out-of-order)
- [Finish lists barcodes that changed](#finish-lists-barcodes-that-changed)
- ["Barcode belongs to another title"](#barcode-belongs-to-another-title)
- ["Possible duplicate" when creating a title](#possible-duplicate-when-creating-a-title)
- [PS5 / Xbox Series X|S titles show as DVD](#ps5--xbox-series-xs-titles-show-as-dvd)
- [Where are my VR games?](#where-are-my-vr-games)
- [New titles don't show on the kiosk](#new-titles-dont-show-on-the-kiosk)
- [Carousel changes don't show on the kiosk](#carousel-changes-dont-show-on-the-kiosk)
- [The app refuses to write: "changed outside the app"](#the-app-refuses-to-write-changed-outside-the-app)
- [Maintenance: "barcode changes are pending"](#maintenance-barcode-changes-are-pending)
- [Reporting a problem](#reporting-a-problem)

---

## Finish says inventory.data is out of order

Message: *"inventory.data was not changed: inventory.data was already out of order before this change ..."* or *"inventory.data is out of order ..., so pending barcodes cannot be checked."*

Nothing was written and your pending barcodes are kept. To fix:
1. **Tools → Maintenance → Sort inventory.data**: **Count**, then **Apply**.
2. Go back to **Add discs** and click **Finish** again.

See [Maintenance → Sort inventory.data](Maintenance#sort-inventorydata).

## Finish lists barcodes that changed

Before writing, Finish re-checks each pending barcode. If inventory.data now has something else for a barcode than when its label was added (for example, you re-opened a newer copy of the file), Finish stops and lists it:
- **Remove label**: drop that disc from the session (relabel it later);
- **Reassign anyway**: Finish writes this label's title over what inventory.data has now.

Then click Finish again.

## "Barcode belongs to another title"

In Add discs, the line under the barcode says *"belongs to 300047 The Enforcer (1976) (Known, 3 rentals); adding it reassigns the barcode"*. The barcode you typed or picked is already used by another title in inventory.data.

- If the disc in your hand really is the new title (e.g. you are relabelling an old disc), click **Add to sheet** and confirm **Reassign**. At Finish the barcode moves to the new title with status Known and 0 rentals.
- If not, use **New barcode** instead.
- *"...title N, which has no catalog entry (left over from a removed title)"* means the old title no longer exists; reassigning is safe.

On the **Labels** tab, a barcode in use by another title shows *IN USE by title ...* and can't be added there: labels made on the Labels tab never change inventory.data, so use Add discs.

## "Possible duplicate" when creating a title

The app found a title with the same name and year in profile.data. Usually:
- **Movie in a new format** (you have the Blu-ray, the DVD exists): click **Cancel**, go back to search, open the existing title and click its dashed format button (e.g. *Blu-ray +*). That keeps both formats in one title group, which is what the kiosk expects.
- **A genuinely different title** with the same name and year: click **Create anyway**.

## PS5 / Xbox Series X|S titles show as DVD

The stock kiosk software only knows the product types up to Nintendo Switch. **PS5, Xbox Series X|S and 3D Blu-ray load as DVD movies** on it. That's why the new-title form warns when you pick them. The app still lets you create them (they already exist in Redbox's profile.data); proper support needs a modified kiosk (the planned RB-ModTool).

PS2, PSP, DS and PC games are never shown by the kiosk either.

## Where are my VR games?

VR games ship on the console's own discs, so the IGDB lookup lists **PlayStation VR** games as **PS4** and **PS VR2** games as **PS5**. Games that only exist on PC VR platforms (SteamVR etc.) aren't listed: there are no discs. A "VR required" badge on the kiosk isn't available yet.

## New titles don't show on the kiosk

A title only appears on the kiosk when **all** of these are true:
1. Its barcodes were written: **Finish** in Add discs (the header says "no pending changes").
2. **Both** files were copied to the kiosk ([how](Common-workflows#copying-the-files-back-to-the-kiosk)).
3. The **discs were scanned into the kiosk**. The kiosk only shows titles it has discs for. Adding a title to profile.data alone shows nothing.
4. No leftover **`RapidStatus.active`** in the kiosk's data folder (it overrides inventory.data).
5. For games: the platform is enabled in the kiosk's config.

Also give the kiosk about 2 minutes and an idle start screen to load the new profile.data. The app can't see what is in the machine, so it can't check points 3-5 for you.

## Carousel changes don't show on the kiosk

Carousel changes are saved to profile.data immediately, but the kiosk only shows carousel titles that are **in stock in the machine**: written barcodes (Finish), files copied, discs scanned in. If fewer than 9 titles qualify, the kiosk hides the carousel. See [Managing the carousel](Common-workflows#managing-the-carousel).

## The app refuses to write: "changed outside the app"

The file on disk is different from the one the app opened (another program changed it, or you copied a newer file over it). Open **Settings** and click **Save & open** to re-open the files, then try again. If Add discs has pending barcodes, Finish re-checks them against the new file.

## Maintenance: "barcode changes are pending"

*Clear stale thinning statuses* and *Reset rental counts* don't run while Add discs has unfinished barcodes. **Finish** (or discard) in Add discs, then run the action.

## Reporting a problem

Open an issue at [Issues](https://git.lunatick.dedyn.io/Viper33802/RB-TitleMgr/issues) with:
- the app version and your system (Windows / macOS / Linux);
- what you did and the exact message (a screenshot helps; hide API keys and personal paths);
- the session log lines from Add discs, if relevant.

Please don't attach your kiosk's data files.
