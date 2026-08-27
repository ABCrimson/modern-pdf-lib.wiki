# Merge and Split

**modern-pdf-lib v0.40.2** — Combining, dividing, and rearranging PDF documents.

---

## Overview

`modern-pdf-lib` provides a full set of cross-document operations:

- **Merge** multiple PDFs into one, with automatic resource deduplication
- **Split** a document into multiple documents by arbitrary page ranges
- **Copy** selected pages from one document to another
- **Reorder / manipulate** pages within a single document

All page-copy operations perform a deep clone of every referenced resource (fonts, images, ExtGState, form XObjects). Content-identical resources are deduplicated automatically using FNV-1a hashing, so merging documents that share the same embedded font results in only one copy in the output.

---

## Imports

```ts
import {
  loadPdf,
  mergePdfs,
  splitPdf,
  copyPages,
} from 'modern-pdf-lib';

import type { PageRange } from 'modern-pdf-lib';
```

---

## Merging Documents

### mergePdfs

Combines an array of `PdfDocument` objects into a single new document. Pages are appended in the order the source documents appear in the array. Metadata (title, author, subject, keywords, creator) is copied from the first document.

```ts
const doc1 = await loadPdf(bytes1);
const doc2 = await loadPdf(bytes2);
const doc3 = await loadPdf(bytes3);

const merged = await mergePdfs([doc1, doc2, doc3]);
const mergedBytes = await merged.save();
```

```ts
// Signature
async function mergePdfs(documents: PdfDocument[]): Promise<PdfDocument>
```

**Behaviour details:**

- An empty array returns a new, empty `PdfDocument`.
- A single-document array still produces a fresh clone (no aliasing with the source).
- Resource deduplication: if two or more source documents embed the same font file (byte-identical), the merged output contains only one copy of that stream, reducing file size.

---

## Splitting Documents

### splitPdf

Extracts page ranges from a single source document into separate `PdfDocument` objects. Each range is a `[start, end]` tuple where both indices are zero-based and **inclusive**.

```ts
const doc = await loadPdf(bigPdfBytes);

// Split into two parts: pages 0-4 and pages 5-9
const [part1, part2] = await splitPdf(doc, [
  [0, 4],
  [5, 9],
]);

const part1Bytes = await part1.save();
const part2Bytes = await part2.save();
```

```ts
// Signature
type PageRange = [start: number, end: number];

async function splitPdf(
  document: PdfDocument,
  ranges: PageRange[],
): Promise<PdfDocument[]>
```

**Behaviour details:**

- Ranges do not need to be contiguous or non-overlapping — the same page can appear in multiple output documents.
- Each output document is fully independent. Modifying one does not affect others.
- Metadata (title, author) is copied from the source to each split document.
- Out-of-range indices throw a `RangeError` with a descriptive message.

```ts
// Extract every page as its own document
const pageCount = doc.getPageCount();
const ranges: PageRange[] = Array.from({ length: pageCount }, (_, i) => [i, i]);
const pages = await splitPdf(doc, ranges);
```

---

## Copying Pages Between Documents

### copyPages (standalone)

Copies specific pages from a source document into an existing target document. The copied pages are appended to the end of the target.

```ts
import { copyPages } from 'modern-pdf-lib';

const source = await loadPdf(sourceBytes);
const target = await loadPdf(targetBytes);

// Copy pages 0, 2, and 4 from source into target
const copiedPages = copyPages(source, target, [0, 2, 4]);
// copiedPages is PdfPage[] — the newly added pages in target

const resultBytes = await target.save();
```

```ts
// Signature
function copyPages(
  sourceDoc: PdfDocument,
  targetDoc: PdfDocument,
  indices: number[],
): PdfPage[]
```

### doc.copyPages (instance method)

Equivalent instance-method form on `PdfDocument` (async):

```ts
const source = await loadPdf(sourceBytes);
const target = createPdf();

const newPages = await target.copyPages(source, [0, 1, 2]);
// newPages is PdfPage[]
```

**What gets copied:**

