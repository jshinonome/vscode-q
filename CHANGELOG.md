## 6.2.0

### q language server 2.1.0

- Bind an editor to a process to get completions, hovers, definitions and partition warnings for that connection, even when another process is active.
- Follow columns through qSQL projections with **F12** and **Shift+F12**. Rename an alias with **F2** without changing its source column.
- Keep editing while qls indexes the workspace in the background. Check progress and the running server version with **q-pro: Language Server Status**.
- Enable **Editor: Format On Type** to indent new lines and align closing brackets in q and k files.
- VS Code now warns when it finds an older or unrecognized server. To get these features, run `pip install --upgrade q-lang-server` and then **Developer: Reload Window**.

## 6.1.1

- Start with a runnable q query and a Grid screenshot on the Marketplace. Find detailed setup, authentication, notebook, agent and language server instructions in the linked guides.

## 6.1.0

### Editor and results

- Keep the editor’s query target at the top of the file. Switch modes quietly and turn off Unlimited Query or Unwrapped Query from the status bar.
- Grid and Visualization flag the previous result after a failed query. Grid confirms copies on the button and lets you switch chart rows from the footer when filters are active.
- Escape closes settings, menus and query previews and restores focus. Process Config enables Save after an edit and shows progress while saving.
- Refresh the extension logo and add light and dark SVG icons for `.q`, `.k` and `.qnb` files. Panel tabs now have distinct icons, and standard sidebar actions follow the VS Code icon theme.
- Visualization follows the VS Code theme, remembers settings and recent query layouts, and shows result details and a query preview in the footer.
- Notebook tables have sticky headers with q types, nested value inspection and a compact result summary. Copy saved rows as CSV or open them in a separate Grid without rerunning the query. Charts use Grid colors and q errors expand on demand.

- Grid sizes columns from a sample, shows filter icons on hover or focus and clears filters without resetting the layout. Cells briefly highlight after a copy or a polling update.
- Dim disconnected processes, use theme colors for sidebar states and shorten execution times. The active-process history filter hides repeated process names.
- Grid keeps **Copy CSV** one click away and groups downloads under its arrow. Right-click a column header for statistics, grouping and highlights. Shift-click a range to see selection statistics.
- Processes shows connected counts by tag. Explorer and Discovery keep details on hover. Repeated queries in History expand to individual execution times and durations.

### Connections and credentials

- Choose a saved profile, direct login or script from **Sign in with** in Process Config. The compact process and Discovery forms show the current storage method and put **Test connection** beside Save. Existing configuration formats and defaults are unchanged.
- Process and Discovery logins default to the legacy plaintext file format. Choose per-login prompting, session memory or VS Code SecretStorage instead. Legacy migration is opt-in. Existing secure passwords stay secure.
- Open **Manage Credentials** from Processes, Discovery or either configuration editor. Filter by storage or **Needs attention**, test logins, change shared passwords, revoke individual approvals, retry failed updates and optionally move selected file passwords to SecretStorage.
- Discovery Config now matches Process Config. Both editors link to credential management. Connected processes flag when a login change requires reconnection.
- Restore prior secure credentials if a configuration write fails. Retire tracked approvals from earlier script versions after successful replacement. Verify shared password changes once for all listed destinations.
- Connect and disconnect tag groups, see login and round-trip times, configure connection and query timeouts and optionally queue interactive queries per process.
- Test a connection for version and latency, diagnose failures and optionally reconnect after unexpected disconnections. The Processes sidebar adds per-process disconnect, favorites, duplication, a connected filter, environment colors and elapsed query times.

### Queries and analysis

- Run parameterized queries and compare results across multiple processes. Grid adds optional local pin restoration, grouping and aggregation, q table copy and display formats.
- Bind open q and k documents to a process and see the query target and duration in the editor. Optional confirmations cover suspected production writes and large unlimited results.
- Search Explorer columns, inspect schema changes, copy symbols, generate qSQL and request row counts or partitions.
- Browse Query History by date, filter by process and compare run times. Name, organize, export and import favorite queries.
- Compare pinned Grids by key, freeze and highlight columns, inspect filtered column statistics, reset layouts and export Excel workbooks. Grid also restores recent layouts, copies selected ranges and can apply its filters and sorting to charts.

