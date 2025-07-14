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
| platformID | 2 bytes | E.g. 0 = Unicode, 1 = Mac, 3 = Microsoft      |
| encodingID | 2 bytes | E.g. 3 = Unicode 2.0, 10 = UCS-4              |
| offset     | 4 bytes | Offset (from start of `cmap`) to the subtable |

To keep things simple, we look for:

* `platformID == 0` and `encodingID == 3` → Unicode (Format 4)

> 📌 Most TTF fonts use Format 4 under `platformID=0`, `encodingID=3`.

Once the subtable is found, jump to its offset and read the Format 4 structure.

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

## Reading the `head` table

The `head` (font header) table provides basic metadata about the font and is required to correctly interpret other tables (especially `glyf`). We mainly care about a few specific fields to render the font correctly.

Below is a summary of the fields you usually need to parse. Each field is in big-endian format.

| Offset | Size (bytes) | Name               | Description                                        |
| ------ | ------------ | ------------------ | -------------------------------------------------- |
| 0      | 4            | version            | Usually `0x00010000`                               |
| 4      | 4            | fontRevision       | For versioning, can be ignored                     |
| 8      | 4            | checkSumAdjustment | For validation, not useful here                    |
| 12     | 4            | magicNumber        | Must be `0x5F0F3CF5`, sanity check                 |
| 16     | 2            | flags              | Global font flags                                  |
| 18     | 2            | unitsPerEm         | Used for glyph scaling                             |
| 36     | 8            | created            | Timestamp, can be skipped                          |
| 44     | 8            | modified           | Timestamp, can be skipped                          |
| 52     | 2            | xMin               | Bounding box x min                                 |
| 54     | 2            | yMin               | Bounding box y min                                 |
| 56     | 2            | xMax               | Bounding box x max                                 |
| 58     | 2            | yMax               | Bounding box y max                                 |
| 60     | 2            | macStyle           | Font styling flags                                 |
| 62     | 2            | lowestRecPPEM      | Smallest recommended pixel size                    |
| 64     | 2            | fontDirectionHint  | Can be ignored                                     |
| 66     | 2            | indexToLocFormat   | Tells if `loca` table uses shorts (0) or longs (1) |
| 68     | 2            | glyphDataFormat    | Must be 0                                          |

Only the following fields are **critical** for basic rendering:

* `unitsPerEm` (for scaling)
* `xMin`, `yMin`, `xMax`, `yMax` (for bounding box)
* `indexToLocFormat` (determines how to parse `loca` and find glyph offsets)

You can skip most of the others safely unless you're validating the file or doing advanced layout.

## Extracting the first 256 glyphs

In many use cases — such as basic text rendering in our ray tracer — we don't need to support every Unicode character. Most of the time, the first 256 codepoints (corresponding roughly to the extended ASCII range) are more than enough.

Instead of parsing the entire glyph set, we can just extract the outlines of these 256 characters using the information stored in the `cmap` and `glyf` tables.

### Principle

Each character code (from 0 to 255) is mapped to a glyph index using the Format 4 cmap subtable. The glyph index points to a specific glyph entry in the `glyf` table, which contains the outline data.

If a character has no mapping in the font, its glyph index will usually be `0`, which refers to the *"missing glyph"*. We can choose to skip it or still render it, depending on the needs.

## Reading a Glyph Outline

Each glyph in a TrueType font is described in the `glyf` table. When the glyph index is known (typically resolved via the `cmap` table), the `glyf` table provides all the data needed to reconstruct its shape using quadratic Bézier curves.

This step is essential for rendering or manipulating glyphs, especially in software that does not rely on system libraries or advanced font engines.

### Structure of a Glyph

A glyph entry in the `glyf` table consists of multiple fields that describe its geometry:

