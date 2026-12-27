---
comments: true
tags:
  - peripheral
  - pocket-upgrade
---

# Inventory Manager

!!! picture inline end
    ![!Image of the Inventory Manager block](../img/previews/inventory_manager.apng){ align=right }

The Inventory Manager can communicate with the player's inventory. You need to assign yourself to a [Memory Card](../items/memory_card.md) and put the card into the manager to use it.

!!! note
    Only one Memory Card can be used per Inventory Manager.

<p class="picture-spacing" style="--ps:0.6rem;"></p>

---

<center markdown>

| Peripheral Name   | Interfaces with  | Has events | Introduced in |
| ----------------- | ---------------- | ---------- | ------------- |
| inventory_manager | Player Inventory | No         | 0.5b          |

</center>

---

## Functions

### getOwner
```
getOwner() -> (string, string) | nil
```

Returns the uuid and the username of the owner of the memory card in the manager.
Returns `nil` if there is no memory card or owner is offline.

---

### size
```
size() -> number
```

Returns the size of the player's inventory.

---

### getCuriosSizes
```
getCuriosSizes() -> table
```

!!! warning "Requirement"
    Requires the [Curios API mod](https://modrinth.com/mod/curios) to be installed

Returns the sizes of the player's curios inventory.

Result format:
```
{
    [<slot name>]: string = <slot count>: number
}
```

---

### list
```
list() -> table
```

Returns the contents of the player's inventory as a map of `slot` -> `item`.

#### Item Properties

See [Item Stack](../guides/lua_objects.md#item-stack) for full details:

| item                   | Description                                           |
| ---------------------- | ----------------------------------------------------- |
| name: `string`         | The registry name of the item                         |
| count: `number`        | The amount of the item                                |
| maxStackSize: `number` | Maximum stack size for the item type                  |
| displayName: `string`  | The item's display name                               |
| tags: `table`          | A map of item tags (`{ [tag] = true }`)               |
| prototype: `table`     | Default component data                                |
| components: `table`    | The item's component data                             |
| nbt: `string?`         | CC:T-compatible NBT hash of component data (or `nil`) |

---

### listCurios
```
listCurios() -> table
```

!!! warning "Requirement"
    Requires the [Curios API mod](https://modrinth.com/mod/curios) to be installed

Returns the contents of the player's curios inventory.

Result format:
```
{
    [<slot name>]: string = {
        [<slot>]: number = <item>: table -- includes `isActive: boolean`
    }
}
```

---

### importItem
```
importItem(fromName: string, filter: table | nil) -> number | (nil, string)
```

Adds items to the player's inventory and returns the amount of items added, or `nil` and an error message if the filter could not be parsed.

`fromName` is the source inventory's peripheral name (or `"@"` for the player's own inventory).  
`filter` is an optional item filter to define how to move items. Player inventory slots are 1-indexed: `1`–`36` main inventory, `37`–`40` armor (boots to helmet), `41` offhand.

```lua linenums="1"
local manager = peripheral.find("inventory_manager")

-- Add 32 cobblestone to the player's offhand slot from the block above
manager.importItem("@up", {name="minecraft:cobblestone", toSlot=41, count=32})
```

---

### importCuriosItem
```
importCuriosItem(slotName: string, fromName: string, filter: table | nil) -> number | (nil, string)
```

!!! warning "Requirement"
    Requires the [Curios API mod](https://modrinth.com/mod/curios) to be installed

Adds items into the player's curios inventory and returns the amount of items added, or `nil` and an error message on filter error.

---

### exportItem
```
exportItem(toName: string, filter: table | nil) -> number | (nil, string)
```

Removes items from the player's inventory and returns the amount of items removed, or `nil` and an error message if the filter could not be parsed.

`toName` is the target inventory's peripheral name (or `"@"` for the player's own inventory).  
`filter` is an optional item filter to define how to move items.

!!! tip
    You can use both relative (`@right`, `@left`, `@front`, `@back`, `@top`, `@bottom`) and cardinal (`@north`, `@south`, `@east`, `@west`, `@up`, `@down`) directions for the `toName` argument to refer to an inventory directly relative to the inventory manager block.

```lua linenums="1"
local manager = peripheral.find("inventory_manager")

-- Remove up to 5 of the item in slot 1 of the player's inventory
-- and place it in the block above
manager.exportItem("@up", {name="minecraft:cobblestone", toSlot=3, fromSlot=1, count=5})
```

---

### exportCuriosItem
```
exportCuriosItem(slotName: string, toName: string, filter: table | nil) -> number | (nil, string)
```

!!! warning "Requirement"
    Requires the [Curios API mod](https://modrinth.com/mod/curios) to be installed

Removes items from the player's curios inventory and returns the amount of items removed, or `nil` and an error message on filter error.

---

### wrapStorageItem
```
wrapStorageItem(slot: number) -> table | nil
```

Returns the wrapped operations of a storage item (e.g. backpack, bucket), or `nil` if the slot does not contain a supported storage item.

#### Wrapped Operations

| Operation                   | Description                                            |
| --------------------------- | ------------------------------------------------------ |
| `isValid(): boolean`        | If other operations are still valid to perform.        |
| `isItemStorage(): boolean`  | If item operations are valid to perform on this item.  |
| `isFluidStorage(): boolean` | If fluid operations are valid to perform on this item. |

| Item operation                                                              | Description                                                  |
| --------------------------------------------------------------------------- | ------------------------------------------------------------ |
| `size()` -> `number`                                                        | Returns the inventory size of the storage item.              |
| `list()` -> `table`                                                         | List the available items in the storage item.                |
| `importItem(name: string[, filter: table])` -> `number` \| `(nil, string)`  | Pull items from an inventory peripheral to the storage item. |
| `exportItem(name: string[, filter: table])` -> `number` \| `(nil, string)`  | Push items from the storage item to an inventory peripheral. |

| Fluid operation                                                             | Description                                                     |
| --------------------------------------------------------------------------- | --------------------------------------------------------------- |
| `tanks()` -> `table`                                                        | List the available tanks in the storage item.                   |
| `importFluid(name: string[, filter: table])` -> `number` \| `(nil, string)` | Pull fluid from a fluid storage peripheral to the storage item. |
| `exportFluid(name: string[, filter: table])` -> `number` \| `(nil, string)` | Push fluid from the storage item to a fluid storage peripheral. |

---

### wrapCuriosStorageItem
```
wrapCuriosStorageItem(slotName: string, slot: number) -> table | nil
```

!!! warning "Requirement"
    Requires the [Curios API mod](https://modrinth.com/mod/curios) to be installed

Returns the wrapped operations of a storage item (e.g. backpack, bucket) in the curios inventory, or `nil` if not found or not a storage item.

---

### isWearing
```
isWearing(armorIndex: number) -> boolean
```

Returns true if the player is wearing a armor piece on the given slot.  
Armor index: `4`(Helmet) - `1`(Boots).

---

### getEmptySlots
```
getEmptySlots() -> number
```

Returns the number of empty slots in the player's inventory.

---

### getFreeSlot
```
getFreeSlot() -> number
```

Returns the next free slot in the player's inventory. Or `0` if their inventory is full.

---

### getHandSlot
```
getHandSlot() -> number
```

Returns the player's selected slot.

---

### getItemInHand
```
getItemInHand() -> table | nil
```

Returns the item in the player's main hand (including `slot`), or `nil` if empty.

---

### getItemInOffHand
```
getItemInOffHand() -> table | nil
```

Returns the item in the player's off hand, or `nil` if empty.

---

## Changelog/Trivia

**0.7.4r**  
Added `getItemInHand`, `getItemInOffHand`, `getFreeSlot`, `isSpaceAvailable` and `getEmptySpace` to the inventory manager.  
Added support for armor items, you can use the slots `100 - 103` to access armor items.

**0.7r**  
Added the `slot` parameter.  
Also changed the direction parameter to computercraft directions.

**0.5.2b**  
Fixed the bug where the inventory manager does not drop its contents.

**0.5b**  
Added the Inventory Manager and Memory Card
