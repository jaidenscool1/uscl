# Switch emulation

USCL discovers extracted `.nsp`, `.xci`, and `.nro` games in Add Games and launches them with an external Eden core. Switch games use a separate library, emulator profile, controller configuration, saves, and firmware. RPCS3's settings and Sony's game-update service are not used for Switch games.

## Setup

1. For Mario Kart with friends, use the **USCL-patched Eden graphical build** and its matching `eden-room` server. The pinned base is **v0.2.1**; source patches and a Linux build helper are in [uscl-eden](../uscl-eden/README.md). USCL's installers bundle it (`Eden\eden.exe` on Windows), and Switch games run in it unless another emulator is chosen in Settings → Switch Emulation. Before this, games defaulted to the bundled `eden-cli`, which opens to a black window for updated games. To use another build, choose its `eden` executable in Settings → Switch Emulation → Choose Switch Emulator. That also selects it for controller/update settings. The alternative CLI option supports `eden-cli` builds, but the upstream v0.2.1 CLI fails room joining and its updated-game rendering is unresolved in this environment. USCL's desktop development preview selects the locally built graphical core automatically.
2. Put your console's `prod.keys` (dumped from your own Switch with Lockpick_RCM) and its firmware anywhere USCL looks, and it installs them by itself for both Switch cores (Eden and Eglantine). It looks when it starts, after Add Games, and again when a Switch game is started without usable keys. It looks in:
   - Downloads, Desktop, Documents (including OneDrive-moved ones)
   - other emulators' folders (yuzu, Ryujinx, Eden, ...)
   - the library's game folders
   - every other drive, including the Switch's SD card (`X:\switch\prod.keys`), plus folders named for games or emulators

   Firmware is found and installed the same way: a folder of `.nca` files or a firmware `.zip`. It can share a folder or zip with the keys, and the folder's name doesn't matter. A firmware folder is read with the keys. It must contain the SystemVersion title (`0100000000000809`), which leaves out other emulators' installed-games folders. Its real version comes from that title, and its NCAs' key generation decides whether your keys can open it. Firmware your keys can't open is skipped, and the player is told why. A `.zip`, or a folder the keys can't read, goes by the version in its name. Installed firmware of unknown version gets its version read, so it can be upgraded later. Keys inside a zip whose name mentions keys, firmware or Switch are extracted and checked like any other key file.

   Names as players have them work too: `prod.keys.txt`, `prod (1).keys`, `keys.txt`, `title.keys.txt`. When there's a real NCA on the PC (installed firmware, a firmware folder, an NSP), each key file's `header_key` is tested against it. Keys that don't open it are skipped, and installed keys that fail it are replaced. Keys without a `header_key` are only used when nothing better is found, and the game says why it can't start. Settings → Switch Emulation can still import them by hand. USCL does not block every game merely because firmware is absent. Imported files stay in its Switch profile. A blank key template or firmware from another console platform cannot replace those files. USCL does not download keys or firmware.
3. Extract game archives before using Add Games. Split RAR volumes must be extracted together. Recognized base-game containers appear in the library; filename-tagged update and DLC containers are excluded. Install those through Controllers, Updates and DLC, which opens Eden's settings application.
4. Start the game from USCL. With Settings → Automatic Controller Setup on (the default), every connected controller, USB or Bluetooth, becomes players 1, 2, … in the order it was connected, mapped by Eden itself with its per-controller layout, Joy-Con pairs and motion (uscl-eden patch 0012, `USCL_AUTO_PADS`). Turn the setting off to use controllers configured in Eden. The graphical frontend reads native Qt settings; alternative CLI launches receive a separate `sdl2-config.ini` with translated keyboard bindings, preserving the settings application's file. Homebrew NRO files can launch without USCL's commercial-game key/firmware prerequisite checks.

Hold Guide/PS for 1.5 seconds to close a running Switch game and return to USCL. The external Switch core does not implement RPCS3's in-game home-screen overlay.