| Field                          | Size       | Description                                                               |
| ------------------------------ | ---------- | ------------------------------------------------------------------------- |
| `numberOfContours`             | int16      | Number of contours in the glyph. If `< 0`, the glyph is a composite.      |
| `xMin`, `yMin`, `xMax`, `yMax` | int16 (4x) | Bounding box of the glyph. Useful for positioning and layout.             |
| `endPtsOfContours[]`           | uint16\[]  | Array indicating where each contour ends (by point index).                |
| `instructionLength`            | uint16     | Number of bytes in the instruction stream (can usually be skipped).       |
| `instructions[]`               | uint8\[]   | Optional hinting instructions.                                            |
| `flags[]`                      | uint8\[]   | Each point has a flag describing its properties (on-curve, repeat, etc.). |
| `xCoordinates[]`               | int8/int16 | Delta-encoded X coordinates of each point.                                |
| `yCoordinates[]`               | int8/int16 | Delta-encoded Y coordinates of each point.                                |

After reading the above data, the raw points and their flags are used to reconstruct the glyph's outline using **quadratic Bézier segments**.

### Points and Bézier Curves

Each point is marked as either **on-curve** or **off-curve**. Bézier curves are built accordingly:

* Two consecutive on-curve points → a straight line.
* One on-curve followed by one off-curve → control point for Bézier.
* Two off-curve points → an intermediate on-curve point is inferred between them.

This step is non-trivial and essential to accurately trace the shape of the glyph.

### Reconstructing Contours and Lines

Once all points (on-curve and off-curve) are decoded, the glyph is still just a raw list of coordinates. To form actual **lines** and **curves**, the glyph must be interpreted as a series of **contours**.

Each glyph contains one or more **contours**, each being a closed shape. The `endPtsOfContours` array defines where each contour ends — the start of the first is index `0`, the second starts just after the end of the first, etc.

For each contour:

* The set of points between its start and end indices form a loop.
* You must interpret these points in sequence (looping back from the last to the first).
* Using the rules from the previous section (on-curve/off-curve), the correct sequence of **line segments** and **quadratic Bézier curves** can be built.

This step is where the raw glyph data becomes actual drawable geometry — the glyph’s visible shape. Improper handling of contour boundaries or point interpretation will result in malformed characters or corrupted rendering.

