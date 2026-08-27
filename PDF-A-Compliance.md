# PDF/A Compliance

**modern-pdf-lib v0.40.2** — Archival-grade PDF generation conforming to ISO 19005.

---

## Overview

PDF/A is an ISO standard for the long-term archival of electronic documents. It is a restricted subset of PDF that prohibits features that can make a document unrenderable in the future (encryption, external dependencies, live JavaScript) and mandates others that guarantee self-contained fidelity (embedded fonts, XMP metadata, ICC colour profiles).

`modern-pdf-lib` provides:

- `validatePdfA(pdfBytes, level)` — Structural compliance check against raw PDF bytes
- `enforcePdfA(pdfBytes, level)` — Auto-fix what can be corrected automatically
- `summarizeIssues(issues)` — Human-readable issue counts by severity

---

## Imports

```ts
import {
  validatePdfA,
  enforcePdfA,
} from 'modern-pdf-lib';

import type {
  PdfALevel,
  PdfAValidationResult,
  PdfAIssue,
} from 'modern-pdf-lib';
```

---

## Supported Conformance Levels

| Level | Base Spec | Notes |
|-------|-----------|-------|
| `'1b'` | PDF 1.4 | Basic visual preservation. No transparency, no JPEG2000. |
| `'1a'` | PDF 1.4 | Adds tagged PDF (logical structure) and Unicode mapping. |
| `'2b'` | PDF 1.7 | Allows transparency, JPEG2000, ICC-based spaces. |
| `'2a'` | PDF 1.7 | `'2b'` plus tagged PDF and natural language specification. |
| `'2u'` | PDF 1.7 | `'2b'` plus Unicode mapping for all fonts. |
| `'3b'` | PDF 1.7 | `'2b'` plus embedded files of **any** MIME type. |
| `'3a'` | PDF 1.7 | `'3b'` plus tagged PDF. |
| `'3u'` | PDF 1.7 | `'3b'` plus Unicode mapping. |

The `type PdfALevel = '1b' | '2b' | '3b' | '1a' | '2a' | '3a' | '2u' | '3u'` union covers all eight levels.

### PDF/A-4 (ISO 19005-4:2020)

PDF/A-4 — the PDF 2.0-based archival standard — is supported through a
dedicated API (`PdfA4Level = 'PDF/A-4' | 'PDF/A-4e' | 'PDF/A-4f'`):

```ts
import { buildPdfA4Xmp, pdfA4Rules } from 'modern-pdf-lib';
import type { PdfA4Level, PdfA4Options } from 'modern-pdf-lib';

// Generate PDF/A-4 XMP metadata (pdfaid:part = 4, pdfaid:rev = 2020)
const xmp = buildPdfA4Xmp({
  level: 'PDF/A-4f',        // 'PDF/A-4' | 'PDF/A-4e' (3D/RichMedia) | 'PDF/A-4f' (any embedded files)
  title: 'Archived Invoice',
});

// Human-readable conformance requirements per variant
for (const rule of pdfA4Rules('PDF/A-4f')) console.log(rule);
```

