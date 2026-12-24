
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

### ECI_ISO_8859_1

ECI assignment number for ISO/IEC 8859-1 Latin-1 (AIM ECI 000003).

### ECI_UTF8

ECI assignment number for UTF-8 (ISO/IEC 18004 / AIM ECI 000026).

### MAX_IMAGE_DIMENSION

Maximum pixel width/height allowed for raster (PNG and raw pixel) rendering.

### MAX_PIXEL_BUFFER_BYTES

Maximum byte size allowed for a rendered raw pixel or text output buffer (256 MiB).

### MAX_SVG_DIMENSION

Maximum `width`/`height` pixel attribute value allowed in SVG output.

### MAX_TEXT_RENDER_DIM

Maximum grid width/height (including quiet zones) allowed for terminal and ASCII rendering.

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

### ErrorCorrection

Error correction level (ISO/IEC 18004 Table 12).

Higher levels recover more damaged modules at the cost of lower data capacity.

### Mode

Data encoding mode selected automatically for the input (or explicitly via `Segment`).

### OtpAlgorithm

HMAC digest algorithm for `totp_payload` (`otpauth://totp/...`).

### SegmentKind

Kind of data segment in a multi-segment QR code (ISO/IEC 18004 Section 7.4).

### SvgShape

Module geometry used by the SVG renderer.

### WifiEncryption

Wi-Fi security protocol for `wifi_payload`.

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

### encode

Encodes text or raw bytes `data` into a QR code at error correction level `ec`.

Automatically picks the most compact encoding mode (numeric, alphanumeric, or byte)
and the smallest QR version (1..40) that fits the input.

### encode_bytes

Encodes raw bytes `data` into a QR code at error correction level `ec`.

Automatically picks the most compact encoding mode (numeric, alphanumeric, or byte)
and the smallest QR version (1..40) that fits the input.

### encode_optimal

Encodes raw bytes `data` using exact O(n) dynamic-programming mixed-mode segmentation
(switching between Numeric, Alphanumeric, and Byte segments to minimize symbol size).

### encode_segments

Encodes an explicit list of validated `Segment` values (Numeric, Alphanumeric, Byte, and/or ECI)
into the smallest fitting QR version at error correction level `ec`.

### encode_segments_with_options

Encodes an explicit list of validated `Segment` values using `options` (`ec`, `boost_ecc`,
`min_version`, `max_version`, and optional explicit `mask`).

### encode_version

Encodes raw bytes `data` into a QR code of an explicit `version` (1..40) at error
correction level `ec`.

Throws `invalid_version` when `version` is outside `1..40` and `data_too_long` when
`data` does not fit in that version.

### encode_with_options

Encodes raw bytes `data` with full control over version bounds, error correction boosting,
optimal mixed-mode segmentation, ECI UTF-8 header, and explicit mask selection.

### geo_payload

Builds a geographic location QR code payload (`geo:<lat>,<lon>[,<alt>][?q=<query>]`, RFC 5870).

### mailto_payload

Builds a `mailto:` QR code payload with URL-encoded optional headers (`subject`, `body`, `cc`, `bcc`).

### sms_payload

Builds an SMS QR code payload (`SMSTO:<phone>` or `SMSTO:<phone>:<body>`).

### tel_payload

Builds a `tel:` QR code payload, stripping ASCII whitespace from `phone`.

### totp_payload

Builds a TOTP authenticator URI payload (`otpauth://totp/...`) compatible with
Google Authenticator, 1Password, Authy, and other RFC 6238 authenticator apps.

Strips whitespace and uppercases `secret`. Omits `algorithm`, `digits`, and `period`
query parameters when set to their standard defaults (`SHA1`, `6`, `30`).

### url_payload

Builds a URL QR code payload, trimming outer ASCII whitespace and prepending
`https://` when no scheme (`://`) is present.

### vcard_payload

Builds a vCard 3.0 QR code payload from `card` (RFC 2426), escaping special characters.

### wifi_payload

