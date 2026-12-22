---
source: 55761c51a788608858b48ba373abf7f9adfcaf33
---

# Dimensional Tracker

Красит ники игроков в зависимости от измерения, в котором они находятся, через ванильные команды игроков (`/team`). Только для сервера — установка на клиенте не нужна.

Дополнительно показывает текущее измерение как текстовые плейсхолдеры (только Fabric, требуется [Text Placeholder API](https://modrinth.com/mod/placeholder-api)) и считает время, которое каждый игрок проводит в каждом измерении (только Fabric, требуется [Polymer](https://modrinth.com/mod/polymer)).

## Цвета по умолчанию

| Измерение  | Команда                 | Цвет             |
|------------|-------------------------|------------------|
| Обычный мир | `dimTracker.overworld`  | Тёмно-зелёный    |
| Нижний мир  | `dimTracker.the_nether` | Тёмно-красный    |
| Край        | `dimTracker.the_end`    | Тёмно-фиолетовый |

## Команды игроков (`/team`)

Мод переводит каждого игрока в команду `dimTracker.<измерение>` для его текущего измерения, когда игрок заходит, возрождается или меняет измерение. Если команды не существует, мод создаёт её. Три ванильные команды получают цвета из таблицы выше. Команды других измерений цвета не получают.

Имя команды строится из id измерения:

- Пространство имён `minecraft` отбрасывается: `minecraft:overworld` становится `dimTracker.overworld`
- Другие пространства имён соединяются через `_`, а `/` заменяется на `_`: `mymod:arena` становится `dimTracker.mymod_arena`, `mymod:deep/dark` становится `dimTracker.mymod_deep_dark`.

Как настроить:

- Меняйте цвет, префикс или суффикс команды ванильной [командой `/team`](https://minecraft.wiki/w/Commands/team). Мод не перезаписывает эти изменения.
- Чтобы исключить игрока из отслеживания, добавьте его в любую команду, имя которой **не** начинается с `dimTracker.` — мод не трогает таких игроков.

## Настройки

Файл конфигурации создаётся при первом запуске по пути
`<папка игры>/config/DimensionalTracker.properties`. Изменения вступают в силу после перезапуска.

| Параметр              | По умолчанию | Описание                                                                                          |
|-----------------------|--------------|---------------------------------------------------------------------------------------------------|
| `enable-teams`        | `true`       | Отслеживать игроков и назначать им команды `dimTracker.<измерение>`.                              |
| `enable-placeholders` | `true`       | Регистрировать плейсхолдеры ниже. Только Fabric + Text Placeholder API; иначе параметр игнорируется. |
| `enable-time-stats`   | `true`       | Регистрировать статистику времени ниже. Только Fabric + Polymer; иначе параметр игнорируется.     |

### Записи измерений

Для каждого измерения можно задать `color`, `name` и `id` по ключу — части имени команды для измерения (`overworld`, `the_nether`, `mymod_arena`). Эти значения используются в плейсхолдерах и названиях статистики времени. Значения по умолчанию:

```properties
overworld.color=#00AA00
overworld.name=Overworld
overworld.id=minecraft:overworld

the_nether.color=#AA0000
the_nether.name=The Nether
the_nether.id=minecraft:the_nether

the_end.color=#AA00AA
the_end.name=The End
the_end.id=minecraft:the_end
```

Добавьте блок с тем же шаблоном `<измерение>.color/.name/.id` для любого другого измерения, которое хотите показать.

## Плейсхолдеры (только Fabric)

Требуется [Text Placeholder API](https://modrinth.com/mod/placeholder-api).

| Плейсхолдер                                | Возвращает                                    |
|--------------------------------------------|-----------------------------------------------|
| `%dimensional-tracker:dimension_color%`    | `color` измерения игрока                      |
| `%dimensional-tracker:dimension_name%`     | `name` измерения игрока                       |
| `%dimensional-tracker:dimension_id%`       | `id` измерения игрока                         |

## Статистика времени (только Fabric)

Требуется [Polymer](https://modrinth.com/mod/polymer).

Мод добавляет по одной статистике «Время в &lt;имя&gt;» для каждого измерения из файла конфигурации. Статистика считает время, которое каждый игрок проводит в этом измерении.

- Критерий scoreboard: `minecraft.custom:dimensionaltracker.time_<dimension>`, например `minecraft.custom:dimensionaltracker.time_the_nether`
- Чтобы увидеть значения, используйте `/polymer stats minecraft:custom` или задачу scoreboard с критерием выше
- Чтобы считать неванильное измерение, добавьте `<dimension>.name` в файл конфигурации.

## Поддерживаемые версии

- Fabric: 1.20 - 1.21.10, 1.21.11, 26.1, 26.2+
- NeoForge: 1.21 - 1.21.10, 1.21.11, 26.1, 26.2+
- Forge: 1.20.1
- Плейсхолдеры и статистика времени доступны только на Fabric.

## Ссылки

- [GitHub](https://github.com/NikitaCartes/DimensionalTracker)
- [Modrinth](https://modrinth.com/mod/dimensionaltracker)
- [CurseForge](https://legacy.curseforge.com/minecraft/mc-mods/dimensional-tracker)
- [Discord](https://discord.gg/UY4nhvUzaK)

## Список изменений

Список изменений находится на отдельной странице: [Список изменений](Changelog).