Environment overrides: `USCL_SWITCH_CORE`, `USCL_SWITCH_GUI`, `USCL_SWITCH_ROOM` are executable paths, not shell command strings. `USCL_SWITCH_FRONTEND=qt` selects the patched graphical command-line contract when configuring paths through the environment. `USCL_SWITCH_PROFILE` overrides the profile directory. Otherwise it is `<USCL settings>/uscl/switch`. On Linux the core's XDG config/data/cache directories all live beneath that profile; on Windows its APPDATA is isolated there. Do not use an Eden Windows installation with a portable `user` folder because that overrides APPDATA.

This implementation is an external-core integration. Release installers do not yet bundle Eden. Distributing a core later requires its runtime dependencies, license notices and corresponding-source obligations to be handled alongside packaging.

## Switch 2 games

Eden v0.2.1 cannot run Switch 2 builds. USCL launches games whose program ID starts with `04` (Switch 2; Switch ones start with `01`) with **Eglantine**, a GPL-3.0 Eden fork with NX2 support, built with our patch ([uscl-eglantine](../uscl-eglantine/README.md)) so controllers are mapped automatically like Switch games. Put it on PATH as `eglantine`, or point `USCL_SWITCH2_CORE` (or the `switch/USCL_SWITCH2_CORE` setting) at it. It starts with Eglantine's own arguments, `-f -g <game>`; USCL sets its "confirm before stopping" to never, so holding Guide closes it cleanly.

Tested 2026-11-14/16 (Linux, i5-10600K + RTX 4060, firmware/keys 22.5.0): Mario Kart World starts from the home screen, the pad is player 1 (Switch A/B are the right/bottom face buttons), and Grand Prix races play: pre-race scenes at 60 fps, racing ~47–48 fps with the optimized build described in [uscl-eglantine](../uscl-eglantine/README.md) (~35 fps with a plain Release build). Nintendo Switch Sports Resort v1.1.0 boots and plays through its intro movie, the island tour and the first customization to the main sports menu and into a Tennis match at 60 fps (10-minute run, no GPU error; its earlier freeze is fixed by uscl-eglantine patch 0010). The match waits at the serve: serving takes a motion swing, which button input doesn't give. Eglantine's own README lists only Mario Kart World and Splatoon Raiders as tested.

- Extracted dumps (`exefs/` with `main` and `main.npdm`, beside `romfs/`) are recognized for both consoles; the title ID comes from `main.npdm` and the title from the dump's folder name. With `base/` and full `updates/<version>/` dumps side by side, only the newest update is listed.
- Eglantine keeps its own data folder (`<profile>/data/eglantine`: `keys/prod.keys`, `nand/system/Contents/registered/` for firmware). USCL creates `<profile>/config/eglantine` before each launch so Eglantine never offers to move Eden's `eden` folder.
- Offline only for now: Eglantine has no `--uscl-room`, so USCL starts Switch 2 games without its automatic session, and starting one inside a session is refused. Porting uscl-eden 0003 to it is the next step for rooms over Steam.

## Friends over Steam

1. Use the same Eden release and game updates/DLC on every PC. Every player has their own game and console files. USCL checks the update and DLC when a member starts the game (below).
2. From the game's USCL options, select Host Online Session. USCL starts an unlisted Eden room bound to `127.0.0.1:24872` and a Steam bridge with the `switch` preset. No RPCN or Demonware service starts for this route.
3. Friends join the USCL session through the Friends tab or an existing Steam invite, and wait for the session to show connected.
4. Everyone starts the Switch game from USCL. The patched graphical core receives `--uscl-room <nickname>@127.0.0.1:24872`; an alternative SDL core receives `--multiplayer` instead. A requested graphical room join must succeed before the game boots. The host connects directly to the room. Members connect through the bridge's UDP forward to the host's room. Normal Steam session kick/ban handling applies to relayed traffic.
5. In **Mario Kart 8 Deluxe**, choose **Wireless Play**. One player creates the in-game room; the others join it. The Eden transport room and the game's own race room are separate stages.

This uses emulated local wireless (LDN), not Nintendo's Online Play service. It supports games with that multiplayer mode; it is not a blanket promise for all Switch games. The room transport is ENet over forwarded UDP, leaving retransmission and ordering to ENet. The host must remain connected.

