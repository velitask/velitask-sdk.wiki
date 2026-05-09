# Быстрый старт

[English](Quick-Start)

Соберите свой первый плагин Velitask за 10 минут — минимальный индикатор, рисующий «Hello, Velitask!» на канвасе. Когда заработает — расширяйте его SDK-овыми property и сенсорными API (см. [Архитектура плагинов](Plugin-Architecture_ru)).

## Что нужно

- **JDK 21** или новее.
- **Gradle 8+** (или Maven; примеры ниже на Gradle).
- **Velitask Desktop** установлен локально — собранный JAR можно положить в стандартную папку плагинов или указать Velitask путь к вашей build-папке (Настройки → **Папки с плагинами**), чтобы свежескомпилированный JAR подхватывался автоматически. См. Шаг 6.

## 1. Подключите SDK

Добавьте репозиторий JitPack и SDK как `compileOnly` (хост-приложение предоставляет SDK в runtime — никогда не упаковывайте SDK внутрь плагин-JAR).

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

Замените `1.0.+` на конкретную версию для пиннинга (см. [Releases](https://github.com/velitask/velitask-sdk/releases)).

## 2. Создайте класс плагина

```java
package com.example.helloplugin;

import com.velitask.sdk.IIndicator;
import com.velitask.sdk.IPlagin;

public class HelloPlagin implements IPlagin {

    @Override
    public String getUID() {
        return "com.example.helloplugin";
    }

    @Override
    public String getVersion() {
        return "1.0.0";
    }

    @Override
    public IIndicator[] defineIndicators() {
        return new IIndicator[]{ new HelloIndicator() };
    }
}
```

`getUID()` идентифицирует плагин в сохранённых проектах, в реестре runtime, в строках владения БД. Используйте reverse-domain нотацию; **не меняйте** между версиями — проекты, использующие старый uid, потеряют свои индикаторы.

## 3. Создайте индикатор

```java
package com.example.helloplugin;

import com.velitask.sdk.Indicator;
import com.velitask.sdk.IndicatorContext;
import com.velitask.sdk.properties.IProperty;
import java.awt.Color;

public class HelloIndicator extends Indicator {

    @Override
    public String getName() {
        return "hello";
    }

    @Override
    public String getTitle() {
        return "Hello indicator";
    }

    @Override
    public IProperty[] defineProperties() {
        return new IProperty[0];
    }

    @Override
    public IndicatorContext createContext(
            IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
        return new IndicatorContext(player, canvas);
    }

    @Override
    public void render(IndicatorContext ctx) {
        ctx.graphics.setColor(Color.WHITE);
        ctx.graphics.drawString("Hello, Velitask!", 20, 40);
    }
}
```

Этот индикатор не объявляет пользовательских настроек и игнорирует сенсорные данные — просто рисует фиксированную строку. Дальнейшее развитие — добавить properties (шрифт, цвет) и привязку к сенсору (дистанция, скорость и т.п.) — см. property-классы SDK и репозиторий `plugin-example`.

## 4. Настройте manifest JAR

Скажите Gradle добавить в манифест атрибут `Velitask-Plugin-Class`, указывающий на точку входа плагина. Без него Velitask не сможет обнаружить плагин.

```gradle
jar {
    manifest {
        attributes(
            'Velitask-Plugin-Class': 'com.example.helloplugin.HelloPlagin'
        )
    }
}
```

## 5. Соберите JAR

```bash
./gradlew jar
```

Результат — `build/libs/<project>-<version>.jar`.

## 6. Установите плагин

Два варианта.

### Вариант A — положить JAR в стандартную папку

Скопируйте JAR в папку плагинов Velitask:

| OS      | Путь                                |
|---------|-------------------------------------|
| Windows | `%USERPROFILE%\.velitask\plugins\`  |
| macOS   | `~/.velitask/plugins/`              |
| Linux   | `~/.velitask/plugins/`              |

### Вариант B — указать Velitask путь к build-папке (рекомендуется при разработке)

В Velitask откройте **Настройки → Папки с плагинами** и добавьте путь к `build/libs/` вашего проекта. Velitask будет подхватывать JAR оттуда — копировать после каждой пересборки не нужно.

---

Перезапустите Velitask. Плагин появится в пикере индикаторов; перетащите его на канвас проекта — должна появиться надпись «Hello, Velitask!».

## 7. Горячая перезагрузка при разработке (опционально)

Когда плагин заработал — следующая боль это цикл «пересобрал → перезапустил Velitask». Velitask экспонирует локальный Dev API, через который Gradle сам подбрасывает новый JAR в работающее приложение и перезагружает плагин на месте — без перезапуска и без потери открытого проекта.

**Один раз настроить Velitask:**

1. Откройте **Настройки → Папки с плагинами**.
2. Включите **Dev API (HTTP)** (порт по умолчанию `19809`).

**Добавить задачу в `build.gradle`:**

```gradle
// Hot-reload: jar → ~/.velitask/plugins/ + reload плагина через Dev API.
tasks.register('installAndReload') {
    group = 'velitask'
    description = 'Build jar, install, and reload plugin in running Velitask'
    dependsOn 'jar'

    doLast {
        def home = System.getProperty('user.home')
        def pluginsDir = file("${home}/.velitask/plugins")
        pluginsDir.mkdirs()

        def srcJar = jar.archiveFile.get().asFile
        def dstJar = new File(pluginsDir, srcJar.name)
        dstJar.bytes = srcJar.bytes
        logger.lifecycle("[installAndReload] installed: ${dstJar}")

        def port = (project.findProperty('devApiPort') ?: '19809') as int
        def uid  = 'com.example.helloplugin'  // ← uid вашего плагина (должен совпадать с getUID())
        def url  = new URL("http://127.0.0.1:${port}/api/plugins/v1/plugin/reload/${uid}")

        try {
            def conn = (HttpURLConnection) url.openConnection()
            conn.requestMethod = 'GET'
            conn.connectTimeout = 3000
            conn.readTimeout = 65000
            logger.lifecycle("[installAndReload] ${url} → ${conn.responseCode}")
        } catch (Throwable ex) {
            logger.warn("[installAndReload] reload failed: ${ex.message} (Velitask не запущен или Dev API выключен?)")
        }
    }
}

// Автоматически триггерится после каждой сборки — IntelliJ / NetBeans «Build project» вызывает `gradle build`.
tasks.named('build').configure { finalizedBy 'installAndReload' }
```

**Ежедневный workflow:**

1. Velitask запущен, ваш индикатор стоит на канвасе проекта.
2. Правите код в IDE.
3. Жмёте **Build** (горячая клавиша IDE или `./gradlew build`).
4. Velitask перезагружает плагин и автоматически перерисовывает канвас новой версией.

Если Velitask не запущен или Dev API выключен — задача поставит JAR на место, а reload-шаг просто будет пропущен; build не упадёт.

Production-вариант этой задачи с полной обработкой ошибок — в [`plugin-official/build.gradle`](https://github.com/velitask/plugin-official/blob/main/build.gradle).

## Что дальше

- [Архитектура плагинов](Plugin-Architecture_ru) — как загружаются плагины, lifecycle-хуки, фреймворк property, модель reload.
- [`plugin-example`](https://github.com/velitask/plugin-example) — чуть более крупный референсный плагин со свойствами и реальной привязкой к сенсору.
- [`plugin-official`](https://github.com/velitask/plugin-official) — полнофункциональный production-плагин (спидометр, дистанция, slope-chart, geo-карта и т.д.), используемый как канонический референс.
