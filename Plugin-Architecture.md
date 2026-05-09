# Plugin Architecture

[Русский](Plugin-Architecture_ru)

This page describes how a Velitask plugin is structured, loaded, and used at runtime — written for developers building their first plugin or maintaining an existing one. If you have not built a plugin yet, start with [Quick Start](Quick-Start) and come back here for the conceptual model.

## What a plugin is

A Velitask plugin is a JAR file that contributes one or more **indicators** (visual components rendered into the project canvas) to the Velitask Desktop runtime. Indicators read sensor data exposed through the Velitask SDK, expose user-configurable settings, and draw themselves into the project layout.

Plugins are loaded dynamically when Velitask starts (or hot-reloaded during development); each lives in its own classloader and can be unloaded without restarting the host.

## JAR layout and manifest

A plugin JAR contains:

```
my-plugin.jar
├── META-INF/MANIFEST.MF
├── com/example/plugin/MyPlagin.class
├── com/example/plugin/MyIndicator.class
├── strings/MyPlugin.properties      (optional localization)
├── sql/setup/                       (optional plugin database schema)
│   ├── create.sql
│   └── upgrade-2.sql
└── ... other classes / resources
```

The manifest declares the entry-point class:

```
Velitask-Plugin-Class: com.example.plugin.MyPlagin
```

The runtime reads this attribute, resolves the class through the plugin's classloader, and instantiates it via the no-arg constructor. The class must implement `IPlagin`.

## Classloading

Each plugin lives in a dedicated **child-first** classloader (`PluginClassLoader`). Practical consequences:

- A plugin's bundled libraries are resolved from the plugin JAR first, the host's classpath second. Two plugins shipping different versions of the same library don't interfere with each other.
- Resources (`.properties`, `.sql`, etc.) addressed by a flat path (`sql/setup/create.sql`) are resolved against the plugin JAR — they don't clash with host or other-plugin resources of the same name.
- All plugin classes are loaded lazily on first reference.
- When the plugin is unloaded, its classloader becomes eligible for GC — provided the plugin released every reference it took (see Lifecycle below).

## Lifecycle

A plugin lives through three lifecycle hooks defined on `IPlagin`:

```
1. constructor (no-arg)        ← plugin instance created
2. onAttach(PluginContext)     ← runtime hands over references
3. (steady state)              ← user adds indicators, projects open/close
4. onDetach()                  ← runtime is about to unload the plugin
```

### `onAttach(PluginContext)`

Invoked once when the plugin is loaded. The plugin receives a `PluginContext` with references to core objects (project access, etc.) and may keep them as long as it releases them in `onDetach()`. This is the place to start background threads, open custom resources, register listeners.

### `onDetach()`

Invoked before the plugin is unloaded — at hot reload, or at application shutdown. The plugin **must** stop background threads, release every host reference it kept, and close own resources (`PluginDatabase` connections, files, native handles). Failing to release references keeps the old classloader alive and leaks memory at every reload.

### `onSourceImported(IFileSource, PluginDatabase)`

Optional hook invoked once per source after import. The plugin reads the source's sensors and computes its own analytics into its `PluginDatabase`. Runs single-threaded — no extra synchronisation needed. The runtime back-fills the hook over every existing source when the plugin is freshly attached or its `getDbVersion()` was bumped, so implementations should be idempotent.

## Plugin database

A plugin may own a private SQLite database, declared by `getDbVersion()` returning a non-zero value. Schema lives in JAR resources:

```
sql/setup/create.sql        ← full schema for the current version
sql/setup/upgrade-2.sql     ← from version 1 to 2
sql/setup/upgrade-3.sql     ← from version 2 to 3
```

The runtime tracks the per-project plugin DB version and runs `upgrade-N.sql` scripts to bring stored data forward when the plugin's `getDbVersion()` returns a higher number than the previously stored one. `create.sql` is executed once on first install.

## Indicators

`defineIndicators()` returns the indicator types the plugin contributes. Each indicator implements `IIndicator` (typically by extending the convenience base class `Indicator`) and provides:

- `getName()` — stable technical id used in saved projects and localization keys;
- `getTitle()` — localized display title;
- `defineProperties()` — array of user-configurable settings;
- `defineMaket(Maket)` — initial layer placement;
- `createContext(Player, Canvas)` — per-frame snapshot of all property state;
- `render(IndicatorContext)` — draws into the canvas using the snapshot.

Render lifecycle per frame:

```
1. createContext(player, canvas)   ← runtime takes a snapshot of all properties
2. render(context)                 ← indicator draws using the snapshot only
```

The snapshot keeps a frame internally consistent even when the user edits a property concurrently.

## Properties

Properties are the user-facing settings of an indicator. The SDK ships a rich library — `FontProperty`, `FontColorProperty`, `ColorProperty`, `BorderProperty`, `TextAlignProperty`, `TextTemplateProperty`, `MeasurementProperty`, sensor / source bindings, etc. Each property:

- exposes a typed get/set value and a default;
- persists its state to/from JSON automatically;
- contributes to the settings panel UI;
- produces a per-frame `Context` snapshot consumed by the indicator's render method.

Properties marked **non-skinnable** (sensor and source bindings) are protected from skin overrides — skins only retouch visual settings, not data wiring.

## Reload caveats

Hot reload (during development or via the dev-control API) destroys the old plugin instance and creates a new one in a fresh classloader. The new instance starts from scratch — no in-memory state is preserved. Anything that needs to survive a reload must be persisted (project file, plugin DB).

When `onDetach()` doesn't fully release references, the old classloader cannot be garbage-collected; subsequent reloads accumulate dead instances. This is the most common reload bug and the main reason `onDetach()` discipline matters.

## See also

- `IPlagin` — entry-point interface
- `IIndicator` — indicator contract
- `Indicator` — convenience base class
- `IndicatorContext` — per-frame render context
- `PluginContext` — host references handed to the plugin
- Property — base class for indicator settings
- [Quick Start](Quick-Start) — install the SDK and build your first plugin in 10 minutes
- Cookbook (TODO)
