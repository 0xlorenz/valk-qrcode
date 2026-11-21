
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// Error correction level (ISO/IEC 18004 Table 12).
+ enum ErrorCorrection { low, medium, quartile, high }
// Data encoding mode selected automatically for the input.
+ enum Mode { numeric, alphanumeric, byte }
```

## Functions for 'main'

```js
// Encodes UTF-8 `text` into a QR code at error correction level `ec`.
+ fn encode(text: String, ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
// Encodes raw bytes `data` into a QR code at error correction level `ec`.
+ fn encode_bytes(data: local &[u8], ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
// Encodes raw bytes `data` into a QR code of an explicit `version` (1..40) at error correction level `ec`.
+ fn encode_version(data: local &[u8], version: uint, ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
```

## Classes for 'main'

```js
// Thrown when input cannot be encoded as a QR code.
+ union Error {
    data_too_long(String)
    invalid_version(String)

    + get message: String
    + fn to_string() String
}
```

```js
// A generated QR code symbol (ISO/IEC 18004).
+ class QrCode {
    // Error correction level used to encode this symbol.
    ~ ec: ErrorCorrection
    // Mask pattern selected by ISO penalty scoring (`0..7`).
    ~ mask: u8
    // Encoding mode selected for the payload.
    ~ mode: Mode
    // Width and height in modules (`21..177`, equal to `17 + 4 * version`).
    ~ size: uint
    // Symbol version (`1..40`).
    ~ version: uint

    // Returns `true` if the module at (`x`, `y`) is dark, or `false` if light or out of bounds.
    + fn at(x: uint, y: uint) bool
    // Width and height in pixels of the output produced by `to_png` or `to_pixels`.
    + fn image_size(scale: uint (1), quiet_zone: uint (4)) uint
    // Renders the QR code as plain ASCII art using `dark` and `light` strings per module.
    + fn to_ascii(quiet_zone: uint (2), dark: String ("##"), light: String ("  ")) String
    // Renders raw 8-bit pixels (top row first) for use with `valk-image` or `valk-pdf`.
    + fn to_pixels(scale: uint (1), quiet_zone: uint (4), channels: u8 (1)) mut &[u8]
    // Encodes the QR code directly as a 1-bit grayscale PNG image with zero external dependencies.
    + fn to_png(scale: uint (8), quiet_zone: uint (4)) String
    // Renders the QR code as a compact, crisp SVG string.
    + fn to_svg(options: SvgOptions (SvgOptions{})) String
    // Renders the QR code using UTF-8 half-block characters (`▀`, `▄`, `█`, ` `), packing two module rows into each terminal line so the symbol appears square.
    + fn to_terminal(options: TerminalOptions (TerminalOptions{})) String
}
```

```js
// Options for rendering a QR code as an SVG document.
+ class SvgOptions {
    // Fill color for dark modules.
    + dark: String
    // Fill color for the background; set to `""` for a transparent background.
    + light: String
    // Pixel size of a single module in the SVG `width` and `height` attributes.
    + module_size: uint
    // Border width in modules around the QR code (ISO standard recommends 4).
    + quiet_zone: uint
}
```

```js
// Options for rendering a QR code to a UTF-8 terminal using half-block characters.
+ class TerminalOptions {
    // Swap foreground and background blocks (set `true` for dark-background terminals so the quiet zone appears bright and phone cameras scan it cleanly).
    + invert: bool
    // Border width in modules around the QR code.
    + quiet_zone: uint
}
```
