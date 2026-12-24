# valk-qrcode

Pure-[Valk](https://valk-lang.dev) QR code generator implementing ISO/IEC 18004 (versions 1–40,
error correction levels L/M/Q/H, Numeric/Alphanumeric/Byte/Kanji/ECI modes), with payload builders
(Wi-Fi, vCard, URL, mailto, tel, SMS, Geo, TOTP `otpauth://`) and built-in SVG (square/rounded/dot),
PNG (grayscale, custom RGB, and transparent indexed), ANSI/UTF-8 terminal, ASCII, and raw RGBA/pixel
renderers. Zero external dependencies and zero `@unsafe` code.

Requires Valk 0.12.0 or newer.

## Install

```
vman install github.com/0xlorenz/valk-qrcode
```

## Quick Start

```rust
use qrcode
use valk.fs

fn main() {
    let qr = qrcode.encode("https://valk-lang.dev", qrcode.ErrorCorrection.medium) ! panic(E.message)

    // Print directly to the terminal (scannable with a phone camera)
    print(qr.to_terminal(qrcode.TerminalOptions { quiet_zone: 2, invert: true }))

    // Write crisp SVG and 1-bit PNG files with no extra dependencies
    fs.write("qr.svg", qr.to_svg()) ! panic("Cannot write qr.svg")
    fs.write("qr.png", qr.to_png(8, 4)) ! panic("Cannot write qr.png")
}
```

