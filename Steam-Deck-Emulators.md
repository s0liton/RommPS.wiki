RommDeck doesn't care how an emulator got onto your Deck. It finds:

- **RetroDECK** through its own config (0.10 or newer, set up at least once).
- **EmuDeck** through its settings file.
- **Everything else** by looking where Flatpaks and AppImages live, `~/Applications` included.

Then it reads each emulator's **own** config to see where its games, saves and BIOS really are. If you pointed an emulator somewhere odd, it still syncs, SD card included. Move a folder, insert the card later, or change a setting, and RommDeck notices.

Each install gets its own profile, so RetroDECK's PCSX2 and a standalone PCSX2 can both be set up at the same time.

## Things it handles for you

- **Flatpaks that can't see your ROMs.** A Flathub Flatpak often can't access files outside its own folder (Eden's can't, for example). RommDeck puts that emulator's games inside its own folder instead, so it works out of the box with no `flatpak override`. If you grant it access yourself, RommDeck goes back to using your ROMs folder. EmuDeck's Flatpaks already have access.
- **Game folder lists.** For emulators that keep a list of game folders (Eden, Citron, Lichii, Ryujinx, DuckStation, RMG, Snes9x, melonDS), RommDeck adds its folder to that list. It only does this while the emulator is closed, since they all rewrite their settings on exit.
- **Several emulators for one system.** Extras get hardlinks to the main emulator's games, so nothing is stored twice. If they're on different drives, it falls back to a copy.

## RetroArch

RetroDECK's copy, the Flathub Flatpak (EmuDeck's) and a native install can all sit side by side, each with its own profile. Every system you have a core for is picked up: NES, SNES, the Game Boy family, Genesis, N64, PS1, arcade (FinalBurn Neo and MAME), PC Engine, Saturn, Dreamcast and friends.

## Standalone emulators

"RetroDECK" means the copy inside RetroDECK. "Standalone" means EmuDeck's installs and Flatpaks or AppImages you installed yourself.

| Emulator | Systems | RetroDECK | Standalone | Saves | Notes |
| --- | --- | :---: | :---: | --- | --- |
| DuckStation | PS1 | ✓ | ✓ | One memory card per game | Cards named exactly as DuckStation names them. |
| PCSX2 | PS2 | ✓ | ✓ | Shared cards, or a game's own card | Set a game to its own card in PCSX2's game properties. |
| Dolphin | GameCube, Wii | ✓ | ✓ | GCI folders, Wii saves from its NAND | |
| PrimeHack | Metroid Prime Trilogy | ✓ | ✓ | Same as Dolphin | |
| PPSSPP | PSP | ✓ | ✓ | Each game's save folders | |
| RPCS3 | PS3 | ✓ | ✓ | Each game's save folders | Firmware comes down to `bios/ps3`. Install it in RPCS3 with File > Install Firmware. |
| Vita3K | PS Vita | ✓ | ✓ | Each game's save folder | Install each game once in Vita3K (RommDeck tells you). ES-DE lists them by a `.psvita` file. |
| shadPS4 | PS4 | | ✓ | Each game's save folders | |
| melonDS | DS | ✓ | ✓ | `.sav` | |
| DeSmuME | DS | | ✓ | `.dsv` | Sent to RomM as a plain cartridge save, shared with melonDS. |
| Azahar, Citra, Lime3DS | 3DS | ✓ | ✓ | Each game's saves | |
| Cemu | Wii U | ✓ | ✓ | Each game's saves from `mlc01` | |
| Eden, Citron | Switch | | ✓ | Current user's saves | Games with updates and DLC, keys and firmware. Open Eden once so it creates its user. |
| Ryujinx | Switch | | ✓ | Last-used user's saves | Start each game once in Ryujinx before its save can come down. |
| Lichii | Switch 2 | | ✓ | Current user's saves | `.nup` games go in `roms/switch2`. Open Lichii once first. |
| xemu | Xbox | ✓ | ✓ | From its hard disk image | |
| Xenia | Xbox 360 | | ✓ | Signed-in player's saves | EmuDeck's Proton build and the native Linux build. Sign in to a profile in Xenia first. Very experimental on the Deck, through no fault of ours. |
| Flycast | Dreamcast | | ✓ | Each game's VMU | |
| mGBA | GBA, GBC, GB | | ✓ | `.sav` | |
| RMG, simple64, gopher64 | N64 | | ✓ | One `.srm`, same as RetroArch's | |
| ares | 16 systems, NES to N64 | | ✓ | Each game's save files | |
| Snes9x, bsnes | SNES | | ✓ | `.srm` | |
| MAME | Arcade | ✓ | ✓ | Each game's NVRAM folder | |
| Supermodel | Sega Model 3 | | ✓ | Each game's NVRAM | EmuDeck ships a starter NVRAM per game, which goes up as that game's first save. |
| Model 2 Emulator | Sega Model 2 | | ✓ | Each game's NVRAM | EmuDeck's Proton build. Same starter NVRAM note. |
| BigPEmu | Atari Jaguar | | ✓ | Cartridge EEPROM | |
| ScummVM | ScummVM | | ✓ | Each game's save slots | |
| Stella | Atari 2600 | | ✓ | None | 2600 cartridges keep no saves. Blame 1977. |
| DOSBox Staging | DOS | | ✓ | None | DOS games save inside their own folder. |

You can still set folders for any emulator or platform by hand, in the app or the web UI, and use whatever emulator you like. See [Custom Emulator Profiles](Custom-Emulator-Profiles).

## Existing saves on the Deck

The [first-sync rule](Save-Sync#the-first-sync-rule) matters a lot here. EmuDeck and some emulators ship starter files that look brand new. RommDeck won't let a save it has never synced quietly replace one RomM already has. You get a conflict, and you pick.
