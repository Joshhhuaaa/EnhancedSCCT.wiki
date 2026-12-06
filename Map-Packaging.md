When releasing a map for other players, make sure you provide all necessary files and avoid modifying original packages to prevent compatibility issues. This page covers which files to include in your release archive.

> [!NOTE]
> Do not modify or rename original game packages or maps. This can cause version mismatches between players during Coop network sessions.

## Release Files
When releasing a map, create an archive containing:

| File | Location | Description |
|------|----------|-------------|
| `<MapName>.scl` | `Data\Maps` | The map itself. |
| `<MapName>_sound.occ` | `Data\Maps` | Sound occlusion data for the map. |
| `<MapName>.ini` | `Data\Maps` | The map configuration. |
| `<MapName>.<ext>` | `Data\System\Localization` | Map name, briefing text, interactions, and emails. |
| `P_<MapName>.<ext>` | `Data\System\Localization` | Pattern Editor text: speeches, objectives, pop-up messages, and notes. |

Localization files are needed for each language you support. `<ext>` is `deu` (German), `esp` (Spanish), `fra` (French), `int` (English / International), or `ita` (Italian).

Also include any new packages created for the map:
- `Data\StaticMeshes`: any new StaticMesh packages
- `Data\Textures`: any new Texture packages
- `Data\Sounds`: any new Sound packages

### Menu Textures
These are `.dds` files in `Data\Magma\DataPC\Textures`, used by the main menu, loading screen, and briefing:

| File | Location | Size |
|------|----------|------|
| `load_map_<mapname>.dds` | `Maps` | 256x256 |
| `loadings_map_<mapname>.dds` | `Maps` | 256x256 |
| `map_<mapname>.dds` | `Maps` | 256x128 |
| `<MapName>_loading_1.dds` | `GenLoadings` | 512x512 |
| `<MapName>_loading_2.dds` | `GenLoadings` | 128x512 |
| `<CharacterName>.dds` | `NewGame` | 256x256 |

The `<mapname>` textures are named after the map's `MapIcon` and `MapImage` values, which by convention are `map_<mapname>`. The loading textures are named after the map's `MapName`. The `NewGame` texture is only needed if your briefing introduces a new character.

> [!NOTE]
> Stock maps also ship with a `<MapName>_sound.uns` file. This was used by Ubisoft's old SoundEditor tools and is **not** needed for custom maps, so UnrealEd no longer generates it.

> [!TIP]
> UnrealEd generates a `.json` file listing the sounds your map uses, so reDARE knows which sounds to include in your sound bank. It does not need to be included in your release.