### Fixes

- A wrapped q error now cancels queued queries on the same connection. A table that arrives after switching to Console appears there as a preview without running the query again.
- Grid and Visualization preserve positive and negative infinity separately from null. **Copy rows as q** preserves typed nulls and infinities.
- Grid follows theme changes while open. A delayed clipboard confirmation or configuration save no longer affects a newer result or editor.

## 6.0.2

- **Create Authentication Script** and **Import Authentication Script** now register providers in the vscode-q config folder, avoiding errors when VS Code refuses to write User Settings. Import saves a private copy of the script and its local JavaScript imports. Choose **Open Copy** to edit the file that runs. Existing User Settings providers still work.

## 6.0.1

- Create or import a JavaScript authentication script in Process Config. Test a company sign-in, remember the login password in VS Code SecretStorage and reuse expiring tokens on reconnect. The previous authentication extension has been retired. Edit existing custom-auth processes to select a replacement method.
- The qls 2.0.2 release workflow downloads the wheels before setting up uv, uses Node.js 24 and skips dependency caching during publication.

## 6.0.0

- Visualization preserves wide long identifiers, loads q character columns, and formats UTC timestamps and split columns correctly. Grid retains row-number sorting across different query schemas and loads nested table rows one page at a time. Process Config preserves re-entered legacy tags and restores the generated label when a custom label is cleared.

- Run Block keeps the q process or terminal selected when you invoke it. Editing or closing the source document, closing the terminal, or reconnecting the target process during lookup discards the pending block. qls checks the requested document version before returning executable code.

- Unwrapped queries retain kdb+ vector types, including for empty vectors. Dictionaries with a key named `constructor` display in the grid, and raw strings beginning with `3RR0R` display as query results.
- Grid CSV exports preserve both columns when a result contains `i`. The generated column is labeled `row index`, byte cells use two hexadecimal digits, and opening a filtered or sorted cell shows its original row number.

- Process Explorer previews and queries use the latest available partition for tables partitioned by date, month, year or integer. The preview row limit applies within that partition. Refreshes send qls each table’s columns without declaring those names as global variables.
- Run Block steps between statements on the same line, skips block comments, and seeks directly to the cursor’s line in large files. Unsaved q and k documents support formatting and block execution. Send Selection to Terminal preserves the source dialect and multiline expressions.
- Run File in Terminal supports paths with spaces and per-folder terminal settings. Absolute process preload paths work without an open folder. Relative preload paths are searched in workspace order. Process configuration imports validate all entries before saving and accept older string ports.
- Set `q-lang-server.executablePath` in User Settings to choose a qls binary. The extension replays live process metadata after a language server restart.
- qls reuses line offsets during bulk edits, warns about repeated named function parameters and preserves adjacent typed literals when formatting subtraction.

- Large text and JSON notebook outputs use lossless gzip compression on save. Disable `q-notebook.cfg.compressOutputs` to write plain output data.

- Notebook tables render hexadecimal bytes and vector cells, and newly saved numeric columns preserve q nulls and infinities. Identical q and fallback JSON outputs share one copy on disk. A query that finishes after its cell is deleted or its notebook closes discards the result.

- Explore saved notebook charts offline with hover, zoom and pan. New chart outputs share repeated axes and limit large results to a preview of up to 10,000 plotted points.

- qls warns when the first qSQL `where` condition on a known partitioned table filters rows before selecting partitions. It uses the connected process’s partition field and refreshes the warning when you switch processes.
- Notebook export preserves q source, including namespace commands. Run All skips removed cells and stops submitting cells after the notebook closes. Chart directives are checked before sending the query. Notebook tables retain timestamp nanoseconds and display typed temporal nulls.
- The q Console highlights process names, timings, query and result boundaries, and error stack frames. Truncated values no longer affect the highlighting of subsequent output.
- Update qls to 2.0.1 and the jkdb connection driver to 2.0.1. The qls 2.0.1 release includes the document outline module omitted from the 2.0.0 source tag.
- Edit process tags as removable badges. Their order sets the folder path in the Processes sidebar.

