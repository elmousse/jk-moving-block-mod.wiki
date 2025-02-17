Welcome to the documentation for the Moving Block Mod in Jump King!

You will find the basics of the mod in the Getting started page, and more advanced options in the Moving platform and Lever pages.

# Index

In the index section, you can find all properties existing in the mod, with a short description and a link to its usage.

## Moving platform

| Property | Type | Description | How to Use |
|----------|------|-------------|------------|
| `MovingPlatforms` | list | Scope to place some moving platforms |  |
| `MovingPlatform` | object | Scope containing moving platform infos |  |
| `screen` | int | Screen where the platorm need to be (start at 1) |  |
| `hitboxName` | string | Name of the hitbox file |  |
| `textureName` | string | Name of the texture file |  |
| `textureOffsetX` | int | [Default 0] Offset of the texture on X axis |  |
| `textureOffsetY` | int | [Default 0] Offset of the texture on Y axis |  |
| `travelTime` | float | Total travel time of the platform through its entire path |  |
| `pingPongMode` | bool | [Default false] Enabled, it will do the path forward, then backward |  |
| `leverId` | string | Optional link to the associated Lever |  |
| `movingBehaviour` | string | Moving behaviour of the platform when a `leverId` is associated |  |
| `Waypoints` | list | The moving platform path, defined by several `Waypoint` |  |
| `CriticalAreas` | list | Critical areas the moving platform might have `CriticalArea` |  |

### Waypoint

| Properties | Type | Description | How to Use |
|------------|------|-------|------------|
| `Waypoint` | object | Scope containing waypoint infos |  |
| `X` | int | X coordinate, relative to the screen |  |
| `Y` | int | Y coordinate, relative to the screen |  |
| `screenOffset` | int | Option to let the platform pass through different screens |  |
| `time` | float | The time from the start at which the platform should reach this waypoint |  |
| `relativeTime` | float | The time from the previous waypoint at which the platform should reach this waypoint |  |

### Critical area

| Properties | Type | Description | How to Use |
|------------|------|-------|------------|
| `CriticalArea` | object | Scope containing critical area infos |  |
| `X` | int | X coordinate, relative to the screen |  |
| `Y` | int | Y coordinate, relative to the screen |  |
| `width` | int | Area width (in pixels, not blocks) |  |
| `height` | int | Area height (in pixels, not blocks) |  |
| `screenOffset` | int | Offset screen of the area |  |
| `respawnX` | int | When area triggered, X coordinate where the player respawn |  |
| `respawnY` | int | When area triggered, Y coordinate where the player respawn |  |

## Lever

| Properties | Type | Description | How to Use |
|------------|------|-------|------------|
| `Levers` | list | Scope containing some `Lever` |  |
| `Lever` | object| Scope containing lever infos |  |
| `leverId` | string | Identifier of the lever when linking to moving platforms |  |
| `startState` | bool | Identifier of the lever when linking to moving platforms |  |
| `LeverAreas` | list | Scope containing some `LeverArea` |  |
