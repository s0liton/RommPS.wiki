The full emulator profile format. For a gentler intro, start with [Custom Emulator Profiles](Custom-Emulator-Profiles). The source of truth is the comment block at the top of [`src/profiles.h`](https://github.com/s0liton/RommPS/blob/main/src/profiles.h), and the built-in profiles in `platform/<device>/emulators.json` are the best examples.

## Catalog vs. profile

The built-in `emulators.json` is a **catalog**. Each entry wraps a profile with what's needed to find the emulator:

```json
{
  "id": "snes9xps5",
  "name": "Snes9x PS5",
  "title_ids": ["PPSA99922"],
  "detect": ["/data/snes9x", "/data/homebrew/PPSA99922"],
  "note": "SNES games. Saves are shared with RetroArch's Snes9x...",
  "profile": {
    "root": "/data/snes9x",
    "rom_dir": "{root}/roms",
    "bios_dir": "{root}/bios",
    "save_dir": "{root}/saves",
    "save_exts": ".srm",
    "save_format": "snes-sram",
    "state_dir": "{root}/states",
    "state_exts": ".000,.001,.002,.003,.004,.005,.006,.007,.008,.009",
    "state_format": "raw",
    "state_cores": "snes9xps5",
    "platforms": [{ "romm": ["snes", "sfam"], "dir": "snes" }]
  }
}
```

What lands in `config.json` (and the web UI's editor) is the `profile` part, with `id`, `name` and `enabled` added.

## Core keys

| Key | Meaning |
| --- | --- |
| `id`, `name`, `enabled` | Identity, and whether it's on |
| `root` | The emulator's folder |
| `rom_dir`, `save_dir`, `state_dir`, `bios_dir` | Where games, saves, states and BIOS go |
| `save_exts`, `state_exts` | Comma-separated extensions. `*` is a wildcard (`.state*`). |
| `save_name` | Name for a downloaded save, e.g. `{rom_stem}{ext}` |
| `save_stems`, `state_stems` | Extra names a game's files may have, e.g. `{serial}_1`, `{rom_fnv64}` |
| `state_name` | Name for a downloaded state when the game has none locally |
| `platforms` | Systems it plays. See below. |
| `sync` | `"all"` (default), `"saves"`, or `"off"` |
| `exclude`, `extra` | System slugs this emulator skips, or plays as an extra next to the main emulator |

### Platform entries

```json
{ "romm": ["snes", "sfam"], "dir": "snes", "emulator": "snes9x", "core_name": "Snes9x" }
```

| Key | Meaning |
| --- | --- |
| `romm` | RomM platform slugs. The first one names the system. |
| `dir` | Value of `{platform}` |
| `emulator` | The emulator name sent to RomM with saves (RetroArch core id, usually) |
| `core_name` | RetroArch's display name for the core |

Any profile key can be set in a platform entry to override it for that system.

## Placeholders

| Placeholder | Becomes |
| --- | --- |
| `{root}` | The profile's `root` |
| `{platform}` | The platform entry's `dir` |
| `{rom_dir}` | The resolved games folder |
| `{data}` | The data root (`/data` on consoles) |
| `{user_dir}` | The first existing folder from `user_dir` (see below) |
| `{card_dir}` | The memory card folder |
| `{rom_stem}` | Game file name without extension |
| `{rom_stem_safe}` | Same, with non-alphanumerics as `_` |
| `{rom_fnv64}` | FNV-1a 64 hash of the game file, in hex |
| `{ext}` | The file's extension |
| `{serial}` | A PS1/PS2 disc's serial (`SCUS-94194`) |
| `{crc}` | PCSX2's game CRC |
| `{game_id}` | The disc's ID (GameCube, Wii, Dreamcast, Saturn) |
| `{save_path}`, `{save_root}`, `{bios}` | Used in `bundle_dirs` |
| `{switch_user}` | The Switch user whose saves sync |
| `{xuid}` | The Xbox 360 player whose saves sync |
| `{ps_home}`, `{ps_user}` | Console user home and user, for PS4/PS5 saves |

Deck-only: `{roms}`, `{rdhome}` (RetroDECK's home), `{sandbox}`.

## Saves that aren't one file

| Key | Meaning |
| --- | --- |
| `save_layout` | Sync a game's save as one zip. `psp`, `gci` (GameCube), `wii`, `ps2`, `xbox`, `ps4`, `folder` |
| `bundle_dirs` | Where to look for those saves. Uses `{save_path}`, `{save_root}`, `{switch_user}` and so on. |
| `save_format` | The save's format, e.g. `psx-card`, `snes-sram`. Emulators with the same format share one save on RomM. |

## Save states

| Key | Meaning |
| --- | --- |
| `state_cores` | Cores whose states this emulator can load. Default: the platform's `emulator`. |
| `state_format` | `retroarch` (RetroArch's container) or `raw` (the core's bare state) |
| `state_slot0` | Extension of the first slot (`.state` or `.state0`) |
| `state_core_setting` | For emulators that switch cores in their own settings: which file and key says which core is active |

## Memory cards

| Key | Meaning |
| --- | --- |
| `memcards` | Shared cards, comma separated (`{root}/Mcd001.ps2,{root}/Mcd002.ps2`). Synced whole as RomM memory cards. |
| `memcards_closed` | `true` to only sync cards while the emulator is closed |
| `pcsx2_cards` | PCSX2-style per-game cards: `dir`, `game_ini`, `global_ini`, `format` (`flat`/`ini`), `own_card`, `auto_card`, `game_db` |

## Folders and games

| Key | Meaning |
| --- | --- |
| `user_dir` | Comma-separated candidates for `{user_dir}`. The first that exists wins. |
| `user_dir_has` | Prefer the candidate containing this file |
| `named_in` | Read `user_dir` or `bundle_dirs` from the emulator's own config file |
| `mount_games` | PS5: `true` if the emulator reads games through its app folder, `"data"` if through the real `/data`. Lets extras share the main emulator's games by mount. |
| `update_dir`, `dlc_dir` | Where a Switch game's update and DLC go |
| `keep_all_files` | Download every file of a folder game (`true`), or skip readmes, artwork and manuals (`false`). Unset: PC games come down whole, the rest don't. |
| `old_rom_dirs` | Folders the emulator still plays from but no longer downloads into |
| `game_folders` | Each game goes in a folder of its own |
| `flat_games` | A one-file folder game comes down as that file |

## Everything else

| Key | Meaning |
| --- | --- |
| `firmware` | How BIOS files reach the emulator. See [BIOS and Firmware](BIOS-and-Firmware). |
| `retroarch_cfg` | Where RetroArch's config is, to read its folder settings |
| `console_games` | `true` for the PS4/PS5 games profile |
| `no_saves` | The system has no saves at all (Atari 2600). The UI says so. |
| `sync_saves`, `sync_note` | `false` for saves that exist but don't sync yet, with the reason shown |
| `sync_requires_option` | Only sync saves while a core option has a certain value |
| `switch_user` | Pick a Switch user instead of the first one |
