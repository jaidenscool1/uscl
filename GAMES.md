# Game tracker

US (BLUS/BCUS) PS3 games with online multiplayer: what plays through USCL today, what's being worked on, and
what's next. One row per game; details live in `games/<serial>.md`. Update the row in the same PR as the work.

The status emoji also drives the **USCL ticker** next to each game in the app (`Online::capability`): ✅ "USCL Online",
🧪 "USCL Online Beta", 🚧/📋 "USCL Online Soon", anything else "Offline". Games not listed show "USCL Online Beta"
when USCL has a route for them, and "Offline" otherwise. Keep the serial in its own cell and the emoji first in the status cell.

**Status:** ✅ plays online through USCL · 🧪 works in a local test, not yet across PCs over Steam ·
🚧 in progress · 📋 next up · ⬜ not started · ❌ no online multiplayer

**Version** is the game's newest update, and the only one USCL takes online: the home screen checks Sony's update
list for every PS3 game and refuses to host, join or start an own session on an older copy (it offers the update or
an offline start). Notes, addresses and built-in patches below are for that version; when a game gets a newer
update, port them (`tools/dev-scripts/portaddr.py` maps addresses between two builds).

**Online service** (what the game talks to; decides how much work it is, see "Routes" below):
PSN = Sony only (rooms/matching through RPCN) · Demonware = Activision · Blaze = EA ·
own = the publisher's own servers · GameSpy (revived by OpenSpy) · ? = not profiled yet

## Supported / in progress
| Game | Serial | Version | Online service | Status | Next step |
|---|---|---|---|---|---|
| Minecraft: PlayStation 3 Edition | [BLUS31426](games/BLUS31426.md) | 1.84 | PSN (Matching2) | 🧪 two copies on one PC join the same world and see each other (2026-10-23) | the same join from a second PC over Steam |
| Skate 3 | [BLUS30464](games/BLUS30464.md) | 1.05 + online EBOOT | Blaze (community server) + PSN invites | 🚧 bridge carries the server's ports (`host skate3`), untested | fix the joiner's black screen, then a two-PC test |
| Call of Duty: Modern Warfare 2 | [BLUS30377](games/BLUS30377.md) | 1.14 | Demonware (older, its own lobby protocol) | 🧪 our Demonware (`uscl-dw` patch 0013): two copies on one PC matchmade and played the same Hardcore Free-for-all (2026-10-25); invites don't work in RPCS3 | two PCs over the Steam tunnel |
| Call of Duty: Black Ops II | [BLUS31011](games/BLUS31011.md) | 1.19 | Demonware + PSN friends/invites | ✅ a full match between two PCs over Steam (Linux host, Windows member, 2026-10-27): Find Match, quality test, game traffic through the tunnel | lobby player names; Join Friend / invites; per-game RPCS3 settings (glitches, CPU) |
| Call of Duty: Black Ops II (PS4, shadPS4) | [CUSA57548](games/CUSA57548.md) | update in `CUSA57548-UPDATE` | Demonware (title 2430, auth3 HTTPS) + shadNet | ✅ public Free-for-All matches between two PCs over Steam, also hosted from the USCL app (2026-10-28) | in-game friends / invites (PlayerSessions); Windows app build |
| Gotham City Impostors (PSN) | [NPUB30252](games/NPUB30252.md) | 1.06 + full-game unlock | GameSpy (`sirenps3`, shut down 2014) + PSN tickets | 🚧 full-game licence accepted; stuck at the title without GameSpy (2026-10-26) | answer the SSLv3 GameSpy login (`sirenps3.api.gamespy.net`) |
| NBA Jam | [BLUS30696](games/BLUS30696.md) | 1.01 | Blaze 2.11 + RPCN ticket | 🧪 two players matchmake into one lobby through our Blaze stand-in (`uscl-blaze`) and the relay carries game traffic both ways (2026-11-07) | clean two-PC test to see the match play; tunnel the relay over Steam |
| NHL 15 | [BLUS31436](games/BLUS31436.md) | 1.01 | Blaze 3.19 (ProtoSSL TLS) + RPCN ticket | 🚧 logs in, reaches the online menus, passes the roster check and sends its first matchmaking request (2026-11-13, update 1.01; built-in patches uscl-rpcs3 0013) | Blaze 3.x game setup: the game crashes on our setup notification (`0xa2ee44`, host network address null; uscl-blaze 0017 WIP) |
| Madden NFL 25 | [BLUS31178](games/BLUS31178.md) | 1.03 | Blaze 13.3 (ProtoSSL TLS) + RPCN ticket | 🚧 **logs in and reaches the main menu online** (2026-11-13: Nucleus OAuth + Authentication2 login, sorted TDF maps, `SG_MATCHUP`; the "FGGameSim crash" was missing server data) | serve `OSDK_MADSET` (tuning data), then Online Head to Head matchmaking |
| Grand Theft Auto V | [BLUS31156](games/BLUS31156.md) | 1.27 | own (Rockstar ROS, HTTPS 443) + PSN ticket | 🚧 profiled 2026-11-06: boots, signs in to RPCN, calls `prod.ros.rockstargames.com` | install the last title update, profile again; ROS stand-in after the EA games |

