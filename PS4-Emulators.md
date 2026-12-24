The PS4 has its own set of profiles. It works the same way as on the [PS5](PS5-Emulators), so turn on what you have and RommPS knows where everything goes.

| Emulator | Systems | Saves | States | Notes |
| --- | --- | :---: | :---: | --- |
| RetroArch | Everything the PS4 build has a core for | ✅ | ✅ | Same systems as on the PS5. |
| pSNES | SNES | ✅ | ✅ | |
| pNES | NES, Famicom Disk System | ✅ | ✅ | |
| pGEN | Genesis, Master System, Game Gear, Sega CD, SG-1000 | ✅ | ✅ | |
| pGBA | GBA, GBC, Game Boy | ✅ | ✅ | Saves and states share its saves folder. |
| pFBN | Arcade, Neo Geo MVS/AES, Neo Geo Pocket (Color), ColecoVision, MSX, ZX Spectrum, SuperGrafx, Channel F | ✅ | ✅ | Arcade saves are the games' own EEPROMs, backed up as they are. |
| mGBA | GBA, GBC, Game Boy | ✅ | ✅ | |
| SNESUI | SNES | ✅ | ✅ | |
| EmuSuNi | SNES, NES, N64 | ✅ | ✅ | Set its N64 folder to `/data/EmuSuNi/n64` in its settings. |
| NPS64 | N64 | ✅ | ✅ | `.z64` dumps. |
| DolphinPS4 | GameCube, Wii | ✅ | ✅ | GameCube saves are shared with the PS5. |
| Resonance | Dreamcast | ✅ | ✅ | Each game's own VMU, shared VMUs as RomM memory cards. |
| PS4SX2 | PS2 | ✅ | ➖ | Its two shared cards, backed up to RomM (5.3+). |
| Mednafen | Same as on the PS5 | ✅ | ✅ | Off until you turn it on. |

N64 saves are shared between NPS64, EmuSuNi and RetroArch.

For exact folders and file names, see the generated [emulator reference](https://github.com/s0liton/RommPS/blob/main/docs/emulators.md).
