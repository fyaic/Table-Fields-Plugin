# Table Fields — Engineering

> How typed, interactive columns are layered onto a plain Markdown pipe table without ever leaving
> plain Markdown. Single-file plugin (`main.js`), plain JS, no build step.

**English** · [中文](ENGINEERING.zh-CN.md) — [‹ User README](README.md)

## Architecture

```mermaid
flowchart TD
    MD["📄 Markdown note<br/>(source of truth)<br/>pipe table + &lt;!-- table-fields --&gt; config comment"]

    MD --> PARSE["Parse layer<br/>findSmartTables · parseConfigBlock<br/>getCellRanges"]

    PARSE --> RV["Reading view<br/>registerMarkdownPostProcessor<br/>→ enhanceTables()"]
    PARSE --> LP["Live Preview<br/>requireApiVersion(1.5.0)"]
    PARSE --> SM["Source mode<br/>editorLivePreviewField guard<br/>→ no-op, raw Markdown"]

    RV --> CELLS["Interactive / formatted cells<br/>checkbox · select · date · currency · percentage"]
    LP --> LEGACY["Obsidian &lt; 1.5<br/>SmartTableWidget"]
    LEGACY --> CELLS
    LP --> NATIVE["Obsidian table editor<br/>NativeTableFields"]
    NATIVE --> CELLS
    NATIVE --> MENU["Header menu<br/>editor-menu → showColumnMenu()"]

    CELLS -->|"toggle / pick"| WB["Write-back<br/>editor.setLine · vault.process · view.dispatch"]
    MENU -->|"set type"| WCFG["Rewrite config comment<br/>serializeConfig()"]

    WB --> MD
    WCFG --> MD
```

The Markdown note is the **single source of truth**. Nothing is stored outside it — configuration
lives in an HTML comment directly above each table, and every edit is written straight back into the
pipe table. Live Preview and Reading view share the same column definitions.

## How the features work

### Config as an adjacent HTML comment
Each smart table is declared by a `<!-- table-fields id="…" v="1" cols: … -->` comment immediately
above the pipe table. `findSmartTables()` scans the doc for these, pairs each with the table below
it (skipping blank lines), and records the comment's line span, the header line, and the last data
row. `parseConfigBlock()` turns the comment body into `{ id, version, cols[] }`. A table with **no**
comment is never touched.

### Reading view — markdown post-processor
`registerMarkdownPostProcessor` fires per rendered block. `enhanceTables()` calls
`ctx.getSectionInfo(el)` to recover the table's **source line range**, matches the config, then
enhances typed cells with `enhanceCell`. It skips Live Preview tables.

### Live Preview — native table editor
On Obsidian 1.5 and later the plugin registers the native editor extension. Older versions
keep the existing `smartTableField` and `SmartTableWidget`. Both paths share the field renderer
and the column type menu.

`nativeTableField` maps header lines to column definitions. Its block decoration hides only the
config comment and reveals it when selected. Source mode gets no decorations or controls.

`NativeTableFields` attaches fields to inactive cells inside Obsidian's `.cm-table-widget`.
The native cell editor keeps focus, selection, text input and table commands. The view plugin
refreshes fields after document or viewport changes and observes asynchronous table redraws.
If no matching native table is present, it leaves the editor alone.

### Write-back
When a control changes, `tableAt` resolves the current header line. `rowCells` uses the row's
current index and `getCellRanges` to locate the source cell. The plugin checks the column type
and old value before dispatching a change. Reading view uses the active editor's `setLine`
or falls back to `vault.process`. Empty checkbox cells are written only when toggled.

### Column types
`columnsFor` matches types by header name after a column move. Use distinct names for typed
columns. A rename can fall back to position if the column count matches and the old name is gone.
Structural commands leave the config comment untouched. Right-clicking a configured header
adds **Table Fields: Column type** to Obsidian's `editor-menu`. Choosing a type rewrites the
comment with `serializeConfig` in the current column order.

### The "mark table" command
`markTableAsSmart()` finds the table around the cursor, infers each column's type from a sample row
(`inferType`: checkbox / date / percentage / currency / text), and inserts a ready-made config
comment.

## Key modules (all in `main.js`)

| Symbol | Responsibility |
| --- | --- |
| `parseConfigBlock` / `serializeConfig` | Parse ⇄ serialize the `<!-- table-fields … -->` comment |
| `findConfigForTable` / `findSmartTables` | Locate config for a table (reading view / whole-doc scan) |
| `getCellRanges` | Character offsets of each cell (between pipes) — the basis of write-back |
| `enhanceTables` / `enhanceCell` | Reading-view rendering + controls |
| `nativeTableField` / `tableState` | Index headers and fold configuration comments |
| `NativeTableFields` / `enhanceLiveCell` | Add controls to native Live Preview tables |
| `tableAt` / `rowCells` | Resolve source positions for the current table and row |
| `MarkdownSmartTablesPlugin` | `onload`: registers post-processor, editor extension, command |

## Extending it

For a new column type, update `enhanceCell`, `fieldDisplay`, `renderLiveField` and `showColumnMenu`.
Update `inferType` if it should be detected automatically. Leave row and column actions to Obsidian.

## Dev & build

- **No bundler.** `require("obsidian")` and `require("@codemirror/*")` resolve to Obsidian's bundled
  copies at runtime — never bundle your own copies or the CM6 classes won't match.
- Ship `main.js`, `manifest.json`, `styles.css`, `versions.json`.
- Syntax check: `node --check main.js`.

## Testing

Pure logic (config parsing, pipe-cell range replacement, load/wiring) is verified with an offline
Node harness that stubs the `obsidian` module — no Obsidian GUI needed. The CM6 Live Preview path
and the post-processor path are verified manually in Obsidian against the example note.

In Live Preview, edit a text cell on desktop and mobile. Run **Table: Add row below**,
edit the new row, toggle its checkbox and pick a dropdown value. Move the row, toggle again
and check that only the intended cell changed. Move a column, change alignment and check
the header menu for both **Table** and **Table Fields: Column type**. Check the Markdown
in Source mode, then verify the controls in Reading view and Live Preview. Include an
unconfigured table next to the test table and confirm it stays unchanged.

On a pre-1.5 host, check that there is a single legacy widget and that its checkboxes,
dropdowns and header menu still work.
