Found a bug? Help me find it too.

## 1. Make it happen again

If you can, reproduce the problem right before grabbing logs. Logs rotate, and the useful part might be gone otherwise.

## 2. Grab a diagnostic bundle

**Settings > Diagnostic bundle** in the app, or the **Diagnostic bundle** button on the web UI's **Log** page.

It saves a zip to the data folder (and to a USB drive if one's plugged in) and tells you where it went. The newest 3 bundles are kept.

What's inside:

- A report with the service status, autostart, update state and your settings
- The service log, the previous one, the sync log and the boot log
- Which emulators were found and how they're set up
- The emulators' own log files

What's **not** inside: your RomM token, server address, usernames, account and device names, certificate password, IP and MAC addresses, and email addresses. They're all swapped for placeholders like `<server>` and `<token>` before the zip is written.

## 3. Open an issue

[Open a bug report](https://github.com/s0liton/RommPS/issues/new?template=bug_report.md) on the RommPS repo, for RommDeck bugs too. Include:

- What you did, what you expected, and what happened
- Which device, and for a console, the firmware version and model (e.g. 12.70, CFI-1215A)
- The RommPS/RommDeck version
- Your RomM version
- Which emulator, if it's about a game or save
- The diagnostic bundle
