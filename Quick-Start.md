# Quick Start

[Русский](Quick-Start_ru)

Build your first Velitask plugin in 10 minutes — a minimal indicator that draws "Hello, Velitask!" on the canvas. Once it works, expand it with the SDK's property and sensor APIs (see [Plugin Architecture](Plugin-Architecture)).

## Prerequisites

- **JDK 21** or newer.
- **Gradle 8+** (or Maven; the snippets below use Gradle).
- **Velitask Desktop** installed locally — you'll either drop the built JAR into its plugins folder or point Velitask at your build directory (Settings → **Plugin folders**) so the freshly compiled JAR is picked up automatically. See Step 6.

## 1. Add the SDK dependency

Add the JitPack repository and the SDK as `compileOnly` (the host application provides the SDK at runtime — never bundle it into the plugin JAR).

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

Replace `1.0.+` with a specific version if you want to pin (see [Releases](https://github.com/velitask/velitask-sdk/releases)).

## 2. Create the plugin class

```java
package com.example.helloplugin;

import com.velitask.sdk.IIndicator;
import com.velitask.sdk.IPlagin;

public class HelloPlagin implements IPlagin {

    @Override
    public String getUID() {
        return "com.example.helloplugin";
    }

    @Override
    public String getVersion() {
        return "1.0.0";
    }

    @Override
    public IIndicator[] defineIndicators() {
        return new IIndicator[]{ new HelloIndicator() };
    }
}
```

The `getUID()` value identifies the plugin in saved projects, in the runtime registry, and in DB ownership rows. Use reverse-domain convention; do **not** change it between versions — projects already using the old uid would orphan their indicators.

## 3. Create the indicator

```java
package com.example.helloplugin;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.properties.IProperty;
import java.awt.Color;

public class HelloIndicator extends Indicator {

    @Override
    public String getName() {
        return "hello";
    }

    @Override
    public String getTitle() {
        return "Hello indicator";
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[0];
    }

    @Override
    public IndicatorContext createContext(
            IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new IndicatorContext(player, canvas);
    }

    @Override
    public void render(IndicatorContext ctx) {
        ctx.graphics.setColor(Color.WHITE);
        ctx.graphics.drawString("Hello, Velitask!", 20, 40);
    }
}
```

This indicator declares no user-configurable properties and ignores sensor data — it just draws a fixed string. The next step in your plugin's evolution is to add properties (font, color) and bind a sensor (distance, speed, etc.) — see the SDK property classes and the `plugin-example` repo.

## 4. Configure the JAR manifest

Tell Gradle to add the `Velitask-Plugin-Class` manifest attribute pointing at the plugin entry point. Without it Velitask cannot discover the plugin.

```gradle
jar {
    manifest {
        attributes(
            'Velitask-Plugin-Class': 'com.example.helloplugin.HelloPlagin'
        )
    }
}
```

## 5. Build the JAR

```bash
./gradlew jar
```

The result lands in `build/libs/<project>-<version>.jar`.

## 6. Install the plugin

Two options.

### Option A — drop the JAR into the default folder

Copy the JAR into Velitask's plugins folder:

| OS      | Path                                |
|---------|-------------------------------------|
| Windows | `%USERPROFILE%\.velitask\plugins\`  |
| macOS   | `~/.velitask/plugins/`              |
| Linux   | `~/.velitask/plugins/`              |

### Option B — point Velitask at your build directory (recommended for development)

In Velitask, open **Settings → Plugin folders** and add the path to your project's `build/libs/` directory. Velitask will load the JAR from there — no copying needed each time you rebuild.

---

Restart Velitask. Your plugin appears in the indicator picker; drag it onto a project canvas to verify the "Hello, Velitask!" text renders.

## 7. Hot-reload during development (optional)

Once the plugin works end-to-end, the next pain point is the rebuild–restart loop. Velitask exposes a local Dev API that lets Gradle push a new JAR into the running app and reload the plugin in place — no restart, no loss of the current project.

**One-time Velitask setup:**

1. Open Velitask, go to **Settings → Plugin folders**.
2. Enable **Dev API (HTTP)** (default port `19809`).

**Add the task to your `build.gradle`:**

```gradle
// Hot-reload: copy jar into Velitask plugins folder + trigger reload via Dev API.
tasks.register('installAndReload') {
    group = 'velitask'
    description = 'Build jar, install, and reload plugin in running Velitask'
    dependsOn 'jar'

    doLast {
        def home = System.getProperty('user.home')
        def pluginsDir = file("${home}/.velitask/plugins")
        pluginsDir.mkdirs()

        def srcJar = jar.archiveFile.get().asFile
        def dstJar = new File(pluginsDir, srcJar.name)
        dstJar.bytes = srcJar.bytes
        logger.lifecycle("[installAndReload] installed: ${dstJar}")

        def port = (project.findProperty('devApiPort') ?: '19809') as int
        def uid  = 'com.example.helloplugin'  // ← your plugin uid (must match getUID())
        def url  = new URL("http://127.0.0.1:${port}/api/plugins/v1/plugin/reload/${uid}")

        try {
            def conn = (HttpURLConnection) url.openConnection()
            conn.requestMethod = 'GET'
            conn.connectTimeout = 3000
            conn.readTimeout = 65000
            logger.lifecycle("[installAndReload] ${url} → ${conn.responseCode}")
        } catch (Throwable ex) {
            logger.warn("[installAndReload] reload failed: ${ex.message} (Velitask not running or Dev API disabled?)")
        }
    }
}

// Auto-trigger after every build — IntelliJ / NetBeans "Build project" runs `gradle build`.
tasks.named('build').configure { finalizedBy 'installAndReload' }
```

**Daily workflow:**

1. Velitask is running with your indicator placed on a project canvas.
2. Edit code in your IDE.
3. Run **Build** (IDE shortcut, or `./gradlew build`).
4. Velitask reloads your plugin and redraws the canvas with the new version automatically.

If Velitask isn't running or the Dev API is off, the task installs the JAR and only the reload step is skipped — the build still succeeds.

For a production-grade variant of this task with full error handling, see [`plugin-official/build.gradle`](https://github.com/velitask/plugin-official/blob/main/build.gradle).

## Next steps

- [Plugin Architecture](Plugin-Architecture) — how plugins are loaded, the lifecycle hooks, the property framework, the reload model.
- [`plugin-example`](https://github.com/velitask/plugin-example) — a slightly larger reference plugin with properties and a real sensor binding.
- [`plugin-official`](https://github.com/velitask/plugin-official) — full-featured production plugin (speedometer, distance, slope chart, geo map, etc.) used as the canonical reference.