Unlike PDF/A-1 through -3 there are no `a`/`b`/`u` conformance levels —
PDF/A-4 has the base variant plus `4e` (engineering: embedded 3D and
RichMedia) and `4f` (embedded files of any type — the basis of the
library's Factur-X / ZUGFeRD / XRechnung e-invoicing support).

---

## Validation

### validatePdfA

```ts
const result = validatePdfA(pdfBytes, '2b');

console.log(result.valid);   // true if no error-severity issues
console.log(result.level);   // '2b'
console.log(result.issues);  // PdfAIssue[]
```

Operates directly on the raw `Uint8Array` — no full parse required. It scans the byte stream for the presence or absence of required / forbidden structures.

```ts
interface PdfAValidationResult {
  valid:  boolean;       // true when zero error-severity issues remain
  level:  PdfALevel;
  issues: PdfAIssue[];
}

interface PdfAIssue {
  code:     string;                  // e.g. 'PDFA-001'
  message:  string;
  severity: 'error' | 'warning';
}
```

### Checks Performed

| Code | Severity | Requirement |
|------|----------|-------------|
| `PDFA-001` | error | XMP metadata stream (`/Metadata`) must be present in the catalog. |
| `PDFA-002` | error | XMP must contain `pdfaid:part` identification element. |
| `PDFA-003` | error | Document must not be encrypted (`/Encrypt`). |
| `PDFA-004` | error | Document must not contain JavaScript (`/JavaScript` or `/JS`). |
| `PDFA-005` | error | File trailer must contain a `/ID` array. |
| `PDFA-006` | error | PDF/A-1 only: transparency (`/SMask`, non-1.0 `/CA` or `/ca`) is forbidden. |
| `PDFA-007` | error | `'a'` conformance: `/StructTreeRoot` required. |
| `PDFA-008` | error | `'a'` conformance: `/MarkInfo` with `/Marked true` required. |
| `PDFA-009` | warning | Part 2+ `'a'`/`'u'` conformance: `/ToUnicode` CMaps required for all fonts. |
| `PDFA-010` | error | PDF/A-1 and PDF/A-2: embedded file attachments are forbidden. |
| `PDFA-011` | warning | Document language (`/Lang`) is recommended. |
| `PDFA-012` | warning | Device-dependent colour spaces require `/OutputIntents`. |
| `PDFA-013` | error | Standard 14 fonts must be embedded (they are not exempt in PDF/A). |

### Example — Validate and Print Issues

```ts
import { validatePdfA } from 'modern-pdf-lib';

const pdfBytes = await fetch('report.pdf').then(r => r.arrayBuffer())
  .then(b => new Uint8Array(b));

const result = validatePdfA(pdfBytes, '2b');

if (result.valid) {
  console.log('PDF/A-2b: PASS');
} else {
  for (const issue of result.issues) {
    const icon = issue.severity === 'error' ? 'ERR' : 'WARN';
    console.log(`[${icon}] ${issue.code}: ${issue.message}`);
  }
}
```

---

## Enforcement

### enforcePdfA

Attempts to bring a PDF into compliance by patching what can be corrected automatically.

```ts
const fixedBytes = await enforcePdfA(pdfBytes, '2b');
```

`enforcePdfA` is **async** and returns `Promise<Uint8Array>`. It will throw if it encounters issues it cannot fix:

```ts
try {
  const fixedBytes = await enforcePdfA(pdfBytes, '2b');
  // Save fixedBytes
} catch (err) {
  // 'Cannot enforce PDF/A: document is encrypted. Remove encryption first.'
  // 'Cannot enforce PDF/A: document contains JavaScript. Remove it first.'
  console.error(err.message);
}
```

### What enforcePdfA Can Fix

| Issue | Action |
|-------|--------|
| Missing XMP metadata | Injects a conformant XMP metadata stream with `pdfaid:part` and `pdfaid:conformance`. |
| Missing `/ID` in trailer | Appends a cryptographically random file identifier pair. |

### What enforcePdfA Cannot Fix

| Issue | Reason |
|-------|--------|
| Non-embedded fonts | Cannot embed font data it does not possess. |
| Encryption | Throws; encryption must be removed before enforcement. |
| JavaScript | Throws; JavaScript must be removed before enforcement. |
| Missing structure tree (for `'a'` levels) | Cannot synthesise semantic structure automatically. |
| Missing ICC output intent | Cannot generate a colour profile. |
| Transparency in PDF/A-1 | Cannot remove transparency from existing content. |

For these cases, rebuild the document from scratch using the `modern-pdf-lib` authoring API so that the correct constraints are observed from the beginning.

---

## Level Requirements Reference

### What Every Level Requires

| Requirement | 1b | 1a | 2b | 2a | 2u | 3b | 3a | 3u |
|-------------|----|----|----|----|----|----|----|----|
| XMP metadata with PDF/A ID | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| File identifier (`/ID`) | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| All fonts embedded | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| No encryption | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| No JavaScript | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Output intent for device colours | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| Tagged PDF (`/StructTreeRoot`) | No | Yes | No | Yes | No | No | Yes | No |
| `/MarkInfo /Marked true` | No | Yes | No | Yes | No | No | Yes | No |
| Unicode mapping (`/ToUnicode`) | No | Yes | No | Yes | Yes | No | Yes | Yes |
| No transparency (`/SMask`, opacity < 1) | Yes | Yes | No | No | No | No | No | No |
| Embedded files allowed | No | No | No | No | No | Yes | Yes | Yes |

---

## Generating a Compliant Document from Scratch

The safest path to PDF/A compliance is to author the document with the constraints in mind, then validate at the end.

```ts
import { createPdf } from 'modern-pdf-lib';
import { validatePdfA } from 'modern-pdf-lib';

const doc = createPdf();

// Metadata (required by PDF/A)
doc.setTitle('Annual Report 2025');
doc.setAuthor('Acme Corp');
doc.setLanguage('en-US');

// Use an embedded font — never the standard 14 without embedding
const fontBytes = await fetch('/fonts/Inter-Regular.ttf').then(r => r.arrayBuffer());
const font = await doc.embedFont(new Uint8Array(fontBytes));

const page = doc.addPage([595, 842]);
page.drawText('Hello, PDF/A!', { font, size: 14, x: 72, y: 750 });

// The library automatically:
//  - Includes XMP metadata with pdfaid:part when saveAsPdfA() is called
//  - Embeds all fonts used via embedFont()
//  - Writes a file identifier (/ID) in the trailer

const pdfBytes = await doc.save();

// Validate the output
const result = validatePdfA(pdfBytes, '2b');
console.log(result.valid ? 'PASS' : 'FAIL', result.issues.length, 'issue(s)');
```

---

## Combining PDF/A with Accessibility (PDF/UA)

PDF/A-2a and PDF/A-3a require tagged PDF (`/StructTreeRoot`), which overlaps with PDF/UA requirements. You can satisfy both standards simultaneously:

```ts
import { createPdf } from 'modern-pdf-lib';
import { checkAccessibility, isAccessible } from 'modern-pdf-lib';
import { validatePdfA } from 'modern-pdf-lib';

const doc = createPdf();
doc.setTitle('Accessible Archive');
doc.setLanguage('en-US');

const tree = doc.createStructureTree();
// ... build structure, tag content ...

const pdfBytes = await doc.save();

// Check PDF/UA
const a11yIssues = checkAccessibility(doc);
console.log('PDF/UA accessible:', isAccessible(a11yIssues));

// Check PDF/A-2a (requires structure tree)
const pdfa = validatePdfA(pdfBytes, '2a');
console.log('PDF/A-2a valid:', pdfa.valid);
```

See the [[Accessibility]] page for full tagged-PDF documentation.
