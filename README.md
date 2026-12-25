# valk-qrcode

Generate standards-compliant ISO/IEC 18004 QR codes in pure Valk — SVG, PNG, UTF-8 terminal, raw pixels, and payload builders with zero external dependencies and zero `@unsafe` code.

**[Documentation](https://0xlorenz.github.io/valk-qrcode/) · [Step-by-Step Guide](https://0xlorenz.github.io/valk-qrcode/tutorial.html) · [Examples](https://0xlorenz.github.io/valk-qrcode/gallery.html) · [API Reference](docs/api.md)**

![valk-qrcode output showcase](site/images/qr-showcase.svg)

## Install

Requires Valk 0.12.0 or newer.

```sh
vman install github.com/0xlorenz/valk-qrcode
```

## Quick start

```rust
use qrcode

fn main() {
    let qr = qrcode.encode("https://valk-lang.dev", qrcode.ErrorCorrection.medium) ! panic(E.message)

    // Print directly to the terminal (scannable with a phone camera)
    print(qr.to_terminal(qrcode.TerminalOptions { quiet_zone: 2, invert: true }))

    // Save crisp SVG and 1-bit PNG files with no extra dependencies
    qr.write_svg_file("qr.svg", qrcode.SvgOptions {
        module_size: 8,
        quiet_zone: 4,
        dark: "#3b5bdb",
        light: "#f1f5ff",
        shape: qrcode.SvgShape.rounded
    }) ! panic(E.message)

    qr.write_png_file("qr.png", qrcode.PngOptions {
        scale: 8,
        quiet_zone: 4
    }) ! panic(E.message)
}
```

Want a full walkthrough of SVG shapes, custom PNG palettes, payload builders, and terminal rendering? Follow the **[Step-by-Step Guide](https://0xlorenz.github.io/valk-qrcode/tutorial.html)**.

## Highlights

- **Complete ISO/IEC 18004 support** — Versions 1–40, error correction levels `low` / `medium` / `quartile` / `high`, automatic ECC boosting, and Numeric, Alphanumeric, Byte, Kanji, and ECI modes.
- **Optimal mixed-mode encoding** — `encode_optimal()` uses O(n) dynamic programming to split mixed inputs into minimal-bit segments, reducing symbol size on URLs, tokens, and invoices.
- **Crisp SVG & native 1-bit PNG** — Single-`<path>` SVG with `square`, `rounded`, and `dot` shapes plus transparent backgrounds; built-in 1-bit grayscale and indexed custom-RGB/alpha PNG output via `valk.compress`. See the **[Examples Gallery](https://0xlorenz.github.io/valk-qrcode/gallery.html)**.
- **Scannable terminal & raw pixel output** — Half-block UTF-8 (`to_terminal`), ANSI high-contrast contrast mode, plain ASCII, and 1/3/4-channel raw pixel framebuffers (`to_pixels`, `to_rgba`).
- **Built-in payload builders** — Ready-to-scan helpers for `wifi_payload`, `vcard_payload` (RFC 2426), `totp_payload` (`otpauth://`), `url_payload`, `mailto_payload`, `tel_payload`, `sms_payload`, and `geo_payload`.
- **Safe by design** — Zero `@unsafe` code, O(1) oversized-input rejection, and overflow-checked renderer limits (`MAX_IMAGE_DIMENSION`, `MAX_PIXEL_BUFFER_BYTES`, `MAX_SVG_DIMENSION`, `MAX_TEXT_RENDER_DIM`).

<details>
<summary><strong>High-performance &amp; zero-copy APIs</strong></summary>

For batch generation, streaming servers, and tight frame loops, `valk-qrcode` provides reusable workspaces and zero-allocation renderers:

| Task | Ergonomic API | High-Performance / Zero-Copy API |
| :--- | :--- | :--- |
| Encoding | `qrcode.encode(data, ec)`, `qrcode.encode_optimal(data, ec)` | `Encoder.new()`, `enc.encode_reuse(data, opts)`, `enc.encode_segments_reuse(...)` |
| Module inspection | `qr.at(x, y)` | `qr.modules()` (`&[u8]`), `qr.row(y)` (`&[u8]`) |
| SVG & PNG | `qr.to_svg(opts)`, `qr.to_png(scale, qz)`, `qr.write_*_file(...)` | `qr.write_svg(buf, opts)`, `qr.to_svg_into(writer, opts)`, `qr.write_png(buf, opts)`, `qr.to_png_into(writer, opts)` |
| Terminal & ASCII | `qr.to_terminal(opts)`, `qr.to_ascii(...)` | `qr.write_terminal(buf, opts)`, `qr.to_terminal_into(writer, opts)`, `qr.to_ascii_into(writer, ...)` |
| Raw pixels / RGBA | `qr.to_pixels(scale, qz, ch)`, `qr.to_rgba(...)` | `qr.checked_image_size(...)`, `qr.pixel_buffer_size(...)`, `qr.to_pixels_in(out, ...)`, `qr.to_rgba_in(out, ...)` |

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
        // Reuse svg_buf without reallocating per QR code
    }
}
```

</details>

## Run the included example

```sh
make example
```

## Development

```sh
make test         # Run the test suite
make lint         # Lint with --deny-warnings
make example      # Run the included terminal + SVG/PNG example
make docs         # Regenerate docs/api.md and docs/api-full.md
make site-images  # Regenerate docs SVG & PNG QR code assets
make site-serve   # Preview docs locally at http://localhost:8000
```

## License

[MIT](LICENSE).
