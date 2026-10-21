[English](EN-05-dev-loop)

# Цикл разработки

Когда индикатор уже на канвасе, главная боль — цикл «пересобрал → перезапустил Velitask». Его убирает **Dev API**: локальный HTTP-эндпоинт, через который Gradle подкидывает свежий JAR в работающее приложение и перезагружает плагин на месте, без перезапуска и без потери открытого проекта.

## 1. Включить Dev API (один раз)

1. Откройте **Инструменты → Настройки… → Папки с плагинами**.
2. В секции **Dev API (HTTP)** включите **Включить локальный API для перезагрузки плагинов**.
3. Порт по умолчанию — `19809` (можно изменить).

Эндпоинт перезагрузки (его подсказывает само окно настроек):

```text
GET http://127.0.0.1:19809/api/plugins/v1/plugin/reload/{uid}
```

`{uid}` — идентификатор вашего плагина (тот, что возвращает `getUID()`). Доступ только с localhost.

## 2. Задача Gradle для пересборки и перезагрузки

Добавьте в `build.gradle` задачу, которая собирает JAR, кладёт его в папку плагинов и дёргает reload (в `uid` подставьте идентификатор своего плагина):

```gradle
tasks.register('installAndReload') {
    group = 'velitask'
    description = 'Build jar, install it, and reload the plugin in a running Velitask'
    dependsOn 'jar'

    doLast {
        def home = System.getProperty('user.home')
        def pluginsDir = file("${home}/.velitask/telemitri/plugins")
        pluginsDir.mkdirs()

        def srcJar = jar.archiveFile.get().asFile
        def dstJar = new File(pluginsDir, srcJar.name)
        dstJar.bytes = srcJar.bytes
        logger.lifecycle("[installAndReload] installed: ${dstJar}")

        def port = (project.findProperty('devApiPort') ?: '19809') as int
        def uid  = 'com.example.myplugin'   // your plugin uid (same as getUID())
        def url  = new URL("http://127.0.0.1:${port}/api/plugins/v1/plugin/reload/${uid}")

        try {
            def conn = (HttpURLConnection) url.openConnection()
            conn.requestMethod = 'GET'
            conn.connectTimeout = 3000
            conn.readTimeout = 65000
            logger.lifecycle("[installAndReload] ${url} → ${conn.responseCode}")
        } catch (Throwable ex) {
            logger.warn("[installAndReload] reload skipped: ${ex.message} (is Velitask running? Dev API enabled?)")
        }
    }
}

tasks.named('build').configure { finalizedBy 'installAndReload' }
```

Последняя строка вешает перезагрузку на каждую сборку: IDE по кнопке **Build** вызывает `gradle build`, а значит и `installAndReload`.

## 3. Ежедневный цикл

1. Velitask запущен, ваш индикатор стоит на канвасе.
2. Правите код в IDE.
3. Жмёте **Build** (или `gradle build` в консоли).
4. Velitask перезагружает плагин и перерисовывает канвас новой версией.

Если Velitask не запущен или Dev API выключен — задача просто положит JAR на место, а шаг reload пропустится; сборка не упадёт.

> При перезагрузке Velitask создаёт новый экземпляр плагина в свежем classloader-е, а старый — выгружает. Поэтому плагин обязан корректно освобождать ресурсы при выгрузке; что именно за это отвечает — в документации `plugin-example` (см. [Что дальше](RU-06-next-steps)).

> Дальше: [Что дальше](RU-06-next-steps).