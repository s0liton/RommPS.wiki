How RommPS is put together, for anyone who wants to build it, debug it, or send a pull request. If you just want to use the app, you can skip this whole section.

## The two halves

```mermaid
flowchart LR
  subgraph Device
    App["Native app<br/>(PS5: Vulkan · Deck: SDL3)"]
    Svc["Background service<br/>romm-sync"]
    Web["Web UI<br/>:8780"]
    Emu["Emulators'<br/>folders"]
  end
  RomM[("RomM server")]
  GH["GitHub<br/>releases + presets"]

  App -- "JSON API" --> Svc
  Web -- "JSON API" --> Svc
  Svc <-- "sync, downloads" --> RomM
  Svc <-- "games, saves, BIOS" --> Emu
  Svc -- "updates" --> GH
```

**The background service** (`romm-sync`) is where most of the work happens. It's plain C, and the same code in `src/` runs on every device. It talks to RomM, watches save folders, downloads games, swaps users, installs updates, and serves the web UI and a JSON API on port 8780. On the consoles it's an ELF payload, and on the Deck it's a systemd user service.

**The native app** is just a client of that API, so closing it doesn't stop anything. On the PS5 it's a Vulkan app built on mihawk-99's homebrew app base and BlackBearReloaded's UI kit. On the Deck it's the same UI code on SDL3 and OpenGL. The PS4 doesn't have a native UI. Its home screen app installs the payload and opens the web UI.

**The web UI** (`ui/`) is a single HTML page, CSS and themes, embedded into the service at build time.

## Repo layout

| Path | What's there |
| --- | --- |
| `src/` | The service: sync engine, RomM client, HTTP, web server, profiles, memory cards, users, updates |
| `platform/<device>/` | What differs per device: `platform.c` (implements `src/platform.h`), make rules, Docker SDK image, `emulators.json` |
| `platform/console/` | Code the PS4 and PS5 share |
| `platform/host/` | Development build for macOS/Linux |
| `platform/ps5/app/` | The PS5 native app |
| `platform/steamdeck/app/` | The Deck's app shell (SDL3, touch, Steam integration) |
| `platform/retroarch_cores.json` | What each RetroArch core can load, for save states and BIOS |
| `ui/` | Web UI |
| `tests/` | C unit tests (`*_test.c`) and shell end-to-end tests against a mock RomM (`tests/mock_romm.py`) |
| `tools/` | Build scripts, release signing, doc generation |
| `docs/` | Generated emulator reference and release notes |

RommDeck's code lives in the RommPS repo. The [RommDeck repository](https://github.com/s0liton/RommDeck) gets a copy of what the Deck is built from on every push to `main`, and builds its releases from that. Pull requests go to RommPS.

## Sync, briefly

1. **Triggers:** startup, a game starting or closing, the periodic timer, the file watcher (polls every second, waits for a change to settle for 2 seconds), a finished download, and Play.
2. **Negotiate:** for each tracked save, the service sends hashes and timestamps to RomM's `POST /api/sync/negotiate`, which says upload, download, or nothing.
3. **Guards:** unsynced local changes are never overwritten (that becomes a conflict instead). A save never synced before doesn't win on timestamp alone. While a game runs, only uploads happen.
4. **Backups:** every overwrite on the device is preceded by a local backup.
5. **State:** what was synced, conflicts and history are in `state.json` in the data folder.

Pairing uses RomM's device flow (`/api/auth/device/init` and `/token`, or a client API token through `/api/client-tokens/exchange`). The device then registers itself with `POST /api/devices` as `romm-sync-ps5`, `-ps4` or `-steamdeck`.

## Profiles and presets

An emulator is described by a JSON profile (see [Profile Reference](Profile-Reference)). The built-in ones are in `platform/<device>/emulators.json`. When that file changes on `main` and its `version` was bumped, CI signs it and publishes it to the `presets` branch. Devices fetch `presets-<ps5|ps4|steamdeck>.json` and its `.sig` shortly after startup, check the Ed25519 signature, and only accept a newer version with a format they understand.

On the Deck, the command lines used to launch games are compiled in (`platform/steamdeck/play.c`), never taken from a downloaded preset. That way nothing downloaded can decide what runs.

## Multiple emulators per system

One emulator is the main one, where games download. The others are extras:

- **Steam Deck:** extras get hardlinks, or a copy across drives.
- **PS5:** the PS5's file system has no hardlinks or symlinks, so the main emulator's games folder is nullfs-mounted into the extras' sandboxes while they run.

## Updates

The service checks `https://api.github.com/repos/s0liton/RommPS/releases/latest` (RommDeck checks its own repo). A release carries a manifest per device (`{version, file, size, sha512}`) signed with Ed25519 by the release key or an offline backup key (`src/update_keys.h`). Nothing installs unless the signature, size and hash all check out. On the PS5 the whole app folder is swapped file by file, with a journal so a power cut doesn't brick it.

More in [Files and Config](Files-and-Config) and [Building from Source](Building-from-Source).
