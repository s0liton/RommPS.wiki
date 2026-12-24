Start here when something's off. Most problems show up in one of three places: the status dot in the top bar, **Home > Activity**, or the web UI's **Log** page. If none of this helps, [report a bug](Reporting-a-Bug).

**Jump to:** [Connection](#connection) · [Pairing](#pairing) · [Saves](#saves) · [Downloads](#downloads) · [Emulators](#emulators) · [Background service](#background-service) · [Play](#play)

## Connection

<details>
<summary><b>"RomM at X isn't answering"</b></summary>

RommPS can't reach the server at all.

- Open the server address in a browser on another device on the same network. If that fails too, it's the server or the network.
- Check the address in **Settings > Server connection**, including `http` vs `https` and the port.
- If RomM moved to a new address or port, just change it there. Pairing is kept.

RommPS keeps retrying on its own (at a polite pace) and picks back up once the server is back.
</details>

<details>
<summary><b>"X answers, but not as RomM"</b></summary>

There's something at that address, but it isn't RomM. Usually it's the wrong port, or a reverse proxy sending the request somewhere else (a login page, a different app). Use the address you'd type in a browser to get to RomM's own page.
</details>

<details>
<summary><b>"This console isn't connected to a network"</b></summary>

Check the console's network settings.
</details>

<details>
<summary><b>"The date and time aren't set"</b></summary>

The device clock is before 2020, which breaks HTTPS and save timestamps. Set the date and time in the console's settings. On the PS4, GoldHEN can keep the clock updated for you.
</details>

<details>
<summary><b>Certificate errors: "certificate required", "bad certificate", "unknown ca", "expired"</b></summary>

- **Certificate required:** your reverse proxy wants a client certificate. See [Client certificates (mTLS)](Setup-Wizard#client-certificates-mtls).
- **Bad certificate / the client certificate can't be used:** wrong password, or an old RC2-encrypted `.p12`. [Re-export it with AES](Setup-Wizard#old-certificates-wont-load).
- **Unknown CA:** a self-signed server certificate. Turn off **Verify TLS certificate** (Triangle on the server screen, or the web UI).
- **Expired:** renew the certificate.
</details>

## Pairing

<details>
<summary><b>"RomM signed this console out"</b></summary>

The token was revoked or expired on the RomM side. Go to **Settings > Server connection > Pair again**. You won't lose anything on the device.
</details>

<details>
<summary><b>Favorites or collections are missing</b></summary>

If you paired before 1.4.0 (collections) or 1.5.0 (favorites), RomM didn't give RommPS permission for them. Running **Settings > Server connection > Pair again** once fixes that.
</details>

<details>
<summary><b>"This pairing belongs to another RomM user, so nothing synced"</b></summary>

The console account in front is paired as a different RomM user than the saves belong to. Fix the link in **Settings > Manage Users**. See [Multiple Users](Multiple-Users).
</details>

## Saves

<details>
<summary><b>A save didn't come down</b></summary>

Check these in order:

1. **Is the game running?** New saves wait until the emulator closes.
2. **Is it a conflict?** Look at **Home > Conflicts**.
3. **Is it a save state?** States only come down in *Back up and restore* mode, and only to an emulator that can load them. See [Save states](Memory-Cards-and-Save-States#save-states).
4. **Does the emulator need to run the game once first?** Ryujinx, Vita3K and PS4/PS5 games need that. RommPS tells you in the activity log.
5. **Is sync off for that system?** Check its **Sync** setting in Configure Emulators.
</details>

<details>
<summary><b>I got a conflict I didn't expect</b></summary>

Probably the [first-sync rule](Save-Sync#the-first-sync-rule). A save RommPS never synced before won't replace one on RomM just because it's newer. Pick the right one in **Home > Conflicts**. The other is backed up either way.
</details>

<details>
<summary><b>I picked the wrong save in a conflict</b></summary>

No problem. Open the game, **Saves and states**, and restore the version you wanted. If the one you lost was the device's copy, it's in the data folder under `backups/`. See [Local backups](Save-Sync#local-backups).
</details>

<details>
<summary><b>"Its save is over RomM's upload limit"</b></summary>

The save is bigger than your server's `MAX_ASSET_UPLOAD_SIZE_BYTES`. Raise it in RomM's environment and restart RomM. Big Switch saves are the usual suspect.
</details>

<details>
<summary><b>PS2 saves aren't showing up in the emulator</b></summary>

Check which memory card mode PS2 is in (web UI, **Settings > PlayStation 2 memory cards**). With one card per game, each game has to be set to use its own card. RommPS does that for PS5SX2, but in Crux2 and PCSX2 it follows the emulator's own setting. See [Memory cards](Memory-Cards-and-Save-States#memory-cards).
</details>

<details>
<summary><b>The web UI says some saves are in the wrong folder</b></summary>

RommPS found saves where the emulator doesn't look for them (often after changing emulator versions or folder layouts). Press **Move** on the Status page.
</details>

## Downloads

<details>
<summary><b>"This download is archived. Decompress it on your RomM server first."</b></summary>

RommPS doesn't unpack `.rar` files, or any archive for Switch games. Extract it on the server and rescan the platform in RomM.
</details>

<details>
<summary><b>"No emulator for this platform"</b></summary>

No emulator is set for that system. Turn one on in **Settings > Configure Emulators**, or [set it up manually](Custom-Emulator-Profiles).
</details>

<details>
<summary><b>"It needs ShadowMountPlus to show up"</b></summary>

The PS4/PS5 game downloaded as an image or folder, which needs ShadowMountPlus to show on the home screen. See [PS4 and PS5 Games](PS4-and-PS5-Games).
</details>

<details>
<summary><b>A game says it's still being matched</b></summary>

Right after pairing again, RommPS re-matches your games against RomM. Downloads of a game you already have wait until that's done, so you don't end up with two copies. Give it a moment.
</details>

<details>
<summary><b>A game was renamed or moved on the server</b></summary>

RommPS finds the new entry on its own when a game was rescanned, merged or recreated in RomM. If it can't, the web UI's Status page lists it under *Games not found in RomM* with a **Try again** button.
</details>

## Emulators

<details>
<summary><b>My emulator isn't detected</b></summary>

- On the PS5, make sure it isn't sandboxed and that you followed its install steps (some need a helper payload).
- Open it once. Several emulators only create their folders on first run.
- Check it's in the [supported list](PS5-Emulators). If not, [set it up manually](Custom-Emulator-Profiles) and [request a profile](Contributing).
</details>

<details>
<summary><b>"No Switch user in X yet: open X once"</b></summary>

The Switch emulator hasn't created a user profile yet. Open it once, let it set up, and close it.
</details>

<details>
<summary><b>A Flatpak emulator on the Deck can't see the SD card</b></summary>

Some Flathub Flatpaks only see your home folder. Grant access with Flatseal or `flatpak override --user --filesystem=/run/media <app id>`, or leave it and let RommDeck keep that emulator's games inside its own folder.
</details>

## Background service

<details>
<summary><b>PS5: syncing doesn't start until I open the app</b></summary>

You don't have a HEN that RommPS can autostart with. Check **Settings**, *Starts with the console*. With etaHEN or onionHEN, opening RommPS once sets it up.
</details>

<details>
<summary><b>PS4: the app says the service isn't running</b></summary>

Run `romm-sync-ps4.elf` from **GoldHEN Settings > Payloader**, and add it to AutoRun. Don't send it to port 9090. See [Installing on PS4](Installing-on-PS4).
</details>

<details>
<summary><b>Steam Deck: is the service running?</b></summary>

```sh
systemctl --user status romm-sync
journalctl --user -u romm-sync -f
```

If it's stopped, `systemctl --user restart romm-sync`, or just open RommDeck, which starts it.
</details>

## Play

<details>
<summary><b>PS5: "only RetroArch can be handed a game"</b></summary>

On the PS5, Play only works with RetroArch for now. See [Playing Games](Playing-Games).
</details>

<details>
<summary><b>PS5: RetroArch is "too old to be handed a game"</b></summary>

Update RetroArch to mihawk-99's 4.7.0 beta 4 or newer.
</details>

<details>
<summary><b>PS5: "nobody is signed in on the console"</b></summary>

Sign in to a console account first, since RetroArch has to run as someone.
</details>
