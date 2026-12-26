[← q Professional](../README.md)

# Set up the q language server

The q language server (qls) provides completion, diagnostics, formatting and navigation for local q and k files. It uses [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) and works offline. Running queries still requires a [q process](connections.md).

## Install and verify

Use qls 2.1.0 or newer with vscode-q 6.2.0 for per-editor process support, background indexing and indentation as you type. Install or upgrade [q-lang-server from PyPI](https://pypi.org/project/q-lang-server/) with `pip install --upgrade q-lang-server` or `uv tool install --upgrade q-lang-server`. Run `qls --version` to check the executable on your `PATH`.

Run **Developer: Reload Window**, then **q-pro: Language Server Status**. Check that the path and version match the installation you intended to use. If VS Code finds a different executable, set `q-lang-server.executablePath` to the full path in User Settings. In a remote window use Remote User Settings.

The same binary works with other LSP clients, including [chili-neovim](https://github.com/jshinonome/chili-neovim).

If the server reports an older or unknown version, VS Code shows a warning once per window. **Show Server Status** identifies the running binary. **Configure Executable** lets you select another installation. **Copy Upgrade Command** copies the pip command without running it.

## Index your workspace

Open **q-pro: Language Server Status** to see whether the index is updating or ready. You can keep editing during a scan. Workspace results may be incomplete until the scan finishes. Unsaved buffers take precedence over files on disk.

The offline language server indexes q and k files matched by `q-lang-server.sourceFiles.includeGlob` and skips paths matched by `q-lang-server.sourceFiles.ignoreGlob`. In a multi-root workspace, set these in a folder’s `.vscode/settings.json` to override the workspace defaults for that folder. Changes take effect while the editor is running. Run **q-pro: Language Server Status** to see any invalid pattern and where it was configured.

By default qls indexes q and k files under `src`. To include files anywhere in the workspace, put these patterns in `.vscode/settings.json`.

```json
{
  "q-lang-server.sourceFiles.includeGlob": ["**/*.q", "**/*.k"],
  "q-lang-server.sourceFiles.ignoreGlob": ["**/build/**", "**/node_modules/**"]
}
```

## Navigate and refactor

| Action | Shortcut or command |
| --- | --- |
| Go to definition | **F12** |
| Find references | **Shift+F12** |
| Rename a symbol | **F2** |
| Find a workspace symbol | **Ctrl+T** |
| List symbols in this file | **Ctrl+Shift+O** |
| Explore incoming and outgoing calls | **Show Call Hierarchy** |
| Select nested expressions | **Expand Selection** and **Shrink Selection** |

### Navigate qSQL columns

In a qSQL query, press **F12** on a column to open its declaration in an indexed table literal. For example, `select price from trade` can lead directly to `price` in `trade:([]price:10 20)`. To improve parsing accuracy, add `;` to mark the end of a statement when needed.

- Press **F2** on a column to rename its workspace declaration and uses in queries against that table. Navigation and rename follow top-level copies such as `snapshot:trade`.
- **F12**, **Shift+F12** and **F2** also work on literal column lookups such as ``trade[`price]``. On a keyed table, a single symbol selects a row by key.

### Follow columns through a query

```q
trade:([]price:10 20;qty:3 4);
small:select px:price,qty from trade;
select px,qty from small
```

In the last line, **F12** on `px` opens the alias in the second line. **F12** on `qty` opens its original declaration. Renaming `px` leaves `price` unchanged. Give computed columns explicit names so qls can identify the result.

### Bind an editor to a process

Use **Bind Editor to Process…** when two processes have different schemas. Completions, hovers, definitions and partition warnings use the bound connection. **Follow Active Process** restores the default. Disconnecting a bound process leaves workspace analysis available. The sidebar still follows the active process.

Check **Language Server Status** for **Per editor** support. With older servers, the extension continues to send the active process inventory.

### Load scripts

Type `\l pri` to complete a script filename. Press **F12** on `pricing.q` in `\l pricing.q` to open it using the connected local process’s directory or choose from matching workspace files. Renaming a q or k script in Explorer offers to update matching `\l` paths.

## Completion and diagnostics

- Completion for local identifiers, namespace members, process symbols and qSQL columns. Select a function suggestion to see its signature or built-in usage.
- Parameter-name inlay hints for literal arguments, including projected calls
- Signature help, function hover and semantic highlights
- Comments immediately above a function appear in hover, completion details, and signature help. **Quick Fix** can correct a misspelled identifier when it has one close match in scope.

## Linter and formatter directives

Enable **Editor: Format On Type** (`editor.formatOnType`) to indent a new line inside brackets and align a closing `]`, `)` or `}`. Only leading whitespace changes. The outer closing delimiter retains one space so q treats it as a continuation.

To format part of a q or k file, select one or more expressions and run **Format Selection** from the Command Palette.

- `// q-lang-server-ignore-linter` — ignore linter for the following block
- `// q-lang-server-ignore-formatter` — ignore formatter for the following block

See [shortcuts](reference.md#shortcuts) to run a complete function or namespace statement with **Ctrl+E**.
