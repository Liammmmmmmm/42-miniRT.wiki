[French version of the page here](PNG-Parsing-FR)

Parsing a PNG file is far from easy, especially the DEFLATE compression, which is particularly hard to understand.

There's already a lot of documentation on the subject, but I personally had a hard time grasping how it actually works. My goal here is to explain it step by step, as clearly as possible and in my own words. Hopefully this will help others on their journey through the jungle of PNG parsing!

---

## Basic Structure of a PNG File

A PNG file always starts with an **8-byte signature**:

```
89 50 4E 47 0D 0A 1A 0A
```

This sequence identifies the file as a PNG and helps detect certain types of errors (like text encoding issues or network transmission problems).

The rest of the file is made up of **chunks**, each following a strict structure:

* **Length** (4 bytes, big-endian): size of the chunk data
* **Type** (4 ASCII bytes): identifies the chunk's purpose (`IHDR`, `IDAT`, `IEND`, etc.)
* **Data** (n bytes): the actual content of the chunk
* **CRC** (4 bytes): checksum over the type and data, used for integrity checking (I didn’t use it personally, but for data validation it’s best to verify it)

The PNG format is chunk-based to allow progressive processing — it was designed for the web, so browsers could begin loading an image before receiving the entire file.

### Chunk Types

Chunk types are case-sensitive. The letters in the type carry information:

* An **uppercase** first letter indicates a **critical chunk**: it's required to display the image (`IHDR`, `IDAT`, `IEND`, etc.)
* A **lowercase** first letter indicates an **optional chunk**: it carries metadata or extra info (`tEXt`, `pHYs`, `tIME`, etc.), but can be safely ignored when displaying the image

## Critical Chunks

I will only discuss **critical chunks**, as I didn’t need any optional ones for my parser.

I will also skip one of the four critical chunks: **PLTE**. PNG supports palette-based color images, but it's fairly uncommon nowadays, so I chose to ignore it.

> ⚠️ My parser is therefore **incompatible** with PNGs that use a palette.

---

### IHDR

This is the **first chunk** in a PNG file, and it contains **global image info**:

* **Width** of the image (4 bytes, big-endian)
* **Height** of the image (4 bytes)
* **Bit depth** (1 byte) — for example, 8 means 8 bits per component
* **Color type** (1 byte) — e.g., 2 = RGB, 6 = RGBA, etc.
* **Compression method** (1 byte) — always 0 (DEFLATE)
* **Filtering method** (1 byte)
* **Interlace method** (1 byte) — 0 = no interlace, 1 = Adam7 interlace

> Personally, I didn’t implement the last two fields because I didn’t need them: all my tests used non-interlaced PNGs with no special filtering.

---

### IEND

This chunk contains **no data**. It simply marks the **end of the PNG file**.
It must always be **the final chunk** in the file.

---

### IDAT

This chunk holds the **actual image data**, but it's **compressed** (with DEFLATE).

There can be **multiple consecutive IDAT chunks** — the data must simply be concatenated in order to reconstruct the full DEFLATE stream.

In my case, I kept it simple: I merged all the IDAT chunks I encountered, then decompressed everything **in one go**.

This decompression process is what we’ll tackle next… and this is where things get serious. Brace yourself.

## Decompression

PNG uses the **DEFLATE** compression algorithm.

This method combines two major ideas:

* **LZ77**: a dictionary-based algorithm. It finds repeated sequences and replaces them with references (distance + length) to earlier occurrences in the stream.
* **Huffman coding**: an entropy encoding scheme that assigns shorter binary codes to more frequent symbols.

The result is a **compressed bitstream**, meaning a sequence of **bits** (not byte-aligned). This is critical: **we read bit by bit**, because Huffman coding is **variable-length**, so we can’t cleanly read it in 8-bit chunks.

This bitstream is made of **consecutive DEFLATE blocks**. Each block can be:

* **Uncompressed** (rare case, "stored" block)
* Using a **fixed Huffman table**
* Using a **dynamic Huffman table**, transmitted inside the block itself

In PNG files, you’ll **almost always** encounter blocks with **dynamic Huffman tables** (which is the only kind I handled).

Before diving into the actual parsing, here’s a quick recap:

The idea behind Huffman coding is to represent symbols (e.g., a byte or a "length/distance" pair) with **variable-length binary codes**.
A frequent symbol gets a short code (e.g., 2 or 3 bits), a rare symbol gets a long one (up to 15 bits).

The key point is that **the codes are prefix-free**: no code is the prefix of another. This ensures that by reading bit by bit, you always know when a code ends.

> We’ll see a concrete example when we build a Huffman table from the compressed stream.

