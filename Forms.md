# Forms

**modern-pdf-lib v0.40.2**

`modern-pdf-lib` provides a complete AcroForm API. You can read, fill, create,
and flatten PDF interactive forms. All seven AcroForm field types from the PDF
specification are supported.

---

## Field types

| Type | Class | PDF `/FT` | `/Ff` flags |
|---|---|---|---|
| Text field | `PdfTextField` | `Tx` | — |
| Checkbox | `PdfCheckboxField` | `Btn` | `Pushbutton=0, Radio=0` |
| Radio group | `PdfRadioGroup` | `Btn` | `Radio=1` |
| Dropdown (combobox) | `PdfDropdownField` | `Ch` | `Combo=1` |
| Listbox | `PdfListboxField` | `Ch` | `Combo=0` |
| Button (push-button) | `PdfButtonField` | `Btn` | `Pushbutton=1` |
| Signature field | `PdfSignatureField` | `Sig` | — |

---

## Getting the form

```ts
import { loadPdf } from 'modern-pdf-lib';

const doc  = await loadPdf(pdfBytes);
const form = doc.getForm();
```

`getForm()` returns a `PdfForm` instance. If the document has no `/AcroForm`
entry an empty form is returned (all `create*` methods still work).

---

## Reading field values

```ts
// Typed accessors — throw if the field is missing or the wrong type
const name    = form.getTextField('customer.name').getText();
const agreed  = form.getCheckbox('terms.agree').isChecked();
const country = form.getDropdown('address.country').getSelected();
const sizes   = form.getListbox('sizes').getSelected();    // string[]
const group   = form.getRadioGroup('payment').getSelected(); // option value

// Generic accessor — returns PdfField | undefined
const field = form.getField('myField');
if (field !== undefined) {
  console.log(field.fieldType, field.getFullName());
}

// All fields
const allFields = form.getFields();
```

---

## Setting field values

```ts
// Text
form.getTextField('name').setText('Jane Doe');

// Checkbox
form.getCheckbox('subscribe').check();
form.getCheckbox('subscribe').uncheck();

// Radio group — pass the export value of the option to select
form.getRadioGroup('payment').select('credit-card');

// Dropdown — pass the display text of the option
form.getDropdown('country').select('Canada');

// Listbox — single selection (or multiple if multiselect is enabled)
form.getListbox('interests').select(['music', 'travel']);

// Button — set an image (for image buttons)
const image = await doc.embedPng(pngBytes);
form.getButton('logo').setImage(image);
```

### Bulk fill

Fill multiple fields in one call using a plain object:

```ts
form.fill({
  'customer.name':     'Jane Doe',
  'customer.email':    'jane@example.com',
  'address.country':   'Canada',
  'terms.agree':       true,
});
```

Values are coerced by field type: `string` values are applied to text,
dropdown, listbox, and radio fields; `boolean` values are applied to
checkboxes.

---

## Flattening

Flattening converts an interactive form to static page content. After
flattening, field widgets are no longer interactive — their appearance
streams become ordinary page content.

```ts
// Fill then flatten
form.getTextField('name').setText('Jane Doe');
form.getCheckbox('agree').check();
form.flatten();

const flatBytes = await doc.save();
```

`flatten()` internally:

1. Calls `generateAppearance()` on every field to ensure all fields have
   up-to-date appearance streams.
2. Clears the `/Fields` array in the `/AcroForm` dictionary so the document
   is no longer interactive.
3. Removes the `/NeedAppearances` flag.

---

## Creating fields programmatically

Use the `createTextField()`, `createCheckbox()`, and similar methods on
`PdfForm` to add new fields to an existing document:

```ts
const page0 = 0; // zero-based page index

// Text field at [x1, y1, x2, y2] in page points
const nameField = form.createTextField(
  'recipient.name',  // field name
  page0,
  [50, 700, 250, 720],
);
nameField.setText('Default value');
nameField.setFontSize(12);

// Checkbox
const agreeBox = form.createCheckbox('terms.agree', page0, [50, 680, 65, 695]);
agreeBox.check();

// Dropdown with option list
const dropdown = form.createDropdown(
  'country',
  page0,
  [50, 650, 200, 668],
  ['Canada', 'France', 'Germany', 'Japan', 'United States'],
);
dropdown.select('Canada');
```

### `addToPage()`

`addToPage(page)` registers the field's widget annotation on a page — the
widget rectangle is the one given at creation time:

```ts
const field = form.createTextField('notes', 0, [50, 500, 400, 560]);
field.setMultiline(true);
field.addToPage(doc.getPage(0));
```

---

## Custom appearance providers

By default, `modern-pdf-lib` generates standard appearance streams for all
field types using the font and size from the field's `/DA` (default appearance)
string (`field.generateAppearance()` does this on demand, and `flatten()` /
`save()` call it automatically).

The per-type appearance generators are also exported directly, so you can
build a custom `/AP /N` stream from typed options:

