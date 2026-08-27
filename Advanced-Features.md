# Advanced Features

**modern-pdf-lib v0.40.2** — Layers, outlines, watermarks, linearization, file attachments, text extraction, incremental saves, and low-level PDF operators.

---

## Layers (Optional Content Groups)

Optional Content Groups (OCGs), commonly called "layers", allow content to be toggled visible or hidden in a PDF viewer. Common use cases include print-only content, language overlays, CAD drawing layers, and conditional watermarks.

### Imports

```ts
import {
  PdfLayerManager,
  PdfLayer,
  beginLayerContent,
  endLayerContent,
} from 'modern-pdf-lib';
```

### PdfLayerManager

Manages the set of layers for a document and produces the `/OCProperties` dictionary written into the catalog.

The document exposes layers directly — `doc.addLayer()` lazily creates the
manager behind the scenes. Instantiate `PdfLayerManager` yourself only for
standalone use:

```ts
// Add layers through the document (visible by default)
const backgroundLayer = doc.addLayer('Background', true);
const printLayer      = doc.addLayer('Print Only', true);
const draftLayer      = doc.addLayer('Draft Watermark', false); // hidden by default

doc.getLayers();                // PdfLayer[]

// Or manage a standalone PdfLayerManager
const layers = new PdfLayerManager();
layers.addLayer('Background', true);
layers.getLayer('Background');  // PdfLayer | undefined
layers.getLayers();             // PdfLayer[]
layers.removeLayer('Background');
```

| Method | Returns | Description |
|--------|---------|-------------|
| `addLayer(name, visible?)` | `PdfLayer` | Create and register a new layer. |
| `getLayer(name)` | `PdfLayer \| undefined` | Look up a layer by name. |
| `getLayers()` | `PdfLayer[]` | All registered layers. |
| `removeLayer(name)` | `void` | Remove a layer by name. |
| `toOCProperties(registry)` | `PdfDict` | Serialize the `/OCProperties` catalog entry. |

### PdfLayer

```ts
const layer = doc.addLayer('Annotations');

layer.getName();            // 'Annotations'
layer.isVisible();          // true
layer.setVisible(false);    // hide by default
layer.getRef();             // PdfRef | undefined (after serialization)
```

### Drawing Layer Content

```ts
import { beginLayerContent, endLayerContent } from 'modern-pdf-lib';

const textLayer = doc.addLayer('Text Content');

// Wrap page operators in layer markers
page.pushOperators(beginLayerContent(textLayer));
page.drawText('Only visible when "Text Content" layer is on', {
  x: 72, y: 700, size: 12,
});
page.pushOperators(endLayerContent());
```

The operators produced are:

```
/OC /Text_Content BDC     ← beginLayerContent(textLayer)
... drawing operators ...
EMC                        ← endLayerContent()
```

---

## Outlines and Bookmarks

The PDF outline (bookmarks panel) provides hierarchical document navigation. Each item has a title, a destination, and optional visual styling.

### Imports

```ts
import {
  PdfOutlineTree,
  PdfOutlineItem,
} from 'modern-pdf-lib';

import type {
  OutlineDestination,
  OutlineItemOptions,
} from 'modern-pdf-lib';
```

### Building an Outline

```ts
const outline = doc.getOutlines();   // returns (and lazily creates) the PdfOutlineTree

// Top-level item — navigate to page 0, fit whole page
const ch1 = outline.addItem('Chapter 1', {
  type:      'page',
  pageIndex: 0,
  fit:       'Fit',
});

// Nested item — navigate to a specific vertical position
ch1.addChild('Section 1.1', {
  type:      'page',
  pageIndex: 1,
  fit:       'FitH',
  top:       700,
});

ch1.addChild('Section 1.2', {
  type:      'page',
  pageIndex: 3,
  fit:       'XYZ',
  left:      72,
  top:       750,
  zoom:      1.5,
}, {
  bold:   true,
  italic: false,
  color:  { r: 0.2, g: 0.4, b: 0.8 },
});

// Named destination
outline.addItem('Appendix', {
  type:             'named',
  namedDestination: 'appendix-start',
});
```

### PdfOutlineTree API

| Method | Returns | Description |
|--------|---------|-------------|
| `addItem(title, dest, opts?)` | `PdfOutlineItem` | Add a top-level bookmark. |
| `removeItem(item)` | `void` | Remove a top-level bookmark. |
| `items` | `PdfOutlineItem[]` | Direct access to the items array. |
| `toDict(registry, pageRefs)` | `PdfRef` | Serialize to a PDF `/Outlines` dict. |
| `PdfOutlineTree.fromDict(dict, resolver, pageRefMap)` | `PdfOutlineTree` | Parse from an existing PDF. |

