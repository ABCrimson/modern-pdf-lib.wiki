<div align="center">

# modern-pdf-lib

### The PDF engine for modern JavaScript

**v0.40.2** · [npm](https://www.npmjs.com/package/modern-pdf-lib) · [API Docs](https://abcrimson.github.io/modern-pdf-lib/api/) · [GitHub](https://github.com/ABCrimson/modern-pdf-lib) · [Changelog](https://github.com/ABCrimson/modern-pdf-lib/blob/master/CHANGELOG.md)

</div>

---

## Quick Navigation

| | Guide | Description |
|:---:|---|---|
| **1** | [[Getting Started]] | Installation, first PDF, runtime examples |
| **2** | [[Architecture]] | How the library is structured internally |
| **3** | [[Font Subsetting]] | TrueType glyph-level subsetting engine |
| **4** | [[WASM Acceleration]] | Optional WASM modules and fallback strategy |
| **5** | [[Text Shaping]] | Complex script support (Arabic, Devanagari, etc.) |
| **6** | [[Security]] | Encryption, digital signatures, redaction |
| **7** | [[Forms]] | AcroForm fields, filling, flattening |
| **8** | [[Accessibility]] | PDF/UA, structure trees, compliance checking |
| **9** | [[PDF-A Compliance]] | Archival-grade PDF generation |
| **10** | [[Merge and Split]] | Combining and splitting PDF documents |
| **11** | [[Annotations]] | 18 annotation types with appearance generation |
| **12** | [[Advanced Features]] | Layers, outlines, watermarks, redaction |
| **13** | [[Image Optimization]] | JPEG recompression, deduplication, DPI analysis, CLI |
| **14** | [[Contributing]] | Development setup, testing, architecture overview |

---

## At a Glance

```
modern-pdf-lib v0.40.2
  6,969 tests · 323 suites · 61 Rust WASM tests · 721 root exports
  1 dependency (fflate) · ESM + CJS · TypeScript 7.0 strict
  Node 26.4+ · Deno · Bun · Cloudflare Workers · Browsers
```

### What Sets It Apart

| Capability | modern-pdf-lib | pdf-lib |
|:---|:---:|:---:|
| Text extraction (with positions) | Yes | — |
| Page rendering (PNG / Canvas) | Yes | — |
| AES-256 / RC4 encryption | Yes | — |
| Digital signatures (PKCS#7, timestamps, CRL/OCSP, LTV, MDP) | Yes | — |
| PDF/A compliance (1a–3u + 4/4e/4f) | Yes | — |
| PDF 2.0 (associated files, document parts, soft masks) | Yes | — |
| E-invoicing (Factur-X / ZUGFeRD / XRechnung) | Yes | — |
| Accessibility (PDF/UA-1 & PDF/UA-2) | Yes | — |
| Font subsetting (real glyph-level) | Yes | — |
| Complex script shaping | Yes | — |
| Streaming output (`ReadableStream`) | Yes | — |
| Annotations (18 types) | Yes | — |
| Tables (spanning, pagination, presets) | Yes | — |
| QR codes & barcodes (9 formats) | Yes | — |
| JSX / VDOM component renderer | Yes | — |
| Image optimization + CLI (`npx modern-pdf optimize`) | Yes | — |
| WebP / TIFF / JPEG2000 images | Yes | — |
| Layers (OCG) | Yes | — |
| Merge and split | Yes | Copy only |
| WASM acceleration (6 modules) | Yes | — |
| Active maintenance | Yes | Inactive since 2021 |

---

## What's New Since 0.15

The library has grown from a creation/parsing engine into a full PDF platform. Highlights from the [CHANGELOG](https://github.com/ABCrimson/modern-pdf-lib/blob/master/CHANGELOG.md):

- **Rendering & rasterization (0.29)** — content-stream interpreter, pure-JS rasterizer to PNG at any DPI, Canvas/OffscreenCanvas adapter, thumbnails, visual diff (pixel + SSIM), embedded image/font extraction, OCR overlay hook, and true content-removal redaction.
- **PDF 2.0 core (0.30)** — associated files (`/AF`), per-page output intents, encrypted payloads, soft-mask groups, image masks.
- **Accessibility (0.31)** — high-level tagging helpers, PDF/UA-2 validation, heuristic auto-tagging.
- **Standards (0.32–0.33)** — PDF/A-4/4e/4f, PDF/X-6, PDF/VT, SARIF validation reports, Factur-X / ZUGFeRD / XRechnung e-invoicing.
- **Advanced signatures (0.34)** — PAdES/CAdES attributes, LTV archival, MDP certification, counter-signatures, document timestamps, multi-signature chains.
- **Security & sanitization (0.35)** — threat scanner, sanitizer, redaction verifier, encryption inspector.
- **Text & graphics (0.36–0.37)** — BiDi (UAX #9), Knuth-Plass line breaking, hyphenation, spot/DeviceN colors, gradients, patterns.
- **Imaging (0.38)** — WebP and multi-page TIFF embedding, JPEG2000 (JPXDecode) decoding, format auto-detection.
- **Performance (0.39)** — SharedArrayBuffer/Atomics primitives, memory-budget guard, runtime capability detection.
- **Developer experience (0.40)** — JSX runtime + `renderJsxToPdf` component renderer, JSON Schema → AcroForm generation, Web-standard server adapters (`pdfResponse`).

---

<div align="center">

**[[Getting Started|Get Started →]]**

*Released under the MIT License · 2026*

</div>
