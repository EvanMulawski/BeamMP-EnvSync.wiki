**Note:** This is experimental and not packaged as a plugin/mod would normally be.

# Server Plugin

1. Copy the contents of [server](https://github.com/EvanMulawski/BeamMP.EnvSync/tree/main/src/server) to `<BeamMP-Server-Root>/Resources/Server`.

# Client Mod

1. Compress (ZIP) the contents of [client/BeamMP.EnvSync](https://github.com/EvanMulawski/BeamMP.EnvSync/tree/main/src/client/BeamMP.EnvSync).
2. Verify the contents of the ZIP folder matches the structure of [client/BeamMP.EnvSync](https://github.com/EvanMulawski/BeamMP.EnvSync/tree/main/src/client/BeamMP.EnvSync) (there should not be a folder named `BeamMP.EnvSync` at the root of the ZIP folder).
3. Copy the ZIP folder to `<BeamMP-Server-Root>/Resources/Client`. This will cause clients to download and initialize this mod upon connecting to the server.