### PdfOutlineItem API

| Property / Method | Type | Description |
|-------------------|------|-------------|
| `title` | `string` | Displayed bookmark label. |
| `destination` | `OutlineDestination` | Navigation target. |
| `children` | `PdfOutlineItem[]` | Child items. |
| `isOpen` | `boolean` | Whether children are expanded by default. |
| `color` | `{ r, g, b } \| undefined` | Text colour (0–1 range). |
| `bold` | `boolean \| undefined` | Bold text style. |
| `italic` | `boolean \| undefined` | Italic text style. |
| `addChild(title, dest, opts?)` | `PdfOutlineItem` | Append a child bookmark. |
| `removeChild(item)` | `void` | Remove a direct child. |

### Destination Fit Modes

| `fit` | Parameters | Viewport |
|-------|-----------|---------|
| `'Fit'` | — | Fit page in window |
| `'FitH'` | `top` | Fit page width; scroll to `top` |
| `'FitV'` | `left` | Fit page height; scroll to `left` |
| `'FitB'` | — | Fit bounding box of page content |
| `'FitBH'` | `top` | Fit bounding box width; scroll to `top` |
| `'FitBV'` | `left` | Fit bounding box height; scroll to `left` |
| `'XYZ'` | `left`, `top`, `zoom` | Position at (`left`, `top`) with `zoom` level |

---

## Watermarks

Add semi-transparent text watermarks to pages using the standard Helvetica font (no embedding required for watermarks).

### Imports

```ts
import {
  addWatermark,
  addWatermarkToPage,
} from 'modern-pdf-lib';

import type { WatermarkOptions } from 'modern-pdf-lib';
```

### addWatermark — All Pages

```ts
addWatermark(doc, {   // synchronous — mutates every page
  text:     'CONFIDENTIAL',
  fontSize: 60,
  color:    { r: 0.8, g: 0.1, b: 0.1 },
  opacity:  0.25,
  rotation: 45,
  position: 'center',   // 'center' | 'top' | 'bottom'
});
```

### addWatermarkToPage — Single Page

```ts
const registry = doc.getRegistry();

addWatermarkToPage(page, {
  text:     'DRAFT',
  fontSize: 80,
  color:    { r: 0.7, g: 0.7, b: 0.7 },
  opacity:  0.3,
  rotation: 45,
}, registry);
```

### WatermarkOptions

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `text` | `string` | required | Watermark text. |
| `fontSize` | `number` | `60` | Font size in points. |
| `color` | `{ r, g, b }` | Light gray | RGB fill colour. |
| `opacity` | `number` | `0.3` | Transparency (0 = invisible, 1 = opaque). |
| `rotation` | `number` | `45` | Rotation angle in degrees. |
| `position` | `'center' \| 'top' \| 'bottom'` | `'center'` | Vertical placement. |

---

## Linearization

Linearized (or "fast web view") PDFs are structured so that a browser can begin displaying the first page before the entire file has been downloaded.

```ts
import { linearizePdf } from 'modern-pdf-lib';

const pdfBytes     = await doc.save();
const linearBytes  = await linearizePdf(pdfBytes);

// linearBytes is a Uint8Array suitable for streaming
await writeFile('output-linear.pdf', linearBytes);
```

Linearization rewrites the cross-reference table and reorders objects so that first-page objects appear at the beginning of the file. The resulting PDF remains fully compatible with all PDF viewers.

---

## File Attachments

Embed arbitrary files within a PDF document. Embedded files are stored as `/EmbeddedFile` streams referenced from the catalog's `/Names /EmbeddedFiles` name tree.

### Imports

```ts
import { attachFile, getAttachments, registerEmbeddedFile } from 'modern-pdf-lib';

import type { EmbeddedFile } from 'modern-pdf-lib';
```

### Attaching a File

The document method takes positional arguments:

```ts
const csvData = new TextEncoder().encode('name,value\nfoo,1\nbar,2');

doc.attachFile('data.csv', csvData, 'text/csv', {
  description: 'Source data for Figure 3',
});
```

The standalone function takes the registry and a full `EmbeddedFile`
descriptor (including dates and the PDF 2.0 `/AFRelationship`) and returns
the filespec `PdfRef`:

