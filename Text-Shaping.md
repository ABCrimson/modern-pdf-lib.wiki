# Text Shaping

**modern-pdf-lib v0.40.2**

> **Status:** the shaping engine described here (`src/assets/font/textShaper.ts`
> plus the `shaping` rustybuzz WASM crate) is an **internal module** in
> v0.40.2 — fully implemented and unit-tested, but *not* re-exported from
> the npm package's public entry points, and not yet wired into
> `page.drawText()`, which uses direct cmap-based glyph mapping. The
> related BiDi utilities (`resolveBidi`, `reorderVisual`, `splitByScript`)
> *are* public exports. Import paths below refer to the source module and
> are aimed at contributors.

Text shaping is the process of converting a Unicode string into a sequence of
positioned glyphs ready for rendering. For simple scripts a naïve one-codepoint
→ one-glyph mapping is sufficient, but many of the world's writing systems
require complex transformations: ligature substitution, contextual glyph
selection, cursive joining, and precise mark positioning.

---

## What text shaping does

A font's **OpenType layout tables** describe rules for transforming a run of
codepoints into a final glyph sequence:

| Operation | OpenType table | Example |
|---|---|---|
| Ligature substitution | GSUB lookup 4 | `f + i` → `fi` ligature glyph |
| Contextual alternates | GSUB lookup 6 | Arabic initial/medial/final/isolated forms |
| Cursive joining | GPOS lookup 3 | Arabic letters joined at the correct attachment points |
| Mark positioning | GPOS lookup 4/5 | Diacritics placed above/below base glyphs |
| RTL reordering | Unicode Bidi + GSUB | Hebrew, Arabic visual order |
| Indic conjuncts | GSUB reordering | Devanagari half-forms and matras |
| Kerning | GPOS lookup 2 | `AV` → advance reduced by kerning value |

Without shaping, the rendered text may look broken: Arabic letters appear
disconnected and unjoined, Devanagari conjunct consonants are missing, and
kerning pairs are ignored.

---

## JS fallback shaper

The simple shaper in `src/assets/font/textShaper.ts` (`shapeSimple()`) performs
a direct `cmap` table lookup: for each Unicode codepoint it finds the
corresponding glyph ID and reads the horizontal advance from `hmtx`. No
OpenType layout tables are consulted.

**Adequate for:**

- Latin, Greek, Cyrillic, Armenian, Georgian
- CJK unified ideographs (Chinese, Japanese, Korean)
- Most symbols and emoji (single-codepoint glyphs)

**Not adequate for:**

- Arabic (requires joining form selection via GSUB)
- Hebrew (RTL + some GSUB features)
- Devanagari, Bengali, Tamil, and other Indic scripts (reordering + conjuncts)
- Thai, Khmer, Myanmar (cluster formation)
- Any font-specific OpenType feature (ligatures, small caps, old-style figures)

For RTL text the simple shaper reverses the codepoint array before mapping,
producing a visually correct order for scripts like Arabic and Hebrew when
the font does not require GSUB joining forms (i.e. when individual glyphs
are already in their final form).

---

## WASM shaper (rustybuzz)

