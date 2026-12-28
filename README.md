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

## What's new in v0.9.50

- Oil, coolant, brake and clutch fluid, fuel and wear send only when they change. A resent fuel update cannot consume the tank twice.
- Remote avatars ease falls and show drunk sway and pass-out. The fall step under lag was 0.35 m.
- A crash-detached part stays one copy, owned once, for a late joiner.
- A partial launcher download is kept beside the signed cache and can be discarded without replacing it. The Copy button puts the host IP, port 28761 and LAN code on the clipboard.
- Four-player upload stayed at 14.84 KB/s. Worst frame was 0.37 ms with 57344 B GC.
- Everyone needs **0.9.50** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.49

- Teimo bags, beer, sausages, fuel cans, money and bottle-side consumes now use host-authoritative idempotent ids. A resent buy or wallet ack cannot duplicate items or charge twice.
- Tow hitch and trailer-bed cargo stay smooth under 150-300 ms lag and loss. Hitch step was 0.39 m with snaps 0. Cargo step was 0.30 m with snaps 0.
- A 3-hour four-player soak stayed flat: heap +4904 B, third hour +0 B, ids 12, clock drift 0.000, GC 0/min.
- The 27 Dec logs still showed a brief `ItemPivot` wait. Held-item bind now waits for `ItemInHand` and no longer writes `ItemPivot`.
- Fuel pumps `GasolinePump98`, `GasolinePumpD` and `Fuelpump` bind when `FuelLevel` is present. `EmptyBottleCollected` stays local.
- Four-player upload stayed at 14.84 KB/s. Worst frame stayed inside the same 1.3 ms band with 57344 B GC.
- Everyone needs **0.9.49** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.48

- Dirt-road `FITTAN` now follows `TRAFFIC/Routes/DirtRoad` under lag. Live error went from 2.80 m to 0.00 m with snaps 0. Lake boat height error was 0.33 m with snaps 0.
- Bus rides use verified `PlayerInBus`, with `InBus` and `PlayerStop` fallbacks. Hospital, taxi and ferry names are absent, so those moves stay local. Time, money and cars stay put.
- Far-object sleep never sleeps a car. A car near any of 4 spread-out players stays awake. CullFar stayed at 0 B per frame.
- If the host leaves or crashes, guests see a clear message, keep local state, write no half save, and can rejoin when the host returns.
- Four-player upload stayed at 14.84 KB/s. Worst frame stayed inside the same 1.3 ms band with 57344 B GC.
- Everyone needs **0.9.48** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.47

- Shared sleep now waits until every player is asleep, or until the 20 s host timeout. Death, respawn and teleports keep time, money and car state.
- Bolt tightness and choke updates are coalesced. Four-player assembly churn stayed at 9.80 KB/s with no extra GC.
- Dirt-road `FITTAN` and lake boats `AIboat1`/`AIboat2` stay host-driven. FITTAN error was 2.80 m with snaps 0. Lake boat height error was 0.38 m with snaps 0.
- `diag.log` now records desync, snaps and frame hitches with timestamps, even without F10.
- Four-player upload stayed at 14.84 KB/s. Worst frame stayed inside the same 1.3 ms band with 57344 B GC.
- Everyone needs **0.9.47** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.46

- Bolt `Tightness`, Satsuma `KnobChoke` and `HoodLocking` now sync from verified names, with stage, `ChokeLevel` and `CarHood`/`MetalHood` fallbacks.
- A late joiner gets a compressed world snapshot. The 320-field built-car pack went from 3208 B to 1780 B in 0.45 ms, with zero desync.
- Bad signature, interrupted download and failed install still launch the previous signed version.
- Four-player upload stayed at 14.84 KB/s. Worst frame stayed inside the same 1.3 ms band with 57344 B GC.
- Everyone needs **0.9.46** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.45

