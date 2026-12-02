# Connect to a server

Open **This Mac → Network Storage → +** or choose **Go → Connections → Add
Network Connection…**. Search the catalog for **SFTP** or **SMB**, then enter
the endpoint and account your server expects. Start with a folder you know
the account can access. **Use Server Address…** starts from a known address.
**Find Nearby Servers** lists advertised local services when macOS permits
discovery. For iCloud or another synced drive, see [[Work with synced cloud storage]].

## SFTP

SFTP runs over SSH. Choose the sign-in method used by your server: password, server prompts, or an explicitly selected key and optional OpenSSH user certificate. Confirm a new host fingerprint against a trusted source. A changed fingerprint needs attention; saved settings don't override identity checks.

For a company-issued certificate, select the key and certificate through the connection setup. A remembered certificate reference is reread on reconnect so a renewed certificate can be used. Traverse doesn't issue or refresh the certificate itself: run the company's sign-in tool first, connect the VPN when needed, then click the remembered server. The server must provide the SFTP subsystem as well as SSH.

## SMB

Choose the intended share and account. Available operations depend on that share's permissions and the connection's capabilities. Remote text editing requires the supported encrypted connection. A displayed permission or a successful listing is an observation, not proof that a later write will be accepted.

## Fewer steps next time

Remembering the server and saving a password are separate choices. Remembered entries appear in the sidebar and This Mac; opening one reuses the retained endpoint and available sign-in details. Saved passwords, where offered, are held in macOS Keychain.

Missing credentials, an expired certificate or changed host identity can still require you. Restoring a workspace does not automatically connect or restart a transfer.

## Work with your files

Use a local Traverse pane as the destination for file, group or folder downloads. Upload, Download, Move, remote Copy and editor Save have their own result and limits. Existing names are protected; eligible completed downloads support Undo after reopening the app.

If a write is denied, check the account's permission on that exact destination. On Linux, being able to write inside your home folder does not mean you can write to `/home` itself. A failed or uncertain operation should be reviewed before retrying.

The [server guide](https://github.com/Respawn-Studios/Traverse/blob/main/docs/guides/features.md#sftp-and-smb) explains the current scope. Please don't post keys, passwords, PINs or private hostnames when asking for help.
