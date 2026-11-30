# IMP3 – "Do ANY stuff on Amiga!" (by Juen)

**IMP3** is written by **Juen (Paweł Nowak)**, juen@cdlabel.info –
http://impbox.amiga.company, http://imp.amiga.company. The original release is on Aminet
(`mus/play/imp3`). This repository carries the unchanged program, **with the permission of the
author**, so that it can be installed and kept up to date with **WARP HUB** on Amigas with a Warp
card (and on any other Amiga).

One executable for any Amiga, any Kickstart and any OS. Over the network (bsdsocket.library) or
the impbox device it plays over 200 000 songs from the internet (MOD, SID, AHX, XM, DBM…), browses
a cloud disk and starts what is there with one click, uploads your own files, has chat channels,
network games with highscores, a GPT bot, AI pictures and web / PDF through impboy.

## Get it

- **WARP HUB:** the group *Programs* → IMP3 → Install.
- **By hand:** `releases/amiga/IMP3-<version>.zip`, `UnZip IMP3-<version>.zip -d Work:` and
  double-click `imp3`.

IMP3 updates itself and fetches the libraries it needs (drawers `libs`, `c`, `s`, `devs` next to it).

## Requirements

Any Amiga with a 68000 or newer (the rescue mode *climp* works from Kickstart 1.2), a TCP/IP stack
with bsdsocket.library or the impbox device.

## Layout

    releases/amiga/IMP3-<v>.zip      the release
    releases/amiga/IMP3/             the same unpacked (WARP HUB installs file by file)
    releases/amiga/IMP3.info         the drawer icon (WARP)
    docs/release/amiga/              the texts of doc/ (PL / EN / DE)

## Licence

IMP3 belongs to its author, Juen (Paweł Nowak). It is distributed here with his permission; ask
him before you distribute it elsewhere. The texts in `docs/` and the drawer icon belong to the
WARP HUB project.
