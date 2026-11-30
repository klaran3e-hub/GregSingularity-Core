# Build Core

The layout matches the [GregSingularity](https://github.com/klaran3e-hub/GregSingularity) repository, where Core is developed:

- `addons/gtibd-core`: Java sources, mixins, recipe catalog and resources
- `pack/overrides/kubejs`: scripts, assets and data baked into the JAR
- `tools`: texture, tooltip, quest and catalog generators

You need Java 17 and Node.js 20 or newer. Set `JAVA_HOME` to the JDK, `FORGE_LIBRARIES` to the Forge server `libraries/net/minecraftforge` directory and `FORGE_CLIENT_LIBRARIES` to the client `libraries` directory. The mods directory must contain one JAR each of KubeJS, Rhino, Ad Astra, Botarium, Resourceful Lib, GregTech CEu Modern, JEI, Jade, PneumaticCraft: Repressurized and PipIO 1.1.1, plus Embeddium and Oculus (or Emberbium and Emberlens). If the graphics mods sit elsewhere, set `GREGSINGULARITY_GRAPHICS_API` to that directory.

```sh
node addons/gtibd-core/build.cjs /path/to/modpack/mods [version] [temp directory]
```

The JAR goes to `dist/GregSingularity-Core-<version>/`, or to `GREGSINGULARITY_CORE_OUTPUT` when it is set.