The WASM shaper wraps [rustybuzz](https://github.com/RazrFalcon/rustybuzz),
a pure-Rust port of HarfBuzz compiled to WebAssembly. HarfBuzz is the
reference implementation of OpenType shaping and is used by Chrome, Firefox,
LibreOffice, and most Linux desktop applications.

rustybuzz implements:

- Full Unicode Bidi algorithm (logical → visual reordering)
- Complete GSUB lookup types 1–8 (single, multiple, alternate, ligature,
  context, chained context, extension, reverse chained)
- Complete GPOS lookup types 1–8 (single, pair, cursive, mark-to-base,
  mark-to-ligature, mark-to-mark, context, chained context)
- Script-specific shaping normalisers (Arabic, Indic, Hangul, Tibetan, …)

### Wire format

The WASM module returns shaped data as parallel flat little-endian byte
arrays to minimise JS/WASM boundary crossings:

```ts
interface ShapingResultWasm {
  glyph_count: number;
  glyph_ids:   Uint8Array; // u16[] — one entry per output glyph
  x_advances:  Uint8Array; // i32[] — horizontal advance in design units
  y_advances:  Uint8Array; // i32[] — vertical advance (usually 0)
  x_offsets:   Uint8Array; // i32[] — horizontal pen offset
  y_offsets:   Uint8Array; // i32[] — vertical pen offset
  clusters:    Uint8Array; // u32[] — source string byte index
  free(): void;            // releases WASM-side memory
}
```

After parsing the arrays, `result.free()` is always called to release
WASM-allocated memory.

### `ShapedGlyph` and `ShapingResult`

The public interfaces returned by `shapeText()`:

```ts
interface ShapedGlyph {
  glyphId:  number; // glyph ID in the font
  cluster:  number; // byte index into the source string
  xAdvance: number; // horizontal advance (design units)
  yAdvance: number; // vertical advance (design units)
  xOffset:  number; // horizontal pen offset
  yOffset:  number; // vertical pen offset
}

interface ShapingResult {
  glyphs:        readonly ShapedGlyph[];
  totalAdvance:  number; // sum of all xAdvance values
}
```

---

## API

### How `drawText()` shapes today

In v0.40.2, `page.drawText()` maps codepoints to glyphs directly through
the font's `cmap` table (the "JS fallback shaper" model above). The
rustybuzz engine is not invoked from the drawing pipeline yet — for
complex-script runs that need GSUB/GPOS shaping, shape with the internal
module (below) and draw the resulting glyphs, or pre-shape text before
drawing. The public BiDi utilities (`resolveBidi`, `reorderVisual`) handle
logical→visual reordering for RTL text.

### Explicit initialization (internal module)

```ts
// Internal module — not part of the npm package's public export surface.
import { initShapingWasm, isShapingWasmReady } from './src/assets/font/textShaper.js';

// Load rustybuzz WASM (auto-detects path for Node, Bun, Deno, browser)
await initShapingWasm();

console.log(isShapingWasmReady()); // true

// Or load from explicit bytes (required for Cloudflare Workers / bundlers)
await initShapingWasm(myWasmBytes);
```

### Manual shaping (internal module)

The shaper can be called directly inside the repo (e.g. from tests or
future pipeline code):

```ts
import { shapeText, shapeTextSync, shapingResultWidth, glyphIdsFromShapingResult } from './src/assets/font/textShaper.js';
import { extractMetrics } from 'modern-pdf-lib'; // public export

const metrics = extractMetrics(fontBytes);

// Async — uses WASM if available, JS fallback otherwise
const result = await shapeText('مرحبا بالعالم', fontBytes, metrics, {
  direction: 'rtl',
  script:    'arab',
  language:  'ARA ',
});

// Width in points at 14pt
const widthPt = shapingResultWidth(result, 14, metrics.unitsPerEm);

// Collect used glyph IDs for subsetting
const usedGlyphs = glyphIdsFromShapingResult(result);

// Synchronous — always uses the JS fallback
const simpleResult = shapeTextSync('Hello', metrics, { direction: 'ltr' });
```

### `ShapingOptions`

```ts
interface ShapingOptions {
  /** 'ltr' (default) or 'rtl'. */
  direction?: 'ltr' | 'rtl';

  /** OpenType script tag (ISO 15924 four-char code).
   *  Examples: 'latn', 'arab', 'deva', 'cyrl', 'grek', 'hang'
   *  Omit for auto-detection. */
  script?: string;

  /** OpenType language tag.
   *  Examples: 'ENG ', 'ARA ', 'DEV ', 'dflt'
   *  Omit for default language system. */
  language?: string;

  /** Explicit OpenType feature overrides: [tag, enabled][]
   *  Example: [['liga', true], ['kern', true], ['smcp', false]] */
  features?: readonly (readonly [string, boolean])[];
}
```

---

## Script coverage matrix

| Script | JS fallback | WASM (rustybuzz) |
|---|---|---|
| Latin, Greek, Cyrillic | Correct | Correct + ligatures/kern |
| CJK (Chinese, Japanese, Korean) | Correct | Correct |
| Arabic | Visual order only, no joining | Full joining + diacritics |
| Hebrew | Visual order only | Full Bidi + layout |
| Devanagari | Broken (no conjuncts) | Full conjunct formation |
| Bengali, Tamil, Telugu, … | Broken | Full Indic shaping |
| Thai | Broken (no cluster) | Full cluster formation |
| Tibetan | Broken | Full stacking |
| Hangul | Correct (pre-composed) | Correct |
| Emoji (single-codepoint) | Correct | Correct |

---

## Interaction with subsetting

The glyph IDs produced by the shaper are the *final* glyph IDs that appear in
the PDF content stream. These IDs are passed to `markGlyphUsed()` on the
`EmbeddedFont` instance so that the subsetter retains them in the embedded
font program. Use `glyphIdsFromShapingResult()` to extract the set:

```ts
const shaped = await shapeText(text, fontBytes, metrics, opts);
for (const id of glyphIdsFromShapingResult(shaped)) {
  font.markGlyphUsed(id);
}
```

When shaping substitutes multiple input codepoints into one ligature glyph,
only the ligature's glyph ID needs to be retained. The original component
glyph IDs (e.g. individual `f`, `i`) may be dropped if they are not used
elsewhere, further reducing the font size.
