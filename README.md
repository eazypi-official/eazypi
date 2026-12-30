# EazyPi — Offline Browser Toolkit

**Official Website:** [https://eazypi.online/](https://eazypi.online/)  
**Support:** `hello@eazypi.online`

EazyPi (`eazypi.online`) is a collection of **39 free, client-side browser utilities** for PDFs, images, text formatting, and developer workflows. All file processing happens locally inside your browser—selected files are not uploaded to a processing server.

> **Note:** This project is **EazyPi (eazypi.online)**, a browser-based utility toolkit. It is unrelated to the Ruby gem of the same name (`eazypi` on RubyGems).

---

## Core Tool Categories

- **Image Tools** — [Browse Image Tools](https://eazypi.online/image/)  
  [Image Compressor](https://eazypi.online/image-compressor/), [Background Remover](https://eazypi.online/background-remover/), [Image Metadata Remover](https://eazypi.online/image-metadata-remover/), [JPG to WebP](https://eazypi.online/jpg-to-webp/), [WebP to PNG](https://eazypi.online/webp-to-png/), [Image to PDF](https://eazypi.online/image-to-pdf/)
- **PDF Tools** — [Browse PDF Tools](https://eazypi.online/pdf/)  
  [PDF Compressor](https://eazypi.online/pdf-compressor/), [PDF Merger](https://eazypi.online/pdf-merger/), [PDF to Images](https://eazypi.online/pdf-to-images/), [HTML to PDF](https://eazypi.online/html-to-pdf/)
- **Text & Developer Tools** — [Browse Text & Dev Tools](https://eazypi.online/text-and-dev/)  
  [JSON Formatter](https://eazypi.online/json-formatter/), [CSV to JSON](https://eazypi.online/csv-to-json/), [Unix Timestamp Converter](https://eazypi.online/timestamp-converter/), [URL Encoder/Decoder](https://eazypi.online/url-codec/), [UUID Generator](https://eazypi.online/uuid-generator/)
- **Privacy & Security Tools** — [Browse Privacy & Security Tools](https://eazypi.online/privacy-and-security/)  
  [Password Generator](https://eazypi.online/password-generator/), [QR Generator](https://eazypi.online/qr-generator/)
- **Full Directory:** [All 39 Tools](https://eazypi.online/all-tools/)

---

## Guides & Technical References

- [Compress a PDF Under 1 MB Locally](https://eazypi.online/compress-pdf-under-1mb/)
- [Compress an Image to 50 KB](https://eazypi.online/compress-image-to-50kb/)
- [Convert HTML Code to PDF Without Uploading](https://eazypi.online/convert-html-code-to-pdf-without-upload/)
- [Preserve Leading Zeros in CSV to JSON](https://eazypi.online/csv-to-json-preserve-leading-zeros/)
- [Convert Unix Nanosecond Timestamps to Date](https://eazypi.online/unix-timestamp-nanoseconds-to-date/)
- [Remove GPS Location From Photos](https://eazypi.online/remove-gps-location-from-photo/)
- [All Guides](https://eazypi.online/guides/)

---

## Verify Zero-Upload Processing Yourself

You can confirm local processing on any tool in under 30 seconds:

1. Open any tool on [eazypi.online](https://eazypi.online/).
2. Open browser DevTools (`F12` or `Ctrl+Shift+I`) and switch to the **Network** tab.
3. Clear existing requests, then select and process a test file.
4. Check the Network log: your file data is **not sent** (`0 KB` upload payload to any processing server). Some heavy tools (like the Background Remover) lazily fetch static client-side model assets (e.g., `u2netp.onnx`) once and process your image locally.

Full methodology: [https://eazypi.online/security/](https://eazypi.online/security/)

---

## Related Links

- **npm package:** `eazypi-browser-utils`
- **Privacy Policy:** [https://eazypi.online/privacy/](https://eazypi.online/privacy/)
- **Terms:** [https://eazypi.online/terms/](https://eazypi.online/terms/)
- **Contact:** `hello@eazypi.online`
