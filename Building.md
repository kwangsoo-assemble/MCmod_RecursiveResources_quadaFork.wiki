# Building

```bash
# JDK 21
./gradlew build
# → build/libs/recursive-resources-2.7.2.1+1.21.8.jar
```

## Files changed or added by the fork

| File | What |
|---|---|
| `gradle.properties`, `fabric.mod.json` | 1.21.8, version, fork name, repository links, `suggests: iris` |
| `util/ResourcePackUtils.java` | Overlay pack location is the base pack. |
| `shader/ShaderpackTree.java` | Builds the shader pack list (paths only, knows nothing about the game). |
| `mixin/iris/ShaderpackDirectoryManagerMixin.java`, `recursiveresources.iris.mixins.json`, `mixin/RrMixinPlugin.java` | Hooks the Iris list function. Skipped when Iris is absent. |