```ts
const filespecRef = attachFile(doc.getRegistry(), {
  name:             'data.csv',
  data:             csvData,
  mimeType:         'text/csv',
  description:      'Source data for Figure 3',
  creationDate:     new Date('2025-01-01'),
  modificationDate: new Date(),
  relationship:     'Data',   // PDF 2.0 /AFRelationship
});
```

### Retrieving Attachments

```ts
const files = doc.getAttachments();
// files: EmbeddedFile[]

for (const file of files) {
  console.log(file.name, file.mimeType, file.data.byteLength);
}
```

### EmbeddedFile Interface

```ts
interface EmbeddedFile {
  name:              string;
  data:              Uint8Array;
  mimeType:          string;
  description?:      string;
  creationDate?:     Date;
  modificationDate?: Date;
  /** PDF 2.0 /AFRelationship: 'Source' | 'Data' | 'Alternative' | … (default 'Unspecified'). */
  relationship?:     string;
}
```

> Note: PDF/A-1 and PDF/A-2 prohibit embedded file attachments. Use PDF/A-3 if you need to embed files in an archival document.

---

## Text Extraction

Extract text content from parsed content streams, with optional position tracking.

### Imports

```ts
import {
  parseContentStream,
  extractText,
  extractTextWithPositions,
} from 'modern-pdf-lib';

import type { TextItem } from 'modern-pdf-lib';
```

### Plain Text Extraction

```ts
const page      = doc.getPage(0);
const operators = parseContentStream(page.getContentStream());

const text = extractText(operators);
console.log(text);
// "Hello, world!\nThis is the second line."
```

`extractText(operators, resources?, options?)` optionally takes the page's
`/Resources` dictionary to resolve font encodings and `/ToUnicode` CMaps
for CID fonts.

### Position-Aware Extraction

```ts
const items: TextItem[] = extractTextWithPositions(operators);

for (const item of items) {
  console.log(
    `"${item.text}" at (${item.x.toFixed(1)}, ${item.y.toFixed(1)})`,
    `font: ${item.fontName}, size: ${item.fontSize}pt`,
  );
}
```

### TextItem

```ts
interface TextItem {
  text:      string;   // Extracted string
  x:         number;   // Left edge in user-space units
  y:         number;   // Baseline in user-space units
  width:     number;   // Approximate rendered width
  height:    number;   // Approximate rendered height (based on font size)
  fontSize:  number;   // Font size in user-space units
  fontName:  string;   // Font resource name (e.g. "/F1")
}
```

**Supported operators:**

| Operator | Meaning |
|----------|---------|
| `Tj` | Show string |
| `TJ` | Show array of strings with kerning |
| `'` | Move to next line and show string |
| `"` | Set word/character spacing, move to next line, show string |
| `Td`, `TD`, `Tm`, `T*` | Text positioning |
| `Tf` | Font and size selection |
| `q`, `Q`, `cm` | Graphics state save/restore and matrix |

**Supported encodings:** WinAnsiEncoding (standard 8-bit) and Identity-H CID fonts with `/ToUnicode` CMaps.

---

## Incremental Saves

An incremental save appends only modified or new objects to the end of the original PDF file, leaving the original bytes untouched. This is essential for:

- **Digital signature preservation** — Signatures are invalidated by full rewrites; incremental saves preserve the original signed bytes.
- **Performance on large files** — Saving a minor change to a 100 MB PDF takes milliseconds instead of seconds.
- **Layered history** — Each incremental update is a recoverable layer.

### Usage

```ts
import { loadPdf, saveDocumentIncremental } from 'modern-pdf-lib';

const originalBytes = await readFile('signed.pdf');
const doc = await loadPdf(originalBytes);

// Make non-destructive changes (annotations, metadata)
const page = doc.getPage(0);
page.addAnnotation(/* type, options */);

const result = await saveDocumentIncremental(originalBytes, doc);
// result.bytes         — complete updated PDF (original + appended section)
// result.newXrefOffset — byte offset of the new cross-reference section
```

For signature-aware workflows, `saveIncrementalWithSignaturePreservation()`
keeps existing signature byte ranges intact; the lower-level
`saveIncremental(originalBytes, registry, structure, changedObjects)` is
also exported for direct control.

```ts
interface IncrementalSaveResult {
  bytes:         Uint8Array;
  newXrefOffset: number;
}
```

The output PDF structure is:

```
[original PDF bytes — unchanged]
[new/modified objects]
[new cross-reference section with /Prev pointer]
[new trailer]
%%EOF
```

---

## 80+ PDF Operators

