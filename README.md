# q Professional

## Quick start

1. Open the **q Professional** activity bar panel and add a process (**Add Process**).
2. Run **Connect to Process** from the Command Palette (<kbd>ctrl</kbd>+<kbd>shift</kbd>+<kbd>p</kbd>).
3. Open a `.q` file and press <kbd>ctrl</kbd>+<kbd>r</kbd> to query the current selection.

Use **Switch Query Mode** to change between Console, Grid, and Visualization output.

If your company exchanges a password for a token, [create or import a JavaScript authentication script](#javascript-authentication).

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
| `q-processes.cfg.authProviders`             | object  | `{}`                                   | optional login scripts referenced by absolute path in User Settings |
| `query-history.cfg.saveLimit`              | integer | `0`                                    | number of recent queries to save locally on exit, in addition to favorites |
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

**Export Processes** writes a JSON array of connection configurations without passwords, tokens or local secret references. The suggested filename is `q-server-cfg.json`. **Import Processes** validates the entire file before saving. If the extension detects a damaged saved configuration, it keeps a backup when you next save. kuki configuration uses `kuki.json` ([schema](schemas/kuki.json)).

### Process passwords

**Save to file (legacy, plaintext)** is the default for new process and Discovery logins. Anyone with access to `process-cfg.json`, `discovery-server-cfg.json` or their backups can read these passwords. Keep the files private and out of source control. Local writes use owner-only permissions on POSIX.

In Process Config, choose **Sign in with** to use a username and password, an existing profile, or a JavaScript provider. **Test connection** works even when nothing has changed. **Save changes** becomes available after an edit and shows **Saving…** while the extension writes the configuration. Open **Advanced settings** for the startup script and provider tools.

Select **Change** beside **Password storage** in Process Config or Discovery. Set `q-processes.cfg.passwordStorage` in User Settings to change the default for new entries.

| Option | Setting | Where the password goes |
| --- | --- | --- |
| Save to file (legacy, plaintext) | `file` | Local JSON. For JavaScript providers, save the login password in Process Config. Returned tokens stay in memory. |
| Ask every time | `prompt` | The form hides the password field. VS Code prompts at sign-in, including when testing a login. |
| Remember for this session | `session` | Memory in the current extension host. Reloading the window or quitting VS Code clears it. |
| Remember securely | `secure` | [VS Code SecretStorage](https://code.visualstudio.com/api/extension-capabilities/common-capabilities#data-storage). Stored secrets are encrypted and excluded from Settings Sync. |

For a passwordless direct login, use **Save to file** with a blank password. Regular VS Code and vscode-q updates should retain file and secure logins on the same machine with the same user data and OS account. Desktop SecretStorage protection depends on the [OS and keyring](https://www.electronjs.org/docs/latest/api/safe-storage). On Linux, use GNOME Keyring or KWallet. Electron's basic text fallback offers little protection.

Existing entries retain their storage method. Re-enter a secure password to change to file storage. Shared profiles require SecretStorage. Storage failures never switch secure logins to plaintext.

Open **Manage credentials** from either editor to change or forget a stored password. The editor never displays a stored secret. **Show** reveals only a password you just typed. Changing a saved login can disconnect an active process. If its session stays open, **Reconnect needed** marks the process until it reconnects.

To reuse a password, choose **Sign in with → Create shared profile…**. Enter a name such as `desk`, choose the method, enter the account and save the process. On another process, select the entry under **Saved profiles**. The account and provider are filled in automatically. Approve each destination before it receives the login. Scripts still obtain separate q credentials for each process. Changing a shared password affects other approved destinations after confirmation. Forgetting one process removes its access and keeps the login for other approved processes. Process exports omit profile names and imported processes require you to choose a profile again.

Automatic migration is off by default. To migrate old direct and Discovery passwords without an explicit storage choice, enable `q-processes.cfg.migrateFilePasswords` and reload the window. Migration skips entries explicitly saved in file mode. Set the new-login default separately. Exports omit credentials, secret references and shared profile names. Older exports and backups may contain plaintext passwords.

### Manage credentials

Open **Manage Credentials…** from the Processes or Discovery sidebar menu, either configuration editor, or the Command Palette. The panel groups shared profiles by name, account and authentication method. Individual logins and Discovery servers appear in separate groups.

- Search by profile, process, tag, account, host or provider. The filter counts reflect your search. **Needs attention** highlights missing passwords, pending approvals, script changes, unavailable providers, storage errors and sessions that need to reconnect.
- **Test** checks a direct q login with a temporary connection, runs a JavaScript provider without reusing its cached token, or requests the Discovery endpoint without replacing discovered processes. A script test checks the provider. Use **Test connection** in Process Config to verify the returned q credentials.
- Use the pencil to edit a login. Select rows or a group for bulk changes. Changing filters clears the selection. Collapsing a group removes its rows from the selection. The panel remembers collapsed groups in this workspace and expands matches temporarily during searches.
- **Change shared password** updates all approved destinations in the profile. Review the list before confirming, including destinations outside your filter. **Revoke access** removes just that destination. Removing the last approval deletes the shared password.
- **Forget** switches a saved file login or Discovery server to **Ask every time**. **Retry failed** repeats the action only for unsuccessful selections. Password changes use a masked VS Code input and update the local login. They do not reset your account password on the server.

To move selected passwords, click **File**, select the logins and choose **Move to secure storage**. Confirm the destinations. Script logins can require approval and a new sign-in. Successful moves remove the plaintext password from the current configuration. Old backups are unchanged. The default for new logins stays **Save to file**.

Changing a script invalidates its approval. After the next successful remembered sign-in, the extension removes the previous tracked secret or shared approval for that destination. If you no longer have the script, use **Forget**. Older script versions that predate tracking may require **Forget Authentication Script Credentials**, which clears saved script credentials across providers.

## JavaScript authentication

Use a JavaScript module to sign in through a company API before connecting to a q process. You control the request and response format. The extension calls your function and uses the returned credentials for the q IPC login.

### Create or import a script

1. Open **Add Process** or **Edit Process** and fill in the q host, port and username. Enable TLS if the q service supports it.
2. Choose **Advanced settings → Create script…** for a starter file or **Sign in with → Import authentication script…** for an existing `.mjs` file. Give it a name such as `Company SSO`. The same actions are available in the Command Palette as **q-pro: Create Authentication Script** and **q-pro: Import Authentication Script**.
3. If you created a script, replace the example endpoint, request fields and response mapping. Save the file. Select its name under **Sign in with**.
4. Choose **Advanced settings → Test authentication** to run the script and validate the result. Review the script path, account and destination before trusting it. You can enter a password in Process Config or wait for the VS Code sign-in prompt. A password-free script handles sign-in itself.
5. Use **Test connection** to verify the q login before saving. This opens a separate connection, reports the q version and round-trip time for the version check, then closes it. It leaves the active session alone and skips the startup script. Save the process when ready.

**Import authentication script…** copies the selected file into the vscode-q config folder. Choose **Open Copy** in the notification to review or edit the copy that will run. Moving, editing or deleting the original has no effect on the copy. **Create script…** uses the file at the location you choose in the save dialog. Neither command writes to VS Code settings or runs the script. Testing or connecting runs the script. Saving a new password for file, session or secure storage also validates it through the script.

Each provider has its own `auth-providers/<provider name>/` folder inside the vscode-q config directory. For Remote SSH, WSL or a dev container, look on the extension host.

| Platform | Default provider directory |
| --- | --- |
| Linux | `~/.config/vscode-q-professional-nodejs/auth-providers/` (uses `$XDG_CONFIG_HOME` when set) |
| macOS | `~/Library/Preferences/vscode-q-professional-nodejs/auth-providers/` |
| Windows | `%APPDATA%\vscode-q-professional-nodejs\Config\auth-providers` |

Select a provider and choose **Advanced settings → Manage script…** to open the script or edit its path, password policy and timeout in `provider.json`. **Archive provider** moves its folder to `archived-auth-providers` after confirmation. To restore it, move the folder back under `auth-providers` with its original name and reopen Process Config. Providers defined in User Settings are managed there.

Set the provider's `password` field in `provider.json` or its User Settings entry. For example, a company script that exchanges a password for a token can use `{"path":"login.mjs","password":"required","timeout":30}` in its own `provider.json`.

| `password` | Sign-in behavior |
| --- | --- |
| `"required"` | Require a nonempty login password before running the script. |
| `"optional"` (default) | Allow a blank login password. Existing scripts use this mode. |
| `"none"` | Hide the password control, skip the password prompt and pass an empty string to the script. |

The script still returns the q IPC credentials in every mode. A password-free provider can return a token in the result's `password` field.

**Migrating from the former custom authentication extension** — edit each affected process and select a script or explicitly choose **Username and password**. Connections are blocked until you choose a method. Enter your password again when prompted.

### Write your login function

Export one function as the default export of your `.mjs` file. This example posts JSON to a company login service. Replace the example values with the ones supplied by your administrator.

```js
export default async function authenticate({ username, password }) {
  const response = await fetch('https://login.example.invalid/token', {
    method: 'POST',
    redirect: 'error',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({
      username,
      password,
      domain: 'CORPORATE',
      resource_uri: 'https://kdb.example.com',
      auth_uri: 'https://login.example.com',
    }),
  });
  if (!response.ok) throw new Error('Sign-in failed');
  const data = await response.json();
  return { user: username, password: data.access_token, expiresIn: data.expires_in };
}
```

For an API that expects a form, use `body: new URLSearchParams({ username, password, domain: 'CORPORATE' })` and remove the JSON content-type header. For a nested response, map the token from the appropriate field, such as `data.session.token`.

| Function input | Meaning |
| --- | --- |
| `username`, `password` | Login name from Process Config and the password from the form, VS Code prompt or secure storage |
| `host`, `port`, `label` | Destination hostname, numeric port and process label |

Return an object or a promise resolving to one. The required `user` and `password` fields are the **q IPC credentials**. For token login, return the token as `password`. Both must be nonempty printable ASCII strings. The user name cannot contain a colon. Throw an error to stop the connection if sign-in fails.

The optional `expiresIn` is the token lifetime in seconds as a positive number. With **Trust for Session** or **Trust and Remember**, the extension can reuse the token for reconnects until 30 seconds before expiry. Omit `expiresIn` for single-use tokens. **Test authentication** bypasses the token cache. An open q connection continues to use its existing session.

### Reuse a company library

Standard JavaScript imports work relative to the script. For example, keep `company-login.mjs` beside `q-auth.mjs` and put this adapter in `q-auth.mjs`.

```js
import { login } from './company-login.mjs';

export default async function authenticate({ username, password, host, port }) {
  const session = await login(username, password, { host, port });
  return { user: session.account, password: session.token };
}
```

If the library already exports a compatible function, your entire adapter can be `export { login as default } from './company-login.mjs';`. Each run loads the module in a fresh Node.js process with the script directory as its working directory.

Import follows explicit relative JavaScript imports such as `./company-login.mjs` and copies the referenced `.mjs`, `.js` and `.cjs` files under the source directory. Keep those files inside that directory and avoid symlinks. For npm packages, computed imports, CommonJS `require()` calls or data files, supply the dependencies alongside the copy or use the original project path in User Settings.

### Settings and credentials

To run a module directly from its original path, add a provider in **Preferences: Open User Settings (JSON)**. Existing entries continue to work and take precedence over a local copy with the same name. Workspace settings cannot register scripts. Use an absolute path, for example `C:/Users/jo/q/auth.mjs` on Windows. The timeout defaults to 30 seconds and accepts 1–3600.

```json
{
  "q-processes.cfg.authProviders": {
    "Company SSO": {
      "type": "javascript",
      "path": "/home/jo/.q/auth.mjs",
      "password": "required",
      "timeout": 30
    }
  }
}
```

- **Use Once** runs the script for one attempt. **Trust for Session** approves a file or session login until the extension host restarts. **Trust and Remember** uses SecretStorage. **Forget Authentication Script Credentials** clears cached credentials and securely saved script passwords. To remove file passwords, use **Manage Credentials…**. Disconnect and reconnect to sign in again.
- Review the script and its dependencies before trusting them. They run with your user permissions and can read the supplied password. Trust is scoped to the script, path, account, host, port, label, tags, password policy and TLS selection. The first connection after this upgrade may ask you to approve the provider again. Changes to imported helpers alone do not trigger another trust prompt. Keep scripts and dependencies in a directory you control.
- The login service should use HTTPS. The **Enable TLS** checkbox controls the separate q connection. With TLS enabled, script connections check the q server certificate before sending the token. With TLS disabled, the returned credentials travel in clear text.
- **Export Processes** includes the provider name for script connections. Register the provider under the same name on another machine before connecting. Process exports omit all login credentials.
- If a script fails, check its default export, imports, API response fields and timeout. The extension suppresses script output and exception text to keep credentials out of logs. Use **Test authentication** after editing a helper to force a fresh run.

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

Table headers stay visible while scrolling and show each column’s q type. The footer shows how many rows were saved, the process and the elapsed time. Hover over the output or focus it with the keyboard for **Copy preview as CSV** and **Open in Grid**. Both use only the saved rows, even when the process is offline. Grid opens a separate tab and keeps the original row numbers.

Select a list or dictionary to inspect it in place. **Back** or **Esc** returns one level, and **×** returns to the table. Expand a q error to view the full message.

Large saved outputs use lossless gzip compression and reopen offline. q source and Markdown stay readable in the `.qnb` file. The serializer considers text and JSON outputs of 32 KiB or more and keeps the compressed form when it saves at least 10% after Base64 encoding. Up to 256 MiB of original output per notebook can be stored this way. Additional outputs still save in the usual format.

To share with a reader that predates compression, turn off `q-notebook.cfg.compressOutputs` and resave the notebook with the updated extension.

### Charts

To draw a chart in any query mode, put the chart directive on the first line of the cell. The notebook validates the chart type before it sends the query.

```
// @chart lines
([] date: .z.D + til 10; price: 100?1.0)
```

Chart types include `lines`, `bar`, `scatter`, `histogram`, `heatmap` and `surface`. Select **Explore** on a saved preview to hover, zoom, pan, or toggle a series. **Close** or **Esc** returns to the static image. Both views use the saved data and work offline.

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

Click a process to make it active. Hover over any **Active** or **Connected** row and click **Disconnect from Process** to close just that connection. You can disconnect a background process without switching to it. This works for both saved and discovered processes.

The tag icon indicates the environment.

- blue — `dev`, `development`
- orange — `qa`, `uat`, `compute`, `cgm`
- red — `prd`, `prod`

Customize the tag colors in User Settings with `workbench.colorCustomizations`.

```json
{
  "workbench.colorCustomizations": {
    "qProcesses.prod": "#ff645b",
    "qProcesses.uat": "#e3ad46",
    "qProcesses.dev": "#64aaff"
  }
}
```

The header shows how many processes are connected. Hover over a row and use the plug icon to reconnect or the disconnect icon to close just that session. Use the filter icon to show only connected processes. Right-click a process to mark it as a favorite, copy its label for an agent query, or duplicate its configuration. Favorites appear at the top with their tag path. A duplicate opens as a new process with a blank password. Hover over a saved process to edit it. Right-click to tag or delete it.

The header keeps **Unlimited Query** and **Unwrapped Query** together. A check mark shows which options are on. Unwrapped Query is available in Grid and Visualization modes. The **…** menu contains Import, Export, and Settings.

Right-click a tag folder to connect or disconnect its processes, including nested tags. Review entries with startup scripts first. Tag counts such as `prod (3/8)` include nested tags and favorites. The plug icon marks a connected process. Disconnected rows are dimmed, and the icon changes while a query runs or a login needs attention. Hover for connection status, last connection time, login duration and the round-trip time of the initial q version check.

Busy rows show a spinner and elapsed seconds. The **Querying** status bar item shows elapsed time for the oldest active query. Click **Querying** in the status bar to inspect a running query. Choose **Abort and Disconnect** to close only its connection. The status bar labels production connections **PROD**. Click the query mode to switch modes. Click the flame or word-wrap indicator to turn off Unlimited Query or Unwrapped Query.

Click the process name at the top of a q or k editor, or use **Bind Editor to Process…**. Run Line, Selection and Block use that destination while the document stays open, including in split editors. **Follow Active Process** clears the binding. The Explorer continues to follow the active process. If the document or destination changes while a query is being prepared, check the destination and run the query again.

| User setting | Default | Behavior |
| --- | --- | --- |
| `q-processes.cfg.showQueryTarget` | `true` | Show the process at the top of the document when CodeLens is enabled. |
| `q-processes.cfg.showQueryDuration` | `true` | Show the last duration and process beside the executed line. |
| `q-processes.cfg.connectionTimeout` | `30` | Seconds to wait for a q connection after credentials are ready. Zero disables the timer. |
| `q-processes.cfg.interactiveQueryTimeout` | `0` | Interactive query timeout in seconds. Zero disables it. A timeout closes that connection and clears its queue. Server-side work may continue. |
| `q-processes.cfg.queueQueries` | `false` | Queue up to 50 interactive queries on each busy connection. The Processes row shows the pending count. Disconnecting cancels queued work. |
| `q-processes.cfg.restorePinnedGrids` | `false` | Save pinned results in local workspace state. Data and process labels may be sensitive. |
| `q-processes.cfg.autoReconnect` | `false` | Retry an unexpected disconnect after 2, 5 and 15 seconds. Skips startup scripts and leaves interrupted queries and polling stopped. |
| `q-processes.cfg.confirmProductionWrites` | `false` | Ask before likely writes on processes with production names or tags. The check is heuristic and can miss writes. Keep server-side permissions in place. |
| `q-processes.cfg.largeResultWarningRows` | `100000` | Ask before rendering this many or more unlimited rows. The data has already arrived. Polling stops at this threshold. Set to `0` to disable. |

#### Parameterized queries and comparisons

Select q code or place the cursor on a line and choose **Run Query with Parameters…**. For `select from trade where sym={{symbol}}`, enter a q symbol with its leading backtick. Each placeholder prompts once. Substitution is textual and the expanded code can appear in history. Avoid secrets in these inputs.

**Run Query on Multiple Processes…** supports the same placeholders. Choose destinations and review the code before running. Each table opens in a pinned Grid. Choose unique key columns to compare two results. Text and errors appear in q output. Your active process stays selected. **Cancel All Queued Queries** removes waiting work and leaves running queries alone.

### q Explorer

Use **Find in q Explorer** to jump to a loaded namespace, table, column, function or variable. Expand a table to see cached column types and key columns. Tables show compact labels such as `8 cols · date partition`. Hover for the full column list and partition details. Right-click **Count Rows** to request a total across the table, including all partitions. This can be expensive on a large database. Refreshing the Explorer clears the count. Right-click a table for **Copy Column Symbols** or **Copy Select Statement**. Neither action executes a query. Generated selects for partitioned tables target the latest partition.

Refresh on the same connection to see **Schema changed**. Hover over the table for column, type, key and partition changes. Right-click a column for **Copy Column Symbol**. **Generate qSQL…** opens a new editor with a select, exec or aggregate expression for review. **Show Partitions** runs a distinct partition query for a partitioned table.

The **q Explorer** header shows the active process. **Preview** reads up to the configured number of table rows, list items, or dictionary entries (five by default). **Query** runs the full expression with the current query settings. Function previews show the cached definition.

Use **Auto Refresh** to reload the object tree after each query. You can switch to another process and run a query while the first process is busy. Each connection runs one user query at a time. Hover over **Querying** to see the running queries and their process labels. **Abort Query and Disconnect** lets you choose which connection to close when several are busy. The **…** menu contains Disconnect and the editor query commands.

### Query History

Recent queries are grouped under **Today**, **Yesterday** and **Earlier**, with favorites above the groups. Consecutive identical queries on one process appear as a single row such as `×3  count trade`. Expand it to see each timestamp and duration. Actions on the group use the latest run. Searches and filters show individual matches.

**Search Query History** filters as you type across query text, process names, summaries and errors. Enter keeps the search and Escape cancels it. You can also filter by active process, errors, slow queries (at least one second), or favorites. The active-process filter hides repeated process names. Durations of one second or longer appear in seconds. Hover for exact milliseconds. Explorer actions appear as **Preview trade** or **Query trade**. Hover to see the full q expression and timestamp. **Rerun on Original Process** sends the expression back to that destination.

Star a row to keep it at the top and save it locally. Other new queries stay in memory by default. Set `query-history.cfg.saveLimit` to a positive number to save recent queries on exit. Saved entries include full queries and error messages, which may contain sensitive data.

Use **Save Favorite As…** to give a query a name and optional folder. **Open Query in Editor** opens a copy. **Compare Run Times** shows successful runs of the same query across processes and reports the fastest, median and slowest durations. From the Query History menu, **Export Favorite Queries…** saves JSON including query text, process labels and timing information. Check for sensitive data before sharing. **Import Favorite Queries…** merges unique favorites without executing them.

### Discovery

Expand **Discovery** to configure an HTTP or HTTPS endpoint returning a list of `{host, port, label}` records. Refresh a server to populate Processes. Hover over the server for its process count and last refresh time. A failed refresh shows a warning and offers **Retry Discovery**. Use **… → Reload Discovery Server Configuration** to reread the local list of servers. The TLS checkbox configures connections to the discovered q processes.

Use **Test connection** to check the HTTP response without saving or refreshing the process list. Discovery uses the same [password storage choices](#process-passwords). Keep credentials out of the URL. For **Ask every time**, authenticated refreshes are manual and new q connections prompt separately. If a secure password becomes unavailable, edit that server to restore it.

## Query modes

Run **Switch Query Mode** from the Command Palette to cycle modes, or set `q-processes.cfg.queryMode` in settings.

Grid and Visualization keep the last table visible if a query on the same connection fails. The footer shows **Query failed · Showing previous result** until the next table arrives. Press **Esc** to dismiss settings, menus or the query preview. In Visualization, closing settings returns focus to the viewer. Press **Enter** there to reopen settings.

### Visualization

Powered by [perspective](https://perspective.finos.org/). Tables open in a webview. Other result types appear in the output channel. Table queries are limited to 10,000 rows by default. Click the **flame** icon in the Processes panel, or run **Toggle Unlimited Query**, to remove the limit.

Visualization follows the VS Code theme. Settings start collapsed, and the panel remembers whether you leave them open. The footer shows the result size, process and elapsed time. Choose **Query** to see the source in a monospace font.

The workspace remembers up to 30 layouts by process, query and column schema. Returning to a query restores its chart, pivots, filters and sort order. Layouts can include filter values and calculated expressions. The layout cache stores a hash of the query and excludes result rows.

K Datagrid displays timestamps in UTC with millisecond precision. Long columns support numeric charts and aggregates when all finite values fit within JavaScript’s safe integer range (±9,007,199,254,740,991). If a column contains a wider long, Visualization displays the entire column as decimal text to preserve every digit.

### Grid

Powered by [ag-grid-community](https://www.ag-grid.com/) and [plotly](https://plotly.com/javascript/). Tables are shown in a webview; other result types still appear in the output channel. Table queries are limited to 10,000 rows by default — use the **flame** icon or **Toggle Unlimited Query** to remove the limit. Grid supports nanosecond timestamp precision.

Choose **Grid**, **Chart**, or **Grid & Chart** in the toolbar. **Dense rows** fits more rows on screen. **Pin** keeps the result in a separate tab labeled with its process and result time. Click **Query** in the footer to expand the executed q code.

To reopen pinned results when vscode-q activates again, enable `q-processes.cfg.restorePinnedGrids`. Snapshots omit the original query and never execute code. The limit is 100,000 cells per Grid and 4 MiB total. Close a pin or disable the option to remove its saved snapshot.

To compare results, pin both Grids. Choose **Compare** on the baseline tab, choose the second result, then select one or more shared columns that uniquely identify a row in each result. Keys must have matching q types. Comparison uses all returned rows, including filtered-out rows. The new tab shows added, removed and changed row counts and a before/after entry per differing field.

Grid samples up to 48 rows to size columns. Hover over a header or focus it to show its filter. Active filters stay visible. **Clear filters** removes the row search and column filters together, preserving sorting, column widths and highlights.

Use **Columns** to find, hide, freeze or restore columns. Right-click a column header or focus it and press **Shift+F10**. Choose **Column stats** for the filtered row count, nulls and distinct non-null values. Numeric columns also show min, max and nearest-rank percentiles. Choose **Above** or **Below** and enter a threshold to highlight cells in one numeric column. **Reset layout** clears filters, sort order, frozen columns and highlighting and restores the default columns.

Grid remembers the last 30 layouts in the open panel by process, query and result schema. Returning to a query restores column order, widths, visibility, sorting and filters. Chart title, type, axis choices and filter following also persist for up to 30 queries per workspace. These preferences use a hashed identifier and exclude query text, filters and result rows.

Right-click a column header and choose **Group by…** to group filtered rows locally. The column is preselected. Select one or more keys and choose count, sum, average, min or max. A new pinned Grid holds the result. In **Settings**, choose the displayed decimal places, date format and timestamp format. Exports retain the original values.

Click a cell to copy its value. A brief highlight confirms the copy. **Copy CSV**, **Copy selection** and **Copy rows as q** briefly show **✓ Copied** on success. Shift-click another cell to select a range, or Ctrl-click (Cmd-click on macOS) to select individual cells. The Grid automatically shows count, sum, average, minimum and maximum for selected numbers. Turn on **Σ** to select cells with a single click or Enter. Escape clears the selection.

Select text and numeric cells together and choose **Copy selection** or press Ctrl+C (Cmd+C on macOS) in the grid. Paste directly into Excel. Fields are tab-separated in displayed order. The statistics count numeric cells only. **Copy rows as q** copies all visible data columns for the selected rows in displayed order as a q table expression. Hide nested columns first.

![Full-width Grid toolbar with view controls on the left and Pin and CSV actions on the right](docs/images/grid-toolbar.png)

Use the gear icon for **Settings** and the arrow beside **Copy CSV** for **Download CSV** or **Excel**. Chart mode offers the same downloads under **Export**.

![Compact Grid with the symbol filter applied and Clear filters visible](docs/images/grid-toolbar-compact.png)

The footer shows row and column counts, the row limit, source process and execution time. Hover over the execution time for the last update. Active and paused polling show their status in the footer. **Copy CSV** and **Download CSV** include all rows that pass the grid filters, in their current sort order. **Excel** writes visible data columns in their displayed order and the same filtered and sorted rows to an `.xlsx` workbook. Large q longs and nanosecond timestamps are stored as text to preserve precision. The chart plots the full result by default. When filters are active, click **All rows** or **Filtered rows** in the footer to switch which rows the chart uses. You can also choose **Settings → Chart rows → Follow grid filters and sort** to plot the same rows as the CSV.

Double-click a general-list cell or focus it and press **Enter** to inspect its contents. **Escape** goes back one level or closes the detail view. In **Settings**, choose chart axes or start polling the source process. During polling, changed cells briefly light up in the visible portion of the Grid. Keyed tables match rows by key. Unkeyed tables use the original row position, so a change in the returned order can highlight several rows. Use **Pause** in the footer to stop polling.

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
| Create Authentication Script         | generate and register a starter `.mjs` file        |
| Import Authentication Script         | copy a login module into the vscode-q config folder |
| Forget Authentication Script Credentials | clear saved script passwords and cached tokens |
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
