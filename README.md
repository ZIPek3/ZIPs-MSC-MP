<h1 align="center">ZIP's MSC MP</h1>

<p align="center">
  Build the Satsuma, take a friend for a drive and share a save in My Summer Car.<br>
  Two-player co-op for Windows over Steam or a private LAN.
</p>

<p align="center">
  <a href="https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe"><strong>Download Setup for Windows</strong></a>
  &nbsp; · &nbsp; <a href="#getting-started">Getting started</a>
  &nbsp; · &nbsp; <a href="#controls">Controls</a>
  &nbsp; · &nbsp; <a href="https://github.com/ZIPek3/ZIPs-MSC-MP/issues">Report a problem</a>
</p>

> [!IMPORTANT]
> **Experimental release.** Use matching copies of a spare save. World changes can persist after disconnect. Two-PC gameplay, frame rate and Steam connectivity still need live testing.

## What's new in [v0.5.0](https://github.com/ZIPek3/ZIPs-MSC-MP/releases/tag/v0.5.0)

- **Shopping together.** New purchases can appear on both PCs. Bag contents update as you unpack them. The mod recognizes 44 item, spray can and bag spawners.
- **Dents and repairs.** The driver shares changes to matching Satsuma body panels. The host takes over when the car is parked.
- **Job progress.** More phone requests, delivery markers, farm jobs, repair orders and rally results carry over to your friend.
- **Save import.** Open Setup to import a checkpoint from your host. Setup backs up the files it replaces.

## Getting started

1. Both players need **My Summer Car on Steam**, **MSCLoader** and the **same ZIP's MSC MP version**. This build targets MSCLoader 1.4.2.410. Disable other multiplayer mods.
2. Close the game. Download [ZIPs-MSC-MP-Setup.exe](https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe) on each PC. Check the game folder and active MSCLoader `Mods` folder, then select **Install mod**.
3. Start the game through Steam. Load matching saves, stand on foot with empty hands and press **F8**. For your first connection, both players can press **5** to turn off world sharing.
4. Choose Steam or LAN below. Share the eight-digit code privately. Once connected, press **F8** again to hide the panel.

### Invite a Steam friend

| Host | Guest |
| --- | --- |
| Press **1**. Select your friend with **↑** or **↓** and press **Enter**. Send them the code. | Press **2**. Select the host and press **Enter**. Type the code and press **Enter** again. |

### Play on a private LAN

| Host | Guest |
| --- | --- |
| Press **3**. Share the private IPv4 address shown in the panel and the code. | Press **4**. Enter the host's IPv4 address, press **Enter**, then enter the code and press **Enter**. |

LAN traffic uses unencrypted UDP on port 28761. Keep it on a trusted private network. Avoid public port forwarding.

## Controls

Press **F8** to open the panel. Use the top number row.

| Key | Action |
| --- | --- |
| **1 / 2** | Host or join through Steam. |
| **3 / 4** | Host or join over LAN. |
| **5** | Toggle world sharing before connecting. If either player turns it off, only player movement is shared during play. |
| **6** | Ride or leave a supported vehicle. Stop first. The driver must be seated and the passenger must stand near the door with empty hands. |
| **7** | Offer or accept the host's last disk save. Both players must press this once per transfer. |
| **8** | Opt into a shared wallet before connecting. Both players must enable world sharing and shared money. |
| **9** | Show connection statistics, detected game objects, pending changes and errors. |
| **Delete** | Leave the session with the panel open. |

## Sharing a world

**World sharing starts on.** Drive, ride as a passenger, move loose items and work on supported parts, screws and wiring. Use one part or shopping bag at a time. Wait for purchases to finish and pending counts to reach zero before saving.

**Money starts separate.** With shared money on, the guest takes the host's balance. Spending and earnings then affect both players. Saving can keep that balance after you disconnect.

**Let the host lead story missions.** Dialogue, endings, payouts and some intermediate steps still run locally. Existing bags, catalogue orders, some special parts and third-party mod items can differ between PCs. If your worlds disagree, stop before saving and compare the **F8 → 9** panels.

### Transfer a save

1. The host saves normally before sharing. Both players connect and press **F8 → 7**. Wait for delivery confirmation.
2. The guest closes the game, opens **ZIPs-MSC-MP-Setup.exe** and selects **Import save...**. Choose the received `.zipmp` file and confirm replacement.
3. Resolve any Steam Cloud conflict before loading the same checkpoint on both PCs.

A transfer includes the main save, player progress, items and vehicle mesh damage. Unsaved changes stay local. Only exchange saves with people you trust. Received files stay in `%LOCALAPPDATA%\ZipMP\Received`. Backups stay in `%LOCALAPPDATA%\ZipMP\Backups`.

## Troubleshooting

| Problem | What to check |
| --- | --- |
| F8 does nothing | Load a save first. Confirm MSCLoader loaded `ZipMP.dll` from its active Mods folder. |
| Friend missing | Start through Steam and make sure both friends appear online. |
| Connection times out | Compare versions and create a fresh host code. On LAN, check the private IPv4 address and firewall settings. |
| Only players move | Disconnect and enable world sharing on both PCs before reconnecting. |
| Panels or items disagree | Compare saves and mods. Check **F8 → 9** for missing bindings or rejected updates. |

Setup is unsigned. To check your download, compare the SHA-256 hash in the [release notes](https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest) with this PowerShell command in your download folder.

```powershell
Get-FileHash .\ZIPs-MSC-MP-Setup.exe -Algorithm SHA256
```

To uninstall, close the game and remove `ZipMP.dll` from the active Mods folder. Your saves and backups remain on disk.

When [reporting a problem](https://github.com/ZIPek3/ZIPs-MSC-MP/issues), include the mod and loader versions, host or guest role, connection type and steps to reproduce. Hide invitation codes, IP addresses and personal details in screenshots.

---

ZIP's MSC MP is an independent community mod. My Summer Car and MSCLoader are separate downloads. This project is unaffiliated with Amistech Games, Valve, WreckMP and MSCO.
