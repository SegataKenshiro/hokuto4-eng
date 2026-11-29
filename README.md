# Hokuto no Ken 4: Shichisei Haken Den — English Translation

English translation patch for **Hokuto no Ken 4: Shichisei Haken Den - Hokuto Shinken no Kanata e**
(Famicom, 1991), the Japan-only Fist of the North Star RPG by Toei Animation and Shouei System.

Years after Kenshiro's saga, a young heir of the Hokuto Soke sets out to become the successor of
Hokuto Shinken, while the Dark Nanto and the Gento Koken rise again.

**Version 1.0 — 29 November 2026.** Download the patch from the
[Releases](../../releases) page or from the [`patch`](patch) folder.

Also on Romhacking.net: https://www.romhacking.net/translations/8239/

| | | |
|---|---|---|
| ![Title](images/1-title.png) | ![Start menu](images/2-start-menu.png) | ![Prologue](images/3-prologue.png) |
| ![Name entry](images/4-name.png) | ![Field menu](images/5-menu.png) | ![Shop](images/6-shop.png) |
| ![Battle](images/7-battle.png) | | |

## What you need

The standard No-Intro Japanese ROM
`Hokuto no Ken 4 - Shichisei Haken Den - Hokuto Shinken no Kanata e (Japan).nes`,
256 KB + 16-byte header (262,160 bytes):

| | |
|---|---|
| CRC32 whole file | `2CDE09BE` |
| CRC32 without header | `63469396` |
| MD5 | `D72FC0676AE28FBDDE98FBBBAF1E1AB2` |
| SHA-1 | `8272EA411A97EB9C30A42A6D33FEF50CD7940374` |

The ROM is not included and never will be.

## How to apply

Apply the `.ips` file to the ROM with any IPS patcher (Lunar IPS, Floating IPS,
[Rom Patcher JS](https://www.marcrobledo.com/RomPatcher.js/)). The result is a 512 KB ROM:

| | |
|---|---|
| Size | 524,304 bytes |
| CRC32 | `1A9EF5F2` |
| MD5 | `864109B1652B378EF281F506CE7B53F5` |
| SHA-1 | `46B2F759481334BE5F7F90DF367E304EECF3FDB6` |

The translated ROM is bigger than the original: the English script did not fit in the
cartridge's 256 KB, so the patch expands it to 512 KB (the same MMC1 board as Dragon Quest III
and IV, "SUROM"). Modern emulators detect it on their own (Mesen, FCEUX, Nestopia, puNES, MAME,
RetroArch). On real hardware you need a flash cart that supports 512 KB MMC1 (Everdrive,
PowerPak); on a reproduction cartridge you need a 512 KB board, not the game's original one.

## What is translated

- All dialogue (about 700 messages), translated from the Japanese script and reviewed line by
  line against the original.
- Item, equipment, technique, town, character and enemy gang names.
- Command, status, equipment, item, shop and dojo menus, start menu, text speed.
- Battle: commands, messages, damage and status effects.
- Name entry grid with Latin letters.
- Ending: the character captions.
- Title screen: translation credits.
- New font with uppercase and lowercase letters.
- Widened windows where needed: command menu, item list, equipment, techniques, shop price list.

## Translation choices

- Names and terms follow the Japanese original and the usual English fandom spelling:
  Hokuto Shinken, Nanto Seiken, Raoh, Toki, Yuria, Rin, Bat.
- The enemies' famous death cries stay as they are: *Abeshi!*, *Hidebu!*, *Tawaba!*
  And Kenshiro still shouts *"Atatata!"*.
- Some names are shortened in the menus for space: party members (Kaze for Kazemaru, Yasha for
  Kuroyasha, Ken for Kenshiro) and enemy gangs in battle. Dialogue always uses the full names.

The full glossary is in [`script/glossary.md`](script/glossary.md).

## What stays in Japanese

- The title logo, left untouched on purpose.
- The "THE END" graphic of the ending.

## The script

The [`script`](script) folder holds the English text as it goes into the ROM:

- `dialogue/block1.json` … `block8.json` — all the messages, keyed by message number.
- `names/namesA.json`, `names/namesB.json` — items, equipment, techniques, places, characters,
  enemy gangs.
- `commands.json` — the battle and field commands.
- `glossary.md` — the binding terminology.

Control codes inside the text: `[eroe]` is the hero's name, `[F2]`…`[F6]` are names and numbers
filled in by the game, `[pausa]` is a short pause, `[attendi]` waits for a button, `[fine]`
ends the message. `「` opens a spoken line, `※` marks a line with no speaker name.

## Technical notes

- Script and font live in the new upper half of the ROM; a small hack to the dialogue engine
  reads them from there. The font is written directly into the original compressed graphics,
  so battles use it too.
- Tested in emulation (MAME and Mesen): prologue, menus, shop, battle, saving.
  Not yet tested on original hardware: reports are welcome in the [Issues](../../issues).
- An Italian translation by the same author is also available:
  [hokuto4-ita-patch](https://github.com/SegataKenshiro/hokuto4-ita-patch)
  (on Romhacking.net: https://www.romhacking.net/translations/8229/).

## Credits

(C)2026 English translation: Segata Kenshiro

This is a free fan work, not affiliated with Toei Animation, Shouei System or the rights holders
of Hokuto no Ken.
