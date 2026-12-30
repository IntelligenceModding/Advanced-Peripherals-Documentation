# Environment Detector

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Environment Detector block](<https://docs.advanced-peripherals.de/176/img/previews/environment_detector.apng>)](<https://docs.advanced-peripherals.de/176/img/previews/environment_detector.apng>)

The Environment Detector provides current information from the environment like the current time, the current moon phase, the light level of the block and many more.

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| environment\_detector | World | No | 0.1b |

---

## Functions

### getFuelLevel

```text
getFuelLevel() -> number
```

Returns the current stored fuel (available on the block and turtle variants).

---

### getMaxFuelLevel

```text
getMaxFuelLevel() -> number
```

Returns the maximum amount of fuel that can be stored (available on the block and turtle variants).

---

### getFuelConsumptionRate

```text
getFuelConsumptionRate() -> number
```

Returns the current fuel consumption rate (available on the block and turtle variants).

---

### setFuelConsumptionRate

```text
setFuelConsumptionRate(rate: number) -> true | (nil, string)
```

Sets the fuel consumption rate (available on the block and turtle variants). See [Cooldowns and Fuel consumption](<https://docs.advanced-peripherals.de/176/guides/cooldowns_and_fuel_consumption/index.md>).

---

### getBiome

```text
getBiome() -> string
```

Returns the current biome the block is in.

```lua
local detector = peripheral.find("environment_detector")

-- e.g. prints "Biome: minecraft:plains"
print("Biome: " .. detector.getBiome())
```

---

### getBlockLightLevel

```text
getBlockLightLevel() -> number
```

Returns the block light level (0 to 15) at the detector block, this can be influenced by light sources

---

### getSkyLightLevel

```text
getSkyLightLevel() -> number
```

Returns the current sky light level from 0 to 15 (like a daylight sensor).

---

### getDayLightLevel

```text
getDayLightLevel() -> number
```

Returns the day light level of the current world from 0 to 15. This is uneffected by blocks covering the peripheral.

---

### getTime

```text
getTime() -> number
```

> [!WARNING]
>
> **WIP**

Returns the daytime of the current world.

---

### isSlimeChunk

```text
isSlimeChunk() -> boolean
```

Returns true if the current chunk is a slime chunk.

---

### getDimension

```text
getDimension() -> string
```

Returns the name of the current dimension (ex. `minecraft:overworld`, `minecraft:the_nether` or `minecraft:the_end`).

```lua
local detector = peripheral.find("environment_detector")

-- e.g. prints "Dimension: the_nether"
print("Dimension: " .. detector.getDimension())
```

---

### listDimensions

```text
listDimensions() -> table
```

Returns a table with all of the registered dimensions for the current world, this includes modded dimensions.

> [!NOTE]
>
> **Example**
>
> As an example `listDimensions` might return a table like so:
>
> ```text
> {"minecraft:overworld", "minecraft:the_nether", "minecraft:the_end", "twilightforest:twilight_forest"}
> ```

---

### getMoon

```text
getMoon() -> number, string
```

Returns the current moon phase's id and its name. Outside the Overworld, returns `0, "Moon.exe not found..."`.

> [!NOTE]
>
> **Info**
>
> There are 8 different moon phases (note that phase `3` currently spells `"Wanning crescent"` in code):
>
> | ID | Name |
> | --- | --- |
> | 0 | Full moon |
> | 1 | Waning gibbous |
> | 2 | Third quarter |
> | 3 | Wanning crescent |
> | 4 | New moon |
> | 5 | Waxing crescent |
> | 6 | First quarter |
> | 7 | Waxing gibbous |

---

### isRaining

```text
isRaining() -> boolean
```

Returns true if it is raining.

---

### isThunder

```text
isThunder() -> boolean
```

Returns true if it is thundering.

---

### isSunny

```text
isSunny() -> boolean
```

Returns true if it is sunny.

---

### canSleepHere

```text
canSleepHere() -> boolean
```

Returns `true` if it is currently night time in the detector's dimension (`!level.isDay()`).

---

### canPlayerSleep

```text
canPlayerSleep(playername: string) -> boolean | (false, string)
```

Returns whether the given player can currently sleep, or `false` with an error string (`"player_not_online"` or `"not_allowed_in_dimension"`).

---

### getRadiation

```text
getRadiation() -> table
```

> [!TIP]
>
> **Added in version 0.6.1b**

> [!WARNING]
>
> **Requirement**
>
> Requires the [Mekanism](<https://www.curseforge.com/minecraft/mc-mods/mekanism>) mod to be installed

Returns the current radiation level from the Mekanism mod with the radiation unit.

#### Properties

| table | Description |
| --- | --- |
| radiation: `string` | The current radiation level as a string |
| unit: `string` | The radiation unit |

---

### getRadiationRaw

```text
getRadiationRaw() -> number
```

> [!TIP]
>
> **Added in version 0.6.5b**

> [!WARNING]
>
> **Requirement**
>
> Requires the [Mekanism](<https://www.curseforge.com/minecraft/mc-mods/mekanism>) mod to be installed

Returns the current raw radiation level in Sv/h.

---

### scanEntities

```text
scanEntities(range: number[, detailed: boolean][, filter: string]) -> table | (nil, string)
```

Returns a table with all [entities](<https://docs.advanced-peripherals.de/176/guides/lua_objects/index.md#entity>) in the given range, or `nil` and an error message if the operation fails (e.g. radius too large, cooldown, or insufficient fuel).  
Coordinates are relative and not absolute.

`detailed` and `filter` are optional and may be passed in either order.  
`filter` may be an entity type ID, or an entity tag starting with `#`.

---

### scanShips

```text
scanShips(range: number) -> table
```

> [!WARNING]
>
> **Currently Disabled on 1.21.1**
>
> Requires Valkyrien Skies to be installed. Valkyrien Skies integration is currently disabled in 0.8 (1.21.1).

Returns a table with all ships in the given range.  
Coordinates are relative and not absolute.

---

## Changelog/Trivia

**0.8** Added vs2 integration `scanShips`.

**0.6.5b**  
Added `getRadiationRaw`

**0.6.1b**  
Added `getRadiation`

**0.3.3b**  
Added many more functions to the environment detector. The environment detector was a useless block before this update.

**0.1b**  
Added the block. It was the second feature of the mod.
