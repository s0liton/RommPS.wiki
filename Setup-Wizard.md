The setup wizard runs the first time you open RommPS (or RommDeck, or the web UI). It takes five steps. You can do it on the console with a controller, or in the [Web UI](Web-UI) from a phone or computer if you'd rather type on a real keyboard.

> [!IMPORTANT]
> **Back up your saves before the first sync.** Copy your emulator save folders to a computer or USB drive. RommPS keeps a local copy before it replaces any file, but your own backup is the safest option.
>
> On the Deck, that means RetroDECK's `saves` and `states` folders, EmuDeck's `Emulation/saves` and `Emulation/storage`, and any standalone emulator's save folders.

## 1. Connect to your RomM server

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-setup-1-server.png" width="720" alt="Step 1, connecting to the RomM server">

Enter your server's address, including the port if it has one:

```
http://192.168.1.20:8080
https://romm.example.com
```

Press **R2** (on the Deck, the button shown on screen) to connect.

- **TLS verification** is on by default. If your server uses a self-signed certificate, toggle it off with **Triangle** (**Y** on the Deck).
- If your reverse proxy wants a **client certificate**, set that up first. See [Client certificates (mTLS)](#client-certificates-mtls) below.

## 2. Approve the device in RomM

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-setup-2-approve.png" width="720" alt="Step 2, approving the device in RomM">

RommPS uses RomM's device pairing, so you never type your RomM password into the console. The screen shows a web address, a QR code and a short code.

1. On your phone or computer, scan the QR code or open the address.
2. Sign in to RomM.
3. Enter the code shown on the console.

The wizard moves on by itself once RomM approves it.

If you'd rather use a pairing code, the web UI also offers *Use a pairing code instead*. Create one in RomM under **Profile > Client API Tokens** and paste it in.

If more than one person uses the console, the wizard first asks *whose* saves are on it, and then asks each person to sign in to RomM as themselves. See [Multiple Users](Multiple-Users).

## 3. Your emulators

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-setup-3-emulators.png" width="720" alt="Step 3, the emulators found on the device">

RommPS looks for every emulator it knows and lists them by system. For each system you can set:

| Option | What it does |
| --- | --- |
| **Emulator** | The main emulator for that system. Games download into its folder. |
| **Also in...** | Extra emulators for the same system. They see the same games without a second copy. |
| **Sync** | *Saves and states*, *Saves*, or *Off*. |
| **Folders** | *Preset* uses the built-in paths. *Manual* lets you pick folders yourself. |
| **Memory cards** | PS2 only: *Shared, synced* or *One per game*. See [Memory Cards and Save States](Memory-Cards-and-Save-States). |

Systems with no built-in profile get a **Set up manually** option, where you pick the games, saves and BIOS folders yourself.

> [!TIP]
> Didn't install an emulator until after setup? RommPS notices new ones and tells you once. Turn them on in **Settings > Configure Emulators**.

## 4. Before the first sync

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-setup-4-preview.png" width="720" alt="Step 4, the preview of the first sync">

This step shows you what the first sync is going to do before it actually does it:

| Tile | Meaning |
| --- | --- |
| Games here | Games already on the device that matched something in RomM |
| Saves here | Save files RommPS found |
| To upload | Saves only on this device |
| To download | Saves only on RomM |
| Changed on both | Saves that differ on both sides. These become [conflicts](Save-Sync#conflicts) for you to settle. |
| In sync | Already identical |

Two toggles here:

- **Sync saves with RomM.** Turn it off if you only want RomM for games. You can turn it on later in [Settings](Settings).
- **My saves are backed up.** You have to switch this on to continue. Yes, I'm making you promise.

## 5. When to sync

<img src="https://raw.githubusercontent.com/wiki/s0liton/RommPS/images/deck-setup-5-when.png" width="720" alt="Step 5, conflict and sync options">

Pick how conflicts get resolved and when syncing happens. The defaults (*Ask me* and *Automatically*) are what most people want. Every option is explained in [Save Sync](Save-Sync#when-it-syncs).

On the Deck, this step also has **Add RommDeck to Steam**, which adds the Game Mode shortcut and restarts Steam.

Press **Finish and sync**, and you're done.

## Changing things later

You don't need to run the wizard again for anything:

- **New server address or port:** Settings > Server connection > Address. RommPS checks it's really the same server, keeps the pairing and doesn't match everything again.
- **Pair again** (needed once for favorites and collections if you paired on an older version): Settings > Server connection > Pair again.
- **Unpair:** Settings > Server connection > Unpair. Press it twice. Files on the device are kept.
- **Emulators:** Settings > Configure Emulators.

## Client certificates (mTLS)

If your RomM server sits behind a reverse proxy that asks for a client certificate (Traefik, Pangolin, nginx, Caddy and friends), give RommPS that certificate as a PKCS#12 file (`.p12` or `.pfx`) **before** you connect.

**In the web UI:** in the first setup step, open *Client certificate (mTLS)*, pick the file, enter its password and choose *Use this certificate*. Later it's under Settings > RomM. RommPS checks the file and password right away, and shows whose certificate it is and when it expires.

**By hand:** copy the file into the data folder (`/data/romm-sync/` on a console, `~/.local/share/romm-sync/` on the Deck), add these to `config.json`, and restart the service. The path can be relative to the data folder or absolute.

```json
"client_cert": "client.p12",
"client_cert_password": "your password"
```

### Old certificates won't load

Older `.p12` files encrypted with RC2 (OpenSSL 1.x's default, and older Windows exports) can't be read on the PS5. Export yours again with AES:

```sh
openssl pkcs12 -in old.p12 -nodes -legacy -out cert.pem   # OpenSSL 1.1: drop -legacy
openssl pkcs12 -export -in cert.pem -out client.p12 -keypbe AES-256-CBC -certpbe AES-256-CBC -macalg sha256
rm cert.pem   # it holds the unencrypted key
```

### Pangolin

Pangolin's own resource login (SSO, PIN, password) happens in a browser, which RommPS can't do. Turn that authentication off for the RomM resource, or add a rule that lets it through, and let the client certificate (checked by Traefik) and RomM's own login guard it.
