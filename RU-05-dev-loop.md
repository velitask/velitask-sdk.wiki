[English](EN-05-dev-loop)

# Цикл разработки

Когда индикатор уже на канвасе, главная боль — цикл «пересобрал → скопировал JAR → перезапустил Велитаск Телемитри». Плагины загружаются только при запуске приложения, поэтому без перезапуска не обойтись, но его можно поручить сборке. Для этого есть **Dev API** — локальный HTTP-адрес, по запросу к которому работающее приложение перезапускается и загружает свежий JAR.

## 1. Включить Dev API (один раз)

1. Откройте **Инструменты → Настройки...** и выберите категорию **Плагины**.
2. В разделе **Dev API (HTTP)** включите **Включить локальный API для перезагрузки плагинов** (по умолчанию выключено).
3. Порт по умолчанию — `19809` (можно изменить).

Адрес запроса (его показывает само окно настроек):

```text
GET http://127.0.0.1:19809/api/plugins/v1/plugin/reload/{uid}
```

`{uid}` — идентификатор вашего плагина (тот, что возвращает `getUID()`). Запросы принимаются только с этого компьютера (`127.0.0.1`). В ответ на запрос приложение перезапускается целиком и загружает все плагины заново — перезагрузить один плагин без перезапуска нельзя.

## 2. Задача Gradle для сборки, установки и перезапуска

Добавьте в `build.gradle` задачу, которая собирает JAR, кладёт его в папку плагинов и отправляет запрос в Dev API (в `uid` подставьте идентификатор своего плагина):

```gradle
tasks.register('installAndReload') {
    group = 'velitask'
    description = 'Build jar, install it, and restart a running Telemitri'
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
            logger.warn("[installAndReload] restart skipped: ${ex.message} (is Telemitri running? Dev API enabled?)")
        }
    }
}

tasks.named('build').configure { finalizedBy 'installAndReload' }
```

Последняя строка запускает задачу после каждой сборки: IDE по кнопке **Build** вызывает `gradle build`, а значит и `installAndReload`.

Если вы добавили в настройках папку `build/libs` вашего проекта (см. [Установка и запуск](RU-04-install-and-run)), копировать JAR не нужно — достаточно отправить запрос. Тогда уберите из задачи строки с `pluginsDir`, `srcJar` и `dstJar`.

## 3. Ежедневный цикл

1. Телемитри запущен, ваш индикатор стоит на канвасе.
2. Правите код в IDE.
3. Жмёте **Build** (или `gradle build` в консоли).
4. Телемитри перезапускается и загружает новую версию плагина.

Если Телемитри не запущен или Dev API выключен, задача просто положит JAR на место, а запрос пропустится; сборка не упадёт. Новая версия подключится при следующем запуске приложения.

Перезапуск закрывает приложение так же, как при обычном выходе. Если программа не может перезапуститься сама, она сообщит об этом — тогда закройте её и откройте вручную.

> Дальше: [Что дальше](RU-06-next-steps).
