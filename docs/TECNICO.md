# Dragon Warrior Monsters (GBC): technical notes

Notes for anyone who wants to translate the game into another language. Everything was established from the US ROM through
disassembly and verified by running the game in an emulator, except where it says "unconfirmed".

- Base ROM: *Dragon Warrior Monsters (USA, Europe) (SGB Enhanced)*, 2 MiB, MBC5 with battery, CRC32 `E56C35B1`,
  SHA-1 `728e458d4b13cdc8a0026dc28c5a14f1d72d9da4`.
- Comparison: *Dragon Quest Monsters: Terry no Wonderland* (Japan), MBC3, CRC32 `4702C4F1`.
- Addresses in `bank:address` format (as the Game Boy sees them, `$4000` to `$7FFF` for switchable banks) or as an
  absolute offset in the file, with 6 digits (`bank * $4000 + address - $4000`).
- Values are in hexadecimal.
- External reference: the game's pages on Data Crystal (ROM map, RAM map,
  Notes and TBL). Their character table is the same as the one we deduced, and the RAM addresses in section 10 taken from
  there were checked against the memory of the running game.

## 1. Text engine

| Where | What |
|---|---|
| 00:05B6 | Starts a dialogue. Each text bank has `LD DE,list` followed by `CALL 05B6` |
| 00:05F6 | Copies a string to the buffer (the loop at 00:0601 reads from the current bank). Each bank has `LD DE,list` + `CALL 05F6` |
| 00:092F | Maps the text bank: reads the bank number from byte `$4000` and stores it in C824. Only two callers (05D4 and 05F6) |
| 00:062F | Per-frame reader: maps C824 and reads the next byte |
| 00:0D78 | Reads a control code parameter |
| 00:091A | Glyph address: bank 4F, `$4010 + code * 16` |
| 56:44CE | Dispatch table for codes E0 to FF (called by `rst $10`: H = bank, L = function index) |
| C829 / C82A | Lines and columns of the current window |

Banks 01 to 5F (except 20 and 40) store their own number in byte `$4000`. This is what the engine uses to know
which bank to read from.

In Japanese, the equivalent routines are at 00:0568 and 00:05A7.

## 2. Where the text is

- In each text bank, the address passed in `LD DE,nnnn` points to a **list of tables**. The selected
  table is in C822.
- Each table is a list of 2-byte pointers (little endian, within its own bank) to strings.
- Every string ends in **F0**.
- The US ROM has 24 text banks, 62 tables and 4,968 entries (4,392 distinct strings, about 278 KB).
  Several entries point to the same string, and some strings are suffixes of others.
- In this document, a table is called `bank.index` (for example 41.5) and an entry is called `bank.index:number`.

### Diversions to spare banks

The English text did not fit in the banks where the Japanese text was. Therefore, in banks 42, 43, 44, 45, 46, 48, 49 and 4E,
the high indices are diverted to spare banks (1A, 1B, 1F, 18 and 4F). The diversion is a routine with the pattern
`FA 23 C8 FE nn 38 ..`: it compares the requested index with `nn` and, above it, switches banks.

Because of this, some Japanese tables moved in the US version: JP 44.1, 47.1, 48.1, 4A.2, 4B.1,
4D.2 and 4E.1 became US 1B.1, 21.0, 1F.2, 22.0, 3F.0, 56.1 and 4F.1. To align US and JP, it is useful to compare the "skeleton"
of control codes in each entry: about 4,389 of the 4,968 entries match. The differences come from tables with
different sizes (41.2, 1F.2, 3F.0, 4C.5 and 4C.6) and from the debug menu.

### Tables that need care

| Table | What it is |
|---|---|
| 41.0 and 56.0 | Debug menu. It does not appear in normal gameplay |
| 41.4 | Monster family names: in the US ROM these are icon codes (10 to 18), not text |
| 41.5 | Monster names (9 columns) |
| 41.6 | Moves and spells (9 columns); entries above 160 repeat items from 41.8 in uppercase |
| 41.7 | Two-letter monster abbreviations |
| 41.8 | Items (9 columns) |
| 41.10 | Personalities (9 columns) |
| 41.2 | Miscellaneous labels; some of them only serve as a source for graphics (see section 7) |
| 4C.5 to 4C.7 | End credits |
| 4D.0 | Family text (19 columns) |

## 3. Control codes

