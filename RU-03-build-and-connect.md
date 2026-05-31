[English](EN-03-build-and-connect)

# Сборка и подключение SDK

Здесь разберём, что в проекте плагина отвечает за подключение SDK и за то, чтобы Velitask распознал собранный JAR. В [plugin-example](https://github.com/velitask/plugin-example) всё это уже настроено — ниже объясняется, что именно делает каждый кусок, чтобы вы могли повторить это в своём проекте.

## Подключение SDK

SDK публикуется через [JitPack](https://jitpack.io/#velitask/velitask-sdk). В `build.gradle` нужны репозиторий JitPack и зависимость на SDK:

```gradle
plugins {
    id 'java'
}

java {
    toolchain {
        languageVersion = JavaLanguageVersion.of(21)
    }
}

repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.velitask:velitask-sdk:1.0.+'
}
```

Ключевой момент — **`compileOnly`**. SDK нужен только для компиляции: в момент работы плагина его предоставляет само приложение Velitask. Если упаковать SDK внутрь JAR-плагина (`implementation` вместо `compileOnly`), классы задвоятся и плагин не загрузится. Поэтому SDK — всегда `compileOnly`.

`1.0.+` берёт последнюю версию ветки `1.0`. Для воспроизводимой сборки замените на конкретную версию из [Releases](https://github.com/velitask/velitask-sdk/releases).

## Манифест JAR

Velitask находит плагин по атрибуту в манифесте JAR. Без него приложение не поймёт, что это плагин. Настраивается в задаче `jar`:

```gradle
jar {
    archiveBaseName = 'my-indicator'

    manifest {
        attributes(
            'Velitask-Plugin-Class': 'com.example.myplugin.MyPlagin',
            'Velitask-Plugin-Localization': 'strings/strings'
        )
    }
}
```

| Атрибут | Назначение |
|---|---|
| `Velitask-Plugin-Class` | **Обязательный.** Полное имя класса — точки входа плагина. Этот класс должен реализовывать интерфейс `IPlagin`. Именно его Velitask создаёт при загрузке. |
| `Velitask-Plugin-Localization` | Необязательный. Базовый путь к файлам локализации внутри JAR (например `strings/strings` → `strings/strings.properties`, `strings/strings_ru.properties`). |

Точка входа и сам индикатор — это код вашего плагина; в [plugin-example](https://github.com/velitask/plugin-example) они уже написаны, а их устройство разбирается в документации этого проекта (см. [Что дальше](RU-06-next-steps)). На текущем шаге достаточно знать: класс из `Velitask-Plugin-Class` реализует `IPlagin` и возвращает список индикаторов.

## Сборка JAR

```bash
gradle jar
```

Результат — `build/libs/<archiveBaseName>-<версия>.jar`. Это и есть готовый плагин: один файл, который вы отдадите Velitask на следующем шаге.

> Дальше: [Установка и запуск](RU-04-install-and-run).