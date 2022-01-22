# Download

Download a compatible [release](https://github.com/EvanMulawski/BeamMP-EnvSync/releases).

# Server

Copy `Resources` to `<BeamMP-Server-Root>`.

## Configuration

Copy `envsync.config.lua` to `<BeamMP-Server-Root>`. The options are documented in this file.

### Admins

Only admins can run the commands from chat.

If you need to find a BeamMP user ID to configure admins, navigate to the following URL (replace `<your_username>` with the target BeamMP username):

```
https://forum.beammp.com/u/<your_username>.json
```

There will be a `user_id` field in this response. If `user_id` is `123456`:

```lua
options.admins.beammp_123456 = "server owner"
```
