# TXG Format Specification v1.0

## Overview

TXG (Text Graph) is a JSON-based file format that represents text as a spatial graph of characters. Each character carries its own coordinates, style, and directional links to neighboring characters, enabling smart text selection on rendered documents.

**Problem:** When selecting text on PDFs or images, selection follows pixel coordinates rather than logical text flow. Multi-column layouts, tables, and non-linear text arrangements break naive rectangular selection.

**Solution:** TXG encodes the logical reading order and spatial relationships as a navigable graph. A selection tool follows `next`/`before`/`up`/`down` links rather than raw coordinates, ensuring selection respects text flow regardless of layout complexity.

## Design Principles — Deterministic, No Guesswork

Traditional text selection on PDFs and images relies on heuristics:

- **Space detection:** Viewers measure pixel distance between glyphs and guess whether a space exists. Different viewers produce different results.
- **Column detection:** Viewers analyze coordinate clusters to infer column boundaries. Complex layouts (tables, sidebars, footnotes) break these heuristics regularly.
- **Reading order:** Viewers sort text fragments by position and hope the result matches logical flow. It often doesn't.

TXG eliminates all of this. The format is **deterministic by design:**

- **No space guessing.** If a space exists, it is an explicit character node in the graph with its own ID and bounding box.
- **No column inference.** Reading order is encoded as `next`/`before` links between character nodes. The viewer never analyzes coordinates to determine flow — it follows edges.
- **No heuristic failures.** When a user selects text, the selection engine traverses graph edges. It is structurally impossible for the selection to jump to the wrong column or swallow spaces, because the graph enforces the correct path.

The file is the authority. The viewer is just a traversal engine.

## Source Agnostic

TXG is an output format. Any extraction tool can produce it:
- OCR engines (Tesseract, Google Vision, etc.)
- PDF text extraction (pdfminer, PyMuPDF, etc.)
- Manual annotation tools

The format does not prescribe how character data is obtained.

## File Extension

`.txg`

## Encoding

UTF-8 JSON.

## Top-Level Structure

A TXG file has four required top-level keys:

```json
{
  "txg": "1.0",
  "meta": {},
  "style": {},
  "divs": {},
  "pages": {}
}
```

| Key     | Type   | Required | Description                          |
|---------|--------|----------|--------------------------------------|
| `txg`   | string | yes      | Format version                       |
| `meta`  | object | yes      | File-level metadata                  |
| `style` | object | yes      | Document-level default styles        |
| `divs`  | object | yes      | Div definitions with optional style overrides |
| `pages` | object | yes      | Page definitions with dimensions and chars |

## `meta` Object

Required fields:

| Field     | Type   | Description                     |
|-----------|--------|---------------------------------|
| `source`      | string | Original source filename or URI                |
| `source_type` | string | MIME type of source file (e.g. `application/pdf`, `image/jpeg`). Optional — viewer may infer from extension. |
| `created`     | string | ISO 8601 creation timestamp                    |

Additional arbitrary key-value pairs allowed for producer-specific metadata.

```json
{
  "source": "annual-report.pdf",
  "created": "2026-07-05T12:00:00Z",
  "producer": "my-ocr-tool",
  "language": "en"
}
```

## `style` Object (Document-Level Defaults)

Defines the default style applied to all characters unless overridden at the div or character level.

| Field       | Type    | Description              |
|-------------|---------|--------------------------|
| `font`      | string  | Font family name         |
| `size`      | number  | Font size (in page units)|
| `bold`      | boolean | Bold                     |
| `italic`    | boolean | Italic                   |
| `underline` | boolean | Underline                |
| `color`     | string  | Hex color (e.g. `#000000`) |

All six fields are required at the document level to ensure every character has a fully resolved style.

```json
{
  "font": "Arial",
  "size": 12,
  "bold": false,
  "italic": false,
  "underline": false,
  "color": "#000000"
}
```

## `divs` Object

Flat grouping of characters. Each div maps to an HTML `<div>` when rendered. Keyed by div ID.

A div may optionally include a `style` object to override document-level defaults for all characters in that div.

```json
{
  "div-1": { "style": { "bold": true } },
  "div-2": { "style": { "font": "Courier" } },
  "div-3": {}
}
```

An empty object `{}` means the div exists but inherits all styles from the document level.

## `pages` Object

Keyed by page number (as string). Each page defines its dimensions, coordinate unit, and contains its own `chars` dictionary. This enables lazy loading — a renderer can load one page at a time.

### Page Fields

| Field    | Type   | Required | Description                              |
|----------|--------|----------|------------------------------------------|
| `width`  | number | yes      | Page width in declared unit              |
| `height` | number | yes      | Page height in declared unit             |
| `unit`   | string | yes      | Coordinate unit: `"px"`, `"pt"`, `"mm"` |
| `chars`  | object | yes      | Character graph for this page, keyed by character ID |

Different pages may use different units (e.g., a native PDF page in `pt` and a scanned page in `px`).

### `chars` Dictionary

