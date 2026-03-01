# Architecture

**modern-pdf-lib v0.15.1** — a runtime-universal PDF engine for Node.js, Deno, Bun, Cloudflare Workers, and browsers.

---

## Table of Contents

- [Project Structure](#project-structure)
- [Core Data Model](#core-data-model)
- [Document Lifecycle](#document-lifecycle)
- [Parser Pipeline](#parser-pipeline)
- [WASM Architecture](#wasm-architecture)
- [Build System](#build-system)

---

## Project Structure

```
src/
├── index.ts                   Public barrel — all exported symbols
│
├── core/                      PDF document model, objects, writer, pages
│   ├── pdfObjects.ts          PdfObjectRegistry + all 9 PDF object types
│   ├── pdfDocument.ts         PdfDocument — the primary user-facing API
│   ├── pdfPage.ts             PdfPage — drawing API, page boxes, defaults
│   ├── pdfCatalog.ts          Page tree builder, catalog, /Info dictionary
│   ├── pdfWriter.ts           Binary serializer → Uint8Array (PDF 1.7)
│   ├── pdfStream.ts           Stream writer with compression hooks
│   ├── pdfEmbed.ts            Form XObjects — embed page as reusable graphic
│   ├── documentMerge.ts       mergePdfs, splitPdf, copyPages
│   ├── embeddedFiles.ts       File attachments and name trees
│   ├── watermark.ts           Watermark overlay helpers
│   ├── redaction.ts           Mark-for-redaction + apply pass
│   ├── incrementalWriter.ts   Incremental update (append-only saves)
│   ├── linearization.ts       PDF linearization (fast web view)
│   ├── layout.ts              Text layout helpers (multiline, combed, size)
│   ├── enums.ts               LineCapStyle, LineJoinStyle, TextAlignment, …
│   └── operators/             60+ PDF content-stream operator functions
│       ├── index.ts           Barrel + PDFOperator class
│       ├── graphics.ts        Path, transform, clip operators
│       ├── text.ts            Text begin/end/show operators
│       ├── image.ts           Image placement operators
│       ├── color.ts           Fill/stroke color operators
│       └── state.ts           Graphics state push/pop, line width, etc.
│
├── parser/                    PDF loading, text extraction, content streams
│   ├── index.ts               Public barrel (loadPdf, extractText, …)
│   ├── documentParser.ts      Top-level loadPdf orchestrator
│   ├── lexer.ts               Byte-level tokenizer (no string conversion)
│   ├── objectParser.ts        Recursive-descent token → PdfObject parser
│   ├── xrefParser.ts          Traditional xref tables + xref streams (PDF 1.5)
│   ├── contentStreamParser.ts Content stream → operator/operand pairs
│   ├── textExtractor.ts       Text extraction with glyph position tracking
│   ├── streamDecode.ts        FlateDecode / LZW / ASCII85 / ASCIIHex / DCT
│   ├── ccittDecode.ts         CCITT Group 3/4 fax decompression
│   └── jbig2Decode.ts         JBIG2 monochrome image decompression
│
├── form/                      AcroForm fields (7 types) + appearances
│   ├── index.ts               Barrel
│   ├── pdfForm.ts             PdfForm — field tree, fill, flatten
│   ├── pdfField.ts            PdfField base class + FieldFlags bitmask
│   ├── fieldAppearance.ts     AppearanceProviderFor<T> type + renderers
│   └── fields/
│       ├── textField.ts       PdfTextField
│       ├── checkboxField.ts   PdfCheckboxField
│       ├── radioGroup.ts      PdfRadioGroup
│       ├── dropdownField.ts   PdfDropdownField
│       ├── listboxField.ts    PdfListboxField
│       ├── buttonField.ts     PdfButtonField (push button)
│       └── signatureField.ts  PdfSignatureField
│
├── annotation/                18 annotation types + appearance generators
│   ├── index.ts               Barrel
│   ├── pdfAnnotation.ts       PdfAnnotation base class + AnnotationType union
│   ├── appearanceGenerator.ts Appearance stream builders for each type
│   └── types/
│       ├── textAnnotation.ts      Sticky note
│       ├── linkAnnotation.ts      Hyperlink / action
│       ├── freeTextAnnotation.ts  Callout / typewriter
│       ├── markupAnnotations.ts   Highlight, Underline, Squiggly, StrikeOut
│       ├── shapeAnnotations.ts    Line, Square, Circle, Polygon, PolyLine
│       ├── stampAnnotation.ts     Rubber stamp
│       ├── inkAnnotation.ts       Freehand ink
│       └── redactAnnotation.ts    Redaction annotation (pre-apply)
│
├── accessibility/             Structure tree, marked content, PDF/UA
│   ├── index.ts               Barrel
│   ├── structureTree.ts       PdfStructureTree + PdfStructureElement
│   ├── markedContent.ts       MCID tracking, BDC/EMC operators
│   └── accessibilityChecker.ts  checkAccessibility → AccessibilityIssue[]
│
├── compliance/                PDF/A validation and enforcement
│   ├── index.ts               Barrel
│   └── pdfA.ts                validatePdfA, enforcePdfA (PDF/A-1b, 2b, 3b)
│
├── signature/                 PKCS#7 signatures, timestamps, verification
│   ├── index.ts               Barrel
│   ├── pkcs7.ts               DER-encoded PKCS#7 / CMS SignedData builder
│   ├── signatureHandler.ts    signPdf, getSignatures
│   ├── signatureVerifier.ts   verifySignatures → SignatureVerificationResult
│   ├── timestamp.ts           RFC 3161 timestamp token embedding
│   └── byteRange.ts           /ByteRange calculation for signature fields
│
├── crypto/                    AES-256, RC4, MD5, SHA-256/384/512
│   ├── index.ts               Barrel
│   ├── encryptionHandler.ts   Standard security handler (V1–V5, R2–R6)
│   ├── aes.ts                 AES-CBC pure-JS (128 / 256 bit)
│   ├── rc4.ts                 RC4 stream cipher (40 / 128 bit)
│   ├── md5.ts                 MD5 digest
│   ├── sha256.ts              SHA-256 / SHA-384 / SHA-512 digests
│   ├── keyDerivation.ts       File key derivation, O/U password values
│   └── permissions.ts         PdfPermissionFlags encoding / decoding
│
├── compression/               Deflate (fflate + optional WASM)
│   ├── deflate.ts             Unified interface — auto-selects best engine
│   ├── fflateAdapter.ts       fflate wrapper (pure-JS, levels 1–9)
│   └── libdeflateWasm.ts      libdeflate WASM wrapper (levels 1–12)
│
├── assets/
│   ├── font/
│   │   ├── fontMetrics.ts     Parse cmap, hmtx, head, hhea, OS/2 tables
│   │   ├── fontEmbed.ts       TTF/OTF → Type0 CIDFont embedding pipeline
│   │   ├── fontSubset.ts      Glyph subset + ToUnicode CMap builder
│   │   ├── textShaper.ts      Kerning / ligature shaping (JS + WASM)
│   │   ├── cffEmbed.ts        CFF (OTF) table extraction
│   │   ├── otfDetect.ts       isOpenTypeCFF / isTrueType detection
│   │   └── standardFonts.ts   Standard 14 font metrics + AFM data
│   ├── image/
│   │   ├── jpegEmbed.ts       JPEG embedding (raw bytes passthrough)
│   │   ├── pngEmbed.ts        PNG decode → raw pixel data embedding
│   │   ├── imageOptimize.ts   Pre-save image optimization hooks
│   │   ├── imageExtract.ts    Extract image XObjects from parsed PDFs
│   │   ├── batchOptimize.ts   optimizeAllImages() — batch recompression
│   │   ├── deduplicateImages.ts  FNV-1a hash deduplication
│   │   ├── grayscaleDetect.ts    RGB→gray detection + conversion
│   │   └── dpiAnalyze.ts      DPI computation + downscale targets
│   └── svg/
│       ├── index.ts
│       ├── svgParser.ts       SVG element + attribute parsing
│       └── svgToPdf.ts        SVG path / shape → PDF content stream
│
├── layers/                    Optional content groups (OCG)
│   ├── index.ts
│   └── optionalContent.ts     PdfLayer, PdfLayerManager, BDC/EMC helpers
│
├── outline/                   Bookmarks / document outline
│   ├── index.ts
│   └── pdfOutline.ts          PdfOutlineTree, PdfOutlineItem, destinations
│
├── metadata/                  XMP metadata and viewer preferences
│   ├── index.ts
│   ├── xmpMetadata.ts         buildXmpMetadata, parseXmpMetadata, createXmpStream
│   ├── viewerPreferences.ts   ViewerPreferences type + dict builder
│   └── pdfViewerPreferences.ts  PdfViewerPreferences — 14 getter/setter pairs
│
├── cli/                       CLI tools
│   ├── index.ts               CLI router (npx modern-pdf)
│   └── optimize.ts            Image optimization command
│
├── wasm/                      Rust crate sources (6 modules)
│   └── loader.ts              Universal WASM loader — all runtimes
│
├── runtime/                   Runtime detection and adapters
│   ├── detect.ts
│   ├── adapter.ts
│   ├── browser.ts
│   ├── node.ts
│   ├── deno.ts
│   ├── worker.ts              Cloudflare Workers / workerd
│   └── bun.ts (implicit)
│
├── types/                     Shared TypeScript type definitions
│   ├── pdf.ts
│   └── geometry.ts
│
├── utils/                     Internal utilities
│   ├── pdfValueHelpers.ts     asPDFName, asPDFNumber, asNumber
│   ├── binary.ts              Byte-level helpers
│   ├── base64.ts              Base64 encode/decode (no Buffer)
│   ├── validation.ts          Input validation helpers
│   └── objectPool.ts          Object pooling for hot-path allocations
│
└── errors.ts                  13 typed error classes
```

---

## Core Data Model

Every value in a PDF document maps to one of nine types. This library represents each as a class with a `serialize(writer: ByteWriter)` method.

### PDF Object Types

| Class | PDF Syntax | Notes |
|---|---|---|
| `PdfNull` | `null` | Singleton — `PdfNull.instance` |
| `PdfBool` | `true` / `false` | Singleton pair — `PdfBool.TRUE` / `PdfBool.FALSE` |
| `PdfNumber` | `42`, `3.14` | Trailing zeros stripped; `-0` normalized to `0` |
| `PdfString` | `(text)` or `<hex>` | `.literal()` and `.hex()` static constructors |
| `PdfName` | `/Type` | Interned — `PdfName.of('/Type')` returns cached instance |
| `PdfArray` | `[1 2 3]` | `items: PdfObject[]` — mutable via `.push()` |
| `PdfDict` | `<< /Key val >>` | `Map<string, PdfObject>` internally; `.get()` / `.set()` |
| `PdfStream` | `<< … >>\nstream\n…\nendstream` | Extends `PdfDict` with a `Uint8Array` body |
| `PdfRef` | `5 0 R` | Indirect reference — `objectNumber` + `generationNumber` |

The `PdfObject` union type covers all nine:

```typescript
type PdfObject =
  | PdfNull | PdfBool | PdfNumber | PdfString
  | PdfName | PdfArray | PdfDict | PdfStream | PdfRef;
```

### PdfObjectRegistry

`PdfObjectRegistry` is the single source of truth for all allocated objects. It acts as an append-only store that maps monotonically increasing object numbers to their `PdfObject` values.

```typescript
class PdfObjectRegistry {
  // Allocate a new indirect object number and register the object.
  register(object: PdfObject): PdfRef

  // Reserve a ref number now; fill in the object later.
  allocate(): PdfRef
  assign(ref: PdfRef, object: PdfObject): void

  // Two-phase registration for circular dependencies (e.g. catalog ↔ page tree).
  registerWithRef(ref: PdfRef, object: PdfObject): void

  // Resolve a reference to its underlying object.
  resolve(ref: PdfRef): PdfObject | undefined

  // Iterate all entries in insertion order (used by PdfWriter).
  entries(): Iterable<RegistryEntry>
  get size(): number
}
```

The registry never deletes entries — every object allocated during a document's lifetime is retained until the document is serialized. This makes forward-reference patterns safe: allocate a ref, pass it to other objects that reference it, then assign the completed object afterward.

### PdfName Interning

`PdfName` instances are cached by value in a static `Map`. Since PDF documents reuse the same name tokens thousands of times (e.g. `/Type`, `/Page`, `/Font`), interning eliminates redundant allocations in hot paths.

```typescript
// All calls with the same string return the exact same object reference.
const a = PdfName.of('/Type');
const b = PdfName.of('/Type');
console.log(a === b); // true
```

---

## Document Lifecycle

```
┌─────────────┐     ┌─────────────────┐     ┌──────────────────┐
│  createPdf()│────▶│  PdfDocument    │────▶│  PdfObjectRegistry│
│  loadPdf()  │     │                 │     │  (all objects)    │
└─────────────┘     └────────┬────────┘     └──────────────────┘
                             │
             ┌───────────────┼───────────────┐
             ▼               ▼               ▼
       addPage()         embedFont()     embedPng()
             │               │               │
             ▼               ▼               ▼
         PdfPage        EmbeddedFont    ImageRef
       (draw API)       (Type0 CIDFont)  (XObject)
             │
             ▼
      drawText() / drawImage() / drawLine() / drawSvgPath() / …
             │
             ▼
      doc.save(options?)
             │
    ┌────────▼──────────────────────────────────┐
    │  PdfWriter.write()                         │
    │  1. %PDF-1.7 header + binary comment       │
    │  2. Indirect object bodies (one per entry) │
    │     └─ optional FlateDecode on streams     │
    │  3. Cross-reference table (or xref stream) │
    │  4. Trailer dictionary (/Root, /Info, …)   │
    │  5. startxref offset + %%EOF               │
    └────────────────────────────────────────────┘
             │
             ▼
        Uint8Array  ──▶  write to disk / upload / respond
```

### Key steps in detail

**1. Create or load**

```typescript
// New blank document
const doc = createPdf();

// Load existing bytes
const doc = await loadPdf(bytes, { password: 'secret' });
```

**2. Add pages and draw**

```typescript
const page = doc.addPage([595, 842]); // A4 in points
const font  = await doc.embedFont(fontBytes);

page.drawText('Hello, world!', { x: 50, y: 780, size: 24, font });
page.drawRectangle({ x: 50, y: 100, width: 200, height: 50, color: rgb(1, 0, 0) });
page.drawImage(imageRef, { x: 50, y: 400, width: 300, height: 200 });
```

Each `draw*` call appends PDF content-stream operators to an internal buffer on the page. Nothing is serialized yet.

**3. Serialize**

```typescript
const bytes = await doc.save({
  compress: true,
  compressionLevel: 6,
  useWasm: true,             // opt in to WASM-accelerated deflate
  objectStreamThreshold: 100 // pack small objects into object streams (PDF 1.5)
});
```

`doc.save()` invokes `buildDocumentStructure()` (which assembles the page tree and catalog), then hands the registry and structure to `PdfWriter`, which walks all entries in insertion order and emits the binary PDF.

---

## Parser Pipeline

`loadPdf(bytes, options?)` orchestrates parsing in a fixed sequence of stages.

```
Raw Uint8Array
      │
      ▼
  PdfLexer                          ← parser/lexer.ts
  (byte-level tokenizer)
  Produces: Token[]
  Token types: Number, LiteralString, HexString, Name,
               Boolean, Null, ArrayStart/End, DictStart/End,
               StreamKeyword, ObjKeyword, XrefKeyword, Ref, …
      │
      ▼
  PdfObjectParser                   ← parser/objectParser.ts
  (recursive-descent)
  Converts tokens → PdfObject instances
  Handles: dicts, arrays, streams, indirect obj definitions
      │
      ▼
  XrefParser                        ← parser/xrefParser.ts
  Reads the startxref pointer, then:
    ├─ Traditional xref table (PDF 1.0+): "N G obj" offset rows
    └─ Cross-reference stream (PDF 1.5+): compressed object index
  Follows /Prev chains for incremental update files.
  Falls back to full-file scan on corrupt xref.
  Produces: XrefEntry[] (objectNumber → byte offset or container info)
      │
      ▼
  Decryption (if /Encrypt present)  ← crypto/encryptionHandler.ts
  EncryptionHandler.decryptObject() called for every non-exempt object:
    V=1 R=2  → 40-bit RC4
    V=2 R=3  → 128-bit RC4
    V=4 R=4  → 128-bit AES-CBC
    V=5 R=6  → 256-bit AES-CBC (ISO 32000-2)
      │
      ▼
  Stream decoding                   ← parser/streamDecode.ts
  Applies filter chains in order:
    /FlateDecode  → compression/deflate.ts (fflate or WASM)
    /LZWDecode    → built-in LZW
    /ASCII85Decode
    /ASCIIHexDecode
    /DCTDecode    → JPEG passthrough
    /CCITTFaxDecode → parser/ccittDecode.ts
    /JBIG2Decode  → parser/jbig2Decode.ts
      │
      ▼
  PdfDocument (populated)           ← core/pdfDocument.ts
  Registry is fully hydrated.
  doc.getPages(), doc.getForm(), doc.getOutline(), … are all available.
```

### Error recovery

The xref parser implements three-tier recovery:

1. Parse the xref table / stream at the `startxref` offset.
2. If that fails, scan the trailer for a `/Prev` pointer and try the previous revision.
3. As a last resort, scan the entire file for `N G obj` patterns to rebuild the xref from scratch.

### Text extraction

```typescript
const items = extractText(page, { sortByPosition: true });
// TextItem: { text, x, y, width, height, fontSize, fontName }
```

`extractText` runs the content stream through `parseContentStream`, tracks the current text matrix (Tm/Td/Tj/TJ operators), and maps glyph codes to Unicode via the embedded `/ToUnicode` CMap or (as fallback) the font's `cmap` table.

---

## WASM Architecture

All six WASM modules are **strictly optional**. Every code path has a pure-JavaScript fallback that is selected automatically when the WASM module has not been loaded. WASM is never imported at the top level — it is always lazy-loaded on first use.

### The six modules

| Module name | Rust crate | Replaces | Speedup |
|---|---|---|---|
| `libdeflate` | `src/wasm/deflate/` | fflate (JS deflate) | 3–5x compression throughput |
| `png` | `src/wasm/png/` | pure-JS PNG decode | 2–4x on large images |
| `ttf` | `src/wasm/ttf/` | JS font metric extraction | 2–3x on font parse |
| `shaping` | `src/wasm/shaping/` | JS kerning/ligature engine | varies |
| `jbig2` | `src/wasm/jbig2/` | JBIG2 bilevel image decoding | ~3x (29 KB binary) |
| `jpeg` | `src/wasm/jpeg/` | JPEG encode/decode for image optimization | ~4x |

### Fallback chain (deflate example)

```
compress(data, { level: 6 })
    │
    ├─ isWasmDeflateAvailable()?
    │     YES → libdeflateWasm.deflateSync(data, level)  ← WASM path
    │     NO  →
    │           ├─ fflate.deflateSync(data, level)       ← JS fallback (always bundled)
    │           └─ CompressionStream API                 ← browser last resort
```

### Loading strategy

`loadWasmModule(name)` in `wasm/loader.ts` selects a loading strategy based on the detected runtime:

```typescript
switch (detectRuntime()) {
  case 'node':    // fs/promises (local path) or fetch (URL)
  case 'browser': // fetch()
  case 'deno':    // fetch() — file:// or https://
  case 'bun':     // fetch()
  case 'workerd': // MUST be pre-provided — no filesystem
}
```

Results are cached in a `Map<string, Uint8Array>` for the lifetime of the process. A module is never fetched twice.

### Cloudflare Workers

Workers have no filesystem access. Provide WASM bytes at startup using bundler imports:

```typescript
import deflateWasm from './modern_pdf_deflate_bg.wasm';
import { configureWasmLoader } from 'modern-pdf-lib';

configureWasmLoader({
  moduleBytes: {
    libdeflate: new Uint8Array(deflateWasm),
  },
});
```

Alternatively, use `provideWasmBytes('libdeflate', bytes)` for imperative control.

### WASM module resolution order

```
loadWasmModule('libdeflate')
    │
    ├─ 1. Check in-memory cache (Map)
    ├─ 2. Check configureWasmLoader({ moduleBytes })
    ├─ 3. Check configureWasmLoader({ modulePaths['libdeflate'] })
    ├─ 4. Check configureWasmLoader({ basePath }) + default filename
    └─ 5. Resolve relative to package (runtime-specific default path)
```

---

## Build System

### Bundler: tsdown

The project uses [tsdown](https://github.com/sxzz/tsdown) — an esbuild-based bundler designed for TypeScript library authoring.

```typescript
// tsdown.config.ts
export default defineConfig({
  entry: ['src/index.ts', 'src/cli/index.ts'],
  format: ['esm', 'cjs'],      // dual-format output
  dts: true,                   // generate .d.mts + .d.cts
  clean: true,
  target: 'esnext',
  splitting: true,             // code splitting for shared chunks
  treeshake: true,
  sourcemap: true,
  deps: {
    // Node built-ins are never bundled
    neverBundle: ['node:fs/promises', 'node:path', 'node:worker_threads'],
  },
  esbuildOptions: {
    platform: 'neutral',       // no Node/browser assumptions baked in
  },
});
```

### Dual package output

The `package.json` `exports` map delivers the correct format for each consumer:

```json
{
  "exports": {
    ".": {
      "types":   "./dist/index.d.mts",
      "import":  "./dist/index.mjs",
      "require": {
        "types":   "./dist/index.d.cts",
        "default": "./dist/index.cjs"
      }
    },
    "./wasm/*": "./dist/wasm/*"
  }
}
```

ESM consumers (`import`) get `.mjs` with full static analysis and tree-shaking. CJS consumers (`require`) get `.cjs`. Declaration files are generated in both `.d.mts` (ESM) and `.d.cts` (CJS) variants to avoid the [dual-package hazard](https://nodejs.org/api/packages.html#dual-package-hazard).

### TypeScript configuration

| Setting | Value | Rationale |
|---|---|---|
| `typescript` | `6.0.0-dev` | Strict mode; `exactOptionalPropertyTypes` |
| `target` | `esnext` | `Uint8Array.prototype.toHex`, `Array.prototype.at` |
| `module` | `NodeNext` | Native ESM resolution with `.js` extensions |
| `moduleResolution` | `bundler` | tsdown resolves imports |
| `strict` | `true` | Full strict null checks, no implicit any |
| `noUncheckedIndexedAccess` | `true` | Array/map access returns `T \| undefined` |

### WASM build

```
scripts/build-wasm.sh
    │
    └─ wasm-pack build --target web --release  (for each of 6 crates)
         ├─ src/wasm/deflate/  → dist/wasm/modern_pdf_deflate_bg.wasm
         ├─ src/wasm/png/      → dist/wasm/modern_pdf_png_bg.wasm
         ├─ src/wasm/ttf/      → dist/wasm/modern_pdf_ttf_bg.wasm
         ├─ src/wasm/shaping/  → dist/wasm/modern_pdf_shaping_bg.wasm
         ├─ src/wasm/jbig2/    → dist/wasm/modern_pdf_jbig2_bg.wasm
         └─ src/wasm/jpeg/     → dist/wasm/modern_pdf_jpeg_bg.wasm
```

WASM files are shipped separately from the JS bundle (`"./wasm/*"` export). This ensures the 0 WASM overhead for consumers who never call `configureWasmLoader`.

### Test infrastructure

```
vitest 4.1           Unit + integration tests  (2,243 tests, 103 suites)
playwright 1.59      End-to-end browser tests  (tests/e2e/)
miniflare 4          Cloudflare Workers tests  (tests/integration/workers/)
```

---

## Error Handling

The library exports 13 typed error classes from `src/errors.ts`, all extending `Error` with a stable `.name` property for programmatic discrimination:

| Error class | Thrown when |
|---|---|
| `EncryptedPdfError` | Loading an encrypted PDF without a password |
| `FontNotEmbeddedError` | Drawing text with no font embedded |
| `ForeignPageError` | Adding a page from a different document without copying |
| `RemovePageFromEmptyDocumentError` | Removing from a zero-page document |
| `NoSuchFieldError` | Looking up a field name that does not exist |
| `UnexpectedFieldTypeError` | Calling `getTextField()` on a checkbox, etc. |
| `MissingOnValueCheckError` | Checking a checkbox with no `/AP /N` appearance |
| `FieldAlreadyExistsError` | Creating a field whose name is already in use |
| `InvalidFieldNamePartError` | Empty or illegal segment in a dotted field name |
| `FieldExistsAsNonTerminalError` | Name clash with an intermediate field node |
| `RichTextFieldReadError` | Reading `/RV` rich-text (not yet supported) |
| `CombedTextLayoutError` | Text exceeds the combed field's `maxLength` |
| `ParseError` | Unrecoverable syntax error during PDF parsing |

All constructors accept an optional `ErrorOptions` parameter (`{ cause }`) for ES2022 error chaining.
