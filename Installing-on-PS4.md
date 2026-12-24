> [!WARNING]
> PS4 support is **experimental**. It works and people use it, but it gets less testing than the PS5 and the Deck.

On the PS4 there is no native app UI. The home screen app installs the background service and then shows you the [Web UI](Web-UI). The service is what syncs, and it keeps running whether the app is open or not.

## Requirements

- GoldHEN **2.4b18.5 or newer**. Its payload menu is what runs ELF payloads.
- Firmware 13.52, 14.00 and 14.02 are known to work.
- The console's date and time must be set, or HTTPS won't work. GoldHEN can keep the clock updated for you.

## Install

1. Download `romm-sync-ps4.pkg` from the [latest release](https://github.com/s0liton/RommPS/releases/latest) and install it with your package installer.
2. Open **RommPS** from the home screen. It copies its payload, `romm-sync-ps4.elf`, to `/data/payloads/`.
3. Open **GoldHEN Settings > Payloader**, pick `romm-sync-ps4.elf` and run it.
4. While you're in there, add it to the **AutoRun** queue so it starts with every jailbreak.
5. Open **RommPS** again. It shows the web UI, and the [Setup Wizard](Setup-Wizard) starts.

You can also reach the web UI from any other device at `http://<ps4-ip>:8780`, which is a lot nicer for typing in a server address.

### Without the package

Copy `romm-sync-ps4.elf` to `/data/payloads/` yourself (GoldHEN's FTP server works), then follow steps 3 to 5.

> [!CAUTION]
> Don't send the payload to GoldHEN's network loader on port **9090**. GoldHEN 2.4 crashes on ELFs sent there. Use the Payloader menu.

## Updates on the PS4

New versions replace the payload in `/data/payloads/`, and the new version starts with the **next jailbreak**. See [Updates](Updates).

## What's different from the PS5

- No native app, only the [Web UI](Web-UI).
- No [Play](Playing-Games) button.
- No PS4/PS5 game downloads through the "PS4 and PS5 games" profile.
- Its own emulator list. See [PS4 Emulators](PS4-Emulators).

Next: [Setup Wizard](Setup-Wizard).