- Run queries concurrently on different q processes. Labeled agent queries and notebook runs keep their original target when the editor switches connections.
- Run Block preserves physical newlines and follows explicit `q)` and `k)` modes across statements on the same line. Escaped quotes and slash characters stay inside strings. Multiline strings from CRLF files have the same bytes as when loaded by native q.
- K signature help and parameter hints follow physical newlines inside bracket calls, including empty projection slots. Nested calls show the signature for the argument list containing the cursor.
- Workspace indexing reads UTF-8 and BOM-marked UTF-16 scripts with the same coordinates as editor buffers. Replacing a script with undecodable data clears its stale definitions.
- Semantic highlighting supports visible ranges and token deltas. Editing an incomplete q or k file produces the same outline as reopening it.
- Completion offers namespaces after `\d ` and columns after a qSQL clause keyword when the source table is known.
- Switching directly between `\d` namespaces works with formatting, navigation, and diagnostics in q and k. A bare `\d` reports the current namespace without a syntax diagnostic. Reachability diagnostics distinguish a direct `exit` call from passing `exit` as a function or using it in an alternate branch.
- Workspace symbol search ranks exact names and namespace members before partial matches. Go to Definition and parameter hints look up globals by declaring file. Standalone clients can configure source include and ignore patterns independently.
- qSQL built-in usage retains commas in examples. Offline analysis recognizes documented globals such as `.Q.K`, and table copies with a comment before the assignment operator keep their source columns.