- Contact lag now predicts the non-owner car from measured delay and separates remote bodies while they touch. After catch-up the per-frame guest-vs-host error was 0.10 m and 0.00 m/s, with snaps 0.
- A four-process soak with 10% loss, jitter, a mid-session save, and a guest kill/rejoin kept matching hashes. The 30 simulated minute run grew 24 B GC.
- A killed host install leaves a marker and recovers the previous complete save. Live files are written to temp, then replaced, with a backup kept.
- Missing or sleeping objects, including MOP-style disables, no longer throw. The read-only mod scan found 9 installed mods and leftover MOP config without a MOP DLL.
- Four-player upload stayed at 14.84 KB/s. Worst frame stayed inside the same 1.3 ms band with 57344 B GC.
- Everyone needs **0.9.45** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.44

- Contact lag now compares guest and host car poses over time. The sweep reported 2.31 m position error, 0.00 m/s velocity error after blend, snaps 0 and one owner.
- Bad-network dropout and resume stay inside the 57344 B GC budget. The steady check grew 2424 B.
- A two-process loopback soak with a lossy relay kept matching world hashes after join, leave, drive, carry and rejoin.
- Wrong IP, wrong port, firewall, host NAT, version mismatch and a full lobby now show plain-English launcher and log text.
- Four-player upload stayed at 14.84 KB/s. Worst frame measured 1.38 ms on the build slice and 1.30 ms after warmup, with 57344 B GC.
- Everyone needs **0.9.44** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.43

- Bad networks with 5-15% loss, 50-150 ms jitter, duplicates and a 3-8 s dropout keep car, avatar and world state. The sweep reported snaps 0, resyncs 0, a 25.62 KB/s spike and no teleport storm.
- Car-vs-car contact under lag keeps one owner through pushing, towing, parked cars and traffic hits. Worst reported error was 0.00 m and 8.00 m/s.
- A guest who leaves while driving, holding or sitting as passenger does not duplicate or vanish a car or item. The same guest id can rejoin. A host quit or crash tells the guest to return to the menu.
- Interrupted downloads, bad signatures, tampered files, offline start, GitHub rate limits and rollback keep the last good launcher. A moved or missing game folder now names the problem on first run.
- Four-player upload stayed at 14.84 KB/s. Worst frame stayed inside the same 1.3 ms band with 57344 B GC.
- Everyone needs **0.9.43** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.42

- A host hitch or 20-30 FPS drop no longer snaps guest cars, traffic or avatars. Network sends stay on a fixed tick with timestamps, and the lag sweep keeps hitch snaps at 0.
- Packet fuzzing with seed 49 covers malformed, truncated, oversized, replayed and out-of-order traffic. The parser does not throw, and guests still cannot rewrite host world time.
- Time, weather, Teimo orders, Fleetari repair, inspection, police checkpoints and fines stay host-owned. Hunger, thirst, fatigue, stress, urine, dirt and drunk now sync per player and never overwrite another player's body. Money stays on the wallet.
- A host save while a guest is carrying, bolting or sitting in a car keeps one item, one vehicle and the same bolt stage.
- Walk, run, crouch, steering, drinking, smoking and head look blend under 150-300 ms lag with flat GC.
- Four-player upload stayed at 14.84 KB/s. Worst frame stayed inside the same 1.3 ms band with 57344 B GC.
- Everyone needs **0.9.42** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.41

- A guest riding at 150-300 ms with loss keeps the camera and seat locked to the car. Headless passenger jitter stayed 0.000 through bumps, braking and sharp turns.
- World checksums now cover doors, bolts, items and cars separately. A mismatch resyncs only the drifted objects, with 0 B steady GC.
- Satsuma `Electricity/SpeakerDash` and `SpeakerBass` `Volume` now sync from verified names. Missing names stay local.
- LAN join failures now say when the IP is wrong, the host is not running, UDP 28761 is closed, or Windows Firewall blocked the socket. Hosting tries UPnP, then NAT-PMP, and the loader shows the Steam-invite fallback.
- Four-player upload stayed at 14.84 KB/s. Worst frame stayed at 1.29 ms with 57344 B GC.
- Everyone needs **0.9.41** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.40

