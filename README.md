# q Professional

## Quick start

1. Open the **q Professional** activity bar panel and add a process (**Add Process**).
2. Run **Connect to Process** from the Command Palette (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>p</kbd>).
3. Open a `.q` file and press <kbd>ctrl</kbd>+<kbd>r</kbd> to query the current selection.

Use **Switch Query Mode** to change between Console, Grid, and Visualization output.

## Features

### Editor

- Syntax highlighting for **q** and **k**
- **q notebook** (`*.qnb`) with Console, Grid, and Visualization cell output
- Process tree grouped by tags
- Process Explorer for live server variables
- Query History

### Query modes

- **Console** — text output in an output channel (default)
- **Grid** — filter and sort tables in a webview ([ag-grid-community](https://www.ag-grid.com/) & [plotly](https://plotly.com/javascript/)); nanosecond timestamp precision
- **Visualization** — pivot and virtualize tables ([perspective](https://perspective.finos.org/)); millisecond timestamp precision

### Language server

Powered by [tree-sitter](https://tree-sitter.github.io/tree-sitter/). Works offline on local source files.

- **Linter** and **formatter**
- Rename symbol (<kbd>F2</kbd>)
- Go to definition (<kbd>F12</kbd>)
- Press **F12** on a script in `\l pricing.q` to open it using the connected local process’s directory or choose from matching workspace files.
- Type `\l pri` to complete a script filename. In qSQL, column navigation and rename follow top-level table copies such as `snapshot:trade`.
- F12, Shift+F12, and F2 also work on literal column lookups such as ``trade[`price]``. On a keyed table, a single symbol selects a row by key.
- Renaming a q or k script in Explorer offers to update matching `\l` paths. In qSQL, press **F2** on a column to rename its workspace declaration and uses in queries against that table.
- Go to references (<kbd>shift</kbd>+<kbd>F12</kbd>)
- Workspace symbol (<kbd>ctrl</kbd>+<kbd>T</kbd>)
- Document highlight and document symbol (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>O</kbd>)
- Completion for local identifiers, namespace members, process symbols and qSQL columns. Select a function suggestion to see its signature or built-in usage.
- Parameter-name inlay hints for literal arguments, including projected calls
- **Expand Selection** and **Shrink Selection** for nested q and k expressions
- Signature help, function hover and semantic highlights
- Comments immediately above a function appear in hover, completion details, and signature help. **Quick Fix** can correct a misspelled identifier when it has one close match in scope.
- **Show Call Hierarchy** on a function to explore incoming and outgoing calls across workspace files.

See the [changelog](https://github.com/jshinonome/vscode-q/blob/main/CHANGELOG.md).

## Configuration

- **User settings:** <kbd>ctrl</kbd>+<kbd>,</kbd>, then filter by `@ext:jshinonome.vscode-q`.
- **Workspace settings:** Command Palette → `Preferences: Open Workspace Settings`, then filter by `@ext:jshinonome.vscode-q`.

| configuration                               | type    | default value                          | description                                                                                        |
| ------------------------------------------- | ------- | -------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `q-lang-server.sourceFiles.includeGlob`     | array   | `["**/src/**/*.q","**/src/**/*.k"]`    | globs for source files to analyze                                                                  |
| `q-lang-server.sourceFiles.ignoreGlob`      | array   | `["**/build/**","**/node_modules/**"]` | globs to exclude from analysis                                                                     |
| `q-lang-server.trace.server`                | string  | `off`                                  | LSP trace level: `off`, `messages`, or `verbose`                                                   |
| `q-lang-server.executablePath`              | string  | `''`                                   | full path to qls in User Settings, including Remote User Settings for a remote window                |
| `q-processes.cfg.queryMode`                 | string  | `Console`                              | query mode: `Console`, `Grid`, or `Visualization`                                                  |
| `q-processes.cfg.queryGridDecimals`         | number  | `3`                                    | decimal places in Grid mode                                                                        |
| `q-discovery-server.cfg.refreshInterval`    | number  | `30`                                   | discovery server refresh interval (minutes)                                                        |
| `q-terminal.cfg.qBinary`                    | string  | `q`                                    | q executable name or full path                                                                     |
| `q-terminal.cfg.envPath`                    | string  | `''`                                   | environment file (relative or absolute path)                                                       |
| `q-process-explorer.cfg.prevQueryLimit`     | number  | `5`                                    | preview query limit in Process Explorer                                                            |
| `q-process-explorer.cfg.autoRefresh`        | boolean | `false`                                | auto-refresh Process Explorer                                                                      |
| `q-process-explorer.cfg.excludedNamespaces` | array   | `["q","Q","h","j","o","s"]`            | namespaces excluded from Process Explorer                                                          |
| `q-output.cfg.autoClear`                    | boolean | `false`                                | clear output before each query                                                                     |
| `q-output.cfg.ignoreNullReturn`             | boolean | `false`                                | suppress null returns in non-Console modes                                                         |
| `q-output.cfg.includeQuery`                 | boolean | `false`                                | include the query text in output                                                                   |
| `q-output.cfg.consoleSize`                  | string  | `'50 160'`                             | console size for table output                                                                      |
| `q-kuki.kukiRoot`                           | string  | `''`                                   | path to kuki root for additional built-in function analysis (defaults to `~/kuki` or `$KUKI_PATH`) |

**Export Processes** writes a JSON array of connection configurations. The suggested filename is `q-server-cfg.json`. **Import Processes** validates the entire file before saving. If the extension detects a damaged saved configuration, it keeps a backup when you next save. kuki configuration uses `kuki.json` ([schema](schemas/kuki.json)).

## Language server

The offline language server indexes q and k files matched by `q-lang-server.sourceFiles.includeGlob` and skips paths matched by `q-lang-server.sourceFiles.ignoreGlob`. In a multi-root workspace, set these in a folder’s `.vscode/settings.json` to override the workspace defaults for that folder. Changes take effect while the editor is running. Run **q-pro: Language Server Status** to see any invalid pattern and where it was configured.

In a qSQL query, press **F12** on a column to open its declaration in an indexed table literal. For example, `select price from trade` can lead directly to `price` in `trade:([]price:10 20)`. To improve parsing accuracy, add `;` to mark the end of a statement when needed.

### Installation

The extension finds `qls` on your `PATH` by default. You can also set `q-lang-server.executablePath` to the full binary path, for example when using a Python virtual environment. Install qls from [PyPI](https://pypi.org/project/q-lang-server/).

```bash
pip install q-lang-server
# or
uv tool install q-lang-server
```

Then reload the window (`Developer: Reload Window`). The same binary works with any LSP client (for example [chili-neovim](https://github.com/jshinonome/chili-neovim)).

### Linter and formatter directives

To format part of a q or k file, select one or more expressions and run **Format Selection** from the Command Palette.

- `// q-lang-server-ignore-linter` — ignore linter for the following block
- `// q-lang-server-ignore-formatter` — ignore formatter for the following block

## q Notebook

Files with the `.qnb` extension use the notebook feature. Output format follows the active query mode:

| Query mode    | Notebook output  |
| ------------- | ---------------- |
| Console       | notebook console |
| Grid          | notebook HTML    |
| Visualization | notebook HTML    |

Per-cell directives can override the global query mode: `// @console`, `// @grid`, `// @chart <type>`.

**Export Notebook as q Script** writes the q cells in order with a blank line between them. It preserves each cell’s source, including comments and commands such as `\d .desk`. Markdown cells and outputs are omitted.

Use `// @grid 5` on the first line to preview up to five rows. For a longer result, the table shows the first three and last two rows, their original row numbers and the number omitted. The default preview is ten rows.

Large saved outputs use lossless gzip compression and reopen offline. q source and Markdown stay readable in the `.qnb` file. The serializer considers text and JSON outputs of 32 KiB or more and keeps the compressed form when it saves at least 10% after Base64 encoding. Up to 256 MiB of original output per notebook can be stored this way. Additional outputs still save in the usual format.

To share with a reader that predates compression, turn off `q-notebook.cfg.compressOutputs` and resave the notebook with the updated extension.

### Charts

To draw a chart in any query mode, put the chart directive on the first line of the cell. The notebook validates the chart type before it sends the query.

```
// @chart lines
([] date: .z.D + til 10; price: 100?1.0)
```

Chart types include `lines`, `bar`, `scatter`, `histogram`, `heatmap` and `surface`. Select **Explore chart** on a saved preview to hover, zoom, pan, or toggle a series. **Close interactive chart** returns to the static image. Both views use the saved data and work offline.

New chart outputs store a shared axis once and save up to 10,000 plotted points across all series. Above that limit, line previews retain bucket endpoints and each series’ minimum and maximum. Large histograms count every finite returned value into common bins. Other chart types sample evenly across the result. The chart shows how many points or bins it saved. To inspect finer detail, narrow the q query and rerun the cell.

Optional directives (one per line, after the chart type):

| Directive  | Example              | Description                                |
| ---------- | -------------------- | ------------------------------------------ |
| `@height`  | `// @height 400`     | chart height in pixels (default 600)       |
| `@width`   | `// @width 900`      | chart width in pixels (default 800)        |
| `@title`   | `// @title my_chart` | chart title                                |
| `@barmode` | `// @barmode stack`  | bar/histogram mode: `group`, `stack`, etc. |

Limitations:

- the first non-numeric column is used as the label
- up to 10 numeric series in line, bar, and histogram charts
- up to 5 pairs of numeric columns in scatter charts

See [examples/chart.qnb](examples/chart.qnb) for full examples.

## Panels

Open the **q Professional** activity bar to access these views.

### Processes

Click a process to make it active. Tag groups organize the connections, and row labels distinguish the active process from other connected processes.

The tag icon indicates the environment.

- blue — `dev`, `development`
- orange — `qa`, `uat`, `compute`, `cgm`
- red — `prd`, `prod`

The header keeps **Unlimited Query** and **Unwrapped Query** together. A check mark shows which options are on. Unwrapped Query is available in Grid and Visualization modes. The **…** menu contains Import, Export, and Settings. Hover over a saved process to edit it or copy its label. Right-click to tag or delete it.

### q Explorer

The **q Explorer** header shows the active process. **Preview** reads up to the configured number of table rows, list items, or dictionary entries (five by default). **Query** runs the full expression with the current query settings. Function previews show the cached definition.

Use **Auto Refresh** to reload the object tree after each query. You can switch to another process and run a query while the first process is busy. Each connection runs one user query at a time. Hover over **Querying** to see the running queries and their process labels. **Abort Query and Disconnect** lets you choose which connection to close when several are busy. The **…** menu contains Disconnect and the editor query commands.

### Query History

Each row shows the query's first line, its destination, and elapsed time. Hover for the full query and timestamp. **Rerun on Original Process** sends it back to that destination.

### Discovery

Expand **Discovery** to configure an HTTP or HTTPS endpoint returning a list of `{host, port, label}` records. Refresh a server to populate Processes. Its row shows the last refresh time and offers **Retry Discovery** after a failure. Use **… → Reload Discovery Server Configuration** to reread the local list of servers. The TLS checkbox configures connections to the discovered q processes.

## Query modes

Run **Switch Query Mode** from the Command Palette to cycle modes, or set `q-processes.cfg.queryMode` in settings.

### Visualization

Powered by [perspective](https://perspective.finos.org/). Tables open in a webview. Other result types appear in the output channel. Table queries are limited to 10,000 rows by default. Click the **flame** icon in the Processes panel, or run **Toggle Unlimited Query**, to remove the limit.

K Datagrid displays timestamps in UTC with millisecond precision. Long columns support numeric charts and aggregates when all finite values fit within JavaScript’s safe integer range (±9,007,199,254,740,991). If a column contains a wider long, Visualization displays the entire column as decimal text to preserve every digit.

### Grid

Powered by [ag-grid-community](https://www.ag-grid.com/) and [plotly](https://plotly.com/javascript/). Tables are shown in a webview; other result types still appear in the output channel. Table queries are limited to 10,000 rows by default — use the **flame** icon or **Toggle Unlimited Query** to remove the limit. Grid supports nanosecond timestamp precision.

Choose **Grid**, **Chart**, or **Grid & Chart** in the toolbar. **Dense rows** fits more rows on screen. **Pin** keeps the displayed result open while the next query opens another grid.

![Full-width Grid toolbar with view controls on the left and Pin and CSV actions on the right](docs/images/grid-toolbar.png)

In a narrow editor, open **More** for settings and CSV actions.

![Compact Grid toolbar with Dense rows, Pin and More visible](docs/images/grid-toolbar-compact.png)

The footer shows the visible row count, column count, row limit, source process, execution time, last update and polling status. **Copy CSV** and **Download CSV** include all rows that pass the grid filters, in their current sort order. The chart plots the full query result.

Double-click a general-list cell or focus it and press **Enter** to inspect its contents. **Escape** goes back one level or closes the detail view. In **Settings**, choose chart axes or start polling the source process. Use **Pause** in the footer to stop polling.

### Console (default)

Writes results to an output channel. Set **Console Size for Output** (`q-output.cfg.consoleSize`) to control table formatting. For non-table output, use `system "c rows columns"` in q.

Use the Copilot `#qGrid` tool to run an agent query, show its result in the selected query mode, and return the result to the agent. The `#qQuery` tool returns results to the agent without opening a view. For the `q-processes.executeQuery` command, add `#qGrid` on a line by itself in the query to display the result; the marker is removed before the query is sent to q.

A labeled agent query uses the specified process independently of the process selected in the editor. Agent queries are disabled until you add a process to `q-processes.cfg.agentAllowedProcesses` in **User Settings**. Use its exact `tags,label` identifier, including the comma for an untagged process. Copilot tools require that identifier and show the query for confirmation. Use server-side read-only credentials for any process you enable.

## Commands

Find general commands under **q-pro** in the Command Palette (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>p</kbd>). Commands that act on a specific sidebar row are available on that row.

| Command                              | Description                                      |
| ------------------------------------ | ------------------------------------------------ |
| Connect to Process                   | connect to the selected process                  |
| Disconnect from Process              | disconnect from the active process               |
| Reveal Active Process                | show the active connection in the Processes view |
| Switch Query Mode                    | choose Console, Grid, or Visualization             |
| Toggle Unlimited Query               | remove the 10,000-row table limit                |
| Abort Query and Disconnect           | close the connection running the query           |
| Add / Edit / Delete Process          | manage process entries                           |
| Import / Export Processes            | load or save process configuration JSON                         |
| Edit Process Tags                    | assign tags to a process                         |
| Refresh Processes                    | reload the process list                          |
| Add / Edit / Delete Discovery Server | manage discovery endpoints                       |
| Reload Discovery Server Configuration          | reread the saved discovery endpoints             |
| Refresh q Explorer                   | reload variables from the active process         |
| Toggle Auto Refresh                  | refresh Process Explorer after each query        |
| Preview                              | run a preview query on a Process Explorer item   |
| Insert Active Connection Label       | insert the active connection label at the cursor |
| Export Notebook as q Script          | save the notebook’s q cells as a `.q` file       |
| Run q File in Terminal               | start q with the selected file in a terminal     |
| Open Extension Settings              | show settings contributed by this extension      |
| Rerun on Original Process            | repeat a query on its recorded process           |

## Shortcuts

The default shortcuts apply in q editors. The two block shortcuts also work in k editors.

| Shortcut                                      | Action                        |
| --------------------------------------------- | ----------------------------- |
| <kbd>ctrl</kbd>+<kbd>q</kbd>                  | query current line            |
| <kbd>ctrl</kbd>+<kbd>r</kbd>                  | query selection               |
| <kbd>ctrl</kbd>+<kbd>e</kbd>                  | query block                   |
| <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>q</kbd> | send current line to terminal |
| <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>r</kbd> | send selection to terminal    |
| <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>e</kbd> | send block to terminal        |

With the cursor inside a function, **Query Current Block** and **Send Current Block to Terminal** run the complete function definition. Inside a namespace such as `\d .book`, they run just that statement in `.book` and restore the process’s previous namespace, including when the statement raises an error. Both commands preserve the source dialect and line breaks in multiline blocks.

To customize shortcuts:

1. <kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>p</kbd> → **Preferences: Open Keyboard Shortcuts**
2. Search for `q-pro`

## Tips

### Enable auto-scrolling for the output channel

1. <kbd>ctrl</kbd>+<kbd>,</kbd> → disable **Output › Smart Scroll**.
2. Click the lock icon at the top-right of the output channel to enable auto-scrolling.

### Disable word wrap in q Console output

Command Palette → **Preferences: Open User Settings (JSON)**, then add:

```json
"[q-console]": {
    "editor.wordWrap": "off"
}
```

### Highlight ATTENTION and TODO comments

Command Palette → **Preferences: Open User Settings (JSON)**, then add:

```json
"editor.tokenColorCustomizations": {
    "textMateRules": [
        {
            "scope": "comment.line.attention",
            "settings": {
                "fontStyle": "italic",
                "foreground": "#B71C1C"
            }
        },
        {
            "scope": "comment.line.todo",
            "settings": {
                "fontStyle": "italic",
                "foreground": "#2E7D32"
            }
        }
    ]
}
```

### Special connection comment

Evaluating a comment line like `/<=> quant,prod,local-1800` connects to the process labeled `quant,prod,local-1800`. Use **Insert Active Connection Label** to insert the label of the currently active connection.
