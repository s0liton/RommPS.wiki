Here's every setting, where it lives and what it does. Settings marked **Web** only exist in the [Web UI](Web-UI). The `config.json` key is there for people who like editing files (see [Files and Config](Files-and-Config)).

## RomM

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-settings.png" width="720" alt="The Settings tab">

| Setting | Options | What it does | Key |
| --- | --- | --- | --- |
| **Server connection** | Address, Pair again, Unpair | Change the server address, pair again (needed once for favorites and collections if you paired on an old version), or unpair. Unpairing keeps the files on the device. | `server_url` |
| **Manage Users** | | Link console accounts to RomM users. Consoles only. See [Multiple Users](Multiple-Users). | |
| **Verify TLS certificate** (Web) | On / Off | Turn off for self-signed certificates. Default on. | `tls_verify` |
| **Client certificate** (Web) | `.p12` / `.pfx` | For reverse proxies that use mTLS. See [Setup Wizard](Setup-Wizard#client-certificates-mtls). | `client_cert` |
| **FPKGi feeds** (Web) | | URLs to add RomM's PS4/PS5 packages to FPKGi. | |

## Saves

| Setting | Options | What it does | Key |
| --- | --- | --- | --- |
| **Save sync** | On / Off | Off means RomM is only for games. Default on. | `save_sync` |
| **When to sync** | Automatically, When a game starts or closes, Only when I ask, Custom | See [Save Sync](Save-Sync#when-it-syncs). | |
| **Resolving save conflicts** | Ask me, Keep the newest, Keep this console's, Keep RomM's | See [Conflicts](Save-Sync#conflicts). Default *Ask me*. | `conflict_policy` |
| **Save states** | Off, Back up to RomM, Back up and restore | See [Save states](Memory-Cards-and-Save-States#save-states). Default *Back up to RomM*. | `states` |
| **Sync every N minutes** (Web) | Minutes | Default 15. 0 turns it off. | `sync_interval_min` |
| **Upload saves as soon as they change** (Web) | On / Off | The file watcher. | `sync_on_change` |
| **Sync when a game closes** (Web) | On / Off | | `sync_on_game_exit` |
| **Download new saves when a game starts** (Web) | On / Off | | `sync_on_game_start` |
| **Device name** (Web) | Text | How this device shows up in RomM. Empty follows the console's name. | `device_name` |
| **Versions kept on RomM per save** (Web) | 0 to 100 | Default 10. 0 keeps all of them. | `server_versions` |
| **RomM save slot** (Web) | Text | Default `autosave`. | `slot` |
| **Local backups per save** (Web) | Number | Default 5. | `keep_backups` |
| **PlayStation 2 memory cards** (Web) | Shared, One per game | See [Memory cards](Memory-Cards-and-Save-States#memory-cards). | `ps2_cards` |

## Games

| Setting | Options | What it does | Key |
| --- | --- | --- | --- |
| **Configure Emulators** | | The emulators step from setup: which emulator plays each system, sync options, folders. | `profiles` |
| **Concurrent Game Downloads** | 1 to 4 (app), 1 to 8 (Web) | How many games download at once. Default 3. | `download_concurrency` |
| **Artwork for ES-DE** (Deck) | On / Off | Puts covers, boxes and logos where ES-DE looks for them. Default on. | `esde_media` |
| **Folders on this console** (Web) | | Every folder each emulator uses. | |
| **Emulator profiles** (Web) | JSON | Edit profiles by hand. **Reset to defaults** undoes it. See [Custom Emulator Profiles](Custom-Emulator-Profiles). | `profiles` |

## App

| Setting | Options | What it does | Key |
| --- | --- | --- | --- |
| **Theme** | 31 themes | Default is *Cover colours*, which follows the cover you're looking at. The rest: Acrylic, Brutal, Clay, Tiles, Gloss, Classic, Blueprint, Hazard, Candy, Contrast, Pixel, Soft, Daisy, Pico, Enterprise, Chakra, Fresh, Neutral, Material, Humane, Standard, Pill, Admin, Friendly, Crisp, Layers, Utility, Sketch, Featherweight and Code. The web UI has Acrylic and Classic. | `ui_theme` (web) |
| **Interface sounds** | Metal Gear Solid, Paper, Glass, Tones, Off | Menu sounds. Default Metal Gear Solid, obviously. | |
| **Notifications** | On / Off | Console notifications for syncs, downloads and problems. Default on. | `notify` |
| **Start with the console** (Web) | | Shows whether the service autostarts, and sets it up. See [Installing on PS5](Installing-on-PS5#starting-with-the-console). | |

## Updates

| Setting | Options | What it does | Key |
| --- | --- | --- | --- |
| **Check for updates** / **Install** | | Check now, or install the version it found. | |
| **Install updates automatically** | On / Off | Installs new versions while the app is closed and nothing is being played. Default off. | `update_install` |
| **Release notes** | | What changed in this version. | |

See [Updates](Updates).

## Help

| Setting | What it does |
| --- | --- |
| **Diagnostic bundle** | Gathers logs into a zip for a bug report, with your personal info stripped out. See [Reporting a Bug](Reporting-a-Bug). |

The panel next to Settings also shows your RomM server, who you're signed in as, RomM's version, the web UI address, and whether the service starts with the console.

And if you scroll past the last setting... well, go look.