- The 27 Dec live logs showed the held-item bind falling back from `ItemInHand` to `ItemPivot` after the first successful bind. A save reload now keeps `ItemInHand`. The only other log line was the existing cheat-money reject.
- Two guest cars colliding or pushing at 150-300 ms RTT with loss keep their owners, stay under the launch clamp, and do not tunnel. A car hitting a walking player is clamped. Lag-sweep contact cases keep snaps at 0.
- Version mismatch, mod-list mismatch, host quit mid-save, corrupt or wrong-signature updates, offline start and interrupted updates already fail with a clear message and roll back. Those paths stay covered by headless tests.
- A 3-hour four-player soak with traffic, boats and a towed car stayed flat: memory growth 0 in the third hour, GC 0 per minute, 12 object ids, 14.84 KB/s, 1.29 ms, 57344 B.
- Everyone needs **0.9.40** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.39

- Turning highway traffic now follows the waypoint path instead of a straight line. After the same lag and 2 s stall, VICTRO live error went from 8.66 m to 1.33 m. Snaps stayed at 0 and jerk stayed at 0.48.
- Dirt-road FITTAN and lake boats `AIboat1` / `AIboat2` now follow the host. Boat height stays smooth under lag. The player boat stays with its driver.
- Hayosiko wipers sync from `LOD/Dashboard/Knobs/ButtonWipers` `Wipers`. Satsuma and Hayosiko seatbelts sync from `SeatbeltLock` and `Fastened_mesh`. Missing names stay local.
- A guest joining or reconnecting mid-drive while traffic, boats and a towed car are moving gets one of each object and no traffic snaps.
- Four-player upload stayed at 14.84 KB/s. Worst frame stayed at 1.32 ms with 57344 B GC.
- Everyone needs **0.9.39** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.38

- Highway cars POLSA, VICTRO, LAMORE and TRUCK now run through the same 150-300 ms lag, loss and 2 s stall link as the bus. Guest snaps went from 23 to 0 and jerk from 49.10 to 0.52. A guest car that hits traffic keeps its driver, and the traffic car stays host-owned.
- The 9 installed mods were scanned read-only. Each mod's scene additions keep vanilla object IDs. A rename fails safe with the object name in the message.
- A guest driver hitting a host car or prop at 200 ms ping no longer rubber-bands or launches. Wheel, suspension, gear and rpm reconverge after a 2 s stall.
- Four-player world, traffic and diag work stayed under 2 ms worst frame, with 61496 B GC after warmup. FindPath no longer rebuilds slash paths on every miss.
- Hayosiko dash lights now sync from the verified `LOD/Dashboard/Knobs/Lights` `Selection` and `HighBeam` fields. Missing names stay local.
- Everyone needs **0.9.38** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.37

- After a 2 s stall, jump catch-up error went from 5.28 m to 1.48 m and drift rotation error went from 33° to 2.3°. Visible snaps stayed at 0 and jerk stayed at 0.25.
- Guest buses and highway traffic now use the same lag simulator. Bus position error went from 11.00 m to 2.80 m, snaps stayed at 0, and packed four-player upload stayed at 14.84 KB/s.
- Discovery, checksum and catch-up work is spread across frames. A 240-item four-player world stayed under 2 ms worst frame, with 57344 B GC after warmup.
- Vanilla object IDs stayed the same after a mod added and reordered scene objects. A rename fails safe with a clear message. The read-only scan still sees the 9 installed mods.
- **Create report** now records FPS, worst frame time, ping, snaps, desync heals and missing bindings. FRIEND-TEST.md is a short playtest script.
- Everyone needs **0.9.37** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.36

