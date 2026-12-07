# Find (Ashita v4) with /finddump

A modified copy of the **Find** addon for Ashita v4, adding a `/finddump` command that writes your full inventory to a text file.

Original addon by MalRD, zombie343, and sippius (v4). Version 3.1.0. MIT licensed.

## What /finddump does

Writes every item in every bag to a plain text file, grouped by bag, sorted alphabetically, with stack counts. Storage slips are listed with the gear actually stored on them underneath — so you can see what's on your slips without visiting a Porter Moogle.

It is read-only. It reads inventory from memory and writes one text file. No automation, no network activity, no combat advantage.

Built for checking LuAshitacast gear profiles against items you actually own, offline.

## Usage

    /finddump

Writes to `config\addons\find\gear_dump_charactername.txt` inside your Ashita install folder.

You don't need to make that folder yourself. The addon creates it automatically the first time it loads.

Or give it a path of your own (the folder in the path must already exist):

    /finddump C:\path\to\gear_dump.txt

The filename includes your character name, so running it on a second character won't overwrite the first one's dump.

## Other commands (unchanged from the original)

- `/find <item>` — search your bags for an item
- `/findmore <item>` — same, but also searches item descriptions
- `/finddupes` — list items taking up more than one slot
- `/findslips` — list items you own that can be stored on slips
- `/findslips <1-27>` — same, for one specific slip

## Install

1. Download the newest version from the **Releases** section on the right side of this page (the one marked **Latest**) and open the zip.
2. Copy `find.lua` into your Ashita `addons\find\` folder, replacing the one there. Keep a backup of the original.
3. In game, type `/addon reload find` (or restart the game). The new code doesn't run until the addon reloads.

## HorizonXI

Approved by HorizonXI staff on August 6, 2026 (ticket #addon-0008).

## License

MIT, as the original. See the header in find.lua.