---

### Reading Dynamic Huffman Tables

When a block uses a **dynamic Huffman table**, the first step is reading the information needed to reconstruct that table. Ironically, this means: **to decompress the data, you must first decompress… the decompression table.** We’ll need to build a temporary Huffman table to decode the actual Huffman tables.

We start by reading **3 integers** directly from the bitstream:

* `HLIT` (5 bits) → Number of **Literal/Length code lengths**, **minus 257**
* `HDIST` (5 bits) → Number of **Distance code lengths**, **minus 1**
* `HCLEN` (4 bits) → Number of **Code Length code lengths**, **minus 4**

To summarize:

* Read **HLIT + 257** code lengths for **symbols** (0–285)
* Read **HDIST + 1** code lengths for **distances**
* Read **HCLEN + 4** code lengths for the **code lengths**, themselves encoded using a tiny temporary Huffman table

---

### What Are HLIT, HDIST, and HCLEN For?

Here’s what those values actually represent:

#### HLIT (Number of Literal/Length codes)

Indicates how many **symbol codes** are used in the block:

* Read as 5 bits
* Actual value: `HLIT + 257` (i.e., 257 to 286)
* These include the 256 possible literal bytes, plus lengths (257–285), and possibly the end code (256)

#### HDIST (Number of Distance codes)

Indicates how many **distance codes** are defined:

* Read as 5 bits
* Actual value: `HDIST + 1` (i.e., 1 to 32)
* These codes are used to indicate how far back to go in LZ77 references

#### HCLEN (Number of Code Length codes)

Indicates how many code lengths are used to **encode the two previous tables** (HLIT and HDIST):

* Read as 4 bits
* Actual value: `HCLEN + 4` (from 4 to 19)
* These values are read in a specific order (as per the spec) and used to build a temporary Huffman table

> Once this mini-table is built, it’s used to read the real code lengths for the symbols (literals/lengths + distances), from which we can reconstruct the **two actual Huffman tables** for the block.

---

### Decoding the Temporary Mini-Table

The first real step is to **decode the temporary Huffman table**, which we’ll use to read the true code lengths of the block’s symbols.

We start by reading `HCLEN + 4` code lengths. Each of these lengths is encoded over **3 bits**, so their values range from 0 to 7.

These values are **not** stored in direct index order from 0 to 18. They must be placed into a 19-entry array following a **specific order defined by the DEFLATE spec**:

```
[16, 17, 18, 0, 8, 7, 9, 6, 10, 5, 11, 4, 12, 3, 13, 2, 14...
```

In other words, the **first** code length we read goes in slot **16**, the second in slot **17**, the third in slot **18**, the fourth in slot **0**, and so on. The **19 - (HCLEN + 4)** remaining values are filled with zeros.

---

We now have an array of 19 integers between 0 and 7. Each one represents the **Huffman code length** associated with its index. From this array, we can generate a **temporary Huffman table**, which will allow us to read the code lengths of the symbols in the block (literals/lengths and distances).

#### Reminder: Huffman coding principle

We’ve seen that Huffman coding assigns **short binary codes to frequent symbols** and **longer codes to rare ones**, while ensuring that **each code is unique and prefix-free** (no code is the prefix of another).

Let’s take a simplified example:

Suppose our symbols are `A`, `B`, `C`, and `D`, and their code lengths are:

```
A: 2
B: 3
C: 3
D: 2
```

This means `A` and `D` are more frequent than `B` and `C`. We can assign them the following codes:

```
A: 00
B: 100
C: 101
D: 01
```

These codes are valid: no ambiguity, and no code is a prefix of another.

Now imagine a compressed bitstream: `01101000110001`

Let’s decode it bit by bit:

* Read `01` → corresponds to `D`
* Read `101` → corresponds to `C`
* Read `00` → corresponds to `A`
* Read `01` → corresponds to `D`
* Read `100` → corresponds to `B`
* Read `01` → another `D`

Which gives the decompressed string: **D C A D B D**

---

#### Back to the DEFLATE format

In our case, the symbols are not `A`, `B`, `C`, `D`, but **integers from 0 to 18**. Each Huffman code read from the bitstream will correspond to an **index in our length array**. That array, in turn, allows us to read the code lengths for the actual block symbols (literals/lengths and distances).

---

### Decoding the two tables `hlit` and `hdist`

Now that we’ve built our **temporary mini Huffman table** (from `HCLEN`), we’re going to use it to read the **code lengths** of the two actual Huffman tables:

* The table for **literals/lengths** (`HLIT` code lengths to read)
* The table for **distances** (`HDIST` code lengths to read)

