# Kiwilaser catalogue

The list of everything the [Kiwilaser Installer](https://github.com/Kiwi-Laser/installer) can build, add or update: recomps, ready ports, and newer
parts of kiwilaser itself. The installer reads it by itself; there is nothing
to download here by hand.

- `index.json`: what there is, with versions and checksums. `index.sig`: its signature. The installer ignores a list that is not signed.
- `files/`: the recomp packs and newer parts. Ports are taken from their own GitHub releases. The packs hold builder scripts and source code, **no games**: every game is built on your own PC from your own ROMs.

| Pack | Games | Source | Licence |
|---|---|---|---|
| `cps2` | CPS-1 and CPS-2 | [cps2recomp](https://github.com/Poligraf/cps2recomp), Pandory port | GPL-3.0 |
| `ultracombo` | Killer Instinct 1 and 2 | [UltraCombo](https://github.com/Poligraf/UltraCombo), Pandory port | MIT |

Do not edit `index.json` by hand: the signature would no longer match. How to add or update a pack:
[CATALOG.md](https://github.com/Kiwi-Laser/installer/blob/main/CATALOG.md).
