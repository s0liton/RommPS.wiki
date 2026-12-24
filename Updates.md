RommPS and RommDeck update themselves from GitHub releases. The homebrew stores still work too, so use whichever you like.

## How it works

- The app looks for a new version on its own (at launch, and about once a day). Pre-releases are never picked up.
- **Settings > Updates** shows your version and either **Check for updates** or **Install** with the new version number.
- Turn on **Install updates automatically** and it installs by itself, but only while the app is closed and nothing is being played.
- Either way, an install waits until no game is running, nothing is syncing and no downloads are active.
- A failed automatic install waits a day before trying again.

After an update, **What's new** pops up once. You can read it again any time in **Settings > Updates > Release notes**.

## Per device

| Device | What gets updated | When the new version runs |
| --- | --- | --- |
| PS5 | The app folder (`PPSA76677`), which carries the service | Next time you open it. An interrupted update picks up where it left off. |
| PS4 | The payload in `/data/payloads/` | With the next jailbreak |
| Steam Deck / Linux | The AppImage, wherever you keep it | Next time you open RommDeck |

On the Deck you can also update by hand. See [Installing on Steam Deck](Installing-on-Steam-Deck#updating).

## Are updates safe?

Every release is signed. Before installing anything, the app checks the release's signature and the file's checksum, and refuses anything that doesn't match. The homebrew stores also check every download against the release's checksum.

## Emulator profiles update separately

Emulator profiles (presets) update straight from GitHub, without a new app version. That's how support for a new emulator can show up the same week the emulator does. They're signed too. Some emulators need a real code change though, and those come with the next app release.

## Dev builds

There's usually a development pre-release on the [releases page](https://github.com/s0liton/RommPS/releases) with the upcoming version's features. It's the bleeding edge. It compiles and it passed the tests, and that's about all I'll promise. Pre-releases are never installed automatically, so you have to grab them yourself.