#### Important: this time, the code lengths are **not** encoded in 3 bits like for `HCLEN`

Here, we will **decode Huffman codes** using our **mini-table** (the one for symbols indexed from 0 to 18). Each decoded code gives us a **symbol**, with a **specific meaning**:

---

#### Reminder: meanings of symbols (indexes from 0 to 18):

* **0 to 15**: directly represent a **code length** (in bits) for a symbol.
  For example, if we read a Huffman code corresponding to index `5`, then the next literal or distance value has a **5-bit code length**.

* **16**: repeat the **last length read**

  * Read **2 extra bits**
  * Add 3 → repeat the last length **3 to 6 times**

* **17**: insert zeros

  * Read **3 extra bits**
  * Add 3 → insert **3 to 10** lengths of **0**

* **18**: insert even more zeros

  * Read **7 extra bits**
  * Add 11 → insert **11 to 138** lengths of **0**

---

#### Practically speaking

We read the codes one by one from the bitstream, using the **temporary Huffman table**. For each code read:

* If it’s an index from 0 to 15 → store it as a direct length
* If it’s 16 → repeat the **last known** length
* If it’s 17 or 18 → insert zeros

We continue **until we’ve read `HLIT + HDIST` lengths**.

> ⚠️ If the very first symbol is 16, it’s an error: there’s no “previous length” to repeat.

---

### Building the two actual Huffman tables

Once the `HLIT + HDIST` lengths array is reconstructed, we split it into two parts:

* The **first `HLIT` values** are used to build the **literals/lengths Huffman table**
* The **next `HDIST` values** are used to build the **distances Huffman table**

We’ll see later what each table is used for.
In both cases, we apply the same algorithm as before:

> For each symbol (index), we take its **code length**, and assign it a **unique Huffman code** following the usual rules (shorter codes to more frequent lengths, canonical coding).

---

At the end of this step, we have:

* One Huffman table to decode **literals/lengths**
* Another to decode **distances**

These are the two tables we’ll use to **decode the compressed data of the block**, bit by bit.

---

### Decode the compressed data and produce the decompressed bytes

Now we use our **two main Huffman tables** (`hlit` for literals/lengths and `hdist` for distances) to **read and reconstruct the original data**.

> In other words, how to turn this mess of bits into an image.

---

#### Main decoding: symbols from the `hlit` table

We read bits from the compressed stream and decode them **using the `hlit` Huffman table**.

Three possible outcomes depending on the decoded symbol:

---

* **0 to 255**: Literal byte

  * Write it as-is into the **output buffer**

* **256**: Special marker: **end of compressed block**

  * Stop processing

* **257 to 285**: Not a literal, but a **length code**

  * We then perform a **copy** (a "back-reference") into the already decompressed data

---

#### Determine the **length to copy**

Each value from `257` to `285` corresponds to a **repeat length**, possibly requiring **extra bits to read**.

Here are the two standard tables from the RFC:

```c
int length_base[29] = {
   3,  4,  5,  6,  7,  8,  9, 10,
  11, 13, 15, 17, 19, 23, 27, 31,
  35, 43, 51, 59, 67, 83, 99,115,
  131, 163, 195, 227, 258
};

int length_extra_bits[29] = {
  0, 0, 0, 0, 0, 0, 0, 0,
  1, 1, 1, 1, 2, 2, 2, 2,
  3, 3, 3, 3, 4, 4, 4, 4,
  5, 5, 5, 5, 0
};
```

> For a symbol `X` between 257 and 285:

* The **index in the tables** is `X - 257`
* The **base length** is `length_base[X - 257]`
* The **number of extra bits** to read is `length_extra_bits[X - 257]`
* If extra bits are needed, read them and add to the base

Result: we get a **total length** to copy.

---

#### Determine the **copy distance**

Right after reading the length, we must read **a code from the `hdist` table**, which gives a **backward distance** (how far back in the output to copy from).

Again, two standard tables are used:

```c
int dist_base[30] = {
    1,    2,    3,    4,    5,    7,     9,   13,
   17,   25,   33,   49,   65,   97,   129,  193,
  257,  385,  513,  769, 1025, 1537,  2049, 3073,
 4097, 6145, 8193, 12289, 16385, 24577
};

int dist_extra_bits[30] = {
  0, 0, 0, 0, 1, 1, 2, 2,
  3, 3, 4, 4, 5, 5, 6, 6,
  7, 7, 8, 8, 9, 9,10,10,
 11,11,12,12,13,13
};
```

> We read a **distance code** using the `hdist` table:

