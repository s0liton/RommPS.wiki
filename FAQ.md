**Does RommPS work on a PS5 that isn't jailbroken?**
No. It's homebrew, so it needs a jailbroken console.

**What's the difference between RommPS and RommDeck?**
They're the same app with the same sync engine, just on different devices. RommPS is for the PS4 and PS5, RommDeck is for the Steam Deck and other Linux machines. A save made in one loads in the other, as long as the emulators share a save format.

**Do I need the app open for syncing to work?**
No, the background service takes care of that. On the PS5 it starts with your HEN (etaHEN or onionHEN), on the PS4 with GoldHEN's AutoRun, and on the Deck with your session.

**Why are RommPS and RommDeck different repositories? Why are ARM builds under RommDeck? What the hell is the matter with you?**
Yes, I know.. The project started with a focus on getting RomM features into the PS5. Then I was asked to build for the PS4, and then I realized the options for RomM clients on the Steam Deck weren't great or complete...you get the idea. RommPS, RommDeck, and the ARM variants are all built on a core codebase which makes up the actual app functionality, logic, and capabilities. Each client is implemented by a platform codebase that builds out the necessary features for that particular hardware. Modularity was the goal from the beginning, but then I wanted to differentiate between clients and had already undergone a name change.

Anyway, the answer is: Branding and Separation that I now am regretting. By some luck, I've gotten highly positive feedback on the app and how it's designed, which makes me want to release the same "winning" codebase for many more clients. In the somewhat near future, I hope to re-unify the codebases back into a single project, with a single name, building all kinds of clients.

**Can I use RomM just for games, without save sync?**
Yes. Turn off **Settings > Save sync**, or switch it off during setup.

**Will it overwrite my existing saves?**
Not silently. A save RommPS has never synced won't replace one on RomM based on its timestamp, and nothing local gets replaced without a backup being taken first. I'd still back up your saves before the first sync, though. See [Save Sync](Save-Sync).

**Why don't my save states sync between devices?**
By default states only back up, they don't come down. Even in *Back up and restore* mode, a state only comes down to an emulator that can load it. States from different emulators (or versions) usually don't load in each other. See [Save states](Memory-Cards-and-Save-States#save-states).

**Can PS2 saves go between the PS5 and my PC/Deck?**
Yes. Per-game cards use the same format as Argosy and RomM's own tools, and shared cards sync whole between devices that use them (RomM 5.3+). See [Memory cards](Memory-Cards-and-Save-States#memory-cards).

**Does it work with RomM's other clients, like Argosy?**
Yes. RommPS sticks to RomM's own API and save formats, and leaves other devices' save slots alone.

**Does it support game ports, like the ones showing up on the PS5?**
Not right now. Every port handles saves differently, and working each one out is a lot of effort.

**My emulator isn't supported. What now?**
[Set it up manually](Custom-Emulator-Profiles), and [request a profile](Contributing) so everyone gets it.

**Is the web UI safe to expose to the internet?**
No, it doesn't have a password. Keep it on your local network, or use a VPN.

**Does it phone home?**
It only talks to your RomM server, plus GitHub to check for app and emulator profile updates.

**How do I move to a new RomM server address?**
**Settings > Server connection > Address.** It checks it's the same server and keeps your pairing.

**Where are my local backups?**
`/data/romm-sync/backups` on a console, `~/.local/share/romm-sync/backups` on the Deck.
