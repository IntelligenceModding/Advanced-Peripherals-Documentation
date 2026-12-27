# NBT Storage

> [!NOTE]
>
> **Picture**
>
> [![!Image of the NBT Storage block](<https://docs.advanced-peripherals.de/0.7/img/previews/nbt_storage.apng>)](<https://docs.advanced-peripherals.de/0.7/img/previews/nbt_storage.apng>)

NBT Storage is a custom block that allows reading and writing of NBT data to the block for later use.

---

| Peripheral Name | Interfaces with | Has events | Introduced in | Minecraft version |
| --- | --- | --- | --- | --- |
| nbtStorage | NBT | No | 0.7r | Below 1.21.1 |
| nbt\_storage | NBT | No | \- | 1.21.1 and above |

---

## Functions

### read

```text
read() -> table
```

Returns the NBT data stored in the block.

---

### writeJson

```text
writeJson(json: string) -> boolean | nil, string
```

Writes the json as NBT data into the block and returns true if the json is valid and the data is successfully written. Otherwise it returns nil and an error message.

---

### writeTable

```text
writeTable(nbt: table) -> boolean | nil, string
```

Writes NBT data into the block and returns true if the data is successfully written. Otherwise it returns nil and an error message.

```lua
local storage = peripheral.find("nbtStorage")

storage.writeTable({
    specialString = "A super special string"
})

local nbt = storage.read()
-- prints "A super special string"
print(nbt.specialString)
```

---

## Changelog/Trivia

**0.7r**  
Added NBT Storage block.
