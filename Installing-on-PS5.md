There are two pieces to RommPS on the PS5:

- **The app** (`PPSA76677`), the thing you open from the home screen.
- **The background service** (`romm-sync.elf`), a payload that does the actual syncing and downloading. It keeps running while you play, and it serves the [Web UI](Web-UI) on port `8780`.

The app ships with the service, and deploys it for you the first time you open it. You only need to care about the payload yourself if you want to run without the app.

## Option 1: Homebrew store (recommended)

Scan the code for your store of choice, or search for RommPS in it.

| ProsperoStore | RecompStore |
| :---: | :---: |
| <img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/prospero-store-rommps.png" width="220" alt="ProsperoStore QR code"> | <img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/recomp-store-rommps.png" width="220" alt="RecompStore QR code"> |

Once it's installed, open **RommPS** and go through the [Setup Wizard](Setup-Wizard).

## Option 2: Manual install

1. Download `PPSA76677.zip` from the [latest release](https://github.com/s0liton/RommPS/releases/latest).
2. Unzip it and copy the `PPSA76677` folder to `/data/homebrew/` on the console (FTP works fine).
3. Open **RommPS**. It deploys the background service and sets it to start with your HEN.

## Option 3: Payload only, no app

For the folks who just want the service and will use the web UI:

1. Download `romm-sync.elf` from the [latest release](https://github.com/s0liton/RommPS/releases/latest).
2. Send it to the console's ELF loader on port 9021, with whatever tool you like. From a terminal:
   ```sh
   nc -w 1 <ps5-ip> 9021 < romm-sync.elf
   ```
3. Open `http://<ps5-ip>:8780` on your phone or computer and run setup there.

## Starting with the console

When RommPS opens, it copies the service into your HEN's autostart folder so it's already running by the time you start a game:

| Loader | Where it goes |
| --- | --- |
| etaHEN | `/data/etaHEN/payloads/romm-sync.elf`, with an `.auto_start` flag next to it |
| onionHEN | `/data/OnionHEN/payloads/` |
| pldmgr | Its existing copy under `/data/pldmgr/payloads/` is kept up to date |

Without one of those, the service starts whenever you open the app. Settings shows which case you're in under **Starts with the console**.

> [!TIP]
> RommPS never replaces a copy of the service with an older one, so having it installed through a store and manually at the same time won't cause a downgrade.

## Uninstalling

1. Delete `/data/homebrew/PPSA76677` (or remove it through your store).
2. Delete `romm-sync.elf` and its `.auto_start` file from your HEN's payload folder.
3. If you're done for good, delete `/data/romm-sync`. That folder holds your settings, pairing and local save backups, so think twice.

Next: [Setup Wizard](Setup-Wizard).
