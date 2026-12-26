# q Professional for VS Code

Write q and k, run queries against kdb+ processes, and explore the results without leaving your editor.

[Connections](docs/connections.md) · [Querying](docs/querying.md) · [Notebooks](docs/notebooks.md) · [Language server](docs/language-server.md) · [Settings and shortcuts](docs/reference.md)

## Run your first query

Start with a running q process that accepts IPC connections. You don’t need any tables loaded.

1. Open **q Professional → Processes → Add Process**. Enter the host, port and label.
2. If you use a password, [choose where to store it](docs/connections.md#process-passwords). The default saves it as plaintext.
3. Choose **Create process**, then click its row to connect.
4. In the Command Palette, run **q-pro: Switch Query Mode** and choose **Grid**.
5. Paste this line into a `.q` file and press **Ctrl+Q** with the cursor on it.

```q
([]sym:`AAPL`MSFT`AAPL;price:233 421 234)
```

Filter for `AAPL` and choose **Copy CSV** to copy the two matching rows.

For a longer time series like the one below, **Grid & Chart** can plot just the trades that match your filter.

![Grid and Chart showing an AAPL price series and the 18 trades matching the filter](docs/images/grid-and-chart.png)

## Work with results

| Task | Shortcut or view |
| --- | --- |
| Run a selection or a block | **Ctrl+R** for a selection or **Ctrl+E** for a block with qls |
| Inspect a table before querying it | **q Explorer → Preview** for the first five rows by default |
| Compare two runs | [Pin both Grids and choose Compare](docs/querying.md#compare-results) |
| Pivot a table or build a chart | [Visualization](docs/querying.md#visualization) |
| Find and rerun a slow query | [Query History](docs/querying.md#query-history) |
| Keep code, notes and charts together | [Create a q notebook](docs/notebooks.md) or try the [example notebook](examples/chart.qnb) |

## Add completion, navigation and formatting

Syntax highlighting works out of the box. Install the optional **q language server (qls)** for completion, diagnostics, formatting and **F12** navigation, even when you’re offline.

```sh
pip install --upgrade q-lang-server
```

Run **Developer: Reload Window**, then **q-pro: Language Server Status** to verify which executable VS Code found. See [qls setup and workspace indexing](docs/language-server.md) for other installation options.

## More guides

- [Sign in with a company authentication script](docs/authentication.md)
- [Manage credentials and shared profiles](docs/connections.md#manage-credentials)
- [Run queries on multiple processes](docs/querying.md#run-on-multiple-processes)
- [Allow Copilot or another extension to query a process](docs/agents.md)

[Release notes](CHANGELOG.md) · [Report an issue](https://github.com/jshinonome/vscode-q/issues)