- A headless two-peer link now covers 150-300 ms latency, jitter, 2% loss, reordering and a 2 s stall. Straight driving, hard braking, drifting and a ramp jump went from 25 visible snaps to 0. Worst delayed position error went from 23.28 m to 5.28 m.
- Two player cars can collide, push, tow with the rope, or ram a parked host car without swapping owners or launching a car. The first driver keeps the car.
- After that stall, bolt, door, owner and car checksums converge without a full-world resync. Host upload stayed at 3.2 KB/s.
- The loader names both ZIP MP builds and the mod set when a join is refused. A read-only scan of this install found 9 MSCLoader mods and no MOP. Unverified vehicle names still bind through fallbacks.
- Killing the host mid-save or mid-migration leaves the live save and backup intact. Guests leave cleanly and do not apply a partial save.
- Everyone needs **0.9.36** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.35

- Packed 24-body four-player host upload went from 32.99 KB/s to 14.84 KB/s. Distance and view tiers, sleep packing and low-priority deltas keep the driven car updating on every guest.
- Four-player Satsuma checks cover bolts, part attach and detach, fuel, oil, coolant, brake, clutch, wiring, carb, distributor, valves, alignment and wear under lag and loss. The host keeps the first write and the other players roll back to that value.
- `/spectate` follows a remote player with a free camera and leaves the local player in the world. `/unban` clears a ban stored in the ZipMP data folder. Chat, nametags and ping stay allocation-light, and closing chat releases game controls.
- A 12000-tick four-player soak covers joins, leaves, host migration, car swaps, Teimo buys, day, weather and packet loss. Heap grew 4192 B and tick time stayed at 0.024 ms.
- The loader first screen shows Steam, the game path and MSCLoader. **Repair** restores the mod file. **Uninstall** still leaves saves untouched.
- Everyone needs **0.9.35** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.34

- Snapshot p99 is 0.067 ms after isolating OS scheduling noise. Settled apply stays at 0 B. The earlier 1.21 ms p99 was timer jitter, not GC or JIT.
- Remote cars use velocity-aware Hermite blending, a display delay that follows measured jitter, and soft catch-up. Sharp turns, braking, handbrake turns, jumps and collisions stayed under 0.25 m at 150–300 ms jitter and 10% loss.
- Host upload prefers nearby visible objects and still sends quantized deltas. Four-player host upload went from 20.18 KB/s to 17.40 KB/s, and the driven car still reached every guest.
- The loader accepts paths with apostrophes, spaces and non-ASCII names, OneDrive Desktop and Documents folders, and reports a clear error for a read-only or locked Mods folder, a quarantined DLL, or a missing or different MSCLoader. A failed install leaves the previous DLL in place.
- Nametags and chat use Steam names. Ping stays on screen. The host can `/kick` or `/ban`. `/watch` marks a player while you ride or walk.
- Everyone needs **0.9.34** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.33

- Vanilla My Summer Car has no fishing rod. The cottage trap spawns `pike(itemx)` at runtime, and those late fish now join the item stream. Computer `Onki` objects stay excluded.
- The snapshot bench uses warmup, median and p99 over several runs. Settled apply stays at 0 B.
- Sharp turns, crash impulses, towing and passenger motion have snap checks under loss.
- A crash mid-save restores one pike and the saved wallet. A guest spend at the save moment is charged once.
- Everyone needs **0.9.33** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.32

- Carburator, battery, cassette and fish-trap binds now follow the live scene paths. Missing binds write once to `diag.log`.
- The phone ring cue follows the verified `PhoneLogic` `Ring` state. `PhoneRing` and `Ringing` are absent from this install.
- A drifted car, carried item, door, wallet or clock resyncs only that object. Four players at 150 ms jitter and 8–10% loss stayed under 50 KB/s; host upload went from 31.5 KB/s to 29.7 KB/s after the repair.
- Settled snapshot apply is 0 B, down from 8192 B. Worst snapshot time stayed under 2 ms.
- Pause, alt-tab, mid-drive rejoin, joining while the host is loading, duplicate Steam names, a busy LAN port and a firewall block each show a clear loader message.
- The loader rejects a bad signature, rolls back to the last good update, starts offline from the signed cache, refuses an update while the game runs, and finds My Summer Car from Steam `libraryfolders.vdf`.
- Everyone needs **0.9.32** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.31

