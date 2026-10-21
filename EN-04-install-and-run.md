[Русский](RU-04-install-and-run)

# Install and run

The JAR is built — now hand it to Velitask and put the indicator on the canvas.

## 1. Where to put the plugin

Velitask loads plugins from configured folders. There are two ways.

### Option A — the standard plugins folder

Copy the JAR into the user plugins folder:

| OS | Folder |
|---|---|
| Windows | `%USERPROFILE%\.velitask\telemitri\plugins\` |
| macOS | `~/.velitask/telemitri/plugins/` |
| Linux | `~/.velitask/telemitri/plugins/` |

### Option B — point to the build folder (handy during development)

To avoid copying the JAR after every build, point Velitask at the `build/libs` folder itself:

1. Open **Tools → Settings…**.
2. Select the **Plugin folders** category.
3. Click **Add…** and choose your project's `build/libs` folder.

Changes apply immediately — Velitask rescans the folders in the background, no restart needed. In the same category the folder list can be reordered (**Up** / **Down**) and removed (**Remove**).

## 2. Open a canvas

An indicator is drawn on top of the frame in a *Mixel* — the source's composition. To get a canvas:

1. Create or open a project: **File → New Project…** or **File → Open Project…**.
2. Add a source (video, GPX, etc.) to the project if there isn't one yet.
3. Double-click the source in the **Project** panel to open its editor — the Mixel canvas appears in the center.

## 3. Put the indicator on the canvas

1. Open the **Indicators** panel (**View → Indicators**; on the left by default).
2. Find your indicator by name in the search box.
3. Drag it from the list onto the canvas — or open the indicator's context menu and choose **Add to Mixel**.

The indicator appears on the canvas as a new layer. Select it in the **Layers** panel — on the right, in the **Properties** panel, its settings become available (the very ones declared in the indicator's code).

> **Don't see your indicator in the list?** An indicator is shown and can be added only if it's compatible with the data type of the current source. Also check that the JAR is in a connected folder and built without errors. Common causes and how to investigate them — in [Next steps](EN-06-next-steps) and the `plugin-example` documentation.

After the indicator appears on the canvas, set up a convenient development loop so edits are picked up without manual copying and restarts.

> Next: [Development loop](EN-05-dev-loop).