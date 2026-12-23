RommPS on the PS5 can download PS4 and PS5 games from your RomM server and back up their saves. This works through the built-in **PS4 and PS5 games** profile. Turn it on in **Settings > Configure Emulators** if it isn't already.

> [!NOTE]
> This is PS5 only. The PS4 version of RommPS doesn't install console games.

> [!TIP]
> RomM also has direct FPKGi support. If you prefer FPKGi, add RomM as a library there. The PS4 and PS5 feed URLs are in the web UI under **Settings > RomM**.

## Formats

| What RomM has | What RommPS does |
| --- | --- |
| `.pkg` | Hands it to the console's installer, then deletes the `.pkg` once the install finishes. The game shows up on the home screen like any other. |
| exFAT / UFS images (`.exfat`, `.ffpkg`, `.ffpfs`, `.ffpfsc`) | Downloads the image and adds it to ShadowMountPlus's list. |
| Game folder (has `sce_sys/param.json` or `param.sfo`) | Downloads the folder and adds it to ShadowMountPlus's list. |

Games land in `/data/games/PS5` and `/data/games/PS4`.

Packages with several parts install in name order. A game that's already installed is refused, and you'll be asked to uninstall it first.

### ShadowMountPlus

Images and folders need ShadowMountPlus to show up on the home screen. RommPS adds them to `/data/shadowmount/manual.lst`. Without ShadowMountPlus installed, the download still finishes, but RommPS tells you *It needs ShadowMountPlus to show up*.

## Save backups

PS4 and PS5 game saves back up to RomM in their own slot.

- They go up **encrypted**, the way the console keeps them. That means they only load for the same console account. Unencrypted backups might come later.
- Saves only move while the game is **closed**.
- A save from RomM only comes down after the game has saved at least once on this console. Until then, RommPS tells you to *save once in* that game first.

Saves live in `/user/home/<user>/savedata_prospero/<title id>` for PS5 games and `/user/home/<user>/savedata/<title id>` for PS4 games.
