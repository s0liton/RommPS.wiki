Save sync is the whole reason I built this app. RommPS watches your emulators' save folders, uploads changes to RomM as they happen, and brings down saves you made on your other devices. It sticks to RomM's own sync API, so it works alongside the other RomM clients without stepping on them.

Don't want any of it? Turn off **Settings > Save sync** and RomM is just for games.

## When it syncs

Pick one in **Settings > When to sync**:

| Option | What happens |
| --- | --- |
| **Automatically** (default) | Syncs while you play, when a game starts or closes, and every 15 minutes. |
| **When a game starts or closes** | Only around play sessions. |
| **Only when I ask** | Nothing happens until you press **Sync now** on Home. |
| **Custom** | Set in the [Web UI](Web-UI) only. Mix and match the triggers below. |

The custom triggers:

- **Sync every N minutes.** 0 turns periodic syncing off.
- **Upload saves as soon as they change.** The file watcher. A change has to settle for a couple of seconds before it goes up, and while a game runs, uploads happen at most every 5 minutes.
- **Sync when a game closes.** Runs a few seconds after you quit.
- **Download new saves when a game starts.**

A few things happen no matter what you pick:

- A game's saves come down as soon as the game finishes downloading, so it's ready to play.
- [Play](Playing-Games) pulls the latest saves before it starts the game.
- If a sync fails, it retries up to 3 times, starting a minute later.

### While a game is running

While a game is running, RommPS only **uploads**, so anything new from RomM waits until you close the game (you really don't want a save swapped out from under a running emulator). When a save is waiting like that, you'll see *Its newer save comes down once X is closed*.

## How it decides what goes where

For every save, RommPS asks RomM to compare its copy with the device's, and then one of these happens:

- **Only changed here:** it uploads.
- **Only changed on RomM:** it downloads, after taking a local backup of the file it's replacing.
- **Changed in both places:** that's a [conflict](#conflicts).

RommPS never overwrites local changes it hasn't uploaded yet. If a download would do that, it becomes a conflict instead.

### The first-sync rule

A save RommPS has never synced before doesn't get to quietly replace one RomM already has, however new its timestamp looks. A fresh emulator install (or EmuDeck's starter files) would otherwise wipe out years of progress just by having a newer date. You'll get a conflict instead, and you pick.

The exception is a save RommPS actually watched you make while the emulator was running, which goes up as usual.

## Conflicts

A conflict means the same save changed in two places since the last sync. How they're handled is up to **Settings > Resolving save conflicts**:

| Option | What happens |
| --- | --- |
| **Ask me** (default) | It waits for you to choose. |
| **Keep the newest** | The one with the newer timestamp wins. |
| **Keep this console's** | The device always wins. |
| **Keep RomM's** | RomM always wins. |

When it asks, **Home > Conflicts** lists each game with both timestamps. Pick one and choose **Keep this console's** or **Keep RomM's**. The copy you don't keep gets backed up either way, so a wrong choice is recoverable. The web UI has the same thing on its Status page.

## Restoring an older save

RomM keeps several versions of each save (10 by default, see [Settings](Settings)). To roll back:

1. Open the game in the Library and pick **Saves and states**.
2. Under *Saves on RomM*, find the version you want. Each one shows its date, size and which device made it.
3. Press **Cross** twice to restore it.

The current file is backed up before the old one replaces it. In the web UI, it's the clock icon on a game.

## Local backups

Before RommPS replaces any save on the device, it keeps a copy in the data folder:

```
backups/<rom id>/<file>.<YYYYmmdd-HHMMSS>
```

The newest 5 copies per save are kept (change it under **Local backups per save** in the web UI). The data folder is `/data/romm-sync` on a console and `~/.local/share/romm-sync` on the Deck.

## Slots and devices

Each device shows up in RomM under its own name (change it with **Device name** in the web UI). RommPS saves to RomM's `autosave` slot by default, and leaves other devices' slots alone. Some emulators keep saves in a format only they can load (OGBox, Mariachii, FBNeo PS5 and a few others), so those go in a slot of their own to avoid mixing them up with everyone else's.

## Seeing what happened

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-activity.png" width="720" alt="The activity log">

- **Home > Activity** (or the Status page in the web UI) logs every upload, download, conflict and error. The web UI can filter it to saves, save states or problems.
- **Home > Tracked saves** lists every save and state being kept in sync, by platform.
- The web UI also flags **saves in the wrong folder** (with a button to move them) and **games not found in RomM**.

## Size limits

RomM has an upload size limit (`MAX_ASSET_UPLOAD_SIZE_BYTES` on the server). Saves are compressed before upload, which keeps most things under it, but a save that's still too big is skipped and RommPS tells you which one. Raise the limit on your server if you hit it.

See also: [Memory Cards and Save States](Memory-Cards-and-Save-States).
