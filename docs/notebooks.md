[← q Professional](../README.md)

# Work with q notebooks

Create a `.qnb` file or open the [chart examples](../examples/chart.qnb). [Connect to a process](connections.md), add a q code cell and run it. Saved tables and charts can be explored offline.

## Choose cell output

Cells follow the active [query mode](querying.md) unless the first line contains a directive.

| First line | Output |
| --- | --- |
| `// @console` | Console text |
| `// @grid` | HTML table preview, also the default in Grid and Visualization modes |
| `// @chart lines` | Line chart with an interactive preview |

### Inspect a table

Use `// @grid 5` on the first line to preview up to five rows. For a longer result, the table shows the first three and last two rows, their original row numbers and the number omitted. The default preview is ten rows.

Table headers stay visible while scrolling and show each column’s q type. The footer shows how many rows were saved, the process and the elapsed time. Hover over the output or focus it with the keyboard for **Copy preview as CSV** and **Open in Grid**. Both use only the saved rows, even when the process is offline. Grid opens a separate tab and keeps the original row numbers.

Select a list or dictionary to inspect it in place. **Back** or **Esc** returns one level, and **×** returns to the table. Expand a q error to view the full message.

## Charts

To draw a chart in any query mode, put the chart directive on the first line of the cell. The notebook validates the chart type before it sends the query.

```q
// @chart lines
([] date: .z.D + til 10; price: 10?1.0)
```

Chart types include `lines`, `bar`, `scatter`, `histogram`, `heatmap` and `surface`. Select **Explore** on a saved preview to hover, zoom, pan, or toggle a series. **Close** or **Esc** returns to the static image. Both views use the saved data and work offline.

New chart outputs store a shared axis once and save up to 10,000 plotted points across all series. Above that limit, line previews retain bucket endpoints and each series’ minimum and maximum. Large histograms count every finite returned value into common bins. Other chart types sample evenly across the result. The chart shows how many points or bins it saved. To inspect finer detail, narrow the q query and rerun the cell.

### Customize a chart

Put each optional directive on its own line after the chart type.

| Directive  | Example              | Description                                |
| ---------- | -------------------- | ------------------------------------------ |
| `@height`  | `// @height 400`     | chart height in pixels (default 600)       |
| `@width`   | `// @width 900`      | chart width in pixels (default 800)        |
| `@title`   | `// @title my_chart` | chart title                                |
| `@barmode` | `// @barmode stack`  | bar or histogram grouping, such as `group` or `stack` |

### Series limits

- the first non-numeric column is used as the label
- up to 10 numeric series in line, bar, and histogram charts
- up to 5 pairs of numeric columns in scatter charts

## Save and share

**Export Notebook as q Script** writes the q cells in order with a blank line between them. It preserves each cell’s source, including comments and commands such as `\d .desk`. Markdown cells and outputs are omitted.

Large saved outputs use lossless gzip compression and reopen offline. q source and Markdown stay readable in the `.qnb` file. The serializer considers text and JSON outputs of 32 KiB or more and keeps the compressed form when it saves at least 10% after Base64 encoding. Up to 256 MiB of original output per notebook can be stored this way. Additional outputs still save in the usual format.

To share with a reader that predates compression, turn off `q-notebook.cfg.compressOutputs` and resave the notebook with the updated extension.
