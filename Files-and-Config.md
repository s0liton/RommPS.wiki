Where RommPS keeps things on disk, and the `config.json` keys you can edit by hand.

## The data folder

| Device | Path |
| --- | --- |
| PS5 / PS4 | `/data/romm-sync` |
| Steam Deck / Linux | `$XDG_DATA_HOME/romm-sync`, else `~/.local/share/romm-sync`. The `ROMM_SYNC_DATA` environment variable overrides it. |

What's inside:

| Path | What it is |
| --- | --- |
| `config.json` | Settings, pairing token, emulator profiles |
| `state.json` | The sync database: games, saves, states, memory cards, conflicts, history |
| `events.json` | The activity log |
| `romm-sync.log` | Service log. Rotated to `romm-sync.log.1` at startup once it passes 512 KB. |
| `boot.log` | Startup log. The PS4 also has `launcher.log` from the home screen app. |
| `client.p12` | Your mTLS client certificate, if you set one in the web UI |
| `backups/<rom id>/<file>.<timestamp>` | Local copies taken before a save was replaced |
| `presets/` | Downloaded emulator presets (`current.json`, `previous.json`) |
| `cache/assets/` | Cover cache. Capped at 2 GB on consoles, oldest files pruned first. |
| `diagnostics/` | The last 3 diagnostic bundles |
| `users/` | [Multiple Users](Multiple-Users): saves put away per account, the swap journal, and set-aside files in `kept/` |

Other places:

| Path | What it is |
| --- | --- |
| `/data/homebrew/PPSA76677` | The PS5 app |
| `/data/etaHEN/payloads/romm-sync.elf` | PS5 autostart copy (plus `.auto_start`). Mirrored to `/data/OnionHEN/payloads/`. |
| `/data/payloads/romm-sync-ps4.elf` | PS4 payload |
| `~/Applications/RommDeck.AppImage` | RommDeck, when installed with the installer |
| `~/.local/share/rommdeck/` | RommDeck tarball install and the service binary |
| `~/.config/systemd/user/romm-sync.service` | RommDeck's service unit |

## Editing config.json

> [!WARNING]
> Stop the service before editing, or it may write over your changes. On the Deck: `systemctl --user stop romm-sync`. On a console, the easy way is to use the [Web UI](Web-UI) instead, which covers almost all of these.

| Key | Default | What it does |
| --- | --- | --- |
| `server_url` | | RomM's address. A trailing `/` is stripped. |
| `device_name` | `""` | Name in RomM. Empty follows the device's name. |
| `tls_verify` | `true` | Verify the server's certificate. |
| `client_cert` | | mTLS certificate, relative to the data folder or absolute. |
| `client_cert_password` | | Its password. |
| `web_port` | `8780` | Web UI and API port. |
| `save_sync` | `true` | Off means games only. |
| `sync_interval_min` | `15` | Periodic sync. `0` turns it off. |
| `sync_on_change` | `true` | Upload as soon as a save changes. |
| `sync_on_game_start` | `true` | Download new saves when a game starts. |
| `sync_on_game_exit` | `true` | Sync when a game closes. |
| `exit_delay_sec` | `5` | How long after a game closes to sync. |
| `states` | `"upload"` | `"off"`, `"upload"` or `"sync"`. |
| `conflict_policy` | `"ask"` | `"ask"`, `"newest"`, `"local"` or `"server"`. |
| `slot` | `"autosave"` | RomM save slot. |
| `server_versions` | `10` | Versions RomM keeps per save, 0 to 100. 0 keeps all. |
| `keep_backups` | `5` | Local backups per save. |
| `ps2_cards` | | `"shared"` or `"per_game"`. |
| `download_concurrency` | `3` | 1 to 8. |
| `notify` | `true` | Notifications. |
| `update_check` | `true` | Look for app updates. |
| `update_install` | `false` | Install them automatically. |
| `esde_media` | `true` | ES-DE artwork (Deck). |
| `ui_theme` | `"acrylic"` | Web UI theme. |
| `profiles` | | Emulator profiles. See [Profile Reference](Profile-Reference). |
| `reset_profiles` | | Set to `true` to throw away custom profiles on the next start. |

Leave these alone, the app manages them: `token`, `device_id`, `user_id`, `client_device_identifier`, `users`, `players`, `multi_user`, `setup_complete`.

## Ports

| Port | What |
| --- | --- |
| `8780` | Web UI and JSON API, on every interface. No authentication, but requests from other websites are refused. |
| `9021` | The HEN's ELF loader on the PS5. RommPS uses it on loopback to restart the service after an update. |
