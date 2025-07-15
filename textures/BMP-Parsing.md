# Parsing a BMP file

Before diving into the logic, let's answer an important question: why parse a BMP file? What makes it useful compared to other image formats?

The BMP (Bitmap) format is one of the simplest uncompressed image formats, making it an excellent choice for learning image parsing and for applications where you need direct, predictable access to pixel data. Unlike compressed formats like JPEG or PNG, BMP files store pixel data in a straightforward manner, making them ideal for texture loading in graphics applications.

BMP files support various color depths and can use indexed color palettes for smaller file sizes, while maintaining the simplicity that makes them easy to parse and manipulate.

## File structure overview

A BMP file consists of several distinct sections that must be read in order:

1. **File Header** (14 bytes): Contains basic file information
2. **Info Header** (typically 40 bytes): Contains image specifications  
3. **Color Palette** (optional): Present for indexed color images
4. **Pixel Data**: The actual image data, possibly with padding

The key to successful BMP parsing is understanding each section's role and how they work together to define the complete image.

## File header parsing

Every BMP file starts with a 14-byte file header. The first step is always signature validation.

The file must begin with the two-byte signature "BM" (0x42, 0x4D). If these bytes aren't present, the file is not a valid BMP.

After the signature, the header contains:

* **File size**: Total size of the BMP file in bytes
* **Reserved fields**: Two 16-bit values that should be zero
* **Pixel data offset**: Byte offset where the actual pixel data begins

This offset is crucial because it tells us exactly where to find the image data, regardless of whether there's a color palette or additional header information in between.

## Info header parsing

The info header immediately follows the file header and contains the image specifications. The most common version is 40 bytes long (BITMAPINFOHEADER).

Key fields include:

* **Width and Height**: Image dimensions in pixels
* **Planes**: Number of color planes (always 1 for BMP)
* **Bits per pixel**: Color depth (1, 4, 8, 16, 24, or 32)
* **Compression**: Type of compression used (usually 0 for uncompressed)
* **Image size**: Size of the pixel data in bytes
* **Colors used**: Number of colors in the palette (for indexed images)

The bits per pixel value determines how we'll interpret the pixel data and whether we need to read a color palette.

## Color palette handling

For images with 1, 4, or 8 bits per pixel, the pixel data doesn't contain actual colors but rather indices into a color palette.

The palette appears between the info header and the pixel data. Each palette entry is 4 bytes representing a color in BGRA format (Blue, Green, Red, Alpha).

The number of palette entries depends on the bit depth:
* **1-bit**: 2 colors (typically black and white)
* **4-bit**: Up to 16 colors  
* **8-bit**: Up to 256 colors

If the "colors used" field in the info header is zero, the palette contains the maximum number of colors for that bit depth.

## Pixel data extraction

Once we've processed the headers and any palette, we can read the actual pixel data. This is where BMP's simplicity becomes apparent, but there are still important details to handle correctly.

### Row padding

BMP files align each row to 4-byte boundaries. If a row's actual data doesn't end on a 4-byte boundary, padding bytes are added. These padding bytes must be skipped when reading pixel data.

The padding calculation is: `(4 - (row_bytes % 4)) % 4`

### Pixel format interpretation

How we read each pixel depends on the bit depth:

* **1, 4, 8-bit**: Read palette indices and look up the actual colors
* **16-bit**: Typically RGB 5-6-5 format (5 bits red, 6 bits green, 5 bits blue)
* **24-bit**: Three bytes per pixel in BGR order
* **32-bit**: Four bytes per pixel in BGRA order

### Coordinate system

BMP files store pixel data from bottom to top (bottom-up), meaning the first row of pixel data represents the bottom row of the image. This is important when converting to other formats or displaying the image.

## Format limitations and considerations

While BMP is simple, there are some limitations to be aware of:

* **File size**: Uncompressed format leads to large files
* **Endianness**: BMP uses little-endian byte order
* **Color order**: BMP stores colors in BGR(A) order, not RGB(A)

Understanding these limitations helps set appropriate expectations and guides implementation decisions.

## Conclusion

BMP files are an excellent starting point for learning image parsing due to their straightforward structure and lack of compression. The format's simplicity makes it ideal for texture loading in graphics applications where you need reliable, predictable access to pixel data without the complexity of compressed formats.
But you can see by yourself that this format is not enough for a big project, and that's why we've done [png parsing](PNG-Parsing) much later.