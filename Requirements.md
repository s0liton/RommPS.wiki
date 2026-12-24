## You need

- **A RomM server**, version 5.2.0 or newer. Older versions might work, but I don't test them. Some features need newer ones:
  - Shared memory cards (PS2, Dreamcast, Saturn) sync through RomM's memory card API, which landed in **5.3.0**.
- **One of these devices:**

| Device | App | Status | Notes |
| --- | --- | --- | --- |
| PS5 | RommPS | Stable | Any jailbroken firmware with a working HEN. etaHEN or onionHEN is recommended so the service starts on its own. |
| PS4 | RommPS | Experimental | GoldHEN 2.4b18.5 or newer. There's no native app, so everything happens in the [Web UI](Web-UI). |
| Steam Deck | RommDeck | Stable | SteamOS, Game Mode and Desktop Mode. Any other x86_64 Linux works too. |
| Linux ARM handhelds | RommDeck (aarch64) | Bonus build | Tested by others on an AYN Odin 3. Needs desktop OpenGL (usually Mesa's Zink). |

- **Your emulators.** RommPS doesn't install emulators for you. Install the ones you want first, then RommPS finds them during setup. See [PS5](PS5-Emulators), [PS4](PS4-Emulators) and [Steam Deck](Steam-Deck-Emulators) emulators for what's supported.
- **A correct date and time on the device.** HTTPS and save timestamps both depend on it. If the clock is off, RommPS refuses to sync and tells you why.

## Good to have

- **A backup of your saves before the first sync.** RommPS keeps local copies before it replaces anything, but your own backup is the one you can trust no matter what. Copy your emulator save folders to a computer or USB drive.
- **A RomM account per person** if more than one person plays on the device. See [Multiple Users](Multiple-Users).
- **ShadowMountPlus** on the PS5 if you want to download PS4/PS5 games as exFAT images or folders. See [PS4 and PS5 Games](PS4-and-PS5-Games).

> [!NOTE]
> On the PS5, RommPS can only reach emulators that are **not sandboxed**. Some emulators need a separate helper payload to break out of their sandbox. If an emulator's games or saves never show up, check that you followed its install instructions to the letter.

Next: install it on your [PS5](Installing-on-PS5), [PS4](Installing-on-PS4) or [Steam Deck](Installing-on-Steam-Deck).
