Everything builds in Docker, so you don't need to install any console SDKs yourself. Start by cloning [RommPS](https://github.com/s0liton/RommPS). RommDeck builds from that same repo.

## The service

```sh
make host tools       # macOS/Linux dev build, plus tools/release-sign
tools/ps5-build.sh    # PS5 payload, in Docker. Output in build/ps5/
tools/ps4-build.sh    # PS4 payload. Output in build/ps4/
tools/ps4-build.sh ps4-pkg   # plus the PS4 home screen app
```

The host build runs the service on your machine against any RomM server, which is the fastest way to work on the sync engine.

### Make targets

| Target | What |
| --- | --- |
| `host` | Dev build for your machine |
| `ps5`, `ps4`, `steamdeck` | Device payloads (use the Docker wrappers above) |
| `ps4-pkg` | PS4 home screen app |
| `tools` | `release-sign` |
| `unit` | C unit tests |
| `lint`, `format` | clang-tidy / cppcheck and clang-format |
| `deploy PS5_HOST=<ip>` | Send the payload to a PS5 |
| `install PS5_HOST=<ip>`, `install-ps4 PS4_HOST=<ip>` | Install it on the console |
| `deploy-deck DECK_HOST=<ip>` | Swap the service on a Deck over SSH |

Options: `VERSION=x.y.z`, and `NETLOG=1` for a test build that broadcasts its log over UDP (read it with `tools/netlog.py`). Release builds never do that.

## The PS5 app

```sh
tools/ps5-app-build.sh
```

## RommDeck

```sh
tools/deck-build.sh make steamdeck                        # the service, in build/steamdeck/
tools/deck-build.sh bash -c 'cmake -S platform/steamdeck/app -B build/steamdeck/app -G Ninja && cmake --build build/steamdeck/app'
tools/deck-build.sh platform/steamdeck/package.sh 1.0.0   # tarball and AppImage
tools/deck-ci.sh 1.0.0                                    # build, test and package, as CI does
```

The Docker image produces binaries that run on SteamOS.

## Tests

```sh
make unit              # C unit tests
tests/e2e.sh           # end-to-end against a mock RomM server
tests/autostart.sh     # autostart, version checks, HEN folders
tools/deck-build.sh tests/steamdeck.sh          # the service against a RetroDECK layout
tools/deck-build.sh tests/steamdeck_install.sh  # the Deck installer against a fake release
```

The mock RomM server is `tests/mock_romm.py`. CI runs the unit tests, the end-to-end suite and a pile of feature-specific suites (PS2 cards, PS games, favorites, launching, updates, users, autostart) on every push, plus sanitizer and CodeQL builds.

## Docs

`docs/emulators.md` is generated from the `emulators.json` files. Edit those, then:

```sh
tools/emulators-doc.py
```

## Releases

Tags matching `v*` build and publish a release. CI signs each device's manifest with `tools/release-sign`. Emulator presets publish on their own when `platform/*/emulators.json` changes on `main` with a bumped `version`.
