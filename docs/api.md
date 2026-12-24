
# Documentation

Namespaces: [main](#main)

---

# main

## Aliases for 'main'

```js
// ECI assignment number for ISO/IEC 8859-1 Latin-1 (AIM ECI 000003).
+ value ECI_ISO_8859_1 (3.to(u32))
// ECI assignment number for UTF-8 (ISO/IEC 18004 / AIM ECI 000026).
+ value ECI_UTF8 (26.to(u32))
// Maximum pixel width/height allowed for raster (PNG and raw pixel) rendering.
+ value MAX_IMAGE_DIMENSION (16384.to(uint))
// Maximum byte size allowed for a rendered raw pixel or text output buffer (256 MiB).
+ value MAX_PIXEL_BUFFER_BYTES ((256 * 1024 * 1024).to(uint))
// Maximum `width`/`height` pixel attribute value allowed in SVG output.
+ value MAX_SVG_DIMENSION (1000000000.to(uint))
// Maximum grid width/height (including quiet zones) allowed for terminal and ASCII rendering.
+ value MAX_TEXT_RENDER_DIM (4096.to(uint))
```

## Enums for 'main'

```js
// Error correction level (ISO/IEC 18004 Table 12).
+ enum ErrorCorrection { low, medium, quartile, high }
// Data encoding mode selected automatically for the input (or explicitly via `Segment`).
+ enum Mode { numeric, alphanumeric, byte, kanji }
// HMAC digest algorithm for `totp_payload` (`otpauth://totp/...`).
+ enum OtpAlgorithm { sha1, sha256, sha512 }
// Kind of data segment in a multi-segment QR code (ISO/IEC 18004 Section 7.4).
+ enum SegmentKind { numeric, alphanumeric, byte, kanji, eci }
// Module geometry used by the SVG renderer.
+ enum SvgShape { square, rounded, dot }
// Wi-Fi security protocol for `wifi_payload`.
+ enum WifiEncryption { wpa, wep, nopass, sae }
```

## Functions for 'main'

```js
// Encodes text or raw bytes `data` into a QR code at error correction level `ec`.
+ fn encode(data: local &[u8], ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
// Encodes raw bytes `data` into a QR code at error correction level `ec`.
+ fn encode_bytes(data: local &[u8], ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
// Encodes raw bytes `data` using exact O(n) dynamic-programming mixed-mode segmentation (switching between Numeric, Alphanumeric, and Byte segments to minimize symbol size).
+ fn encode_optimal(data: local &[u8], ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
// Encodes an explicit list of validated `Segment` values (Numeric, Alphanumeric, Byte, and/or ECI) into the smallest fitting QR version at error correction level `ec`.
+ fn encode_segments(segments: local &[Segment], ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
// Encodes an explicit list of validated `Segment` values using `options` (`ec`, `boost_ecc`, `min_version`, `max_version`, and optional explicit `mask`).
+ fn encode_segments_with_options(segments: local &[Segment], options: EncodeOptions (EncodeOptions{})) QrCode !Error
// Encodes raw bytes `data` into a QR code of an explicit `version` (1..40) at error correction level `ec`.
+ fn encode_version(data: local &[u8], version: uint, ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
// Encodes raw bytes `data` with full control over version bounds, error correction boosting, optimal mixed-mode segmentation, ECI UTF-8 header, and explicit mask selection.
+ fn encode_with_options(data: local &[u8], options: EncodeOptions (EncodeOptions{})) QrCode !Error
// Builds a geographic location QR code payload (`geo:<lat>,<lon>[,<alt>][?q=<query>]`, RFC 5870).
+ fn geo_payload(latitude: f64, longitude: f64, altitude: ?f64 (null), query: ?String (null)) String
// Builds a `mailto:` QR code payload with URL-encoded optional headers (`subject`, `body`, `cc`, `bcc`).
+ fn mailto_payload(address: local &[u8], subject: ?String (null), body: ?String (null), cc: ?String (null), bcc: ?String (null)) String
// Builds an SMS QR code payload (`SMSTO:<phone>` or `SMSTO:<phone>:<body>`).
+ fn sms_payload(phone: local &[u8], body: ?String (null)) String
// Builds a `tel:` QR code payload, stripping ASCII whitespace from `phone`.
+ fn tel_payload(phone: local &[u8]) String
// Builds a TOTP authenticator URI payload (`otpauth://totp/...`) compatible with Google Authenticator, 1Password, Authy, and other RFC 6238 authenticator apps.
+ fn totp_payload(secret: local &[u8], account: local &[u8], issuer: ?String (null), algorithm: OtpAlgorithm (OtpAlgorithm.sha1), digits: u8 (6), period: uint (30)) String
// Builds a URL QR code payload, trimming outer ASCII whitespace and prepending `https://` when no scheme (`://`) is present.
+ fn url_payload(raw_url: local &[u8]) String
// Builds a vCard 3.0 QR code payload from `card` (RFC 2426), escaping special characters.
+ fn vcard_payload(card: VCard) String
// Builds a standard Wi-Fi network QR code payload (`WIFI:T:...;S:...;P:...;;`), escaping special characters (`\`, `;`, `,`, `"`, `:`) in `ssid` and `password`.
+ fn wifi_payload(ssid: local &[u8], password: local &[u8] (""), encryption: WifiEncryption (WifiEncryption.wpa), hidden: bool (false)) String
```

## Classes for 'main'

```js
// An 8-bit RGBA color used by PNG and raw pixel renderers.
+ class Color {
    + a: u8
    + b: u8
    + g: u8
    + r: u8

    // Solid black (`#000000`, alpha `255`).
    + static fn black() Color
    // Creates an opaque RGB color (`a = 255`).
    + static fn rgb(r: u8, g: u8, b: u8) Color
    // Creates an RGBA color.
    + static fn rgba(r: u8, g: u8, b: u8, a: u8) Color
    // Fully transparent color (`alpha = 0`).
    + static fn transparent() Color
    // Solid white (`#ffffff`, alpha `255`).
    + static fn white() Color
}
```

```js
// Options controlling QR code encoding.
+ class EncodeOptions {
    // Automatically upgrade error correction (`L -> M -> Q -> H`) when the payload still fits in the chosen QR version.
    + boost_ecc: bool
    // Minimum error correction level (default: `ErrorCorrection.medium`).
    + ec: ErrorCorrection
    // Prepend an ECI 26 (UTF-8) assignment header before the payload.
    + eci_utf8: bool
    // Optional explicit mask pattern (`0..7`). When `null`, evaluates all 8 masks and selects the one with the lowest ISO penalty score; setting an explicit mask skips the 8-mask evaluation pass. Throws `Error.invalid_mask` if greater than `7`.
    + mask: ?u8
    // Maximum QR version to select (`1..40`).
    + max_version: uint
    // Minimum QR version to select (`1..40`).
    + min_version: uint
    // Use O(n) dynamic programming to split mixed inputs into bit-optimal Numeric, Alphanumeric, and Byte segments instead of a single mode.
    + optimize_segments: bool
}
```

```js
// Reusable QR code encoder holding scratch buffers for low- and zero-allocation batch encoding.
+ class Encoder {
    // Encodes text or raw bytes `data` reusing this encoder's scratch buffers.
    + fn encode(data: local &[u8], ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
    // Encodes raw bytes `data` reusing this encoder's scratch buffers.
    + fn encode_bytes(data: local &[u8], ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
    // Encodes raw bytes `data` using DP mixed-mode optimization, reusing scratch buffers.
    + fn encode_optimal(data: local &[u8], ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
    // Encodes raw bytes `data` with `options` reusing the encoder's internal module buffer (zero heap allocations after warmup).
    + fn encode_reuse(data: local &[u8], options: EncodeOptions (EncodeOptions{})) QrCode !Error
    // Encodes explicit `segments` at error correction level `ec`, reusing scratch buffers.
    + fn encode_segments(segments: local &[Segment], ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
    // Encodes explicit `segments` with `options` reusing the encoder's internal module buffer (zero heap allocations after warmup).
    + fn encode_segments_reuse(segments: local &[Segment], options: EncodeOptions (EncodeOptions{})) QrCode !Error
    // Encodes explicit `segments` with `options`, reusing scratch buffers.
    + fn encode_segments_with_options(segments: local &[Segment], options: EncodeOptions (EncodeOptions{})) QrCode !Error
    // Encodes raw bytes `data` into an explicit `version` (`1..40`) reusing scratch buffers.
    + fn encode_version(data: local &[u8], version: uint, ec: ErrorCorrection (ErrorCorrection.medium)) QrCode !Error
    // Encodes raw bytes `data` with `options`, reusing scratch buffers.
    + fn encode_with_options(data: local &[u8], options: EncodeOptions (EncodeOptions{})) QrCode !Error
    // Creates a new reusable encoder workspace.
    + static fn new() Encoder
    // Releases grown scratch buffers so the encoder can be reused with minimal memory.
    + fn reset() void
}
```

```js
// Thrown when input cannot be encoded as a QR code.
+ union Error {
    data_too_long(String)
    invalid_version(String)
    invalid_mask(String)

    + get message: String
    + fn to_string() String
}
```

```js
// Options for rendering a QR code into an 8-bit raw pixel buffer.
+ class PixelOptions {
    // Pixel channel layout: `1` (grayscale), `3` (RGB), or `4` (RGBA).
    + channels: u8
    // Color for dark modules (default: opaque black).
    + dark: Color
    // Color for light modules and quiet zone (default: opaque white).
    + light: Color
    // Border width in modules around the QR code (ISO standard recommends 4).
    + quiet_zone: uint
    // Pixel size of a single module (values of `0` default to `1`).
    + scale: uint
}
```

```js
// Options for rendering a QR code as a 1-bit PNG image.
+ class PngOptions {
    // Zlib compression level (`0..9`, default `6`).
    + compression: uint
    // Color for dark modules (default: opaque black).
    + dark: Color
    // Color for light modules and quiet zone (default: opaque white). Pass `Color.transparent()` (or any `Color` with `a < 255`) for a transparent background.
    + light: Color
    // Border width in modules around the QR code (ISO standard recommends 4).
    + quiet_zone: uint
    // Pixel size of a single module (values of `0` default to `1`).
    + scale: uint
}
```

```js
// A generated QR code symbol (ISO/IEC 18004).
+ class QrCode {
    // Error correction level used to encode this symbol.
    ~ ec: ErrorCorrection
    // Mask pattern selected by ISO penalty scoring or explicit option (`0..7`).
    ~ mask: u8
    // Encoding mode selected for the payload (`Mode.byte` for mixed-mode symbols).
    ~ mode: Mode
    // Width and height in modules (`21..177`, equal to `17 + 4 * version`).
    ~ size: uint
    // Symbol version (`1..40`).
    ~ version: uint

    // Returns `true` if the module at (`x`, `y`) is dark, or `false` if light or out of bounds.
    + fn at(x: uint, y: uint) bool
    // Computes the checked width/height in pixels for `to_png` / `to_pixels`, enforcing `MAX_IMAGE_DIMENSION` and overflow checks.
    + fn checked_image_size(scale: uint (1), quiet_zone: uint (4)) uint !RenderError
    // Width and height in pixels of the output produced by `to_png` or `to_pixels`.
    + fn image_size(scale: uint (1), quiet_zone: uint (4)) uint
    // Returns a zero-copy read-only view of the full row-major module grid (`size * size` bytes, where `0` is light and `1` is dark).
    + fn modules() &[u8]
    // Computes the exact byte length required for `to_pixels_in` / `to_pixels_with_in`, validating `channels` (`1`, `3`, or `4`) and enforcing overflow and memory limits.
    + fn pixel_buffer_size(scale: uint (1), quiet_zone: uint (4), channels: u8 (1)) uint !RenderError
    // Returns a zero-copy read-only view of row `y` (`size` bytes, where `0` is light and `1` is dark), or an empty slice if `y >= size`.
    + fn row(y: uint) &[u8]
    // Renders the QR code as plain ASCII art using `dark` and `light` strings per module.
    + fn to_ascii(quiet_zone: uint (2), dark: local &[u8] ("##"), light: local &[u8] ("  ")) String
    // Streams plain ASCII art output to `out` and returns the number of bytes written.
    + fn to_ascii_into(out: Writer, quiet_zone: uint (2), dark: local &[u8] ("##"), light: local &[u8] ("  ")) uint !RenderError
    // Renders raw 8-bit pixels (top row first) for use with `valk-image` or `valk-pdf`.
    + fn to_pixels(scale: uint (1), quiet_zone: uint (4), channels: u8 (1)) mut &[u8]
    // Renders raw 8-bit pixels into caller-owned buffer `out` with zero heap allocations, returning the number of bytes written (`dim * dim * channels`).
    + fn to_pixels_in(out: local mut &[u8], scale: uint (1), quiet_zone: uint (4), channels: u8 (1)) uint !RenderError
    // Renders raw 8-bit pixels with custom `options` (colors, alpha, channels, scale, quiet zone).
    + fn to_pixels_with(options: PixelOptions (PixelOptions{})) mut &[u8] !RenderError
    // Renders raw 8-bit pixels with custom `options` (colors, alpha, channels, scale, quiet zone) into caller-owned buffer `out` with zero heap allocations, returning bytes written.
    + fn to_pixels_with_in(out: local mut &[u8], options: PixelOptions (PixelOptions{})) uint !RenderError
    // Encodes the QR code directly as a 1-bit grayscale PNG image with zero external dependencies.
    + fn to_png(scale: uint (8), quiet_zone: uint (4)) String
    // Streams a 1-bit PNG image with `options` to `out` and returns the number of bytes written.
    + fn to_png_into(out: Writer, options: PngOptions (PngOptions{})) uint !RenderError
    // Encodes the QR code as a 1-bit PNG image with custom colors, transparency, and compression.
    + fn to_png_with(options: PngOptions (PngOptions{})) String !RenderError
    // Renders raw 8-bit RGBA pixels (`dim * dim * 4` bytes) with custom colors.
    + fn to_rgba(scale: uint (1), quiet_zone: uint (4), dark: Color (Color.black()), light: Color (Color.white())) mut &[u8] !RenderError
    // Renders raw 8-bit RGBA pixels into caller-owned buffer `out` with zero heap allocations, returning the number of bytes written (`dim * dim * 4`).
    + fn to_rgba_in(out: local mut &[u8], scale: uint (1), quiet_zone: uint (4), dark: Color (Color.black()), light: Color (Color.white())) uint !RenderError
    // Renders the QR code as a compact SVG string.
    + fn to_svg(options: SvgOptions (SvgOptions{})) String
    // Streams a compact SVG document to `out` and returns the number of bytes written.
    + fn to_svg_into(out: Writer, options: SvgOptions (SvgOptions{})) uint !RenderError
    // Renders the QR code using UTF-8 half-block characters (`▀`, `▄`, `█`, ` `), packing two module rows into each terminal line so the symbol appears square.
    + fn to_terminal(options: TerminalOptions (TerminalOptions{})) String
    // Streams UTF-8 half-block terminal output to `out` and returns the number of bytes written.
    + fn to_terminal_into(out: Writer, options: TerminalOptions (TerminalOptions{})) uint !RenderError
    // Appends plain ASCII art output to `out` and returns the number of bytes written.
    + fn write_ascii(out: ByteBuffer, quiet_zone: uint (2), dark: local &[u8] ("##"), light: local &[u8] ("  ")) uint !RenderError
    // Streams plain ASCII art output to `out` and returns the number of bytes written.
    + fn write_ascii_into(out: Writer, quiet_zone: uint (2), dark: local &[u8] ("##"), light: local &[u8] ("  ")) uint !RenderError
    // Appends a 1-bit PNG image with `options` (grayscale black-on-white or indexed color with custom RGB/alpha) to `out`, returning the number of bytes written.
    + fn write_png(out: ByteBuffer, options: PngOptions (PngOptions{})) uint !RenderError
    // Renders the QR code as a 1-bit PNG and writes it directly to `path`.
    + fn write_png_file(path: String, options: PngOptions (PngOptions{})) void !RenderError
    // Streams a 1-bit PNG image with `options` to `out` and returns the number of bytes written.
    + fn write_png_into(out: Writer, options: PngOptions (PngOptions{})) uint !RenderError
    // Appends a compact, crisp SVG document to `out` and returns the number of bytes written.
    + fn write_svg(out: ByteBuffer, options: SvgOptions (SvgOptions{})) uint !RenderError
    // Renders the QR code as SVG and writes it directly to `path`.
    + fn write_svg_file(path: String, options: SvgOptions (SvgOptions{})) void !RenderError
    // Streams a compact SVG document to `out` and returns the number of bytes written.
    + fn write_svg_into(out: Writer, options: SvgOptions (SvgOptions{})) uint !RenderError
    // Appends UTF-8 half-block terminal output (`▀`, `▄`, `█`, ` `) to `out` and returns the number of bytes written.
    + fn write_terminal(out: ByteBuffer, options: TerminalOptions (TerminalOptions{})) uint !RenderError
    // Streams UTF-8 half-block terminal output to `out` and returns the number of bytes written.
    + fn write_terminal_into(out: Writer, options: TerminalOptions (TerminalOptions{})) uint !RenderError
}
```

```js
// Thrown when a QR code cannot be rendered with the requested options or destination buffer.
+ union RenderError {
    dimensions_too_large(String)
    invalid_channels(String)
    buffer_too_small(String)
    io_error(String)

    + get message: String
    + fn to_string() String
}
```

```js
// A validated QR code data segment (Numeric, Alphanumeric, Byte, or ECI header).
+ class Segment {
    // ECI assignment number for `SegmentKind.eci` segments (`0` for data segments).
    ~ eci_value: u32
    // Encoding kind of this segment.
    ~ kind: SegmentKind

    // Creates an Alphanumeric segment (`0-9A-Z $%*+-./:`). Throws `SegmentError.invalid_alphanumeric` if any byte is outside the QR alphanumeric character set.
    + static fn alphanumeric(data: local &[u8]) Segment !SegmentError
    // Creates a Byte segment containing arbitrary bytes or UTF-8 text.
    + static fn byte(data: local &[u8]) Segment
    // Returns a read-only view of this segment's payload bytes (empty for ECI segments).
    + fn data() &[u8]
    // Creates an Extended Channel Interpretation (ECI) header segment for `assignment` (`0..999999`).
    + static fn eci(assignment: u32) Segment !SegmentError
    // Creates a Kanji segment from Shift JIS double-byte pairs (`0x8140..0x9FFC` or `0xE040..0xEBBF`, ISO/IEC 18004 Section 7.4.5). Throws `SegmentError.invalid_kanji` on odd length or invalid pairs.
    + static fn kanji(sjis_bytes: local &[u8]) Segment !SegmentError
    // Creates a Numeric segment (`0`-`9`). Throws `SegmentError.invalid_numeric` if any byte is outside `'0'..'9'`.
    + static fn numeric(data: local &[u8]) Segment !SegmentError
    // Splits `data` into the bit-optimal sequence of Numeric, Alphanumeric, and Byte segments for the character-count bit widths of `version` (`1..9`, `10..26`, or `27..40`) using exact O(n) dynamic programming.
    + static fn optimize(data: local &[u8], version: uint (1)) Array[Segment]
    // Creates an ECI header segment for UTF-8 (`ECI_UTF8 = 26`).
    + static fn utf8_eci() Segment
}
```

```js
// Thrown when constructing a QR code `Segment` with invalid content.
+ union SegmentError {
    invalid_numeric(String)
    invalid_alphanumeric(String)
    invalid_kanji(String)
    invalid_eci(String)

    + get message: String
    + fn to_string() String
}
```

```js
// Options for rendering a QR code as an SVG document.
+ class SvgOptions {
    // Corner radius in module units (`0.0..0.5`) when `shape` is `SvgShape.rounded`.
    + corner_radius: f64
    // Fill color for dark modules.
    + dark: String
    // Fill color for the background; set to `null` or `""` for a transparent background.
    + light: ?String
    // Pixel size of a single module in the SVG `width` and `height` attributes.
    + module_size: uint
    // Border width in modules around the QR code (ISO standard recommends 4).
    + quiet_zone: uint
    // Module shape (`square`, `rounded`, or `dot`).
    + shape: SvgShape
}
```

```js
// Options for rendering a QR code to a UTF-8 terminal using half-block characters.
+ class TerminalOptions {
    // Wrap each line with ANSI high-contrast black-on-white escape codes so the QR code scans cleanly regardless of the terminal color theme.
    + ansi: bool
    // Swap foreground and background blocks (set `true` for dark-background terminals so the quiet zone appears bright and phone cameras scan it cleanly).
    + invert: bool
    // Border width in modules around the QR code.
    + quiet_zone: uint
}
```

```js
// Contact fields for building a vCard 3.0 QR code payload with `vcard_payload`.
+ class VCard {
    // Street / postal address (`ADR:;;address;;;;`).
    + address: ?String
    // Email address (`EMAIL:`).
    + email: ?String
    // Given / first name (`N:;first;;;`).
    + first_name: String
    // Display name (`FN:`). Synthesized from `first_name` / `last_name` when empty.
    + full_name: String
    // Family / last name (`N:last;;;;`).
    + last_name: String
    // Free-form note (`NOTE:`).
    + note: ?String
    // Company or organization (`ORG:`).
    + organization: ?String
    // Telephone number (`TEL:`).
    + phone: ?String
    // Job title (`TITLE:`).
    + title: ?String
    // Website URL (`URL:`).
    + url: ?String
}
```