## Switch integration

| Game | Title ID | Multiplayer route | Status | Next step |
|---|---|---|---|---|
| Mario Kart 8 Deluxe | [0100152000022000](games/0100152000022000.md) | Eden local wireless room over the Steam UDP tunnel | 🚧 two local instances: Wireless Play race and keyboard driving pass with 4.0.1 + firmware 22.5.0 | native route + identity injection + local adapter: the real Online Play menu authenticates (login ticket, secure connection, station registration); private-room create/join and race unsupported; two-PC relay and controllers unverified |
| Mario Kart World (Switch 2) | 0400C3F00006E000 | none yet: Eglantine has no `--uscl-room` (port uscl-eden 0003) | 🟠 offline: plays from the home screen, controller auto-mapped; racing ~47–48 fps on an i5-10600K + RTX 4060 ([uscl-eglantine](uscl-eglantine/README.md)) | rooms over Steam; racing at 60 needs the GPU back thread faster |
| Nintendo Switch Sports Resort (Switch 2) | 04008E001F098000 | none yet | 🟠 offline: boots and plays through its intro movie, the island tour and the first customization to the main sports menu and into a Tennis match at 60 fps (10-minute run, no GPU error; fixed by 0010). The match waits at the serve: serving takes a motion swing, which button input doesn't give ([uscl-eglantine](uscl-eglantine/README.md)) | play the sports; rooms (port uscl-eden 0003) |

## Next up (PS3)
Ordered by how much existing work each one reuses. Serials and services marked `?` are from memory: confirm them
with `np-profile.py` on your own dump before starting.

| Game | Serial | Online service | Reuses | Status |
|---|---|---|---|---|
| Call of Duty: Black Ops | [BLUS30591](games/BLUS30591.md) | Demonware (cod7, T5) | uscl-dw (BO2 LSG); needs T5 lobby | 🚧 Demonware title id = 5185 captured + added (patch 0021); hits the BO2-style LSG; live re-test pending dw restart (2026-11-07) |
| Call of Duty: Modern Warfare 3 | ? | Demonware ? | BO2's Demonware | 📋 |
| Call of Duty: Ghosts | ? | Demonware ? | BO2's Demonware | ⬜ |
| Call of Duty: World at War | ? | Demonware ? | BO2's Demonware | ⬜ |
| Call of Duty 4: Modern Warfare | ? | Demonware ? | BO2's Demonware | ⬜ |
| Battlefield 3 | ? | Blaze ? | the heat2 login (NHL/Madden) + Skate 3's Blaze work | 📋 |
| FIFA (2012–2014) | ? | Blaze ? | the heat2 login (NHL/Madden) + Skate 3's Blaze work | ⬜ |
| Need for Speed: Hot Pursuit / Most Wanted (2012) | ? | Blaze ? | the heat2 login (NHL/Madden) + Skate 3's Blaze work | ⬜ |
| Mass Effect 3 | ? | Blaze ? | the heat2 login (NHL/Madden) + Skate 3's Blaze work | ⬜ |
| LittleBigPlanet 1 / 2 | ? | ? | profile first | ⬜ |
| Uncharted 2 / 3 | ? | ? | profile first | ⬜ |
| Killzone 2 / 3 | ? | ? | profile first | ⬜ |
| Gran Turismo 5 | ? | ? | profile first | ⬜ |
| Midnight Club: Los Angeles | [BLUS30442](games/BLUS30442.md) | GameSpy (+ Sake) | GCI's GameSpy revival | ⬜ re-profiled 2026-11-07: GameSpy, not Rockstar |
| LittleBigPlanet 3 | [BCUS98362](games/BCUS98362.md) | PSN (Matching2) | RPCN directly, like Minecraft | 🧪 boots + connects to RPCN (2026-11-07); co-op via Matching2 should work, two-copy test next |
| NHL 15 | [BLUS31436](games/BLUS31436.md) | Blaze 3.19 (ProtoSSL) | Madden's Blaze 3.x work (`uscl-blaze`) | ⬜ profiled 2026-11-07: same 3.x codec blocker as Madden |
| GTA IV, Red Dead Redemption | ? | own (Rockstar) ? | GTA V's ROS work | ⬜ |

## No online multiplayer
| Game | Serial |
|---|---|
| Spider-Man: Shattered Dimensions | BLUS30499 |
| Spider-Man: Edge of Time | BLUS30760 |

