[Русский](RU-Home)

# Velitask SDK — Developer Documentation

Documentation for developing plugins for [Velitask Telemitri](https://velitask.com) — a telemetry video editor that synchronizes video and telemetry.

This section is a general guide: how to build your own plugin from scratch and get your own indicator onto the Telemitri canvas. The detailed API reference lives in JavaDoc and in the reference-plugin documentation (links at the end of the course).

## Documentation

1. [Introduction](EN-01-introduction) — what a plugin and an indicator are, where things live, what we'll build.
2. [Prerequisites](EN-02-prerequisites) — JDK, Gradle, IDE, Telemitri, the reference project.
3. [Build and connect the SDK](EN-03-build-and-connect) — JitPack, `compileOnly`, the manifest, building the JAR.
4. [Install and run](EN-04-install-and-run) — plugin folders, the Indicators panel, putting the indicator on the canvas.
5. [Development loop](EN-05-dev-loop) — build, install, and restart the application with one command via the Dev API.
6. [Next steps](EN-06-next-steps) — where to find API details and examples.
7. [Sensor quantity keys](EN-07-sensor-keys) — which keys a .tmg file and the API accept, how to compose the key of a new sensor.

## Moving between versions

- [Migrating from SDK 1.0 to 1.1](EN-Migration-Guide-1.0-to-1.1) — what to change in a plugin built for 1.0.

## Reference

- [velitask-sdk on GitHub](https://github.com/velitask/velitask-sdk) — the public SDK.
- [plugin-example](https://github.com/velitask/plugin-example) — a minimal reference plugin to fork.
- [plugin-official](https://github.com/velitask/plugin-official) — the official plugin shipped with Telemitri.
- [Releases](https://github.com/velitask/velitask-sdk/releases) · [Issues](https://github.com/velitask/velitask-sdk/issues)