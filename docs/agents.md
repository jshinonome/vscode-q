[← q Professional](../README.md)

# Run q queries from Copilot and other extensions

Agent queries are off by default. Only enable processes that agents may access. Use server-side read-only credentials and consider what data the agent will receive.

## Allow a process

1. Right-click the destination in **Processes** and choose **Copy Label for Agent Query**.
2. Open **Preferences: Open User Settings (JSON)**. Add the exact identifier to `q-processes.cfg.agentAllowedProcesses`. Keep the leading comma for an untagged process.
3. Use the same identifier when asking the agent to run a query.

```json
{
  "q-processes.cfg.agentAllowedProcesses": ["dev,rdb"],
  "q-processes.cfg.agentQueryTimeout": 180
}
```

Replace `dev,rdb` with your process label. The timeout is in seconds. A timeout ends the wait for a response. The server may still be running the query.

## Use Copilot

Ask Copilot to prepare the q code and name the target. For example, “Use #qQuery on dev,rdb to list the available tables.” Review the destination and query in the confirmation dialog.

| Tool | Result |
| --- | --- |
| `#qQuery` | Returns the result to Copilot |
| `#qGrid` | Also shows the result in your current [query mode](querying.md#query-modes) |

## Call from another VS Code extension

Pass a q expression and the process identifier to `q-processes.executeQuery`. Specifying the destination leaves the editor’s active process unchanged. Omitting the label uses the active process and still checks the allowlist.

```js
const result = await vscode.commands.executeCommand(
  'q-processes.executeQuery', 'tables[]', 'dev,rdb'
);
if (!result.ok) throw new Error(result.error);
```

The response includes `ok`, `uniqLabel` and `duration`. Tables include `columns`, `rowCount` and `data` (an array of rows). Text uses `output` and failures use `error`.

Put `#qGrid` on a line by itself in the query to also display the result. The extension strips that marker before sending the query to q. The current query mode and wrapper settings apply.
