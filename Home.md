Welcome to the documentation for the Moving Block Mod in Jump King!

You will find the basics of the mod in the [Getting started](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Getting-Started) page,
and more advanced options in the [Moving platform](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-Platform) and
[Lever](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Lever) pages.

# Property reference

In this section, you can find all properties existing in the mod, with a short description and a link to its usage.

> List or object start with UpperCase, other properties with lowerCase.

## Moving platform

A [moving platform](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) is a set of blocks moving together, with a texture.

| Property | Type | Description | How to Use |
|----------|------|-------------|------------|
| `movingPlatforms` | list | Scope to place some moving platforms | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `movingPlatform` | object | Scope containing moving platform infos | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `screen` | int | Screen where the platorm need to be (start at 1) | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `hitboxName` | string | Name of the hitbox file | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `textureName` | string | Name of the texture file | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `textureOffsetX` | int | [Default 0] Offset of the texture on X axis | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `textureOffsetY` | int | [Default 0] Offset of the texture on Y axis | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `travelTime` | float | Total travel time of the platform through its entire path | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `pingPongMode` | bool | [Default false] Enabled, it will do the path forward, then backward | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `leverId` | string | Optional link to the associated Lever | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `movingBehaviour` | string | Moving behaviour of the platform when a `leverId` is associated | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `waypoints` | list | The moving platform path, defined by several `waypoint` | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `criticalAreas` | list | Critical areas the moving platform might have `criticalArea` | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |

### Waypoint

A [waypoint](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) represents a key position that the moving platform will pass through at a certain time.

| Properties | Type | Description | How to Use |
|------------|------|-------|------------|
| `waypoint` | object | Scope containing waypoint infos | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `X` | int | X coordinate, relative to the screen | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `Y` | int | Y coordinate, relative to the screen | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `screenOffset` | int | Option to let the platform pass through different screens | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `time` | float | The time from the start at which the platform should reach this waypoint | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `relativeTime` | float | The time from the previous waypoint at which the platform should reach this waypoint | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |

### Critical area

A [critical area](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) is used to prevent a situation where possible compression could occur between a moving platform and a solid block.

| Properties | Type | Description | How to Use |
|------------|------|-------|------------|
| `criticalArea` | object | Scope containing critical area infos | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `X` | int | X coordinate, relative to the screen | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `Y` | int | Y coordinate, relative to the screen | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `width` | int | Area width (in pixels, not blocks) | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `height` | int | Area height (in pixels, not blocks) | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `screenOffset` | int | Offset screen of the area | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `respawnX` | int | When area triggered, X coordinate where the player respawn | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `respawnY` | int | When area triggered, Y coordinate where the player respawn | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |

## Lever

A [lever](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Levers) is a block that has a specific behavior on its linked moving platforms.

| Properties | Type | Description | How to Use |
|------------|------|-------|------------|
| `levers` | list | Scope containing some `Lever` | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `lever` | object| Scope containing lever infos | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `leverId` | string | Identifier of the lever when linking to moving platforms | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `startState` | bool | State when start a new game | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `activationType` | string | Lever behaviour when the player triggers it | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `leverAreas` | list | Scope containing some `leverArea` | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |

### LeverArea

A [lever area](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Levers) is the physical representation of a lever in the level. This is what the player triggers and sees. There can be more than one per lever.

| Properties | Type | Description | How to Use |
|------------|------|-------|------------|
| `leverArea` | object | Scope containing lever area infos | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `screen` | int | Screen where the activation area is, a moving platform can be controlled through multiple screen | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `textureName` | string  | Name of the texture file representing the lever at this area | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `textureOffsetX` | int | [Default 0] Offset of the texture on X axis | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `textureOffsetY` | int | [Default 0] Offset of the texture on Y axis | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `X` | int | X coordinate, relative to the screen | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `Y` | int | Y coordinate, relative to the screen | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `width` | int | Area width in pixels, it allows you to create thin activation area | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
| `height` | int | Area height in pixels, it allows you to create thin activation area | [Link](https://github.com/elmousse/MovingBlockMod-JumpKing/wiki/Moving-platforms) |
