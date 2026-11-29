# Installation

## Download

Get the installer for your system from the [latest release](https://git.lunatick.dedyn.io/Viper33802/RB-TitleMgr/releases/tag/v0.1.0-alpha.1) (v0.1.0-alpha.1). The app reports version 0.1.0.

| System | File |
|---|---|
| Windows 10/11 (64-bit) | `RB-TitleMgr-v0.1.0-alpha.1-windows-x64-setup.exe` |
| macOS (Apple Silicon only) | `RB-TitleMgr-v0.1.0-alpha.1-macos-arm64.dmg`, or the zipped `.app` |
| Linux (Debian / Ubuntu) | `RB-TitleMgr-v0.1.0-alpha.1-linux-amd64.deb` |
| Linux (Fedora / openSUSE) | `RB-TitleMgr-v0.1.0-alpha.1-linux-x86_64.rpm` |
| Linux (any) | `RB-TitleMgr-v0.1.0-alpha.1-linux-x86_64.AppImage` |

Notes:
- **macOS:** Apple Silicon (M1 and later) only. There is no Intel Mac build.
- **Windows:** the installer is built on Linux and **has not yet been tested on a Windows PC**. Please report anything that goes wrong.
- The computer needs internet only for TMDB / IGDB lookups. Everything else works offline.

## First start: unsigned-app warnings

The app is not code-signed yet, so the system warns the first time you open it.

**Windows (SmartScreen):** when "Windows protected your PC" appears, click **More info**, then **Run anyway**.

**macOS (Gatekeeper):**
1. Open the `.dmg` and drag *RB TitleManager* to Applications.
2. In Applications, **right-click** (or Control-click) the app and choose **Open**.
3. Click **Open** in the dialog. After this, the app opens normally.

**Linux AppImage:** make the file executable first (`chmod +x RB-TitleMgr-*.AppImage`), then run it.

## First-run setup

Open **Settings** (last tab).

![Settings](images/settings.png)

### 1. Data files

1. Copy `profile.data` and `inventory.data` from the kiosk to this computer (see [Preparing](Common-workflows#preparing-copy-the-files-off-the-kiosk)). Keep the originals somewhere safe.
2. Next to **profile.data**, click **Browse...** and select the copy.
3. Do the same for **inventory.data**.
4. Next to **Label export folder**, pick a folder for the label PDFs.
5. Click **Save & open**. When both files are open, the bar at the very bottom of the window shows how many tables and barcode records were loaded.

The app saves its changes **directly into the files you select**, so always select copies, never the kiosk's own files.

### 2. Movie and game lookups (for new titles)

To look up new titles on the internet, the app needs free access keys from two services:

| Field | Where to get it |
|---|---|
| **TMDB bearer token** (movies) | Create an account at themoviedb.org → Settings → API → *API Read Access Token* |
| **IGDB client ID** and **client secret** (games) | IGDB uses Twitch accounts: register an application at dev.twitch.tv/console, then copy its Client ID and create a Client Secret |

Paste them into **Settings → Movie and game lookups** and click **Save & open**. Keep these keys private: don't post screenshots of this part of Settings.

Without the keys you can still give discs to titles that are already in the catalog, and type in new titles by hand.

### 3. Backups and appearance

- **Backups** are on by default. Leave them on. See [Settings and data safety](Settings-and-data-safety).
- **Appearance:** light, dark or match the system; text size 100-150 % (also Ctrl/Cmd with + − 0). The button at the top right switches light / dark.

Next: [Common workflows](Common-workflows).
