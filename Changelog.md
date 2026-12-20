# Dimensional Tracker changelog

[Dimensional Tracker](Home)

## [1.7.1] - 2026-12-17

### Added

- "Time in &lt;dimension&gt;" statistics on Fabric with [Polymer](https://modrinth.com/mod/polymer), and the option `enable-time-stats`.
- Forge 1.20.1 support.

## [1.6.1] - 2026-12-11

### Added

- Minecraft 26.4 support.

### Fixed

- Placeholders failed with `IllegalAccessError` on Fabric 1.21 - 1.21.10.

## [1.6.0] - 2026-10-04

### Added

- Minecraft 26.3 support.

### Changed

- Team names of non-vanilla dimensions include the namespace: `mymod:arena` uses `dimTracker.mymod_arena`.
- The mod creates a deleted or missing team again when a player enters its dimension, and keeps manual color changes.

### Fixed

- Placeholders read the player dimension outside the server thread (Fabric).

## [1.5.1] - 2026-08-16

### Added

- Builds for Fabric 1.20 - 1.21.11 and NeoForge 1.21 - 1.21.11.

## [1.5.0] - 2026-04-19

### Added

- Minecraft 26.1 and 26.2 support.
- NeoForge support.

## [1.4.1] - 2025-03-09

### Fixed

- A conflict of the mixin config file name with other mods.

## [1.4.0] - 2025-03-06

### Added

- Placeholders for [Text Placeholder API](https://modrinth.com/mod/placeholder-api).
- The config file `config/DimensionalTracker.properties` with `enable-teams`, `enable-placeholders` and the dimension entries.

### Changed

- The minimum Minecraft version is 1.21.

## [1.3.0] - 2024-01-28

### Fixed

- A player who moves to a dimension without a team leaves the old `dimTracker.*` team.

## [1.2.0] - 2023-11-27

### Added

- Support for non-vanilla dimensions: create a team `dimTracker.<dimension>`.

### Changed

- The teams `dimTracker.nether` and `dimTracker.end` are renamed to `dimTracker.the_nether` and `dimTracker.the_end`.
- Teams stay after a server stop, and players in other teams are left alone.

## [1.1.0] - 2023-11-21

### Fixed

- A rare `ConcurrentModificationException`.

## [1.0.0] - 2023-11-19

### Added

- First release for Fabric 1.20 - 1.20.2.
