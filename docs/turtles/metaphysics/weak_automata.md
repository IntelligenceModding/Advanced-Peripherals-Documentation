---
comments: true
tags:
  - turtle-upgrade
  - automata
---

# Weak Automata

!!! picture inline end
    ![!Image of the Weak Automata Upgrade](../../img/previews/weak_automata.png){ align=right }

Weak automata is a turtle with a Weak Mechanic Soul upgrade. It has several different abilities:  
• Digging blocks with tools  
• Interact with blocks with an item or empty hand  
• Collect all or specific nearby items  
• Detect nearby items  
• Detect blocks and entities in front of the turtle  
• Charge the turtle with an energy cell in the turtle's inventory  

<p class="picture-spacing" style="--ps:0.05rem;"></p>

---

<center markdown>

| Peripheral Name         | Interfaces with | Has events | Introduced in |
| ----------------------- | --------------- | ---------- | ------------- |
| weak_automata, automata | World           | No         | 0.7r          |

</center>

---

## Functions

### getFuelLevel
```
getFuelLevel() -> number
```
Returns the number of fuel points stored in the turtle.

---

### getMaxFuelLevel
```
getMaxFuelLevel() -> number
```
Returns the maximum amount of fuel points that the turtle can store.

---

### getFuelConsumptionRate
```
getFuelConsumptionRate() -> number
```
Returns the turtle's current fuel consumption rate.

---

### setFuelConsumptionRate
```
setFuelConsumptionRate(rate: number) -> true | nil, string
```
Allows you to control the fuel consumption `rate` of the turtle. See [Cooldowns and Fuel consumption](../../guides/cooldowns_and_fuel_consumption.md) to learn about how fuel consumption affects fuel cost and operation cooldowns.

Returns true if the consumption rate was successfully set, or nil and an error message.

---

### getConfiguration
```
getConfiguration() -> table
```
Returns the configuration values for this automata, including the `operations` table where each operation exposes `getCooldown()` and `getCost(...)`.

---

### lookAtBlock
```
lookAtBlock(options: table | nil) -> table | nil, string
```
Returns a table containing information about the block infront of the turtle or if the operation fails it will return nil and an error message.

#### `options` properties

| name  | type            | Description                                                                                      | Default |
| ----- | --------------- | ------------------------------------------------------------------------------------------------ | ------- |
| pitch | `number | nil`  | Relative pitch degrees, negative means to look up, positive means to look down                   | `0`     |
| yaw   | `number | nil`  | Relative yaw degrees, negative means to turn left, positive means to turn right                  | `0`     |

---

### lookAtEntity
```
lookAtEntity(options: table | nil) -> table | nil, string
```
Returns a table containing information about the entity infront of the turtle or if the operation fails it will return nil and an error message.


#### `options` properties

| name  | type            | Description                                                                                      | Default |
| ----- | --------------- | ------------------------------------------------------------------------------------------------ | ------- |
| pitch | `number | nil`  | Relative pitch degrees, negative means to look up, positive means to look down                   | `0`     |
| yaw   | `number | nil`  | Relative yaw degrees, negative means to turn left, positive means to turn right                  | `0`     |

---

### digBlock
```
digBlock(options: table | nil) -> (boolean, string) | (nil, string)
```
Tries to dig the block that the turtle is looking at with the current item. Returns `true` and the result message if it successfully mines the block, `false` and a reason string if digging fails, or `nil` and an error message if the operation cannot run (e.g. cooldown or insufficient fuel).

#### `options` properties

| name  | type            | Description                                                                                      | Default |
| ----- | --------------- | ------------------------------------------------------------------------------------------------ | ------- |
| pitch | `number | nil`  | Relative pitch degrees, negative means to look up, positive means to look down                   | `0`     |
| yaw   | `number | nil`  | Relative yaw degrees, negative means to turn left, positive means to turn right                  | `0`     |
| sneak | `boolean | nil` | Sneak while digging (default `false`)                                                            | `false` |

---

### useOnBlock
```
useOnBlock(options: table | nil) -> (boolean, string) | (nil, string)
```
Tries to interact with the block that the turtle is looking at with the current item. Returns `true` and the interaction result if the action was consumed, `false` and the interaction result otherwise, or `nil` and an error message if the operation fails.

#### `options` properties

| name  | type            | Description                                                                                      | Default |
| ----- | --------------- | ------------------------------------------------------------------------------------------------ | ------- |
| pitch | `number | nil`  | Relative pitch degrees, negative means to look up, positive means to look down                   | `0`     |
| yaw   | `number | nil`  | Relative yaw degrees, negative means to turn left, positive means to turn right                  | `0`     |
| sneak | `boolean | nil` | Sneak while using (default `false`)                                                              | `false` |

---

### updateBlock
```
updateBlock(options: table) -> (boolean, string) | (nil, string)
```