| Resource | Handled |
|----------|---------|
| Page dimensions (width / height) | Yes |
| Page rotation | Yes |
| CropBox, BleedBox, TrimBox, ArtBox | Yes |
| Content stream operators | Yes |
| Font resources | Yes — deep-cloned and remapped |
| Image (XObject) resources | Yes — deep-cloned and remapped |
| ExtGState resources | Yes — deep-cloned and remapped |
| Annotations | Not automatically (copy manually if needed) |
| Form fields | Not automatically |

---

## Page Manipulation

The methods below operate on a single `PdfDocument` and do not involve cross-document copies.

### addPage / insertPage

```ts
// Append a new blank page
const page = doc.addPage([595, 842]);          // A4 portrait

// Insert at a specific position (zero-based index)
const inserted = doc.insertPage(0, [595, 842]); // insert at front
```

### removePage / removePages

`removePage` is a document method; batch removal is a standalone function:

```ts
import { removePages } from 'modern-pdf-lib';

// Remove by zero-based index
doc.removePage(2);

// Remove multiple indices (in any order — internally sorted descending)
removePages(doc, [0, 3, 5]);
```

### movePage

```ts
// Move page from index 5 to index 0
doc.movePage(5, 0);
```

### reversePages

```ts
import { reversePages } from 'modern-pdf-lib';

// Reverse the page order of the entire document
reversePages(doc);
```

### rotateAllPages

```ts
import { rotateAllPages } from 'modern-pdf-lib';

// Rotate all pages 90 degrees clockwise
rotateAllPages(doc, 90);  // accepted values: 0, 90, 180, 270
```

### getPageCount / getPage / getPages

```ts
const count = doc.getPageCount();      // number

const page2 = doc.getPage(1);          // PdfPage (zero-based)

const allPages = doc.getPages();       // PdfPage[]
```

---

## Practical Recipes

### Merge PDFs from File Paths (Node.js)

```ts
import { readFile, writeFile } from 'node:fs/promises';
import { loadPdf, mergePdfs } from 'modern-pdf-lib';

async function mergePdfFiles(paths: string[], outPath: string) {
  const docs = await Promise.all(
    paths.map(p => readFile(p).then(b => loadPdf(b))),
  );
  const merged = await mergePdfs(docs);
  await writeFile(outPath, await merged.save());
}
```

### Extract a Specific Chapter

```ts
const doc = await loadPdf(bookBytes);

// Table of contents tells us chapter 3 runs pages 42-67 (0-indexed)
const [chapter3] = await splitPdf(doc, [[41, 66]]);
const chapterBytes = await chapter3.save();
```

### Assemble a Report from Multiple Sources

```ts
const cover    = await loadPdf(coverBytes);
const body     = await loadPdf(bodyBytes);
const appendix = await loadPdf(appendixBytes);

const report = createPdf();
report.setTitle('2025 Annual Report');

// Cover: page 0 only
copyPages(cover, report, [0]);

// Body: all pages
copyPages(body, report, [...Array(body.getPageCount()).keys()]);

// Appendix: pages 0-2 only
copyPages(appendix, report, [0, 1, 2]);

const reportBytes = await report.save();
```

### Interleave Pages (e.g. front/back scanning)

```ts
const fronts = await loadPdf(frontBytes);   // even pages
const backs  = await loadPdf(backBytes);    // odd pages (reversed)

const combined = createPdf();
const pageCount = fronts.getPageCount();

for (let i = 0; i < pageCount; i++) {
  copyPages(fronts, combined, [i]);
  copyPages(backs,  combined, [pageCount - 1 - i]);
}

const interleaved = await combined.save();
```

---

## Error Handling

All index arguments are validated at call time. Out-of-range values throw `RangeError`:

```ts
try {
  const [part] = await splitPdf(doc, [[0, 999]]); // 999 beyond last page
} catch (err) {
  if (err instanceof RangeError) {
    console.error(err.message);
    // "splitPdf: end index 999 out of range [0, 4]"
  }
}
```
