# Lecture 21 — November 3, 2026

## Reflection Journal

In this lecture, we explored how digital images are represented and stored at the byte level. While the previous lecture focused on image processing techniques such as contrast enhancement, filtering, and edge detection, this session focused on the underlying structure of an image in computer memory.

The lecture covered pixel representation, RGB and RGBA colour models, pixel indexing, memory requirements, channel ordering, and endianness. These concepts helped me understand how computers actually store and interpret image data.

### 01. Pixel Representation and Colour Depth

A digital image is made up of individual pixels, where each pixel represents a specific colour. In an RGB image, every pixel contains three colour channels:

- Red (R)
- Green (G)
- Blue (B)

Each channel generally uses 8 bits (1 byte), allowing intensity values from 0 to 255.

This gives us:

- 256 possible values for Red.
- 256 possible values for Green.
- 256 possible values for Blue.

Therefore, an RGB pixel can represent:

256 × 256 × 256 = 16,777,216 possible colours.

This explains why 24-bit colour is commonly used in digital images.

### 02. RGB vs RGBA

We also studied the difference between RGB and RGBA.

- **RGB:** Uses 3 bytes per pixel, representing red, green, and blue.
- **RGBA:** Uses 4 bytes per pixel, with an additional Alpha channel representing transparency.

The Alpha channel determines how transparent or opaque a pixel appears.

For example:
- Alpha = 0: Completely transparent.
- Alpha = 128: Approximately 50% transparent.
- Alpha = 255: Completely opaque.

This is particularly useful in graphical applications where images need transparent backgrounds or overlapping elements.

### 03. Pixel Indexing and Image Storage

An image is stored in memory as a one-dimensional byte array, even though it appears as a two-dimensional grid of pixels.

The pixels are generally stored row by row, which is known as row-major order.

For an image with width `n`, the starting byte index of pixel `(i, j)` can be calculated using:

**RGB:**
`(i * n + j) * 3`

**RGBA:**
`(i * n + j) * 4`

Here:
- `i` represents the row.
- `j` represents the column.
- `n` represents the image width.

For example, in a 4-pixel-wide RGB image, pixel `(1, 2)` starts at:

`(1 * 4 + 2) * 3 = 18`

Therefore, its Red, Green, and Blue values are stored at byte positions 18, 19, and 20.

We also calculated the memory required for an image.

For a 1920 × 1080 RGB image:

`1920 * 1080 * 3 = 6,220,800 bytes`

For an RGBA image, the storage requirement increases to:

`1920 * 1080 * 4 = 8,294,400 bytes`

This helped me understand why high-resolution images require significant memory even before compression.

### 04. Colour Channel Ordering

Another important concept was channel ordering. Although RGB and RGBA describe the colour components, the actual order in which these components are stored in memory can differ.

Some common formats include:

- RGBA — Red, Green, Blue, Alpha.
- BGRA — Blue, Green, Red, Alpha.
- ARGB — Alpha, Red, Green, Blue.

All these formats can represent the same visual colour, but the order of bytes differs.

Software must know the correct channel ordering when reading image data. Otherwise, colours can appear incorrectly. For example, interpreting blue values as red values can cause red and blue colours to become swapped.

We also connected this concept to Java image handling, where formats such as `TYPE_INT_ARGB` and `TYPE_3BYTE_BGR` use different pixel representations.

### 05. Endianness: Little-Endian vs Big-Endian

We then discussed endianness, which determines the order in which bytes of a multi-byte value are stored in memory.

There are two main types:

**Little-Endian:**
- Stores the least significant byte first.
- Commonly used by Intel x86 processors.

**Big-Endian:**
- Stores the most significant byte first.
- Used in network byte order.

For example, consider the hexadecimal number:

`0x12345678`

Its byte representation is:

- Little-Endian: `78 56 34 12`
- Big-Endian: `12 34 56 78`

This distinction is important when transferring or interpreting binary data across different systems.

### 06. Channel Ordering vs Endianness

One of the most important distinctions from this lecture was understanding that channel ordering and endianness are two different concepts.

Channel ordering determines the arrangement of colour components, such as RGBA, BGRA, or ARGB.

Endianness determines the order of bytes within a multi-byte numerical value.

For example, an opaque red pixel represented as `0xFFFF0000` in ARGB format would be stored as:

- Big-Endian: `FF FF 00 00`
- Little-Endian: `00 00 FF FF`

The same pixel value is represented, but its byte arrangement in memory changes.

This distinction helped me understand why image data can sometimes be interpreted incorrectly when moving between different systems or programming environments.

### Key Learning Points

- A pixel in an RGB image requires 3 bytes, while an RGBA pixel requires 4 bytes.
- An 8-bit channel supports intensity values between 0 and 255.
- A 24-bit RGB image can represent approximately 16.7 million colours.
- Images are commonly stored as one-dimensional byte arrays using row-major ordering.
- Pixel indexing depends on image width and the number of bytes per pixel.
- Channel ordering determines the arrangement of colour components in memory.
- Endianness determines the order of bytes within multi-byte values.
- Network byte order follows the big-endian convention.
- Incorrect channel ordering can cause colours to appear incorrectly, even when the underlying pixel data is valid.

### Practical Applications

These concepts are useful in several real-world applications:

- **Image Processing:** Understanding pixel locations and channel values is essential when applying filters and transformations.
- **Computer Graphics:** Correct colour-channel interpretation is necessary when rendering images and graphical objects.
- **Image Storage:** Calculating bytes per pixel helps estimate memory requirements for high-resolution images.
- **Networking:** Understanding byte ordering is important when transferring binary image data between different systems.
- **Java Image Processing:** Different image formats and byte layouts must be handled correctly when reading and manipulating image data.

### Overall Reflection

This lecture helped me understand the technical foundation behind digital images. Previously, I had mostly considered images as visual objects that could be edited, filtered, or transformed. However, understanding how pixels are represented as bytes gave me a clearer picture of what actually happens inside computer memory.

The most challenging part was distinguishing channel ordering from endianness because both involve the arrangement of bytes, but they operate at different levels. Working through hexadecimal examples made the distinction easier to understand.

Overall, this lecture connected the earlier image-processing concepts with the underlying data representation, helping me understand not just how images are processed, but also how they are stored and interpreted by computers.
