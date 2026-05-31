[Русский](RU-06-next-steps)

# Next steps

Your own indicator on the canvas, a working loop with hot reload — the foundation is ready. Next comes the substantive part: what the indicator shows and how it looks. This documentation is a general guide to the plumbing; API details and techniques live in three places.

## Reference plugins

- **[plugin-example](https://github.com/velitask/plugin-example)** — the minimal plugin you forked. Its code and wiki break down the "skeleton": the plugin class, the indicator, declaring properties, localization, the DB schema. The best starting point when you need to understand "how it works in the small".
- **[plugin-official](https://github.com/velitask/plugin-official)** — the production plugin shipped with Velitask (speedometer, distance, slope chart, map, etc.). The canonical reference for non-trivial indicators: reading sensors, drawing charts and maps, skins, figures. Look at it when your indicator outgrows "hello world".

## JavaDoc

The exact contract of every SDK class and method is in the JavaDoc:

- in the IDE — hover or `Ctrl+Q` on any SDK class;
- online, after a release is published to JitPack: `https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/<version>/javadoc/`.

JavaDoc is the primary source for signatures and behavior. Conceptual overviews (this course, the plugin wikis) complement it — they don't replace it.

## What to look for by task

| I want to… | Where to look |
|---|---|
| understand the plugin entry point, version, list of indicators | `IPlagin` (JavaDoc) + `plugin-example` |
| draw an indicator and declare settings | `IIndicator` / `Indicator` (JavaDoc) + `plugin-example` |
| add user properties (color, font, text template, SVG) | the `properties` package (JavaDoc) + `plugin-official` |
| read source data (speed, distance, coordinates) | `ISource` / sensors (JavaDoc) + `plugin-official` |
| have the plugin's own database | `PluginDatabase` (JavaDoc) + `plugin-example` |
| localize strings | localization in `plugin-example` |

## If something doesn't work

- **The plugin didn't appear in the indicator list** — check that the JAR is in a connected folder, the manifest contains `Velitask-Plugin-Class`, and the named class implements `IPlagin`. An indicator is visible only when compatible with the current source type.
- **The plugin didn't load / an error on load** — Velitask checks the plugin's bytecode against a whitelist of allowed APIs. If the plugin accesses forbidden classes (network, file system, launching processes), loading is rejected. The allowed APIs and restrictions are covered in the `plugin-example` documentation.
- **Fresh edits aren't applied** — make sure the Dev API is on and the `installAndReload` task actually triggers the reload (see [Development loop](EN-05-dev-loop)).

---

Back to the start: [Introduction](EN-01-introduction) · [Home](Home).