[← q Professional](../README.md)

# Sign in through a JavaScript provider

Use a JavaScript module to sign in through a company API before connecting to a q process. You control the request and response format. The extension calls your function and uses the returned credentials for the q IPC login.

> Review the script and its imports before trusting them. They run with your user permissions and can read the password. For direct logins or saved profiles, see [process passwords](connections.md#process-passwords).

[Setup](#create-or-import-a-script) · [Login function](#write-your-login-function) · [Company libraries](#reuse-a-company-library) · [Settings](#settings-and-credentials)

## Create or import a script

1. Open **Add Process** or **Edit Process** and fill in the q host, port and username. Enable TLS if the q service supports it.
2. Choose **Advanced settings → Create script…** for a starter file or **Sign in with → Import authentication script…** for an existing `.mjs` file. Give it a name such as `Company SSO`. The same actions are available in the Command Palette as **q-pro: Create Authentication Script** and **q-pro: Import Authentication Script**.
3. If you created a script, replace the example endpoint, request fields and response mapping. Save the file. Select its name under **Sign in with**.
4. Choose **Advanced settings → Test authentication** to run the script and validate the result. Review the script path, account and destination before trusting it. You can enter a password in Process Config or wait for the VS Code sign-in prompt. A password-free script handles sign-in itself.
5. Use **Test connection** to verify the q login before saving. This opens a separate connection, reports the q version and round-trip time for the version check, then closes it. It leaves the active session alone and skips the startup script. Save the process when ready.

**Import authentication script…** copies the selected file into the vscode-q config folder. Choose **Open Copy** in the notification to review or edit the copy that will run. Moving, editing or deleting the original has no effect on the copy. **Create script…** uses the file at the location you choose in the save dialog. Neither command writes to VS Code settings or runs the script. Testing or connecting runs the script. Saving a new password for file, session or secure storage also validates it through the script.

### Find and manage the installed copy

Each provider has its own `auth-providers/<provider name>/` folder inside the vscode-q config directory. For Remote SSH, WSL or a dev container, look on the extension host.

| Platform | Default provider directory |
| --- | --- |
| Linux | `~/.config/vscode-q-professional-nodejs/auth-providers/` (uses `$XDG_CONFIG_HOME` when set) |
| macOS | `~/Library/Preferences/vscode-q-professional-nodejs/auth-providers/` |
| Windows | `%APPDATA%\vscode-q-professional-nodejs\Config\auth-providers` |

Select a provider and choose **Advanced settings → Manage script…** to open the script or edit its path, password policy and timeout in `provider.json`. **Archive provider** moves its folder to `archived-auth-providers` after confirmation. To restore it, move the folder back under `auth-providers` with its original name and reopen Process Config. Providers defined in User Settings are managed there.

### Choose a password policy

Set the provider's `password` field in `provider.json` or its User Settings entry. For example, a company script that exchanges a password for a token can use `{"path":"login.mjs","password":"required","timeout":30}` in its own `provider.json`.

| `password` | Sign-in behavior |
| --- | --- |
| `"required"` | Require a nonempty login password before running the script. |
| `"optional"` (default) | Allow a blank login password. Existing scripts use this mode. |
| `"none"` | Hide the password control, skip the password prompt and pass an empty string to the script. |

The script still returns the q IPC credentials in every mode. A password-free provider can return a token in the result's `password` field.

**Migrating from the former custom authentication extension** — edit each affected process and select a script or explicitly choose **Username and password**. Connections are blocked until you choose a method. Enter your password again when prompted.

## Write your login function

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

### Inputs and returned credentials

| Function input | Meaning |
| --- | --- |
| `username`, `password` | Login name from Process Config and the password from the form, VS Code prompt or secure storage |
| `host`, `port`, `label` | Destination hostname, numeric port and process label |

Return an object or a promise resolving to one. The required `user` and `password` fields are the **q IPC credentials**. For token login, return the token as `password`. Both must be nonempty printable ASCII strings. The user name cannot contain a colon. Throw an error to stop the connection if sign-in fails.

The optional `expiresIn` is the token lifetime in seconds as a positive number. With **Trust for Session** or **Trust and Remember**, the extension can reuse the token for reconnects until 30 seconds before expiry. Omit `expiresIn` for single-use tokens. **Test authentication** bypasses the token cache. An open q connection continues to use its existing session.

## Reuse a company library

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

## Settings and credentials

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

### Trust and troubleshooting

- **Use Once** runs the script for one attempt. **Trust for Session** approves a file or session login until the extension host restarts. **Trust and Remember** uses SecretStorage. **Forget Authentication Script Credentials** clears cached credentials and securely saved script passwords. To remove file passwords, use **Manage Credentials…**. Disconnect and reconnect to sign in again.
- Review the script and its dependencies before trusting them. They run with your user permissions and can read the supplied password. Trust is scoped to the script, path, account, host, port, label, tags, password policy and TLS selection. Changes to imported helpers alone do not trigger another trust prompt. Keep scripts and dependencies in a directory you control.
- The login service should use HTTPS. The **Enable TLS** checkbox controls the separate q connection. With TLS enabled, script connections check the q server certificate before sending the token. With TLS disabled, the returned credentials travel in clear text.
- **Export Processes** includes the provider name for script connections. Register the provider under the same name on another machine before connecting. Process exports omit all login credentials.
- If a script fails, check its default export, imports, API response fields and timeout. The extension suppresses script output and exception text to keep credentials out of logs. Use **Test authentication** after editing a helper to force a fresh run.
