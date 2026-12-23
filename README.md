# Picnic

Tables for the terminal, for [Idyll](https://github.com/idyll-org/Idyll). It
draws borders, aligns text, colours cells, and wraps content to fit a width.

This package is a port of Rust's
[`comfy-table`](https://github.com/nukesor/comfy-table) 8.0.0. It lays tables
out and draws them character for character as the crate does. Colours are
written with the same escape sequences as crossterm 0.29, which the crate uses.

## AI disclosure

Picnic is written with AI coding agents: Anthropic's Claude, through Claude
Code. Most of the code, the tests, the documentation and the commit messages in
this repository were written by an agent, under the direction of the project's
author, who decides the design and what goes in. Read it, and rely on it, with
that in mind.

## Install

In `Idyll.toml`:

```toml
[dependencies]
Picnic = { git = "https://github.com/idyll-org/Picnic", branch = "main" }
```

## Use

```idris
use Std.Collections.Vector as V
use Picnic.*

main : () -> () ! Eff
main u =
  let
    t0 = loadStyle (withRoundedCorners utf8Full) table
    t1 = setWidth 40 (setContentArrangement Dynamic t0)
    t2 = setHeader (rowOf (V.fromList #["Name", "Role", "Notes"])) t1
    t3 = addRow (rowOf (V.fromList #["Ada", "Engineer", "Wrote the first published program"])) t2
    grace =
      row (V.fromList #[cell "Grace", cell "Admiral", setAlignment CellAlignment.Right (cell "Found a moth")])
    t4 = updateColumn 1 (setConstraint (UpperBoundary (Fixed 10))) (addRow grace t3)
  in putStrLn (render t4)
```

```text
╭───────┬──────────┬───────────────────╮
│ Name  ┆ Role     ┆ Notes             │
╞═══════╪══════════╪═══════════════════╡
│ Ada   ┆ Engineer ┆ Wrote the first   │
│       ┆          ┆ published program │
├╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌┼╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌╌┤
│ Grace ┆ Admiral  ┆      Found a moth │
╰───────┴──────────┴───────────────────╯
```

The crate changes a table in place. Here every function returns a new table,
taking the table last. (Idyll's `|>` takes only functions that use their
argument exactly once, which a record update does not promise, so the steps
are written as nested calls or a run of `let`s.)

Lists of rows, cells, texts and constraints are `Vector`s
(`Std.Collections.Vector`).

### Tables

- Start from `table`, which is empty and drawn with `asciiFull`.
- Add content with `setHeader`, `addRow`, `addRows`, `addRowIf` and
  `addRowsIf`. Columns are created as rows need them.
- Draw with `render`, which joins the lines with newlines, or with `lines`.
  `trimFmt` renders without trailing spaces.
- Configure with:
  - `setWidth`;
  - `setContentArrangement` with `Disabled`, `Dynamic` or `DynamicFullWidth`;
  - `setDelimiter`, the character long lines may be split at;
  - `setTruncationIndicator`, which is `…` by default.
- Query with `rowCount`, `isEmpty`, `columnCount`, `columnMaxContentWidths`,
  `getRow`, `getColumn`, `columnCells` and `columnCellsWithHeader`.
- Change existing parts with `updateRow k f`, `updateColumn k f` and
  `setConstraints (V.fromList #[..])`.

The crate reads the terminal to find out whether to style a table and how wide
it is. This port does neither:

- a table is only as wide as `setWidth` says, and without a width it is laid
  out as if arrangement were `Disabled`;
- colours and attributes are written only after `enforceStyling`, and
  `setStyleTextOnly` keeps them off the padding.

### Rows, cells and columns

- **Rows:** `row cells` or `rowOf texts`; change them with `addCell` and
  `setMaxHeight n`. A row with a maximum height cuts its cells short and ends
  them with the truncation indicator.
- **Cells:** `cell text`, where a newline starts a new line. Change them with:
  - `setAlignment` (`CellAlignment.Left`, `CellAlignment.Right` or
    `CellAlignment.Center`);
  - `setCellDelimiter`;
  - `setFg` and `setBg` with a `Color`: the named colours, `Rgb r g b` or
    `AnsiValue n`;
  - `addAttribute` and `addAttributes` with an `Attribute`, such as
    `Attribute.Bold`.
- **Columns** are changed through `updateColumn` with:
  - `setPadding (left, right)`;
  - `setColumnDelimiter`;
  - `setCellAlignment`;
  - `setConstraint` and `removeConstraint`.

A constraint is one of `Hidden`, `ContentWidth`, `Absolute w`,
`LowerBoundary w`, `UpperBoundary w` or `Boundaries lower upper`, where `w` is
`Fixed n` or `Percentage p` of the table's width.

### Styles

The presets are:

- `asciiFull`, `asciiFullCondensed`, `asciiNoBorders`, `asciiBordersOnly`,
  `asciiBordersOnlyCondensed`, `asciiHorizontalOnly` and `asciiMarkdown`;
- `utf8Full`, `utf8FullCondensed`, `utf8NoBorders`, `utf8BordersOnly` and
  `utf8HorizontalOnly`;
- `nothing`, which draws no lines.

`withRoundedCorners` and `withSolidInnerBorders` change a preset.

A `TableStyle` is a record of six lines: `topBorder`, `headerLines`,
`headerSeparator`, `contentLines`, `rowSeparator` and `bottomBorder`. Build
lines with `lineStyle`, `noLine`, `contentLineStyle` and `noContentLine`, and
change one part of a line with `setLineLeft`, `setLineFill`,
`setLineJunction` and `setLineRight`, or `setContentLeft`,
`setContentJunction` and `setContentRight` (the two kinds of line share field
names, so these stand in for record updates). Change a `TableStyle` with
record updates, `{ s | rowSeparator = noLine }`. Then pass the result to
`loadStyle`, or change the current style with `modifyStyle`.

Because constructor names clash, `Attribute` and `CellAlignment`
constructors are not exported unqualified: write `Attribute.Bold` and
`CellAlignment.Left` (a bare `Left` and `Right` would collide with
`Either`'s).

## How it's made

The modules in `src/` are hand translations of the crate's layout, splitting,
formatting and border drawing. Text widths come from
[UnicodeWidth](https://github.com/idyll-org/UnicodeWidth) and graphemes
from [UnicodeSegmentation](https://github.com/idyll-org/UnicodeSegmentation),
which port the same crate versions that comfy-table 8.0.0 uses.

**`src/Cases.idl`** holds 1,000 random tables. Each one records the steps that
build it and what the crate draws for it. The tables cover every preset and
arrangement, as well as:

- constraints, padding, delimiters and alignment;
- colours and attributes;
- row heights with truncation;
- wide, combining and emoji text.

`idyll test` builds every table and checks that it is drawn byte for byte as
the crate drew it, on Glade; the same check passes on Silo.

Run `scripts/generate.sh` to regenerate; it needs a Rust toolchain.

## Licence

MIT, like comfy-table and crossterm: see [LICENSE](LICENSE),
[LICENSE-crossterm](LICENSE-crossterm) and [COPYRIGHT](COPYRIGHT).
