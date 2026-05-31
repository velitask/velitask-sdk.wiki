[Русский](RU-03-build-and-connect)

# Build and connect the SDK

Here we go over what, in a plugin project, is responsible for connecting the SDK and for making Velitask recognize the built JAR. In [plugin-example](https://github.com/velitask/plugin-example) all of this is already set up — below we explain what each piece does, so you can reproduce it in your own project.

## Connecting the SDK

The SDK is published through [JitPack](https://jitpack.io/#velitask/velitask-sdk). In `build.gradle` you need the JitPack repository and the SDK dependency:

```gradle
plugins {
    id 'java'
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.velitask:velitask-sdk:1.0.+'
}
```

The key point is **`compileOnly`**. The SDK is needed only for compilation: at runtime it is provided by the Velitask application itself. If you bundle the SDK inside the plugin JAR (`implementation` instead of `compileOnly`), the classes get duplicated and the plugin won't load. So the SDK is always `compileOnly`.

`1.0.+` takes the latest version of the `1.0` branch. For a reproducible build, replace it with a specific version from [Releases](https://github.com/velitask/velitask-sdk/releases).

## The JAR manifest

Velitask finds a plugin by an attribute in the JAR manifest. Without it, the application won't recognize it as a plugin. It's configured in the `jar` task:

```gradle
jar {
    archiveBaseName = 'my-indicator'

    manifest {
        attributes(
            'Velitask-Plugin-Class': 'com.example.myplugin.MyPlagin',
            'Velitask-Plugin-Localization': 'strings/strings'
        )
    }
}
```

| Attribute | Purpose |
|---|---|
| `Velitask-Plugin-Class` | **Required.** The fully qualified name of the plugin's entry-point class. This class must implement the `IPlagin` interface. Velitask instantiates exactly this class on load. |
| `Velitask-Plugin-Localization` | Optional. The base path to localization files inside the JAR (e.g. `strings/strings` → `strings/strings.properties`, `strings/strings_ru.properties`). |

The entry point and the indicator itself are your plugin's code; in [plugin-example](https://github.com/velitask/plugin-example) they're already written, and how they work is covered in that project's documentation (see [Next steps](EN-06-next-steps)). At this step it's enough to know: the class from `Velitask-Plugin-Class` implements `IPlagin` and returns a list of indicators.

## Building the JAR

```bash
gradle jar
```

The result is `build/libs/<archiveBaseName>-<version>.jar`. That's the finished plugin: a single file you'll hand to Velitask in the next step.

> Next: [Install and run](EN-04-install-and-run).