## Wii (Dolphin)
A second platform, via Dolphin instead of RPCS3 (notes in `uscl-dolphin/`). Early Wii games have no online service
to revive, so online comes from **Dolphin NetPlay** (lockstep input sync, carries Wii Remote motion) tunnelled over
Steam with `uscl-bridge host dolphin` (`udp:2626`, ENet).

| Game | ID | Online route | Status | Next step |
|---|---|---|---|---|
| Wii Sports + Wii Sports Resort | [SP2E01](games/SP2E01.md) | no native online → Dolphin NetPlay over the tunnel | ✅ two PCs over Steam (Linux host, Windows joiner): Tennis with motion, no desync in 4 min (2026-11-14) | join from the Friends list; two-player match with motion pads |

The *online*-capable "Wii Sports" are later/other platforms, not ready yet: **Wii Sports Club** (Wii U) needs a
Nintendo-Network/Quazal-NEX stand-in (Pretendo doesn't support it online yet) — a future `uscl-cemu`; **Nintendo
Switch Sports** runs on live Switch Online — a future `uscl-ryujinx` LDN tunnel. See `uscl-dolphin/README.md`.

## Nintendo 3DS (Azahar)
A third platform, via **Azahar** (Citra successor; notes in `uscl-3ds/`). Early-shutdown reality: Nintendo's 3DS
online ended April 2024. Two paths: **Azahar rooms** (local/Download-Play multiplayer, `uscl-bridge host 3ds`,
`udp:24872`, ENet) work now; **worldwide online** (MK7 global, Pokémon GTS) needs a future **Pretendo/NEX** stand-in.
Our Azahar build (2126.2 + `uscl-3ds/patches`) boots games by path under XWayland with OpenGL; games are decrypted,
no keys needed. 2026-11-14: two copies in one `azahar-room` raced MK7 locally; the home screen hosts the room and
its Azahar joins it (see `uscl-3ds/README.md`).

| Game | Multiplayer | USCL path | Status |
|---|---|---|---|
| Mario Kart 7 | local + worldwide | rooms (local) now; Pretendo (worldwide) | 🟡 local race between two copies in one room (2026-11-14); online stops at frd:u game authentication |
| Luigi's Mansion: Dark Moon | co-op (ScareScraper) | rooms (local co-op) | 📋 profiled |
| Pokémon X / Y / Omega Ruby / Ultra Sun / Ultra Moon | trade/battle (local) + GTS online | rooms (local); Pretendo (GTS) | 📋 profiled |
| New Super Mario Bros. 2 | co-op (local) | rooms (local co-op) | 🟠 co-op connects, map in sync; drops at level load on the test PC (GPU crashes there), retest |
| Super Mario 3D Land; Zelda OoT3D / MM3D / ALBW | single-player (ALBW StreetPass only) | runs on USCL, no online | ⬜ no MP |

## Nintendo DS (melonDS)
Via **melonDS** (notes in `uscl-melonds/`). Battles and trades are the games' local wireless (melonDS LAN mode over the
tunnel, planned). Pokémon HeartGold also gets a **shared overworld**: a per-player agent (`uscl-melonds/hgss_world.py`)
reads each player's position through melonDS's GDB stub and draws the others as overworld NPCs.

| Game | Game code | Multiplayer route | Status | Next step |
|---|---|---|---|---|
| Pokémon HeartGold (USA rev 0) | [IPKE](games/IPKE.md) | shared overworld agent + local wireless battles over the tunnel | 🧪 two melonDS copies on one PC: each player sees the other on the same map, following their steps (2026-11-13) | players walk smoothly; in-game code box (L+R) hosts / joins Steam sessions, joining untested across PCs; talking to another player opens a BATTLE / TRADE (POKéMON, ITEM) menu; the other player gets an in-game YES/NO request; an accepted BATTLE takes both to the Colosseum desk and home again after the link battle, the link started by the agents (patched melonDS) | two PCs over Steam (D2), then trades (D4) |

## Routes (how much work a game is)
- **PSN only:** RPCN plus the session tunnel already carry it. Test it and fix small things. No reverse engineering.
- **Demonware / Blaze:** our own stand-in server for that service, shared by every game on it. The first game is
  slow (BO2 for Demonware in `uscl-dw`, Skate 3 / NBA Jam for Blaze in `uscl-blaze`); later ones add their title ID, server names and the extra services
  their menus call.
- **Community server exists:** the host runs it and the bridge forwards its ports (`uscl-bridge host <preset>`).
- **LAN / system link only:** one shared virtual-LAN feature in the bridge (not built yet).
- **Own publisher servers:** a new stand-in per publisher.

## Adding a game
1. Boot it to the menu, run `./np-profile.py` on the log, and add the row here with the service it shows.
2. If you need to look inside: `./unself.py <EBOOT.BIN> <out.elf>` (never commit game files).
3. Write `games/<serial>.md`: how it goes online, the plan, open questions. Keep both up to date as it moves.
