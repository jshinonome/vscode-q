[← q Professional](../README.md)

# Run queries and explore results

[Modes](#query-modes) · [Grid](#grid) · [Compare](#compare-results) · [Visualization](#visualization) · [q Explorer](#q-explorer) · [History](#query-history)

[Connect to a process](connections.md) and open a `.q` file. Press **Ctrl+Q** to run the current line, **Ctrl+R** for a selection or **Ctrl+E** for the current block. Block queries use [qls](language-server.md). See [all shortcuts](reference.md#shortcuts).

## Query modes

Select the mode in the status bar or run **q-pro: Switch Query Mode**. Use `q-processes.cfg.queryMode` to set the default.

| Mode | Best for |
| --- | --- |
| Console (default) | Text in the q output channel |
| Grid | Filtering, charts, comparisons and timestamps with nanosecond precision |
| Visualization | Pivot tables, charts and timestamps with millisecond precision |

In Grid and Visualization, wrapped table queries return up to 10,000 rows by default. **Toggle Unlimited Query** removes the row limit. **Unwrapped Query** sends the original expression directly, skipping the limit and wrapper error handling. Use it only in Grid or Visualization. Switching to Console restores wrapping.

In the **Processes** header, a check mark beside **Unlimited Query** or **Unwrapped Query** shows which options are on. The **…** menu contains Import, Export and Settings.

Grid and Visualization keep the last table visible if a query on the same connection fails. The footer shows **Query failed · Showing previous result** until the next table arrives. Press **Esc** to dismiss settings, menus or the query preview. In Visualization, closing settings returns focus to the viewer. Press **Enter** there to reopen settings.

### Console

Writes results to an output channel. Set **Console Size for Output** (`q-output.cfg.consoleSize`) to control table formatting. For non-table output, use `system "c rows columns"` in q.

## Grid

Grid uses [AG Grid](https://www.ag-grid.com/) and [Plotly](https://plotly.com/javascript/). Tables open in a separate tab. Text appears in the output channel.

Choose **Grid**, **Chart**, or **Grid & Chart** in the toolbar. **Dense rows** fits more rows on screen. **Pin** keeps the result in a separate tab labeled with its process and result time. Click **Query** in the footer to expand the executed q code.

![Full-width Grid toolbar with view controls on the left and Pin and CSV actions on the right](images/grid-toolbar.png)

### Filter and organize rows

Grid samples up to 48 rows to size columns. Hover over a header or focus it to show its filter. Active filters stay visible. **Clear filters** removes the row search and column filters together, preserving sorting, column widths and highlights.

![Compact Grid with the symbol filter applied and Clear filters visible](images/grid-toolbar-compact.png)

Use **Columns** to find, hide, freeze or restore columns. Right-click a column header or focus it and press **Shift+F10**. Choose **Column stats** for the filtered row count, nulls and distinct non-null values. Numeric columns also show min, max and nearest-rank percentiles.

Choose **Above** or **Below** and enter a threshold to highlight cells in one numeric column. **Reset layout** clears filters, sort order, frozen columns and highlighting and restores the default columns.

Right-click a column header and choose **Group by…** to group filtered rows locally. The column is preselected. Select one or more keys and choose count, sum, average, min or max. A new pinned Grid holds the result. In **Settings**, choose the displayed decimal places, date format and timestamp format. Exports retain the original values.

Grid remembers the last 30 layouts in the open panel by process, query and result schema. Returning to a query restores column order, widths, visibility, sorting and filters. Chart title, type, axis choices and filter following also persist for up to 30 queries per workspace. These preferences use a hashed identifier and exclude query text, filters and result rows.

### Inspect nested values

Double-click a general-list cell or focus it and press **Enter** to inspect its contents. **Escape** goes back one level or closes the detail view.

### Select and copy cells

Click a cell to copy its value. A brief highlight confirms the copy. **Copy CSV**, **Copy selection** and **Copy rows as q** briefly show **✓ Copied** on success. Shift-click another cell to select a range, or Ctrl-click (Cmd-click on macOS) to select individual cells. The Grid automatically shows count, sum, average, minimum and maximum for selected numbers. Turn on **Σ** to select cells with a single click or Enter. Escape clears the selection.

Select text and numeric cells together and choose **Copy selection** or press Ctrl+C (Cmd+C on macOS) in the grid. Paste directly into Excel. Fields are tab-separated in displayed order. The statistics count numeric cells only. **Copy rows as q** copies all visible data columns for the selected rows in displayed order as a q table expression. Hide nested columns first.

### Export CSV or Excel

Use the gear icon for **Settings** and the arrow beside **Copy CSV** for **Download CSV** or **Excel**. Chart mode offers the same downloads under **Export**.

**Copy CSV** and **Download CSV** include all rows that pass the grid filters, in their current sort order. **Excel** writes visible data columns in their displayed order and the same filtered and sorted rows to an `.xlsx` workbook. Large q longs and nanosecond timestamps are stored as text to preserve precision.

### Chart and refresh data

The chart plots the full result by default. When filters are active, click **All rows** or **Filtered rows** in the footer to switch which rows the chart uses. You can also choose **Settings → Chart rows → Follow grid filters and sort** to plot the same rows as the CSV.

The footer shows row and column counts, the row limit, source process and execution time. Hover over the execution time for the last update. Active and paused polling show their status in the footer.

In **Settings**, choose chart axes or start polling the source process. During polling, changed cells briefly light up in the visible portion of the Grid. Keyed tables match rows by key. Unkeyed tables use the original row position, so a change in the returned order can highlight several rows. Use **Pause** in the footer to stop polling.

## Compare results

To compare results, pin both Grids. Choose **Compare** on the baseline tab, choose the second result, then select one or more shared columns that uniquely identify a row in each result. Keys must have matching q types. Comparison uses all returned rows, including filtered-out rows. The new tab shows added, removed and changed row counts and a before/after entry per differing field.

To reopen pinned results when vscode-q activates again, enable `q-processes.cfg.restorePinnedGrids`. Snapshots omit the original query and never execute code. The limit is 100,000 cells per Grid and 4 MiB total. Close a pin or disable the option to remove its saved snapshot.

## Visualization

[Perspective](https://perspective.finos.org/) opens tables in an interactive viewer for pivoting, filtering and charting. Other results appear in the output channel.

Visualization follows the VS Code theme. Settings start collapsed, and the panel remembers whether you leave them open. The footer shows the result size, process and elapsed time. Choose **Query** to see the source in a monospace font.

The workspace remembers up to 30 layouts by process, query and column schema. Returning to a query restores its chart, pivots, filters and sort order. Layouts can include filter values and calculated expressions. The layout cache stores a hash of the query and excludes result rows.

K Datagrid displays timestamps in UTC with millisecond precision. Long columns support numeric charts and aggregates when all finite values fit within JavaScript’s safe integer range (±9,007,199,254,740,991). If a column contains a wider long, Visualization displays the entire column as decimal text to preserve every digit.

## Choose a query target

Click the process name at the top of a q or k editor, or use **Bind Editor to Process…**. Run Line, Selection and Block use that destination while the document stays open, including in split editors. **Follow Active Process** clears the binding. The Explorer continues to follow the active process. If the document or destination changes while a query is being prepared, check the destination and run the query again.

Evaluating a comment line like `/<=> quant,prod,local-1800` connects to the process labeled `quant,prod,local-1800`. Use **Insert Active Connection Label** to insert the label of the currently active connection.

Busy rows show a spinner and elapsed seconds. The **Querying** status bar item shows elapsed time for the oldest active query. Click **Querying** in the status bar to inspect a running query. Choose **Abort and Disconnect** to close only its connection. The status bar labels production connections **PROD**. Click the query mode to switch modes. Click the flame or word-wrap indicator to turn off Unlimited Query or Unwrapped Query.

### Query parameters

Select q code or place the cursor on a line and choose **Run Query with Parameters…**. For `select from trade where sym={{symbol}}`, enter a q symbol with its leading backtick. Each placeholder prompts once. Substitution is textual and the expanded code can appear in history. Avoid secrets in these inputs.

## Run on multiple processes

**Run Query on Multiple Processes…** supports the same placeholders. Choose destinations and review the code before running. Each table opens in a pinned Grid. Choose unique key columns to compare two results. Text and errors appear in q output. Your active process stays selected. **Cancel All Queued Queries** removes waiting work and leaves running queries alone.

## q Explorer

The **q Explorer** header shows the active process. **Preview** reads up to the configured number of table rows, list items, or dictionary entries (five by default). **Query** runs the full expression with the current query settings. Function previews show the cached definition.

Use **Find in q Explorer** to jump to a loaded namespace, table, column, function or variable. Expand a table to see cached column types and key columns. Tables show compact labels such as `8 cols · date partition`. Hover for the full column list and partition details.

Right-click **Count Rows** to request a total across the table, including all partitions. This can be expensive on a large database. Refreshing the Explorer clears the count.

Right-click a table for **Copy Column Symbols** or **Copy Select Statement**. Neither action executes a query. Generated selects for partitioned tables target the latest partition.

Refresh on the same connection to see **Schema changed**. Hover over the table for column, type, key and partition changes. Right-click a column for **Copy Column Symbol**. **Generate qSQL…** opens a new editor with a select, exec or aggregate expression for review. **Show Partitions** runs a distinct partition query for a partitioned table.

Use **Auto Refresh** to reload the object tree after each query. You can switch to another process and run a query while the first process is busy. Each connection runs one user query at a time. Hover over **Querying** to see the running queries and their process labels. **Abort Query and Disconnect** lets you choose which connection to close when several are busy. The **…** menu contains Disconnect and the editor query commands.

## Query History

Recent queries are grouped under **Today**, **Yesterday** and **Earlier**, with favorites above the groups. Consecutive identical queries on one process appear as a single row such as `×3  count trade`. Expand it to see each timestamp and duration. Actions on the group use the latest run. Searches and filters show individual matches.

**Search Query History** filters as you type across query text, process names, summaries and errors. Enter keeps the search and Escape cancels it. You can also filter by active process, errors, slow queries (at least one second), or favorites. The active-process filter hides repeated process names. Durations of one second or longer appear in seconds. Hover for exact milliseconds.

Explorer actions appear as **Preview trade** or **Query trade**. Hover to see the full q expression and timestamp. **Rerun on Original Process** sends the expression back to that destination.

Star a row to keep it at the top and save it locally. Other new queries stay in memory by default. Set `query-history.cfg.saveLimit` to a positive number to save recent queries on exit. Saved entries include full queries and error messages, which may contain sensitive data.

Use **Save Favorite As…** to give a query a name and optional folder. **Open Query in Editor** opens a copy. **Compare Run Times** shows successful runs of the same query across processes and reports the fastest, median and slowest durations.

From the Query History menu, **Export Favorite Queries…** saves JSON including query text, process labels and timing information. Check for sensitive data before sharing. **Import Favorite Queries…** merges unique favorites without executing them.
