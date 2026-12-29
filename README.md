<h1 align="center">ZIP's MSC MP</h1>

<p align="center">
  Build the Satsuma together, split the driving and share a world.<br>
  Experimental co-op for 2–4 players on Windows · Steam and LAN
</p>

<p align="center">
  <a href="https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe"><strong>Download the Windows launcher</strong></a>
  &nbsp; · &nbsp; <a href="#getting-started">Getting started</a>
  &nbsp; · &nbsp; <a href="#controls">Controls</a>
  &nbsp; · &nbsp; <a href="https://github.com/ZIPek3/ZIPs-MSC-MP/issues">Report a problem</a>
</p>

> [!IMPORTANT]
> Live play across separate PCs still needs testing. A single-PC Start, in-game host and guest-by-code check passed. Use a spare co-op world, back up your solo save and play with people you trust. The host automatically shares a copy of the last saved world with connected guests.

## What's new in v0.9.65

- The launcher now has a simple **Start** button. It installs ZIP MP and opens My Summer Car.
- On the main menu, open the purple **ZIP MP** option to host Steam or LAN, join by code, copy the join code, accept a Steam invite, and set your player name.
- Bad codes, a missing host, a version mismatch and Steam not running are shown in plain English inside the game.
- The launcher keeps Start, updates and the mod-only settings. Game graphics options stay untouched.
- Everyone needs **0.9.65**. Close the game and reopen the standalone loader to update. New players can use [Setup](https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe).

<p align="center">
  <img src="assets/launcher.png" alt="ZIP MP launcher" width="720">
</p>

These fixes passed single-PC tests, including Start, the in-game ZIP MP menu, LAN host, copy, CONTINUE and a guest joining by code. Live co-op on separate PCs still needs verification. [Previous release notes](https://github.com/ZIPek3/ZIPs-MSC-MP/releases)

## Getting started

1. Everyone needs the Steam edition of **My Summer Car** on Windows, the same game build and a working MSCLoader installation. This build targets MSCLoader 1.4.2.410. Disable WreckMP, MSCO and other multiplayer loaders before playing.
2. Close the game. [Download the loader](https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe) and keep it somewhere convenient. Open it on both PCs and check both versions match. If prompted, select your game folder and the active MSCLoader **Mods** folder.
3. In the loader, press **Start**. The game opens with ZIP MP loaded.
4. On the main menu, open **ZIP MP**. The host chooses **Host Steam** or **Host LAN**, then **Copy** and sends the join code. The friend chooses **Join by code**, or **Accept invite** after a Steam invite. For LAN, copy the host IPv4 and eight-digit code.
5. Both players load the matching co-op save with **CONTINUE**. Start on foot with empty hands. Try handing over an item, riding together, then changing drivers.

## Automatic updates

Using 0.9.22 or earlier? Download this loader once. Future compatible updates load from this repository's latest stable release. Pressing **Start** during a check queues Start. The loader verifies the download, its release signature and matching mod version. It caches one verified update under `%LOCALAPPDATA%\ZipMP`. Keep using the original shortcut. The loader installs the matching sync DLL when you press **Start**.

If GitHub is unavailable, the launcher uses its verified cache or bundled build. If a newer DLL is already installed, reconnect instead of downgrading. Close and reopen the launcher on every PC after an update. The update signature is separate from Windows publisher certification. The Setup EXE has no Windows Authenticode certificate.

## Controls

| Key | Action |
| --- | --- |
| **6** | Ride or exit. Stop near the passenger door first |
| **H** | Offer or take an item at close range |
| **Y / Enter / Esc** | Open chat, send or cancel. Host: `/kick id`, `/ban id`, `/unban id`. Anyone: `/watch id`, `/spectate id` |
| **N** | Toggle nametags |
| **V / B** | Hold for nearby speech or radio after enabling voice |
| **F9** | Toggle network overlay |
| **F10** | Toggle diagnostic logging |
| **F11** | Export diagnostics |
| **Delete** | Leave with the panel open |

## Save safety

The launcher copies available solo world files into `%LOCALAPPDATA%\ZipMP\Coop` on first use. Always start co-op through **Start**. The host controls the shared world and wallet. Each player's hunger, thirst and other needs stay local.

The host sends a checkpoint containing saved progress, items and vehicle damage. Guests receive it in `%LOCALAPPDATA%\ZipMP\Received`. To use that checkpoint, close the game and choose **Import save** in the launcher. Confirm the file and restart through **Start**. Import replaces the co-op world and backs up existing files in `%LOCALAPPDATA%\ZipMP\Backups`. Unsaved changes are absent from the checkpoint.

Guest writes use scratch storage. After being a guest, return to the main menu before hosting your own persistent world. **Uninstall** removes the mod DLL and leaves saves intact. Host and join from the in-game ZIP MP menu after **Start**.

## Performance and troubleshooting

- Performance options stay in the mod settings file. Your game graphics settings stay untouched.
- If distant objects behave incorrectly, turn off **Far object sleep** and compare the same route. If physics differs, try matching mod lists and removing other physics optimizers.
- Story triggers, individual payouts, AI decisions and third-party mod items can differ. Let the host handle irreversible mission steps. Stop before saving if worlds disagree.
- For a connection issue, start Steam and sign in, match versions, and disable any other multiplayer preloader. LAN host needs UDP port 28761 allowed on private networks. If the loader cannot find the game, pick the Steam library folder that contains `mysummercar.exe`. For a missing object, compare `%LOCALAPPDATA%\ZipMP\bindings.log` on both PCs.
- For a bug report, enable **F10**, reproduce the problem, then press **F11** in the game or end the session and use **Create report** in the loader. Review the exported archive before sharing. Include the game version, who was hosting and what each player saw. Do not attach saves or private invite codes.

## Verification

Single-PC checks cover local network sessions, simulated delay and packet loss, disconnects, scene fixtures, save routing, updater integrity and both package builds. A live Start opened My Summer Car with ZIP MP loaded. The in-game menu hosted LAN, copied the join details, loaded CONTINUE and accepted a guest by code. The real save folder stayed unchanged after close. Simulated sessions and this single-PC run do not establish separate-PC driving FPS or guarantee desync-free play.

Free community mod. Requires your own copy of My Summer Car. Unaffiliated with Amistech Games, MSCO or WreckMP.
