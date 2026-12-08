# Qraft — QR & barcode studio

A small, sharp tool for making QR codes and 1D barcodes. Everything runs in the browser: the code is generated locally, nothing is uploaded and there is no server.

Live demo: https://qraft-studio.pages.dev

## What it does

- **QR codes** from any text or URL, with a Wi-Fi and plain-text preset.
- Error correction level (L / M / Q / H), quiet zone size (0–6 modules), foreground and background colour.
- Live readout of the QR version, module grid, encoding mode and payload size.
- **Barcodes** in Code 128, Code 39, EAN-13, UPC-A, ITF-14 and MSI, with bar width, height, caption and colours.
- Export PNG (rendered on a canvas at the chosen size) or SVG (crisp vector), and copy the payload to the clipboard.
- Bad input is reported instead of drawn: an EAN-13 with the wrong digit count tells you what is wrong.

## Run it locally

No build step, no dependencies to install:

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

Opening `index.html` directly from disk also works.

## Structure

```
index.html          markup, styles and the app logic
vendor/qrcode.js    QR encoder (qrcode-generator by Kazuhiko Arase, MIT)
vendor/JsBarcode.all.min.js   barcode encoder (JsBarcode, MIT)
```

Both encoders are vendored on purpose so the page works offline and does not depend on a CDN.

## Notes

- QR images are drawn from the encoder's module matrix, so PNG exports stay crisp at any size.
- SVG exports are one path plus a background rect, which keeps them small and easy to recolour.

Built by [BOYKA](https://boyka-dev.pages.dev).
