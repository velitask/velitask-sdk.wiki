[English](Home)

# Velitask SDK — документация

Центр документации [Velitask SDK](https://github.com/velitask/velitask-sdk) — публичного SDK для разработки плагинов к [Velitask](https://velitask.com), инструменту синхронизации видео и телеметрии.

## С чего начать

- **[Быстрый старт](Quick-Start_ru)** — установить SDK и собрать первый плагин за 10 минут.
- **[Архитектура плагинов](Plugin-Architecture_ru)** — как загружаются плагины, lifecycle-хуки, фреймворк property, модель reload.

## Справочник API

API SDK документирован через JavaDoc прямо в исходниках. После публикации релиза на JitPack JavaDoc HTML доступен по адресу `https://javadoc.jitpack.io/com/github/velitask/velitask-sdk/<version>/javadoc/`.

В IDE наведите курсор или нажмите `Ctrl+Q` на любом SDK-классе — JavaDoc является каноническим контрактом для каждого public и protected члена.

## Эталонные плагины

- **[`plugin-example`](https://github.com/velitask/plugin-example)** — минимальный рабочий плагин, рекомендуемая отправная точка для форка.
- **[`plugin-official`](https://github.com/velitask/plugin-official)** — production-плагин, поставляемый с Velitask Desktop (спидометр, дистанция, slope-chart, geo-карта и т.д.). Читайте его как канонический референс для нетривиальных индикаторов.

## Справочные ссылки

- [Releases](https://github.com/velitask/velitask-sdk/releases) — опубликованные версии SDK jar.
- [Issues](https://github.com/velitask/velitask-sdk/issues) — баги и фича-реквесты.

## Как контрибьютить в документацию

Wiki открыт для PR. Страницы пишутся в Markdown.
Соблюдайте bilingual-конвенцию: каждая страница существует в двух версиях, например `Home.md` (английский) и `Home_ru.md` (русский), с языковой ссылкой сверху каждой.
