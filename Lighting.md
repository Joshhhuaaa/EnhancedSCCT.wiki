Splinter Cell: Chaos Theory significantly modifies Unreal Engine 2's lighting. Most lights in a level are per-pixel lights, which can cast real-time shadows, and each light can be limited to a set of actors. SCCT also adds the `ELight` actor which extends the standard Light so it can be switched on and off or have its flicker toggled during gameplay. This page explains how they work and when to use them.

## <img width="32" height="32" alt="Light" src="https://github.com/user-attachments/assets/64e89a14-e664-4459-b0e0-9e21919a61e8"/> Light
To add a standard Light, simply right-click in one of the viewports and select `Add Light Here`.

<img width="480" height="820" alt="Light Properties" src="https://github.com/user-attachments/assets/41f64a36-9bba-4ed5-919b-d8469afcc8d0"/>


A new light uses `LightEffect=LE_Omni` by default. The `LightEffect` decides which lighting system the light belongs to:

| `LightEffect`            | Description                                                                                                                                    |
|--------------------------|------------------------------------------------------------------------------------------------------------------------------------------------|
| `LE_Omni`                | Omni-directional light baked into lightmaps (BSP) and vertex lighting (static meshes).                                                         |
| `LE_Spotlight`           | Spotlight baked into lightmaps and vertex lighting.                                                                                            |
| `LE_EPP_Omni`            | Per-pixel omni-directional light. Does not cast shadows.                                                                                       |
| `LE_EPP_Spotlight`       | Per-pixel spotlight. This is the one that casts the signature Splinter Cell shadows.                                                           |
| `LE_PS2_ShadowSpotlight` | Left over from the PlayStation 2 version. It still works on PC, but it can't flicker, so there is no reason to use it over `LE_EPP_Spotlight`. |

The most common types you will be using in SCCT are `LE_EPP_Omni` and `LE_EPP_Spotlight`. Both are per-pixel lighting types, as indicated by the "EPP" in their names.

`LE_Omni` and `LE_Spotlight` are not very common in SCCT, but they can still be used for lightmaps and vertex lighting when needed. Ubisoft's maps also use them with `LightBrightness=0` and only `HeatRadius` / `HeatIntensity` set, so they show up in thermal vision without lighting anything.

> [!NOTE]
> Only `LE_EPP_Spotlight` casts shadows. Setting `bCastShadows=True` on an `LE_EPP_Omni` does nothing.

