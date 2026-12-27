# Block Reader

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Block Reader block](<https://docs.advanced-peripherals.de/0.7/img/previews/block_reader.apng>)](<https://docs.advanced-peripherals.de/0.7/img/previews/block_reader.apng>)

This block is able to read data about any blocks or tile entities in front of it.

---

| Peripheral Name | Interfaces with | Has events | Introduced in | Minecraft version |
| --- | --- | --- | --- | --- |
| blockReader | Blocks | No | 0.7r | Below 1.21.1 |
| block\_reader | Blocks | No | \- | 1.21.1 and above |

---

## Functions

### getBlockName

```text
getBlockName() -> string
```

Returns the registry name of the block (ex. `minecraft:dirt`)

```lua
local reader = peripheral.find("blockReader")

print("There is a " .. reader.getBlockName() .. " in front.")
```

---

### getBlockData

```text
getBlockData() -> table | nil
```

Returns the block data of the block if block is a tile entity.

```lua
local reader = peripheral.find("blockReader")

--Prints the contents of the data
for k, v in pairs(reader.getBlockData()) do 
    print(k, v)
end
```

---

> [!TIP]
>
> **Added in version 1.19.2-0.7.33r | 1.20.1-0.7.37r**

### getBlockStates

```text
getBlockStates() -> table | nil
```

Returns the properties of a block and its state

---

> [!TIP]
>
> **Added in version 1.19.2-0.7.33r | 1.20.1-0.7.37r**

### isTileEntity

```text
isTileEntity() -> boolean | nil
```

Returns true whether the block is a tile entity or not

## Changelog/Trivia

**1.19.2-0.7.33r/1.20.1-0.7.37r** Added `getBlockStates` and `isTileEntity`

**0.7r**  
Added the Block Reader peripheral.
