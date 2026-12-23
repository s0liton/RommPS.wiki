The background service runs a web UI on port **8780**. It does everything the native app does, plus a few advanced settings that would be painful with a controller.

| Device | Address |
| --- | --- |
| PS5 / PS4 | `http://<console-ip>:8780` |
| Steam Deck | `http://localhost:8780` on the Deck, or `http://<deck-ip>:8780` from elsewhere |

The console's address is in **Settings**, under *Also on your phone or computer*. On the PS4, the web UI *is* the app.

> [!WARNING]
> The web UI has **no password**. Anyone on your network can open it. It blocks requests coming from other websites, but don't expose port 8780 to the internet. If you need remote access, use a VPN.

## Pages

| Page | What's there |
| --- | --- |
| **Status** | Sync now, stats, conflicts, recent syncs, the activity log (filter by saves, states or problems), and every tracked save and state. Also flags saves in the wrong folder and games RomM couldn't find. |
| **Library** | Same library as the app, plus a grid or table view, a letter ribbon, and **Download BIOS** per platform. Games have Play, Download, Remove, a favorites heart and a save history (clock icon) with restore buttons. |
| **Downloads** | Games on the device. |
| **Queue** | Downloads in progress. |
| **Settings** | Everything from the app, plus the web-only settings below. |
| **Log** | The service log, and the **Diagnostic bundle** button. |

## Web-only settings

These only exist in the web UI:

- **Verify TLS certificate**, and **Client certificate (mTLS)**. See [Setup Wizard](Setup-Wizard#client-certificates-mtls).
- **FPKGi feed URLs** for PS4 and PS5 packages.
- **Custom sync timing.** See [Save Sync](Save-Sync#when-it-syncs).
- **Device name** (how this device shows up in RomM), **Versions kept on RomM per save**, **RomM save slot**, **Local backups per save**.
- **PlayStation 2 memory cards:** shared or one per game, with **Restore from RomM** on each card.
- **Folders on this console:** every folder each emulator uses.
- **Emulator profiles:** a JSON editor for writing your own. See [Custom Emulator Profiles](Custom-Emulator-Profiles).
- **Start with the console:** autostart status, and a button to set it up.

All of them are listed in [Settings](Settings).

## Themes

The web UI has two themes, **Acrylic** (default) and **Classic**. The native app has a lot more.