- qSQL column hovers and completions show types from literal table declarations while offline, including typed empty columns such as `` `timestamp$() ``. Completion after `where ` finds tables and copies declared earlier in the same file.
- qls recognizes qSQL row limits and ordering such as `select[n;>qty]`. Navigation and rename distinguish the limit variable from the sort column. Dictionary diagnostics distinguish an adjacent subtraction from a vector of signed atoms.
- Multi-cursor selections and other position lookups reuse a line index for the current open document. CRLF and UTF-16 ranges use the same character boundaries as incremental edits.
- Fold multiline q and k expressions, namespace sections, consecutive comments and script loads from the editor gutter.
- The k formatter preserves physical lines inside expressions, including lists, function bodies and long symbol vectors. The q formatter keeps comments inside parameter lists and after an explicit return, and measures formatted spacing when wrapping calls and lists. Long symbol lists following an expression such as `count` wrap in a single formatting pass.
- Formatting preserves arguments and empty projection slots when a comment touches a call bracket. In k calls, it preserves line breaks that separate arguments. Comments around a dictionary’s `!`, on qSQL clauses, and before `if`, `do`, or `while` conditions also survive formatting.
- Formatting preserves the difference between `12:00:00-00:30:00` (subtraction) and `12:00:00 -00:30:00` (a vector). Inline comments in list and table literals keep subsequent items, columns, and closing delimiters on separate lines.
- Formatting preserves function return values, including when the final expression has a trailing semicolon or comment. Format Document and Format Selection both format namespace blocks, preserve ignored statements and CRLF line endings, and return zero edits for already formatted code.
- Go to Definition, Find References, and Rename recognize literal symbol lookups on tables and their copies. Renaming a column preserves the backtick and leaves keyed-table row keys intact.
- F12, Find References, and F2 follow top-level table copies such as `snapshot:trade` to the column declaration in effect when the copy was made. Column rename declines queries whose table source is uncertain.
- Completion inside a literal `\l` path suggests q and k scripts. Paths distinguish duplicate filenames and use the connected local process’s working directory when available.

- F2 renames columns declared in workspace table literals and updates qSQL references to the same table, including keyed columns and `update` targets.
- Renaming or moving a q or k script in VS Code offers corresponding edits to literal `\l` paths that resolve uniquely.

- qls shows comments immediately above a function in hover, completion details, and signature help, including through aliases and projections.
- Quick Fix suggests a spelling correction when an unknown identifier has one close match in scope.
- Go to Definition opens literal `\l` script paths. For relative paths, VS Code uses the connected local q process’s current directory when available and offers workspace matches otherwise.

- qls shows parameter-name inlay hints on literal arguments of known bracket calls and projections. Expand Selection follows q and k syntax through nested calls, expressions, and functions.

- Rename preserves table column names when renaming an input vector, including key columns and qualified vectors.
- Unused-local diagnostics follow function scope when a global shares the same name.
- Outline groups declarations by namespace and nests locals under their functions.

- Go to Definition finds possible global writes inside functions, including across files. Indexed assignment now counts index expressions such as `i` in `xs[i]:v` as reads when checking for unused parameters and unknown names.
- Signature help, hover, and completion details show the remaining parameters of q and k projections, including chained projections.

- Add incoming and outgoing Call Hierarchy for direct q and k function calls across workspace files.
- Completion follows the active namespace and supports dotted prefixes. Function hover and completion details show implicit and explicit signatures, and built-in completions include usage.
- Query Block and Send Block to Terminal run the statement under the cursor in its source namespace and restore the caller’s namespace afterward. Both commands recognize namespace changes in CRLF files.
- Signature help appears as soon as you type the opening bracket of a known function and advances as you type argument separators. Functions such as `{x*y}` show their implicit parameters.
- Go to Definition, Find References, Rename, and diagnostics follow successive `\d` commands. A function in a named namespace now reports a missing global even when the root has a variable with the same name.
- Unused-variable diagnostics and parameter highlighting follow qSQL column precedence and update when a workspace or process table’s columns change.
- Go to Definition and document highlights respect function scope. Find References honors the editor’s option to exclude declarations.
- qls refreshes diagnostics in affected open files when global names appear or disappear in the workspace or the connected process.
- Add Quick Fixes for missing semicolons and unused q parameters. Hover shows workspace function signatures and locations, plus source tables and available kdb+ types for qSQL columns.
- qls accepts incremental editor changes and reuses the cached syntax tree for ranged edits.

- Add **Format Selection** for q and k, including expressions inside functions.
- qls resolves rename and reference requests by function scope and namespace, preserves the backtick on qualified symbol literals, and leaves known qSQL columns intact during variable renames. Rename reports a conflict if the new name would refer to another binding.
- qls honors each workspace folder’s source globs, skips excluded directory trees during indexing, and updates the index when settings, folders, or files change. **q: Language Server Status** reports invalid patterns and their scope. Open buffers keep their unsaved contents.
- Go to Definition on a qSQL column opens its declaration in a workspace table literal, including key columns. Find References works from either the declaration or a query and finds reads of that table’s column across files.
- Signature help follows function scope and namespaces. Calls through an unknown function parameter no longer show hints from a same-named global.
- Workspace references and rename skip syntax trees that do not mention the requested name.
- Completion suggests parameters and locals from the innermost function. In qSQL, columns of the named source table appear first, using Process Explorer metadata or table literals in the workspace.
- qls reuses the previous syntax tree when editing q and k documents to reduce the time to diagnostics.
- qls reuses lint analysis for unchanged functions in open files and skips redundant indexing during workspace rescans and process refreshes.

## 5.2.0

- Reorganize the Grid toolbar, show result statistics in the footer, and retain filters and chart settings when refreshing compatible results. Polling follows the connection that produced the result.
- Simplify the sidebar toolbars and show query toggle states. Process Explorer previews honor the configured limit for tables, lists, and dictionaries.
- Run notebook cells in order, handle interruption, and preserve text and image outputs when reopening a notebook.
- Allow agent queries only on processes explicitly listed in User Settings.
- Update qls to 1.0.8. Restore workspace source configuration, process symbols, and query-block lookup, and correct UTF-16 positions for editor requests.

## 5.1.1

### Features

- Show kdb+ data types beneath Grid column names.
- Add Copy CSV to the Grid toolbar using the same CSV output as Download Data.

### Bug fixes

- Keep q comments separate from code when formatting statements with missing semicolons, including files with CRLF line endings.
- Account for spaces inside quoted strings when wrapping long nested q conditionals.

## 5.1.0

### Maintenance

- update npm dependencies with npm-check-updates, retaining compatible TypeScript, Babel, and VS Code typings
- require VS Code 1.142 or newer
- refresh bundled Grid, Plotly, and Visualization assets with `update_assets.sh`
- migrate Visualization to Perspective 5 and its replacement charts package
- migrate q-lang-server macOS wheel builds to macOS 26 for Intel and Apple Silicon

## 5.0.5

### Features

- grid: add a Dense rows toggle with 22px rows, smaller text, and reduced padding

### Bug Fixes

- show both the error and query text in failed Query History entry tooltips
- show the active query in the status bar while it runs, with the complete query in its tooltip
- allow selecting and copying text in Visualization cells
- export date and datetime columns from Grid as formatted dates instead of millisecond numbers, preserve timestamp precision, and format bytes as hexadecimal
- q lang server: exclude comments from unreachable-code diagnostics and recognize inline comments preceded by tabs in q and k
- q lang server: resolve globals across the full file and distinguish locals used before definition from unknown names
- q lang server: infer dictionary lengths through parentheses and symbol casts, skipping expressions whose length is unknown

## 5.0.4

### Features

- agent integration: add a `#qGrid` Copilot tool that displays the query result in the selected mode while returning it to the agent; programmatic queries can request the same behavior with a standalone `#qGrid` line