* We find its index `D`
* The **base distance** is `dist_base[D]`
* The **number of extra bits** is `dist_extra_bits[D]`
* We read the extra bits (if needed) and add them to the base

Result: we get a **back-reference distance**

---

#### Perform the **copy into the output buffer**

We now have:

* A **length L**
* A **distance D**

This means:
**"Copy L bytes starting D bytes back from the current position in the output buffer."**

⚠️ The copy can **overlap itself** (e.g., copying "ABABAB..." from "AB") — this is intentional and naturally handled by copying byte by byte.

---

#### We repeat until we read a `256`, which marks the end of the block.

And that’s it — at the end of this loop, we have in our buffer a **decompressed byte sequence**, clean, clear, and true to the original.

## Filtering

Once we have our stream of decoded bytes, we’re almost done—but there’s one crucial step left.
Each **scanline** (row of pixels) is "filtered" using an algorithm chosen from a predefined list: **Sub**, **Up**, **Average**, and **Paeth**.

Each line is encoded as:

```
1 byte (filter type) + (image width × bytes per pixel)
```

So, for each line:

* The **first byte** indicates the **filter type** (a value from 0 to 4)
* The remaining bytes are the **filtered pixel values** for that row

Before we start unfiltering, one question: **why do this at all?**
The answer is fairly simple: filters increase the repetition of values, which helps the compression algorithm perform better.

---

### Goal: Apply the **inverse** of the filter

Each line is processed **individually**, using:

* The previous line (if any)
* The number of **bytes per pixel** (`bpp`) – depends on the pixel format (e.g. RGB = 3, RGBA = 4)

---

### Filter 0 — **None**: No filter

```c
pixel = byte
```

Nothing to do. The bytes are the actual pixel values.

---

### Filter 1 — **Sub**: Difference with the previous pixel (on the same line)

```c
pixel[i] = filtered[i] + pixel[i - bpp]
```

If we’re at the beginning of the line (`i < bpp`), use 0 as the previous value.

Example:

```text
filtered =  [12, 1, 2, 3, 2, 1]
bpp = 3
real     = [12, 1, 2]  +  [12+3, 1+2, 2+1]  =>  [12, 1, 2, 15, 3, 3]
```

---

### Filter 2 — **Up**: Difference with the pixel at the same position in the previous line

```c
pixel[i] = filtered[i] + prev_line[i]
```

If it’s the first line, `prev_line` is considered all zeroes.

---

### Filter 3 — **Average**: Average of the pixel to the left and the one above

```c
left  = pixel[i - bpp]     (or 0 if i < bpp)
above = prev_line[i]       (or 0 if first line)

pixel[i] = filtered[i] + floor((left + above) / 2)
```

⚠️ The average is **floored**, not rounded.

---

### Filter 4 — **Paeth**: Paeth predictor using three neighbors

The most complex one.

```c
left  = pixel[i - bpp]          (or 0 if i < bpp)
above = prev_line[i]            (or 0 if first line)
upper_left = prev_line[i - bpp] (or 0 if i < bpp or first line)

predictor = paeth(left, above, upper_left)
pixel[i] = filtered[i] + predictor
```

The **Paeth** function:

```c
int paeth(int a, int b, int c) {
    int p = a + b - c;
    int pa = abs(p - a);
    int pb = abs(p - b);
    int pc = abs(p - c);

    if (pa <= pb && pa <= pc) return a;
    else if (pb <= pc) return b;
    else return c;
}
```

This filter tries to predict the current pixel based on its **three neighbors**:

* Left (`a`)
* Above (`b`)
* Upper-left (`c`)

It picks the one whose value is **closest to the theoretical prediction**.

---

### Quick Summary

| Filter  | Id | Description                       | Main Formula                                  |
| ------- | -- | --------------------------------- | --------------------------------------------- |
| None    | 0  | No filter                         | `Px = Fx`                                     |
| Sub     | 1  | Difference with left              | `Px = Fx + Px_left`                           |
| Up      | 2  | Difference with above             | `Px = Fx + Px_above`                          |
| Average | 3  | Mean of left and above            | `Px = Fx + floor((Px_left + Px_above) / 2)`   |
| Paeth   | 4  | Paeth prediction from 3 neighbors | `Px = Fx + Paeth(Px_left, Px_above, Px_diag)` |

---

## Conclusion

And there we are—we’ve decompressed a PNG image.
I didn’t cover some parts (like color palettes), but this should still allow you to parse **most** PNG files.

I personally found this process very confusing at first, and I hope this explanation helps others understand how it all fits together.

If you have any question on that, you can contact us (email, or slack if you are a 42 student) and we will answer you as we can :)