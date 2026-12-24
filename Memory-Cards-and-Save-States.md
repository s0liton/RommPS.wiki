## Save states

Save states are snapshots of an emulator's memory. They're handy, but they are **fragile**. A state from one emulator (or one core) usually won't load in another, and even the same emulator can change its state format between versions.

The way I see it, states are for quick resume, or for saving your ass when you forgot to save. They don't really need to follow you across devices. That's why RommPS only sends a state down to an emulator that can actually load it, and leaves it alone everywhere else.

Pick a mode in **Settings > Save states**:

| Option | What happens |
| --- | --- |
| **Off** | States aren't touched. |
| **Back up to RomM** (default) | States upload, but never come down. |
| **Back up and restore** | States sync both ways, to emulators that can load them. |

You can also turn states off for one system: set its **Sync** to *Saves* in **Settings > Configure Emulators**.

Some emulators don't sync states at all yet, or keep them only for themselves. The [emulator pages](PS5-Emulators) say which.

## Memory cards

Consoles that used memory cards (PS1, PS2, Dreamcast, Saturn) are trickier than a plain save file. RommPS handles them in one of two ways, and a system uses **one or the other, never both**.

### One card per game (the default for PS2)

Each game gets its own card holding only its saves. That card syncs as the game's save, exactly like any other save file.

For PS2, a card goes up as an 8 MB card with just that game's saves on it. That's the same format RomM's own [argosy-sigil](https://github.com/rommapp/argosy-sigil) makes, so Argosy and other RomM clients can load them.

In **PS5SX2** and RetroArch's PS5SX2 core, RommPS sets this up for you, no menu diving required. It writes each game's settings so the game uses its own card, copies that game's saves over from the shared card, and leaves the shared card alone. Slot 2 stays shared, for the games that go looking for another game's save (sequels importing data and so on).

**Crux2** has its own per-game cards setting. Turn on *A memory card for each game* in Crux2 and RommPS follows it.

### Shared cards

These are the emulator's usual one or two cards, shared by every game. They sync **whole**, as RomM memory cards, between the devices that use them. This needs **RomM 5.3.0** or newer.

- When both sides changed, the newer card wins, and the other is kept as a backup.
- A blank card never replaces one that has saves on it.
- The first sync keeps the card that was played last.

### Switching PS2 modes

Change it in the web UI under **Settings > PlayStation 2 memory cards**: *Shared memory cards, synced* or *One memory card per game*. Each card there also has a **Restore from RomM** button.

> [!NOTE]
> Nothing on a memory card changes while its emulator is open. Some emulators (YmirPS5, for one) only write the card out properly when they close, so those are only synced while closed.

## Zipped saves

Some systems keep a save as a folder of files instead of one file. RommPS zips those up, one zip per game, in the same format the other RomM clients use:

- PSP, GameCube and Wii
- PS3, Vita, Wii U, 3DS and Switch
- Xbox and Xbox 360
- PS4 and PS5 games

## Shared saves between emulators

Where two emulators use the same save format, they share one save on RomM. For example:

- Snes9x PS5, CycleStation and RetroArch's SNES cores.
- PS5N64, Mupen64Plus PS5, PSGopher and RetroArch's N64 cores (joined into one `.srm`). Same on the Deck with RMG, simple64 and gopher64.
- GBCXY and RetroArch's mGBA and Gambatte.
- GameCube saves between the PS4 and PS5.

So you can play on the PS5 tonight and pick it up on the Deck tomorrow, in a different emulator.
