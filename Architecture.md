# Architecture

**modern-pdf-lib v0.40.2** — a runtime-universal PDF engine for Node.js, Deno, Bun, Cloudflare Workers, and browsers.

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
├── index.ts                   Public barrel — 721 exported symbols
├── browser.ts / create.ts / parse.ts / forms.ts   Subpath entry points
│
├── core/                      PDF document model, objects, writer, pages
│   ├── pdfObjects.ts          PdfObjectRegistry + all 9 PDF object types
│   ├── pdfDocument.ts         PdfDocument — the primary user-facing API
│   ├── pdfDocumentBuilder.ts  Fluent builder API
│   ├── pdfPage.ts             PdfPage — drawing API, page boxes, defaults
│   ├── pdfCatalog.ts          Page tree builder, catalog, /Info dictionary
│   ├── pdfWriter.ts           Binary serializer → Uint8Array
│   ├── pdfStream.ts           Stream writer with compression hooks
│   ├── documentMerge.ts       mergePdfs, splitPdf, copyPages
│   ├── incrementalWriter.ts   Incremental update (append-only saves)
│   ├── linearization.ts       PDF linearization (fast web view)
│   ├── patterns.ts / meshShading.ts / shadingFunction.ts   Gradients & patterns
│   ├── softMask.ts / imageMask.ts   PDF 2.0 soft masks, stencil/color-key masks
│   ├── documentParts.ts / pieceInfo.ts / requirements.ts   PDF 2.0 structures
│   ├── watermark.ts / redaction.ts / embeddedFiles.ts / pageLabels.ts …
│   └── operators/             60+ PDF content-stream operator functions
│
├── parser/                    PDF loading, text extraction, content streams
│   ├── documentParser.ts      Top-level loadPdf orchestrator
│   ├── lexer.ts               Byte-level tokenizer (no string conversion)
│   ├── objectParser.ts        Recursive-descent token → PdfObject parser
│   ├── xrefParser.ts          Traditional xref tables + xref streams
│   ├── streamingParser.ts     Incremental/streaming parse for huge files
│   ├── contentStreamParser.ts Content stream → operator/operand pairs
│   ├── textExtractor.ts       Text extraction with glyph position tracking
│   ├── textSearch.ts / textReconstruct.ts / tableExtract.ts
│   ├── streamDecode.ts        FlateDecode / LZW / ASCII85 / ASCIIHex / DCT
│   ├── ccittDecode.ts / jbig2Decode.ts
│   └── jpeg2000*.ts           Full JPXDecode (JP2 + J2K) decoder
│
├── render/                    Rendering & rasterization (0.29+)
│   ├── interpreter.ts         Content stream → display list state machine
│   ├── rasterizer.ts          Pure-JS scanline renderer → RGBA → PNG
│   ├── canvas.ts              Canvas / OffscreenCanvas adapter
│   ├── thumbnail.ts / tiles.ts / diff.ts (SSIM visual diff)
│   ├── imageExtract.ts / fontExtract.ts
│   ├── ocr.ts                 Pluggable OCR engine + searchable overlay
│   └── redactContent.ts       True content-removal redaction
│
├── form/                      AcroForm fields (7 types) + appearances
│   ├── pdfForm.ts / pdfField.ts / fieldAppearance.ts / fields/
│   ├── jsEvaluator.ts / scriptSandbox.ts   Sandboxed form JavaScript
│   ├── fieldValidation.ts / calculationOrder.ts / formFlatten.ts
│   └── schemaForm.ts          JSON Schema → AcroForm generation (0.40)
│
├── annotation/                18 annotation types + appearance generators
├── accessibility/             Structure tree, PDF/UA-1 + PDF/UA-2, auto-tagging
│   ├── structureTree.ts / markedContent.ts / namespaces.ts
│   ├── pdfUaValidator.ts / pdfUa2.ts / accessibilityChecker.ts
│   └── taggingHelpers.ts / autoTag.ts
│
├── compliance/                PDF/A, PDF/X, e-invoicing
│   ├── pdfA.ts                validatePdfA, enforcePdfA (1a–3u)
│   ├── pdfA4.ts / pdfX6.ts / pdfVT.ts / rasterProfile.ts
│   ├── facturX.ts / xRechnung.ts / eInvoiceValidate.ts / ciiReader.ts
│   ├── xmpGenerator.ts / xmpValidator.ts / validationReport.ts (SARIF)
│   └── outputIntent.ts / afAttach.ts / transparencyFlattener.ts …
│
├── signature/                 Digital signatures (PKCS#7 / CMS)
│   ├── pkcs7.ts / signatureHandler.ts / signatureVerifier.ts
│   ├── chainValidator.ts / certPathBuilder.ts / certPolicy.ts
│   ├── crl.ts / ocsp.ts / deltaCrl.ts / revocationCache.ts
│   ├── ltvEmbed.ts / docTimeStamp.ts / cadesAttributes.ts (PAdES)
│   ├── mdpPolicy.ts / fieldLock.ts / counterSignature.ts
│   └── incrementalSave.ts / multiSignatureValidator.ts …
│
├── security/                  Threat scanner, sanitizer, redaction verifier,
│                              encryption inspector
├── crypto/                    AES-256, RC4, MD5, SHA-256/384/512, key derivation
├── compression/               Deflate (fflate + optional WASM)
│
├── assets/
│   ├── font/                  Metrics, Type0 embedding, subsetting, shaping
│   ├── image/                 PNG, JPEG, WebP, TIFF embed + optimization
│   ├── svg/                   SVG parsing → PDF content streams + filters
│   ├── vdom/                  Classic VDOM renderer (renderToPdf, createVNode)
│   └── markdown/              Markdown → PDF
│
├── text/                      BiDi (UAX #9) text ordering
├── color/                     Color conversion + ICC transforms
├── barcode/                   QR, Code 128/39, EAN, UPC, ITF, PDF417, Data Matrix
├── layout/                    Tables, headers/footers, Knuth-Plass text layout
├── jsx/                       JSX runtime + renderJsxToPdf (0.40)
├── layers/                    Optional content groups (OCG)
├── outline/                   Bookmarks / document outline
├── metadata/                  XMP metadata and viewer preferences
├── batch/                     Batch processing with memory pressure handling
├── plugins/                   Plugin manager + built-ins
├── cli/                       npx modern-pdf (optimize command)
│
├── wasm/                      Rust crate sources (6 modules) + universal loader
├── runtime/                   Runtime detection, adapters, server helpers,
│                              worker pool, shared concurrency, memory budget
├── types/                     Shared TypeScript type definitions
├── utils/                     Internal utilities (binary, base64, validation)
└── errors.ts                  18 typed error classes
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
| `libdeflate` | `src/wasm/libdeflate/` | fflate (JS deflate) | ~2x compression throughput |
| `png` | `src/wasm/png/` | pure-JS PNG decode | ~5x on large images |
| `ttf` | `src/wasm/ttf/` | JS font parsing & subsetting | ~3x on font parse |
| `shaping` | `src/wasm/shaping/` | JS kerning/ligature engine | ~10x on complex scripts |
| `jbig2` | `src/wasm/jbig2/` | JBIG2 bilevel image decoding | ~3x |
| `jpeg` | `src/wasm/jpeg/` | JPEG encode/decode for image optimization | required for optimization |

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
import deflateWasm from './modern_pdf_libdeflate_bg.wasm';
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

The project uses [tsdown](https://github.com/rolldown/tsdown) — a Rolldown-based bundler designed for TypeScript library authoring.

```typescript
// tsdown.config.ts (simplified)
const shared = {
  entry: [
    'src/index.ts',
    'src/browser.ts',
    'src/create.ts',
    'src/parse.ts',
    'src/forms.ts',
    'src/cli/index.ts',
  ],
  format: ['esm', 'cjs'],      // dual-format output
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
};

// Two-pass build: pass 1 emits the value bundle (dts: false), pass 2 emits
// declarations into dist-types/ (merged back by scripts/finalize-dts.mjs).
// This works around a rolldown-plugin-dts bug that leaked type-only
// re-exports into the runtime graph. A post-build smoke test
// (scripts/smoke-dist.mjs) imports every built entry to guarantee the
// artifact links.
export default defineConfig([
  { ...shared, dts: false, clean: true, outDir: 'dist' },
  { ...shared, dts: true, clean: true, outDir: 'dist-types' },
]);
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
    "./browser": { "types": "./dist/browser.d.mts", "import": "./dist/browser.mjs" },
    "./create":  { "...":  "lean create-only entry" },
    "./parse":   { "...":  "lean parse-only entry" },
    "./forms":   { "...":  "lean forms-only entry" },
    "./wasm/*": "./dist/wasm/*"
  }
}
```

Subpath entries (`modern-pdf-lib/create`, `/parse`, `/forms`, `/browser`) let server bundles pull in only one slice of the engine. An IIFE build (`dist/modern-pdf-lib.iife.js`, global `ModernPdf`) covers script-tag consumers, and `unpkg`/`jsdelivr` fields point CDNs at `dist/browser.mjs`.

ESM consumers (`import`) get `.mjs` with full static analysis and tree-shaking. CJS consumers (`require`) get `.cjs`. Declaration files are generated in both `.d.mts` (ESM) and `.d.cts` (CJS) variants to avoid the [dual-package hazard](https://nodejs.org/api/packages.html#dual-package-hazard).

### TypeScript configuration

| Setting | Value | Rationale |
|---|---|---|
| `typescript` | `7.0.2` (native Go port) | Strict mode; `exactOptionalPropertyTypes` |
| `target` | `ESNext` | `Uint8Array.prototype.toHex`, iterator helpers, … |
| `module` | `NodeNext` | Native ESM resolution with `.js` extensions |
| `moduleResolution` | `NodeNext` | Matches Node's own resolution |
| `strict` | `true` | Full strict null checks, no implicit any |
| `noUncheckedIndexedAccess` | `true` | Array/map access returns `T \| undefined` |

### WASM build

```
scripts/build-wasm.sh
    │
    └─ wasm-pack build --target web --release  (for each of 6 crates)
         ├─ src/wasm/libdeflate/ → dist/wasm/libdeflate/modern_pdf_libdeflate_bg.wasm
         ├─ src/wasm/png/        → dist/wasm/png/modern_pdf_png_bg.wasm
         ├─ src/wasm/ttf/        → dist/wasm/ttf/modern_pdf_ttf_bg.wasm
         ├─ src/wasm/shaping/    → dist/wasm/shaping/modern_pdf_shaping_bg.wasm
         ├─ src/wasm/jbig2/      → dist/wasm/jbig2/modern_pdf_jbig2_bg.wasm
         └─ src/wasm/jpeg/       → dist/wasm/jpeg/modern_pdf_jpeg_bg.wasm
```

WASM files are shipped separately from the JS bundle (`"./wasm/*"` export). This ensures the 0 WASM overhead for consumers who never call `configureWasmLoader`.

### Test infrastructure

```
vitest 5 (rc)        Unit + integration tests  (6,969 tests, 323 suites)
playwright 1.63 (α)  End-to-end browser tests  (tests/e2e/)
miniflare 5 (α)      Cloudflare Workers tests  (tests/integration/workerRuntime.test.ts)
cargo test           Rust WASM crate tests     (61 tests across 6 crates)
```

---

## Error Handling

The library exports 18 typed error classes from `src/errors.ts`, all extending `Error` with a stable `.name` property for programmatic discrimination:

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
| `ExceededMaxLengthError` | Text field value exceeds its declared `/MaxLen` |
| `InvalidPageSizeError` | Zero/negative/non-finite page dimensions |
| `InvalidColorError` | Color component out of range |
| `PluginError` | A plugin fails to initialize or execute |
| `StreamingParseError` | Unrecoverable error in the streaming parser |
| `BatchProcessingError` | A batch job fails |

The parser additionally throws `PdfParseError` (from `src/parser/parseError.ts`) for unrecoverable syntax errors during PDF parsing.

All constructors accept an optional `ErrorOptions` parameter (`{ cause }`) for ES2022 error chaining.
