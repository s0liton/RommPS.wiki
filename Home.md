<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/banner-dark.svg">
  <img alt="RommPS and RommDeck, the user manual" src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/banner-light.svg">
</picture>

Welcome to the RommPS wiki! Both RommPS and RommDeck have grown a lot since they first released a few months ago, enough that they need a proper manual. This whole thing started because I wanted all my systems unified under RomM, and I never expected it to end up helping so many others get the most out of the very capable PS5. Thanks for trying out my apps, and I hope they keep serving you well.

## What is RommPS?

RommPS is a [RomM](https://romm.app) client for jailbroken PS5 and PS4 consoles. It connects to your RomM server so you can download games, sync saves and save states, grab BIOS and firmware files, and a lot more. **RommDeck** is the same app and sync engine rebuilt for the Steam Deck, and it also runs on other Linux machines, ARM handhelds included.

![RommPS library on the PS5](https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/library.png)

### What it does

- Downloads games for all your platforms into the folders your emulators actually read.
- Installs PS4 and PS5 games from PKG files, exFAT images and game folders.
- Syncs saves, memory cards and save states both ways, in the background, while you play.
- Backs up PS4 and PS5 game saves (encrypted, the way the console keeps them).
- Pulls down the BIOS, firmware and system files your emulators need.
- Ships profiles for pretty much every known emulator and sets up syncing for you.
- Browses your library by platform, collection and favorites.
- Handles multiple console accounts, each linked to its own RomM user, including emulators that have users of their own.
- Has a nice native UI on the console and a web UI for when you're on your phone or computer.
- Launches games straight from the app, with every emulator on the Steam Deck and with RetroArch on the PS5 (early access).

## Where to start

| I want to... | Go to |
| --- | --- |
| Check if my setup is supported | [Requirements](Requirements) |
| Install on a PS5 | [Installing on PS5](Installing-on-PS5) |
| Install on a PS4 | [Installing on PS4](Installing-on-PS4) |
| Install on a Steam Deck or Linux handheld | [Installing on Steam Deck](Installing-on-Steam-Deck) |
| Connect to my RomM server | [Setup Wizard](Setup-Wizard) |
| Understand how my saves are handled | [Save Sync](Save-Sync) |
| See if my emulator is supported | [PS5](PS5-Emulators) · [PS4](PS4-Emulators) · [Steam Deck](Steam-Deck-Emulators) |
| Fix something that's broken | [Troubleshooting](Troubleshooting) |
| Build it or hack on it | [Development](Architecture) |

## Contents

**Getting started**
[Requirements](Requirements) ·
[Installing on PS5](Installing-on-PS5) ·
[Installing on PS4](Installing-on-PS4) ·
[Installing on Steam Deck](Installing-on-Steam-Deck) ·
[Setup Wizard](Setup-Wizard)

**Using the app**
[Getting Around](Getting-Around) ·
[Library and Downloads](Library-and-Downloads) ·
[PS4 and PS5 Games](PS4-and-PS5-Games) ·
[Save Sync](Save-Sync) ·
[Memory Cards and Save States](Memory-Cards-and-Save-States) ·
[BIOS and Firmware](BIOS-and-Firmware) ·
[Playing Games](Playing-Games) ·
[Multiple Users](Multiple-Users) ·
[Web UI](Web-UI) ·
[Settings](Settings) ·
[Updates](Updates)

**Emulators**
[PS5 Emulators](PS5-Emulators) ·
[PS4 Emulators](PS4-Emulators) ·
[Steam Deck Emulators](Steam-Deck-Emulators) ·
[Custom Emulator Profiles](Custom-Emulator-Profiles)

**Help**
[Troubleshooting](Troubleshooting) ·
[FAQ](FAQ) ·
[Reporting a Bug](Reporting-a-Bug)

**Development**
[Architecture](Architecture) ·
[Files and Config](Files-and-Config) ·
[Profile Reference](Profile-Reference) ·
[Building from Source](Building-from-Source) ·
[Contributing](Contributing)

**For the best experience...***
This app is pretty complex in how it interacts with files and folders on your systems to achieve all the neat "moving around" like multiple user support, multiple emulators synced together, etc.. For that reason, I ask that you are **patient** as you use the app. I'm not suggesting you need to wait a minute between each operation, but more so be aware that each time you load, close, or download a game, things are happening in the background to put the game, saves, BIOS files into place. What I mean is...don't be crackhead and:

- Avoid rapid changes between emulators, games, and users. RommPS needs a little bit of time to sync things. It has safeguards, but still.
- Get into the habit of closing games/emulators via the close game menu the console or in-game quit options.
- Don't rely on save states for your everyday saving, and disable those "start from state" features in favor of loading actual saves each time. This is really general advice for any emulation really.
- Avoid manipulating game files and saves in the file system directly.

