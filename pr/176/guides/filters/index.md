# Filters

> [!TIP]
>
> **Added in version 1.18.2-0.7.24r and 1.19.3-0.7.23b**

The tables which are passed to our item, fluid, and chemical functions are called Filters. The functions use these to find the resource you're looking for. Filters can specify the resource `name` (or `#tag`), `count`/`amount`, `components` (with optional `matcher`), `nbtHash`, `fromSlot`/`toSlot`, and (for generic filter functions) `type`.

## Syntax

### Types

Functions that accept any resource type (such as `isCraftable`, `isCrafting`, `cancelCraftingTasks`, and `getPatterns` on storage bridges) accept an optional `type` field with value `"item"`, `"fluid"`, or `"chemical"`.  
When `type` is omitted, the filter infers the type from `name` (required to be specified explicitly when filtering by a `#tag` or with an empty `name`).

### Name and Tag

The item's, fluid's, or chemical's registry name or tag can be specified with the `name` field. For item and fluid filters, you can also match component data via `components` or `nbtHash` (see CC: T's `nbt` attribute). (Chemical filters do not support `components` or `nbtHash`.)

This can be a tag or a name. To filter for tags, place a `#` in front of the name.

```lua
{
    name = "minecraft:enchanted_book" -- Will just search for an enchanted book, component values are ignored
}
```

```lua
{
    name = "#c:ores/gold" -- Will search for the gold ore tag, component values are ignored
}
```

### Count / Amount

- **Item filters** use the `count` field (default: `2147483647`).
- **Fluid filters** use the `amount` field in millibuckets (default: `2147483647`).
- **Chemical filters** use the `amount` field in millibuckets (default: `Long.MAX_VALUE`).

```lua
-- Item filter
{
    name = 'minecraft:cobblestone',
    count = 128000 -- Will try to transfer up to 128000 cobblestone
}

-- Fluid or chemical filter
{
    name = 'minecraft:water',
    amount = 4000 -- Will try to transfer up to 4000 mB of water
}
```

### Data Components

Available on **item** and **fluid** filters. The `components` field can be a table or an [SNBT](<https://minecraft.wiki/w/NBT_format#SNBT_format>) string.

```lua
{
    name = 'minecraft:enchanted_book',
    -- Will search for an enchanted book with the blast protection enchantment level 2
    components = '{"minecraft:stored_enchantments": {levels: {"minecraft:blast_protection": 2}}}'
}
```

```lua
{
    name = "minecraft:enchanted_book",
    -- Will search for an enchanted book with the aqua affinity enchantment level 1
    components = {
        ["minecraft:stored_enchantments"] = {
            levels = {
                ["minecraft:aqua_affinity"] = 1
            }
        }
    }
}
```

For **item filters**, you can also set the optional `matcher` field to control how `components` are compared:

| `matcher` value | Behavior |
| --- | --- |
| `"patch"` (default) | Matches if the item's component patch matches the filter components |
| `"exact"` | Matches only if all effective components match exactly |
| `"subset"` | Matches if all specified filter components are present with matching values (other components are ignored) |

Other AP features also return a `components` key for items/fluids which you can directly use in a filter.

### NBT Hash

Available on **item** and **fluid** filters. `nbtHash` is a field that provides compatibility with CC: T's `nbt` attribute.

```lua
{
    nbtHash = '' -- will match items without custom component data when nbtHash is empty string
}
```

### Slots

> [!NOTE]
>
> **Available for item and chemical filters**

1-indexed slots can be specified with the `toSlot` or `fromSlot` field. For the [Inventory Manager](<https://docs.advanced-peripherals.de/176/peripherals/inventory_manager/index.md>), player inventory slots are:

- `1`–`36`: Main inventory (`1`–`9` hotbar, `10`–`36` main storage)
- `37`–`40`: Armor slots (boots, leggings, chestplate, helmet)
- `41`: Offhand slot

Storage systems like the RS or ME Bridge will ignore slot fields on the storage system side (e.g. `toSlot` for `importItem` or `fromSlot` for `exportItem`).

If the slot can't be found or can't accept the resource, nothing will be transferred.

```lua
{
    toSlot = 6, -- Tries to move the item to slot 6 of the target inventory
    fromSlot = 41, -- Tries to remove the item from the player's offhand
}
```
