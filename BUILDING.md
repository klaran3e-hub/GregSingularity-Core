# Build Core

Set `JAVA_HOME` to your JDK directory and `FORGE_CLIENT_LIBRARIES` to the Minecraft client libraries directory. If the Forge server libraries are separate, set `FORGE_LIBRARIES` to its `net/minecraftforge` directory.

```sh
node src/build.cjs /path/to/modpack/mods
```

The JAR goes in `dist/`.
