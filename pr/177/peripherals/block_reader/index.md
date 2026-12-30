# Block Reader

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Block Reader block](<https://docs.advanced-peripherals.de/177/img/previews/block_reader.apng>)](<https://docs.advanced-peripherals.de/177/img/previews/block_reader.apng>)

This block is able to read data about any blocks or tile entities in front of it.

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| block\_reader | Blocks | Yes | 0.7r |

---

## Events

### item\_click

Fires when an item is used on the peripheral.

**Values:**

1. `peripheral_name: string` The block reader's name.
2. `item: table` [ItemStack](<https://docs.advanced-peripherals.de/177/guides/lua_objects/index.md#item-stack>) object.

```lua
local event, peripheral_name, item = os.pullEvent("item_click")
print("Item " .. item.name .. " is being used on " .. peripheral_name)
```

---

## Functions

### getBlockName

```text
getBlockName() -> string | nil
```

Returns the registry name of the block (ex. `minecraft:dirt`), or `nil` if nothing is in front of the reader.

```lua
local reader = peripheral.find("block_reader")

print("There is a " .. reader.getBlockName() .. " in front.")
```

---

### getBlockState

```text
getBlockState() -> table | nil
```

Returns the block state of the block, or `nil` if nothing is in front of the reader.

```lua
local reader = peripheral.find("block_reader")

for k, v in pairs(reader.getBlockState()) do 
    print(k, v)
end
```

---

### getBlockData

```text
getBlockData() -> table | nil
```

Returns the block data of the block if block is a tile entity.

```lua
local reader = peripheral.find("block_reader")

--Prints the contents of the data
for k, v in pairs(reader.getBlockData()) do 
    print(k, v)
end
```

---

> [!TIP]
>
> **Added in version 1.19.2-0.7.33r | 1.20.1-0.7.37r**

### hasBlockEntity

```text
hasBlockEntity() -> boolean
```

Returns whether the block is a block entity or not

---

## Changelog/Trivia

**1.19.2-0.7.33r/1.20.1-0.7.37r** Added `getBlockStates` and `isTileEntity`

**0.7r**  
Added the Block Reader peripheral.