The core of TXG. Each page contains a `chars` dictionary of characters keyed by globally unique character ID. This is the graph.

#### Character Fields

| Field    | Type             | Required | Description                                      |
|----------|------------------|----------|--------------------------------------------------|
| `char`   | string           | yes      | The character (single Unicode character or space) |
| `div`    | string           | yes      | Div ID this character belongs to                  |
| `bbox`   | array            | yes      | Bounding box: `[x1, y1, x2, y2]`                |
| `style`  | object           | no       | Character-level style overrides                   |
| `next`   | array or string  | no       | Next character(s) in reading order                |
| `before` | array or string  | no       | Previous character(s) in reading order            |
| `up`     | array            | no       | Character IDs of characters directly above        |
| `down`   | array            | no       | Character IDs of characters directly below        |

#### Bounding Box

`bbox` is `[x1, y1, x2, y2]` where:
- `(x1, y1)` = top-left corner
- `(x2, y2)` = bottom-right corner

Coordinates are in the unit declared by the page.

#### Directional Links — Implicit Sequential Default

To save space, `next`, `before`, `up`, and `down` are all **optional**. When omitted, implicit rules apply.

**`next` and `before` — implicit sequential order:**

- **Omitted `next`**: Next character is the next key in the page's `chars` dict (insertion order). E.g., if keys are `"c1", "c2", "c3"`, then `c1`'s implicit next is `c2`.
- **Omitted `before`**: Previous character is the previous key in the page's `chars` dict.
- **`"next": "END"`**: Last character in reading flow. No next character.
- **`"before": "START"`**: First character in reading flow. No previous character.
- **Explicit array** (e.g., `"next": ["c10"]` or `"next": ["c10", "c20"]`): Overrides implicit order. Use for non-sequential flow, branching, or cross-page links.

**`up` and `down`:**

- **Omitted or absent**: Vertical navigation not available. Marking up/down not possible.
- **Empty array `[]`**: Same as omitted.
- **Explicit array**: Character IDs of characters directly above/below.

**Summary table:**

| Field    | Omitted                | `"START"`/`"END"` | `[]`           | `["id"]`        | `["id1","id2"]`  |
|----------|------------------------|-------------------|----------------|-----------------|------------------|
| `next`   | implicit: next in dict | last character    | —              | explicit single | branching flow   |
| `before` | implicit: prev in dict | first character   | —              | explicit single | branching flow   |
| `up`     | no vertical link       | —                 | no vertical    | link to above   | multiple above   |
| `down`   | no vertical link       | —                 | no vertical    | link to below   | multiple below   |

Character IDs are globally unique across all pages. Links may reference characters on other pages (e.g., last character on page 1 has `next` pointing to first character on page 2). When following a cross-page link, the renderer loads the target page.

#### Example Characters

Minimal (sequential flow, no vertical links — most compact):
```json
{
  "c1": { "char": "H", "div": "div-1", "bbox": [100, 200, 112, 220], "before": "START" },
  "c2": { "char": "e", "div": "div-1", "bbox": [112, 200, 122, 220] },
  "c3": { "char": "y", "div": "div-1", "bbox": [122, 200, 132, 220], "next": "END" }
}
```

Explicit (non-sequential flow, vertical links, style override):
```json
{
  "c1": {
    "char": "H",
    "div": "div-1",
    "bbox": [100, 200, 112, 220],
    "style": { "color": "#FF0000" },
    "before": "START",
    "next": ["c2"],
    "down": ["c50"]
  }
}
```

## Style Cascade

Styles resolve in order: **document → div → character**. Each level only needs to specify overridden properties.

Resolution algorithm:
1. Start with full document-level `style` (all 6 fields)
2. Merge div's `style` over it (if div has `style`)
3. Merge character's `style` over result (if character has `style`)

Later values overwrite earlier ones for the same key.

### Example

Document style: `{ "font": "Arial", "size": 12, "bold": false, "italic": false, "underline": false, "color": "#000000" }`

Div `div-1` style: `{ "bold": true }`

Character `c1` style: `{ "color": "#FF0000" }`

Resolved style for `c1`: `{ "font": "Arial", "size": 12, "bold": true, "italic": false, "underline": false, "color": "#FF0000" }`

## Selection Behavior

When a user marks/drags over a rendered TXG document:

1. **Start:** Identify the character nearest to the start of the drag.
2. **Follow:** As the user extends the selection, follow `next` links to include subsequent characters.
3. **Branching:** When a character has multiple `next` IDs, choose the branch whose characters are closest to the user's current drag position/direction.
4. **Constraint:** Never select characters that are not reachable via the `next` chain from the start character. The graph is the authority on what is selectable.
5. **Reverse:** If the user drags backward, follow `before` links.
6. **Vertical:** `up`/`down` links enable line-based selection (e.g., shift+click to select full lines).

## Complete Example