The title ID in a bracketed filename is used as the library/session ID; without one, a size/header fingerprint provides a location-independent fallback. Titles and IDs are not decrypted from game contents. Switch game hashes do not use RPCS3's EBOOT hash check.

### Matching updates and DLC

The game's Information panel shows what Eden has installed for it, e.g. `Installed: Update v524288, 2 DLC`. The host's session carries the same as a build fingerprint (`<title ID> <build> <label>` in the lobby's `game` field). A member whose fingerprint differs can't start the game in that session. Instead they see the host's update and DLC next to their own, with a shortcut to Controllers, Updates and DLC.

How it's read (`uscl-shell/src/switchcontent.cpp`): every NCA under `nand/user/Contents/registered/` in USCL's Eden profile has its header decrypted with the player's `header_key`. The content metas whose program ID is the game's update (title ID + `0x800`) or DLC (`+0x1001` and up) are kept. The update's title version comes from its CNMT, which needs `key_area_key_application_XX`. Without that key it shows "Update installed". The fingerprint hashes those metas' content IDs and versions, and is `base` when nothing is installed. For an extracted dump, it's the `updates/<version>` folder the game runs from. Nothing is downloaded: Nintendo's update servers need a console's own certificate, so updates still come from the player's own dumps, installed in Eden.

Shown versions are title versions (`v524288` = the 8th update), the way NSP file names tag them. The version players see in the game (e.g. "3.0.1") is in the update's control data, behind its title key, and isn't shown. Not covered yet: add-ons disabled in Eden's per-game properties still count as installed, and content installed to the SD card (`sdmc`) instead of NAND isn't read.

## Development preview and validation

On Linux, `tools/dev-scripts/switch-preview.sh` builds and launches a separate preview with isolated settings. `--build-only` builds, scans the local extracted-game folder if present, and runs the shell self-test. Set `USCL_SWITCH_GAMES` to scan a different directory. The preview selects `build/switch-core/bin/eden` when present and locates the matching room server in `~/Applications`. It supplies the local Steam runtime library path for the unbundled bridge.

`uscl --scan-games <folder>` performs the same import as Add Games, saves the library, prints JSON, and exits without starting Steam or the GUI. Set the profile/XDG variables first when testing.

Validated on Linux after integrating with the current Steam-tunnel branch: shell build, QML startup smoke test and self-test; Switch discovery, exclusion of known updates/DLC and malformed NSP headers, persistence, repeat scans, removal without deleting game files, failed-save reporting, and a mock core process receiving the isolated profile and automatic room arguments; all 21 Rust bridge unit tests including the Switch UDP preset; actual Eden v0.2.1 room process staying alive and owning loopback UDP 24872.

Mario Kart tests on November 10 passed a two-instance local Wireless Play race, course voting and keyboard driving with update 4.0.1 and usable firmware 22.5.0 in the patched graphical frontend. Remote kart movement was visible on the other instance. Neither test log contained a critical error or CPU exception. Firmware 22.5.0 is tested sufficient, not a proven minimum; the game's declared console requirement is 23.0.1. A complete race finish, physical controllers, a two-PC Steam relay race and Windows/macOS remain unverified. See the [game notes](../games/0100152000022000.md). On Linux, USCL chooses X11/XWayland for forced Wayland SDL settings and the tested graphical core when an X11 display is available. The graphical fallback is also covered by a self-test.

Protocol/CLI references: [Eden command line](https://git.eden-emu.dev/eden-emu/eden/src/tag/v0.2.1/docs/user/CommandLine.md), [multiplayer](https://git.eden-emu.dev/eden-emu/eden/src/tag/v0.2.1/docs/user/Multiplayer.md), and the v0.2.1 SDL frontend's `--help` output. The documented CLI options were checked against the downloaded release, not assumed from another emulator.

The separate [USCL Switch online-service prototype](../uscl-switch-online/README.md) is being built for a future private native-menu adapter, similar in architecture to RPCN. Its room API and Eden connection probe do not yet make Mario Kart’s **Online Play** menu functional. Continue using **Wireless Play** for the tested route.

CPU/GPU translation milestones, game evidence and pending fixes are maintained in
the [Switch 2 progress tracker](SWITCH2-PROGRESS.md).
