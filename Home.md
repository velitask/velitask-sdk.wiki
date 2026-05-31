# Velitask SDK — документация для разработчиков

Документация по разработке плагинов для [Velitask](https://velitask.com) — инструмента синхронизации видео и телеметрии.

Этот раздел — общая инструкция: как с нуля собрать свой плагин и увидеть собственный индикатор на канвасе Velitask. Подробный справочник по API — в JavaDoc и в документации эталонных плагинов (ссылки в конце курса).

## Документация (RU)

1. [Введение](RU-01-introduction) — что такое плагин и индикатор, где что лежит, что мы соберём.
2. [Что понадобится](RU-02-prerequisites) — JDK, Gradle, IDE, Velitask Desktop, эталонный проект.
3. [Сборка и подключение SDK](RU-03-build-and-connect) — JitPack, `compileOnly`, манифест, сборка JAR.
4. [Установка и запуск](RU-04-install-and-run) — папки плагинов, панель «Индикаторы», вывод индикатора на канвас.
5. [Цикл разработки](RU-05-dev-loop) — горячая перезагрузка через Dev API.
6. [Что дальше](RU-06-next-steps) — где брать детали API и примеры.

## Documentation (EN)

1. [Introduction](EN-01-introduction) — what a plugin and an indicator are, where things live, what we'll build.
2. [Prerequisites](EN-02-prerequisites) — JDK, Gradle, IDE, Velitask Desktop, the reference project.
3. [Build and connect the SDK](EN-03-build-and-connect) — JitPack, `compileOnly`, the manifest, building the JAR.
4. [Install and run](EN-04-install-and-run) — plugin folders, the Indicators panel, putting the indicator on the canvas.
5. [Development loop](EN-05-dev-loop) — hot reload via the Dev API.
6. [Next steps](EN-06-next-steps) — where to find API details and examples.

## Справочные ссылки

- [velitask-sdk на GitHub](https://github.com/velitask/velitask-sdk) — публичный SDK.
- [plugin-example](https://github.com/velitask/plugin-example) — минимальный эталонный плагин для форка.
- [plugin-official](https://github.com/velitask/plugin-official) — production-плагин, поставляемый с Velitask Desktop.
- [Releases](https://github.com/velitask/velitask-sdk/releases) · [Issues](https://github.com/velitask/velitask-sdk/issues)