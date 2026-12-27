# Basin

> [!TIP]
>
> **Available in versions 1.18+**

> [!NOTE]
>
> **Picture**
>
> [![!Image of the Basin block](<https://docs.advanced-peripherals.de/0.7/img/previews/basin.png>)](<https://docs.advanced-peripherals.de/0.7/img/previews/basin.png>)

A Basin can hold items and fluids for many different crafting recipes.

> [!WARNING]
>
> **Requirement**
>
> Requires the [Create](<https://www.curseforge.com/minecraft/mc-mods/create>) mod to be installed

---

| Peripheral Name | Interfaces with | Has events | Introduced in |
| --- | --- | --- | --- |
| basin | Basin block | No | 0.7.16 |

---

## Functions

### getInputFluids

```text
getInputFluids() -> table
```

Returns a list of information about all of the fluids in the input tank of the Basin.

---

### getOutputFluids

```text
getOutputFluids() -> table
```

Returns a list of information about all of the fluids in the output tank of the Basin.

---

### getFilter

```text
getFilter() -> table
```

Returns the Basin's filter item.

---

### getInventory

```text
getInventory() -> table
```

Returns a list of information about all of the items in the Basin.

---

## Changelog/Trivia

**0.7.16**  
Added Create integration
