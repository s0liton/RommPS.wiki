Plenty of emulators won't do anything useful without a BIOS, keys or firmware. If you keep those in RomM (as platform firmware), RommPS copies them to every emulator that needs them, under the file name each one expects.

## How it works

- BIOS files come down to each enabled emulator's BIOS folder, renamed to whatever that emulator looks for.
- PS2 emulators get exactly one BIOS. PCSX2-based ones take the first one they find, so RommPS picks one (USA v2.30 first) instead of dumping your whole collection in.
- **Your own BIOS files are never replaced.** If a file with that name is already there and RommPS didn't put it there, it's left alone.
- When RomM's copy of a file changes, the copy on the device updates.
- New firmware sets download completely before the old set is replaced, so a failed download doesn't leave you with a broken half-set.

In the [Web UI](Web-UI), each platform in the Library also has a **Download BIOS** button.

## Firmware that needs installing

Some firmware has to be installed by the emulator itself, and RommPS tells you when that's the case:

| Emulator | What to do |
| --- | --- |
| RPCS3 (PS3) | RomM's `PS3UPDAT.PUP` comes down to `bios/ps3`. Install it in RPCS3 with **File > Install Firmware**. |
| Vita3K (PS Vita) | The firmware comes down ready to install in Vita3K. |
| Eden, Citron, Ryujinx, ProsperoEden (Switch) | Keys and firmware go straight where the emulator wants them. |

Mariachii and Lichii (Switch 2) don't need keys or firmware for `.nup` games.
