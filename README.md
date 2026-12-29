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
> Live play across separate PCs still needs testing. Use a spare co-op world, back up your solo save and play with people you trust. The host automatically shares a copy of the last saved world with connected guests.

## What's new in v0.9.54

- New purple and black standalone launcher. Pick Steam or LAN, then host or join. LAN guests enter the host IPv4 address and eight-digit code.
- **Players** shows up to four connected players. Leave the launcher open to see who joined, connection errors and update status.
- **Settings** holds game folders, mod-only performance options and voice chat. Changes apply next launch.
- Removed multiplayer menus, chat, nametags and the network overlay from the game. **F10** logging and **F11** reports still work.

- Everyone needs **0.9.54**. Close the game and reopen the standalone loader to update. New players can use [Setup](https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe).

Launcher checks run headlessly on one PC. Live co-op still needs verification. [Previous release notes](https://github.com/ZIPek3/ZIPs-MSC-MP/releases)

## Getting started

1. Everyone needs the Steam edition of **My Summer Car** on Windows, the same game build and a working MSCLoader installation. This build targets MSCLoader 1.4.2.410. Disable WreckMP, MSCO and other multiplayer loaders before playing.
2. Close the game. [Download the loader](https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe) and keep it somewhere convenient. Open it on both PCs and check both versions match. Wait for the update check before choosing a mode. Under **Settings**, confirm your game folder and the active MSCLoader **Mods** folder.
3. In the loader, choose **Host Steam**, **Join Steam**, **Host LAN** or **Join LAN**, then press **Launch**.
4. Load matching co-op saves. The host invites through Steam and the friend accepts in the Steam overlay. For LAN, use **Copy** on the host to share the host IPv4, port and eight-digit code privately before the friend launches.
5. Wait until the loader says **Ready** and shows **v0.9.54**. Start on foot with empty hands. Try handing over an item, riding together, then changing drivers.

## Automatic updates

Using 0.9.22 or earlier? Download this loader once. Future compatible updates load from this repository's latest stable release. Pressing **Launch** during a check queues launch. The loader verifies the download, its release signature and matching mod version. It caches one verified update under `%LOCALAPPDATA%\ZipMP`. Keep using the original shortcut. The loader installs the matching sync DLL when you press **Launch**.

If GitHub is unavailable, the launcher uses its verified cache or bundled build. If a newer DLL is already installed, reconnect instead of downgrading. Close and reopen the launcher on every PC after an update. The update signature is separate from Windows publisher certification. The Setup EXE has no Windows Authenticode certificate.

## Controls

| Key | Action |
| --- | --- |
| **6** | Ride or exit. Stop near the passenger door first |
| **H** | Offer or take an item at close range |
| **V / B** | Hold for nearby speech or radio after enabling voice |
| **F10** | Toggle diagnostic logging |
| **F11** | Export diagnostics |

## Save safety

The launcher copies available solo world files into `%LOCALAPPDATA%\ZipMP\Coop` on first use. Always start co-op through **Launch**. The host controls the shared world and wallet. Each player's hunger, thirst and other needs stay local.

The host sends a checkpoint containing saved progress, items and vehicle damage. Guests receive it in `%LOCALAPPDATA%\ZipMP\Received`. To use that checkpoint, close the game and choose **Settings** then **Import save** in the launcher. Confirm the file and restart through **Launch**. Import replaces the co-op world and backs up existing files in `%LOCALAPPDATA%\ZipMP\Backups`. Unsaved changes are absent from the checkpoint.

Guest writes use scratch storage. After being a guest, return to the main menu before hosting your own persistent world. **Settings** then **Uninstall** removes the mod DLL and leaves saves intact.

## Performance and troubleshooting

- In **Settings**, you can simplify distant players and held items. Your game graphics settings stay untouched.
- If distant objects behave incorrectly, turn off **Sleep distant objects** and compare the same route. If physics differs, try matching mod lists and removing other physics optimizers.
- Story triggers, individual payouts, AI decisions and third-party mod items can differ. Let the host handle irreversible mission steps. Stop before saving if worlds disagree.
- For a connection issue, start Steam and sign in, match versions, and disable any other multiplayer preloader. LAN host needs UDP port 28761 allowed on private networks. If the loader cannot find the game, pick the Steam library folder that contains `mysummercar.exe`. For a missing object, compare `%LOCALAPPDATA%\ZipMP\bindings.log` on both PCs.
- For a bug report, enable **F10**, reproduce the problem, then press **F11** in the game or end the session and use **Create report** in the loader. Review the exported archive before sharing. Include the game version, who was hosting and what each player saw. Do not attach saves or private invite codes.

## Verification

Single-PC checks cover launcher session selection, invalid codes, missing game folders, update status, local network sessions, simulated delay and packet loss, disconnects, scene fixtures, save routing, updater integrity and both package builds. Simulated sessions do not establish real driving FPS or guarantee desync-free play.

Free community mod. Requires your own copy of My Summer Car. Unaffiliated with Amistech Games, MSCO or WreckMP.
