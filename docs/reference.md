[← q Professional](../README.md)

# Settings, commands and shortcuts

[Shortcuts](#shortcuts) · [Commands](#commands) · [Settings](#settings) · [Editor tips](#editor-tips)

## Shortcuts

The default shortcuts apply in q editors. The two block shortcuts also work in k editors and require [qls](language-server.md).

| Shortcut | Action |
| --- | --- |
| Ctrl+Q | query current line |
| Ctrl+R | query selection |
| Ctrl+E | query block |
| Ctrl+Shift+Q | send current line to terminal |
| Ctrl+Shift+R | send selection to terminal |
| Ctrl+Shift+E | send block to terminal |

With the cursor inside a function, **Query Current Block** and **Send Current Block to Terminal** run the complete function definition. Inside a namespace such as `\d .book`, they run just that statement in `.book` and restore the process’s previous namespace, including when the statement raises an error. Both commands preserve the source dialect and line breaks in multiline blocks.

To change a binding, open **Preferences: Open Keyboard Shortcuts** and search for `q-pro`.

## Commands

Find general commands under **q-pro** in the Command Palette (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>p</kbd>). Commands that act on a specific sidebar row are available on that row.

| Command | Description |
| --- | --- |
| Connect to Process | connect to the selected process |
| Disconnect from Process | disconnect from the chosen process |
| Reveal Active Process | show the active connection in the Processes view |
| Switch Query Mode | choose Console, Grid, or Visualization |
| Toggle Unlimited Query | remove the 10,000-row table limit |
| Abort Query and Disconnect | close the connection running the query |
| Add / Edit / Delete Process | manage process entries |
| Create Authentication Script | generate and register a starter `.mjs` file |
| Import Authentication Script | copy a login module into the vscode-q config folder |
| Forget Authentication Script Credentials | clear saved script passwords and cached tokens |
| Import / Export Processes | load or save process configuration JSON |
| Edit Process Tags | assign tags to a process |
| Refresh Processes | reload the process list |
| Add / Edit / Delete Discovery Server | manage discovery endpoints |
| Reload Discovery Server Configuration | reread the saved discovery endpoints |
| Refresh q Explorer | reload variables from the active process |
| Toggle Auto Refresh | refresh q Explorer after each query |
| Preview | run a preview query on a q Explorer item |
| Insert Active Connection Label | insert the active connection label at the cursor |
| Export Notebook as q Script | save the notebook’s q cells as a `.q` file |
| Run q File in Terminal | start q with the selected file in a terminal |
| Open Extension Settings | show settings contributed by this extension |
| Rerun on Original Process | repeat a query on its recorded process |

## Settings

Open **Preferences: Open User Settings** or **Preferences: Open Workspace Settings** and search for `@ext:jshinonome.vscode-q`. Use **Open Extension Settings** to go straight to the extension’s settings.

### Language server

| Setting | Default | Purpose |
| --- | --- | --- |
| `q-kuki.kukiRoot` | `""` | Path to kuki root for additional built-in function analysis (defaults to `~/kuki` or `$KUKI_PATH`). |
| `q-lang-server.executablePath` | `""` | Full path to qls in User Settings, including Remote User Settings for a remote window. |
| `q-lang-server.sourceFiles.ignoreGlob` | `["**/build/**", "**/node_modules/**"]` | Globs to exclude from analysis. |
| `q-lang-server.sourceFiles.includeGlob` | `["**/src/**/*.q", "**/src/**/*.k"]` | Globs for source files to analyze. |
| `q-lang-server.trace.server` | `"off"` | Choose `off`, `messages` or `verbose` for LSP traces. |

See the [qls setup guide](language-server.md) and the [kuki.json schema](../schemas/kuki.json).

### Connections and queries

| Setting | Default | Purpose |
| --- | --- | --- |
| `q-processes.cfg.autoReconnect` | `false` | Retry an unexpected disconnect after 2, 5 and 15 seconds. Skips startup scripts and leaves interrupted queries and polling stopped. |
| `q-processes.cfg.confirmProductionWrites` | `false` | Ask before likely writes on processes with production names or tags. The check is heuristic and can miss writes. Keep server-side permissions in place. |
| `q-processes.cfg.connectionTimeout` | `30` | Seconds to wait for a q connection after credentials are ready. Zero disables the timer. |
| `q-processes.cfg.disableQueryWrapper` | `false` | Send raw q in Grid and Visualization. Skips the wrapper row limit and error trap. |
| `q-processes.cfg.interactiveQueryTimeout` | `0` | Interactive query timeout in seconds. Zero disables it. A timeout closes that connection and clears its queue. Server-side work may continue. |
| `q-processes.cfg.largeResultWarningRows` | `100000` | Ask before rendering this many or more unlimited rows. The data has already arrived. Polling stops at this threshold. Set to `0` to disable. |
| `q-processes.cfg.queryGridDecimals` | `3` | Decimal places in Grid mode. |
| `q-processes.cfg.queryMode` | `"Console"` | Choose `Console`, `Grid` or `Visualization`. |
| `q-processes.cfg.queueQueries` | `false` | Queue up to 50 interactive queries on each busy connection. The Processes row shows the pending count. Disconnecting cancels queued work. |
| `q-processes.cfg.restorePinnedGrids` | `false` | Save pinned results in local workspace state. Data and process labels may be sensitive. |
| `q-processes.cfg.showQueryDuration` | `true` | Show the last duration and process beside the executed line. |
| `q-processes.cfg.showQueryTarget` | `true` | Show the process at the top of the document when CodeLens is enabled. |

### Credentials and agents

| Setting | Default | Purpose |
| --- | --- | --- |
| `q-processes.cfg.agentAllowedProcesses` | `[]` | Exact process identifiers allowed for [agent queries](agents.md). User Settings only. |
| `q-processes.cfg.agentQueryTimeout` | `180` | Seconds to wait for agent queries. |
| `q-processes.cfg.authProviders` | `{}` | Optional login scripts referenced by absolute path in User Settings. |
| `q-processes.cfg.migrateFilePasswords` | `false` | Migrate legacy passwords without an explicit storage choice to SecretStorage on reload. |
| `q-processes.cfg.passwordStorage` | `"file"` | New login storage. Choose `file` (plaintext), `prompt`, `session` or `secure`. |

### Explorer, Discovery and history

| Setting | Default | Purpose |
| --- | --- | --- |
| `q-discovery-server.cfg.refreshInterval` | `30` | Discovery server refresh interval (minutes). |
| `q-process-explorer.cfg.autoRefresh` | `false` | Auto-refresh q Explorer. |
| `q-process-explorer.cfg.excludedNamespaces` | `["q", "Q", "h", "j", "o", "s"]` | Namespaces excluded from q Explorer. |
| `q-process-explorer.cfg.prevQueryLimit` | `5` | Preview query limit in q Explorer. |
| `query-history.cfg.saveLimit` | `0` | Number of recent queries to save locally on exit, in addition to favorites. |

### Console, terminal and notebooks

| Setting | Default | Purpose |
| --- | --- | --- |
| `q-notebook.cfg.compressOutputs` | `true` | Compress large saved [notebook outputs](notebooks.md#save-and-share). |
| `q-output.cfg.autoClear` | `false` | Clear output before each query. |
| `q-output.cfg.consoleSize` | `"50 160"` | Console size for table output. |
| `q-output.cfg.ignoreNullReturn` | `false` | Suppress null returns in non-Console modes. |
| `q-output.cfg.includeQuery` | `false` | Include the query text in output. |
| `q-terminal.cfg.envPath` | `""` | Environment file (relative or absolute path). |
| `q-terminal.cfg.qBinary` | `"q"` | Q executable name or full path. |

## Editor tips

### Enable auto-scrolling for the output channel

1. <kbd>ctrl</kbd>+<kbd>,</kbd> → disable **Output › Smart Scroll**.
2. Click the lock icon at the top-right of the output channel to enable auto-scrolling.

### Disable word wrap in q Console output

Run **Preferences: Open User Settings (JSON)** and merge this entry into your settings.

```json
{
  "[q-console]": {
    "editor.wordWrap": "off"
  }
}
```

### Highlight ATTENTION and TODO comments

Run **Preferences: Open User Settings (JSON)** and merge this entry into your settings.

```json
{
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
}
```
