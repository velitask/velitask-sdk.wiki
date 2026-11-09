[English](EN-Migration-Guide-1.0-to-1.1)

# Переход с SDK 1.0 на 1.1

SDK 1.1 несовместим с 1.0: плагин, собранный под `1.0.91-beta`, нужно перевести на новый контракт индикатора и свойств. Эта страница — порядок действий. Полный список изменений — в журнале изменений к выпуску `1.1.131-beta` на странице [Releases](https://github.com/velitask/velitask-sdk/releases).

## 1. Обновить зависимость

```gradle
dependencies {
    compileOnly 'com.github.velitask:velitask-sdk:1.1.+'
    compileOnly 'org.json:json:20250107'
}
```

Диапазон `1.0.+` до версии 1.1 не дотянется — его нужно заменить явно. Вторая строка — сторонняя библиотека `org.json`: её класс `JSONObject` есть в API SDK, но в SDK она не входит (см. [Сборка и подключение SDK](RU-03-build-and-connect)).

## 2. Контекст индикатора — из среза кадра

Раньше индикатор получал плеер и холст по отдельности, а свойства читали своё текущее значение сами. Теперь индикатор получает один объект кадра — `FrameContext` — и передаёт его каждому свойству. Так все свойства одного кадра видят согласованные значения.

```java
// before (1.0)
@Override
public IndicatorContext createContext(IndicatorContext.Player player, IndicatorContext.Canvas canvas) {
    return new MyContext(player, canvas);
}

public class MyContext extends IndicatorContext {
    public final ColorProperty.ColorContext color;

    public MyContext(Player player, Canvas canvas) {
        super(player, canvas);
        color = mColor.createContext();
    }
}
```

```java
// after (1.1)
@Override
public IndicatorContext createContext(FrameContext frame) {
    return new MyContext(frame);
}

public class MyContext extends IndicatorContext {
    public final ColorProperty.ColorContext color;

    public MyContext(FrameContext frame) {
        super(frame);
        color = mColor.createContext(frame);
    }
}
```

Что поменять:

- сигнатуру `createContext` в каждом индикаторе;
- конструктор контекста индикатора: `super(frame)`;
- у каждого свойства — `createContext(frame)` вместо `createContext()`; значение без контекста — `mX.get(frame)`;
- плеер и холст — `frame.player` и `frame.canvas`.

Если у вас свои наследники свойств или их контекстов:

- методы `bindFromLive()`, `bindSnapshot(...)`, `unbindSnapshot()` удалены — переопределения нужно убрать;
- конструктор вложенного контекста принимает кадр: `protected MyContext(IFrameValues frame)`, внутри — `super(frame)`;
- собственная реализация `IPropertyItem` должна реализовать `T get(IFrameValues frame)`.

## 3. Датчики — чтение через контекст свойства

Раньше индикатор сам переводил время кадра во время датчика и запрашивал значения у свойства. Теперь это делает контекст датчика.

```java
// before (1.0)
long rawTime = mDistanceSensor.convertToRawTime(ctx.player.time);
if (ctx.player.isPreview) {
    rawTime = mDistanceSensor.clampToSensorRange(rawTime);
}
DistanceSensorAtom atom = mDistanceSensor.queryAtom(rawTime);
DistanceSensorAtom last = mDistanceSensor.queryLast();
```

```java
// after (1.1): in the indicator context — distance = mDistanceSensor.createContext(frame);
DistanceSensorAtom atom = ctx.distance.queryAtom();
DistanceSensorAtom last = ctx.distance.queryLast();
```

Контекст датчика (`SensorProperty.SensorContext`, бывший `SensorAtomContext`) сам переводит время кадра во время датчика, а когда кадр рисуется без ожидания данных (`frame.player.isPreview`: плеер редактора и превью источников), ограничивает его диапазоном датчика. У `GeoSensorProperty` методы `approximateZoom(int)` и `queryLandBounds()` тоже перенесены в контекст — `GeoSensorContext`.

## 4. SVG-свойства

`SvgProperty.createContext()` заменён на `createContext(frame)`:

```java
bgSvg = mBgSvg.createContext(frame);
```

## 5. Карты: типы перенесены в `org.abricos.geo`

Методы `MapTilesProperty`, `MapVectorProperty`, `MapPlacesProperty` остались прежними, изменились только типы результата. Достаточно заменить импорты и имена:

| Было (`com.velitask.sdk.*`) | Стало |
|---|---|
| `osm.OSMTile` | `org.abricos.geo.tile.Tile` |
| `vector.OSMVectorTile` | `org.abricos.geo.vector.VectorTile` |
| `vector.OSMFeature` | `org.abricos.geo.vector.Feature` |
| `vector.OSMGeometryType` | `org.abricos.geo.vector.GeometryType` |
| `vector.OSMDataTypes` | `org.abricos.geo.vector.VectorDataTypes` |

Реестры, источники, статусы и настройки загрузки карт (`OSMTileSourceRegistry`, `IOSMTileSource`, `getStatus()` и др.) — внутренняя механика приложения, плагинам недоступны.

## 6. Удалённые типы

| Удалено | Что использовать |
|---|---|
| датчики meteo, ga, watt (`SensorType.METEO`/`GA`/`WATT`, их атомы, интерфейсы и свойства) | — |
| `state.old_Time`, `state.old_Period` | константы `MILLS_PER_*` — в `org.abricos.core.state.Time` |
| пакет `state.temp` | — |
| `Localization(String, Locale)`, `Localization(LocalizedManager)`, `Localization.setInstance` | `Localization.instance()` |
| `ColorState.getFXColor()`, `ColorState.set(javafx.scene.paint.Color)` — SDK не зависит от JavaFX | `ColorState.get()` / `set(java.awt.Color)` |
| конструктор `IndicatorContext.Player(Period, long, boolean)` | конструкторы с `speed` (и при необходимости `outTime`, `sourceId`) |

Если вы храните `SourceType` по номеру (`ordinal()`) — перейдите на имя константы: порядок констант изменился.

## 7. База данных плагина

Если плагин хранит свои таблицы (`getDbVersion() > 0`):

- `create.sql` — полный слепок схемы текущей версии; новая база создаётся только им;
- каждое изменение схемы — одним коммитом: правка `create.sql`, новый `upgrade-N.sql` (переход с `N-1` на `N`) и повышение `getDbVersion()`; выпущенный `upgrade-N.sql` не правится;
- если обновить базу плагина не удалось, плагин отключается от проекта, а в журнал приложения пишется запись;
- если плагин работает с базой через `org.abricos.core.db.DbProvider`: внутри колбэка `execute`/`transaction` пользуйтесь только переданным `Connection`, идентификатор после `INSERT` получайте через `getGeneratedKeys()`.

## 8. Проверка

Соберите плагин (`gradle build`) — компилятор покажет все места, которые остались на API 1.0. Затем установите плагин и проверьте индикатор на канвасе (см. [Установка и запуск](RU-04-install-and-run)).
