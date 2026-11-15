[English](Home)

# Velitask SDK — документация для разработчиков

Документация по разработке плагинов для [Велитаск Телемитри](https://velitask.com) — телеметрического видеоредактора, который синхронизирует видео и телеметрию.

Этот раздел — общая инструкция: как с нуля собрать свой плагин и увидеть собственный индикатор на канвасе Телемитри. Подробный справочник по API — в JavaDoc и в документации эталонных плагинов (ссылки в конце курса).

## Документация

1. [Введение](RU-01-introduction) — что такое плагин и индикатор, где что лежит, что мы соберём.
2. [Что понадобится](RU-02-prerequisites) — JDK, Gradle, IDE, Телемитри, эталонный проект.
3. [Сборка и подключение SDK](RU-03-build-and-connect) — JitPack, `compileOnly`, манифест, сборка JAR.
4. [Установка и запуск](RU-04-install-and-run) — папки плагинов, панель «Индикаторы», вывод индикатора на канвас.
5. [Цикл разработки](RU-05-dev-loop) — сборка, установка и перезапуск приложения одной командой через Dev API.
6. [Что дальше](RU-06-next-steps) — где брать детали API и примеры.

## Переход между версиями

- [Переход с SDK 1.0 на 1.1](RU-Migration-Guide-1.0-to-1.1) — что поменять в плагине, собранном под 1.0.

## Справочные ссылки

- [velitask-sdk на GitHub](https://github.com/velitask/velitask-sdk) — публичный SDK.
- [plugin-example](https://github.com/velitask/plugin-example) — минимальный эталонный плагин для форка.
- [plugin-official](https://github.com/velitask/plugin-official) — официальный плагин, который поставляется с Телемитри.
- [Releases](https://github.com/velitask/velitask-sdk/releases) · [Issues](https://github.com/velitask/velitask-sdk/issues)