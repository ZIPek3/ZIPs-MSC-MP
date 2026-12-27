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

## What's new in v0.9.24

- Friends in three- and four-player sessions can see each other move, sit and hold items. Rejoining replaces the old avatar.
- Fixed a bug that could freeze guest-driven cars after a few updates. Parked cars can change drivers again, even if the previous driver's release message was lost.
- Vehicle updates now use the last position both players acknowledged. Loose items resume physics after a gap in updates.
- The mod samples each avatar once per frame and skips searches for empty hands. The player count updates when someone leaves.
- Everyone needs **0.9.24** for this release. If you have the 0.9.23 launcher, close the game and reopen the launcher to update automatically.

## Getting started

1. Everyone needs the Steam edition of **My Summer Car** on Windows, the same game build and a working MSCLoader installation. This build targets MSCLoader 1.4.2.410. Disable WreckMP, MSCO and other multiplayer loaders before playing.
2. Close the game. [Download Setup](https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe) and keep it somewhere convenient. Open it and click **Play**. If prompted, select your game folder and the active MSCLoader **Mods** folder.
3. Load a matching co-op save. Open **F8** and check everyone has the same ZIP MP version.
4. Choose **Host + invite**. Friends accept the Steam invite or open **Steam lobbies**. For LAN, use **3** to host and **4** to join with the host's local IPv4 address and eight-digit code.
5. Wait for **Ready**. Start on foot with empty hands. Try handing over an item, riding together, then changing drivers.

## Automatic updates

Using 0.9.22 or earlier? Download this launcher once. Future compatible updates load from this repository's latest stable release. Pressing **Play** during a check queues launch. The launcher verifies the download, its release signature and matching mod version. It caches one verified update under `%LOCALAPPDATA%\ZipMP`. Keep using the original shortcut. Setup installs the matching mod in **Mods** when you press **Play**.

If GitHub is unavailable, the launcher uses its verified cache or bundled build. If a newer DLL is already installed, reconnect instead of downgrading. Close and reopen the launcher on every PC after an update. The update signature is separate from Windows publisher certification. The Setup EXE has no Windows Authenticode certificate.

## Controls

| Key | Action |
| --- | --- |
| **F8** | Open or close multiplayer |
| **1 / 2** | Host or join one Steam friend |
| **3 / 4** | Host or join over LAN |
| **6** | Ride or exit with the panel open. Stop near the passenger door first |
| **H** | Offer or take an item at close range |
| **Y / Enter / Esc** | Open chat, send or cancel |
| **N** | Toggle nametags |
| **V / B** | Hold for nearby speech or radio after enabling voice |
| **F9** | Toggle network overlay |
| **F10** | Toggle diagnostic logging |
| **F11** | Export diagnostics |
| **Delete** | Leave with the panel open |

## Save safety

The launcher copies available solo world files into `%LOCALAPPDATA%\ZipMP\Coop` on first use. Always start co-op through **Play**. The host controls the shared world and wallet. Each player's hunger, thirst and other needs stay local.

The host sends a checkpoint containing saved progress, items and vehicle damage. Guests receive it in `%LOCALAPPDATA%\ZipMP\Received`. To use that checkpoint, close the game and choose **Import save** in the launcher. Confirm the file and restart through **Play**. Import replaces the co-op world and backs up existing files in `%LOCALAPPDATA%\ZipMP\Backups`. Unsaved changes are absent from the checkpoint.

Guest writes use scratch storage. After being a guest, return to the main menu before hosting your own persistent world. **Uninstall** removes the mod DLL and leaves saves intact.

## Performance and troubleshooting

- **F8 → Performance** adjusts multiplayer features including send rate, sync range, distant object sleep and avatar detail. Your game graphics settings stay untouched.
- If distant objects behave incorrectly, turn off **Far object sleep** and compare the same route. If physics differs, try matching mod lists and removing other physics optimizers.
- Story triggers, individual payouts, AI decisions and third-party mod items can differ. Let the host handle irreversible mission steps. Stop before saving if worlds disagree.
- For a connection issue, check Steam sign-in, matching versions and any other multiplayer preloader. For a missing object, compare `%LOCALAPPDATA%\ZipMP\bindings.log` on both PCs.
- For a bug report, enable **F10**, reproduce the problem, then press **F11** on each PC. Review the exported archive before sharing. Include the game version, who was hosting and what each player saw. Do not attach saves or private invite codes.

## Verification

Single-PC checks cover local network sessions, simulated delay and packet loss, disconnects, scene fixtures, save routing, updater integrity and both package builds. Simulated sessions do not establish real driving FPS or guarantee desync-free play.

Free community mod. Requires your own copy of My Summer Car. Unaffiliated with Amistech Games, MSCO or WreckMP.
