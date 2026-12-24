The Library is where you browse your RomM library from the couch. Everything you download lands in the folder your emulator actually reads, so there's no shuffling files around afterwards.

## Browsing

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-library.png" width="720" alt="The Library tab, by platform">

The Library opens on **Platforms**. Press **Square** to switch to **Collections**.

- **Platforms** shows one tile per platform in RomM, with how many games it has and which emulator plays it (or *No emulator*). If you have any favorites, a **Favorites** tile comes first.
- **Collections** shows RomM's collections, grouped into sections: Collections, Smart collections, Franchises, Series, Genres, Companies, Game modes and so on. Use **L2/R2** to jump between sections.

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-collections.png" width="720" alt="The Library in Collections view">

Open a tile to get the game grid. Games are sorted A to Z. Use **L2/R2** to jump by letter, or move to the right edge for the A-Z bar.

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-platform-grid.png" width="720" alt="A platform's game grid, with the A-Z bar on the right">

Badges on the covers:

| Badge | Meaning |
| --- | --- |
| Heart | Favorite |
| Green check | On this device |
| Progress bar | Downloading |
| Number | How many versions RomM has of it |

### Search

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-search.png" width="720" alt="Searching every platform">

Press **Triangle** to search. Inside a platform or collection it searches just that, and from the top level it searches every platform. Results show up as you type, after a short pause.

## Game details

Open a game to see its details: platform, versions and discs, title ID, rating, size (plus updates and DLC), achievements, play time and the rest of what RomM knows about it.

The actions you'll see, depending on the game:

| Action | What it does |
| --- | --- |
| **Play** | Starts the game. Left/right picks the emulator. See [Playing Games](Playing-Games). |
| **Download** | Downloads it into the main emulator's games folder. |
| **Install** | For PS4/PS5 packages. See [PS4 and PS5 Games](PS4-and-PS5-Games). |
| **Delete** / **Uninstall** | Hold to remove it from the device. Your saves stay on RomM. |
| **Saves and states** | This game's tracked files, every version on RomM, and its recent log. You can restore older versions from here. See [Save Sync](Save-Sync#restoring-an-older-save). |
| **Updates and DLC** | Switch games only. Lists the update and each DLC with their title IDs. |
| **Add to / Remove from favorites** | Syncs with RomM's favorites. |

### Versions, discs and DLC

RomM can group several files under one game: regional versions, multiple discs, updates and DLC. RommPS shows them as one game and lets you pick.

- **Download** opens a picker with each version. Disc sets get a **Download all** row plus one row per disc.
- Hold **Cross** on a downloaded row to remove it, or on a downloading one to cancel.
- Switch games download with their latest update and all DLC, into the folders the emulator reads.

### Install a whole collection

Inside a collection, press **Square**, then **Square** again within 4 seconds, to download every game in it. The double press is on purpose, so bumping a button doesn't land you with 400 GB of PS2 games.

## The Queue

The **Queue** tab shows downloads with their state, speed and progress.

- Up to 3 games download at once by default. Change it in **Settings > Concurrent Game Downloads** (1 to 4 on the console, up to 8 in the web UI).
- Downloads cut off halfway pick up where they stopped.
- Downloads that failed because RomM went away start again once it's back.
- Failed or cancelled downloads can be retried with **Cross**.
- **Square** clears finished ones.

Downloads keep going after you close the app, because the background service is the one doing them.

## On this device

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-on-deck.png" width="720" alt="The On Deck tab">

The **On PS5 / On Deck** tab lists every game on the device, grouped by platform, with its size and any update or DLC tags. Left/right jumps between platforms.

A game you delete outside of RommPS (over FTP, say) drops off this list on the next scan.

## Things that won't download

- **Archived games.** RommPS doesn't unpack `.rar` files anywhere, or any archive for Switch games. It tells you to decompress them on your RomM server instead.
- **Games with no emulator.** If no emulator is set for a platform, the button says *No emulator for this platform*. Set one in **Settings > Configure Emulators**, or [add your own](Custom-Emulator-Profiles).

## Changing a system's emulator

Switching a system's main emulator in Settings moves your RomM games over to the new emulator's folder. If there are other games in the old folder that RommPS didn't put there, it asks what to do with them.

## ES-DE artwork (Steam Deck)

Games you download show up in ES-DE with their artwork already in place: RomM's cover, plus the back cover, 3D box, disc, wheel, fanart, mix image, title screen and a screenshot when RomM has them from ScreenScraper.

Artwork ES-DE scraped itself, or that you put there, is never touched. Ours gets removed along with the game. Turn it off in **Settings > Artwork for ES-DE**.
