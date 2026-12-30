# Player Detector

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Player Detector block](<https://docs.advanced-peripherals.de/177/img/previews/player_detector.apng>)](<https://docs.advanced-peripherals.de/177/img/previews/player_detector.apng>)

The Player Detector is a useful peripheral that allows you to detect players within a certain range, position and area. You can get a list of all online players and detect when a player clicks on the block.

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| player\_detector | Players | Yes | 0.1b |

---

## Events

### player\_click

Fires when a player clicks on the block.

**Values:**

1. `peripheralName: string` The name of the peripheral (e.g. `player_detector_4`)
2. `uuid: string` The uuid of the player who clicked the block
3. `username: string` The name of the player who clicked the block

```lua
local event, peripheralName, uuid, username = os.pullEvent("player_click")
print("The detector " .. peripheralName .. " was clicked by " .. username)
```

### player\_join

Fires when a player joins the world/a server.

**Values:**

1. `uuid: string` The uuid of the player
2. `username: string` The name of the player
3. `dimension: string` The resource id of the dimension the player is in

```lua
local event, uuid, username, dimension = os.pullEvent("player_join")
print("Player " .. username .. " joined the server in the dimension " .. dimension)
```

### player\_leave

Fires when a player leaves the world/a server.

**Values:**

1. `uuid: string` The uuid of the player
2. `username: string` The name of the player
3. `dimension: string` The resource id of the dimension the player was in

```lua
local event, uuid, username, dimension = os.pullEvent("player_leave")
print("Player " .. username .. " left the server in the dimension " .. dimension)
```

### player\_changed\_dimension

Fires when a player changes dimensions.

**Values:**

1. `uuid: string` The uuid of the player
2. `username: string` The name of the player
3. `fromDim: string` The resource id of the dimension the player was in
4. `toDim: string` The resource id of the dimension the player is in

```lua
local event, uuid, username, fromDim, toDim = os.pullEvent("player_changed_dimension")
print("Player " .. username .. " left the dimension " .. fromDim .. " and is now in " .. toDim)
```

### player\_death

Fires when a player is died.

**Values:**

1. `uuid: string` The uuid of the player
2. `username: string` The name of the player
3. `damageSource: string` The damage source id that killed the player

```lua
local event, uuid, username, damageSource = os.pullEvent("player_death")
print("Player " .. username .. " died by " .. damageSource)
```

> [!NOTE]
>
> **Info**
>
> The events will fire when a player detector has been connected to a computer. You don't have to `.wrap()` or `.find()` the peripheral (unless you intend to send messages).

---

## Functions

> [!NOTE]
>
> **Info**
>
> The player detector supports multidimensional spying(Since 1.19.2-0.7.30r & 1.20.1-0.7.32a). This only works if the config option `playerDetMultiDimensional` is set to true and the option `playerDetMaxRange` is set to -1(infinite)

### getPlayer

```text
getPlayer(name: string, detailed: boolean | nil) -> table | nil
```

Returns information about the player with the `name` passed.  
`name` may be the player's username (case insensitive), or the player's UUID.

Returned table structure see [LuaObjects\#player](<https://docs.advanced-peripherals.de/177/guides/lua_objects/index.md#player>)

```lua
local detector = peripheral.find("player_detector")

-- Get the position of Player123 and print their coordinates
local player = detector.getPlayer("Player123")
print("Position: " .. player.x .. ", " .. player.y .. ", " .. player.z)
```

---

### getOwner

```text
getOwner(detailed: boolean | nil) -> table | nil
```

Same as [`getPlayer`](<#getplayer>) but returns the current owner's information.

---

### getPlayerStat

```text
getPlayerStat(name: string, statId: string...) -> number... | (nil, string)
```

Returns the player's stats or an error string. Can loop `advancedperipherals.iterPlayerStatKeys()` to get all available stat IDs.

```lua
local detector = peripheral.find("player_detector")

local statIds = {}
for statId in advancedperipherals.iterPlayerStatKeys() do
    statIds[#statIds + 1] = statId
end

local stats = table.pack(detector.getPlayerStat("Player123", table.unpack(statIds)))

for i, statId in ipairs(statIds) do
    print(statId .. "=" .. stats[i])
end
```

---

### getOnlinePlayers

```text
getOnlinePlayers() -> table
```

> [!TIP]
>
> **Added in version 0.7r**

Returns a list of all online players.

---

### getPlayersInRange

```text
getPlayersInRange(range: number) -> table
```

Returns a list of players within the given `range` of the peripheral.

> [!NOTE]

The center of the `range` is the Player Detector peripheral and not the Computer.

---

### getPlayersInCoords

```text
getPlayersInCoords(posOne: table, posTwo: table) -> table
```

> [!TIP]
>
> **Added in version 0.7r**

Returns a list of players within the 2 positions `posOne` and `posTwo`.

The `posOne` and `posTwo` tables must contain:

- x: `number`
- y: `number`
- z: `number`

> [!NOTE]
>
> The area encompasses the full blocks from `posOne` to `posTwo` inclusively (`[min, max + 1]` on each axis). Calling `getPlayersInCoords({x=x, y=y, z=z}, {x=x, y=y, z=z})` checks the single block at `(x, y, z)`.

---

### getPlayersInCubic

```text
getPlayersInCubic(w: number, h: number, d: number) -> table
```

> [!TIP]
>
> **Added in version 0.7r**

Returns a list of players within a cuboid centered at the peripheral.  
Where `w`, `h`, `d` correspond to the x, y, z axes and are the width, height and depth of the cuboid.

---

### isPlayerInRange

```text
isPlayerInRange(range: number, username: string) -> boolean
```

Returns true if the player whose username matches the provided `username` is within the given `range` of the peripheral.

---

### isPlayerInCoords

```text
isPlayerInCoords(posOne: table, posTwo: table, username: string) -> boolean
```

> [!TIP]
>
> **Added in version 0.7r**

Returns true if the player is within the 2 positions.

The `posOne` and `posTwo` tables must contain:

- x: `number`
- y: `number`
- z: `number`

---

### isPlayerInCubic

```text
isPlayerInCubic(w: number, h: number, d: number, username: string) -> boolean
```

> [!TIP]
>
> **Added in version 0.7r**

Returns true if the player is within the cuboid centered at the peripheral.  
Where `w`, `h`, `d` correspond to the x, y, z axes and are the width, height and depth of the cuboid.

---

### isPlayersInRange

```text
isPlayersInRange(range: number) -> boolean
```

Returns true if there is any player in the given `range`.

---

### isPlayersInCoords

```text
isPlayersInCoords(posOne: table, posTwo: table) -> boolean
```

> [!TIP]
>
> **Added in version 0.7r**

Returns true if any player is within the 2 positions.

The `posOne` and `posTwo` tables must contain:

- x: `number`
- y: `number`
- z: `number`

---

### isPlayersInCubic

```text
isPlayersInCubic(w: number, h: number, d: number) -> boolean
```

> [!TIP]
>
> **Added in version 0.7r**

Returns true if any player is within the cuboid centered at the peripheral.  
Where `w`, `h`, `d` correspond to the x, y, z axes and are the width, height and depth of the cuboid.

---

## Changelog/Trivia

In early versions the player detector was also a buggy block, like the energy detector. We had bugs where the block used completely wrong coordinates or the range parameters did not work.

**0.7.4r**  
Added more information to the `getPlayerPos` function. (Configurable)

**0.7r**  
Added more functions to the player detector. One to define the range in every 3 axes, one to define 2 positions. Also added `getOnlinePlayers`.

**0.4.2b**  
Added a max range config value.

**0.3b**  
Added the functions `isPlayersInRange` and `isPlayerinRange`.

**0.2.6b**  
Added the function `getPlayersInRange`.

**0.1b**  
Added the player detector, it was the third feature of the mod.