!!! warning "Requirement"
    Requires compass to be equipped as another peripheral.

Tries to update the text of the sign that the turtle is looking at using `options.text` and/or `options.backText`. Returns `true` on success, `false` and a reason string if the update fails, or `nil` and an error message if the operation fails.

#### `options` properties

| name     | type           | Description                                                                     | Default |
| -------- | -------------- | ------------------------------------------------------------------------------- | ------- |
| pitch    | `number | nil` | Relative pitch degrees, negative means to look up, positive means to look down  | `0`     |
| yaw      | `number | nil` | Relative yaw degrees, negative means to turn left, positive means to turn right | `0`     |
| text     | `string | nil` | The text to apply to the front side of the sign                                 |         |
| backText | `string | nil` | The text to apply to the back side of the sign                                  |         |

---

### scanItems
```
scanItems() -> table
```
Returns a list of items that are around the turtle.

---

### collectItems
```
collectItems([count: number]) -> true | nil, string
```
Tries to collect all items or a specific amount if `count` is given around the turtle.  
Returns true if it successfully collects items or nil and an error message.

---

### collectSpecificItem
```
collectSpecificItem(item: string[, count: number]) -> true | nil, string
```
Tries to collect all items or a specific amount if `count` is given of the given `item` type that are around the turtle.  
Returns true if it successfully collects items or nil and an error message.

---

### feedSoul
```
feedSoul() -> (boolean, string) | (nil, string)
```
Tries to feed the entity that is in front of the turtle to the mechanic soul upgrade in the turtle's selected slot.  
Returns `true` and the interaction result as a string on success, `false` and a reason string if feeding fails, or `nil` and an error message if the operation fails.

---

### chargeTurtle
```
chargeTurtle([fuel: number]) -> (true, number) | false | (nil, string)
```
Tries to fuel the turtle using an energy cell in the turtle's inventory. The `fuel` argument limits the amount of fuel it will try to gain.  
Returns `true` and the amount of fuel points gained on success, `false` if no fuel could be gained, or `nil` and an error message if the operation fails.

---

### placeBlock
```
placeBlock(options: table) -> true | (false | nil, string)
```

!!! warning "Requirement"
    Requires compass to be equipped as another peripheral.

Place the selected block with front, top, and anchor direction.  
Returns `true` if it successfully placed the block, `false` and an error message (e.g. `"COMPASS_NOT_EQUIPPED"`), or `nil` and an error message if the operation fails.

#### `options` properties

| name     | type           | Description                                                       | Default              |
| -------- | -------------- | ----------------------------------------------------------------- | -------------------- |
| x        | `number | nil` | The x offset relative to the turtle                               | `0`                  |
| y        | `number | nil` | The y offset relative to the turtle                               | `0`                  |
| z        | `number | nil` | The z offset relative to the turtle                               | `0`                  |
| anchor   | `string | nil` | The direction the block should anchor                             | Turtle's forward     |
| front    | `string | nil` | The direction the block should facing                             | same as `anchor`     |
| top      | `string | nil` | The direction the top of block should facing                      | `"up"`               |
| text     | `string | nil` | the text going to write on the sign's front side                  |                      |
| backText | `string | nil` | the text going to write on the sign's back side                   |                      |

---

### isOnShip
```
isOnShip() -> boolean
```

!!! warning "Currently Disabled on 1.21.1"
    Requires Valkyrien Skies to be installed. Valkyrien Skies integration is currently disabled in 0.8 (1.21.1).

Returns `true` if turtle is on an assembled ship, `false` otherwise.

---

### getCurrentShip
```
getCurrentShip() -> table | nil
```

!!! warning "Currently Disabled on 1.21.1"
    Requires Valkyrien Skies to be installed. Valkyrien Skies integration is currently disabled in 0.8 (1.21.1).

Returns a table contains current ship's information, or `nil` if the turtle is not on a ship.

---

### canMountToShip
```
canMountToShip() -> table | nil
```

!!! warning "Currently Disabled on 1.21.1"
    Requires Valkyrien Skies to be installed. Valkyrien Skies integration is currently disabled in 0.8 (1.21.1).

Returns a table contains mountable ships' slugs, or `nil` if no ship is found.

---

### mountToShip
```
mountToShip(slug: string | nil) -> true | false, string
```

!!! warning "Currently Disabled on 1.21.1"
    Requires Valkyrien Skies to be installed. Valkyrien Skies integration is currently disabled in 0.8 (1.21.1).

Mount to a ship with given slug. Or chose a random one if no slug is provided.
Returns `true` if mount is succeed. Or `false` and an error message.

---

## Changelog/Trivia

**0.8**
Added vs2 integration `isOnShip`, `getCurrentShip`, `canMountToShip`, and `mountToShip`.

**0.7.36r**
Added `placeBlock` method for accure placement.

**0.7r**  
Added the Weak Automata