```json
{
  "txg": "1.0",
  "meta": {
    "source": "example.pdf",
    "created": "2026-07-05T12:00:00Z"
  },
  "style": {
    "font": "Arial",
    "size": 12,
    "bold": false,
    "italic": false,
    "underline": false,
    "color": "#000000"
  },
  "divs": {
    "div-1": { "style": { "bold": true } },
    "div-2": {}
  },
  "pages": {
    "1": {
      "width": 612,
      "height": 792,
      "unit": "pt",
      "chars": {
        "c1": { "char": "H", "div": "div-1", "bbox": [72, 700, 84, 720], "before": "START", "down": ["c4"] },
        "c2": { "char": "i", "div": "div-1", "bbox": [84, 700, 90, 720], "down": ["c5"] },
        "c3": { "char": "!", "div": "div-1", "bbox": [90, 700, 96, 720], "down": ["c6"] },
        "c4": { "char": "B", "div": "div-2", "bbox": [72, 680, 84, 700], "up": ["c1"] },
        "c5": { "char": "y", "div": "div-2", "bbox": [84, 680, 96, 700], "up": ["c2"] },
        "c6": { "char": "e", "div": "div-2", "bbox": [96, 680, 106, 700], "next": "END", "up": ["c3"] }
      }
    }
  }
}
```

This encodes two words: "Hi!" (div-1, bold) and "Bye" (div-2, default style), on two lines of page 1.

## Viewer Architecture — Overlay Mode

TXG is designed to work as an **invisible text layer** on top of the original rendered document, similar to how PDF.js overlays selectable text on a PDF page canvas.

### How It Works

1. **Background layer:** The viewer renders the original source file (PDF, JPG, TIFF, etc.) using a native or built-in renderer (PDF.js for PDFs, `<img>` for images, etc.).
2. **Text overlay:** TXG character bounding boxes are positioned as invisible `<span>` elements absolutely on top of the rendered page.
3. **Selection:** When the user highlights text, the selection follows the TXG graph (`next`/`before` links), but visually appears over the original document. Clipboard content comes from TXG character data, not from the rendered image.

The `meta.source` and `meta.source_type` fields tell the viewer which file to render and how:

```json
{
  "meta": {
    "source": "annual-report.pdf",
    "source_type": "application/pdf"
  }
}
```

| `source_type`       | Viewer renders with         |
|---------------------|-----------------------------|
| `application/pdf`   | PDF.js or native PDF viewer |
| `image/jpeg`        | `<img>` element             |
| `image/png`         | `<img>` element             |
| `image/tiff`        | TIFF decoder / `<canvas>`   |

The original source file is **not embedded** in the TXG. The viewer receives two inputs: the `.txg` file and the original source file. This keeps TXG files small and avoids base64 bloat (33% size increase) or format-specific extraction logic.

### `meta.source_type` Field

| Field          | Type   | Required | Description                                      |
|----------------|--------|----------|--------------------------------------------------|
| `source_type`  | string | no       | MIME type of the original source file. When present, the viewer uses it to select the appropriate renderer. When absent, the viewer may infer type from the file extension in `source`. |

## TXGX — Packaged Distribution Format

For self-contained distribution, TXG supports an optional packaging format: **`.txgx`**. A `.txgx` file is a ZIP archive containing the TXG data and its source file(s) together.

### Structure

```
report.txgx
├── manifest.json
├── data.txg
└── source/
    └── annual-report.pdf
```

### `manifest.json`

```json
{
  "txgx": "1.0",
  "entry": "data.txg",
  "sources": {
    "annual-report.pdf": "source/annual-report.pdf"
  }
}
```

| Field     | Type   | Description                                                |
|-----------|--------|------------------------------------------------------------|
| `txgx`    | string | TXGX packaging version                                    |
| `entry`   | string | Path to the TXG file within the archive                    |
| `sources` | object | Map of original filenames to their paths within the archive |

### Design Rationale

- **TXG stays clean.** The core format carries only text graph data; packaging is a separate concern.
- **No conversion.** The original file is included as-is (PDF stays PDF, JPG stays JPG). No rendering to PNG or other intermediate formats.
- **Portability.** A `.txgx` file can be shared, emailed, or archived without worrying about broken file references.
- **ZIP-based.** Follows the same pattern as `.docx`, `.epub`, and `.jar` — standard tooling can inspect and extract contents.

A viewer that supports `.txgx` simply unzips, reads `manifest.json`, loads the TXG entry, and renders the source file(s) as background layers.

## Validation Rules

1. Character IDs must be globally unique across all pages.
2. Every character ID referenced in `next`/`before`/`up`/`down` (when explicit) must exist in some page's `chars`.
3. Every `div` referenced by a character must exist in `divs`.
4. Document-level `style` must contain all 6 required style fields.
5. `bbox` must be an array of exactly 4 numbers.
6. `char` must be exactly 1 Unicode character (including space).
7. `next`/`before` may be: omitted (implicit sequential), `"START"`/`"END"` (string sentinel), or an array of IDs.
8. `up`/`down` may be: omitted (no vertical link), empty array, or an array of IDs.
9. Each page must have `width`, `height`, `unit`, and `chars`.
10. The first character in the entire document should have `"before": "START"`. The last should have `"next": "END"`.