For direct content-stream manipulation, `modern-pdf-lib` exports every standard PDF operator as a typed function returning its serialized content-stream text, plus the `PDFOperator` class for building custom operators. Path/state/text operator functions carry an `Op` suffix to avoid clashing with the high-level drawing API.

### Imports

```ts
import {
  pushGraphicsState,      // q   (alias of saveState)
  popGraphicsState,       // Q   (alias of restoreState)
  concatMatrix,           // cm
  moveToOp,               // m
  lineToOp,               // l
  curveToOp,              // c
  closePathOp,            // h
  rectangleOp,            // re
  strokeOp,               // S
  fillOp,                 // f
  fillAndStrokeOp,        // B
  endPathOp,              // n
  clipOp,                 // W
  setLineWidthOp,         // w
  setLineCapOp,           // J
  setLineJoinOp,          // j
  setDashPatternOp,       // d
  setMiterLimit,          // M
  setFlatness,            // i
  beginText,              // BT
  endText,                // ET
  setFontOp,              // Tf
  moveTextOp,             // Td
  showTextOp,             // Tj
  showTextArray,          // TJ
  setCharacterSpacingOp,  // Tc
  setWordSpacingOp,       // Tw
  setLeadingOp,           // TL
  setTextRenderingModeOp, // Tr
  setTextRiseOp,          // Ts
  setTextMatrixOp,        // Tm
  nextLineOp,             // T*
  setFillingColor,        // sc / rg / k (depending on colour space)
  setStrokingColor,       // SC / RG / K
  setColorSpace,          // cs
  setStrokeColorSpace,    // CS
  drawXObject,            // Do
  // ... and 40+ more
} from 'modern-pdf-lib';

import { PDFOperator } from 'modern-pdf-lib';
```

### Custom Operator Example

`PDFOperator` has a private constructor — build instances with the
`PDFOperator.of(name, ...operands)` factory. `toString()` serializes to
content-stream syntax:

```ts
import { PDFOperator } from 'modern-pdf-lib';

const setHalftone = PDFOperator.of('sh', '/H1');
setHalftone.toString(); // "/H1 sh\n"
```

### Low-Level Drawing

Each operator function returns a string; concatenate them and append with
`page.pushOperators()`:

```ts
import {
  pushGraphicsState,
  popGraphicsState,
  moveToOp, lineToOp, closePathOp, strokeOp,
  setLineWidthOp, setStrokingColor,
} from 'modern-pdf-lib';

page.pushOperators([
  pushGraphicsState(),
  setStrokingColor(1, 0, 0),      // red
  setLineWidthOp(2),
  moveToOp(72, 700),
  lineToOp(500, 700),
  lineToOp(500, 100),
  closePathOp(),
  strokeOp(),
  popGraphicsState(),
].join(''));
```

### Operator Reference

| Function | Operator | Purpose |
|-------|----------|---------|
| `pushGraphicsState` / `saveState` | `q` | Save current graphics state |
| `popGraphicsState` / `restoreState` | `Q` | Restore last saved graphics state |
| `concatMatrix` | `cm` | Modify current transformation matrix |
| `moveToOp` | `m` | Start new subpath |
| `lineToOp` | `l` | Append straight-line segment |
| `curveToOp` | `c` | Append cubic Bézier curve |
| `closePathOp` | `h` | Close current subpath |
| `rectangleOp` | `re` | Append rectangle |
| `strokeOp` | `S` | Stroke path |
| `fillOp` | `f` | Fill path (nonzero winding) |
| `fillEvenOdd` | `f*` | Fill path (even-odd rule) |
| `fillAndStrokeOp` | `B` | Fill and stroke path |
| `endPathOp` | `n` | End path without painting |
| `clipOp` | `W` | Intersect current clip path |
| `setLineWidthOp` | `w` | Set line width |
| `setLineCapOp` | `J` | Set line cap style |
| `setLineJoinOp` | `j` | Set line join style |
| `setDashPatternOp` | `d` | Set dash pattern |
| `beginText` | `BT` | Begin text object |
| `endText` | `ET` | End text object |
| `setFontOp` | `Tf` | Set font and size |
| `moveTextOp` | `Td` | Move text position |
| `showTextOp` | `Tj` | Show text string |
| `showTextArray` | `TJ` | Show text with individual glyph positioning |
| `nextLineOp` | `T*` | Move to start of next line |
| `drawXObject` | `Do` | Paint form XObject or image |

Full operator reference: [ISO 32000-1:2008 Annex A](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/PDF32000_2008.pdf).