- Dead names `DatabaseTuning`, `BatteryTerminal`, `BodyHood`, `BodyBootlid`, `PlayerSleep`, `LightsSelection` and `WipersOn` are gone from the bind lists. Tuning, battery terminals, hood, bootlid, sleep, lights and wipers use the verified live names.
- If MOP is installed, ZIP MP leaves MOP-slept objects alone unless a remote player is using them.
- Passenger view of a remote-driven car uses a longer display delay, and steering plus suspension blend instead of snapping. Two driven cars keep their owners on contact.
- The host co-op save is backed up inside `%LOCALAPPDATA%\ZipMP\Backups` before each session. Guest writes stay in scratch storage.
- The loader **Create report** button zips `perf.log` and the other diagnostics, with Steam IDs and personal paths removed.
- Everyone needs **0.9.31** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.30

- Scene lookup now walks nested paths such as `MAP/SUN`, binds the verified Satsuma fusebox names, and uses `PlayerSleeps` for the local sleep flag.
- Hood and bootlid sync follow the live `MetalHood`, `MetalBootlid`, `CarHood` and `CarBootlid` names. `BodyHood` and `BodyBootlid` are absent from this install.
- A 4-player chaos suite covers different vehicles, seat swaps, item handoffs, simultaneous Teimo spends, host migration and two guests rejoining under 150 ms RTT, 5% loss and jitter.
- Headless send, avatar, wallet and far-sleep hooks stay at 0 B after warmup. Snapshot apply worst time is 0.032 ms.
- The loader can start Steam if it is not open yet, keeps a cached build when GitHub is offline or rate-limited, retries a locked `ZipMP.dll` replace, and tells players to reopen the loader after a version mismatch.
- Everyone needs **0.9.30** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.29

- Avatar error at 100 ms RTT and 5% loss is back to 0.04 m. A 36-cell lag sweep now fails if any RTT, loss or jitter cell regresses.
- A guest spend that the host has not acknowledged is saved and replayed once after a host quit or host change. Replaying the same spend does not charge twice.
- Fishing binds only verified scene names: Fishtrap, Onki, onki, vapa and OdotusMato. The computer fish game stays excluded. Unverified rod names stay unbound.
- Worst frames now write to `%LOCALAPPDATA%\ZipMP\perf.log` with the GC count and whether the spike came from binding, snapshot apply or rejoin. Graphics settings stay untouched.
- Everyone needs **0.9.29** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.28

- Remote players stay closer under lag. At 200 ms RTT and 8% packet loss, avatar error is now 0.08 m, down from 0.48 m, with upload still under 50 KB/s.
- Join and rejoin apply idle world objects over several frames, while drivers, held items and releases still land immediately.
- Seat swaps, trailer cargo, fully unpacked shopping bags and a guest spend before host quit now have regression checks.
- The loader searches Steam libraries for My Summer Car, explains missing MSCLoader, Steam and firewall problems, and stays on the Host/Join screen when the game is found.
- Everyone needs **0.9.28** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.27

- Guest join and rejoin now spread world binding, snapshot apply and save wake-up across frames, so the host stays smooth instead of hitching.
- The standalone loader shows live status, version and conflict warnings, copies LAN IP and code in one click, reports update download progress, and can export diagnostics without opening the game.
- Live scene lookup now finds nested fishing, pub and garage objects, including inactive ones that are not scene roots.
- Driving and remote players were rechecked at 100 ms and 200 ms simulated lag with packet loss.
- Everyone needs **0.9.27** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.26

- ZIP MP is now a standalone loader window. Host Steam, join Steam, host LAN and join LAN from that window, then launch the game.
- After you load the co-op save, the game follows the choice you made in the loader.
- Signed automatic updates still run inside the loader, so you keep using the same shortcut.
- Everyone needs **0.9.26** for this release. If you already have the loader, close the game and reopen it to update automatically.

## What's new in v0.9.25