Parameters (bytes that come after the code): E8 takes 2; E9, F8, F9, FB and FC take 1. The others take none.

| Code | Function |
|---|---|
| E0 to E6 | Same as FF (yes/no question) |
| E7 | Question variant (FF with C83C = 1) |
| E8 xx yy | Places the cursor at a position |
| E9 xx | Sound effect |
| EA / EB | Text voice (letter sound; C840 = 5B / 5A) |
| EC | Waits according to the message speed selected in the menu (06 0C 14 1A 20 28 30; speed 7 is manual, like FA F7) |
| ED | Start of battle message (sets bit 7 of C826) |
| EE | Redraws and scrolls the line |
| EF | New line (scrolls if on the last line) |
| F0 | End of string (or return from an inserted string) |
| F1 | Simple line break, without scrolling (fixed windows) |
| F2 | Clears the window and returns to the top |
| F3 | Cursor to the top without clearing |
| F4 / F5 | Fast text off / on |
| F6 | Hero's name (8 bytes starting at CA42) |
| F7 | Waits for a button press |
| F8 xx | Text speed |
| F9 xx | Inserts a variable string from C180 + xx (monster name, item, number); with C88A = 0B, reads from the ROM at 0D8A |
| FA | Shows the arrow on the next wait |
| FB xx | Timed wait |
| FC xx | Timed pause (battle) |
| FD / FE | Sets / clears bit 0 of C826 |
| FF | Yes/no question |
| 8D / 8E | Overlaid dakuten marks, inherited from Japanese |

Patterns used by the English text that are worth copying:

- `EF EE` breaks the line in a scrolling dialogue.
- `FA F7` waits with the arrow before continuing.
- In a multi-page speech, the end of each page follows the same sequence as the English text (`FA F7` and then
  `EF EE`). A page with a different structure can draw one line over another when scrolling.

## 4. Character table and font

### US ROM table

| Codes | Characters |
|---|---|
| 00 to 09 | 0 to 9 |
| 24 to 3D | A to Z |
| 3E to 57 | a to z |
| 5C 5E 5F 60 61 | `'` `,` `.` `;` `‥` |
| 62 | space |
| 63 64 65 | `!` `?` `"` |
| 66 to 71 | contractions ('l 't 's 'r 'm 'y 'v 'd 'e 'c 'n 'T) |
| 96 97 9B 9C 9D 9E 9F | `[` `]` `・` `-` `~` `/` `*` |
| A0 A1 A2 A3 A4 | `(` `)` `+` `:` `…` |
| A5 / A6 | "Lv" and "Ex" in a single tile |
| A7 to B5 | icons, arrows, zZ and © |
| B6 | `&` |
| 10 to 18 | icons (monster families) |

The Data Crystal table is the same as this one.

### Where the font is

- The dialogue font is **uncompressed** in bank 4F, at `$4010` (offset 0x13C000 + 0x10): one 16-byte 2bpp tile
  per code, with tile = code + 1.
- The engine copies each character's glyph to VRAM as it writes (section 5). Therefore, a new character drawn
  in the font appears in every dialogue without changing anything else.
- Codes 72 to 8B are not used by the English text. In this translation they were assigned:

| Code | Character | Code | Character | Code | Character |
|---|---|---|---|---|---|
| 72 | á | 7B | õ | 84 | Í |
| 73 | à | 7C | ú | 85 | Ó |
| 74 | â | 7D | ç | 86 | Ô |
| 75 | ã | 7E | Á | 88 | Õ |
| 76 | é | 7F | À | 89 | Ú |
| 77 | ê | 80 | Â | 8A | Ç |
| 78 | í | 81 | Ã | 8B | $ |
| 79 | ó | 82 | É | | |
| 7A | ô | 83 | Ê | | |

- Accent design in 8x8:
  - Lowercase a, e, o, u: accent on rows 0 and 1, row 2 empty, whole character on rows 3 to 7. With the accent
    touching the character, "ó" read as "ú".
  - Uppercase: accent on rows 0 and 1 and a 5-row uppercase body (2 to 6), with its base on row 6, the same
    as the other uppercase letters. To fit, the body loses a repeated row (in A, one of the legs; in E, I, O and U, a
    middle section) instead of moving down: with a 6-row body (2 to 7), the character sat one row below its neighbors.
    The body is wide, like an uppercase letter, not the narrow character from the US font, so that it does not read as lowercase. The acute
    and grave accents on uppercase letters are 3 pixels, like the acute accent on lowercase letters; with 2 pixels, Á read as A.
  - Uppercase Ç: 6-row C (0 to 5) and cedilla on rows 6 and 7. The C does not move down; only the cedilla goes below the baseline.
