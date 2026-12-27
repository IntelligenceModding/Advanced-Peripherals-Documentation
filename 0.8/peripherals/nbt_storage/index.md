# NBT Storage

> [!NOTE]
>
> **Picture**
>
> [![!Image of the NBT Storage block](<https://docs.advanced-peripherals.de/0.8/img/previews/nbt_storage.apng>)](<https://docs.advanced-peripherals.de/0.8/img/previews/nbt_storage.apng>)

NBT Storage is a custom block that allows reading and writing of NBT data to the block for later use.

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| nbt\_storage | NBT | No | 0.7r |

---

## Functions

### load

```text
load() -> table
```

Returns the NBT data stored in the block.

---

### save

```text
save(data: string | table) -> true | (false, string)
```

Writes NBT data into the block and returns `true` if the data is successfully written. Otherwise it returns `false` and an error message.  
If the `data` is a string, it will be parsed as [SNBT format](<https://minecraft.wiki/w/NBT_format#SNBT_format>).

```lua
local storage = peripheral.find("nbt_storage")

storage.save({
    specialString = "A super special string"
})

local nbt = storage.load()
-- prints "A super special string"
print(nbt.specialString)
```

---

## Changelog/Trivia

**0.7r**  
Added NBT Storage block.
