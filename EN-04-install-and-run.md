[Русский](RU-04-install-and-run)

# Install and run

The JAR is built — now hand it to Velitask Telemitri and put the indicator on the canvas.

## 1. Where to put the plugin

Telemitri loads plugins from configured folders. There are two ways.

### Option A — the standard plugins folder

Copy the JAR into the user plugins folder. The application connects it on first launch:

| OS | Folder |
|---|---|
| Windows | `%USERPROFILE%\.velitask\telemitri\plugins\` |
| macOS | `~/.velitask/telemitri/plugins/` |
| Linux | `~/.velitask/telemitri/plugins/` |

### Option B — point to the build folder (handy during development)

To avoid copying the JAR after every build, point Telemitri at the `build/libs` folder itself:

1. Open **Tools → Settings...**.
2. Select the **Plugins** category.
3. In the **Plugin folders** list, click **Add…** and choose your project's `build/libs` folder.

Here you can also reorder the folder list (**Up** / **Down**) and remove folders from it (**Remove**).

### Restarting the application

Plugins are loaded once — when the application starts. Telemitri watches the plugin folders in the background and notices a new, changed, or removed JAR, but applies the changes only after a restart:

- a **Plugins changed** notification appears with a **Restart** button;
- in the **Tools → Plugins...** window such a plugin is marked "new — after restart", "changed — after restart", or "removed — after restart", with a **Restart application** button next to it.

This applies to both options: a copied JAR and a JAR in an added build folder.

## 2. Open a canvas

An indicator is drawn on top of the frame in a *Mixel* — the source's composition. To get a canvas:

1. Create or open a project: **File → New Project…** or **File → Open Project…**.
2. Add a source (video, GPX, etc.) to the project if there isn't one yet.
3. Double-click the source in the **Project** panel to open its editor — the Mixel canvas appears in the center.

## 3. Put the indicator on the canvas

1. Open the **Indicators** panel (**View → Indicators**; it is on the left by default).
2. Find your indicator by name in the search box.
3. Drag it from the list onto the canvas — or open the indicator's context menu and choose **Add to mixel**.

The indicator appears on the canvas as a new layer. Select it in the **Layers** panel — on the right, in the **Properties** panel, its settings appear (the very ones declared in the indicator's code).

> **Don't see your indicator in the list?** Check that the JAR is in a connected folder, built without errors, and that the application was restarted after it appeared. The plugin's status is shown in the **Tools → Plugins...** window. Common causes — in the "If something doesn't work" section of [Next steps](EN-06-next-steps).

After the indicator appears on the canvas, set up a convenient development loop: a single build command will install the plugin and restart the application.

> Next: [Development loop](EN-05-dev-loop).