- Contractions (66 to 71) can be discarded in a translation that does not use them.

### Other fonts

- The menu font is different: compressed block 2E:30, loaded into VRAM 9000, with ids equal to the codes in the
  text font (digits, A-Z, a-z).
- Menu screens also use their own glyph sets (section 8).
- The title screen does not load the accent tiles.

## 5. Limits and what happens when you exceed them

- **Scrolling dialogue:** 18 columns and 2 lines per wait. Measured in the game, at C829/C82A. This applies to tables
  1B.1, 1F.2, 21.0, 22.0, 3F.0, 41.2, 42.0 to 49.0, 4A.x, 4B.0, 4E.0, 4F.1, 59.0 and 59.2.
- **Fixed windows:**
  - 18 x 2: battle 41.13, 41.14 and 4C.0 to 4C.5 (4C.3 has 15 x 2); also 41.9.
  - 18 x 3: descriptions 56.1 and 4D.1.
  - Others: 41.11 17 x 4; 41.12 15 x 2; 4C.6 19 x 10; 4C.7 14; 4D.0 19; 59.1 16 x 2; 59.3 13.
  - Unconfirmed: in fixed windows, the limit used is the largest English size; it has not been measured on screen.
- **Names:**
  - 9 columns: monsters, moves, items and personalities (41.5, 41.6, 41.8, 41.10).
  - 41.1 has 8; 41.3 has 4; 41.7 has 2.
- **Variables:**
  - `F6` (hero) takes up the length of the chosen name, up to 8.
  - `F9` can bring in a name up to 9 columns long.
  - A line with fixed text and a variable must fit with the longest possible name. Example: 15 columns of text
    plus a 9-column name do not fit in 18.

**What happens when you exceed them:**

- The engine writes each glyph to its own VRAM tile, in sequence: tile = base + line * columns + column.
- In a dialogue box, the 36 tiles (18 x 2) use ids B0 to D3 in area 8800-8FFF.
- A character beyond column 18 falls onto the line below. On the last line, it falls into D4 and beyond.
- D4 onward are menu letters (Y, E, S, G, L, V, H, M, P...). The overflowing text draws over them, and the
  defect appears on another screen later. Example: the YES in a question becomes "!ES", or the ITEM in the menu becomes
  "IT!M".
