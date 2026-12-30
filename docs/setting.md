## Setting

There are a handful of settings available for SFTP, and they can be changed:

- On Windows/Linux: File --> Preferences --> Settings
- On macOS: Code --> Preferences --> Settings

### debug
Adds debugging output to the SFTP output panel. <br>
You can view the login in `View --> Output --> SFTP`.  Changing this requires VSCode to be reloaded.

| Key | Value | Default |
| --- | --- | --- |
| *debug* | *boolean* | *false* |

```json
{
  "name": "My Server"
}
```

### downloadWhenOpenInRemoteExplorer
Change the default behavior from `View Content` to `Edit in Local` when opening files in the Remote Explorer.

| Key | Value | Default |
| --- | --- | --- |
| *debug* | *boolean* | *false* |

```json
{
  "name": "My Server"
}
```

### showSyncOptions
Shows or hides together "Sync Local -> Remote", "Sync Remote -> Local" and "Sync Both Directions" in the folder context menu of the Explorer. They are hidden by default to avoid accidental clicks. The commands remain available in the Command Palette.

| Key | Value | Default |
| --- | --- | --- |
| *showSyncOptions* | *boolean* | *false* |

```json
{
  "sftp.showSyncOptions": true
}
```