![QR code for https://valk-lang.dev](docs/valk-lang-qr.png)

## Simple API

### Encoding

- `qrcode.encode(data, ec)` encodes text or raw bytes (`local &[u8]`), automatically choosing the
  most compact single ISO/IEC 18004 mode (Numeric, Alphanumeric, or Byte) and the smallest version
  (1–40) that fits.
- `qrcode.encode_bytes(data, ec)` alias for `encode` accepting `local &[u8]`.
- `qrcode.encode_version(data, version, ec)` encodes into an explicit version (`1..40`).
- `qrcode.encode_optimal(data, ec)` uses exact O(n) dynamic programming to split mixed inputs into
  bit-optimal Numeric, Alphanumeric, and Byte segments (reducing symbol version on mixed URLs,
  tokens, or invoices).
- `qrcode.encode_with_options(data, EncodeOptions { ... })` supports:
  - `ec`: minimum error correction level (`low`, `medium`, `quartile`, `high`)
  - `boost_ecc`: automatically upgrade `L -> M -> Q -> H` when the payload still fits in the same version
  - `min_version` / `max_version`: constrain symbol version (`1..40`)
  - `mask`: optional explicit mask (`0..7`) to skip the 8-mask evaluation pass
  - `optimize_segments`: enable DP mixed-mode segmentation
  - `eci_utf8`: prepend an ECI 26 (`ECI_UTF8`) UTF-8 assignment header
- `qrcode.encode_segments(segments, ec)` / `qrcode.encode_segments_with_options(segments, options)`
  encode explicit validated `Segment` lists (`Segment.numeric`, `Segment.alphanumeric`,
  `Segment.byte`, `Segment.kanji`, `Segment.eci`, `Segment.utf8_eci`, and `Segment.optimize`).

### Payload Builders

- `qrcode.wifi_payload(ssid, password, encryption, hidden)` — standard `WIFI:T:...;S:...;P:...;;`
- `qrcode.vcard_payload(VCard { ... })` — RFC 2426 vCard 3.0 contact card
- `qrcode.url_payload(url)` — trims whitespace and adds `https://` when no scheme is present
- `qrcode.mailto_payload(address, subject, body, cc, bcc)` — URL-encoded `mailto:` URI
- `qrcode.tel_payload(phone)` — normalized `tel:` URI
- `qrcode.sms_payload(phone, body)` — `SMSTO:` payload
- `qrcode.geo_payload(latitude, longitude, altitude, query)` — RFC 5870 `geo:` URI
- `qrcode.totp_payload(secret, account, issuer, algorithm, digits, period)` — `otpauth://totp/...` URI

Four error correction levels are available via `qrcode.ErrorCorrection`:
- `low` (~7% recovery, up to 7,089 digits / 4,296 alphanumeric / 2,953 bytes)
- `medium` (~15% recovery, default)
- `quartile` (~25% recovery)
- `high` (~30% recovery)

### Rendering

- **SVG**: `qr.to_svg(SvgOptions { module_size: 8, quiet_zone: 4, dark: "#000000", light: "#ffffff", shape: SvgShape.square })`
  emits a compact single-`<path>` SVG with XML-escaped attributes, supporting `SvgShape.square`
  (run-merged with `shape-rendering="crispEdges"`), `SvgShape.rounded` (configurable `corner_radius`),
  and `SvgShape.dot`. Pass `light: null` or `light: ""` for a transparent background. Use
  `qr.write_svg_file(path, opts)` to save directly to disk.
- **PNG**: `qr.to_png(scale, quiet_zone)` emits a valid 1-bit grayscale PNG using `valk.compress`
  directly. Use `qr.to_png_with(PngOptions { scale: 8, quiet_zone: 4, dark: Color.rgb(15, 23, 42), light: Color.transparent() })`
  for custom RGB colors and transparent backgrounds (1-bit indexed PNG with `PLTE` and optional `tRNS`),
  or `qr.write_png_file(path, opts)` to write directly to disk.
- **Terminal**: `qr.to_terminal(TerminalOptions { quiet_zone: 2, invert: false, ansi: false })` packs
  two module rows per line using UTF-8 half-block characters (`▀`, `▄`, `█`, ` `). Set `invert: true`
  on dark-background terminals or `ansi: true` for explicit ANSI black-on-white contrast.
- **ASCII**: `qr.to_ascii(quiet_zone, dark, light)` renders plain text (defaults to `"##"` / `"  "`).
- **Raw pixels / RGBA**: `qr.to_rgba(scale, quiet_zone, dark, light)` and `qr.to_pixels(scale, quiet_zone, channels)`
  return 8-bit pixel buffers (`1` grayscale, `3` RGB, or `4` RGBA) of size `qr.image_size(scale, quiet_zone)`
  squared. Use `qr.to_pixels_with(PixelOptions { ... })` for custom RGBA foreground/background colors.
- **Direct module inspection**: `qr.version`, `qr.size`, `qr.ec`, `qr.mask`, `qr.mode`, and
  `qr.at(x, y)`.

## High-Performance & Zero-Copy API

For batch generation, streaming servers, and tight frame loops, `valk-qrcode` provides a second
safe API tier that eliminates per-call scratch allocations while enforcing the same checked
arithmetic and dimension limits:

- **Reusable `Encoder` workspace**:
  - `let enc = qrcode.Encoder.new()` reuses internal codeword, GF(256) Reed-Solomon, function-pattern,
    and DP segmentation scratch buffers across `enc.encode`, `enc.encode_bytes`, `enc.encode_version`,
    `enc.encode_with_options`, `enc.encode_optimal`, and `enc.encode_segments`.
  - `enc.encode_reuse(data, options)` and `enc.encode_segments_reuse(segments, options)` also reuse
    the internal module buffer for **zero heap allocations after warmup** (valid until the next
    `*_reuse` call on the same `Encoder`). Call `enc.reset()` to release grown buffers.
- **Zero-copy module grid views**:
  - `qr.modules()` returns a read-only `&[u8]` slice of length `size * size` (`0` light, `1` dark).
  - `qr.row(y)` returns a read-only `&[u8]` slice for row `y` (or empty if out of bounds).
- **Buffer-reusing & streaming renderers** (all return bytes written and throw `RenderError` on
  overflow, limit exceeded, invalid channels, small buffer, or I/O error):
  - `io.Writer` streaming (with direct zero-copy `ByteBuffer` fast-path):
    `qr.to_svg_into(writer, opts)`, `qr.to_png_into(writer, opts)`,
    `qr.to_terminal_into(writer, opts)`, `qr.to_ascii_into(writer, qz, dark, light)`
    (plus `write_*` / `write_*_into` aliases).
  - Zero-allocation pixel framebuffers: `qr.checked_image_size(scale, qz)`,
    `qr.pixel_buffer_size(scale, qz, channels)`, `qr.to_rgba_in(out, scale, qz, dark, light)`,
    `qr.to_pixels_in(out, scale, qz, channels)`, `qr.to_pixels_with_in(out, opts)`.

```rust
use qrcode

fn render_batch(urls: Array[String]) {
    let enc = qrcode.Encoder.new()
    let svg_buf = ByteBuffer.new(4096)

    each urls as url {
        let qr = enc.encode_reuse(url, qrcode.EncodeOptions {
            ec: qrcode.ErrorCorrection.medium,
            boost_ecc: true,
            optimize_segments: true
        }) ! continue

        svg_buf.clear()
        qr.write_svg(svg_buf) ! continue
        // Use svg_buf without reallocating per QR code
    }
}
```

## Safety & Errors

All renderers perform overflow-checked arithmetic and enforce safe DoS limits
(`MAX_IMAGE_DIMENSION`, `MAX_PIXEL_BUFFER_BYTES`, `MAX_TEXT_RENDER_DIM`, `MAX_SVG_DIMENSION`),
and encoders reject oversized inputs in O(1) before scanning.

- `qrcode.Error`: `data_too_long(String)`, `invalid_version(String)`, `invalid_mask(String)`
- `qrcode.SegmentError`: `invalid_numeric(String)`, `invalid_alphanumeric(String)`, `invalid_kanji(String)`, `invalid_eci(String)`
- `qrcode.RenderError`: `dimensions_too_large(String)`, `invalid_channels(String)`,
  `buffer_too_small(String)`, `io_error(String)`

## Development

`make lint` checks the sources (`--deny-warnings`), `make test` runs the test suite, `make example`
runs the example, and `make docs` regenerates [docs/api.md](docs/api.md) and
[docs/api-full.md](docs/api-full.md).

## License

[MIT](LICENSE).