Builds a standard Wi-Fi network QR code payload (`WIFI:T:...;S:...;P:...;;`),
escaping special characters (`\`, `;`, `,`, `"`, `:`) in `ssid` and `password`.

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

### Color

An 8-bit RGBA color used by PNG and raw pixel renderers.

#### black

Solid black (`#000000`, alpha `255`).

#### rgb

Creates an opaque RGB color (`a = 255`).

#### rgba

Creates an RGBA color.

#### transparent

Fully transparent color (`alpha = 0`).

#### white

Solid white (`#ffffff`, alpha `255`).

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

### EncodeOptions

Options controlling QR code encoding.

#### boost_ecc

Automatically upgrade error correction (`L -> M -> Q -> H`) when the payload
still fits in the chosen QR version.

#### ec

Minimum error correction level (default: `ErrorCorrection.medium`).

#### eci_utf8

Prepend an ECI 26 (UTF-8) assignment header before the payload.

#### mask

Optional explicit mask pattern (`0..7`). When `null`, evaluates all 8 masks and
selects the one with the lowest ISO penalty score; setting an explicit mask skips
the 8-mask evaluation pass. Throws `Error.invalid_mask` if greater than `7`.

#### max_version

Maximum QR version to select (`1..40`).

#### min_version

Minimum QR version to select (`1..40`).

#### optimize_segments

Use O(n) dynamic programming to split mixed inputs into bit-optimal Numeric,
Alphanumeric, and Byte segments instead of a single mode.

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

### Encoder

Reusable QR code encoder holding scratch buffers for low- and zero-allocation batch encoding.

All internal codeword, Reed-Solomon, function-pattern, and DP segmentation buffers are grown
lazily and reused across calls. Standard `encode*` methods allocate only the returned `QrCode`'s
module buffer (independent per call). `encode_reuse` and `encode_segments_reuse` additionally
reuse the module buffer for zero heap allocations after warmup.

#### encode

Encodes text or raw bytes `data` reusing this encoder's scratch buffers.

#### encode_bytes

Encodes raw bytes `data` reusing this encoder's scratch buffers.

#### encode_optimal

Encodes raw bytes `data` using DP mixed-mode optimization, reusing scratch buffers.

#### encode_reuse

Encodes raw bytes `data` with `options` reusing the encoder's internal module buffer
(zero heap allocations after warmup).

The returned `QrCode` borrows this encoder's internal module storage and remains valid
until the next `encode_reuse` or `encode_segments_reuse` call on the same `Encoder`.

#### encode_segments

Encodes explicit `segments` at error correction level `ec`, reusing scratch buffers.

#### encode_segments_reuse

Encodes explicit `segments` with `options` reusing the encoder's internal module buffer
(zero heap allocations after warmup).

The returned `QrCode` borrows this encoder's internal module storage and remains valid
until the next `encode_reuse` or `encode_segments_reuse` call on the same `Encoder`.

#### encode_segments_with_options

Encodes explicit `segments` with `options`, reusing scratch buffers.

#### encode_version

Encodes raw bytes `data` into an explicit `version` (`1..40`) reusing scratch buffers.

#### encode_with_options

Encodes raw bytes `data` with `options`, reusing scratch buffers.

#### new

Creates a new reusable encoder workspace.

#### reset

Releases grown scratch buffers so the encoder can be reused with minimal memory.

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

### Error

Thrown when input cannot be encoded as a QR code.

- `data_too_long(message)`: the input exceeds the capacity of version 40 (or the requested version)
  at the chosen error correction level.
- `invalid_version(message)`: the requested QR version is outside `1..40`.
- `invalid_mask(message)`: the requested mask pattern is outside `0..7`.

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

### PixelOptions

Options for rendering a QR code into an 8-bit raw pixel buffer.

#### channels

Pixel channel layout: `1` (grayscale), `3` (RGB), or `4` (RGBA).

#### dark

Color for dark modules (default: opaque black).

#### light

Color for light modules and quiet zone (default: opaque white).

#### quiet_zone

Border width in modules around the QR code (ISO standard recommends 4).

#### scale

Pixel size of a single module (values of `0` default to `1`).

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

### PngOptions

Options for rendering a QR code as a 1-bit PNG image.

Default black-on-white renders as 1-bit grayscale (color type 0). Custom colors or
transparency (`alpha < 255`) render as 1-bit indexed color (color type 3) with a
6-byte `PLTE` chunk and optional `tRNS` chunk.

#### compression

Zlib compression level (`0..9`, default `6`).

#### dark

Color for dark modules (default: opaque black).

#### light

Color for light modules and quiet zone (default: opaque white).
Pass `Color.transparent()` (or any `Color` with `a < 255`) for a transparent background.

#### quiet_zone

Border width in modules around the QR code (ISO standard recommends 4).

#### scale

Pixel size of a single module (values of `0` default to `1`).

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

### QrCode

A generated QR code symbol (ISO/IEC 18004).

Inspect individual modules with `at(x, y)` or zero-copy views `modules()` and `row(y)`,
or render to SVG, PNG, terminal UTF-8, ASCII, or raw pixels.

#### ec

Error correction level used to encode this symbol.

#### mask

Mask pattern selected by ISO penalty scoring or explicit option (`0..7`).

#### mode

Encoding mode selected for the payload (`Mode.byte` for mixed-mode symbols).

#### size

Width and height in modules (`21..177`, equal to `17 + 4 * version`).

#### version

Symbol version (`1..40`).

#### at

Returns `true` if the module at (`x`, `y`) is dark, or `false` if light or out of bounds.

#### checked_image_size

Computes the checked width/height in pixels for `to_png` / `to_pixels`, enforcing
`MAX_IMAGE_DIMENSION` and overflow checks.

#### image_size

Width and height in pixels of the output produced by `to_png` or `to_pixels`.

#### modules

Returns a zero-copy read-only view of the full row-major module grid (`size * size` bytes,
where `0` is light and `1` is dark).

#### pixel_buffer_size

Computes the exact byte length required for `to_pixels_in` / `to_pixels_with_in`,
validating `channels` (`1`, `3`, or `4`) and enforcing overflow and memory limits.

#### row

Returns a zero-copy read-only view of row `y` (`size` bytes, where `0` is light and `1` is dark),
or an empty slice if `y >= size`.

#### to_ascii

Renders the QR code as plain ASCII art using `dark` and `light` strings per module.

#### to_ascii_into

Streams plain ASCII art output to `out` and returns the number of bytes written.

Writes directly when `out` is a `ByteBuffer`.

#### to_pixels

Renders raw 8-bit pixels (top row first) for use with `valk-image` or `valk-pdf`.

`channels` selects the pixel layout: `1` for grayscale, `3` for RGB, or `4` for RGBA.
Dark modules are black (`0`), light modules are white (`255`), and alpha is opaque (`255`).

#### to_pixels_in

Renders raw 8-bit pixels into caller-owned buffer `out` with zero heap allocations,
returning the number of bytes written (`dim * dim * channels`).

#### to_pixels_with

Renders raw 8-bit pixels with custom `options` (colors, alpha, channels, scale, quiet zone).

#### to_pixels_with_in

Renders raw 8-bit pixels with custom `options` (colors, alpha, channels, scale, quiet zone)
into caller-owned buffer `out` with zero heap allocations, returning bytes written.

#### to_png

Encodes the QR code directly as a 1-bit grayscale PNG image with zero external dependencies.

#### to_png_into

Streams a 1-bit PNG image with `options` to `out` and returns the number of bytes written.

Writes directly when `out` is a `ByteBuffer`.

#### to_png_with

Encodes the QR code as a 1-bit PNG image with custom colors, transparency, and compression.

#### to_rgba

Renders raw 8-bit RGBA pixels (`dim * dim * 4` bytes) with custom colors.

#### to_rgba_in

Renders raw 8-bit RGBA pixels into caller-owned buffer `out` with zero heap allocations,
returning the number of bytes written (`dim * dim * 4`).

#### to_svg

Renders the QR code as a compact SVG string.

#### to_svg_into

Streams a compact SVG document to `out` and returns the number of bytes written.

Writes directly when `out` is a `ByteBuffer`.

#### to_terminal

Renders the QR code using UTF-8 half-block characters (`▀`, `▄`, `█`, ` `), packing
two module rows into each terminal line so the symbol appears square.

#### to_terminal_into

Streams UTF-8 half-block terminal output to `out` and returns the number of bytes written.

Writes directly when `out` is a `ByteBuffer`.

#### write_ascii

Appends plain ASCII art output to `out` and returns the number of bytes written.

#### write_ascii_into

Streams plain ASCII art output to `out` and returns the number of bytes written.

#### write_png

Appends a 1-bit PNG image with `options` (grayscale black-on-white or indexed color
with custom RGB/alpha) to `out`, returning the number of bytes written.

#### write_png_file

Renders the QR code as a 1-bit PNG and writes it directly to `path`.

#### write_png_into

Streams a 1-bit PNG image with `options` to `out` and returns the number of bytes written.

#### write_svg

Appends a compact, crisp SVG document to `out` and returns the number of bytes written.

#### write_svg_file

Renders the QR code as SVG and writes it directly to `path`.

#### write_svg_into

Streams a compact SVG document to `out` and returns the number of bytes written.

#### write_terminal

Appends UTF-8 half-block terminal output (`▀`, `▄`, `█`, ` `) to `out` and returns
the number of bytes written.

#### write_terminal_into

Streams UTF-8 half-block terminal output to `out` and returns the number of bytes written.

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

### RenderError

Thrown when a QR code cannot be rendered with the requested options or destination buffer.

- `dimensions_too_large(message)`: scale, quiet zone, or image dimensions overflow or exceed
  safe rendering limits.
- `invalid_channels(message)`: requested pixel channel count is not `1`, `3`, or `4`.
- `buffer_too_small(message)`: caller-supplied output buffer is smaller than required.
- `io_error(message)`: writing rendered output to an `io.Writer` failed.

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

### Segment

A validated QR code data segment (Numeric, Alphanumeric, Byte, or ECI header).

Combine multiple segments with `encode_segments` or `encode_segments_with_options`
for mixed-mode encoding or explicit ECI (such as UTF-8 ECI 26) headers.

#### eci_value

ECI assignment number for `SegmentKind.eci` segments (`0` for data segments).

#### kind

Encoding kind of this segment.

#### alphanumeric

Creates an Alphanumeric segment (`0-9A-Z $%*+-./:`). Throws `SegmentError.invalid_alphanumeric`
if any byte is outside the QR alphanumeric character set.

#### byte

Creates a Byte segment containing arbitrary bytes or UTF-8 text.

#### data

Returns a read-only view of this segment's payload bytes (empty for ECI segments).

#### eci

Creates an Extended Channel Interpretation (ECI) header segment for `assignment` (`0..999999`).

Use `ECI_UTF8` (`26`) or `Segment.utf8_eci()` to declare UTF-8 encoding for subsequent
byte segments. Throws `SegmentError.invalid_eci` when `assignment > 999999`.

#### kanji

Creates a Kanji segment from Shift JIS double-byte pairs (`0x8140..0x9FFC` or
`0xE040..0xEBBF`, ISO/IEC 18004 Section 7.4.5). Throws `SegmentError.invalid_kanji`
on odd length or invalid pairs.

#### numeric

Creates a Numeric segment (`0`-`9`). Throws `SegmentError.invalid_numeric` if any byte
is outside `'0'..'9'`.

#### optimize

Splits `data` into the bit-optimal sequence of Numeric, Alphanumeric, and Byte segments
for the character-count bit widths of `version` (`1..9`, `10..26`, or `27..40`) using
exact O(n) dynamic programming.

#### utf8_eci

Creates an ECI header segment for UTF-8 (`ECI_UTF8 = 26`).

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

### SegmentError

Thrown when constructing a QR code `Segment` with invalid content.

- `invalid_numeric(message)`: byte outside ASCII `'0'..'9'` in a numeric segment.
- `invalid_alphanumeric(message)`: byte outside the QR alphanumeric charset in an alphanumeric segment.
- `invalid_kanji(message)`: odd byte length or Shift JIS pair outside the ISO/IEC 18004 Kanji range.
- `invalid_eci(message)`: ECI assignment number is outside `0..999999`.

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

### SvgOptions

Options for rendering a QR code as an SVG document.

#### corner_radius

Corner radius in module units (`0.0..0.5`) when `shape` is `SvgShape.rounded`.

#### dark

Fill color for dark modules.

#### light

Fill color for the background; set to `null` or `""` for a transparent background.

#### module_size

Pixel size of a single module in the SVG `width` and `height` attributes.

#### quiet_zone

Border width in modules around the QR code (ISO standard recommends 4).

#### shape

Module shape (`square`, `rounded`, or `dot`).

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

### TerminalOptions

Options for rendering a QR code to a UTF-8 terminal using half-block characters.

#### ansi

Wrap each line with ANSI high-contrast black-on-white escape codes so the QR code
scans cleanly regardless of the terminal color theme.

#### invert

Swap foreground and background blocks (set `true` for dark-background terminals
so the quiet zone appears bright and phone cameras scan it cleanly).

#### quiet_zone

Border width in modules around the QR code.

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

### VCard

Contact fields for building a vCard 3.0 QR code payload with `vcard_payload`.

#### address

Street / postal address (`ADR:;;address;;;;`).

#### email

Email address (`EMAIL:`).

#### first_name

Given / first name (`N:;first;;;`).

#### full_name

Display name (`FN:`). Synthesized from `first_name` / `last_name` when empty.

#### last_name

Family / last name (`N:last;;;;`).

#### note

Free-form note (`NOTE:`).

#### organization

Company or organization (`ORG:`).

#### phone

Telephone number (`TEL:`).

#### title

Job title (`TITLE:`).

#### url

Website URL (`URL:`).
