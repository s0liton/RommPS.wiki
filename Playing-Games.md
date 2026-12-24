You can now start games straight from RommPS and RommDeck. This is a nice and clean experience eliminating the need for another frontend like ES-DE.

## Steam Deck

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-game-details.png" width="720" alt="A game's details, with Play at the top">

Every emulator RommDeck knows about can be launched.

1. Open a game in the Library.
2. On **Play**, use left/right to pick the emulator, if you have more than one for that system. Games with several versions or discs get their own pickers too.
3. Press **A**.

RommDeck pulls the game's latest saves first (it waits up to 25 seconds for that), starts the emulator fullscreen, and comes back when you quit. In Game Mode it all runs as one Steam game, so your controller layout stays put.

It uses the same command lines ES-DE does, for Flatpaks, AppImages and RetroDECK alike.

A couple of exceptions:

- **shadPS4** needs a `.pkg` game installed in shadPS4 first.
- **Vita3K** games need to be installed in Vita3K once (**File > Install**). RommDeck tells you.

## PS5

> [!NOTE]
> Early access. On the PS5, only **RetroArch** can be handed a game to open.

You need a RetroArch build new enough to accept a game on launch. mihawk-99's RetroArch 4.7.0 beta 4 and newer works. An older one shows *too old to be handed a game*.

Pick **Play** on a game, same as the Deck. RommPS closes whatever app is in front, grabs the latest save, starts RetroArch with the right core and game, and comes back when you close it. Someone needs to be signed in on the console.

The PS4 doesn't support Play.

## Which emulator it picks

When there's more than one emulator for a game, the default is:

1. The one you used last for that game.
2. Otherwise, the one with the newest save.
3. Otherwise, the system's main emulator.

You can always change it with left/right before you press Play.

## From the web UI

The [Web UI](Web-UI) also has a **Play** button on each game, which starts it on the device. It's good for when you're lazy and the controller is across the room.
