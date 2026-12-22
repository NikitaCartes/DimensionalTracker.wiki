# Dimensional Tracker

<!-- site-link -->
This wiki is also on the [wiki site](https://nikitacartes.github.io/NikitaCartesWiki/Dimensional-Tracker/) with a Russian translation.
<!-- /site-link -->

Colors player nicknames based on the dimension they are in, using vanilla
scoreboard teams. Server-side only. No client installation is necessary.

The mod can also give the current dimension as text placeholders (Fabric only,
requires [Text Placeholder API](https://modrinth.com/mod/placeholder-api)). The
mod can also count the time that each player spends in each dimension (Fabric only,
requires [Polymer](https://modrinth.com/mod/polymer)).

## Default colors

| Dimension  | Team                    | Color       |
|------------|-------------------------|-------------|
| Overworld  | `dimTracker.overworld`  | Dark green  |
| The Nether | `dimTracker.the_nether` | Dark red    |
| The End    | `dimTracker.the_end`    | Dark purple |

## Teams

The mod moves each player into the `dimTracker.<dimension>` team for their
current dimension when they join, respawn or change dimension. When the team
does not exist, the mod creates it. The teams of the three vanilla dimensions
get the colors above. Teams of other dimensions get no color.

The team name is built from the dimension id:

- The `minecraft` namespace is dropped: `minecraft:overworld` becomes `dimTracker.overworld`
- Other namespaces are joined with `_`, and `/` becomes `_`: `mymod:arena` becomes `dimTracker.mymod_arena`, `mymod:deep/dark` becomes `dimTracker.mymod_deep_dark`.

To customize:

- Change a team's color, prefix or suffix with the vanilla
  [`/team` command](https://minecraft.wiki/w/Commands/team). The mod does not
  overwrite these changes.
- To opt a player out of tracking, put them in any team **not** named
  `dimTracker.*`. The mod leaves those players alone.

## Settings

The config file is created on first launch at
`<game directory>/config/DimensionalTracker.properties`. Changes take effect
after a restart.

| Option                | Default | Description                                                                             |
|-----------------------|---------|-----------------------------------------------------------------------------------------|
| `enable-teams`        | `true`  | Track players and assign them to `dimTracker.<dimension>` teams.                        |
| `enable-placeholders` | `true`  | Register the placeholders below. Fabric + Text Placeholder API only. Otherwise ignored. |
| `enable-time-stats`   | `true`  | Register the time statistics below. Fabric + Polymer only. Otherwise ignored.           |

### Dimension entries

Each dimension can define `color`, `name` and `id`, keyed by the dimension
part of the team name (`overworld`, `the_nether`, `mymod_arena`). The
placeholders and the names of the time statistics use these values. Defaults:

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

For each other dimension to expose, add a block with the same
`<dimension>.color/.name/.id` pattern.

## Placeholders (Fabric only)

Requires [Text Placeholder API](https://modrinth.com/mod/placeholder-api).

| Placeholder                               | Returns                                    |
|-------------------------------------------|--------------------------------------------|
| `%dimensional-tracker:dimension_color%`   | The `color` of the player's dimension      |
| `%dimensional-tracker:dimension_name%`    | The `name` of the player's dimension       |
| `%dimensional-tracker:dimension_id%`      | The `id` of the player's dimension         |

## Time statistics (Fabric only)

Requires [Polymer](https://modrinth.com/mod/polymer).

The mod adds one statistic "Time in &lt;name&gt;" for each dimension in the
config file. The statistic counts the time that each player spends in that
dimension.

- Scoreboard criterion: `minecraft.custom:dimensionaltracker.time_<dimension>`, for example `minecraft.custom:dimensionaltracker.time_the_nether`
- To see the values, use `/polymer stats minecraft:custom` or a scoreboard objective with the criterion above
- To count a non-vanilla dimension, add `<dimension>.name` to the config file.

## Supported versions

- Fabric: 1.20 - 1.21.10, 1.21.11, 26.1, 26.2+
- NeoForge: 1.21 - 1.21.10, 1.21.11, 26.1, 26.2+
- Forge: 1.20.1
- Placeholders and time statistics are available on Fabric only.

## Links

- [GitHub](https://github.com/NikitaCartes/DimensionalTracker)
- [Modrinth](https://modrinth.com/mod/dimensionaltracker)
- [CurseForge](https://legacy.curseforge.com/minecraft/mc-mods/dimensional-tracker)
- [Discord](https://discord.gg/UY4nhvUzaK)

## Changelog

The changelog is on a separate page: [Changelog](Changelog).
