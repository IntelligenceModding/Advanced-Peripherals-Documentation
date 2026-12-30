# Smart Chestplate

The Smart Chestplate is an advanced chestplate that gives the wearer 5 extra programmable arms (Smart Hands), each with its own inventory slot and a 10-block reach relative to the wearer's eyes.

The functions below exist in the `smartglasses` API, which requires wearing [Smart Glasses](<https://docs.advanced-peripherals.de/177/items/smart_glasses/index.md>) to operate.  
In addition to the high-level `wrapSmartHand(index)` wrapper, low-level functions `smartHandPos`, `smartHandMove`, `smartHandDropItem`, `smartHandSuckItem`, `smartHandAttack`, `smartHandDig`, and `smartHandUse` are exposed directly on `smartglasses`.

---

## Functions

### pingSmartChest

```text
pingSmartChest() -> (false, string) | (true, number)
```

check if a Smart Chestplate is equipped, and returns available Smart Hands count.

---

### smartChestList

```text
smartChestList() -> table | (nil, string)
```

lists Smart Chestplate inventory.

---

### smartChestImportItem

```text
smartChestImportItem(filter: table | nil) -> number | (nil, string)
```

Imports items from the owner's inventory into the Smart Chestplate.

---

### smartChestExportItem

```text
smartChestExportItem(filter: table | nil) -> number | (nil, string)
```

Exports items from the Smart Chestplate to the owner's inventory.

---

### wrapSmartHand

```text
wrapSmartHand(index: number) -> table
```

Wraps a Smart Hand on the Smart Chestplate.

`index` should be in the range `[1, <handsCount>]` (1–5). If `index` exceeds the range, it will not throw an error immediately, but later operations will fail with `"HAND_DOES_NOT_EXISTS"`.

#### hand.getIndex

```text
getIndex() -> number
```

Returns the Smart Hand's index.

#### hand.getItem

```text
getItem() -> table | nil
```

Returns the item currently held by the Smart Hand, or `nil` if empty.

#### hand.importItem

```text
importItem(filter: table | nil) -> number | (nil, string)
```

Imports an item from the owner's inventory into the Smart Hand.

#### hand.exportItem

```text
exportItem(filter: table | nil) -> number | (nil, string)
```

Exports an item from the Smart Hand to the owner's inventory.

#### hand.getPos

```text
getPos() -> (number, number, number, number, number) | (nil, string)
```

Returns the Smart Hand's current position relative to the wearer's eyes, or `nil` and an error message.  
Values are `x`, `y`, `z`, `pitch`, `yaw`.

#### hand.setPos

```text
setPos(x: number, y: number, z: number) -> true | (false, string)
setPos(pos: table) -> true | (false, string)
```

Moves the Smart Hand to the target position relative to the wearer's eyes (clamped within a 10-block radius).  
When passing a `pos` table, if any of `x`, `y`, or `z` is specified, all three must be provided.

`pos`:

```lua
{
    x = number,
    y = number,
    z = number,
    pitch = number,
    yaw = number,
}
```

#### hand.suck

```text
suck([count: number][, filter: string]) -> number | (nil, string)
```

Collects dropped items and pickupable arrows around the Smart Hand.  
`count` and `filter` are optional and may be passed in either order.  
`filter` is an **entity type ID** (e.g. `"minecraft:item"`) or an entity tag starting with `#` (not an item ID).

#### hand.drop

```text
drop(count: number | nil) -> number | (nil, string)
```

Drops items from the Smart Hand.

#### hand.attack

```text
attack(options: table | nil) -> true | (nil, string)
```

Lets the Smart Hand perform an attack action (requires holding an item/tool).

`options`:

```lua
{
    sneak = boolean, -- attack with sneaking flag
    ground = boolean, -- simulate attack on ground, required for some weapons' special abilities (e.g. sweeping edge)
}
```

#### hand.dig

```text
dig(options: table | nil) -> true | number | (nil, string)
```

Lets the Smart Hand perform a dig action (requires holding a tool).  
Returns `true` when the block is broken, a progress number in `(0, 1)` while breaking a block over multiple calls, or `nil` and an error message.

`options`:

```lua
{
    sneak = boolean, -- dig with sneaking flag
}
```

#### hand.use

```text
use(options: table | nil) -> (boolean, string) | (nil, string)
```

Lets the Smart Hand perform a use/right-click action.  
Returns `consumesAction` (`boolean`) and the Minecraft `InteractionResult` name (`string`), or `nil` and an error message.

`options`:

```lua
{
    sneak = boolean, -- use with sneaking flag
}
```

---

## Changelog/Trivia

**0.8**  
Added Smart Chestplate
