[← q Professional](../README.md)

# Connect to q processes

[Add a process](#add-a-process) · [Passwords](#process-passwords) · [Manage credentials](#manage-credentials) · [Tags](#tags) · [Import and export](#import-and-export) · [Discovery](#discovery)

## Add a process

1. Open **q Professional** in the Activity Bar. In **Processes**, choose **Add Process**.
2. Enter the hostname and IPC port of a running q process. Give it a label and optionally add tags. Match **Enable TLS** to the server configuration.
3. Choose **Sign in with** for a direct login, shared profile or [JavaScript authentication script](authentication.md). **Save to file** stores the password in plaintext by default. Choose **Change** to use another storage option.
4. Select **Test connection** to check the login without running a startup script. Choose **Create process**, then click its row to connect.

![Process editor with connection settings, authentication method and password storage options](images/process-config.png)

To edit a saved process, hover over its row and select the pencil. **Test connection** works before you make changes. **Save changes** becomes available after an edit and shows **Saving…** while the configuration is written. Open **Advanced settings** for the startup script and provider tools.

## Work with several processes

Click a process to make it active. Hover over any **Active** or **Connected** row and click **Disconnect from Process** to close just that connection. You can disconnect a background process without switching to it. This works for both saved and discovered processes.

The header shows how many processes are connected. Use the filter icon to show only connected processes. Right-click a process to mark it as a favorite, copy its label for an agent query, or duplicate its configuration. Favorites appear at the top with their tag path. A duplicate opens as a new process with a blank password. Hover over a saved process to edit it. Right-click to tag or delete it.

Click the process name at the top of a q or k editor, or use **Bind Editor to Process…**. Run Line, Selection and Block use that destination while the document stays open, including in split editors. **Follow Active Process** clears the binding. The Explorer continues to follow the active process. If the document or destination changes while a query is being prepared, check the destination and run the query again.

For running queries, see [timeouts and queues](reference.md#connections-and-queries) and [comparing multiple processes](querying.md#run-on-multiple-processes).

## Process passwords

**Save to file (legacy, plaintext)** is the default for new process and Discovery logins. Anyone with access to `process-cfg.json`, `discovery-server-cfg.json` or their backups can read these passwords. Keep the files private and out of source control. Local writes use owner-only permissions on POSIX.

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

### Share a login

To reuse a password, choose **Sign in with → Create shared profile…**. Enter a name such as `desk`, choose the method, enter the account and save the process. On another process, select the entry under **Saved profiles**. The account and provider are filled in automatically. Approve each destination before it receives the login. Scripts still obtain separate q credentials for each process.

Changing a shared password affects other approved destinations after confirmation. Forgetting one process removes its access and keeps the login for other approved processes. Process exports omit profile names and imported processes require you to choose a profile again.

### Migrate existing passwords

Automatic migration is off by default. To migrate old direct and Discovery passwords without an explicit storage choice, enable `q-processes.cfg.migrateFilePasswords` and reload the window. Migration skips entries explicitly saved in file mode. Set the new-login default separately. Exports omit credentials, secret references and shared profile names. Older exports and backups may contain plaintext passwords.

## Manage credentials

Open **Manage Credentials…** from the Processes or Discovery sidebar menu, either configuration editor, or the Command Palette. The panel groups shared profiles by name, account and authentication method. Individual logins and Discovery servers appear in separate groups.

- Search by profile, process, tag, account, host or provider. The filter counts reflect your search. **Needs attention** highlights missing passwords, pending approvals, script changes, unavailable providers, storage errors and sessions that need to reconnect.
- **Test** checks a direct q login with a temporary connection, runs a JavaScript provider without reusing its cached token, or requests the Discovery endpoint without replacing discovered processes. A script test checks the provider. Use **Test connection** in Process Config to verify the returned q credentials.
- Use the pencil to edit a login. Select rows or a group for bulk changes. Changing filters clears the selection. Collapsing a group removes its rows from the selection. The panel remembers collapsed groups in this workspace and expands matches temporarily during searches.
- **Change shared password** updates all approved destinations in the profile. Review the list before confirming, including destinations outside your filter. **Revoke access** removes just that destination. Removing the last approval deletes the shared password.
- **Forget** switches a saved file login or Discovery server to **Ask every time**. **Retry failed** repeats the action only for unsuccessful selections. Password changes use a masked VS Code input and update the local login. They do not reset your account password on the server.

To move selected passwords, click **File**, select the logins and choose **Move to secure storage**. Confirm the destinations. Script logins can require approval and a new sign-in. Successful moves remove the plaintext password from the current configuration. Old backups are unchanged. The default for new logins stays **Save to file**.

Changing a script invalidates its approval. After the next successful remembered sign-in, the extension removes the previous tracked secret or shared approval for that destination. If you no longer have the script, use **Forget**. Older script versions that predate tracking may require **Forget Authentication Script Credentials**, which clears saved script credentials across providers.

## Tags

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

Right-click a tag folder to connect or disconnect its processes, including nested tags. Review entries with startup scripts first. Tag counts such as `prod (3/8)` include nested tags and favorites. The plug icon marks a connected process. Disconnected rows are dimmed, and the icon changes while a query runs or a login needs attention. Hover for connection status, last connection time, login duration and the round-trip time of the initial q version check.

## Import and export

**Export Processes** writes a JSON array of connection configurations without passwords, tokens or local secret references. The suggested filename is `q-server-cfg.json`. **Import Processes** validates the entire file before saving. If the extension detects a damaged saved configuration, it keeps a backup when you next save.

## Discovery

Expand **Discovery** to configure an HTTP or HTTPS endpoint returning a list of `{host, port, label}` records. Refresh a server to populate Processes. Hover over the server for its process count and last refresh time. A failed refresh shows a warning and offers **Retry Discovery**. Use **… → Reload Discovery Server Configuration** to reread the local list of servers. The TLS checkbox configures connections to the discovered q processes.

Use **Test connection** to check the HTTP response without saving or refreshing the process list. Discovery uses the same [password storage choices](#process-passwords). Keep credentials out of the URL. For **Ask every time**, authenticated refreshes are manual and new q connections prompt separately. If a secure password becomes unavailable, edit that server to restore it.
