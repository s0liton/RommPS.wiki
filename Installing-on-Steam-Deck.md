RommDeck is RommPS for the Steam Deck. It's the same app and sync engine, rebuilt for a 1280x800 screen and a controller in your hands. It works with RetroDECK, EmuDeck, and whatever emulators you installed yourself, all at once if that's your thing.

![RommDeck on the Steam Deck](https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/steamdeck-library.png)

Downloads live on the [RommDeck releases page](https://github.com/s0liton/RommDeck/releases). Do the install in **Desktop Mode**, then pick one of the options below.

## Option 1: Installer (recommended)

1. Download [`RommDeck-Installer.desktop`](https://github.com/s0liton/RommDeck/releases/latest/download/RommDeck-Installer.desktop).
2. Double-click it and let KDE run it when it asks.

It installs the latest RommDeck as `~/Applications/RommDeck.AppImage`, checks it against the release's `SHA256SUMS`, sets up the background service, adds a menu entry and adds a Steam shortcut with artwork. Steam restarts to pick up the shortcut, and it asks before doing that.

Run the installer again any time to **Update** or **Uninstall**.

## Option 2: AppImage

1. Download `RommDeck-<version>-x86_64.AppImage`.
2. Right-click it, **Properties > Permissions**, tick **Is executable** (or `chmod +x` it).
3. Run it. The first launch installs the background service and starts it.

To get it into Game Mode, pick **Add RommDeck to Steam** in the setup wizard's last step.

## Option 3: Tarball

1. Download `rommdeck-<version>-x86_64.tar.gz` and extract it.
2. From the extracted folder, in a terminal:
   ```sh
   ./install.sh --steam
   ```

This puts RommDeck in `~/.local/share/rommdeck` and adds it to the Desktop Mode menu. With `--steam` it also adds it to your Steam library with artwork. Steam closes for a moment while the shortcut is written, because that's the only way Steam lets anyone touch that file.

## Linux ARM handhelds

Every release also has an `aarch64` build (`RommDeck-<version>-aarch64.AppImage`, plus a matching tarball) for ARM handhelds running desktop Linux. The installer picks it automatically on those machines.

Consider it a bonus. CI builds and tests it, but I don't own an ARM handheld myself. It was first confirmed working on an AYN Odin 3. A few things to know:

- The app needs desktop OpenGL, which on these devices usually means Mesa's Zink.
- The built-in emulator profiles assume the Deck's usual suspects. Bring your own [custom profiles](Custom-Emulator-Profiles) for anything else.
- If it breaks, [open an issue](https://github.com/s0liton/RommPS/issues) saying what broke and on what device.

## How it runs

The background service is a systemd user service called `romm-sync.service`. It starts with your session in both Game Mode and Desktop Mode, and restarts itself if it crashes. The app is just a window into it, so closing the app doesn't stop syncing. Only one copy of the app opens at a time, so launching it again just brings the open one forward.

```sh
systemctl --user status romm-sync     # is it running?
journalctl --user -u romm-sync -f     # what's it doing?
```

Settings and pairing live in `~/.local/share/romm-sync`. The [Web UI](Web-UI) is at `http://localhost:8780` on the Deck, or `http://<deck-ip>:8780` from another device.

## Updating

RommDeck can update itself, see [Updates](Updates). By hand:

- **Installer:** run it again and pick **Update**.
- **AppImage:** download the new one and run it. It updates the background service on launch.
- **Tarball:** extract the new one and run `./install.sh` again.

Your settings and pairing stay put in all three cases.

## Uninstalling

Run the installer and pick **Uninstall**. It asks before removing your settings and pairing.

By hand:

```sh
pkill -x rommdeck                   # close the app first, or it starts the service again
systemctl --user disable --now romm-sync
rm -rf ~/.local/share/rommdeck ~/.local/share/applications/rommdeck.desktop \
       ~/.config/systemd/user/romm-sync.service ~/Applications/RommDeck.AppImage
systemctl --user daemon-reload
rm -rf ~/.local/share/romm-sync     # settings and pairing too, if you're done for good
```

Remove the Steam shortcut from your library by hand.

Next: [Setup Wizard](Setup-Wizard).
