[Русский](RU-05-dev-loop)

# Development loop

Once the indicator is on the canvas, the main pain is the "rebuild → restart Velitask" cycle. The **Dev API** removes it: a local HTTP endpoint through which Gradle pushes the fresh JAR into the running application and reloads the plugin in place, without a restart and without losing the open project.

## 1. Enable the Dev API (once)

1. Open **Tools → Settings… → Plugin folders**.
2. In the **Dev API (HTTP)** section, enable **Enable local API for plugin reload**.
3. The default port is `19809` (you can change it).

The reload endpoint (the settings window shows it too):

```text
GET http://127.0.0.1:19809/api/plugins/v1/plugin/reload/{uid}
```

`{uid}` is your plugin's identifier (the one returned by `getUID()`). Access is localhost-only.

## 2. A Gradle task to rebuild and reload

Add a task to `build.gradle` that builds the JAR, places it in the plugins folder, and triggers a reload (put your plugin's identifier into `uid`):

```gradle
tasks.register('installAndReload') {
    group = 'velitask'
    description = 'Build jar, install it, and reload the plugin in a running Velitask'
    dependsOn 'jar'

    doLast {
        def home = System.getProperty('user.home')
        def pluginsDir = file("${home}/.velitask/telemitri/plugins")
        pluginsDir.mkdirs()

        def srcJar = jar.archiveFile.get().asFile
        def dstJar = new File(pluginsDir, srcJar.name)
        dstJar.bytes = srcJar.bytes
        logger.lifecycle("[installAndReload] installed: ${dstJar}")

        def port = (project.findProperty('devApiPort') ?: '19809') as int
        def uid  = 'com.example.myplugin'   // your plugin uid (same as getUID())
        def url  = new URL("http://127.0.0.1:${port}/api/plugins/v1/plugin/reload/${uid}")

        try {
            def conn = (HttpURLConnection) url.openConnection()
            conn.requestMethod = 'GET'
            conn.connectTimeout = 3000
            conn.readTimeout = 65000
            logger.lifecycle("[installAndReload] ${url} → ${conn.responseCode}")
        } catch (Throwable ex) {
            logger.warn("[installAndReload] reload skipped: ${ex.message} (is Velitask running? Dev API enabled?)")
        }
    }
}

tasks.named('build').configure { finalizedBy 'installAndReload' }
```

The last line attaches the reload to every build: the IDE's **Build** button runs `gradle build`, and therefore `installAndReload` too.

## 3. The daily loop

1. Velitask is running, your indicator is on the canvas.
2. You edit the code in the IDE.
3. You hit **Build** (or `gradle build` in the console).
4. Velitask reloads the plugin and repaints the canvas with the new version.

If Velitask isn't running or the Dev API is off, the task simply places the JAR and the reload step is skipped; the build won't fail.

> On reload, Velitask creates a new plugin instance in a fresh classloader and unloads the old one. So the plugin must release its resources correctly on unload; what exactly handles that is covered in the `plugin-example` documentation (see [Next steps](EN-06-next-steps)).

> Next: [Next steps](EN-06-next-steps).