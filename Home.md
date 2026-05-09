[Русский](Home_ru)

# Velitask SDK Wiki

Documentation hub for [Velitask SDK](https://github.com/velitask/velitask-sdk) — the public SDK for developing plugins for [Velitask](https://velitask.com), the video & telemetry synchronization tool.

## Where to start

- **[Quick Start](Quick-Start)** — install the SDK and build your first plugin in 10 minutes.
- **[Plugin Architecture](Plugin-Architecture)** — how plugins are loaded, the lifecycle hooks, the property framework, the reload model.

## API reference

The SDK API is documented through JavaDoc on the source. Once a release is published to JitPack, the JavaDoc HTML is browsable at `https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/<version>/javadoc/`.

In the IDE, hover or `Ctrl+Q` on any SDK class — JavaDoc is the canonical contract for every public and protected member.

## Reference plugins

- **[`plugin-example`](https://github.com/velitask/plugin-example)** — minimal working plugin, the recommended starting point for a fork.
- **[`plugin-official`](https://github.com/velitask/plugin-official)** — the production plugin shipped with Velitask Desktop (speedometer, distance, slope chart, geo map, etc.). Read it as the canonical reference for non-trivial indicators.

## Reference

- [Releases](https://github.com/velitask/velitask-sdk/releases) — published versions of the SDK jar.
- [Issues](https://github.com/velitask/velitask-sdk/issues) — bug reports and feature requests.

## Contributing to documentation

This wiki is open for contributions. Pages are written in Markdown.
Please follow the bilingual convention: each page exists in two versions, e.g. `Home.md` (English) and `Home_ru.md` (Russian), with a language link at the top of each page.
