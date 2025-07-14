# TTF Parsing and Rendering

Rendering a character might seem simple — just draw some curves — but in reality, it’s far more complex. Before you can draw anything, you need to **parse the font file**, understand how glyphs are encoded, and interpret the data structures used in TTF (TrueType Font) format.

This section explains how to **parse and render TTF files**, focusing only on the **Format 4 (Windows Unicode BMP)** subformat, which is by far the most common.

Another thing before we start, you should know that I didn't invented the parsing of a ttf file (of course), and I mainly followed this guide : [Part 1](https://handmade.network/forums/articles/t/7330-implementing_a_font_reader_and_rasterizer_from_scratch%252C_part_1__ttf_font_reader.), [Part 2](https://handmade.network/forums/wip/t/7610-reading_ttf_files_and_rasterizing_them_using_a_handmade_approach%252C_part_2__rasterization)

## Parsing a TTF File

Let’s be clear: I didn’t implement support for every obscure TTF variation. I only focused on the Format 4-based fonts — the kind used 99% of the time. This is enough to render most basic and extended Latin characters, and even some symbols and emojis.

### Step 1: Read the Tables

A TTF file is structured as a collection of **named tables**. Each table contains a specific type of data: character maps, glyph outlines, font metrics, etc.

#### 1.1 — Offset Table (the file header)

The file begins with a **fixed-size header**, called the **Offset Table**:

| Field         | Size    | Description             |
| ------------- | ------- | ----------------------- |
| sfntVersion   | 4 bytes | 0x00010000 for TrueType |
| numTables     | 2 bytes | Number of tables        |
| searchRange   | 2 bytes | (unused by us)          |
| entrySelector | 2 bytes | (unused by us)          |
| rangeShift    | 2 bytes | (unused by us)          |

You only really care about `numTables`.

#### 1.2 — Table Directory

Immediately after the Offset Table comes the **Table Directory**, which contains one entry per table. Each entry is 16 bytes:

| Field    | Size    | Description                        |
| -------- | ------- | ---------------------------------- |
| tag      | 4 bytes | Table name, e.g. `'cmap'`          |
| checksum | 4 bytes | (optional, ignore for parsing)     |
| offset   | 4 bytes | File offset where the table starts |
| length   | 4 bytes | Length of the table in bytes       |

To parse the TTF, your first step is to scan the directory and find the tables you actually care about. These are:

| Table  | Description                                |
| ------ | ------------------------------------------ |
| `cmap` | Character to glyph mapping                 |
| `glyf` | Raw glyph data (curves, points, flags)     |
| `loca` | Index to `glyf` table                      |
| `head` | Global font info (units per em, etc.)      |
| `hhea` | Horizontal metrics header                  |
| `hmtx` | Horizontal metrics (advance width, etc.)   |
| `maxp` | Maximum profile (num glyphs, points, etc.) |
| `name` | Human-readable font name (optional)        |
| `OS/2` | Font-wide metrics (ascender, weight...)    |

You can ignore most of the rest (like `kern`, `GDEF`, `GSUB`, `GPOS`, etc.) unless you plan on doing advanced typographic rendering (kerning pairs, ligatures, etc.).

> 📌 **To render characters, the essential tables are**: `cmap`, `loca`, `glyf`, `head`, `hhea`, and `hmtx`.












## Reading the `cmap` Table

The `cmap` (Character Map) table maps **Unicode code points** (e.g. `'A'` = 0x41) to **glyph indices** in the font. Without this mapping, you can’t know which glyph to render for a given character.

### Structure of the `cmap` Table

The `cmap` table starts with a header followed by a series of **encoding subtables**:

| Field     | Size    | Description                  |
| --------- | ------- | ---------------------------- |
| version   | 2 bytes | Always 0                     |
| numTables | 2 bytes | Number of encoding subtables |

Then come `numTables` records, each 8 bytes:

| Field      | Size    | Description                                   |
| ---------- | ------- | --------------------------------------------- |
| platformID | 2 bytes | E.g. 0 = Unicode, 3 = Microsoft               |
| encodingID | 2 bytes | E.g. 1 = Unicode BMP, 10 = UCS-4              |
| offset     | 4 bytes | Offset (from start of `cmap`) to the subtable |

To keep things simple, we look for:

* `platformID == 3` and `encodingID == 1` → Windows Unicode BMP (Format 4)
* (You might also support `platformID == 0`, `encodingID == 3`)

> 📌 Most TTF fonts use Format 4 under `platformID=3`, `encodingID=1`.

Once the subtable is found, jump to its offset and read the Format 4 structure.

---

## Format 4 Subtable

Format 4 maps **16-bit Unicode values** to glyph indices using a segment-based encoding. It’s efficient and compact, but not exactly beginner-friendly.

The header:

| Field         | Size    | Description                     |
| ------------- | ------- | ------------------------------- |
| format        | 2 bytes | Must be 4                       |
| length        | 2 bytes | Length of the subtable in bytes |
| language      | 2 bytes | Always 0                        |
| segCountX2    | 2 bytes | 2 × number of segments (N)      |
| searchRange   | 2 bytes | Unused                          |
| entrySelector | 2 bytes | Unused                          |
| rangeShift    | 2 bytes | Unused                          |

Then come **four arrays of size N** (each entry is 2 bytes):

| Array             | Meaning                                       |
| ----------------- | --------------------------------------------- |
| endCode\[N]       | Last character code in each segment           |
| reservedPad       | 2 bytes padding (must be 0)                   |
| startCode\[N]     | First character code in each segment          |
| idDelta\[N]       | Delta added to character code to get glyph ID |
| idRangeOffset\[N] | Offset into `glyphIdArray` or 0               |

Finally comes the optional `glyphIdArray[]`, used when `idRangeOffset` ≠ 0.

> 📌 Each segment defines a continuous range of characters `[startCode, endCode]` and a way to map those to glyph indices.