### Bug Fixes

- q lang server: JSON documents are no longer sent to or analyzed by qls
- grid: reduce memory use and repeated layout work when displaying large unlimited query results

## 5.0.3

### Features

- grid: click a cell to copy its displayed text (with a toast confirmation)
- grid: detail popup can drill into nested tables (column-oriented `{col: values}` objects render as real tables), in addition to dicts and lists
- grid: detail popup pages large values (2000 rows per page) and truncates cell previews with a character budget, so huge nested values never freeze the view; long strings become drillable to see the full text
- grid: `Open in Grid` button in the detail popup opens the drilled table/list in its own independent grid panel with sorting, filtering, and CSV export
- unwrapped query: raw list results now fit grid/visualization mode — a list of dicts becomes a table, other lists a single `value` column; dictionary values stay raw so nested lists/tables are drillable
- process view: add a copy button on each process that copies its `tags,label` for use as the agent query label
- agent integration: query results are returned as a JSON object — tables as `{columns, rowCount, data}` (data is an array of row arrays, no row cap), text as `{output}`, failures as `{error}`
- q lang server: clear error message with install instructions when the `qls` binary is not found; README documents the required install

### Bug Fixes

- q lang server: an inline comment is no longer moved to its own line — neither after a top-level `;` nor inside a multi-line function body

## 5.0.2

### Features

- grid: add pin button to keep current grid as a snapshot; the next query opens a new grid for comparison
- process explorer: double-click a table/list/dict to query its full value, plus an inline query button next to preview
- q lang server: wrap long symbol lists over 100 chars with `,` continuation lines (skipped inside q-sql phases, where `,` would change semantics)
- add `q-processes.cfg.disableQueryWrapper` configuration, `Toggle Unwrapped Query` command and process view button to send queries as-is without the query wrapper
- agent integration: add `q-pro_runQuery` language model tool (`#qQuery`) so copilot agent mode can query q processes, and `q-processes.executeQuery` command for programmatic access by any extension/agent

### Bug Fixes

