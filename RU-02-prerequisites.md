[English](EN-02-prerequisites)

# Что понадобится

Перед сборкой плагина подготовьте окружение и возьмите эталонный проект.

## Инструменты

| Инструмент | Версия | Зачем |
|---|---|---|
| **JDK** | 21 или новее | Плагины компилируются под Java 21. Подойдёт любая сборка OpenJDK (Temurin, Liberica, Zulu и т.п.). |
| **Gradle** | 8+ | Система сборки. Установите на компьютер — см. [Установка Gradle](#установка-gradle) ниже. |
| **IDE** | — | Не обязательна, но удобна. Подойдёт Visual Studio Code или NetBeans с поддержкой Gradle и Java 21. |
| **Телеметрический видеоредактор Velitask (TVE)** | актуальная | Само приложение, в котором будет работать плагин. Скачайте и установите с [velitask.com](https://velitask.com). |

Проверьте, что Java видна в консоли:

```bash
java -version
```

Версия должна быть `21` или выше.

## Установка Gradle

Подробная официальная инструкция — на [gradle.org/install](https://gradle.org/install/). Кратко по платформам:

- **Windows** — проще всего через менеджер пакетов:
  - [Chocolatey](https://chocolatey.org/install): `choco install gradle`
  - [Scoop](https://scoop.sh): `scoop install gradle`
  - либо вручную: скачать ZIP с [gradle.org/releases](https://gradle.org/releases/), распаковать и добавить папку `bin` в переменную `PATH` (см. шаги в [официальной инструкции](https://gradle.org/install/#manually)).
- **macOS / Linux** — через [SDKMAN](https://sdkman.io): `sdk install gradle`, либо `brew install gradle` (macOS, [Homebrew](https://brew.sh)).

Проверьте установку:

```bash
gradle -v
```

Версия Gradle должна быть `8` или выше, а в строке `JVM` — Java `21+`.

> Эталонный проект также содержит Gradle Wrapper (`gradlew` / `gradlew.bat`) — он скачивает нужную версию Gradle сам. Если предпочитаете wrapper, во всех командах ниже заменяйте `gradle` на `./gradlew` (или `gradlew.bat` на Windows).

## Эталонный проект

Не начинайте с пустого проекта — возьмите [plugin-example](https://github.com/velitask/plugin-example). Это минимальный рабочий плагин с одним индикатором, правильно настроенной сборкой, манифестом и локализацией. Дальше вы переделаете его под себя.

Форкните репозиторий на GitHub и склонируйте свой форк, либо склонируйте напрямую:

```bash
git clone https://github.com/velitask/plugin-example.git
cd plugin-example
```

## Проверка окружения

Соберите эталонный проект как есть — это убедит, что JDK и Gradle настроены правильно, ещё до того как вы что-то меняете:

```bash
gradle jar
```

Сборка должна завершиться успешно, а в папке `build/libs/` появится JAR-файл. Если здесь что-то падает — проблема в окружении (чаще всего не та версия Java), и её надо устранить до следующего шага.

> Дальше: [Сборка и подключение SDK](RU-03-build-and-connect).