# Kiwi Laser Store: Ports, Emulators and Recomps for Pandora Box Arcade Machines

Free downloads for Linux-based Pandora Box arcade machines (Pandora Box DX, Saga DX, CX): RetroArch, EmulationStation, MAME 2010, DOSBox, Amiga, and native ports such as OutRun, Mario Kart 64, Prince of Persia and Street Fighter III.
Most ports need your own game files. They work with the [Kiwilaser custom firmware](https://github.com/Kiwi-Laser) and on cards that run Pandory. [Is my box supported?](https://github.com/Kiwi-Laser/installer#supported-pandoras-box-models)

These are the versions we consider **stable**. Every file is on this store's own [releases page](https://github.com/Kiwi-Laser/catalog/releases). Newer versions that are still being tested are at [Poligraf](https://github.com/Poligraf/pandorydx-binaries).

**Jump to:** [Arcade](#arcade) · [Emulators](#emulators) · [Games and game engines](#games-and-game-engines) · [Recomps](#recomps) · [Pandory cards](#pandory-cards)

## How to get them

- **With the [Kiwilaser Installer](https://github.com/Kiwi-Laser/installer)**: put your finished card into the PC and choose **Store**. It shows what is new for your card, copies what you mark
  and keeps your saves and settings. It works for kiwilaser cards and for cards that still run Pandory.
- **By hand:** unpack the zip and copy its folders `pandory` and `roms_pandory` onto the top level of the card.

No commercial games are included. "What you add" says which files of your own a package needs.

## Arcade

| Package | What it is | What you add | Version | Download | Source |
|---|---|---|---|---|---|
| **CannonBall (OutRun)** | Enhanced OutRun engine | OutRun ROMs, see pandory/cannonball/README.txt | 2026-12-17 | [cannonball.zip](https://github.com/Kiwi-Laser/catalog/releases/download/cannonball-2026121701/cannonball.zip) | [source](https://github.com/Poligraf/cannonball/tree/pandorydx-20261217) |
| **Hypseus Singe (laserdisc games)** | LaserDisc games (Daphne and Singe) | laserdisc games, see pandory/hypseus/README.txt | 2026-12-30 | [hypseus.zip](https://github.com/Kiwi-Laser/catalog/releases/download/hypseus-2026123001/hypseus.zip) | [source](https://github.com/Poligraf/hypseus-singe-2.12.1/tree/pandorydx-20261230) |
| **Marvel vs. Capcom 2** | Native port, the arcade game and the Dreamcast version | your game files, see pandory/mvc2/README.txt | 2026-12-28 (2) | [mvc2.zip](https://github.com/Kiwi-Laser/catalog/releases/download/mvc2-2026122802/mvc2.zip) | [source](https://github.com/Poligraf/mvc2-naomi-dc/tree/pandorydx-20261228-2) |
| **NBA Jam** | NBA Jam, Tournament Edition and Hangtime; NBA Jam at full speed since the version of 2026-12-30 | nbajam.zip, nbajamte.zip, nbahangt.zip or nbamht.zip in pandory/nbajam/roms | 2026-12-30 | [nbajam.zip](https://github.com/Kiwi-Laser/catalog/releases/download/nbajam-2026123001/nbajam.zip) | [source](https://github.com/Poligraf/NBA-JAM---Recompiled/tree/pandorydx-20261230) |
| **OutRunners** | Native port of the Sega arcade game | orunners.zip in pandory/outrunners | 2026-12-22 | [outrunners.zip](https://github.com/Kiwi-Laser/catalog/releases/download/outrunners-2026122201/outrunners.zip) | [source](https://github.com/Poligraf/outrunners-port/tree/pandorydx-20261222) |
| **Street Fighter III** | New Generation, native port of the arcade program | sfiiin.zip in pandory/sfiii/roms | 2026-12-26 | [sfiii.zip](https://github.com/Kiwi-Laser/catalog/releases/download/sfiii-2026122601/sfiii.zip) | [source](https://github.com/Poligraf/sfIII-cps3-port/tree/pandorydx-20261226) |
| **Teenage Mutant Ninja Turtles** | The arcade game and the console version | the arcade ROMs, see pandory/tmnt/README.txt | 2026-12-16 (2) | [tmnt.zip](https://github.com/Kiwi-Laser/catalog/releases/download/tmnt-2026121602/tmnt.zip) | [source](https://github.com/Poligraf/tmnt-port/tree/pandorydx-20261216-2) |
| **The Simpsons** | The arcade game | simpsons.zip in pandory/simpsons | 2026-12-16 | [simpsons.zip](https://github.com/Kiwi-Laser/catalog/releases/download/simpsons-2026121601/simpsons.zip) | [source](https://github.com/Poligraf/simpsons-port/tree/pandorydx-20261216) |
| **In the Hunt** | Native port of the Irem arcade game, imports your own ROM on first start | inthunt.zip (MAME ROM) in pandory/inthehunt, see pandory/inthehunt/README.txt | 2026-12-28 | [inthehunt.zip](https://github.com/Kiwi-Laser/catalog/releases/download/inthehunt-2026122801/inthehunt.zip) | [source](https://github.com/Poligraf/inthehunt/tree/pandorydx-20261228) |

## Emulators

| Package | What it is | What you add | Version | Download | Source |
|---|---|---|---|---|---|
| **Amiberry (Amiga)** | Amiga (A500, A600, A1200) | Kickstart ROMs in roms_pandory/bios | 2026-12-30 | [amiberry.zip](https://github.com/Kiwi-Laser/catalog/releases/download/amiberry-2026123001/amiberry.zip) | [source](https://github.com/Poligraf/amiberry/tree/pandorydx-20261230) |
| **DOSBox** | DOS, with a game list and an on-screen keyboard | DOS games, each in a folder in pandory/dosbox/games | 2026-12-18 | [dosbox.zip](https://github.com/Kiwi-Laser/catalog/releases/download/dosbox-2026121801/dosbox.zip) | [source](https://github.com/Poligraf/dosbox-pandorydx/tree/pandorydx-20261218) |
| **FCEUX (NES)** | NES / Famicom | NES games in roms_fc | 2026-12-17 | [fceux.zip](https://github.com/Kiwi-Laser/catalog/releases/download/fceux-2026121701/fceux.zip) | [source](https://github.com/Poligraf/fceux/tree/pandorydx-20261217) |
| **Reicast (Dreamcast)** | Sega Dreamcast for one or two players; Marvel vs. Capcom 2, Soulcalibur, Space Channel 5, Crazy Taxi 2, Sonic Adventure 2 and Jet Set Radio run at the console's speed | your own Dreamcast games (.chd, .gdi or .cue) in pandory/reicast/games and your own BIOS files in pandory/reicast/data, see README.txt in pandory/reicast | 2027-01-01 | [reicast.zip](https://github.com/Kiwi-Laser/catalog/releases/download/reicast-2027010101/reicast.zip) | [source](https://github.com/Poligraf/reicast-emulator/tree/pandorydx-20270101) |
| **Flycastrophe (Atomiswave, Dreamcast)** | Atomiswave and Dreamcast for one or two players; Dolphin Blue runs at the arcade machine's speed. For Dreamcast games Reicast is faster | your own Atomiswave games (.zip) and Dreamcast games (.chd, .gdi or .cue) in pandory/flycastrophe/games and your own BIOS files in pandory/flycastrophe/data, see README.txt in pandory/flycastrophe | 2027-01-01 (3) | [flycastrophe.zip](https://github.com/Kiwi-Laser/catalog/releases/download/flycastrophe-2027010103/flycastrophe.zip) | [source](https://github.com/Poligraf/Flycastrophe/tree/pandorydx-20270101-3) |

## Games and game engines

| Package | What it is | What you add | Version | Download | Source |
|---|---|---|---|---|---|
| **Commander Genius (Commander Keen)** | Commander Keen 1 to 6 | Commander Keen game files, see pandory/cgenius/README.txt | 2026-12-30 | [cgenius.zip](https://github.com/Kiwi-Laser/catalog/releases/download/cgenius-2026123001/cgenius.zip) | [source](https://github.com/Poligraf/Commander-Genius/tree/pandorydx-20261230) |
| **FreeSpace 2 Open** | Space combat | a USB keyboard and a USB mouse, and all .vp files of FreeSpace 2 in pandory/fs2open | 2026-12-25 | [fs2open.zip](https://github.com/Kiwi-Laser/catalog/releases/download/fs2open-2026122501/fs2open.zip) | [source](https://github.com/Poligraf/fs2open.github.com/tree/pandorydx-20261225) |
| **International Superstar Soccer Deluxe** | Native port of the Super Nintendo game | your ROM, see pandory/issd/README.txt | 2026-12-16 | [issd.zip](https://github.com/Kiwi-Laser/catalog/releases/download/issd-2026121601/issd.zip) | [source](https://github.com/Poligraf/issd-native/tree/pandorydx-20261216) |
| **Jazz Jackrabbit 2** | Engine for Jazz Jackrabbit 2 | the original game's files in pandory/jazz2/Source | 2026-12-21 | [jazz2.zip](https://github.com/Kiwi-Laser/catalog/releases/download/jazz2-2026122101/jazz2.zip) | [source](https://github.com/Poligraf/jazz2-native/tree/pandorydx-20261221) |
| **NHL '94** | Native port of the Mega Drive game | your cartridge ROM, see pandory/nhl94/README.txt | 2026-12-22 | [nhl94.zip](https://github.com/Kiwi-Laser/catalog/releases/download/nhl94-2026122201/nhl94.zip) | [source](https://github.com/Poligraf/ninety-four/tree/pandorydx-20261222) |
| **OpenClaw (Captain Claw)** | Engine for Captain Claw | CLAW.REZ from your own CD in pandory/openclaw | 2026-12-30 | [openclaw.zip](https://github.com/Kiwi-Laser/catalog/releases/download/openclaw-2026123001/openclaw.zip) | [source](https://github.com/Poligraf/OpenClaw/tree/pandorydx-20261230) |
| **OpenJazz (Jazz Jackrabbit)** | Engine for Jazz Jackrabbit 1 | the original game's files in pandory/openjazz/data | 2026-12-22 (3) | [openjazz.zip](https://github.com/Kiwi-Laser/catalog/releases/download/openjazz-2026122203/openjazz.zip) | [source](https://github.com/Poligraf/openjazz/tree/pandorydx-20261222-3) |
| **OpenTyrian** | The shoot-em-up Tyrian, free game files included | nothing | 2026-12-22 | [opentyrian.zip](https://github.com/Kiwi-Laser/catalog/releases/download/opentyrian-2026122201/opentyrian.zip) | [source](https://github.com/Poligraf/opentyrian/tree/pandorydx-20261222) |
| **Prince of Persia (SDLPoP)** | The first Prince of Persia, ready to play | nothing | 2026-12-30 | [sdlpop.zip](https://github.com/Kiwi-Laser/catalog/releases/download/sdlpop-2026123001/sdlpop.zip) | [source](https://github.com/Poligraf/SDLPoP/tree/pandorydx-20261230) |
| **SpaghettiKart (Mario Kart 64)** | Native port of the Nintendo 64 game, full speed with one and two players | mk64.o2r in pandory/spaghettikart: SpaghettiKart 1.0.0 on a PC makes it from your own US ROM, see README.txt there | 2026-12-29 | [spaghettikart.zip](https://github.com/Kiwi-Laser/catalog/releases/download/spaghettikart-2026122901/spaghettikart.zip) | [source](https://github.com/Poligraf/SpaghettiKart/tree/pandorydx-20261229) |
| **Super Smash Bros. (Nintendo 64)** | Native port of the Nintendo 64 game, full speed, for one and two players | your own US ROM as rom.z64 (not zipped) in pandory/ssb64, see README.txt there | 2026-12-30 | [ssb64.zip](https://github.com/Kiwi-Laser/catalog/releases/download/ssb64-2026123001/ssb64.zip) | [source](https://github.com/Poligraf/miyoo64/tree/pandorydx-20261230) |
| **Vulture (NetHack)** | NetHack with isometric graphics; needs a keyboard and a mouse | nothing | 2026-12-25 | [vulture.zip](https://github.com/Kiwi-Laser/catalog/releases/download/vulture-2026122501/vulture.zip) | [source](https://github.com/Poligraf/vulture-pandorydx/tree/pandorydx-20261225) |

## Recomps

Arcade games turned into programs of their own. The installer builds them on your PC from your own ROMs, so there is nothing to download by hand:
choose **Store** and mark them. On Windows this needs WSL, Microsoft's Linux part of Windows; the installer sets it up and tells you first
[what Windows will ask, and why](https://github.com/Kiwi-Laser/installer#what-windows-will-ask-you-and-why). Ports need nothing of the kind.

Measured on a Pandora Saga DX 5000: Killer Instinct 1 and 2 at 59.5 fps on all 24 stages with frameskip off, and 16 of the 96 Capcom games at 59.6 fps with every picture drawn.
The other 80 can be built, but nobody has tried them on a box yet. NBA Jam runs at its own 54.7 fps with every picture drawn (one player); its followers can be built, but are not tried yet. [More measured games](https://github.com/Kiwi-Laser#measured-speed-on-a-real-box)

| Recomp | What it is | What you add | Version | Source |
|---|---|---|---|---|
| **CPS-1 and CPS-2 recomps** | Capcom arcade games such as Final Fight, 96 in all | your ROM sets as zips (CPS-2 games with their .key file, as in a current MAME) | 2026-12-30 | [cps2recomp](https://github.com/Poligraf/cps2recomp), GPL-3.0 |
| **Killer Instinct 1 and 2 (UltraCombo)** | The two arcade games | MAME's kinst.zip + kinst.chd and/or kinst2.zip + kinst2.chd | 2026-12-31 | [UltraCombo](https://github.com/Poligraf/UltraCombo), MIT |
| **NBA Jam and Hangtime** | Midway's basketball games: NBA Jam, Tournament Edition, Hangtime and Maximum Hangtime | MAME's nbajam.zip, nbajamte.zip, nbahangt.zip or nbamht.zip | 2026-12-30 | [NBA JAM Recompiled](https://github.com/Poligraf/NBA-JAM---Recompiled/tree/pandorydx), BSD-3-Clause |

## Pandory cards

For cards that still run Pandory. A kiwilaser card has its own copies of these, and the Store in the installer updates them too.

| Package | What it is | What you add | Version | Download | Source |
|---|---|---|---|---|---|
| **EmulationStation, the menu** | Front end for the whole card | nothing | 2027-01-01 (2) | [es-pandory-82.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-es-2027010102/es-pandory-82.zip) | [source](https://github.com/Poligraf/es-pandorydx/tree/es-pandorydx-20270101-v82) |
| **RetroArch** | RetroArch 1.22.2 with 128 cores | nothing | 2027-01-01 | [retroarch.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-retroarch-2027010101/retroarch.zip) | [source](https://github.com/Poligraf/retroarch-pandorydx-builder/tree/retroarch-pandorydx-20270101) |
| **RetroArch for CRT TVs (ALPHA, not tested on a real CRT)** | RetroArch with a TV resolution for every game, in place of the normal one | a CRT TV or 15 kHz monitor: never use it on a computer monitor. Set the box to 384x224 first | 2026-12-29 | [retroarch-crt.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-retroarch-crt-2026122901/retroarch-crt.zip) | [source](https://github.com/Poligraf/retroarch-pandorydx-builder/tree/retroarch-crt-20261229) |
| **MAME 2010** | Arcade emulator, about 8,800 sets | MAME 0.139 games in roms/mame2010 | 2027-01-01 | [mame.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-mame-2027010101/mame.zip) | [source](https://github.com/Poligraf/mame/tree/pandorydx-20270101) |
| **MAME 2010 for CRT TVs (ALPHA, not tested on a real CRT)** | Arcade emulator with a TV resolution for every game, next to the normal one | a CRT TV or 15 kHz monitor: never use it on a computer monitor. Set the box to 384x224 first. MAME 0.139 games in roms/mame2010 | 2027-01-01 | [mame_crt.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-mame-crt-2027010101/mame_crt.zip) | [source](https://github.com/Poligraf/mame/tree/pandorydx-crt-20270101) |
| **OpenBOR 6297** | Beat-'em-up engine | paks in pandory/openbor/Paks | 2026-12-15 | [openbor6297.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-openbor6297-2026121501/openbor6297.zip) | [source](https://github.com/Poligraf/openbor-6297/tree/pandorydx-20261215) |
| **OpenBOR 6391** | Beat-'em-up engine, newer version | paks in pandory/openbor/openbor-6391/Paks | 2026-12-15 | [openbor-6391.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-openbor6391-2026121501/openbor-6391.zip) | [source](https://github.com/Poligraf/openbor-6391/tree/openbor-6391-pandorydx-20261215) |
| **Geolith (Neo Geo)** | The accurate Neo Geo emulator | Neo Geo games as .neo files, see pandory/geolith/README.txt | 2026-12-25 | [geolith.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-geolith-2026122501/geolith.zip) | [source](https://github.com/Poligraf/geolith-pandorydx/tree/pandorydx-20261225) |
| **Nestopia (NES)** | The accurate NES emulator | NES games in roms_fc | 2026-12-21 (2) | [nestopia.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-nestopia-2026122102/nestopia.zip) | [source](https://github.com/Poligraf/nestopia-pandorydx/tree/pandorydx-20261221-2) |
| **Snes9x (SNES)** | Super Nintendo | SNES games in roms_sfc | 2026-12-30 | [snes9x.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-snes9x-2026123001/snes9x.zip) | [source](https://github.com/Poligraf/snes9x/tree/pandorydx-20261230) |
| **Genesis Plus GX (Mega Drive)** | Mega Drive, Master System, Game Gear, Sega CD | Mega Drive games in roms_md | 2026-12-17 | [genesis.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-genesis-2026121701/genesis.zip) | [source](https://github.com/Poligraf/Genesis-Plus-GX/tree/pandorydx-20261217) |
| **VICE (C64)** | Commodore 64 | C64 games, see pandory/vice/README.txt | 2026-12-30 | [vice_c64.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-vice-2026123001/vice_c64.zip) | [source](https://github.com/Poligraf/vice-3.10-pandorydx/tree/pandorydx-20261230) |
| **mpv (videos and music)** | Media player with a file browser | your videos and music | 2026-12-16 | [mpv.zip](https://github.com/Kiwi-Laser/catalog/releases/download/pandory-mpv-2026121601/mpv.zip) | [source](https://github.com/Poligraf/pandorydx-toolchain/tree/pandorydx-mpv-20261216) |

---

`index.json` is the list the installer reads, `index.sig` its signature; a list that is not signed is ignored. `files/` holds the recomp builders (scripts and source code).
This page and the list are made by a program: do not edit them by hand. How the store works: [CATALOG.md](https://github.com/Kiwi-Laser/installer/blob/main/CATALOG.md).
