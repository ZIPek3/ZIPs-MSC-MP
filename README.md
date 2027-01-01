<h1 align="center">ZIP's MSC MP</h1>

<p align="center">
  Build the Satsuma together, split the driving and share a world.<br>
  Experimental co-op for 2–4 players on Windows · Steam
</p>

<p align="center">
  <a href="https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe"><strong>Download the Windows loader</strong></a>
  &nbsp; · &nbsp; <a href="#getting-started">Getting started</a>
  &nbsp; · &nbsp; <a href="#controls">Controls</a>
  &nbsp; · &nbsp; <a href="https://github.com/ZIPek3/ZIPs-MSC-MP/issues">Report a problem</a>
</p>

> [!IMPORTANT]
> Live play across separate PCs still needs testing. A single-PC Play screen and guest-by-code check passed. Use a spare co-op world, back up your solo save and play with people you trust. The host automatically shares a copy of the last saved world with connected guests.

## What's new in v0.9.70

- Name your lobby, set a limit of 2 to 4 players including yourself, pick privacy and select **HOST**.
- **Public** appears in the server list for everyone on this build with a free slot. Anyone joining gets a copy of the co-op world.
- **Friends** appears only to your Steam friends. Anyone you give the code to can also join.
- **Private** stays off both lists. Only a code works, even for Steam friends. A Steam invite alone cannot start a private session.
- **Find Lobbies** searches lobby and host names. A star marks a friend. **Join by Code** accepts pasted codes with or without dashes.
- Public codes have six characters. Friends and Private use 16. Keep the code between players you trust.
- Everyone needs **0.9.70**. Close the game and reopen the loader to update.

[Previous release notes](https://github.com/ZIPek3/ZIPs-MSC-MP/releases)

## Getting started

1. Everyone needs the Steam edition of **My Summer Car** on Windows, the same game build and a working MSCLoader installation. This build targets MSCLoader 1.4.2.410. Disable WreckMP, MSCO and other multiplayer loaders before playing.
2. Close the game. [Download the loader](https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe) and keep it somewhere convenient. Open it on both PCs and check both versions match. If prompted, select your game folder and the active MSCLoader **Mods** folder.
3. In the loader, press **Play**. The game opens with ZIP MP loaded.
4. Select **MULTIPLAYER** then **Host Lobby**. Choose a name, player limit and privacy, then **HOST**. Friends can use **Find Lobbies**, or paste the copied code into **Join by Code**. **Private** always needs a code. **Exit** keeps the lobby open. **Leave** disconnects.
5. Once connected, close the computer. Both players load the matching co-op save with **CONTINUE**. Start on foot with empty hands. Try handing over an item, riding together, then changing drivers.

## Automatic updates

Using 0.9.22 or earlier? Download this loader once. Future compatible updates load from this repository's latest stable release. Pressing **Play** during a check queues Play. The loader verifies the download, its release signature and matching mod version. It caches one verified update under `%LOCALAPPDATA%\ZipMP`. Keep using the original shortcut. The loader installs the matching sync DLL when you press **Play**.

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

The loader copies available solo world files into `%LOCALAPPDATA%\ZipMP\Coop` on first use. Always start co-op through **Play**. The host controls the shared world and wallet. Each player's hunger, thirst and other needs stay local.

The host sends a checkpoint containing saved progress, items and vehicle damage. Guests receive it in `%LOCALAPPDATA%\ZipMP\Received`. To use that checkpoint, close the game and choose **Import save** in the loader. Confirm the file and restart through **Play**. Import replaces the co-op world and backs up existing files in `%LOCALAPPDATA%\ZipMP\Backups`. Unsaved changes are absent from the checkpoint.

Guest writes use scratch storage. After being a guest, return to the main menu before hosting your own persistent world. **Uninstall** removes the mod DLL and leaves saves intact. Host and join from **MULTIPLAYER** on the main menu.

## Performance and troubleshooting

- Performance options stay in the mod settings file. Your game graphics settings stay untouched.
- If distant objects behave incorrectly, turn off **Far object sleep** and compare the same route. If physics differs, try matching mod lists and removing other physics optimizers.
- Story triggers, individual payouts, AI decisions and third-party mod items can differ. Let the host handle irreversible mission steps. Stop before saving if worlds disagree.
- For a connection issue, start Steam and sign in, match versions, and disable any other multiplayer preloader. If the loader cannot find the game, pick the Steam library folder that contains `mysummercar.exe`. For a missing object, compare `%LOCALAPPDATA%\ZipMP\bindings.log` on both PCs.
- For a bug report, enable **F10**, reproduce the problem, then press **F11** in the game or end the session and use **Create report** in the loader. Review the exported archive before sharing. Include the game version, who was hosting and what each player saw. Do not attach saves or private invite codes.

## Verification

A live Steam host created a four-player lobby and copied its code. A second process found the lobby through Steam. Guest membership was simulated. Single-PC checks cover local network sessions, simulated delay and packet loss, disconnects, scene fixtures, save routing, updater integrity and both package builds. Simulated sessions and this single-PC run do not establish separate-PC driving FPS or guarantee desync-free play.

Free community mod. Requires your own copy of My Summer Car. Unaffiliated with Amistech Games, MSCO or WreckMP.
