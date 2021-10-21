**Note:** This is experimental and not packaged as a plugin/mod would normally be. Tested with **BeamNG.drive v0.23.5.2**, **BeamMP v4.1.2**, and **BeamMP Server v2.3.3**.

# Server Plugin

1. Copy the contents of [server](https://github.com/EvanMulawski/BeamMP.EnvSync/tree/main/src/server) to `<BeamMP-Server-Root>/Resources/Server`.
2. Place any required Lua modules in `<BeamMP-Server-Root>/lua`.
3. Create an `envsync.json` file in `` for configuration. Edit these settings as you see fit.

## envsync.json

Any settings not specified will revert to a default value.

```json
{
    "timeOfDay": {
        "dayLengthRealTimeSeconds": 600,
        "serverWorldStartTime": "10:00",
        "daytimeScale": 1,
        "nighttimeScale": 2,
        "azimuth": 0,
        "fixed": false
    },
    "syncRate": 30
}
```

# Client Mod

1. Compress (ZIP) the contents of [client/BeamMP.EnvSync](https://github.com/EvanMulawski/BeamMP.EnvSync/tree/main/src/client/BeamMP.EnvSync). ⚠️ Windows built-in command-line compression tools (PowerShell's `Compress-Archive` and `System.IO.Compression.ZipFile`) do not appear to work (BeamMP client mod manager will fail to initialize the mod) - use `tar` (now ships with Windows 10) or via the Windows Explorer UI (Send to > Compressed (zipped) Folder).
2. Verify the contents of the ZIP folder matches the structure of [client/BeamMP.EnvSync](https://github.com/EvanMulawski/BeamMP.EnvSync/tree/main/src/client/BeamMP.EnvSync) (there should NOT be a folder named `BeamMP.EnvSync` at the root of the ZIP folder).
3. Copy the ZIP folder to `<BeamMP-Server-Root>/Resources/Client`. This will cause clients to download and initialize this mod upon connecting to the server.