```ts
import { generateTextAppearance, generateCheckboxAppearance } from 'modern-pdf-lib';
import type { TextAppearanceOptions } from 'modern-pdf-lib';

const stream = generateTextAppearance({
  value: 'Jane Doe',
  rect: [50, 700, 250, 720],
  fontName: 'Helv',
  fontSize: 0,        // 0 = auto-size to fit
  alignment: 0,       // 0 = left, 1 = center, 2 = right
});
// stream is a PdfStream — assign it as the widget's /AP /N entry
```

`AppearanceProviderFor<T>` is a type alias keyed by the field-type string,
for typing your own generator functions:

```ts
import type { AppearanceProviderFor } from 'modern-pdf-lib';

const myTextProvider: AppearanceProviderFor<'text'> = (opts) => {
  // opts: TextAppearanceOptions — return a PdfStream
  return generateTextAppearance({ ...opts, fontName: 'Cour' });
};
```

---

## Exporting field values

Individual fields can be marked as exported or non-exported. Non-exported
fields are excluded when the browser or PDF viewer submits the form:

```ts
const field = form.getTextField('internal-notes');
field.isExported();           // boolean
field.disableExporting();     // sets the NoExport flag
field.enableExporting();      // clears the NoExport flag
```

---

## XFA handling

Some older PDF forms use XFA (XML Forms Architecture) alongside or instead of
AcroForm. XFA causes PDF viewers to use an entirely different rendering engine
that ignores the AcroForm fields.

```ts
// Check for XFA
if (form.hasXFA()) {
  console.warn('This form uses XFA — deleting to force AcroForm rendering.');
  form.deleteXFA();
  // deleteXFA() also sets /NeedAppearances to true so the viewer
  // knows it must regenerate appearances for the AcroForm fields.
}
```

After `deleteXFA()`, the document behaves as a standard AcroForm document.

---

## Field properties reference

### `PdfTextField`

| Method | Description |
|---|---|
| `getText()` | Get the current text value |
| `setText(v)` | Set the text value |
| `setMaxLength(n)` | Set `/MaxLen` |
| `setMultiline(b)` | Enable/disable multiline (`Multiline` flag) |
| `setPassword(b)` | Enable/disable password masking (`Password` flag) |
| `setFileSelect(b)` | Enable/disable file-select mode |
| `setFontSize(n)` | Set the font size in the `/DA` string |

### `PdfCheckboxField`

| Method | Description |
|---|---|
| `isChecked()` | Returns `true` if the checkbox is checked |
| `check()` | Set value to the on-state (`/Yes` or export value) |
| `uncheck()` | Set value to `/Off` |

### `PdfRadioGroup`

| Method | Description |
|---|---|
| `getSelected()` | Export value of the selected option |
| `select(value)` | Select the option with this export value |
| `getOptions()` | All export values in the group |

### `PdfDropdownField` / `PdfListboxField`

| Method | Description |
|---|---|
| `getSelected()` | Currently selected option display text |
| `select(text)` | Select by display text |
| `getOptions()` | All `{ display, value }` option pairs |
| `setOptions(opts)` | Replace the option list |

### `PdfButtonField`

| Method | Description |
|---|---|
| `setImage(image)` | Embed an image as the button face |
| `click()` | Simulate a click (triggers JavaScript if present) |

### Common (`PdfField` base class)

| Method | Description |
|---|---|
| `getName()` | Partial field name (`/T`) |
| `getFullName()` | Dot-separated fully qualified name |
| `fieldType` | Discriminant: `'text' \| 'checkbox' \| 'radio' \| …` |
| `isReadOnly()` | `ReadOnly` flag |
| `isRequired()` | `Required` flag |
| `isExported()` | Not set: exported; `NoExport` set: not exported |
| `enableExporting()` | Clear `NoExport` flag |
| `disableExporting()` | Set `NoExport` flag |
| `generateAppearance()` | Force appearance stream regeneration |
| `addToPage(page)` | Register the field's widget annotation on a page |
| `setValue(v)` | Generic setter (string or boolean) |

---

## JSON Schema → AcroForm (0.40)

`buildFormFromJsonSchema()` generates a complete fillable document from a
JSON-Schema-like description — one widget per property, with labels, layout,
and required-field flags:

```ts
import { buildFormFromJsonSchema } from 'modern-pdf-lib';

const { doc, fields } = buildFormFromJsonSchema({
  title: 'Contact Form',
  type: 'object',
  required: ['name'],
  properties: {
    name:    { type: 'string',  title: 'Full name' },
    agree:   { type: 'boolean', title: 'I agree to the terms' },
    country: { type: 'string',  enum: ['Canada', 'France', 'Japan'] },
  },
});

const bytes = await doc.save();
```

`string` properties become text fields, `boolean` becomes a checkbox, and
`enum` becomes a dropdown. See `SchemaFormOptions` for page size, margins,
and field-height control.

---

## Form JavaScript (sandboxed)

Acrobat form scripts (`AFNumber_Format`, `AFDate_FormatEx`, custom
calculation scripts) can be evaluated in a sandbox — no `eval`, no host
access — so calculated fields update when filling programmatically. The
evaluator lives in `src/form/jsEvaluator.ts` / `scriptSandbox.ts`, with
`AFNumber_Format`, `AFDate_FormatEx`, and `AFSpecial_Format` helpers
exported at the package root.