- A LAN host now keeps the session open when a friend leaves, so that friend can rejoin with the same code.
- Live scene checks bound the Satsuma handbrake lever, wiper switch, ignition, fuel, coolant, battery and sauna heat from the names the running game actually uses.
- Drive corrections at 100–200 ms stay small and gradual. A returning guest no longer depends on the host closing the lobby first.
- Cheat menus, leftover WreckMP files and content mods now show a clear startup warning. A failed mod replace restores the previous DLL.
- Everyone needs **0.9.25** for this release. If you already have the launcher, close the game and reopen it to update automatically.

## Getting started

1. Everyone needs the Steam edition of **My Summer Car** on Windows, the same game build and a working MSCLoader installation. This build targets MSCLoader 1.4.2.410. Disable WreckMP, MSCO and other multiplayer loaders before playing.
2. Close the game. [Download the loader](https://github.com/ZIPek3/ZIPs-MSC-MP/releases/latest/download/ZIPs-MSC-MP-Setup.exe) and keep it somewhere convenient. Open it, choose host or join, and click **Launch**. If prompted, select your game folder and the active MSCLoader **Mods** folder.
3. In the loader, choose **Host Steam**, **Join Steam**, **Host LAN** or **Join LAN**, then press **Launch**.
4. Load a matching co-op save. Friends accept the Steam invite, or join LAN with the host IPv4 and eight-digit code. On LAN, use **Copy** in the loader to put those details on the clipboard.
5. Wait until the loader says **Ready** and shows **v0.9.50**. Start on foot with empty hands. Try handing over an item, riding together, then changing drivers.

## Automatic updates

Using 0.9.22 or earlier? Download this loader once. Future compatible updates load from this repository's latest stable release. Pressing **Launch** during a check queues launch. The loader verifies the download, its release signature and matching mod version. It caches one verified update under `%LOCALAPPDATA%\ZipMP`. Keep using the original shortcut. The loader installs the matching sync DLL when you press **Launch**.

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

The launcher copies available solo world files into `%LOCALAPPDATA%\ZipMP\Coop` on first use. Always start co-op through **Play**. The host controls the shared world and wallet. Each player's hunger, thirst and other needs stay local.

The host sends a checkpoint containing saved progress, items and vehicle damage. Guests receive it in `%LOCALAPPDATA%\ZipMP\Received`. To use that checkpoint, close the game and choose **Import save** in the launcher. Confirm the file and restart through **Play**. Import replaces the co-op world and backs up existing files in `%LOCALAPPDATA%\ZipMP\Backups`. Unsaved changes are absent from the checkpoint.

Guest writes use scratch storage. After being a guest, return to the main menu before hosting your own persistent world. **Uninstall** removes the mod DLL and leaves saves intact.

## Performance and troubleshooting

- Performance options stay in the mod settings file. Your game graphics settings stay untouched.
- If distant objects behave incorrectly, turn off **Far object sleep** and compare the same route. If physics differs, try matching mod lists and removing other physics optimizers.
- Story triggers, individual payouts, AI decisions and third-party mod items can differ. Let the host handle irreversible mission steps. Stop before saving if worlds disagree.
- For a connection issue, start Steam and sign in, match versions, and disable any other multiplayer preloader. LAN host needs UDP port 28761 allowed on private networks. If the loader cannot find the game, pick the Steam library folder that contains `mysummercar.exe`. For a missing object, compare `%LOCALAPPDATA%\ZipMP\bindings.log` on both PCs.
- For a bug report, enable **F10**, reproduce the problem, then press **F11** in the game or **Create report** in the loader. Review the exported archive before sharing. Include the game version, who was hosting and what each player saw. Do not attach saves or private invite codes.

## Verification

Single-PC checks cover local network sessions, simulated delay and packet loss, disconnects, scene fixtures, save routing, updater integrity and both package builds. Simulated sessions do not establish real driving FPS or guarantee desync-free play.

Free community mod. Requires your own copy of My Summer Car. Unaffiliated with Amistech Games, MSCO or WreckMP.