### Lighting Properties
| Property                          | Description                                                                                                                                                                                                                                                                                |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bCastShadows`                    | Enables real-time shadows. Only works with `LE_EPP_Spotlight`.                                                                                                                                                                                                                             |
| `bEnableSpecular`                 | Enables specular lighting (shine) from this light.                                                                                                                                                                                                                                         |
| `bForceLightInclusion`            | Forces the light onto every actor and surface within its radius, ignoring `LightSet` and Per Pixel Light Lists. Ubisoft only sets this on lights that UnrealScript spawns at runtime (chemical flares, candles and muzzle flashes), so you'll probably never need it on a light you place. |
| `DiffuseRadius`                   | How far the light reaches. This replaces `LightRadius` from standard UE2, which SCCT does not use for this.                                                                                                                                                                                |
| `FlickerMinIntensity`             | The lowest brightness a flickering light dips to. Only used when `LightType=LT_Flicker`.                                                                                                                                                                                                   |
| `LightSet`                        | Limits which actors the light affects. See the Light Set section below.                                                                                                                                                                                                                    |
| `LightType`                       | `LT_Steady` for a normal light, `LT_Flicker` for a flickering per-pixel light, `LT_None` for off.                                                                                                                                                                                          |
| `RelevantToAI`                    | If `True`, the light counts toward how visible characters and gameplay objects are. Turn it off for lights that should not affect Sam's visibility to guards.                                                                                                                              |
| `ShadowsTurnOffStart`             | Distance from the camera at which this light's shadows start to fade. `0` starts the fade at the camera.                                                                                                                                                                                   |
| `ShadowsTurnOffDistance`          | Distance from the camera at which this light's shadows turn off completely. `0` means the shadows never turn off.                                                                                                                                                                          |
| `SpecularRadius`                  | How far the specular lighting reaches. The editor copies `DiffuseRadius` into it whenever you edit the light, so the two always match, unless `LightSet=LS_Selective`.                                                                                                                     |
| `TurnOffDistance`                 | Distance from the camera at which the light turns off completely. `0` means the light never turns off.                                                                                                                                                                                     |
| `TurnOffDistancePercentageFadeIn` | How far into `TurnOffDistance` the light starts to fade. The default `0.9` starts the fade at 90%. `1.0` turns the light off with no fade, and `0.0` starts the fade at the camera.                                                                                                        |
| `VisibilityIntensityHack`         | Multiplies how much this light adds to Sam's visibility. `1.0` is normal, lower values make the light count for less.                                                                                                                                                                      |
| `ZoneList`                        | Up to 4 `ZoneInfo`s that this light is allowed to reach in addition to its own zone.                                                                                                                                                                                                       |

> [!NOTE]
> Both `DiffuseRadius` and `SpecularRadius` have a minimum of `100`. Any lower value is raised to `100` when you edit the light.

> [!TIP]
> Enhanced SCCT adds an in-game graphics option, **Shadow Distance** (1x / 2x / 4x / 8x), which multiplies `TurnOffDistance`, and `ShadowsTurnOffStart` / `ShadowsTurnOffDistance` when they are set. For example, a light with `TurnOffDistance=1000` stays on until `8000` at 8x. The editor always uses 1x, so set your distances for 1x.

### <img width="32" height="32" alt="Spotlight" src="https://github.com/user-attachments/assets/9cded1fd-e461-453e-8123-e2bb99c41471"/> Spotlight Properties
These only apply to `LE_EPP_Spotlight`. A per-pixel spotlight is a pyramid that starts at the light and grows along the direction the light faces.

| Property         | Description                                                                                                                                                                                                                           |
|------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `SpotCenterZ`    | The distance from the light at which `SpotNearWidth` and `SpotNearHeight` are measured. With the same width and height, a higher value gives a narrower beam and sharper shadows, and a lower value a wider beam with softer shadows. |
| `SpotNearHeight` | Full height of the lit area at `SpotCenterZ`.                                                                                                                                                                                         |
| `SpotNearWidth`  | Full width of the lit area at `SpotCenterZ`.                                                                                                                                                                                          |
| `SpotTexture`    | Texture projected by the spotlight. It shapes the edge of the beam.                                                                                                                                                                   |
| `SpotVolume`     | Static mesh drawn as the spotlight's visible volume. The zone's `SpotVolumeMaterial` is used to render it.                                                                                                                            |

### Light Set
`LightSet` limits which actors a light affects. The engine sorts actors into characters (pawns, including Sam), particles (emitters) and everything else, and each `LightSet` picks which of those the light affects.

| `LightSet`         | Description                                                                                                                                                                      |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `LS_All`           | Affects all actors.                                                                                                                                                              |
| `LS_Characters`    | Affects only characters.                                                                                                                                                         |
| `LS_NonCharacters` | Affects every actor except characters. The light does not count toward Sam's visibility.                                                                                         |
| `LS_Particles`     | Affects only particles. The light does not count toward Sam's visibility.                                                                                                        |
| `LS_Selective`     | Affects characters, plus any actor or surface that has this light in its Per Pixel Light List. It is also the only set that lets you give `SpecularRadius` its own value.        |

### Per Pixel Light List
Static meshes, movers, emitters, gameplay objects and BSP surfaces only receive per-pixel lighting from the lights in their Per Pixel Light List. Each actor or surface can list up to 4 lights. An actor with an empty list is not lit by per-pixel lights at all, so it renders black.

For an actor, the list is `PerPixelLightsList` in its properties.

<img width="480" height="968" alt="Actor Properties" src="https://github.com/user-attachments/assets/262ee3a8-3d83-4dc5-a89a-8a27218dc95d"/>

For a BSP surface, open its `Surface Properties`, add the light to `PerPixelLightsList` on the PerPixelLight tab, then click **Apply List**.

<img width="432" height="268" alt="Surface Properties" src="https://github.com/user-attachments/assets/9359e43d-66b9-4f7f-b63f-86ee3cd3a8d0"/>

Lights with `bForceLightInclusion=True` do not need to be in any list.

## Light Color
Just like standard UE2, you have access to `LightBrightness`, `LightHue` and `LightSaturation`.

<img width="480" height="372" alt="Light Color" src="https://github.com/user-attachments/assets/9df1946c-4071-45fc-be1b-455e9555b066"/>


| Property             | Description                                                                                   |
|----------------------|-----------------------------------------------------------------------------------------------|
| `LightBrightness`    | Controls the overall intensity of the light.                                                  |
| `LightHue`           | Controls the color of the light.                                                              |
| `LightSaturation`    | Controls the strength of the color. Lower values produce stronger color tinting.              |
| `SM3_LightIntensity` | Multiplies the light's color, on top of `LightBrightness`, in the Shader Model 3.0 renderer only. It has no effect in Shader Model 1.1. The default is `128`. |

### Light Color Specular
A separate color section for specular lighting. By default, specular uses the same color as the light. Set `bIndependentSpecularColor=True` to give it its own `LightSpecularBrightness`, `LightSpecularHue` and `LightSpecularSaturation`.

<img width="480" height="388" alt="Light Color Specular" src="https://github.com/user-attachments/assets/ec339441-7839-476e-b59a-e89a1b4269a6"/>

`SM3_LightSpecularIntensity` works like `SM3_LightIntensity` for the specular color, and applies whether or not `bIndependentSpecularColor` is set.

### Light Beam Volume Properties
A deprecated feature carried over from previous Splinter Cell games, used for mesh-based light beams. It can be ignored in SCCT.

## ELight
To add an `ELight`, it must be selected in the Actor Browser for `Add ELight Here` to appear on the right-click menu.

Alternatively, you can right-click an existing Light and choose `Convert` -> `To ELight`.

`ELight` is an extension of the standard Light, with a few differences:
- A standard Light is static and can never change during gameplay. An `ELight` can be switched on and off.
- Interactive lights linked to `EGameplayObject` actors such as light switches require an `ELight` actor.

<img width="480" height="868" alt="ELight Properties" src="https://github.com/user-attachments/assets/41ba78b0-e424-4981-a481-fb945caa9f6c"/>

| Property           | Description                                                                                                                                                                                  |
|--------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `bFlickers`        | If `True`, sets `LightType=LT_Flicker` when the level begins. Unlike setting `LT_Flicker` directly, triggering the light from a pattern event turns the flicker on and off.                  |
| `bNPCShadowDetect` | Allows guards to detect a character's shadow cast by this light and react to it even when they can't see the character. Requires `bCastShadows=True`, so this will be an `LE_EPP_Spotlight`. |