- It only returns to normal when the game reloads that set (for example, when changing areas).
- Before inserting text, simulate the screen: count columns per line, with variables at their maximum length, and check
  that each page has the original's scrolling structure. Measured this way, the English text has only 5 dialogue entries that exceed the
  limit (two with 19 columns including the hero's name and three from the tutorial with 3 lines).

## 6. Compressed graphics

**Loading routine** (00:1577, body at 00:1589):
- `DE` = bank in D and index in E; `HL` = destination in VRAM.
- In the bank, the pointer table starts at `$4001`, with 2 bytes per entry.
- Each entry is `[output size, 2 bytes][escape byte][stream]`.

**Stream format** (LZ77-like):
- Byte other than the escape: literal.
- Escape + `lo` + `x`: copy `(x & 15) + 4` bytes from the **absolute** position `((x >> 4) << 8) | lo` within the
  output itself, byte by byte (the copy can overlap itself).
- If `(x & 15) + 4` equals 19, the length is the next byte + 19.
- Source not yet written: the game subtracts $1000. If that lands before the start of the output, it writes 0; otherwise, it reads from there.
  A copy that goes past $FFF repeats the beginning of the output.
**Trap: the extended length addition is done in 8 bits** (00:15BB, `add a,$13`, counter at FFAF):
- A copy over 255 bytes wraps around, and 0 means 256.
- A compressor that allows copies up to 273 bytes (19 + 254) produces blocks that a naive decompressor reads correctly,
  but that the game reads incorrectly.
- In the game, the output becomes shorter and the following tiles land in the wrong place. This appears as empty squares in place of
  menu letters.
- Limit copies to 255 and make the verification decompressor wrap around like the game. No English block uses
  copies over 255.

**Organization:**
- Graphics banks: 23 to 3F, 5A and 5B. Banks 50, 51, 56 and 28 also have isolated blocks.
- In each bank, 29 of 30 entries end exactly where the next one begins. A block that grows does not fit in its original
  location: write it in the bank's free tail space (or in a free bank) and update the pointer at `$4001`.
- Apart from the dialogue font, there are no uncompressed tiles. To find text in images, you need to decompress all the
  blocks and inspect them, or take screenshots while the game is running.

**Examples:**
- 2E:30: menu font.
- 2E:0: YES, G, L, V, H, M, P and symbols, at 8D00.
- 2E:14 to 2E:19: glyph sets for the town screens, with many kana left over from Japanese.
- 5B:20 and 5B:21: title logo.

## 7. Windows and menus that are images

Many menu labels are not in the text tables: they are tilemaps that point to letter tiles loaded
from compressed blocks. Translating these labels means changing ids in the tilemap and, when a letter is missing, drawing the letter in a
free tile of the screen's glyph set.

**Window format:**
- `x y`, then the top border `fa ef.. fb`.
- Content lines `d8 fe <ids> ff`, bottom border `d8 fc ee.. fd`, end `d9`.
- The first content column is the cursor column (E0 = empty).
- The width comes from the data: the translated label has the same width as the original unless the window is rebuilt.

**Ids in VRAM on a menu screen:**
- D0 to FF: block 2E:0, at 8D00. D4 Y, D5 E, D6 S, DD G, DE L, DF V, E1 H, E2 M, E3 P, E4 `:`, E5 `/`, E6 `*`;
  E8 and E9 are cursors; borders; F0 to F9 are digits.
- 80 to AF: the screen's glyph set, at 8800.
- B0 to D3: dialogue text area (section 5).

**Sets by screen:**
- 2E:14: shop.
- 2E:15: vault.
- 2E:16: farm.
- 2E:17 and 2E:18: breeder.
- 2E:19: appraiser.
- Pause, status and battle plan use a set from bank 07 loaded from 2E:0D. In this translation it was
  replaced with a new set: the `11 0D 2E` loads now point to another block. The set did not have
  room for everything: the I in the bank 07 lines now comes from 2E:0 (D4, which already draws I since YES was replaced
  with SIM), and the freed tiles received full Ã and Ó glyphs (accent on rows 0 and 1, 5-row body on the same
  baseline as the other letters, as in the dialogue font). This provides MÃE (MOTHER), PRÓX NV (NEXT LV) and the NÃO (NO) entries in bank 07.
- The kana slots are not used by the English text and can hold new letters.
- Dynamic regions, which cannot hold fixed letters:
  - farm QUEM (WHO) list, at 80 to 8F;
  - breeder's save window, at A0 to AF (and DA to DC, icons);
  - appraiser's lists, at 70 to 9E, and a box at A4 to AF.

### Copies by area

The same menu appears in several banks. Every copy must be translated, otherwise the word reverts to English in an area.

- **Town:** banks 09, 0A and 12 have identical copies of the same window library (shop, vault, farm, breeder,
  appraiser, SIM/NÃO (YES/NO)).
- **Shop:** COMP/VEND/SAIR (BUY/SELL/EXIT). The window is 5 letter columns wide, and the 2E:14 set is loaded by the screen itself.
- **Battle** (banks 50 and 51, with a copy in 59):
  - The letters in LUTAR (FIGHT), ITEM, PLANO (PLAN), FUGA (RUN), target selection and recruitment come from a string table in
    bank 55 (55:48A9, read by 55:486D with C822 = 3, area 1548C6 to 154922 in the file).
  - These letters are drawn with the text font directly into VRAM by routines 55:4774 to 55:4813, called by
    `21 nn 55 d7` (entries 5 to 12).
  - Destinations by index: 1 at 97C0 (ids 7C to 7F); 9 at 8800 (80 to 8B); 3 at 8850 (85 to 98); 2 and 4 at 8800 (80 to 84);
    6 at 8850; 7 at 8860; 10 at 8820. Ids 85 to 8B are shared by indices 9 and 3.
  - The strings can be replaced in place, with the same length, and the window lines adjusted in the three banks.
  - Indices 0, 5 and 8 are leftovers from Japanese.
- **SIM/NÃO:**
  - YES is `e0 d4 d5 d6` in all banks. With D4 redrawn as I, SIM becomes `e0 d6 d4 e2` (S, I, M).
  - NO uses ids from each screen's set:
    - `9d 9c` on the farm and breeder screens;
    - `a8 a7` in the shop;
    - `a8 a9` on the take-the-monster-after-battle screen (bank 18, block 3F:3);
    - `e5 e6` in dialogue (bank 56, 2-tile block 56:10, loaded at 8E50 by `11 0a 56 21 50 8e` at 56:48A1);
    - `31 32` in the confirmation on the monster naming screen (banks 09, 0A and 12; window 09:6EB0, drawn at
      09:6775). The screen (09:617D) loads 2E:1E at 9000 (ids = font codes), 2E:1F at 8800 and 2E:20 at 8A00.
      Pointing load 09:61E2 to a copy of 2E:1F with Ã at id 81 (and Ê at 83), NÃO becomes `e0 31 81 32`.
  - Recruitment (take the monster or send it to the farm, banks 50 and 51): the `e0 9d 9e e0` window uses block 51:12
    (U, N, O), loaded at 89C0 by `21 c0 89 11 12 51 cd 77 15`.
  - Battle tutorial (bank 59, window 59:5F1C): uses the Japanese layout はい/いいえ (`e0 d4 e0 d5` / `e0 d5 d5 d6`),
    which became " Y E" / " EES" in English. Since this screen does not load 51:12, the letters for NÃO must be copied to
    free tiles by a hook in the screen routine (59:4F8E).
  - The copies of the same window at 50:7177, 51:6E53 and 59:6332 have no reference in their own bank.
- **Bank 15** (title, VS mode, link cable breeding):
  - Tilemaps with font 2E:30 at 9000 (ids = font codes) and 2E:31 at 8800.
  - Five `11 1f 2e 21 00 88` loads read 2E:31; to have Ã and Ê on these screens, point them to a copy of the block
    with the new letters.
  - The cable screens have not been tested.
- **Gate list:** it is not text. Routine 09:5FA2 reads one byte per gate: FF prints an empty entry
  9 columns wide; the others load image 56:(0F + n), consisting of 9 tiles with the name and `:` already drawn, via table
  09:5FE4. Table 41.2:095 to 110 contains the names, but the game displays the images.
- **Monster status sheet:** the word "family" is written instruction by instruction at 07:6DF8 (28 bytes). For a word
  of a different length, replace it with a loop that copies the string.
- **FIELD:** block 28:1F, loaded at 8900 by 19:43AE; tiles 22 to 24 (ids A6 to A8) are 3 8x8 sprites from
  metasprite 04:404E.
- **SKILLS:** block 2E:38 at 8A50 (12:63BD).

### Title, logo and Nintendo screen

- **Nintendo screen:** routine 5F:4455, block 56:0E at 9000, map 5F:669D, line 8.
- **Title:**
  - 5F:45C0 loads 5B:20 at 9000 (ids 00 to 7F) and 5B:21 at 8800 (80 to DF).
  - Draws map 5F:6583 with routine 5F:4263 (2-byte offset at 9800, lines separated by D8, end D9).
  - Uses palette 5. Logo on lines 6 to 11, copyright on 15 and 16.
- **Flashing logo:** pass at 5F:4580 (map 5F:64F1), with the same blocks.
- **Logo loads:** 5F:4586, 458F, 45D4 and 45DD. To change the logo, write new blocks in a free bank and point
  these loads to them.
- **Japanese logo:**
  - It is the same screen, with the same routine (JP 5F:44DB to 44F3), the same blocks 5B:20 and 5B:21 and map at 5F:639A.
  - It sits 3 pixels higher than the US one. The MONSTERS badge and ® stay where they are.
- **New text on the title:**
  - Lines 12 and 13 of the map are free, between the badge and the copyright.
  - The title does not load the text font: new letters must come as their own tiles. This translation used 26
    tiles at 8E00, ids E0 to F9, copied by a hook at 5F:45E6.

## 8. Text outside the tables

Found by scanning the entire ROM for letter sequences outside the 4,968 entries:

- **Bank 15:** fixed-size tilemaps, with E0 = empty. Examples:
  - 056464 NEW GAME, 05648D CONTINUE, 0564C1 VS MODE, 0564DB BREEDING, 056752 MASTER;
  - 0568A5 FIGHT, 0568B9 PRIZE, 0568CD EXIT, 0568ED BREED, 056901 CHECK.
  - Name entry grids at 056532 to 0565DA and 056630 to 056684.
- **Bank 59:** name entry grids at 166369 to 1663B7, 16652F and 1665C2 to 166616. The tutorial texts in
  bank 59 are in the tables, and only appear when the FB parameter is read correctly.
- **Banks 50, 51 and 5F:** A-Z a-z alphabets in sequence (name grids and fonts for other screens; unconfirmed which
  screen uses each one).
- **Bank 55:** battle menu letters (section 7).
- **Bank 14** (0505A2 to 05076A): 4-letter labels every 8 bytes. They look like internal graphics names;
  unconfirmed whether they appear on screen.
- **Name grid:** the monster naming screen (09:617D, with copies in banks 0A and 12) loads 2E:1E at 9000,
  with ids equal to the font codes, as well as 2E:1F at 8800 and 2E:20 at 8A00 (see SIM/NÃO in section 7).

## 9. Free space and relocation

- **16 completely zeroed banks** in the US ROM: 60, 64, 67, 69 to 77, 79, 7A, 7C, 7E and 7F (256 KB).
- **Zeroed leftovers** at the end of text banks.
- **Bank 0:** free FF bytes at 00F0 (16 bytes) and 3FE8 (24 bytes).
- **Bank 5F:** free tail space, used here for the new title maps.

**How we reinsert the text:**

1. By bank: strings are rewritten in the original order and pointers are recalculated, reusing an identical string
   or suffix where the original already did this.
2. **Far pointer** for what does not fit in the bank:
   - The pointer in the table is below `$4000` and points to a 3-byte record `[bank, lo, hi]`, at
     `valor + $4000` in the same bank.
   - Two hooks in bank 0 resolve the record:
     - The end of 00:092F (at 00:094F, `f1 ea 00 21 c9` becomes `f1 c3 f0 00 00`) jumps to 00F0. There, a routine tests
       D < $40, reads the record and changes C824 and DE.
     - The string copy at 00:0601 jumps to 3FE8. There, a routine copies from the bank in C824 and returns to the
       original bank.
3. Recalculate the global header checksum.
4. Verification: reinserting the English text itself through the same path must produce the original ROM byte for byte.

## 10. RAM addresses

| Address | What it is | Verification |
|---|---|---|
| C822 | Selected text table | disassembly |
| C824 | Current text bank | disassembly |
| C826 | Text status bits (bit 7 = battle message, bit 0 = FD/FE) | disassembly |
| C829 / C82A | Lines / columns of the current window | measured in the game |
| C840 | Text voice | disassembly |
| C180 + xx | Variable strings for F9 | disassembly |
| CA42 | Hero's name (8 bytes) | disassembly |
| C88A | Game mode (0A = battle tutorial; 0B changes the source of F9 variables) | disassembly and emulator |
| C968 | Map type (list on Data Crystal) | verified in saves: 02 in the bazaar shop, 57 in a labyrinth, 0D in a gate room |
| C969 | 01 inside a gate, 00 outside | verified |
| C935 / C939 | Current gate and floor | from Data Crystal, not independently verified |
| C96D | Destination gate | from Data Crystal, unverified |
| CA4B (3 bytes) | Gold | verified |
| CAC1 + 149 * n | Each monster's status sheet (byte 01 onward: 8-byte name...) | name verified; byte 00 is 02 in saves, and Data Crystal says 01 = has data (unconfirmed) |

**When testing with save states:** loading a saved state does not reload VRAM. To see a new graphic, reach the screen
from boot or from a normal in-game save.

## 11. Unconfirmed

- Limits of fixed windows and names: the ceiling used is the largest English size, not measured on screen.
- Whether the loose letters in bank 14 appear on screen.
- Which screen uses each alphabet in banks 50, 51 and 5F.
- The meaning of the window at 50:6F1A (`9a 82 9b 82` / `92 93 94 84 9c`), opened right after the battle menu.
- Lines in bank 59 with ids 7C to 8B mixed with 6C-6F and 9B-9D (59:5EAB, 5EC7, 5F4C, 5F5C, 5F6C): they do not form
  words even in English.
- Whether id AA is free on the take-the-monster-after-battle screen (bank 18).
- Byte 00 of the monster status sheet.
- The bank 15 screens that only open with the link cable.
