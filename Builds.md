# Builds

Since 2026-12-18, `main` is the Minecraft 26.4.1 build.
The 1.21.8 build lives on the [`1.21.8`](https://github.com/kwangsoo-assemble/MCmod_FiguraFlashback/tree/1.21.8) branch.
Both builds do the same things.

| | 26.4.1 (`main`) | 1.21.8 (`1.21.8` branch) |
|---|---|---|
| Mod version | `0.1.0+26.4.1` | `0.1.0` |
| Java | 25 | 21 |
| Requires | Fabric Loader 0.20.1+, Fabric API `0.169.5+26.4.1`, Figura fork 26.4.1, Flashback `0.50.0`+ | Fabric API, Figura fork `0.1.6.5`+, Flashback `0.39.10`+ |
| Release tags | `v<version>+26.4.1` | `v<version>` |

## What differs on 26.4.1

- 26.4.1 has no `LevelRenderer.renderEntity`, so hidden players are cut in `EntityRenderDispatcher.shouldRender`.
  The result is the same as on 1.21.8.
- Two APIs were renamed: `ResourceLocation` is now `Identifier`, and `PayloadTypeRegistry.playS2C()` is now `clientboundPlay()`.

## Building

Flashback is only reached through reflection and `@Pseudo` mixins.
No Flashback jar is needed to compile, and Flashback must not be redistributed, so it is not in this repository.

26.4.1 (`main`): JDK 25, Loom 1.19.7 without mappings (26.x is not obfuscated), Gradle 9.8.

```bash
# put the Figura fork jar in .libs/
#   .libs/figura-0.1.6.25+26.4-fabric-mc.jar
./gradlew build
# -> build/libs/figura_flashback-0.1.0+26.4.1.jar
```

1.21.8 (`1.21.8` branch): JDK 21.

```bash
# .libs/figura-0.1.6.5+1.21.8-fabric-mc.jar
./gradlew build
# -> build/libs/figura_flashback-0.1.0+1.21.8.jar
```
