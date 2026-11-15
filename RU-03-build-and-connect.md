[English](EN-03-build-and-connect)

# Сборка и подключение SDK

Здесь разберём, что в проекте плагина отвечает за подключение SDK и за то, чтобы Велитаск Телемитри распознал собранный JAR. В [plugin-example](https://github.com/velitask/plugin-example) всё это уже настроено — ниже объясняется, что именно делает каждый фрагмент, чтобы вы могли повторить это в своём проекте.

## Подключение SDK

SDK публикуется через [JitPack](https://jitpack.io/#velitask/velitask-sdk). В `build.gradle` нужны репозиторий JitPack и зависимость на SDK:

```gradle
plugins {
    id 'java'
}

java {
    sourceCompatibility = JavaVersion.VERSION_21
    targetCompatibility = JavaVersion.VERSION_21
}

repositories {
    mavenCentral()
    maven { url 'https://jitpack.io' }
}

dependencies {
    compileOnly 'com.github.velitask:velitask-sdk:1.1.+'
    compileOnly 'org.json:json:20250107'
}
```

SDK содержит всё, что есть только у Телемитри: контракты плагина и библиотеки Velitask, типы которых встречаются в его API. Сторонние библиотеки, которые встречаются в API SDK, подключаются обычной зависимостью из Maven Central: это `org.json` — классом `JSONObject` пользуются методы сохранения настроек (`toJSON`, `fromJSON`). Версию берите ту же, что указана выше, — её использует приложение.

Ключевой момент — **`compileOnly`**. SDK нужен только для компиляции: в момент работы плагина его предоставляет само приложение Телемитри. Если упаковать SDK внутрь JAR-плагина (`implementation` вместо `compileOnly`), классы задвоятся и плагин не загрузится. Поэтому SDK и `org.json` — всегда `compileOnly`: в работе плагина их даёт приложение.

`1.1.+` берёт последнюю версию ветки `1.1`. Для воспроизводимой сборки замените на конкретную версию из [Releases](https://github.com/velitask/velitask-sdk/releases).

## Манифест JAR

Телемитри находит плагин по атрибуту в манифесте JAR. Без него приложение не поймёт, что это плагин. Настраивается в задаче `jar`:

```gradle
jar {
    archiveBaseName = 'my-indicator'

    manifest {
        attributes(
            'Velitask-Plugin-Class': 'com.example.myplugin.MyPlagin'
        )
    }
}
```

`Velitask-Plugin-Class` — единственный атрибут, который читает Телемитри: полное имя класса — точки входа плагина. Этот класс должен реализовывать интерфейс `IPlagin` и иметь открытый конструктор без аргументов: именно через него Телемитри создаёт плагин при загрузке.

Точка входа и сам индикатор — это код вашего плагина; в [plugin-example](https://github.com/velitask/plugin-example) они уже написаны, а их устройство разбирается в документации этого проекта (см. [Что дальше](RU-06-next-steps)). На текущем шаге достаточно знать: класс из `Velitask-Plugin-Class` реализует `IPlagin` и возвращает список индикаторов.

## Локализация строк

Тексты плагина (названия индикаторов и настроек) хранятся в файлах свойств в папке `src/main/resources/localization/`:

```text
src/main/resources/localization/strings.properties      ← по умолчанию (английский)
src/main/resources/localization/strings_ru.properties   ← русский
```

Файлы — в кодировке UTF-8. В коде индикатора строка берётся по ключу: `localized("MyPlugin.Indicator.clock.title")`. Регистрировать файлы не нужно: при загрузке плагина Телемитри сам находит в JAR все файлы `localization/*.properties`, а язык выбирает по суффиксу имени (`_ru`, `_de`, …).

Ключи общие для всего приложения, поэтому начинайте их с уникального префикса своего плагина (в `plugin-example` — `PluginExample.`). Если ключа нет, пользователь увидит сам ключ.

## Сборка JAR

```bash
gradle jar
```

Результат — `build/libs/<archiveBaseName>-<версия>.jar`. Это и есть готовый плагин: один файл, который вы отдадите Телемитри на следующем шаге.

> Дальше: [Установка и запуск](RU-04-install-and-run).