- process config: enable TLS checkbox was not clickable
- windows: tree view icons (process explorer etc.) did not show up — icon paths were built with `Uri.parse` instead of `Uri.file`
- grid: show `true`/`false` text for boolean columns instead of a checkbox
- grid: double-click a nested/long value to open a popup detail view (dict as key/value table, list as indexed table, string as text) with a close button, instead of `[object Object]` in a text editor
- q lang server: formatting a comma-split symbol list was not idempotent — output kept changing on repeated formats
- q lang server: only wrap a symbol list when it is the rightmost term of its expression — wrapping before a trailing operator (e.g. `` `a`b`c!til 3 ``, `xasc`, `except`) inserted a `,` that changed program semantics
- q lang server: formatting edits now use UTF-16 character offsets as LSP requires — edits on lines containing non-ASCII text landed at shifted positions
- q lang server: an editor tab size of 0 produced column-0 continuation lines that split statements — fall back to 2

## 5.0.0

### Features

- migrate grid, visualization, and chart views to webpack-bundled Preact/ESM components
- remove `assets/view` dependency — all view logic now in `src/webview/*.tsx`
- add key column header coloring in grid view
- apply q-console grammar to output channel

### Bug Fixes

- fix process tree icon not updating on connection change
- fix Perspective `timestamp` type mapping (use `datetime`)
- fix q-console tmLanguage scopeName mismatch

## 3.4.1

### Changes

- q lang server: reduce range of unexpected error

## 3.3.3

### Feature

- q lang server
  - // q-lang-server-ignore-linter: ignore linter for the following block of code
  - // q-lang-server-ignore-formatter: ignore formatter for the following block of code

## 3.3.2

### Feature

- q notebook: allow @chart/grid/console to overwrite query mode

## 3.3.0

### Features

- q notebook: add chart in grid/Visualization mode

### Bug Fixes

- q notebook: allow null return
- grid: enable click to download chart

## 3.2.1

### Bug Fixes

- q lang server: reanalyze active editor's document

## 3.2.0

### Bug Fixes

- q lang server: not insert semicolon for system command

### Changes

- q lang server: better error message for missing "from"

## 3.1.9

### Changes

- q lang server: remove function name from signature help

## 3.1.8

### Features

- q lang server: add .Q.fpn

### Changes

- add process: async preload source code

## 3.1.7

### Bug Fixes

- q lang server
  - fix a format bug
  - analyze kuki q source codes

## 3.1.6

### Bug Fixes

- q lang server: add q-pro-ignore to skip formatting

## 3.1.5

### Changes

- insert comment line if over 80 chars
- comment uses two slashes

## 3.1.4

### Bug Fixes

- formatter: stop formatting undefine

## 3.1.3

### Bug Fixes

- formatter: stop inserting space before "-" when it is adjacent to the previous expression
- notebook: ignore last semicolon

## 3.1.2

### Bug Fixes

- lint: projection null

## 3.1.1

### Changes

- formatter: add more spaces

## 3.1.0

### Bug Fixes

- lint
  - allow k operator in list
  - remove diagnostics when close file

## 3.0.7

### Bug Fixes

- language server: signature help

- formatter: indent

- lint
  - detect length mismatch for dictionaries
  - support functional update

## 3.0.5

### Features

- lint
  - detect length mismatch for dictionaries
  - support functional update

## 3.0.4

### Features

- lint: detect no reachable code

## 3.0.2

### Bug Fixes

- formatter: skip ERROR, handle generic list newline
- lint: show ERROR, check usage in table assignments

## 3.0.1

### Bug Fixes

- formatter:
  - format list, dictionary, table
  - cut line more accurate

## 3.0.0

### Features

- formatter
- lint
- add process: migrate to vscode ui, add a preload configuration
- add discovery server: migrate to vscode ui
- q notebook: reduce table output rows
- syntax: allow name.method

## 2.0.8

### Bug Fixes

- jkdb: ack sync message, skip async message

## 2.0.7

### Features

- update dependencies

## 2.0.6

### Features

- support additional kuki built in functions

## 2.0.5

### Features

- support kuki built in functions

## 2.0.4

### Features

- language server: go to imported file

## 2.0.3

### Features

- grid: add histogram, heatmap

## 2.0.0

### Features

- support kuki

## 1.1.9

### Bug Fixes

- language server: not recognize start of line

## 1.1.8

### Bug Fixes

- language server: rewrite call hierarchy logic

## 1.1.7

### Bug Fixes

- language server: detect inline comment after a newline

## 1.1.6

### Bug Fixes

- run code from terminal

## 1.1.5

### Bug Fixes

- fix negative time highlight

## 1.1.4

### Bug Fixes

- fail to start language server

## 1.1.3

### Bug Fixes

- fail to enable TLS

## 1.1.2

### Features

- q syntax: support multiple lines string
- discovery server: icon and require authentication option

## 1.1.1

### Bug Fixes

- q notebook: text output duplicates

## 1.1.0

### Features

- grid: enable pop up for long text column
- grid: support lambda and projection

## 1.0.8

### Features

- discovery server: retain connections and remove processes
- discovery server: auto refresh discovery server
- discovery server: auto disconnect prod discovery server

## 1.0.6

### Bug Fixes

- upgrade jkdb to return _LOST_CONNECTION_ error if lost connection while querying

## 1.0.2

### Features

- q-pro config: q-output.cfg.ignoreNullReturn, Ignore Null Return When Using Non-Console Mode

## 1.0.0

### pre-release
