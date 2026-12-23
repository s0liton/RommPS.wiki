The built-in profiles cover most people. When they don't (a brand new emulator, a weird folder layout, an ARM handheld with its own emulators), you've got two ways to tell RommPS where things go.

## The easy way: set folders manually

In **Settings > Configure Emulators**, open a system and switch **Folders** from *Preset* to *Manual*. Pick the games, saves and BIOS folders with the folder picker. Systems with no built-in profile have a **Set up manually** option that does the same.

That's enough for any emulator that keeps one save file per game, named after the game file (`Game Name.srm`, `Game Name.sav` and so on), which is most of them.

## The full way: write a profile

For everything else, the [Web UI](Web-UI) has a JSON editor under **Settings > Emulator profiles**. A profile describes one emulator:

```json
{
  "id": "myemu",
  "name": "My Emulator",
  "enabled": true,
  "root": "/data/myemu",
  "rom_dir": "{root}/roms/{platform}",
  "save_dir": "{root}/saves",
  "state_dir": "{root}/states",
  "bios_dir": "{root}/bios",
  "save_exts": ".srm,.sav",
  "state_exts": ".state*",
  "save_name": "{rom_stem}{ext}",
  "platforms": [
    { "romm": ["snes", "sfam"], "dir": "snes" },
    { "romm": ["nes", "famicom"], "dir": "nes" }
  ]
}
```

What the important bits mean:

| Key | Meaning |
| --- | --- |
| `id`, `name` | A unique id and the name shown in the app. |
| `root` | The emulator's main folder. Use it in other paths as `{root}`. |
| `rom_dir`, `save_dir`, `state_dir`, `bios_dir` | Where games, saves, states and BIOS files go. |
| `save_exts`, `state_exts` | Which file extensions count as saves and states. `*` works as a wildcard. |
| `save_name` | What a downloaded save gets named. `{rom_stem}` is the game's file name without its extension. |
| `platforms` | Which RomM platforms this emulator plays. `romm` is a list of RomM platform slugs, `dir` fills in `{platform}`. |

Any key can also go inside a `platforms` entry to override it for just that system.

Useful placeholders: `{root}`, `{platform}`, `{rom_dir}`, `{rom_stem}`, `{ext}`, `{serial}` (a PS1/PS2 disc's serial), `{game_id}` (the disc ID). The [Profile Reference](Profile-Reference) has the whole list, plus memory cards, zipped save folders and the rest of the deep end.

### Your edits vs. preset updates

- Profiles you write by hand are **never** touched by preset updates.
- Profiles that setup generated get refreshed when a new preset comes out, but your choices (enabled, extra emulators, sync mode, excluded games) are kept.
- **Reset to defaults** in the editor throws away your hand edits and goes back to the presets.

### Steal from the built-in ones

The easiest way to write a profile is to copy one that's close. The built-in profiles are in the RommPS repo:

- [`platform/ps5/emulators.json`](https://github.com/s0liton/RommPS/blob/main/platform/ps5/emulators.json)
- [`platform/ps4/emulators.json`](https://github.com/s0liton/RommPS/blob/main/platform/ps4/emulators.json)
- [`platform/steamdeck/emulators.json`](https://github.com/s0liton/RommPS/blob/main/platform/steamdeck/emulators.json)

Each entry's `profile` object is what goes in the editor.

## Share it

If you got a new emulator working, please [send it in](https://github.com/s0liton/RommPS/issues/new?template=emulator-app-submission.md) so everyone else gets it in the next preset update. See [Contributing](Contributing).
