[French version of the page here](HDR-Parsing-FR)

## Parsing an HDR file

Before diving into the logic, let’s answer an important question: why parse an HDR file? What’s the point compared to a regular PNG, for example?

The answer is simple: the HDR format is perfectly suited for storing skyboxes. Unlike a PNG where each color is stored using three bytes (one for each R, G, B channel, so from 0 to 255), an HDR pixel uses 4 bytes: R, G, B and E. This last byte, `E`, is an exponent used to reconstruct the actual pixel value with the formula:

```
(r, g, b) * 2^(e - 128)
```

The result: the possible value range for a pixel doesn’t stop at 255 but can go up to roughly 8e40. And that’s a game changer for a skybox. You can have a relatively dark blue sky while keeping a *blindingly* bright sun – far beyond what a PNG could represent.

And in a ray tracer, that’s crucial: a very intense light source like the sun must stand out clearly from the rest of the sky, without needing to cheat.

---

## Header parsing

An HDR file always starts with a 10-byte signature: the string `#?RADIANCE` (sometimes `#?RGBE`, and it’s not very clear why there are two versions – probably historical or implementation differences, but in any case, both are valid).

If the file doesn’t start with one of these signatures, it’s not an HDR file.

Right after that comes a plain text header. Nothing binary here, just a sequence of ASCII lines.

Some simple rules:

* Lines that start with `#` are comments. Ignore them.
* Empty lines are useless... except for the first empty line *after* the metadata, which marks the end of the header.
* The rest of the header contains more or less useful info. Here’s what I actually used:

---

* **FORMAT**: indicates the pixel encoding format. There are several, but in practice, you almost always get `"32-bit_rle_rgbe"`. That’s the only format I support, so if it’s anything else, I skip the image. No fallback.

* **EXPOSURE**: exposure value to apply globally to the image. It acts as a multiplier on each pixel:

  ```
  final_pixel = pixel * 2^exposure
  ```

* **GAMMA**: gamma correction to apply to the image.

---

A blank line marks the end of the header. Right after that, you’ll find a line containing the image dimensions, in the form:

```
-Y <height> +X <width>
```

or some equivalent variant, with the `+` or `-` signs indicating axis orientation (top to bottom, left to right, etc.) of the image.

And after that... the real image content begins.

---

## Parsing the data

Once the header is read and the image size extracted, we reach the pixels. And here’s where it gets special: they’re compressed *line by line* using a custom RLE (Run-Length Encoding) in the RGBE format.

But before reading anything, we need to check whether the line is actually RLE-encoded. We inspect the **first 4 bytes** of the line:

* `0x02 0x02`: marker indicating a compressed line.
* Then two bytes: low width byte then high width byte. In practice: `line_width = (byte3 << 8) | byte4`.

If these conditions aren’t met (or if the width doesn’t match what we read from the header), then it’s **not** a valid RLE line, and you either have to handle it manually or reject the file (I just rejected files with that kind of issue and haven’t encountered a single HDR I couldn’t parse).

---

### Format of a valid RLE line

A compressed line is made of **4 independent channels** (R, G, B, E), encoded one after the other. Each channel is an RLE byte sequence that must produce `width` values.

The RLE format is simple – we read byte by byte and always start with a control byte:

* If the control byte (`c`) is **greater than 128**, it represents a *repeat*:

  * `count = c - 128`
  * Read **1 more byte**, and repeat it `count` times.
* If `c ≤ 128`, read **`c` raw bytes**, uncompressed.

This pattern repeats for each channel, always in this order: R, G, B, then E.

With this format, if we get the following bytes:

```
133 100 5 120 110 115 45 25
```

We read 133, which is greater than 128, so we repeat (133 - 128) times the next byte. Then we have 5, which is ≤ 128, so we read the next 5 raw bytes.

We end up with the decompressed bytes:

```
100 100 100 100 100 120 110 115 45 25
```

We store the data for each line one at a time, and that’s it – we’re already done with HDR files.

---

## Conclusion

.hdr files are not very complicated to parse because the compression is quite basic, and they’re extremely useful for building skyboxes.
