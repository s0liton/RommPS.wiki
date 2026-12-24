RommPS has built-in profiles for nearly every emulator on the PS5. Each profile knows where that emulator keeps its games, saves, states and BIOS, so setup is mostly just turning things on. Profiles update from GitHub without an app update (see [Updates](Updates#emulator-profiles-update-separately)), so this list grows as new emulators show up.

> [!NOTE]
> RommPS needs your emulator to **not be sandboxed**. Some emulators need a separate payload before they can see outside their sandbox. Follow their install instructions, or RommPS won't be able to read their games or saves.

> [!IMPORTANT]
> Game *ports* (as opposed to emulators) aren't supported right now. Every port handles saves its own way, and figuring each one out is a big job.

For the exact folders and file names each profile uses, see the generated [emulator reference](https://github.com/s0liton/RommPS/blob/main/docs/emulators.md).

## RetroArch

[mihawk-99's RetroArch](https://github.com/mihawk-99/PS5_RetroArch) is the one that covers the most ground. Games, saves and states are fully supported for:

NES, Famicom Disk System, SNES, Game Boy, Game Boy Color, Game Boy Advance, Genesis/Mega Drive, Master System, Game Gear, Sega CD, SG-1000, arcade (FinalBurn Neo), Neo Geo MVS/AES, PS2 (PS5SX2 core on RetroArch 2.0, LRPS2 before it), PSP (PPSSPP), GameCube and Wii (Dolphin).

Any other core you install for a system RomM knows (PS1, N64, Dreamcast, Saturn, 3DS and friends) gets picked up too. RetroArch is also the emulator [Play](Playing-Games) can launch on the PS5.

## Standalone emulators

✅ syncs · ➖ doesn't sync (yet) · ⚠️ see notes

| Emulator | Systems | Saves | States | Notes |
| --- | --- | :---: | :---: | --- |
| [PSXS5](https://github.com/SynoPiia/PSXS5) | PS1 | ✅ | ✅ | One memory card per game. States work with RomM's web player. |
| [SwanStationPS5](https://github.com/darkxex/SwanStationPS5) | PS1 | ✅ | ✅ | Plays PSXS5's games. One card per game. Its states only load in SwanStationPS5. |
| PSSwanStation | PS1 | ✅ | ✅ | One card per game. Its states only load in PSSwanStation. |
| [PS5SX2](https://github.com/Swordpdf/PS5SX2) | PS2 | ✅ | ➖ | One card per game (default), or its two shared cards (RomM 5.3+). |
| [Crux2](https://github.com/Press5elect/Crux2) | PS2 | ✅ | ✅ | Per-game cards the way Crux2 names them, or shared cards. Uses `/data/crux2` when it exists. States only load in Crux2. |
| PSP5 | PSP | ✅ | ➖ | Shares saves with RetroArch's PPSSPP. |
| [PS5N64](https://github.com/Globaleliteee/PS5N64) | N64 | ✅ | ✅ | |
| [Mupen64Plus PS5](https://github.com/TheRealRetro/mupen64plus-ps5) | N64 | ✅ | ✅ | Shares saves with PS5N64 and RetroArch. |
| PSGopher | N64 | ✅ | ➖ | Finds N64 games anywhere under `/data`. Shares saves with the other N64 emulators. |
| [Snes9x PS5](https://github.com/MisterTemaki/snes9xPS5) | SNES | ✅ | ✅ | Shares saves with RetroArch's Snes9x. |
| CycleStation | SNES | ✅ | ➖ | bsnes. Shares saves with Snes9x PS5 and RetroArch. |
| Fceuxs5 | NES, Famicom Disk System | ✅ | ➖ | A disk game's save is its whole disk image. |
| [PS5NES](https://github.com/Globaleliteee/PS5NES) | NES | ⚠️ | ⚠️ | Untested. Its GitHub page is gone. |
| [Genesis Plus GX PS5](https://github.com/MisterTemaki/genplusgxPS5) | Genesis, Master System, Sega CD | ⚠️ | ✅ | Sega CD saves don't sync yet. |
| MegaStation | Genesis, Sega CD, 32X | ⚠️ | ➖ | BlastEm. Cartridge saves sync in a slot of their own. Sega CD saves don't sync yet. |
| [Beetle PCE PS5](https://github.com/MisterTemaki/beetlepcePS5) | PC Engine, PC Engine CD, SuperGrafx | ✅ | ✅ | Shares saves with RetroArch's Beetle PCE. |
| TurboStation | PC Engine, PC Engine CD, SuperGrafx | ✅ | ➖ | Geargrafx. Shares saves with Beetle PCE. |
| [GBCXY](https://github.com/Yahballon/PS5GBCX) | Game Boy, Game Boy Color | ✅ | ✅ | Shares saves with RetroArch's mGBA and Gambatte. |
| [FBNeo PS5](https://github.com/MisterTemaki/FBNeo-PS5) | Arcade, Neo Geo MVS/AES | ✅ | ✅ | Saves in a slot of their own. Neo Geo games go in the arcade folder. |
| [Porpoise](https://github.com/elripalda/Porpoise-Dolphin-Emulator-for-PS5) | GameCube, Wii | ✅ | ✅ | |
| PSFlyCast | Dreamcast | ✅ | ➖ | Each game's own VMU, shared VMUs as RomM memory cards. |
| YmirPS5 | Saturn | ✅ | ➖ | One shared backup RAM, synced as a memory card while Ymir is closed. Make it your main Saturn emulator to use it. |
| YmirStation | Saturn | ✅ | ➖ | Each game's own backup memory, the shared one as a memory card. |
| PS64 | Commodore 64 | ✅ | ➖ | Games save into their own disk images. |
| Seedee5 | Philips CD-i | ✅ | ✅ | Each game's NVRAM is its save. |
| XPSemu | Xbox | ✅ | ➖ | Alpha 3's hard disk folders, or Alpha 2's disk image while it's closed. |
| OGBox | Xbox | ✅ | ➖ | Finds games anywhere under `/data`. Saves in a slot of their own, since only OGBox loads them. |
| [PS5X360](https://github.com/BrinooTk/PS5X360) | Xbox 360 | ✅ | ➖ | First signed-in player's saves. Games in `/data/xbox360`, a folder each. |
| XPS360 | Xbox 360 | ✅ | ➖ | Games in `/data/xps360/games`. |
| PX360 | Xbox 360 | ✅ | ➖ | Plays the games in `/data/xbox360`. |
| TrinityX360 | Xbox 360 | ✅ | ➖ | Plays the games in `/data/xbox360`. Saves from internal storage only, not USB. |
| PS5-ECAM | Wii U, 3DS, DS, Switch | ✅ | ⚠️ | 3DS and DS states only, and they only load in PS5-ECAM. |
| [ProsperoEden](https://github.com/blackbearreloaded/ProsperoEden) | Switch | ✅ | ➖ | Games with updates and DLC, keys, and one Switch user's saves. Steps aside if ProsperoEden's own RomM sync is set up. |
| EglantinePS5 | Switch 2 | ✅ | ➖ | Early days. `.nup` games, no keys or firmware needed. Shares saves with Lichii on the Deck. |
| Mariachii | Switch 2 | ✅ | ➖ | `.nup` games, no keys or firmware. Saves in a slot of their own, since only Mariachii loads them. Barely tested, so keep a copy of anything you'd cry over. |
| Stella PS5 | Atari 2600, 5200, 7800, Lynx | ➖ | ➖ | Games only. These systems never had saves. |
| Furry5ZX | ZX Spectrum | ➖ | ➖ | Games only. |
| Mednafen | PS1, NES, SNES, GB, GBC, GBA, Genesis, SMS, Game Gear, PC Engine and more | ✅ | ✅ | Off until you turn it on. |
| PS4 and PS5 games | PS4, PS5 | ✅ | ➖ | See [PS4 and PS5 Games](PS4-and-PS5-Games). |

### Windows games (prospero-win)

[prospero-win](https://github.com/mpereiraesaa/prospero-win) doesn't have a built-in profile yet. Add Windows as a system and pick its games folder yourself. Saves can sync from each game's own Wine prefix once you write a [custom profile](Custom-Emulator-Profiles) that says where (`{game_id}` or `{game_slug}` in `bundle_dirs`).

## Several emulators for one system

You can sync games and saves for more than one emulator per system (PS2 in both RetroArch and PS5SX2, for example). One is the **main** emulator, which is where games download, and you add the others with **Also in...** in the emulator settings.

On the PS5, extras don't get their own copy of every game. The main emulator's games folder gets mounted into the others while they run. The PS5's file system has no hardlinks, so mounting is how we get around that without wasting your storage.

## Missing your emulator?

Open an [emulator profile request](https://github.com/s0liton/RommPS/issues/new?template=emulator-app-submission.md) with the app's name, title ID and folders. Or write a [custom profile](Custom-Emulator-Profiles) yourself in the meantime.