![Exemple of a broken contours](https://imgur.com/B4wIH8q.png)
> Here is a glyph with a broken end of contours

### Skipping Composite Glyphs

In this implementation, only **simple glyphs** (with `numberOfContours >= 1`) are supported. Glyphs with negative contour counts are *composite glyphs*, meaning they are composed of other glyphs with affine transforms. These are skipped for simplicity.

### Converting Bézier Curves to Line Segments

Modern font files like TTF store glyph shapes using **quadratic Bézier curves**, which are mathematically smooth and compact. However, rendering a Bézier curve **directly** is not trivial, especially in environments where drawing primitives are limited to straight lines — such as in a low-level or software renderer written in C.

To draw these shapes, we must **approximate Bézier curves by splitting them into a series of straight line segments**. This process is called **curve tessellation** or **curve subdivision**.

For a quadratic Bézier curve defined by three points `P0`, `P1`, and `P2`, the position of any point on the curve can be computed using the formula:

```
B(t) = (1 - t)² * P0 + 2 * (1 - t) * t * P1 + t² * P2
```

Where `t` varies from `0` to `1`.

To approximate the curve:

* You evaluate this equation at several evenly spaced `t` values (e.g., `t = 0.0`, `0.2`, `0.4`, `0.6`, `0.8`, `1.0`).
* Then you connect those points using straight line segments.
* The more segments you use, the smoother the result — but the more processing it requires.

#### Fixed Subdivision

In this implementation, **each Bézier curve is split into 5 straight segments**. This is a simple and reliable method:

* It avoids having to estimate curvature or dynamically adapt the resolution.
* It guarantees a consistent rendering cost per curve, which is beneficial for software rendering or embedded environments.
* I can store everything juste one time and not recalculate everything.

While this may not be optimal for all font sizes or curve shapes, it offers a good tradeoff between quality and simplicity — and is perfectly adequate for rendering readable characters at small or medium sizes.

### Rasterizing the Glyph: Filling the Contour

After reconstructing the glyph's shape using Bézier curves and approximating them with straight line segments, we now have the full contour of the glyph — essentially a closed polygon made of lines.

If we rendered this directly, we’d see a nice wireframe — the outlines of all characters. But a wireframe isn't useful for actual text rendering. To produce a readable character, **we need to fill the interior of the shape**, converting vector outlines into solid pixels.

![Exemple of non broken contours](https://imgur.com/jB6is08.png)
> Here is our 256 parsed glyph with splitted Bézier curves

#### Scanline Rasterization

The glyph filling is done using **scanline rasterization** — a classic and robust method for filling polygons. The principle is simple:

* For each horizontal scanline (row of pixels), determine the segments it intersects.
* For every pair of intersection points, fill the pixels between them.

This method assumes that a closed contour alternates between entering and exiting the shape, so filling between each pair gives the correct result — based on the **even-odd fill rule**.

#### Segment Intersections

For each scanline:

1. Every glyph segment is tested to check if it intersects the current horizontal scanline.
2. If it does, the intersection point’s X coordinate is computed using linear interpolation.
3. All such intersections are stored and sorted.

This gives a list of X positions where the scanline crosses the outline. Between each pair of intersections, the pixels are considered inside the glyph and must be filled.

#### Anti-Aliasing

Rendering sharp contours on a pixel grid introduces aliasing (jagged edges). To counter this, the rendering system uses **supersampling**:

* Instead of one scanline per row of pixels, the renderer draws multiple sub-scanlines (e.g., 2 or more depending on `ANTI_ALIASING_LEVEL`) for each pixel row.
* For each sub-scanline, the fill is computed independently.
* The number of filled sub-scanlines per pixel gives a **coverage value**, which is used as the pixel’s alpha (transparency).

In practice:

* If a pixel is covered by all sub-scanlines, it’s fully opaque.
* If only some intersect the glyph, the result is semi-transparent, producing smooth edges.

#### Rendering a Glyph

To draw a single glyph:

1. All scanlines covering the glyph’s bounding box are processed.
2. Each scanline performs the segment intersection check.
3. The fill status is determined using the even-odd rule.
4. For each pixel column, the total number of filled sub-scanlines is used to compute an alpha-blended pixel color.
5. The final image contains an anti-aliased rendering of the glyph.

![Without AA](https://imgur.com/YNHTORz.png)
> Here are the rendering glyphs without anti aliasing

![With AA](https://imgur.com/YJco75w.png)
> And the sames glyphs with anti aliasing

### Drawing Strings: Positioning and Spacing

Rendering individual glyphs is only part of the task. To render full **strings**, we must manage **positioning**, **spacing**, and **layout** between each character.

#### Horizontal Advancement

For each glyph, the **advance width** — found in the `hmtx` (horizontal metrics) table — tells how far to move the pen to the right after drawing a character. This value is scaled according to the font size and resolution. It does **not** necessarily match the visual width of the glyph, as it includes spacing.

This ensures that each glyph is placed correctly, avoiding overlapping or inconsistent spacing.

## Conclusion

Rendering vector fonts from raw `.ttf` data is a multi-stage process:

1. **Extract** glyph data using the `loca` and `glyf` tables.
2. **Decode** contour points, on-curve flags, and Bézier instructions.
3. **Reconstruct** the shape using straight-line approximations.
4. **Rasterize** the outline via scanline filling with anti-aliasing.
5. **Handle layout** for complete strings using advance widths and optional kerning.

This pipeline, though complex, enables full control over font rendering without relying on external libraries — a powerful exercise in low-level graphics, data parsing, and rendering logic.

With this system in place, you can render clean, scalable text at any resolution, with consistent spacing and smooth outlines. It's a solid foundation for building a full-featured custom renderer or a notSoMiniRT.

If you have any question on that, you can contact us (email, or slack if you are a 42 student) and we will answer you as we can :)
