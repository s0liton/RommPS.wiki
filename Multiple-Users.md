More than one person plays on your console? RommPS can link each console account to its own RomM user, so everybody's saves stay their own.

> [!NOTE]
> This is for consoles with several accounts. The Steam Deck has one user, so RommDeck doesn't show it.

## How it works

- **It switches on by itself** the first time a second account signs in on the console. With one account, nothing changes and you'll never see any of this.
- **Whoever is signed in is the active user.** Their saves are in the emulators, and they sync with their RomM user.
- **When someone else signs in**, RommPS swaps saves in and out of the emulators so each person sees their own.
- **The swap waits until every emulator is closed**, so a save never gets yanked out from under a running game.
- The saves that were already on the console stay with the first account.

Nothing gets deleted during a swap. Saves that aren't in use are put away in the data folder, and anything that's in the way gets set aside instead of overwritten. If the console dies halfway through a swap, RommPS picks it up again on the next start.

## Setting it up

Go to **Settings > Manage Users**. Each console account is listed with its RomM user, or a note saying it doesn't have one yet.

- **Link a RomM user:** pick an account, then pair it. You'll get the same code/QR flow as the [Setup Wizard](Setup-Wizard#2-approve-the-device-in-romm). Sign in to RomM **as that person** when you enter the code.
- **Unlink:** removes the account's link and the saves RommPS put away for it. If it's the account playing right now, the saves in the emulators stay. Press twice to confirm.

An account without a RomM user is fine. Its saves are kept apart from everyone else's. They just don't sync anywhere.

> [!IMPORTANT]
> Nothing syncs unless the saves on the console, the sync records and the pairing all belong to the same person. If you see *This pairing belongs to another RomM user, so nothing synced*, the account in front is paired as someone else. Fix the link in Manage Users.

## Emulators with their own users

Some emulators have accounts of their own, namely the Switch emulators (ProsperoEden, EglantinePS5, Mariachii, PS5-ECAM) and the Xbox 360 ones. Under **Manage Users > Accounts in emulators**, you can say which emulator account belongs to which console account. Linking a profile means that person's saves sync from that emulator account.

By default, RommPS uses the emulator's **first** user, mapped to the first console account.

Emulators that keep one set of saves for everybody can't tell people apart. Those only sync the first account's saves, and RommPS says so.
